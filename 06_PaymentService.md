# 06 - PaymentService

**Port:** 5004  
**Database:** `PaymentDB`  
**Project:** `PaymentService/PaymentService.csproj`  
**Responsibility:** record a payment attempt against a booking, confirm success or
failure, refund successful payments, and tell ReservationService to update the
booking through the secured callback.

PaymentService owns the money-side state. It does not own bookings or seats. It
trusts ReservationService for booking ownership and for the booking status
change.

## 1. Folder structure

```text
PaymentService/
├── Controllers/PaymentsController.cs
├── Services/PaymentService.cs
├── Repositories/PaymentRepo.cs
├── Models/Payment.cs, PaymentStatuses.cs
├── DTOs/InitiateRequest.cs, InitiateResult.cs, ConfirmRequest.cs,
│        ConfirmResult.cs, PaymentDto.cs, RefundRequest.cs,
│        RefundResult.cs, BookingOwnerResult.cs, PaymentUpdateContracts.cs
├── Clients/ReservationClient.cs
├── Helpers/ApiException.cs, ExceptionMiddleware.cs
├── Data/PaymentDbContext.cs, PaymentDbContextFactory.cs
├── Migrations/
├── appsettings.json, appsettings.Development.json
├── Properties/launchSettings.json
└── Program.cs
```

## 2. Startup and dependency injection

`Program.cs`:

1. Controllers and Swagger (`Program.cs:15-32`).
2. `PaymentDbContext` with `PaymentDB` (`Program.cs:34-35`).
3. Read `Jwt:Key`; fail fast if missing (`Program.cs:37`).
4. Read `InternalAuth:ServiceKey`; fail fast if missing
   (`Program.cs:38-41`). The key is needed because this service calls the
   protected Reservation callback.
5. JWT validation with `MapInboundClaims = false`, `RoleClaimType = "Role"`
   (`Program.cs:42-58`).
6. `IPaymentRepo`, `IPaymentService`, `IHttpContextAccessor`
   (`Program.cs:61-63`).
7. Typed `IReservationClient` with base address and 10-second timeout
   (`Program.cs:65-71`).
8. Middleware, auth, controllers, migration (`Program.cs:75-87`).

The concrete service is registered as
`PaymentServiceImpl` because the class name `PaymentService` would otherwise
collide with the namespace `PaymentService` (`Program.cs:11`, `62`).

## 3. API endpoints

`PaymentsController` (`PaymentsController.cs:8-47`), all under
`/api/payments`:

| Method | Path | Auth | Success | Purpose |
|---|---|---|---|---|
| POST | `/initiate` | Any valid JWT | 201 `InitiateResult` | Create a `Pending` payment |
| POST | `/confirm` | Passenger only | 200 `ConfirmResult` | Mark success/failure and call Reservation |
| GET | `/{id:int}` | Any valid JWT | 200 `PaymentDto` | Read one payment |
| POST | `/refund` | Any valid JWT | 200 `RefundResult` | Mark a successful payment `Refunded` |

The pipeline role checks are only the first line of defense. The service calls
`EnsureOwnership` for initiate, confirm, get and refund, before the duplicate or
status checks, so a passenger cannot read or change another passenger's payment.

## 4. Payment state machine

```mermaid
stateDiagram-v2
    [*] --> Pending: POST /initiate
    Pending --> Success: POST /confirm (IsSuccess = true)
    Pending --> Failed: POST /confirm (IsSuccess = false)
    Success --> Refunded: POST /refund
    Failed --> [*]
    Refunded --> [*]
```

- `Failed` and `Refunded` are terminal in this service.
- A second confirm on a non-`Pending` payment returns 409.
- A second refund returns 409 `"Payment has already been refunded."`.
- There is no `Cancelled` payment status; cancellation is tracked in the
  booking, and a confirmed booking's payment becomes `Refunded`.

The statuses are a static class (`Models/PaymentStatuses.cs`) and are also
enforced by a database check constraint (`PaymentDbContext.cs`).

## 5. Initiate

`PaymentService.Initiate` (`Services/PaymentService.cs:35-74`).

### Step 1 - Request validation

| Check | Line | Status and message |
|---|---|---|
| `BookingId > 0` | 37-38 | 400 `"BookingId is required."` |
| `Amount > 0` | 39-40 | 400 `"Amount must be greater than zero."` |

### Step 2 - Caller and ownership

```csharp
var caller = GetCaller();
await EnsureOwnership(request.BookingId, caller);
```

`GetCaller` (`Services/PaymentService.cs:167-178`) reads `UserId`, `Role` and the
incoming `Authorization` header. A missing or non-numeric `UserId` → 401
`"Authentication is required."`.

