# 12 - Master Viva and Cross-Questioning

This file is written the way you should speak in a viva: short answers first,
then the follow-up an examiner is likely to ask. Every answer points to the real
code. Read the "Show me the exact code" sections so you can navigate quickly.

## 1. How to answer well

1. Give the direct answer in one sentence.
2. Name the file, class and method.
3. Explain the reason, not just the behavior.
4. If it is a limitation, say so and name the production fix.
5. Never invent a feature. If something is not implemented, say "it is not
   implemented in this version".

Useful phrases:

- "The requirement says X; the code implements Y."
- "We deliberately kept it simple because ..."
- "This is a known limitation; in production I would ..."
- "The test that proves this is ..."

## 2. Opening questions

**Q: Explain your project in one minute.**
It is an online railway reservation proof of concept built as five ASP.NET Core
applications. Four microservices own four SQL Server databases: Passenger,
Train Management, Reservation and Payment. A YARP API Gateway exposes them on
one port. A passenger registers and logs in to get a JWT, searches trains,
gets a server-side fare quote, books seats, pays, and can cancel. The system
uses JWT authorization, service keys for the internal payment callback, and
compensating actions instead of distributed transactions. The suite has 46 NUnit
tests.

**Follow-up: Why microservices instead of one application?**
The HLD requires service ownership and independent databases. Each service has
one responsibility and its own schema, so train inventory, bookings and payments
can change independently. The cost is network calls and consistency work, which
we handled with explicit compensation.

**Follow-up: Is it production-ready?**
No. It is a POC. There is no real payment gateway, no distributed transaction,
no rate limiting, and some known security limitations. Those are documented
instead of hidden.

## 3. Architecture

**Q: What are the five applications and their ports?**
API Gateway 5000, PassengerService 5001, TrainManagementService 5002,
ReservationService 5003, PaymentService 5004.

**Q: Why does the gateway exist if services are directly reachable?**
It gives a single entry point and a stable path `/gateway/...` while services
stay independent. YARP is configuration-based, so routing changes do not require
controller changes.

**Q: Does the gateway authenticate requests?**
No. It forwards the `Authorization` header unchanged; each downstream service
validates the JWT. The gateway is routing, not a security boundary.

**Follow-up: Is that a design flaw?**
It is a deliberate simplification in this POC. In production I would add rate
limiting and possibly token validation at the edge, but downstream validation
must stay regardless.

**Q: Show me the exact code responsible for the gateway.**
`ApiGateway/Program.cs` is a short YARP setup: load configuration, add reverse
proxy, map default routes, run. The six routes and four clusters are in
`ApiGateway/appsettings.json`.

**Q: Why is `/internal/...` not exposed?**
No gateway route matches `/internal`. A test sends
`/internal/trains/1/bookings/exists` to the gateway and asserts 404 plus zero
destination hits.

## 4. Database design

**Q: How many databases and tables?**
Four databases, nine tables: `Passenger`; `Train`, `Station`, `TrainClass`,
`Fare`, `Availability`; `Booking`, `BookingPassenger`; `Payment`.

**Q: Why not one shared database?**
Service ownership. A shared database would create hidden coupling, conflicting
migrations and cross-service transactions. Each service has its own DbContext and
migration history.

**Q: Why is `BookingPassenger` a separate table?**
One booking can have one to six passengers, each with a name, age and seat. That
is one-to-many, so a child table with a foreign key and cascade delete is the
normal relational model. A unique index on `(BookingId, SeatNo)` prevents two
passengers in the same booking from holding the same seat.

**Follow-up: Why does `Booking` store `FromStation` and `ToStation` as text?**
The booking is a historical record. If a train's schedule changes later, the
ticket must still show what was sold. It also avoids a cross-service foreign key,
which is impossible across databases.

**Q: Why `decimal(10,2)` for money?**
Binary floating point cannot represent decimal money exactly. `decimal` with a
fixed scale is the correct choice for currency.

