# 05 - ReservationService

**Port:** 5003  
**Database:** `ReservationDB`  
**Project:** `ReservationService/ReservationService.csproj`  
**Responsibility:** bookings, PNRs, seat numbers, booking status, cancellation
orchestration, email, and the internal endpoints used by other services.

ReservationService is the workflow owner. It calls TrainManagementService to
validate supply and change seat counts, and PaymentService to start a payment or
issue a refund. It does not read their databases.

## 1. Folder structure

```text
ReservationService/
├── Controllers/TicketsController.cs, InternalController.cs
├── Services/TicketService.cs
├── Repositories/BookingRepo.cs
├── Models/Booking.cs, BookingPassenger.cs, BookingStatuses.cs
├── DTOs/BookRequest.cs, BookResult.cs, CancelRequest.cs, CancelResult.cs,
│        TicketDto.cs, PaymentUpdate.cs, InternalContracts.cs
├── Clients/TrainClient.cs, PaymentClient.cs,
│           DownstreamServiceException.cs, HttpClientHelpers.cs
├── Helpers/EmailSender.cs, UserClaims.cs,
│           ApiException.cs, ExceptionMiddleware.cs
├── Data/ReservationDbContext.cs, ReservationDbContextFactory.cs
├── Migrations/
├── appsettings.json, appsettings.Development.json
├── Properties/launchSettings.json
└── Program.cs
```

## 2. Startup and dependency injection

`Program.cs`:

1. Controllers and Swagger (`Program.cs:14-31`).
2. `ReservationDbContext` with `ReservationDB` (`Program.cs:33-34`).
3. Read `Jwt:Key`; fail fast if missing (`Program.cs:36`).
4. Read `InternalAuth:ServiceKey`; **fail fast if missing**
   (`Program.cs:37-40`). This is the latest security hardening.
5. Configure JWT with the same claims settings as the other services
   (`Program.cs:41-57`).
6. Register `IBookingRepo`, `ITicketService`, `IHttpContextAccessor`
   (`Program.cs:60-62`).
7. Configure `SmtpOptions` and `IEmailSender` (`Program.cs:64-65`).
8. Register typed `ITrainClient` and `IPaymentClient` with URLs from
   `ServiceUrls` and a 10-second timeout (`Program.cs:67-81`).
9. Middleware, authentication, authorization, controllers.
10. Migrate outside `Testing`.

Why fail fast on the service key: if ReservationService starts without a key,
the callback would either reject every legitimate call (empty expected key) or
silently accept a known empty value if the check were written differently. A
startup failure is safer and obvious.

The key is read again by `TicketsController` at construction time
(`TicketsController.cs:20-24`) for the actual comparison.

## 3. API endpoints

### 3.1 `TicketsController` (`/api/tickets`)

| Method | Path | Auth | Success | Notes |
|---|---|---|---|---|
| POST | `/book` | Passenger | 201 `BookResult` | Calls Train, saves booking, calls Payment |
| GET | `/{pnr}` | public | 200 `TicketDto` | LLD public read; no ownership |
| GET | `/mine` | Passenger | 200 `{ tickets }` | Only the caller's bookings |
| POST | `/cancel` | Passenger | 200 `CancelResult` | Ownership enforced |
| POST | `/payment-update` | Valid JWT **and** `X-Service-Key` | 200 `PaymentUpdateResponse` | Called by PaymentService |

Route ordering: `mine` is a literal segment and wins over `{pnr}`. A request to
`/api/tickets/mine` is not treated as PNR "mine".

### 3.2 `InternalController` (`/internal`)

| Method | Path | Auth | Success |
|---|---|---|---|
| GET | `/internal/trains/{trainId:int}/bookings/exists` | Valid JWT | 200 `{ hasBookings }` |
| GET | `/internal/bookings/{bookingId:int}/owner` | Valid JWT | 200 `{ bookingId, userId }` |

The controller has `[Authorize]` at class level (`InternalController.cs:10-13`).
No YARP route matches `/internal/*`, so the gateway cannot expose these paths.
There is no Admin role requirement: any valid JWT can call them directly on port
5003. This is a documented PoC limitation; the callback is the only internal
path with a dedicated service key.