`EnsureOwnership` (`Services/PaymentService.cs:180-200`):

- If the role is `Admin` (case-insensitive), return immediately.
- Otherwise call `GET /internal/bookings/{bookingId}/owner` on
  ReservationService, forwarding the caller's token.
- Reservation returns 404 → the client returns `null` → this service throws 404
  `"Payment not found."`.
- A returned owner with a different user id → the same 404.
- Reservation unreachable → 500
  `"Payment ownership could not be verified because ReservationService is
  unavailable."`.

### Step 3 - Duplicate check

Only after ownership: `GetByBookingId`; if a payment exists → 409
`"A payment already exists for this booking."` (`Services/PaymentService.cs:47-49`).

Why this order matters: the database has a unique `BookingId` index. If the
duplicate check ran first, a passenger could learn whether a booking they do not
own already has a payment. Ownership first makes "not yours" and "does not
exist" look identical.

### Step 4 - Save

A `Payment` row is created with `BookingId`, `Amount`, `Status = Pending`
(`Services/PaymentService.cs:51-56`). `DbUpdateException` is mapped to the same
409 (`Services/PaymentService.cs:58-66`). The unique index is the final guard
when two requests race between the read and the insert.

A 201 response:

```json
{
  "message": "Payment initiated",
  "paymentId": 7,
  "status": "Pending"
}
```

The amount is whatever the caller sent. ReservationService sends the booking
amount, but this service does not compare it with the booking because it has no
access to booking data. A direct caller could initiate a payment for an owned
booking with a different amount. This is a known limitation of the simulation.

## 6. Confirm

`PaymentService.Confirm` (`Services/PaymentService.cs:76-120`).

### Step 1 - Validation

- `PaymentId > 0` else 400 `"PaymentId is required."`.
- Load payment; missing → 404 `"Payment not found."`.
- `GetCaller` and `EnsureOwnership` again.
- Status must be `Pending` → otherwise 409
  `"Only pending payments can be confirmed."`.
- `NormalizeTransactionRef` runs before the write
  (`Services/PaymentService.cs:202-210`): trim; empty becomes `null`; longer
  than 40 → 400 `"TransactionRef cannot exceed 40 characters."`.

The 40-character limit matches `nvarchar(40)` in the database. Trim/null
prevents storing whitespace as a transaction reference.

### Step 2 - Save payment first

```csharp
payment.Status = request.IsSuccess ? Success : Failed;
payment.TransactionRef = transactionRef;
await _repo.Update(payment);
```

The local state is committed before the remote callback
(`Services/PaymentService.cs:91-93`).

### Step 3 - Notify ReservationService

`SendPaymentUpdate` posts to `api/tickets/payment-update` with
`{ BookingId, PaymentStatus, TransactionRef }`
(`Services/PaymentService.cs:95-104`). The client adds:

- The caller's `Authorization` header.
- `X-Service-Key: <InternalAuth:ServiceKey>` (`Clients/ReservationClient.cs:84-85`).

The callback succeeds only if Reservation returns 2xx with a valid
`{ bookingId, bookingStatus }` for the same booking. If not,
`ReservationServiceUnavailableException` is thrown and the service returns 500
with:

`"Payment was recorded as {Status}, but the booking update failed because
ReservationService is unavailable."`

### Step 4 - Response

`ConfirmResult` contains `Message`, `PaymentId`, `Status` (payment) and
`BookingStatus` returned by Reservation.

### The important failure window

There is no rollback and no automatic retry:

- If Reservation updated the booking but the HTTP response was lost, the payment
  is saved and the booking is updated, yet the caller sees 500. Retrying
  `confirm` returns 409 because the payment is no longer `Pending`.
- If Reservation was truly unavailable, the payment row says `Success` or
  `Failed`, but the booking may still say `PendingPayment`. Retrying `confirm`
  also returns 409.

This is a consistency gap. In production it needs an outbox/retry or a
reconciliation job. It is documented here as a known limitation, not as working
guaranteed behavior.

## 7. Read a payment

`GetPayment` (`Services/PaymentService.cs:122-138`):

1. Load by id; missing → 404.
2. `GetCaller` and `EnsureOwnership`.
3. Return id, booking id, amount, status, transaction ref.

Admins can read any payment because `EnsureOwnership` returns early for the
`Admin` role. Passengers only see their own; someone else's payment is 404, not
403, to hide existence.

## 8. Refund

`PaymentService.Refund` (`Services/PaymentService.cs:140-165`):