**Q: Where are the integrity rules?**
In the database check constraints and unique indexes in each DbContext, and in
the services for business rules. Examples: age 1 to 120, amount greater than
zero, unique PNR, unique train number, unique payment per booking.

**Q: What indexes are missing?**
`Booking.UserId` and `Booking.TrainId` are used in queries but not indexed. It is
acceptable at POC scale; production would add them after measuring.

## 5. PassengerService

**Q: Why is PassengerService the only service that issues JWTs?**
One issuer keeps signing and validation consistent. Other services only validate
with the shared issuer, audience and key. Issuing tokens in several services
would multiply the places a key must be protected.

**Q: How are passwords stored?**
PBKDF2 with HMAC-SHA256, 100,000 iterations, a 16-byte random salt and a 32-byte
hash. Verification uses `CryptographicOperations.FixedTimeEquals`.

**Show me the exact code.**
`PassengerService/Helpers/SecurityHelper.cs`: `HashPassword` uses
`Rfc2898DeriveBytes.Pbkdf2`; `VerifyPassword` compares with `FixedTimeEquals`;
`CreateToken` builds the `UserId`, `Email` and `Role` claims.

**Q: Why not MD5 or SHA-256 alone?**
They are fast, which helps attackers. PBKDF2 is deliberately slow and salted, so
identical passwords produce different hashes and brute force is expensive.

**Q: How is Admin created?**
`AdminSeeder` runs after migration. If `Admin:Email` and `Admin:Password` are
configured and no Admin exists, it inserts one with a hashed password. If config
is missing it does nothing.

**Q: Why not seed a hard-coded password?**
A committed default password is a security hole. The developer supplies it
locally through user-secrets.

**Q: Why does login return the same message for unknown email and wrong
password?**
To avoid account enumeration. Both paths return
`"Invalid email or password."` with 401.

**Q: Why is the email compared case-insensitively?**
`PassengerRepo.GetByEmail` lowercases both sides, and registration checks
duplicates the same way. Email addresses are treated as case-insensitive
identifiers.

## 6. TrainManagementService

**Q: What does this service own?**
Trains, their station schedule, classes, fares and per-date seat availability.

**Q: Why is `Availability` per train, class and date?**
Seats are consumed per journey date. A single `SeatsAvailable` column on the
train would let one date exhaust another.

**Q: How is the fare calculated?**
`distance × baseFare × classMultiplier`, rounded to two decimals away from zero.
The LLD example gives 138 × 1.50 × 2.00 = 414.00.

**Q: Where is the quote computed?**
On the server in `TrainService.GetQuote`, not in the client. The client cannot
choose its own price.

**Q: How are seats reduced safely?**
`TrainRepo.TryReduceSeats` performs a conditional SQL update: decrement only if
the row has enough seats. It returns false when zero rows are affected, and the
service maps that to 409.

**Show me the exact code.**
`TrainManagementService/Repositories/TrainRepo.cs`, `TryReduceSeats`: an
`ExecuteUpdateAsync` with a `SeatsAvailable >= seatCount` condition.

**Q: Why is `GetSeats` using `AsNoTracking`?**
Search is read-only. No tracking avoids change-tracking overhead.

**Q: Why does search sometimes create an availability row?**
`GetOrCreateAvailability` lazily creates the row from class capacity the first
time a date is queried. It is a side effect in a supposedly read path, which is
a design trade-off: simpler first search, but a write on GET-like behavior.

**Q: Why can't a train be deleted if bookings exist?**
It would orphan historical bookings in another database. The service calls the
Reservation internal endpoint `trains/{id}/bookings/exists`; if true it returns
409.

**Follow-up: What if ReservationService is down during delete?**
The delete fails safe. We do not delete when we cannot confirm there are no
bookings.

**Q: Why are station stops validated?**
`ValidateStationSchedule` checks positive stop numbers, unique stop numbers,
non-decreasing distance and valid times. Without it, "from after to" and
nonsense schedules become possible.

## 7. ReservationService

