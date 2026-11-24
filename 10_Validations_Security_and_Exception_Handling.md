# 10 - Validations, Security and Exception Handling

This file inventories every validation that exists, where it runs, what it
returns, and which security controls are real. It also lists the gaps plainly.
The test suite is mocked; live HTTP behavior is called out separately where it
matters.

## 1. Three layers of validation

| Layer | What it does | Where |
|---|---|---|
| Framework | JSON binding, route constraints (`{id:int}`), automatic 400 for malformed models, JWT authentication | ASP.NET Core |
| Application | Business rules, role rules, ownership, state transitions | Services and controllers |
| Database | Final invariants: unique keys, check constraints, FK/cascade | SQL Server + EF Core |

Why all three:

- Framework validation rejects malformed input cheaply.
- Application validation produces clear messages and enforces cross-service
  rules (ownership, availability, state).
- Database validation protects against race conditions and future code mistakes.

The application layer is not a substitute for the database layer. For example,
two concurrent bookings both pass the "enough seats" read, so the actual decrement
is a conditional SQL update.

## 2. PassengerService validation inventory

| # | Rule | Location | Status / message | Why |
|---|---|---|---|---|
| 1 | Full name, email, password present | `Services/AccountService.cs:28-34` | 400 `"Name, email and password are required."` | Empty identity is unusable |
| 2 | Full name ≤ 100 after trim | `AccountService.cs:39-40` | 400 `"Name cannot be longer than 100 characters."` | Matches `nvarchar(100)` |
| 3 | Email ≤ 100 and valid mailbox format | `AccountService.cs:41-42`; `SecurityHelper.IsValidEmail` (`Helpers/SecurityHelper.cs:59-70`) | 400 `"Email is not valid."` | Prevents junk identity and DB overflow |
| 4 | Password ≥ 8, upper, lower, digit, special | `AccountService.cs:43-44`; `SecurityHelper.IsStrongPassword` (`72-81`) | 400 with the full rule | Basic credential strength |
| 5 | Email not already registered | `AccountService.cs:46-47` | 400 `"Email is already registered."` | One account per email |
| 6 | Concurrent duplicate email | `AccountService.cs:60-67` + unique index | 400 `"Email is already registered."` | The unique index is the real guard |
| 7 | Login email and password present | `AccountService.cs:74-75` | 400 `"Email and password are required."` | Avoid a pointless DB/verify |
| 8 | Known email and correct password | `AccountService.cs:77-79` | 401 `"Invalid email or password."` | Same message for both avoids account enumeration |
| 9 | Role cannot be chosen by the client | `AccountService.cs:50-58` | Always `"Passenger"` | No privilege escalation at registration |
| 10 | Admin seed email/password present | `Helpers/AdminSeeder.cs:30-34` | Logs warning, skips seeding | A missing secret must not create an Admin with an empty password |
| 11 | Admin seed email unused | `AdminSeeder.cs:36-40` | Logs warning, skips seeding | Do not overwrite an existing account |
| 12 | One Admin only | `AdminSeeder.cs:24-25` via `PassengerRepo.AdminExists` | Skips if any Admin exists | Startup idempotency |

Nuance not implemented:

- Registration stores the email with its original case. `PassengerRepo.GetByEmail`
  lowercases both sides in the query (`Repositories/PassengerRepo.cs:23-27`).
  Case-insensitive uniqueness at the database level depends on the column
  collation (SQL Server's default is typically case-insensitive), but the code
  does not normalize the stored value. A production version should normalize on
  write and add a normalized unique index.
- The Admin seed password is not checked against the registration password
  policy. It is a configuration secret, not a user-chosen password.

## 3. TrainManagementService validation inventory

### 3.1 Trains

| Rule | Location | Status / message |
|---|---|---|
| TrainNo/Name/Source/Destination required, trimmed, length-limited | `TrainService.Required` (`Services/TrainService.cs:394-402`) | 400 `"{field} is required."` / `"{field} cannot exceed N characters."` |
| RunDays non-empty and valid days | `NormalizeRunDays` (`404-420`) | 400 `"RunDays is required."` / `"Invalid run day: X."` |
| Source ≠ Destination | `ValidateTrainDetails` (`386-389`) | 400 `"Source and Destination must be different."` |
| Distance > 0 | `ValidateTrainDetails` (`390-391`) | 400 `"Distance must be greater than zero."` |
| TrainNo unique | `57-74` (add), `93-104` (update) | 409 `"A train with this TrainNo already exists."` |
| Nested stations: stop numbers unique | `ValidateStationSchedule` (`446-448`) | 409 `"StopNumber must be unique per train."` |
| Nested stations: stop 1 required and equals source | `450-453` | 400 `"Station with StopNumber 1 (the source) is required."` / `"Station with StopNumber 1 must be the train source."` |
| Nested stations: distance strictly increases | `455-460` | 400 `"Station distance must increase with StopNumber."` |
| Nested classes: valid code, capacity > 0, unique | `ValidateClasses`, `ValidateClass` (`463-477`) | 400 invalid/capacity; 409 `"ClassCode must be unique per train."` |
| Update: existing stop 1 must match new source | `93-122` | 400 `"Station with StopNumber 1 must be the train source."` |
| Delete: no bookings, guarded by ReservationService | `124-144` | 409 `"Train has bookings and cannot be deleted."`; 500 if Reservation unavailable (fail safe) |

Not implemented:

- No check that departure is before arrival.
- No check that station times increase with stop number.
- Update ignores nested station/class lists (`93-122`).

### 3.2 Stations and classes added separately

| Rule | Location | Status / message |
|---|---|---|
| Station name required, ≤ 50; stop > 0; distance ≥ 0 | `BasicValidateStation` (`479-489`) | 400 |
| First station must be stop 1 | `491-496` | 400 `"The first station must have StopNumber 1 (the source)."` |
| Stop number unique per train | `498-499` | 409 `"StopNumber must be unique per train."` |
| Stop 1 name equals train source | `501-503` | 400 |
| Distance ordering against every existing station | `505-511` | 400 `"Station distance must increase with StopNumber."` |
| Class code valid, capacity > 0 | `472-477` | 400 |
| Class unique per train | `182-196` | 409 `"This class already exists for the train."` |

Not implemented: duplicate station names on the same train are not rejected.
Search uses the first match, so two stations with the same name are ambiguous.

### 3.3 Fares

| Rule | Location | Status / message |
|---|---|---|
| Train exists | `269-271`, `296-299` | 404 `"Train not found."` |
| Class valid and present on the train | `272-275`, `300-303` | 400 invalid code; 404 `"Train class not found."` |
| BaseFare > 0 | `276-277`, `304-305` | 400 `"BaseFare must be greater than zero."` |
| ClassMultiplier > 0 | `278-279`, `306-307` | 400 `"ClassMultiplier must be greater than zero."` |
| One fare per train+class | `281-282`, `309-311` | 409 `"A fare for this train and class already exists."` |

### 3.4 Search and quote

| Rule | Location | Status / message |
|---|---|---|
| From and To required | `TrainService.Search` (`200-201`) | 400 `"From and To are required."` |
| From ≠ To | `202-203` | 400 `"From and To must be different."` |
| Date not in the past (local today) | `204-205` | 400 `"Journey date cannot be in the past."` |
| From station exists somewhere | `209-215` | 404 `"Station not found: X."` |
| To station exists somewhere | `211-217` | 404 `"Station not found: X."` |
| From before To when a shared train exists | `223-231` | 400 `"From station must come before To station."` |
| Quote: train exists | `321-323` | 404 |
| Quote: class valid | `324`, `429-435` | 400 `"Invalid class code: X."` |
| Quote: fare exists | `326-327` | 404 `"Fare not found for this train and class."` |
| Quote: From/To present and on train | `FindStation` (`560-568`) | 400 `"{role} station is required."`; 404 `"{role} station not found on this train."` |
| Quote: From before To | `332-333` | 400 |

### 3.5 Seats

`ValidateSeatRequest` (`514-529`):

| Rule | Status / message |
|---|---|
| Train exists | 404 `"Train not found."` |
| Class code valid | 400 `"Invalid class code: X."` |
| Class exists on train | 404 `"Train class not found."` |
| Date not before local today | 400 `"Journey date cannot be in the past."` |
| Train runs on date | 400 `"Train does not run on the selected date."` |
| SeatCount 1-6 | 400 `"SeatCount must be between 1 and 6."` |

Reduce and restore:

- `ReduceSeats`: conditional update; 0 rows affected → 409
  `"Not enough seats available."`.
- `RestoreSeats`: availability must exist → 404
  `"Seat availability not found."`; restoring beyond total → 409
  `"Seats cannot be restored beyond total seats."`.

## 4. ReservationService validation inventory

### 4.1 Booking

`ValidateBookRequest` (`Services/TicketService.cs:365-391`) runs before any
network call:

| Rule | Status / message |
|---|---|
| User id > 0 (`RequireUser`) | 401 `"User identity is missing."` |
| TrainId > 0 | 400 `"Valid TrainId is required."` |
| Class present | 400 `"Class is required."` |
| From present | 400 `"FromStation is required."` |
| To present | 400 `"ToStation is required."` |
| From ≠ To | 400 `"FromStation and ToStation must be different."` |
| Date not before UTC today | 400 `"JourneyDate cannot be in the past."` |
| 1-6 passengers | 400 `"A booking must have between 1 and 6 passengers."` |
| Passenger name present | 400 `"Passenger name is required."` |
| Name ≤ 100 trimmed | 400 `"Passenger name cannot exceed 100 characters."` |
| Age 1-120 | 400 `"Passenger age must be between 1 and 120."` |

After loading the train:

| Rule | Location | Status / message |
|---|---|---|
| Train exists | `64-66` | 404 `"Train not found."` |
| Class exists on train, case-insensitive | `68-71` | 400 `"Class is not available on this train."` |
| From station on train | `73-74` | 400 `"FromStation was not found on this train."` |
| To station on train | `75-76` | 400 `"ToStation was not found on this train."` |
| From stop < To stop | `78-79` | 400 `"From station must come before To station."` |
| Runs on date | `81-82`, `399-405` | 400 `"Train does not run on the selected date."` |
| Quote positive and valid | `84`, `419-438` | Downstream 400/404 preserved; otherwise 500 |
| Seats can be reduced | `88`, `440-469` | 409 `"Not enough seats available."` |
| Seat save succeeds | `103-131` | 500 and best-effort restore |
| Payment initiation succeeds | `133-157` | 500, mark `PaymentFailed`, best-effort restore |

Defense in depth: Reservation checks 1-6 passengers and the seat endpoints check
1-6 again. A direct call to Train cannot bypass the limit.

Order note: local validation runs before the train lookup, and the quote runs
before seat reduction. This is the actual order in the code.

### 4.2 Ticket reads

| Rule | Location | Status / message |
|---|---|---|
| PNR present after trim | `GetTicket` (`175-179`) | 400 `"PNR is required."` |
| Booking exists | `181-182` | 404 `"Booking not found."` |
| User present for "mine" | `187-189` | 401 |
| Cancel: user present | `196` | 401 |
| Cancel: PNR present | `198-200` | 400 |
| Cancel: booking exists | `202-203` | 404 |
| Cancel: owner | `205-207` | 404 `"Booking not found."` (hides existence) |
| Cancel: not already cancelled | `209-210` | 409 `"Booking is already cancelled."` |
| Cancel: known status branch | `215-233` | 409 for unknown status |

The PNR read is public and does not check ownership. This is an intentional LLD
behavior and a privacy limitation.

### 4.3 Payment callback

`UpdatePayment` (`252-315`):

| Rule | Status / message |
|---|---|
| BookingId > 0 | 400 `"Valid BookingId is required."` |
| PaymentStatus `Success` or `Failed` (case-insensitive, trimmed) | 400 `"PaymentStatus must be Success or Failed."` |
| Booking exists | 404 `"Booking not found."` |
| Booking not cancelled | 409 `"Booking is already cancelled."` |
| Success: already confirmed | 200 idempotent |
| Success: must be PendingPayment | 409 `"Booking cannot be confirmed from status X."` |
| Failure: already PaymentFailed | 200 idempotent, no second restore |
| Failure: must be PendingPayment | 409 `"Booking cannot be failed from status X."` |
| Failure: seats must restore | 500 `"Booking was marked PaymentFailed but the reserved seats could not be restored."` |

Controller-level service authentication (`TicketsController.cs:56-76`):

| Rule | Status |
|---|---|
| JWT valid | Framework 401 |
| `X-Service-Key` non-empty and equal in constant time | 401 `"Service authentication is required."` |

### 4.4 Internal endpoints

| Rule | Location | Status |
|---|---|---|
| `[Authorize]` at class level | `InternalController.cs:12` | 401 without JWT |
| Booking id > 0 | `TicketService.cs:324-325` | 400 |
| Booking exists | `327-328` | 404 |
| Train existence check | `HasBookingsForTrain` | No train-id validation; returns false for unknown |

Any valid JWT can call these endpoints directly on port 5003. There is no
service key or role requirement. That is a known gap.

## 5. PaymentService validation inventory

| Rule | Location | Status / message |
|---|---|---|
| Initiate: BookingId > 0 | `Services/PaymentService.cs:37-38` | 400 `"BookingId is required."` |
| Initiate: Amount > 0 | `39-40` | 400 `"Amount must be greater than zero."` |
| Initiate: caller identity | `167-178` | 401 `"Authentication is required."` |
| Initiate: booking ownership before duplicate | `44-45` | 500 if Reservation down; 404 `"Payment not found."` if not owner |
| Initiate: no existing payment | `47-49` | 409 `"A payment already exists for this booking."` |
| Initiate: unique-index race | `58-66` | 409 (broad catch) |
| Confirm: PaymentId > 0 | `78-79` | 400 `"PaymentId is required."` |
| Confirm: payment exists | `81-82` | 404 `"Payment not found."` |
| Confirm: ownership | `84-85` | 404 / 500 |
| Confirm: status Pending | `87-88` | 409 `"Only pending payments can be confirmed."` |
| Confirm: transaction ref ≤ 40 | `90`, `202-210` | 400 `"TransactionRef cannot exceed 40 characters."` |
| Get: payment exists and ownership | `122-128` | 404 |
| Refund: BookingId > 0 | `142-143` | 400 |
| Refund: payment exists | `145-146` | 404 `"Payment not found."` |
| Refund: ownership | `148-149` | 404 / 500 |
| Refund: not already refunded | `151-152` | 409 `"Payment has already been refunded."` |
| Refund: only Success | `153-154` | 409 `"Only a successful payment can be refunded."` |
| Ownership: Admin bypass, passenger match | `180-200` | 404 `"Payment not found."` |
| Callback response valid | `Clients/ReservationClient.cs:94-96` | Wrapped as unavailable |

Not implemented: the amount is not checked against the booking amount, and the
`confirm` result (`IsSuccess`) is supplied by the caller. Both are simulation
gaps.

## 6. Database-level validation

A full schema is in `02_Database_Design.md`. The application-independent
invariants are:

| Table | Check constraints | Unique indexes |
|---|---|---|
| Passenger | (none) | Email |
| Train | Distance > 0; Source ≠ Destination | TrainNo |
| Station | StopNumber > 0; DistanceFromSource ≥ 0 | (TrainId, StopNumber) |
| TrainClass | SeatCapacity > 0; ClassCode in list | (TrainId, ClassCode) |
| Fare | BaseFare > 0; ClassMultiplier > 0; Class in list | (TrainId, Class) |
| Availability | TotalSeats > 0; SeatsAvailable ≥ 0; SeatsAvailable ≤ TotalSeats; Class in list | (TrainId, JourneyDate, Class) |
| Booking | UserId > 0; TrainId > 0; PNR length > 0; Class in list; From ≠ To; Amount > 0; Status in list | PNR |
| BookingPassenger | Age 1-120; SeatNo length > 0 | (BookingId, SeatNo) |
| Payment | BookingId > 0; Amount > 0; Status in list | BookingId |

Why both app and DB rules: app rules give good messages; DB rules survive bugs,
races and manual SQL. The constraints are not a replacement for authorization.

## 7. Identity, JWT and roles

### 7.1 Token issuance

`SecurityHelper.CreateToken` (`PassengerService/Helpers/SecurityHelper.cs:33-57`):

- Algorithm: HS256 symmetric.
- Claims: `UserId` (string number), `Email`, `Role`.
- Issuer and audience from configuration.
- Expiry from `Jwt:ExpiryMinutes`, default 120 minutes.
- No `jti`, no refresh token, no token version.

### 7.2 Token validation

All four services use the same settings:

- `ValidateIssuer`, `ValidateAudience`, `ValidateLifetime`,
  `ValidateIssuerSigningKey` all true.
- `MapInboundClaims = false` preserves the claim names.
- `RoleClaimType = "Role"` makes role authorization work.
- `RequireHttpsMetadata = false` (there is no HTTPS endpoint anyway).

Default clock skew is five minutes because no `ClockSkew` is set in the services.
A token may therefore be accepted slightly after its nominal expiry. The test
configuration sets zero skew, but the running services do not.

### 7.3 Authorization matrix

| Endpoint group | Anonymous | Any JWT | Passenger | Admin |
|---|---|---|---|---|
| Register, login | yes | yes | yes | yes |
| Train list/search/get | yes | yes | yes | yes |
| Fare quote | no | yes | yes | yes |
| Seat check | yes | yes | yes | yes |
| Seat reduce/restore | no | yes | yes | yes |
| Book, my tickets, cancel | no | no | yes | no (403) |
| Ticket read by PNR | yes | yes | yes | yes |
| Payment initiate/get/refund | no | yes | yes | yes |
| Payment confirm | no | no | yes | no (403) |
| Payment callback | no | + service key | — | — |
| Train/station/class/fare writes | no | no | no | yes (403 for passenger) |
| Internal owner/existence | no | yes (direct port) | yes | yes |

"Any JWT" includes an Admin token and a Passenger token. This is broader than
the endpoint may need; the gaps are listed in section 12.

### 7.4 Passwords

- PBKDF2 (RFC 2898) with HMAC-SHA256.
- 100,000 iterations.
- 32-byte derived hash.
- 16-byte cryptographically random salt per user.
- Hash and salt stored as `varbinary`.
- Verification uses `CryptographicOperations.FixedTimeEquals`.

Not implemented: pepper, password history, breach check, reset flow, lockout,
MFA.

## 8. Ownership checks

### 8.1 Booking cancellation

`CancelTicket` compares the booking's `UserId` with the JWT user id and returns
404 on mismatch (`TicketService.cs:205-207`).

### 8.2 Payment operations

`EnsureOwnership` (`PaymentService.cs:180-200`) is called by initiate, confirm,
get and refund:

```text
if role == Admin (case-insensitive) -> allow
call GET /internal/bookings/{id}/owner with the caller's JWT
owner missing or different -> 404 "Payment not found."
Reservation unavailable -> 500
```

Why ownership is checked on initiate before the duplicate check: otherwise the
409 duplicate response would confirm the existence of another passenger's
payment.

Why 404 and not 403: do not reveal that a resource exists to someone who cannot
access it.

### 8.3 What ownership does not cover

- Booking read by PNR is public.
- Internal owner/existence endpoints return data to any valid JWT.
- Seat reduce/restore has no booking ownership concept.
- Direct refund changes payment state but not the booking (see section 12).

## 9. Service-to-service authentication

### 9.1 The callback

Only the Reservation `payment-update` callback has a dedicated service credential:

- Header: `X-Service-Key`.
- Expected value: `InternalAuth:ServiceKey`.
- Sent by `PaymentService/Clients/ReservationClient.cs:84-85`.
- Compared by `TicketsController.HasValidServiceKey`
  (`TicketsController.cs:66-76`) using UTF-8 bytes, an equal-length check and
  `CryptographicOperations.FixedTimeEquals`.
- A JWT is still required (`[Authorize]`), because the callback needs an identity
  and an email claim.
- Missing/wrong key or no JWT → 401 before the service is called.

Both ReservationService and PaymentService fail at startup if
`InternalAuth:ServiceKey` is missing
(`ReservationService/Program.cs:37-40`, `PaymentService/Program.cs:38-41`).
This prevents a service from running with a broken callback contract.

Why the key is needed even though the JWT is valid: PaymentService forwards the
passenger's token. Without a service key, any authenticated passenger who learns
the callback URL could post a status change.

Constant-time comparison matters because a naive `==` can leak length/prefix
information through timing. The cost is negligible here.

### 9.2 What is not key-protected

- `GET /internal/bookings/{id}/owner` requires only a JWT.
- `GET /internal/trains/{id}/bookings/exists` requires only a JWT.
- `POST /api/seats/reduce` and `/restore` require only a JWT.
- The TrainService → Reservation internal call uses an Admin JWT, not a key.
- The PaymentService → Reservation owner call uses the passenger JWT, not a key.

These are known gaps. The gateway does not route `/internal/*`, but the service
ports are reachable locally, so this is not a network boundary.

### 9.3 Test-only values

The NUnit suite uses test-only keys and tokens defined in `TestConfig` and in the
test fixtures. They are not the runtime secrets and are not reproducible
credentials. This guide deliberately does not print any key, password or token.

## 10. Exception middleware

Each service has an identical `ExceptionMiddleware`
(`PassengerService/Helpers/ExceptionMiddleware.cs`, and the same file in the
other three services):

```csharp
try
{
    await _next(context);
}
catch (ApiException ex)
{
    context.Response.StatusCode = ex.StatusCode;
    context.Response.ContentType = "application/json";
    await context.Response.WriteAsJsonAsync(new { message = ex.Message });
}
catch (Exception ex)
{
    _logger.LogError(ex, "Unexpected error");
    context.Response.StatusCode = 500;
    context.Response.ContentType = "application/json";
    await context.Response.WriteAsJsonAsync(new { message = "An unexpected error occurred." });
}
```

Registration is the first middleware in every `Program.cs`, before Swagger,
authentication and controllers. That placement is what allows it to catch
controller and service exceptions.

### 10.1 What the caller sees

| Situation | Response |
|---|---|
| `ApiException(400/401/404/409/500)` | that status + `{ "message": "..." }` |
| Any other unhandled exception | 500 + `{ "message": "An unexpected error occurred." }` |
| Missing/invalid JWT on `[Authorize]` | framework 401, usually no JSON body |
| Wrong role | framework 403, usually no JSON body |
| Malformed JSON / model binding | automatic 400 `ValidationProblemDetails`, not `{message}` |
| Unknown route | framework 404, no custom body |
| YARP upstream failure | proxy-generated error; not customized |

The body shape is therefore not 100% uniform: custom business errors use
`{message}`, framework errors use their own formats. This is a known
inconsistency, not a designed contract.

### 10.2 Where exceptions are translated

- `DownstreamServiceException` is caught in the calling service and converted to
  `ApiException` with a chosen status.
- `ReservationServiceUnavailableException` is caught by PaymentService.
- `DbUpdateException` is caught in a few places (registration duplicate, payment
  duplicate, availability race).
- All other exceptions bubble to the middleware and become the generic 500.

### 10.3 Logging

- The middleware logs unexpected exceptions at error level server-side.
- Business `ApiException`s are not logged there; some downstream failures are
  logged with context.
- Email failures are logged as warnings and swallowed.
- There is no correlation id, no request id propagation, and no structured
  audit log.

## 11. HTTP status code map

| Code | Meaning in this project | Examples |
|---|---|---|
| 200 | Successful read or action | login, quote, search, confirm, cancel |
| 201 | Resource created | register, add train/station/class/fare, book, initiate payment |
| 204 | Deleted | delete train |
| 400 | Invalid input or business field | bad date, bad class, long ref, weak password |
| 401 | Identity missing/invalid or service key invalid | no JWT, bad credentials, callback without key |
| 403 | Authenticated but wrong role | passenger on admin endpoint; admin on booking |
| 404 | Not found or hidden by ownership | train/booking/payment, other user's booking |
| 409 | State conflict | duplicate, not enough seats, already cancelled, bad transition |
| 500 | Unexpected failure or dependency unavailable | down service, compensation failed |

## 12. Security limitations and risk

| # | Limitation | Impact | Production fix |
|---|---|---|---|
| 1 | All four services commit the same development placeholder signing key, and startup rejects only a missing key | Anyone with the repo can forge tokens whenever the placeholder is not overridden | Override with a strong key in every service, reject the placeholder at startup, rotate for shared environments |
| 2 | HTTP only; no TLS | Tokens and data exposed on the network | HTTPS at the gateway/services |
| 3 | Swagger UI is anonymously exposed on each service port | API discovery; interactive calls with a pasted token | Disable or protect in production |
| 4 | Public PNR lookup | Anyone with a PNR sees names, ages and seats | Require the owner or a signed ticket link |
| 5 | Internal owner/existence endpoints accept any JWT | A valid passenger can enumerate ownership data for bookings | Require a service key or an internal-only policy |
| 6 | Seat reduce/restore accepts any JWT | Any authenticated user can manipulate inventory | Restrict to service identity or Admin, and add an audit trail |
| 7 | Direct refund is available to any authenticated owner | Money can be refunded while the booking remains Confirmed | Restrict refund to the cancellation service path |
| 8 | Payment amount is caller-supplied and not compared with the booking | Under/over-payment for a booking | Fetch and verify the booking amount or use a signed quote |
| 9 | `confirm` accepts `IsSuccess` from the caller | A passenger can simulate payment success | Integrate a real gateway with verified callbacks |
| 10 | No retry/outbox for the payment callback | Payment and booking can diverge | Outbox plus idempotent retry/reconciliation |
| 11 | No rate limiting or account lockout | Brute-force login attempts and seat manipulation are unthrottled | Edge rate limits and lockout |
| 12 | No refresh token, revocation or logout | A stolen token is valid until expiry (120 min + skew) | Short-lived tokens, refresh rotation, revocation list |
| 13 | Email enumeration at registration | "Email is already registered" reveals accounts | Generic message plus email verification |
| 14 | Admin seed password policy not enforced | A weak configured admin password is accepted | Validate or use a strong generated secret |
| 15 | Service key is a static shared secret, no rotation or replay window | A leaked key is valid forever | Rotate, scope per service, add timestamps/signatures |
| 16 | Direct service ports bypass the gateway | Gateway routing rules are not enforced | Private network, no host port exposure |
| 17 | No audit log of refunds/cancellations/admin writes | Hard to investigate abuse | Append-only audit events |
| 18 | Broad `DbUpdateException` mapping | A DB failure can be reported as a duplicate | Inspect the SQL error number |
| 19 | No concurrency token for Payment | Simultaneous confirm/refund can overwrite | Row version or conditional update |
| 20 | No correlation id / structured logs | Slow incident diagnosis | Request tracing |

Mitigations that are present:

- EF Core parameterizes queries; user input is not concatenated into SQL, which
  removes the classic SQL injection path.
- Responses are JSON; the API does not render HTML from user input, limiting XSS.
- Authorization uses bearer headers, not cookies, so classic CSRF is not the
  primary risk; CORS is not configured either.
- Ownership errors return 404, reducing enumeration.
- Password hashes are salted and compared in constant time.

## 13. The three latest security fixes

### Fix 1 - Authenticate the payment callback

**Before:** `POST /api/tickets/payment-update` required only a valid JWT. The
PaymentService forwarded the passenger's JWT, so any authenticated passenger who
knew the URL could post a status change.

**After:**

- `TicketsController` still has `[Authorize]` but also requires `X-Service-Key`
  (`TicketsController.cs:56-76`).
- The key is compared in constant time against `InternalAuth:ServiceKey`.
- Missing/wrong key → 401 `"Service authentication is required."` before the
  service runs.
- `ReservationService` fails at startup without the key.
- `ReservationClient.SendPaymentUpdate` adds the header
  (`ReservationClient.cs:84-85`).

**Tests:**

- `ReservationCallbackAuthTests.UpdatePayment_FromAuthenticatedPassengerWithoutServiceKey_Returns401`
  (a valid passenger token and no key is rejected; the ticket service is never
  called).
- `ReservationCallbackAuthTests.UpdatePayment_WithValidServiceKey_DelegatesToTicketService`.
- `ReservationPaymentClientTests.SendPaymentUpdate_IncludesServiceKeyAndForwardsPassengerAuthorization`.

**Why it preserves the contract:** the header is internal; public request/response
bodies and routes are unchanged. A 401 is the correct response for a missing
service credential.

### Fix 2 - Ownership on refund

**Before:** refund checked only the payment status; any authenticated caller
could refund any booking's payment by booking id.

**After:** `Refund` calls `EnsureOwnership` before the status checks
(`PaymentService.cs:148-149`). A passenger who does not own the booking gets 404
`"Payment not found."`; an Admin bypasses the check.

**Tests:**

- `PaymentServiceTests.Refund_ForAnotherPassenger_Returns404AndDoesNotUpdate`.
- `PaymentServiceTests.Refund_ForSuccessfulPayment_MarksRefunded` (the owner still
  succeeds).
- `PaymentServiceTests.Refund_WhenAlreadyRefunded_Returns409`.

**What it does not fix:** the refund endpoint is still reachable by the owning
passenger and does not notify Reservation. Restricting the endpoint to the
cancellation flow remains an open item.

### Fix 3 - Ownership before duplicate payment check

**Before:** initiate checked for an existing payment first. Another passenger
could distinguish "no payment" from "payment exists" for a booking they did not
own.

**After:** `Initiate` calls `GetCaller` and `EnsureOwnership` before
`GetByBookingId` (`PaymentService.cs:42-49`). The duplicate check is only
reachable for the owner (or Admin). The unique index still protects the race.

**Tests:**

- `PaymentServiceTests.Initiate_ForAnotherPassenger_Returns404BeforeDuplicateCheck`
  (the test ensures the reservation duplicate lookup is never consulted for a
  non-owner).
- `PaymentServiceTests.Initiate_WhenPaymentAlreadyExists_Returns409` (owner path).

**Why it preserves the contract:** the public initiate request/response is
unchanged. A non-owner already received 404 when the booking did not exist; now
it also receives 404 when it exists but belongs to someone else, which is the
intended anti-enumeration behavior.

### Verification status

- The NUnit suite runs in-process: Moq substitutes for service/repository
  dependencies, and `WebApplicationFactory` hosts the gateway for its forwarding
  tests. There is no live SQL Server or SMTP in the committed suite.
- The security tests above are part of that 46-test suite and pass.
- Live HTTP checks for the fixed flows were performed during the implementation
  phase and reported successful then. They were not re-run while writing this
  guide, so the guide does not claim a fresh live result.

## 14. Safe unauthorized-call examples

These are examples only; do not run them against a shared environment.

| Attempt | Expected |
|---|---|
| Book without a token | 401 (framework, no body) |
| Book with an Admin token | 403 |
| Add a train with a passenger token | 403 |
| Read another passenger's booking via cancel | 404 |
| Confirm another passenger's payment | 404 |
| Refund another passenger's payment | 404 |
| Post the callback with a valid passenger JWT but no key | 401 `"Service authentication is required."` |
| Post the callback with a wrong key | 401 |
| Call an internal endpoint through the gateway | 404 (no route) |
| Call an internal endpoint directly without a JWT | 401 |
| Call an internal endpoint directly with a passenger JWT | succeeds; known gap |
| Reduce seats directly with a passenger JWT | succeeds; known gap |

## 15. Viva questions (28)

**Q1. Why validate in the service if the database also has constraints?**
The database gives a hard guarantee but a poor message and a race-safe check.
The service gives a clear status/message and business context. The database is
the last line of defense.

**Q2. Why is registration validation before the duplicate check?**
Cheap format checks fail fast and return a useful message. The duplicate check
still runs before insert, and the unique index handles the race.

**Q3. Why is the login error the same for unknown email and wrong password?**
To avoid account enumeration. An attacker cannot tell which part was wrong.

**Q4. Why does registration reveal that an email is already registered?**
That is a usability choice in the PoC and a known enumeration gap. A production
flow would usually respond generically and verify by email.

**Q5. How are passwords stored?**
PBKDF2-HMAC-SHA256, 100,000 iterations, 32-byte hash, 16-byte random salt, stored
as two `varbinary` columns. Verification recomputes and compares in constant
time.

**Q6. Why not MD5 or SHA-256 alone?**
They are fast and unsalted, so offline guessing is cheap. PBKDF2 is deliberately
slow and salted. It is not the only valid choice, but it is the one implemented.

**Q7. Where is the password policy enforced?**
Only at registration (`SecurityHelper.IsStrongPassword`). Login checks the
password, not the policy. The seeded Admin password is not policy-checked.

**Q8. Where is the JWT created and validated?**
Created only in PassengerService `SecurityHelper.CreateToken`. Validated
independently by all four services with a shared issuer, audience, key, `Role`
claim type and `MapInboundClaims = false`.

**Q9. Why `MapInboundClaims = false`?**
By default, JWT handlers remap `role` to a long URI claim. Setting it false keeps
`UserId`, `Email` and `Role` exactly as issued, matching the LLD and the code
that reads them.

**Q10. What are the token claims and lifetime?**
`UserId`, `Email`, `Role`; 120 minutes by default, configurable. No refresh or
revocation.

**Q11. What happens if the signing key is missing?**
PassengerService, TrainManagementService, ReservationService and PaymentService
all throw at startup when they read `Jwt:Key`. The app does not run with an empty
key.

**Q12. Is the signing key stored safely?**
Not fully. All four tracked `appsettings.json` files contain the same predictable
development placeholder, `REPLACE_WITH_LOCAL_DEV_JWT_SIGNING_KEY`. Startup
rejects only a missing key, so leaving the placeholder in place means anyone
with the source can sign tokens. The correct local or deployed setup overrides
`Jwt:Key` identically in all four services through user-secrets or environment
variables, and rejects the placeholder in production.

**Q13. How does role authorization work?**
`[Authorize(Roles = "Admin")]` and `"Passenger"` use the `Role` claim via
`RoleClaimType`. A missing or wrong role gives 403 after a valid token is
authenticated.

**Q14. Why can an Admin not book or confirm?**
Those endpoints are Passenger-only. Admin is a management role in this design,
not a superuser for passenger flows. It also reduces accidental misuse.

**Q15. Can an Admin access any payment?**
Yes for reads, refunds and initiate, because `EnsureOwnership` returns early for
Admin. Confirm is still Passenger-only at the controller.

**Q16. How is booking ownership enforced on cancellation?**
Compare `booking.UserId` with the `UserId` claim; mismatch → 404. The same
message as "not found" avoids revealing existence.

**Q17. How is payment ownership enforced?**
Payment calls Reservation's internal owner endpoint with the caller's token. A
null owner or a different user id → 404; an unreachable service → 500. Admin
bypasses the call.

**Q18. Why check ownership before the duplicate payment check?**
Otherwise the 409 duplicate response would let a non-owner learn that a payment
exists. The fix moved the ownership check ahead of the lookup.

**Q19. Why return 404 instead of 403 for another user's resource?**
403 confirms the resource exists. 404 makes "not yours" indistinguishable from
"not found", which is the safer default.

**Q20. What is the service key and where is it used?**
A shared internal secret sent as `X-Service-Key` on the Payment → Reservation
callback. Reservation compares it in constant time; Payment adds it to the
request. Both fail at startup if it is missing.

**Q21. Why does the callback need both a JWT and a key?**
The JWT identifies the passenger and provides the email claim. The key proves the
call came from a trusted service. A passenger token alone is not service
authentication.

**Q22. How is the service key compared?**
UTF-8 bytes, equal length, `CryptographicOperations.FixedTimeEquals`. The
length check is not a secret leak because the header length is visible on the
wire anyway; the byte comparison avoids early-exit timing.

**Q23. Which internal endpoints still lack a service key?**
The owner and booking-existence endpoints, the seat reduce/restore endpoints and
the Train → Reservation calls. They require a JWT but not a service credential.
This is a documented gap.

**Q24. What does the exception middleware return?**
For `ApiException`, its status code and `{ "message": "..." }`. For any other
exception, 500 and `{ "message": "An unexpected error occurred." }`. Framework
401/403 and model-binding 400 do not use this shape.

**Q25. Why is the exception middleware registered first?**
It must wrap the downstream pipeline. If it were after authentication or
controllers, it could not catch their exceptions.

**Q26. Are stack traces returned?**
No. The full exception is logged server-side; the client gets the generic
message.

**Q27. What is the biggest remaining security risk?**
The predictable placeholder signing key is the most severe for a shared
deployment, because if it is not overridden it allows token forgery. After that:
HTTP-only transport, direct refund, open seat inventory endpoints and the public
PNR lookup.

**Q28. What would you fix first in production?**
Replace the placeholder signing key with a strong secret and reject the
placeholder at startup, enable HTTPS, restrict refund and seat endpoints to
service identities, protect or remove Swagger, secure the PNR lookup, and add
rate limiting, audit logging and callback retry/reconciliation.