## 4. Booking: the main workflow

`TicketService.BookTicket` (`TicketService.cs:54-173`).

### Step 1 - Identity and request validation

```csharp
RequireUser(userId);
ValidateBookRequest(request);
```

`RequireUser` throws 401 if `userId <= 0` (`TicketService.cs:359-363`). In the
controller the user id comes from `UserClaims.GetUserId`, not from the body.

`ValidateBookRequest` (`TicketService.cs:365-391`) runs **before any network
call**:

| Check | Status and message |
|---|---|
| `TrainId > 0` | 400 `"Valid TrainId is required."` |
| Class non-empty | 400 `"Class is required."` |
| From/To non-empty | 400 `"FromStation is required."` / `"ToStation is required."` |
| From and To differ | 400 `"FromStation and ToStation must be different."` |
| Date not past (UTC date) | 400 `"JourneyDate cannot be in the past."` |
| 1-6 passengers | 400 `"A booking must have between 1 and 6 passengers."` |
| Passenger name non-empty | 400 `"Passenger name is required."` |
| Name ≤ 100 | 400 `"Passenger name cannot exceed 100 characters."` |
| Age 1-120 | 400 `"Passenger age must be between 1 and 120."` |

Because validation is first, a request with both an unknown train and a past
date returns 400 for the date. This order is deliberate: cheap local checks
before network calls.

### Step 2 - Load the train

`GetTrainAsync` calls TrainManagementService with the caller's token
(`TicketService.cs:407-417`). 404 from Train becomes `null` and this method
throws 404 `"Train not found."`. A transport or other downstream failure becomes
500 `"Train service is unavailable. Booking was not created."`.

### Step 3 - Validate class and stations

- The class must exist on the train, case-insensitive
  (`TicketService.cs:68-71`); otherwise 400
  `"Class is not available on this train."`. The canonical stored code is used
  afterwards.
- From and To must be station names on the train, case-insensitive
  (`FindStation`, lines 393-397); otherwise 400
  `"FromStation was not found on this train."` or the To variant.
- `from.StopNumber` must be strictly less than `to.StopNumber`; otherwise 400
  `"From station must come before To station."`.

### Step 4 - Run-day check

`RunsOn` formats the date as `ddd` and checks membership in `RunDays`
(`TicketService.cs:399-405`). Failure → 400
`"Train does not run on the selected date."`.

### Step 5 - Quote

`RequestQuoteAsync` calls `POST /api/fares/quote` on TrainManagementService
(`TicketService.cs:419-438`). Downstream 400/404 is preserved with its message;
other downstream failures become 500 `"Train service is unavailable. Booking was
not created."`.

`amount = Math.Round(quote.FarePerPassenger * passengerCount, 2,
MidpointRounding.AwayFromZero)` (`TicketService.cs:85-86`).

Why round again when the quote is already rounded: the multiplication by the
passenger count can add fractional cents.

### Step 6 - Reduce seats

`ReduceSeatsAsync` calls `POST /api/seats/reduce` (`TicketService.cs:440-469`):

- Downstream 409 → 409 `"Not enough seats available."`.
- Downstream 400/404 → the same status and message.
- Transport/other → 500 `"Train service is unavailable. Booking was not
  created."`.

This is the first state change. If a later step fails, the code must compensate.

### Step 7 - Create booking and assign seats under the lock

```csharp
await SeatAssignmentLock.WaitAsync();
try
{
    var takenSeats = await _repo.GetTakenSeats(trainId, classCode, date);
    var seats = AssignSeats(seatCount, takenSeats);
    // add BookingPassenger rows and save
    await _repo.Add(booking);
}
catch (Exception ex)
{
    await RestoreSeatsBestEffortAsync(...);
    throw new ApiException(500, "Booking could not be saved. Reserved seats were released.");
}
finally
{
    SeatAssignmentLock.Release();
}
```

- `SeatAssignmentLock` is a `static SemaphoreSlim(1,1)`
  (`TicketService.cs:27-29`). It serializes seat-number assignment inside one
  process.