**Q: Walk me through booking.**
Validate input and caller, fetch the train, validate class and both stations,
check the run day, request a quote, reduce seats, then save the booking and
passengers under a seat-assignment lock, then initiate payment. If payment
initiation fails, mark the booking PaymentFailed and restore seats.

**Q: Why reduce seats before saving the booking?**
To avoid selling a seat that was never held. If the save then fails, the code
restores the seats. The alternative order would create a booking with no
inventory held.

**Q: What is the `SeatAssignmentLock`?**
A `static readonly SemaphoreSlim` in `TicketService`. It serializes the
"read taken seats, assign seats, save booking" section inside one process, so two
requests cannot pick the same seat numbers.

**Follow-up: Does it work across multiple servers?**
No. It is per-process. The database unique index on `(BookingId, SeatNo)` helps
inside one booking, but two bookings in two processes can still choose the same
seat number, because seats are not globally unique per train/date. Production
would use a seat-level table or distributed lock. This is a known limitation.

**Q: How is the PNR generated?**
`"PNR" + DateTime.Now.ToString("yyMMddHHmmssfff")`, 15 digits. A unique index
prevents duplicates; a collision makes the save fail and the seats are restored.

**Q: Why is the PNR timestamp-based?**
It is human-readable and needs no extra table or sequence. The trade-off is
predictability and possible collisions under extreme concurrency.

**Q: Who can read a ticket?**
`GET /api/tickets/{pnr}` is public. The PNR acts as a bearer secret. That is a
known limitation; production would require the owner or a signed link.

**Q: Who can cancel?**
Only the owner, and Admin does not bypass ownership here. A different user gets
404, not 403, so existence is not revealed.

**Q: What happens on cancellation?**
Confirmed: refund, then restore seats strictly, then mark Cancelled.
PendingPayment: restore seats, mark Cancelled, no refund. PaymentFailed: just
mark Cancelled because seats were already restored. Cancelled: 409.

**Q: Why refund before restoring seats?**
Refund is the external money effect. If it fails, the booking stays Confirmed
with seats still held; nothing is half-cancelled. If the refund succeeds and the
restore fails, the request returns an error and the booking stays Confirmed for
reconciliation. That keeps the failure window on the safer side.

**Q: Why is cancellation not a distributed transaction?**
There is no shared transaction manager. We use compensation and ordering, and
document the remaining window. A real system would use an outbox or saga with
retries.

**Q: Why does the payment callback check a service key?**
The callback changes money-related state. A valid passenger JWT alone is not
enough; the caller must also prove it is the PaymentService. The controller
compares `X-Service-Key` with `InternalAuth:ServiceKey` using a length check and
`CryptographicOperations.FixedTimeEquals`.

**Show me the exact code.**
`ReservationService/Controllers/TicketsController.cs`, `HasValidServiceKey`, and
the check in `UpdatePayment` before calling the ticket service.

**Q: Why fail at startup if the service key is missing?**
A missing key would silently disable the security control or compare against an
empty value. `Program.cs` throws if `InternalAuth:ServiceKey` is not configured.

**Q: What happens if the callback is repeated?**
Success is idempotent when the booking is already Confirmed; failure is
idempotent when already PaymentFailed. This prevents confirming twice or
restoring seats twice.

**Q: What if the failure callback cannot restore seats?**
The booking is already marked PaymentFailed, then a 500 is returned saying the
seats could not be restored. That state needs reconciliation.

**Q: Why does `UpdatePayment` reject a Cancelled booking?**
A late callback must not turn a cancelled booking back into Confirmed or
PaymentFailed.

**Q: Why does the callback only accept `Success` or `Failed`?**
Those are the two terminal outcomes PaymentService can send. Anything else is a
400.

## 8. PaymentService

**Q: Why is payment a separate service?**
Money has a different lifecycle, audit and failure profile from bookings. It
also matches the HLD and keeps the booking database free of payment state.