1. `BookingId > 0` else 400.
2. Load by booking id; missing → 404.
3. `GetCaller` and `EnsureOwnership`.
4. Already `Refunded` → 409 `"Payment has already been refunded."`.
5. Not `Success` → 409 `"Only a successful payment can be refunded."`.
6. Set `Refunded` and save.

What refund does **not** do:

- It does not call ReservationService.
- It does not restore seats.
- It does not change the booking status.

That is deliberate in the cancellation workflow: ReservationService calls
refund, and only after a successful refund does it restore seats and mark the
booking `Cancelled`.

Known limitation: because `/api/payments/refund` is reachable with any valid JWT
and the ownership check passes for the passenger's own booking, a passenger can
refund a confirmed payment directly without cancelling the ticket. The booking
and seats remain unchanged. The endpoint should be restricted to an internal
service call or Admin in a production design. The current security fix added
ownership verification; it did not add that restriction.

## 9. Ownership design

```csharp
private sealed record Caller(int UserId, string Role, string? Authorization);
```

Why pass the caller around instead of reading claims again: the original
`Authorization` header must be forwarded unchanged so ReservationService can
identify the same passenger and send email to the right address.

Why Admin bypasses the check: a valid Admin token may inspect and refund any
payment, consistent with the Admin behavior in the other services.

Why 404 instead of 403 for ownership mismatch: 403 would confirm that a payment
exists for a booking id the caller does not own. 404 keeps the same answer as a
missing booking.

Why the ownership call can make every operation slower: there is one extra HTTP
round trip except for Admin. Correctness is prioritized over latency in the PoC;
a cache or a locally stored `UserId` column would be an alternative.

## 10. ReservationClient

`Clients/ReservationClient.cs`:

- Base address from `ServiceUrls:ReservationService`, timeout 10 seconds
  (`Program.cs:65-71`).
- `ServiceKeyHeader = "X-Service-Key"` (`ReservationClient.cs:25`).
- Key read once in the constructor (`ReservationClient.cs:33`).

`GetBookingOwner` (`ReservationClient.cs:37-71`):

- `GET internal/bookings/{bookingId}/owner`.
- 404 → `null` (a valid "not found" answer, not an outage).
- Any other non-2xx → `ReservationServiceUnavailableException` with the status.
- Invalid body (wrong booking id, owner id ≤ 0) → the same exception.
- Transport, timeout, JSON and content-type failures are caught and wrapped.

`SendPaymentUpdate` (`ReservationClient.cs:73-110`):

- `POST api/tickets/payment-update`.
- Adds both `Authorization` and `X-Service-Key`.
- Any non-2xx, including 401 and 409, becomes
  `ReservationServiceUnavailableException`. The message then says
  "ReservationService is unavailable", even if the real cause was a wrong key or
  a rejected state transition. This is a diagnostic limitation.
- Response validation checks the booking id and a non-empty booking status.

Why the client does not throw `ApiException` directly: HTTP/mapping concerns stay
in the client, and the service converts them into API errors with the right
message and status.

## 11. Business rules and locations

| Rule | Location |
|---|---|
| BookingId must be positive | `Services/PaymentService.cs:37-38`, `142-143` |
| Amount must be positive | `Services/PaymentService.cs:39-40` |
| Ownership before duplicate check | `Services/PaymentService.cs:44-45`, `47` |
| One payment per booking | Unique index + `47-49`, `62-65` |
| Payment starts Pending | `Services/PaymentService.cs:51-56` |
| Confirm requires Pending | `Services/PaymentService.cs:87-88` |
| Payment saved before callback | `Services/PaymentService.cs:91-93` |
| Callback needs service key | `Clients/ReservationClient.cs:84-85` |
| TransactionRef ≤ 40 and trimmed | `Services/PaymentService.cs:202-210` |
| Refund requires Success | `Services/PaymentService.cs:151-154` |
| Refund is one-way | `Services/PaymentService.cs:156-157` |
| Payment id must be positive | `Services/PaymentService.cs:78-79` |

## 12. Exception handling and status codes

| Code | Causes |
|---|---|
| 200 | Confirm, get, refund |
| 201 | Payment initiated |
| 400 | Bad id, non-positive amount, long transaction ref |
| 401 | No/invalid JWT, or the token has no usable `UserId` claim |
| 403 | Admin on `/confirm` (Passenger-only) |
| 404 | Payment missing, booking missing, not the owner |
| 409 | Duplicate payment, not pending, already refunded, not successful |
| 500 | ReservationService unreachable or callback rejected |

## 13. Inter-service sequence