- `GetTakenSeats` returns seat numbers only for `PendingPayment` and `Confirmed`
  bookings (`BookingRepo.cs:62-74`). Failed and cancelled bookings do not hold
  seats.
- `AssignSeats` (`TicketService.cs:342-357`) starts at `S1` and returns the
  lowest free numbers, adding each to a case-insensitive `HashSet`.
- The booking is inserted with passengers as a child collection; EF inserts the
  parent, gets the identity, and inserts children.

If anything in this block fails, the catch restores the already-reduced seat
count on a best-effort basis and returns 500. It does not retry.

Why a static lock: it is simple, dependency-free and correct for the single
instance the PoC runs. It is not a distributed lock.

### Step 8 - Initiate payment

`_paymentClient.Initiate(booking.BookingId, booking.Amount, authorization)`
(`TicketService.cs:133-157`).

On `DownstreamServiceException`:

1. Log.
2. Set `booking.Status = PaymentFailed` and try to update. If that update fails,
   log it but continue.
3. Best-effort restore seats.
4. Throw 500 with the exact outcome:
   `"Booking was created but payment could not be started. The booking is marked
   PaymentFailed and the reserved seats were released."`

This is compensation, not a transaction. If the booking update failed but the
restore succeeded, the database may show `PendingPayment` with restored seats.
The response text is accurate about the intended state, and the limitation is
documented.

### Step 9 - Email and response

The email recipient is the `Email` claim of the caller
(`TicketService.cs:556`), not a field in the request. If the claim is missing,
the email is skipped. `SendEmailSafeAsync` logs and swallows any email failure
(`TicketService.cs:531-545`); email must not fail a booking.

The 201 response:

```json
{
  "message": "Ticket booked, payment pending",
  "pnr": "PNR...",
  "amount": 828.00,
  "status": "PendingPayment",
  "paymentId": 7,
  "seats": ["S1", "S2"]
}
```

## 5. PNR and seat assignment

`GeneratePnr` (`TicketService.cs:337-340`):

```csharp
return "PNR" + DateTime.Now.ToString("yyMMddHHmmssfff", CultureInfo.InvariantCulture);
```

- `PNR` + 15 digits = 18 characters, within `nvarchar(20)`.
- Unique index enforces uniqueness.
- No retry on collision. A collision becomes a generic 500 in the save path.
- Local time is used, so two servers in different time zones could generate
  different sequences. For a single local PoC this is acceptable.

`AssignSeats` is public static and has no database access. This makes it easy to
unit test, although the current suite tests it indirectly through booking.

## 6. Read endpoints

### 6.1 Get by PNR

`GetTicket` (`TicketService.cs:175-185`):

- Trim PNR; empty → 400 `"PNR is required."`.
- Repo lookup with passengers; null → 404 `"Booking not found."`.
- Map to `TicketDto`.

This endpoint is public. It does not compare the caller's `UserId`. This is the
LLD behavior and a known privacy limitation.

### 6.2 My tickets

`GetMyTickets` (`TicketService.cs:187-192`) requires a positive user id and
returns the repository's bookings for that user, newest first
(`BookingRepo.cs:53-60`). Another passenger's PNR does not appear.

## 7. Cancellation state machine

`CancelTicket` (`TicketService.cs:194-250`):

1. Require a user.
2. PNR required; booking must exist (404).
3. If `booking.UserId != userId` → 404 `"Booking not found."` to hide existence.
4. If already `Cancelled` → 409 `"Booking is already cancelled."`.
5. Branch on status:
   - **Confirmed**: refund first, then strictly restore seats, message
     `"Ticket cancelled and payment refunded"`.
   - **PendingPayment**: restore seats, message `"Ticket cancelled"`.
   - **PaymentFailed**: do nothing for seats, because the failure path already
     restored them.
   - Any other status → 409.
6. Set `Cancelled`, update.
7. Send cancellation email (swallowed on failure).

`RefundAsync` (`TicketService.cs:513-529`):

- Calls `POST /api/payments/refund` with the caller's token.
- A downstream 409 is treated as already refunded and logged as a warning.
  This makes a retried cancellation safer.
- Any other downstream failure → 500
  `"Payment could not be refunded. The booking was not cancelled."`.