**Q: Walk me through payment initiation.**
Validate booking id and amount, verify ownership, check for an existing payment,
insert a Pending payment, and return its id. The unique BookingId index catches
concurrent duplicate inserts.

**Q: Why is ownership checked before the duplicate check?**
Otherwise another passenger could learn whether a booking already has a payment
by observing 409 versus 404. The test
`Initiate_ForAnotherPassenger_Returns404BeforeDuplicateCheck` proves the
repository is never queried for the duplicate in that case.

**Q: How is ownership verified?**
PaymentService calls ReservationService
`GET /internal/bookings/{bookingId}/owner` with the caller's token. If the
returned `UserId` does not match, or the booking does not exist, the response is
404 `"Payment not found."` Admin bypasses the check.

**Follow-up: Why 404 and not 403?**
403 confirms the resource exists. 404 hides it.

**Q: Walk me through payment confirmation.**
Load the payment, verify ownership, require Pending, normalize the transaction
ref, save Success or Failed, then call the Reservation callback with the
service key and the passenger token. Return the booking status from the callback.

**Q: Why save the payment before calling Reservation?**
The payment is the source of truth for the money result. If the callback fails,
we know the payment result and can reconcile. The code returns 500 and never
claims the booking was updated.

**Follow-up: What is the failure window?**
Payment is Success but the booking may still be PendingPayment, and retrying
confirm returns 409 because the payment is no longer pending. Production would
use an outbox with retries.

**Q: What does refund do?**
It marks a successful payment Refunded and returns the result. It does not call
a real payment gateway and does not update the booking.

**Follow-up: Isn't that inconsistent with cancellation?**
During cancellation, ReservationService calls refund first, then cancels the
booking, so the booking is updated by Reservation. A direct refund call by a
passenger leaves the booking Confirmed while the payment is Refunded. That is a
known limitation; refund should be part of the cancellation flow.

**Q: Why can a non-pending payment not be confirmed?**
Status is one-way: Pending → Success or Failed; Success → Refunded. Allowing
re-confirmation would corrupt the audit trail.

**Q: Why is the transaction reference trimmed and limited to 40 characters?**
Whitespace is not meaningful, and the column is `nvarchar(40)`. Validation gives
a clean 400 instead of a database error.

**Q: Why are Admins allowed to read payments?**
`EnsureOwnership` returns immediately for role Admin. That supports support and
audit use cases. It is a policy choice in this POC.

## 9. Security and authorization

**Q: How is a JWT validated?**
Each service sets `MapInboundClaims = false`, uses `RoleClaimType = "Role"`, and
validates issuer, audience, lifetime and signing key. The token lifetime is 120
minutes. No custom `ClockSkew` is set, so the framework default of five minutes
applies.

**Q: Why disable inbound claim mapping?**
Otherwise `Role` might be remapped to a long Microsoft URI and
`[Authorize(Roles = "Admin")]` would fail. Explicit claim names keep the
contract.

**Q: What are the three latest security fixes?**
One, the Reservation payment-update callback now requires a service key in
addition to a JWT. Two, PaymentService refund verifies booking ownership.
Three, payment initiation verifies ownership before the duplicate check.

**Q: What is not protected by the service key?**
The Reservation internal endpoints (`bookings/exists` and `bookings/{id}/owner`)
require a JWT but not a service key. They are not routed through the gateway, but
any valid JWT that can reach the port can call them. Production would use a
service key or mTLS there too.

**Q: Where is validation implemented?**
Three layers: DTO annotations and controller model state, service-level business
rules with explicit status codes, and database constraints as the last guard.

**Q: Give an example of each layer.**
`[Required]` on DTO fields; `ValidateBookRequest` enforcing 1 to 6 passengers and
a non-past date; `CK_BookingPassenger_Age` enforcing 1 to 120 in SQL Server.

**Q: Why is the JWT signing key in `appsettings.json` a problem?**
The tracked value is a predictable development placeholder, and all four
services share it. Startup rejects only a missing key, not the placeholder, so
unless the developer overrides it, anyone with the source can mint tokens. It
must be overridden through user-secrets or a secret store, rejected at startup
in production, and rotated for shared environments.