```mermaid
sequenceDiagram
    participant C as Passenger
    participant R as ReservationService
    participant P as PaymentService
    participant T as Reservation internal

    C->>R: POST /api/tickets/book
    R->>T: reduce seats / save booking
    R->>P: POST /api/payments/initiate (passenger JWT)
    P->>T: GET /internal/bookings/{id}/owner (passenger JWT)
    T-->>P: {bookingId, userId}
    P-->>R: 201 {paymentId, Pending}
    R-->>C: 201 Booking + paymentId

    C->>P: POST /api/payments/confirm {paymentId, isSuccess}
    P->>T: GET owner (passenger JWT)
    P->>P: save Success/Failed
    P->>T: POST /api/tickets/payment-update<br/>JWT + X-Service-Key
    T->>T: Confirmed / PaymentFailed, restore on failure
    T-->>P: {bookingId, bookingStatus}
    P-->>C: 200 ConfirmResult
```

## 14. Theory

- **Service boundaries**: money state is not booking state.
- **Remote authorization**: confirming a payment requires checking booking
  ownership in another service.
- **Simulation vs gateway**: `Confirm` accepts an `IsSuccess` flag. There is no
  real payment provider, signature verification or webhook.
- **Idempotency at the edges**: the unique booking index makes initiation safe
  under a race; status checks prevent double refunds; but confirm and callback
  delivery are not retried.
- **Fail-safe messages**: never claim the booking was updated when it was not.
- **Data integrity**: check constraints and a unique index enforce invariant
  basics even if application logic changes.

## 15. Alternatives and trade-offs

| Alternative | Trade-off |
|---|---|
| Store `UserId` on Payment and check locally | Removes an HTTP hop, duplicates identity data and can go stale |
| Call Reservation asynchronously via a queue | Retry and resilience, but new infrastructure |
| Two-phase commit with ReservationDB | Strong atomicity, not practical across services |
| Refund endpoint restricted to a service key/Admin | Closes the direct-refund gap, needs a policy change and tests |
| Verify the amount with Reservation | Prevents mismatched charges, adds another call or a quote token |
| Store the transaction ref on the booking | Better audit trail, requires a schema change |

## 16. Edge cases

| Scenario | Behavior |
|---|---|
| Payment exists for a booking the caller does not own | 404, because ownership is checked before the duplicate check |
| Two initiations race | One insert wins; the other gets 409 from the unique index |
| Confirm a refunded payment | 409 `"Only pending payments can be confirmed."` |
| Refund a failed payment | 409 `"Only a successful payment can be refunded."` |
| Refund twice | Second returns 409 |
| Reservation down during initiate | 500 from the ownership check; no payment row created |
| Reservation down during confirm | 500; payment row already saved; booking may be stale |
| Callback rejected (401/409) | 500 with "unavailable" text; misleading but safe |
| Very long transaction ref | 400 before any write |
| Empty transaction ref | Stored as `NULL` |
| Two confirms race | Both can pass the Pending check; last write wins locally, Reservation reaches one terminal state |
| Two refunds race | Both can pass the status check; both return 200 |
| Admin reads a payment | Allowed without an ownership call |
| Admin confirms | 403 at the controller because only Passenger is allowed |

## 17. Security and limitations

Implemented:

- JWT on every endpoint.
- Passenger-only confirm.
- Booking ownership on initiate, confirm, read and refund.
- Ownership check before the duplicate check.
- Service key on the callback, constant-time comparison on the Reservation side.
- A shared key is required at startup.
- 404 masking for other passengers' payments.
- Unique payment per booking.
- Transaction ref length limit and trim.
- Payment statuses constrained in the database.

Known limitations:

- No real payment gateway; success is caller-supplied.
- Amount is not compared with the booking amount.
- Direct refund of one's own payment is possible and does not cancel the
  booking.
- No retry/outbox: a failed callback leaves Payment and Booking inconsistent.
- Broad `DbUpdateException` catch maps any save error to 409.
- No concurrency token; simultaneous confirms/refunds can overwrite.
- The callback client treats all non-2xx as "Reservation unavailable".
- The service key is static and shared, not per-service identity.
- No audit log beyond the single payment row.

## 18. Viva questions (26)

**Q1. Why does PaymentService exist if ReservationService already knows the
amount?**
Booking and money have different lifecycles. Payment owns payment status and
transaction references, and can be refunded after the booking exists. Mixing it
into Reservation would put money state in the booking database.

**Q2. Why is the payment created as `Pending`?**
Because initiation only starts the attempt. The row must exist before the
confirmation can attach a result. Pending also prevents a second payment for the
same booking.

**Q3. Why does initiate check ownership before checking for a duplicate
payment?**
So a passenger cannot use the 409 response to discover that another passenger's
booking already has a payment. Both "not yours" and "missing" return 404.