`RestoreSeatsStrictAsync` (`TicketService.cs:494-511`) throws 500
`"Reserved seats could not be restored. The booking was not cancelled."` on a
downstream failure.

Important failure window: if the refund succeeds but the seat restore fails, the
booking stays `Confirmed`, the caller gets 500, and the money has already been
refunded. There is no distributed transaction. This is a documented limitation.

Why refund before restore: the user's money should not remain captured after a
successful cancellation request. The cost is the window above.

## 8. Payment callback

`TicketsController.UpdatePayment` (`TicketsController.cs:56-64`) is protected by:

1. `[Authorize]` — a valid JWT is required.
2. `HasValidServiceKey()` — the `X-Service-Key` header must equal
   `InternalAuth:ServiceKey`, compared in constant time
   (`TicketsController.cs:66-76`).

If either is missing or wrong, it throws 401
`"Service authentication is required."` before calling the service.

Why both: PaymentService forwards the passenger's JWT, so the JWT alone would
allow any authenticated passenger who learns the URL to change booking status.
The service key is the actual service authentication. Keeping the JWT preserves
the existing identity/authorization model and gives the service an email claim
for notifications.

`TicketService.UpdatePayment` (`TicketService.cs:252-315`):

1. `BookingId > 0` else 400.
2. `PaymentStatus` must be `Success` or `Failed` (case-insensitive) else 400.
3. Load booking; 404 if missing.
4. If booking is `Cancelled` → 409 `"Booking is already cancelled."`.
5. **Success path**:
   - Already `Confirmed` → return the current status (idempotent).
   - Not `PendingPayment` → 409
     `"Booking cannot be confirmed from status X."`.
   - Set `Confirmed`, update, send success email.
6. **Failure path**:
   - Already `PaymentFailed` → return current status (idempotent, no second seat
     restore).
   - Not `PendingPayment` → 409.
   - Set `PaymentFailed`, update.
   - Strictly restore seats. If restore fails, throw 500
     `"Booking was marked PaymentFailed but the reserved seats could not be
     restored."` (the booking stays failed).
   - Send failure email.
7. Return `{ bookingId, bookingStatus }`.

Idempotency is deliberate: PaymentService treats any non-2xx callback as
"ReservationService unavailable", so a repeated callback must not corrupt state
or restore seats twice. The 200 idempotent return is how a retry succeeds.

What is not idempotent: a success callback after a failure callback (or vice
versa) returns 409. That is correct because the booking already reached a
terminal state.

## 9. Internal endpoints

`GetBookingOwner` (`TicketService.cs:322-335`):

- `bookingId <= 0` → 400.
- Missing booking → 404.
- Returns `{ bookingId, userId }`.

PaymentService uses this to verify ownership. A 404 is converted to `null` by
the Payment client and then to 404 `"Payment not found."`, hiding existence.

`HasBookingsForTrain` (`TicketService.cs:317-320`) delegates to the repository,
which checks **any** booking status. TrainManagementService uses it to block
deletion.

## 10. Repositories

`IBookingRepo` (`BookingRepo.cs:7-16`):

- `Add`, `Update`.
- `GetById` and `GetByPnr` include `BookingPassengers`.
- `GetByUser` includes passengers and orders by `BookingId` descending.
- `GetTakenSeats` filters active statuses and flattens passenger seat numbers.
- `HasBookingsForTrain` uses `AnyAsync` across all statuses.

Why the status filter in `GetTakenSeats`: cancelled and payment-failed bookings
must not block a seat forever. This is the in-service equivalent of freeing a
seat.

Why `GetByUser` orders by `BookingId` and not date: the id is monotonic and
reflects creation order. The ticket list is a history view.

## 11. HTTP clients and error mapping

### 11.1 TrainClient

`TrainClient` (`Clients/TrainClient.cs`):

- `GET api/trains/{id}` → `null` on 404; invalid payload → downstream exception.
- `POST api/fares/quote`.
- `POST api/seats/reduce`.
- `POST api/seats/restore`.

All calls add the caller's `Authorization` header
(`HttpClientHelpers.AddAuthorization`). All use
`ReadErrorMessage` to extract the downstream `{message}` for a better client
error.