**Q: What are the other main security limitations?**
Public ticket lookup by PNR, no rate limiting or lockout, no refresh or
revocation, no HTTPS enforcement in local config, and Admin seeding depends on
configuration.

## 10. Failure handling and concurrency

**Q: What happens if TrainManagementService is down during booking?**
The typed HTTP client has a 10-second timeout. The failure surfaces as a
downstream exception, no booking is created, and the API returns an error. The
global middleware formats it.

**Q: What if PaymentService is down during booking?**
The booking is saved, then marked PaymentFailed, seats are restored best-effort,
and a 500 explains exactly that. No email is sent.

**Q: What if ReservationService is down during payment confirmation?**
The payment result is saved, the API returns 500 saying the booking update
failed, and the response does not claim success.

**Q: What if two users try to book the last seat?**
The conditional seat update lets only one succeed; the other gets 409. This is
enforced in the database, not by a read-then-write check.

**Q: What if two users book different seats at the same moment?**
Seat number assignment is serialized by the in-process semaphore. Across
processes it is not fully safe; see the limitation above.

**Q: What if two payment initiations race?**
Both may pass the early duplicate check, but the unique BookingId index allows
only one insert. The loser catches `DbUpdateException` and returns 409.

**Q: What if two failure callbacks arrive?**
The first marks PaymentFailed and restores seats; the second sees PaymentFailed
and returns idempotently without restoring again.

**Q: What if an email fails?**
`SendEmailSafeAsync` catches and logs. Email is a side effect and must not roll
back a booking.

## 11. Testing

**Q: How many tests and what kinds?**
46 executed, all passing. Most are unit tests with Moq. There is one gateway
configuration test and two in-process gateway proxy tests using
`WebApplicationFactory`. They do not use a live database.

**Q: What is the most important test?**
A few: `BookTicket_WhenPaymentInitiationFails_MarksPaymentFailedAndRestoresSeats`
for compensation; `Initiate_ForAnotherPassenger_Returns404BeforeDuplicateCheck`
for the ownership-before-duplicate fix; and the callback auth test for the
service key.

**Q: How do you test authorization if controllers are called directly?**
`TrainAuthorizationTests` reads the `AuthorizeAttribute` with reflection, and the
gateway test proves header forwarding. We do not run the full ASP.NET auth
pipeline in the service unit tests. That is a coverage gap and I say so.

**Q: Why `MockBehavior.Strict` in some fixtures?**
It turns an unexpected repository call into a failure, which is useful in small,
well-defined flows such as register and seeding.

**Q: Why `Assert.Multiple`?**
To report every failed field in one run instead of stopping at the first.

## 12. The ten required questions

### 12.1 "Why did you implement it this way?"

**Answer:** Because the HLD requires four independently owned services and
approved contracts, so I followed the required layering
(controller → service → repository → EF Core) and kept cross-service effects
explicit with compensation instead of adding a transaction manager. That keeps
the POC within the approved design and makes every failure path visible.

**Follow-up: Would you change it now?**
For production, yes: add an outbox, a real payment gateway, service-key auth on
all internal endpoints, and stronger seat allocation.

### 12.2 "Why did you create this table/column?"

Pick any example and answer with the requirement:

- `BookingPassenger`: one booking has 1-6 passengers, each with a seat; it is a
  one-to-many relationship. The unique `(BookingId, SeatNo)` index protects seat
  uniqueness inside a booking.
- `Availability`: availability is per train, class and journey date; storing it
  per date prevents one date from consuming another.
- `Payment.BookingId` (unique): one payment per booking, and the unique index is
  the concurrency guard.
- `Booking.PNR`: a human-readable identifier for lookup; the unique index makes
  it a real key.
- `Booking.FromStation`/`ToStation`: historical snapshot, since the schedule can
  change after the sale.