Follow-up: *What still leaks?* Timing and the fact that a duplicate 409 exists
only for bookings the caller owns. That is acceptable because the caller already
knows their own booking.

**Q4. What makes initiations safe under concurrency?**
The unique index on `BookingId`. Both requests can pass the read-based duplicate
check, but only one insert can commit; the other SaveChanges throws
`DbUpdateException`, which is mapped to 409.

**Q5. Why is the catch for `DbUpdateException` broad?**
It is simple and covers the expected unique-index race, but it also hides other
database errors as duplicates. A production version should inspect the SQL error
number.

**Q6. Why does confirm save the payment before calling Reservation?**
The payment result must not be lost if the network call fails. Saving first gives
a durable record of what the payer did. The cost is that the two systems can
diverge.

**Q7. What happens if the callback fails?**
The caller gets 500 and the payment row keeps its new status. The booking may
still be `PendingPayment`. There is no retry. A retried confirm returns 409
because the payment is no longer pending.

**Q8. Why is that acceptable for the PoC?**
The failure window is documented and the business state is never falsely
reported as successful. A production design needs an outbox or reconciliation.

**Q9. Why does the callback need `X-Service-Key`?**
The callback can change booking status. A passenger JWT alone is not proof that
the request came from PaymentService. The key is the service credential.

**Q10. Why is the passenger's JWT forwarded as well?**
It identifies the passenger for ownership and email, and it preserves the
existing authorization model. The key adds service identity on top.

**Q11. How is the key compared on the Reservation side?**
UTF-8 bytes, equal length check, `CryptographicOperations.FixedTimeEquals`. This
avoids early-exit timing differences.

**Q12. Why fail at startup when the key is missing?**
A running service that cannot authenticate its one internal call is broken in a
way that only appears at runtime. Failing fast makes the misconfiguration
obvious.

**Q13. What happens if the key is wrong?**
Reservation returns 401, the client wraps every non-2xx as "unavailable", and
Payment returns 500 with a misleading message. The payment row is already saved.
This is a diagnostic limitation.

**Q14. Why is `/confirm` Passenger-only?**
Only the passenger who paid should confirm. Admin access would add no value and
would widen the attack surface. Note that ownership is still checked.

**Q15. Why can Admin read any payment?**
`EnsureOwnership` returns early for the Admin role. That supports support and
audit use cases in the PoC.

**Q16. Why return 404 instead of 403 for another passenger's payment?**
To avoid confirming that a payment with that id exists. 404 is the same response
as a missing payment.

**Q17. Why is the amount trusted from the caller?**
In the intended flow the caller is ReservationService and the amount came from
the quote. PaymentService has no booking data to compare against. This is a
simulation gap: a direct caller could supply a different amount.

**Q18. How would you fix the amount mismatch?**
Have Reservation issue a signed quote/amount token, or let PaymentService fetch
the booking amount from an internal endpoint and compare it.

**Q19. Why is refund not idempotent?**
A second refund returns 409 instead of 200. That is safe because it prevents a
double refund, but it means the caller must treat 409 as "already done". In the
cancellation flow ReservationService does exactly that (`TicketService.RefundAsync`),
so a retried cancellation still completes.

**Q20. Does refund restore seats?**
No. ReservationService orchestrates refund then seat restore. PaymentService only
changes the money state.

**Q21. Can a passenger refund a confirmed payment without cancelling?**
Yes, through a direct call to `/api/payments/refund`; ownership passes and the
payment becomes `Refunded` while the booking stays `Confirmed`. This is a known
limitation of the current endpoint authorization and should be fixed for
production.

**Q22. Why is `TransactionRef` optional?**
The PoC does not integrate a real gateway, so a reference may be absent. The
database column is nullable and the service normalizes blank input to `null`.

**Q23. Why trim the transaction ref?**
So `" TXN123 "` and `"TXN123"` are stored the same, and whitespace is not stored
as a meaningful value.

**Q24. What does `ConfirmResult.BookingStatus` represent?**
The booking status returned by ReservationService after the callback. It is not
read from the payment database, which is why a successful payment response can
show `Confirmed`.

**Q25. What happens if ReservationService returns an invalid body?**
The client throws `ReservationServiceUnavailableException` because a 200 with a
wrong booking id or empty status is not trustworthy. Payment returns 500 rather
than reporting a booking status it cannot verify.

**Q26. What are the biggest production changes you would make?**
Restrict refund to the internal cancellation path, integrate a real gateway with
verified callbacks, add an outbox/retry for booking updates, validate the amount
against the booking, add a concurrency token or row version, and narrow the
`DbUpdateException` mapping.