Transport failures (`HttpRequestException`, `TaskCanceledException`,
`JsonException`, `NotSupportedException`) become
`DownstreamServiceException` with `StatusCode = null`. HTTP failures keep the
status code.

### 11.2 PaymentClient

`PaymentClient` (`Clients/PaymentClient.cs`):

- `POST api/payments/initiate` with `{ bookingId, amount }`.
- `POST api/payments/refund` with `{ bookingId }`.

It validates the response shape: payment id > 0 and non-empty status for
initiate; non-empty status for refund. A malformed 200 is treated as a
downstream failure, not as success.

### 11.3 Why contract classes are duplicated

`TrainInfo`, `FareQuote`, `SeatRequestModel`, `InitiatePaymentResult` and similar
classes are declared in the client files. They mirror the other services' JSON.
There is no shared contracts assembly, which keeps deployment independent. The
risk is drift; the tests check paths and important fields.

## 12. Email

`EmailSender` (`Helpers/EmailSender.cs`):

- Reads `SmtpOptions` from configuration.
- Requires `Host` and `From`, otherwise throws
  `InvalidOperationException`.
- Uses `SmtpClient`, optionally with credentials and SSL.

`TicketService` sends:

- `"Ticket booked - {PNR}"` after payment initiation.
- `"Payment successful - {PNR}"` on success callback.
- `"Payment failed - {PNR}"` on failure callback.
- `"Ticket cancelled - {PNR}"` on cancellation.

All sends go through `SendEmailSafeAsync`, which logs a warning and continues.
The tracked SMTP host is a placeholder, so live runs log a connection failure and
no mail is delivered.

## 13. Business rules and exact locations

| Rule | Location |
|---|---|
| 1-6 passengers | `TicketService.cs:24-25`, `379-380` |
| User required | `TicketService.cs:359-363` |
| Date not in the past | `TicketService.cs:377-378` |
| From before To | `TicketService.cs:78-79` |
| Train must run on date | `TicketService.cs:81-82`, `399-405` |
| Class must exist on train | `TicketService.cs:68-71` |
| Stations must exist on train | `TicketService.cs:73-76`, `393-397` |
| Amount = quote × passengers | `TicketService.cs:84-86` |
| Seat assignment under a lock | `TicketService.cs:27-29`, `103-131` |
| Taken seats only for active bookings | `BookingRepo.cs:62-74` |
| PNR format | `TicketService.cs:337-340` |
| Ownership on cancel | `TicketService.cs:205-207` |
| Cancellation state machine | `TicketService.cs:215-233` |
| Refund before restore for Confirmed | `TicketService.cs:217-221` |
| Callback idempotency | `TicketService.cs:269-312` |
| Service key check | `TicketsController.cs:56-76` |

## 14. Exception handling and status codes

| Code | Causes |
|---|---|
| 200 | Successful read/cancel/callback |
| 201 | Booking created |
| 400 | Invalid request fields, bad PNR, invalid payment status |
| 401 | Missing user identity, missing/invalid service key, no JWT on internal |
| 403 | Admin token on a Passenger-only endpoint |
| 404 | Train/booking not found, other user's booking |
| 409 | Not enough seats, already cancelled, invalid status transition |
| 500 | Train or Payment service unavailable, booking save failure, refund or restore failure |

## 15. Theory

- **Compensation**: undo earlier work with a new operation when a later step
  fails. It is not a rollback.
- **Idempotency**: a repeated callback must have the same effect once. The
  service recognizes already-confirmed and already-failed states.
- **Critical section**: `SemaphoreSlim` ensures one seat-assignment block at a
  time.
- **Composition**: a booking owns its passengers; cascade delete and one save
  express that.
- **State machine**: the status branches reject transitions that make no sense.
- **Async/await**: network and database waits do not block request threads.
- **Typed clients**: configuration and base address are centralized.

## 16. Alternatives and trade-offs