**Follow-up: Why not a foreign key between services?**
Cross-database foreign keys are impossible by design. We store the id and treat
the owning service as the authority.

### 12.3 "Why is this method asynchronous?"

**Answer:** Because it performs I/O: EF Core queries and saves, and HTTP calls to
other services. Async frees the thread while waiting instead of blocking it, so
the API can serve more requests with the same threads. I propagate `async`/`await`
all the way up and never call `.Result`.

**Follow-up: Where is the exact boundary?**
Repository methods call EF Core async APIs; typed clients call
`SendAsync`; controllers await the service. The 10-second `HttpClient` timeout
bounds the network wait.

### 12.4 "Why is this interface required?"

**Answer:** `ITicketService`, `IBookingRepo`, `ITrainClient`, `IPaymentClient`
and `IEmailSender` separate the contract from the implementation. DI resolves
them, tests replace them with Moq, and the service does not depend on concrete
HTTP or SMTP details. In this project the main concrete benefit is testability
and clean layering.

**Follow-up: Is that only for tests?**
No, it also lets the composition root choose implementations and keeps
controllers thin. But you are right that in a small POC, testability is the
largest practical benefit.

### 12.5 "Why this lifetime?"

**Answer:** Repositories and services are scoped, one instance per request,
because they depend on the scoped DbContext and `IHttpContextAccessor`. The
registered `HttpClient` types are transient clients over a pooled handler, which
is the recommended pattern. The seat semaphore is static because it must be
shared by all requests in the process.

**Follow-up: What would happen if the DbContext were singleton?**
It is not thread-safe, change tracking would leak across requests, and its
lifetime would exceed the request scope. That is why scoped is required.

### 12.6 "Where is this validation implemented?"

**Answer:** In three places. DTO data annotations and model state at the
boundary; service methods for business rules, which throw `ApiException` with
the correct status and message; and database check constraints and unique
indexes as the final guard. For example, 1-6 passengers is in
`ValidateBookRequest`, while age 1-120 is also a check constraint.

**Follow-up: Why repeat it?**
The API layer gives a friendly error; the database protects against other
writers and races. Defense in depth.

### 12.7 "What happens if another service fails?"

**Answer:** It depends on the step.

- Train fails during booking: booking never starts; error returned.
- Payment initiation fails after save: booking becomes PaymentFailed, seats are
  restored best-effort, 500 with an explicit message.
- Reservation fails during payment confirmation: payment result is saved, 500,
  and the booking may remain PendingPayment for reconciliation.
- Refund fails during cancellation: seats are not restored and the booking stays
  Confirmed.
- Reservation fails during train delete: delete fails safe.

**Follow-up: Do you retry automatically?**
No. There is no retry or outbox. That is a production improvement.

### 12.8 "What happens if two users do the same operation simultaneously?"

**Answer:** For seat reduction, the database conditional update guarantees only
one succeeds and the other gets 409. For payment initiation, the unique
`BookingId` index allows one insert and the loser gets 409. For duplicate
callbacks, idempotent status checks prevent double processing. Seat-number
assignment is serialized only within one process by the semaphore; across
processes it is a known gap.

**Follow-up: So is the booking flow fully safe?**
Inventory is safe because of the database update. Seat labels are not globally
coordinated across instances. I would fix that with a seat table or a
distributed lock.

### 12.9 "What are the limitations?"

**Answer:** No real payment gateway; no distributed transaction; direct passenger
refund can leave the booking Confirmed; PNR lookup is public; internal endpoints
have JWT but no service key; in-process seat lock; no retries/outbox; no rate
limiting, lockout, refresh or revocation; the JWT key is a shared development
placeholder; search has a write side effect; bookings lack UserId/TrainId
indexes. The guides list each with its production fix.

### 12.10 "Show me the exact code responsible."

Use these as your map:

| Claim | File and member |
|---|---|
| Booking flow | `ReservationService/Services/TicketService.cs`, `BookTicket` (line 54) |
| Payment failure compensation | same file, lines 133-157 |
| Callback idempotency | same file, `UpdatePayment` (line 252) |
| Service-key gate | `ReservationService/Controllers/TicketsController.cs`, `HasValidServiceKey` |
| Service-key startup guard | `ReservationService/Program.cs`, lines 37-40 |
| Payment ownership | `PaymentService/Services/PaymentService.cs`, `EnsureOwnership` (line 180) |
| Ownership before duplicate | same file, `Initiate` lines 42-49 |
| Callback with service key | `PaymentService/Clients/ReservationClient.cs`, `SendPaymentUpdate` |
| Conditional seat update | `TrainManagementService/Repositories/TrainRepo.cs`, `TryReduceSeats` |
| Fare formula | `TrainManagementService/Services/TrainService.cs`, `GetQuote` (line 321) |
| JWT creation | `PassengerService/Helpers/SecurityHelper.cs`, `CreateToken` |
| Password hashing | same file, `HashPassword` and `VerifyPassword` |
| Gateway routes | `ApiGateway/appsettings.json`, `ReverseProxy` section |
| Test inventory | `Railway.Tests/`, 46 executed tests |

## 13. Cross-questioning chains

Examiners often continue with "then what?" Use these prepared chains.

### Chain 1: seat concurrency

1. "How do you prevent overselling?" → Conditional SQL update.
2. "Show me." → `TryReduceSeats` with `SeatsAvailable >= seatCount`.
3. "What if two requests reduce simultaneously?" → One update affects one row,
   the other zero rows and gets 409.
4. "What about seat numbers?" → In-process semaphore plus a unique index inside
   a booking.
5. "Two servers?" → Not safe; known limitation.
6. "How would you fix it?" → Seat-level rows, distributed lock, or a unique
   constraint on train, date, class and seat.

### Chain 2: payment

1. "What if payment is confirmed twice?" → Second confirm sees non-Pending and
   returns 409.
2. "What if the callback arrives twice?" → Idempotent success and failure paths.
3. "What if the callback is forged?" → It needs a valid JWT and the service key.
4. "Who holds the service key?" → Reservation and Payment configuration, same
   value, fail-fast if missing.
5. "What if the key leaks?" → Rotate it; in production use a secret store and
   mTLS.
6. "What if the callback fails?" → Payment says 500; payment is saved; booking
   may lag and needs reconciliation.

### Chain 3: cancellation

1. "What statuses can be cancelled?" → Confirmed, PendingPayment, PaymentFailed.
2. "What does each do?" → Refund+restore, restore, nothing but cancel.
3. "Why no refund for PendingPayment?" → No successful payment exists.
4. "Why no restore for PaymentFailed?" → Seats were already restored.
5. "What if refund succeeds but restore fails?" → Booking stays Confirmed and an
   error is returned for reconciliation.
6. "What if the user retries cancel after refund succeeded but restore failed?"
   → `RefundAsync` treats the 409 "already refunded" as success and continues,
   so the retry attempts the seat restore again; it does not refund twice.

## 14. Rapid-fire questions