| Alternative | Trade-off |
|---|---|
| Distributed transaction (2PC) | Strong consistency, but heavy and poorly supported across services |
| Saga with a message broker | Resilient retries, but new infrastructure and complexity |
| Database seat map with locks | Strong seat uniqueness, more schema and transaction work |
| Store email in booking | Duplicates identity; the JWT claim is already available |
| Let PaymentService update BookingDB | Breaks ownership and creates a shared database |
| Public callback without a key | Simpler, but any authenticated passenger can tamper with status |
| Return 403 for ownership failures | Reveals existence; 404 is safer |

## 17. Edge cases and failure windows

| Scenario | Behavior |
|---|---|
| Duplicate PNR generated | Unique index rejects; generic 500; seats restored best effort |
| Payment initiate times out after Payment row created | Reservation marks failed and restores seats; Payment row may remain `Pending`; reconciliation needed |
| Payment callback cannot restore seats | Booking stays `PaymentFailed`; 500; subsequent callback returns 200 without retry |
| Refunded booking, restore fails | Booking stays `Confirmed`; 500; money already refunded |
| Cancel a `PaymentFailed` booking | Status becomes `Cancelled`, no seat change, no refund |
| Repeat cancel | 409 |
| Repeat success callback | 200 with current `Confirmed` status |
| Repeat failure callback | 200 with current `PaymentFailed` status, no second restore |
| Success callback after failure | 409 |
| Invalid service key | 401 before any booking lookup |
| Internal owner call for another booking | Returns the owner to a valid JWT caller; the caller decides how to use it |
| Email fails | Logged, business operation still succeeds |

## 18. Security and limitations

Implemented:

- Passenger-only booking/cancel/mine.
- Ownership check on cancel.
- Service key plus JWT on the callback, constant-time comparison.
- Fail-fast startup without a key.
- Caller identity from claims, never from the body.
- Forwarding the caller's token to downstream services.

Limitations:

- Public PNR read.
- No service key on the internal owner/existence endpoints; any valid JWT can
  call them directly on port 5003.
- In-process seat lock only.
- No distributed transaction or retry queue.
- Email not configured.
- No idempotency key on booking; a client retry creates a second booking if
  seats are available.
- PNR collision is not retried.

## 19. Viva questions (30)

**Q1. Why is ReservationService separate from PaymentService?**
Bookings and money have different lifecycles and data. Reservation owns the
ticket; Payment owns the charge and refund. Separating them avoids a shared
database and lets each evolve.

**Q2. Why does booking call TrainManagementService three times?**
It needs the train's route/classes, a price quote, and a seat reservation. Each
is a different responsibility with a different payload. A single aggregate call
would reduce hops but couple the contracts.

**Q3. Why reduce seats before saving the booking?**
To reserve inventory before creating the ticket. If the save fails, the code
restores seats. The reverse order would allow creating a booking with no
inventory.

Follow-up: *Is that atomic?* No. It is compensated. A crash between the two
leaves reduced seats; this is a documented limitation.

**Q4. Why is seat assignment inside a lock?**
Two bookings could read the same taken-seat list and choose the same numbers.
The lock makes the read-assign-save sequence atomic within one process.

**Q5. Why is the lock static?**
It must be shared across all requests and all scoped `TicketService` instances.
An instance field would only protect one request.

**Q6. Is the static lock enough for production?**
No. It only protects one process. Multiple instances need a database lock, a
unique constraint across bookings, or a dedicated seat-allocation service.

**Q7. Why does `GetTakenSeats` ignore cancelled and failed bookings?**
Their seats have been released. Including them would permanently block seat
numbers.

**Q8. Why start seat numbers at S1?**
The PoC uses a simple seat map. Lowest-free allocation is deterministic and easy
to explain. Real railways use coach/berth layouts.

**Q9. Why generate a PNR and not use the booking id?**
A PNR is a public, non-sequential reference. Exposing a database id would leak
volume and make enumeration easier. The PNR is still guessable by time, which is
a limitation.

**Q10. Why is the public PNR endpoint a risk?**
Anyone with a PNR can read passenger names, ages and seats. The LLD requires the
endpoint, so the risk is documented rather than silently ignored.

**Q11. How is cancellation authorized?**
The service loads the booking and compares `booking.UserId` with the JWT user
id. A mismatch returns 404, not 403, to hide existence.