| Question | Short answer |
|---|---|
| Why DTOs instead of entities? | Contract stability, no leakage of navigation properties, separate validation. |
| Why `[ApiController]`? | Automatic model validation and 400 responses, binding conventions. |
| Why `IHttpContextAccessor`? | Read the caller's claims and token without passing them through every signature. |
| Why `MapInboundClaims = false`? | Keep `Role` and `UserId` claim names exactly as issued. |
| Why `AsNoTracking`? | Read-only queries do not need tracking. |
| Why `ExecuteUpdateAsync`? | One atomic conditional update without loading the entity. |
| Why `DbUpdateException` handling? | Unique index races must become 409, not 500. |
| Why check constraints? | Last line of defense at the data layer. |
| Why cascade delete on passengers? | A passenger row has no meaning without its booking. |
| Why string statuses? | Readable in the database and the API; low cardinality. |
| Why not an enum in the DB? | Simpler migrations and readable values; check constraints limit the set. |
| Why YARP? | Configuration-based .NET reverse proxy, no extra infrastructure. |
| Why six routes? | Grouped by resource: passenger, train, fare, seats, reservation, payment. |
| Why no gateway auth? | Downstream services validate; the gateway only routes. |
| Why 404 for other users' resources? | Do not reveal existence. |
| Why 409? | The request conflicts with current state (duplicate, wrong status, no seats). |
| Why 400 vs 422? | The project consistently uses 400 for validation. |
| Why a global exception middleware? | One error shape `{ message }`; services stay free of try/catch formatting. |
| Why does it not catch 401/403/400 binding? | Those are produced by the framework before the middleware runs. |
| Why best-effort restore? | The primary error must still be reported; restore failure is logged. |
| Why strict restore? | Cancellation must not silently lose inventory. |
| Why email best-effort? | Email failure must not undo a booking. |
| Why is SMTP config in appsettings? | Local POC convenience; production uses a secret store. |
| Why 120-minute tokens? | Simple POC lifetime; no refresh token. |
| Why no refresh token? | Not in the approved POC scope; re-login is required. |
| Why PBKDF2 and not Argon2? | Built into .NET, no extra dependency; Argon2 would be a production upgrade. |
| Why is the Admin seeded? | To bootstrap the system without a manual SQL insert. |
| Why does the seeder not overwrite? | Idempotent startup; it only inserts when no Admin exists. |
| Why `DateOnly` for journey dates? | A journey is a calendar date, not an instant. |
| Why `DateTime` for departure? | The train schedule includes times of day. |
| Why are times stored as `TimeSpan`? | Station times are durations from midnight, not dates. |
| Why a `decimal` quote? | Money must be exact. |
| Why round away from zero? | Standard commercial rounding; consistent with the LLD example. |
| Why a static semaphore? | One lock per process, shared across requests. |
| Why not lock the whole method? | Only seat assignment needs it; reduce and payment calls should not be serialized. |
| Why is PNR public? | Simplification; documented limitation. |
| Why is there no pagination? | POC scope; `mine` returns all bookings. |
| Why no cancellation of pending payment? | Not implemented; documented. |
| Why no timeout for pending payments? | Not implemented; production cleanup job needed. |
| Why is `GetBookingOwner` internal? | Only services need it; not part of the public API. |
| Why is `bookings/exists` internal? | Train deletion needs it; passengers do not. |
| Why does Reservation call Train with the passenger token? | Train endpoints require authentication; forwarding preserves the caller identity. |
| Why does Payment call Reservation with both headers? | The callback needs a user JWT and the service key. |
| Why did the callback test not use the HTTP pipeline? | It is a controller unit test; it proves the in-method key check, not the filter. |
| Why does the gateway test set env vars? | To point YARP clusters at a local echo server without editing config. |
| Why `[NonParallelizable]`? | Process-wide environment variables are shared. |
| Why no live DB test? | The suite is unit-focused; live checks were manual and reported separately. |
| Is the system ACID across services? | No. Each database is ACID; cross-service consistency is compensating, not transactional. |
| What is the biggest architectural risk? | Cross-service consistency windows and the in-process seat lock. |
| What would you do with two more weeks? | Outbox/retries, real payment gateway, seat-level allocation, service-key on all internal endpoints, rate limiting. |

## 15. How to handle a question you cannot answer

Say: "I am not certain about that detail. What I can verify from the code is
[fact]. I would check [file] before claiming more." That is safer than inventing
an answer. Examiners accept honest limits; they do not accept fabricated
features.

## 16. Closing statement

"Our project implements the approved HLD end to end: registration and JWT
login, Admin train and fare setup, search and quoting, booking with seat
inventory, payment success and failure, cancellation with refund and seat
restoration, and gateway routing. We strengthened the callback and payment
ownership after a security review. The 46 tests cover the main paths and the
security fixes. The remaining gaps are documented, not hidden."