**Q12. Why refund before restoring seats?**
The refund is the external, money-side effect. If it fails, the code throws
before touching inventory, so the booking stays `Confirmed` with its seats still
held — nothing is half-cancelled. If the refund succeeds and the restore then
fails, the code returns 500 and the booking deliberately stays `Confirmed` so
the inconsistency is visible for reconciliation. Doing it the other way round
would release seats while the refund might still fail, leaving a `Confirmed`
booking whose seats were already sold to someone else — an oversell. The current
order keeps the failure window on the safer side.

**Q13. What happens if the refund returns 409?**
It is treated as already refunded and cancellation continues. PaymentService
returns 409 for a payment that is already `Refunded`.

**Q14. What happens when a confirmed booking is cancelled twice?**
The second request sees `Cancelled` and returns 409 before any refund or restore.

**Q15. Why does a failed booking cancel without restoring seats?**
The failure callback already restored them. Restoring again would exceed the
total seats (or at least corrupt the count), which the conditional update would
reject.

**Q16. Why does the callback need a service key?**
Without it, any authenticated passenger could post a fake success and change a
booking they might not own. The key proves the call came from PaymentService.

Follow-up: *Why not just check the role?* A passenger legitimately triggers the
payment flow; the callback is a service action, so it needs a service
credential.

**Q17. Why keep `[Authorize]` on the callback if the key is checked?**
It preserves the identity and email claim, and it keeps the endpoint consistent
with the rest of the API. The key is the additional service authentication.

**Q18. How is the service key compared?**
`CryptographicOperations.FixedTimeEquals` on UTF-8 bytes
(`TicketsController.cs:72-75`). This avoids timing leaks.

**Q19. What happens if the service key is not configured?**
Startup fails with `InvalidOperationException` (`Program.cs:37-40`). The service
does not run in a half-protected state.

**Q20. Why is the callback idempotent?**
PaymentService has no retry queue, but a client or network can repeat a call. A
repeat success must not fail or send a second email; a repeat failure must not
restore seats twice.

**Q21. Why does a success callback after a failure return 409?**
The booking is already `PaymentFailed`. Transitioning to `Confirmed` would mean a
seat was restored and then sold again. The state machine rejects it.

**Q22. Where does the email address come from?**
The `Email` claim in the caller's JWT, not the request body. This prevents a
caller from sending notifications to an arbitrary address.

**Q23. Why does email failure not fail the booking?**
The booking and payment are already committed. Email is a notification, not a
business invariant. It is logged for follow-up.

**Q24. Why is `GetMyTickets` ordered by booking id?**
It is a stable creation-order history. Date ordering would need a decision about
journey date versus booking date.

**Q25. Why are passengers ordered by `BookingPassengerId` in the ticket?**
They were inserted in request order, so the output matches the request order.

**Q26. Why is the amount rounded again after the quote?**
Per-passenger fare is rounded, but multiplying by up to six passengers can
produce fractions of a cent. The final amount is rounded once more.

**Q27. What happens if TrainManagementService is down before the booking is
saved?**
The request fails with 500 and no booking is created. No compensation is needed
because no state changed yet.

**Q28. What happens if PaymentService is down after the booking is saved?**
The booking is marked `PaymentFailed`, seats are restored best effort, and the
caller gets 500. The booking remains visible in the passenger's history.

**Q29. Why are internal endpoints outside the gateway?**
They are not public API. Removing a gateway route is a simple, visible way to
prevent external access. They still require a JWT because other services call
them directly.

**Q30. What would you change first for production?**
Add a database-safe seat allocation, a retry/reconciliation mechanism for
compensation, service identity on all internal endpoints, and an ownership rule
for the PNR lookup.

**Q31. How do you prove the callback security works?**
`ReservationCallbackAuthTests.UpdatePayment_FromAuthenticatedPassengerWithoutServiceKey_Returns401`
proves a valid passenger token and no key is rejected before the service is
called. `ReservationPaymentClientTests` proves PaymentService sends both the key
and the Authorization header.

**Q32. Why is `TicketService` so large?**
It contains one cohesive workflow with many branches. Splitting it into booking,
cancellation and callback services would be possible, but it would add
indirection for a PoC. The public methods are clearly separated and tested.
