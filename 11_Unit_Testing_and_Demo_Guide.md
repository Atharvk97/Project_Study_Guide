# 11 - Unit Testing and Demo Guide

**Test project:** `Railway.Tests/Railway.Tests.csproj`  
**Framework:** NUnit 3.14.0  
**Mocking:** Moq 4.20.72  
**In-process host:** Microsoft.AspNetCore.Mvc.Testing 10.0.15  
**Last verified result:** 46 executed, 46 passed, 0 failed on 2026-11-25.
No test is skipped.

## 1. What kind of tests these are

| Kind | Count | Where |
|---|---|---|
| Unit tests with Moq or a fake handler | 43 | service, controller and HTTP-client tests |
| Configuration test | 1 | `GatewayRouteConfigTests` reads `appsettings.json` |
| In-process integration tests | 2 | `GatewayForwardingTests` (header forwarding and one internal-path test case) |

The gateway area therefore contributes three executed tests: one configuration
test, one in-process proxy test for header forwarding, and one parameterized
in-process proxy test for internal paths.

The forwarding tests start a real `WebApplication` destination and the real YARP
gateway in-process. They do not use a live SQL Server or external services.
The service tests never open a database. Repository dependencies are Moq
substitutes, and the outbound HTTP client is either mocked or backed by a fake
`HttpMessageHandler`. The passenger tests use the real `SecurityHelper` with an
in-memory test configuration, so hashing and JWT creation are genuinely
exercised.

## 2. NUnit concepts used

| Concept | Meaning | Example |
|---|---|---|
| `[TestFixture]` | Marks a class of tests | `AccountServiceTests` |
| `[SetUp]` | Runs before each test | creates fresh mocks and service |
| `[Test]` | One test method | most methods |
| `[TestCase(...)]` | Parameterized test data | `Register_WithInvalidData_ReturnsBadRequest` |
| `[OneTimeSetUp]` / `[OneTimeTearDown]` | Once per fixture | gateway destination and factory |
| `[NonParallelizable]` | Do not run this fixture concurrently | gateway test mutates process environment variables |
| `Assert.That(actual, constraint)` | Constraint-based assertion | `Is.EqualTo`, `Is.Not.Null`, `Does.Contain` |
| `Assert.Multiple` | Runs several assertions and reports all failures | most tests |
| `Assert.ThrowsAsync<T>` | Expects an async exception | `ApiException` checks |
| `Does.Match` | Regex assertion | PNR `^PNR\d{15}$` |
| `Is.EquivalentTo` | Same items, order-insensitive | six gateway route names |
| `Has.Count.EqualTo` | Collection count | search result count |

Why `Assert.Multiple`: without it, the first failed assertion aborts the test and
hides later problems. It is used where several fields form one behavior.

## 3. Moq concepts used

| Concept | Meaning | Project example |
|---|---|---|
| `new Mock<T>()` | Creates a fake implementation of an interface | `Mock<IBookingRepo>` |
| `MockBehavior.Strict` | Any unconfigured call throws | passenger repo tests |
| `MockBehavior.Loose` | Unconfigured calls return defaults | booking/payment tests |
| `.Setup(...)` | Defines a call and its result | `GetByEmail(...).ReturnsAsync(...)` |
| `.ReturnsAsync(...)` | Async return value | repository and client methods |
| `.ThrowsAsync(...)` | Simulates a failure | `ReduceSeats` throws 409 |
| `.Callback(...)` | Captures arguments or assigns an id | save a `Booking`, set `BookingId` |
| `.Verify(..., Times.Once/Never)` | Asserts a dependency was or was not called | no refund on failed booking |
| `It.IsAny<T>()` | Matches any argument | `It.IsAny<Booking>()` |
| `It.Is<T>(predicate)` | Matches a specific shape | seat request has count 2 |

Why `Strict` in `AccountServiceTests` and `AdminSeederTests`: those flows have a
small, known set of repository calls. An unexpected call is a real bug and
should fail immediately. Loose mocks are used where a test only cares about a
few calls and not the full interaction.

Important nuance: invoking a controller method directly in a unit test does not
run `[Authorize]` or model binding. `ReservationCallbackAuthTests` calls
`controller.UpdatePayment(...)` directly, so it tests the in-method service-key
check, not the JWT filter. `TrainAuthorizationTests` reads the attribute with
reflection to prove the role is declared. Only the gateway tests exercise the
ASP.NET pipeline.

## 4. All 46 executed tests

### 4.1 PassengerService - `AccountServiceTests` (6)

| # | Test | Arrange | Act | Assert / why it matters |
|---|---|---|---|---|
| 1 | `Register_WithValidData_CreatesPassengerWithHashedPassword` | Strict repo; email unused; Add captures the entity | `Register` with padded name/email and valid password | Trims name/email, role `Passenger`, hash and salt non-empty, password verifies, wrong password fails. Proves no plain password is stored. |
| 2 | `Register_WithExistingEmail_ReturnsBadRequest` | Repo returns an existing passenger | `Register` same email | 400 containing "already registered"; `Add` never called. Prevents duplicates. |
| 3 | `Register_WithInvalidData_ReturnsBadRequest` (`TestCase`) | Invalid email `not-an-email` | `Register` | 400; repo is never queried. Proves format validation happens before DB access. |
| 4 | `Login_WithValidPassengerCredentials_ReturnsJwt` | Repo returns a passenger with a real PBKDF2 hash | `Login` correct password | 200-like response with token; token claims `UserId=7`, `Email`, `Role=Passenger`. Proves claim names match the LLD. |
| 5 | `Login_WithWrongPassword_ReturnsUnauthorized` | Same passenger | `Login` wrong password | 401 with exactly `"Invalid email or password."`. Proves generic credential failure. |
| 6 | `Login_WithSeededAdminCredentials_ReturnsAdminRoleClaim` | Repo returns a seeded Admin with a real hash | `Login` correct password | Response role `Admin`; token validates with `TestConfig` parameters and `IsInRole("Admin")` is true. Proves Admin login and role mapping. |

### 4.2 PassengerService - `AdminSeederTests` (2)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 7 | `SeedAdmin_WhenNoAdminExists_CreatesHashedAdminRow` | Strict repo: no Admin, email unused; Add captures | `SeedAdmin` | One Admin row, full name/email/role correct, password verifies. Proves seeding is hashed and idempotent by check. |
| 8 | `SeedAdmin_WhenConfigurationIsMissing_DoesNotInsertAdmin` | Email and password config null | `SeedAdmin` | No lookup and no insert. Proves the seeder refuses an empty credential. |

### 4.3 TrainManagementService - `TrainServiceTests` (11)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 9 | `AddTrain_WithValidData_TrimsAndNormalizesAndSaves` | No duplicate train number; Add captures | `AddTrain` with padded fields and `"mon, WED ,Fri"` | TrainNo/name trimmed, RunDays `Mon,Wed,Fri`, id returned. Proves normalization. |
| 10 | `AddTrain_WithDuplicateTrainNo_Returns409` | `TrainNoExists` true | `AddTrain` | 409; `Add` never called. Prevents duplicate train numbers. |
| 11 | `DeleteTrain_WhenBookingsExist_Returns409AndKeepsTrain` | Train exists; reservation client says bookings exist | `DeleteTrain` | 409; repo `Delete` never called. Protects history. |
| 12 | `AddStation_WithValidData_SavesStation` | Train and existing stations; Add captures | `AddStation` | Station id assigned, name, TrainId set. Proves station creation. |
| 13 | `AddClass_WithValidData_NormalizesAndSaves` | Train and existing classes; Add captures | `AddClass` `" sl "` | Code `SL`, capacity 40. Proves normalization. |
| 14 | `AddFare_WithValidData_SavesFare` | Train; no existing fare; Add captures | `AddFare` class `" 2a "` | Class `2A`, base 1.5. Proves fare creation. |
| 15 | `GetQuote_ForLlDExample_Returns414` | Train; fare 1.5 × 2.0 | `GetQuote` Mumbai CSMT → Lonavala | Distance 138, fare 414.00. Proves the LLD formula and rounding. |
| 16 | `Search_OnRunningDate_ReturnsTrainWithSeats` | All-day train; no availability row | `Search` tomorrow | One train; `2A` seats fall back to capacity 10. Proves lazy capacity fallback without DB writes. |
| 17 | `Search_WhenTrainDoesNotRunOnDate_ReturnsNoTrains` | RunDays set to a different day | `Search` | Empty list; `GetSeats` never called. Proves run-day filtering happens before availability. |
| 18 | `ReduceSeats_WithInsufficientSeats_Returns409` | Availability 1 seat; conditional update returns false | `ReduceSeats` for 2 | 409 containing "Not enough seats". Proves the conflict mapping. |
| 19 | `SeatRequest_ForPastDate_Returns400` | Train exists | `CheckSeats` yesterday | 400. Proves date validation before availability work. |

These are unit tests; the repository is mocked. They do not prove the SQL
conditional update itself, only that the service maps a false result to 409.

### 4.4 TrainManagementService - `TrainAuthorizationTests` (1)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 20 | `TrainManagementActions_RequireAdminRole` (`TestCase` `AddTrain`) | Reflection on `TrainsController.AddTrain` | Read `AuthorizeAttribute` | Attribute exists and `Roles == "Admin"`. Proves the declared policy. It only covers AddTrain despite the plural method name. |

### 4.5 ReservationService - `ReservationBookingTests` (4)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 21 | `BookTicket_WithValidData_ReturnsPendingBooking` | Train/quote/reduce/restore/payment mocks; repo captures booking; taken seats empty; fare 414 × 2 | `BookTicket` 2 passengers | Message, PNR regex `^PNR\d{15}$`, amount 828, `PendingPayment`, payment id 7, seats S1/S2, saved fields, reduce and initiate called once, email sent, no restore. Proves the happy path. |
| 22 | `BookTicket_WithPastDate_Returns400` | Past date request | `BookTicket` | 400; train client never called. Proves local validation precedes network calls. |
| 23 | `BookTicket_WhenNotEnoughSeats_Returns409AndDoesNotCreateBooking` | Reduce throws downstream 409 | `BookTicket` | 409; no booking, no payment, no restore. Proves no state change before seat reduction succeeds. |
| 24 | `BookTicket_WhenPaymentInitiationFails_MarksPaymentFailedAndRestoresSeats` | Payment initiate throws | `BookTicket` | 500 with "PaymentFailed" and "seats were released"; saved and updated booking are `PaymentFailed`; restore once; no email. Proves compensation. |

### 4.6 ReservationService - `ReservationCancelTests` (3)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 25 | `CancelTicket_Confirmed_RefundsRestoresAndCancels` | Confirmed booking; refund/restore/email mocks | `CancelTicket` as owner | Message "refunded", status Cancelled, refund once, restore count 2, update once, cancellation email. Proves the confirmed branch order. |
| 26 | `CancelTicket_PaymentFailed_CancelsWithoutRestoreOrRefund` | PaymentFailed booking | `CancelTicket` | Cancelled; no refund and no restore; update once. Proves no double restoration. |
| 27 | `CancelTicket_ForAnotherPassenger_Returns404` | Booking owner 3, caller 2 | `CancelTicket` | 404; no update. Proves ownership hides existence. |

### 4.7 ReservationService - `ReservationPaymentCallbackTests` (2)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 28 | `UpdatePayment_Success_ConfirmsBooking` | Pending booking; update mock; email mock | `UpdatePayment` Success | Booking Confirmed; update once; no seat restore; success email. Proves the success transition. |
| 29 | `UpdatePayment_Failure_MarksPaymentFailedAndRestoresSeatsOnce` | Pending booking | `UpdatePayment` Failed | PaymentFailed; update once; restore exactly once; failure email. Proves failure compensation. |

### 4.8 ReservationService - `ReservationCallbackAuthTests` (2)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 30 | `UpdatePayment_FromAuthenticatedPassengerWithoutServiceKey_Returns401` | Valid passenger claims and bearer token; no `X-Service-Key` | Call controller method | 401; ticket service never called. Proves the key check blocks before business logic. |
| 31 | `UpdatePayment_WithValidServiceKey_DelegatesToTicketService` | Test-only key header; service mock returns Confirmed | Call controller method | 200 with `PaymentUpdateResponse`; service called once. Proves the valid path. |

These call the controller directly, so `[Authorize]` itself is not exercised.
Test 30 still proves the security fix because the missing key is checked inside
the method.

### 4.9 ReservationService - `ReservationPaymentClientTests` (1)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 32 | `SendPaymentUpdate_IncludesServiceKeyAndForwardsPassengerAuthorization` | Fake `HttpMessageHandler` captures headers and URL; in-memory config | `ReservationClient.SendPaymentUpdate` | Service-key header equals config, `Authorization` is forwarded unchanged, path is `http://reservation.test/api/tickets/payment-update`, response mapped. Proves the outgoing contract without a network. |

### 4.10 PaymentService - `PaymentServiceTests` (11)

| # | Test | Arrange | Act | Assert / why |
|---|---|---|---|---|
| 33 | `Initiate_WithValidData_CreatesPendingPayment` | Owner is user 2; no existing payment; Add captures | `Initiate` booking 10, amount 828 | Pending payment, id 1, booking/amount saved, no transaction ref. Proves creation. |
| 34 | `Initiate_WithNonPositiveAmount_Returns400` | Amount 0 and -5 | `Initiate` | 400 twice; no Add. Proves amount validation before any write. |
| 35 | `Initiate_WhenPaymentAlreadyExists_Returns409` | Existing payment for the owner | `Initiate` | 409 containing "already exists"; no Add. Proves duplicate protection. |
| 36 | `Initiate_ForAnotherPassenger_Returns404BeforeDuplicateCheck` | Owner is user 3; caller is 2; an existing payment is also set up | `Initiate` | 404 "not found"; `GetByBookingId` and `Add` never called. Proves the ownership-before-duplicate fix. |
| 37 | `Confirm_Success_UpdatesPaymentAndCallsReservationService` | Pending payment; owner matches; callback returns Confirmed | `Confirm` success with padded transaction ref | Payment Success, booking Confirmed, callback carries trimmed ref and booking id, passenger token forwarded. Proves success flow and trimming. |
| 38 | `Confirm_Failure_UpdatesPaymentToFailedAndBookingToPaymentFailed` | Pending payment; callback returns PaymentFailed | `Confirm` failure without ref | Payment Failed, response booking status PaymentFailed. Proves failure flow. |
| 39 | `Confirm_WhenPaymentIsNotPending_Returns409` | Payment already Success | `Confirm` | 409; no update, no callback. Proves one-way status. |
| 40 | `Confirm_ForAnotherPassenger_Returns404AndDoesNotUpdate` | Payment owner 3, caller 2 | `Confirm` | 404; no update, no callback. Proves ownership. |
| 41 | `Refund_ForSuccessfulPayment_MarksRefunded` | Successful payment owned by caller | `Refund` | Refunded, message, update once, no callback. Proves the refund state change. |
| 42 | `Refund_ForAnotherPassenger_Returns404AndDoesNotUpdate` | Payment owner 3, caller 2 | `Refund` | 404; no update. Proves the refund ownership fix. |
| 43 | `Refund_WhenAlreadyRefunded_Returns409` | Payment already Refunded | `Refund` | 409 containing "already been refunded". Proves one-way refund. |

### 4.11 Gateway - 3 tests

| # | Test | Kind | Arrange | Act | Assert / why |
|---|---|---|---|---|---|
| 44 | `GatewayRouteConfigTests.Gateway_DefinesExactlySixRoutes` | Configuration test | Load `ApiGateway/appsettings.json` | Read `ReverseProxy:Routes` | Keys are exactly passenger, train, fare, seats, reservation, payment. Catches accidental route loss. |
| 45 | `GatewayForwardingTests.Gateway_ForwardsAuthorizationHeaderUnchanged` | In-process integration | Real gateway + real local destination; cluster addresses overridden by environment variables | Send a request with a bearer token through `/gateway/train/5` | Destination echoes the same Authorization header. Proves the gateway does not strip or alter auth. |
| 46 | `GatewayForwardingTests.InternalEndpoints_AreNotExposedThroughTheGateway` (`TestCase`) | In-process integration | Destination hit counter | GET `/internal/trains/1/bookings/exists` on the gateway | 404 and destination hit count unchanged. Proves no route reaches downstream. |

## 5. What the suite does not prove

- No test opens SQL Server, so constraint behavior, migrations and SQL
  conditional updates are not exercised by the automated suite.
- No test sends email; `IEmailSender` is mocked.
- No test runs the four services together; the gateway test uses a fake
  destination, not the real services.
- No test enforces `[Authorize]` through the ASP.NET pipeline except the gateway
  test (which has no auth). Controller tests call methods directly.
- No load, concurrency or race test.
- No test asserts the signing key configured in `appsettings.json`; tests use
  `TestConfig` values.
- Live HTTP checks during development were separate from this suite.

## 6. Running the tests

```bash
dotnet test Railway.Tests/Railway.Tests.csproj
```

With a TRX report:

```bash
dotnet test Railway.Tests/Railway.Tests.csproj \
  --logger "trx;LogFileName=results.trx" \
  --results-directory .test-results
```

Expected current result: **46 passed, 0 failed, 0 skipped**.

Why the gateway fixture is `[NonParallelizable]`: it sets
`ReverseProxy__Clusters__...__Address` environment variables for the process.
Running another gateway test in parallel could observe the changed addresses.

## 7. Swagger demo guide

This is an ordered demo using fictional data. Use the service that owns each
endpoint. Swagger is only on the direct service ports; the gateway has no
Swagger UI.

### 7.1 Prerequisites

1. SQL Server Express is running and the four databases were migrated (the apps
   call `Database.Migrate()` on startup outside `Testing`).
2. Run all apps in the **Development** environment so user-secrets are loaded.
3. Configure the non-public values without writing them in this guide:
   - `Jwt:Key` and `Jwt:Issuer`/`Audience` are already shared in configuration.
     The tracked value is a development placeholder. For a non-public local key,
     override `Jwt:Key` with the **same** value in all four services.
   - `InternalAuth:ServiceKey` must be the **same** value for ReservationService
     and PaymentService. Set it with user-secrets or an
     `InternalAuth__ServiceKey` environment variable. Do not use a short or
     shared demo value outside the local machine.
   - PassengerService needs `Admin:Email` and `Admin:Password` for the seeder.
     Use a fictional admin email and a strong local-only password.
4. Start, in any order, but wait for each to be ready:
   - Passenger 5001
   - Train 5002
   - Reservation 5003
   - Payment 5004
   - Gateway 5000
5. Open Swagger directly:
   - `http://localhost:5001/swagger`
   - `http://localhost:5002/swagger`
   - `http://localhost:5003/swagger`
   - `http://localhost:5004/swagger`

### 7.2 Admin demo order

The order matters because later resources depend on earlier ids.

#### Step A - Login as Admin

On **Passenger 5001**, `POST /api/account/login`:

```json
{ "email": "<configured admin email>", "password": "<configured admin password>" }
```

Copy `token`. Click **Authorize** and paste the token (Swagger adds `Bearer`).
The role must be `Admin`.

#### Step B - Add a train with stations and classes

On **Train 5002**, `POST /api/trains`:

```json
{
  "trainNo": "12951",
  "name": "Demo Rajdhani",
  "source": "Mumbai CSMT",
  "destination": "Pune",
  "departureTime": "2026-12-05T06:00:00",
  "arrivalTime": "2026-12-05T09:30:00",
  "distance": 192,
  "runDays": "Mon,Tue,Wed,Thu,Fri,Sat,Sun",
  "stations": [
    { "stationName": "Mumbai CSMT", "stopNumber": 1, "distanceFromSource": 0,
      "arrivalTime": "06:00:00", "departureTime": "06:00:00" },
    { "stationName": "Lonavala", "stopNumber": 2, "distanceFromSource": 138,
      "arrivalTime": "07:30:00", "departureTime": "07:35:00" },
    { "stationName": "Pune", "stopNumber": 3, "distanceFromSource": 192,
      "arrivalTime": "09:30:00", "departureTime": "09:30:00" }
  ],
  "classes": [
    { "classCode": "2A", "seatCapacity": 10 }
  ]
}
```

Capture `trainId` from the 201 response. If it is not 1, use the real id in
every later request.

What to say: this validates run days, station ordering and class codes; the train
is stored with nested children in one save.

#### Step C - Add a fare

On **Train 5002**, `POST /api/fares`:

```json
{
  "trainId": 1,
  "class": "2A",
  "baseFare": 1.50,
  "classMultiplier": 2.00
}
```

Capture `fareId`. The class must already exist, which is why Step B comes first.

Optional strength: add a second station later with
`POST /api/trains/1/stations`, or a second class with
`POST /api/trains/1/classes`, then show the ordering/duplicate errors.

#### Step D - Show a wrong-role attempt

Still on **Train 5002**, log in as a passenger later (or use a passenger token
from Step F) and call `POST /api/trains`. Expect **403**. This proves role
authorization.

### 7.3 Passenger demo order

#### Step E - Register a passenger

On **Passenger 5001**, `POST /api/account/register`:

```json
{
  "fullName": "Demo Passenger",
  "email": "demo.passenger@example.com",
  "password": "Demo@12345"
}
```

201 with `userId`, `role: "Passenger"`. If the email already exists from a
previous demo, use a new fictional email rather than deleting data.

#### Step F - Login and authorize the other services

`POST /api/account/login` with the same credentials. Copy the passenger token.

- On **Train 5002**, authorize: needed for quote and seat reduce/restore.
- On **Reservation 5003**, authorize: needed for book/mine/cancel.
- On **Payment 5004**, authorize: needed for initiate/confirm/refund.

#### Step G - Show search is public

On **Train 5002**:

```http
GET /api/trains/search?from=Mumbai%20CSMT&to=Pune&date=2026-12-05
```

Show the train and `2A` seats. No token is required. Then show the bad-date
400 or the reversed-station 400.

#### Step H - Quote

`POST /api/fares/quote`:

```json
{ "trainId": 1, "class": "2A", "fromStation": "Mumbai CSMT", "toStation": "Pune" }
```

Expected distance 192 and fare per passenger **576.00**. Say the formula:
`distance × baseFare × classMultiplier`, rounded to two decimals away from zero.

#### Step I - Check seats (optional)

`POST /api/seats/check`:

```json
{ "trainId": 1, "class": "2A", "journeyDate": "2026-12-05", "seatCount": 1 }
```

Expected `totalSeats: 10`, `seatsAvailable: 10` on the first run. Explain that
this endpoint lazily creates the availability row from capacity.

#### Step J - Book

On **Reservation 5003**, `POST /api/tickets/book` with the passenger token:

```json
{
  "trainId": 1,
  "class": "2A",
  "fromStation": "Mumbai CSMT",
  "toStation": "Pune",
  "journeyDate": "2026-12-05",
  "passengers": [
    { "name": "Demo Passenger", "age": 30 }
  ]
}
```

201 with:

```json
{
  "message": "Ticket booked, payment pending",
  "pnr": "PNR...",
  "amount": 576.00,
  "status": "PendingPayment",
  "paymentId": 1,
  "seats": ["S1"]
}
```

Capture the PNR and `paymentId`; everything after this needs them. What to say:
Reservation called Train for the train, quote and seat reduction, saved the
booking and passengers under a lock, then called Payment.

#### Step K - Read the ticket and history

- On **Reservation 5003**, `GET /api/tickets/{pnr}` (no token) → `PendingPayment`
  with the passenger and seat.
- `GET /api/tickets/mine` with the passenger token → the same booking in
  `tickets`.

#### Step L - Payment success

On **Payment 5004**, `POST /api/payments/confirm`:

```json
{ "paymentId": 1, "isSuccess": true, "transactionRef": "DEMO-TXN-001" }
```

Expected `status: "Success"` and `bookingStatus: "Confirmed"`.

What to say: Payment saved the result, then called Reservation's
`/api/tickets/payment-update` with the passenger JWT **and** the service key.
Show the reservation ticket again to prove `Confirmed`.

#### Step M - Cancel and refund

On **Reservation 5003**, `POST /api/tickets/cancel`:

```json
{ "pnr": "<the PNR>" }
```

Expected message `"Ticket cancelled and payment refunded"` and status
`Cancelled`. Read the ticket again. What to say: confirmed bookings refund first,
then restore seats, then cancel; the payment becomes `Refunded`.

#### Step N - Payment failure and its cancellation

Book a second ticket (Step J) and confirm it with:

```json
{ "paymentId": 2, "isSuccess": false }
```

Expected payment `Failed`, booking `PaymentFailed`, seat restored. Cancel the
second booking: it becomes `Cancelled` without a refund and without a second
seat restore.

#### Step O - Show validation and security behavior

- Book with a past date → 400 before any Train call.
- Book with 7 passengers → 400.
- Confirm an already confirmed payment → 409.
- Refund an already refunded payment → 409.
- Delete the train while a booking exists → 409.
- Call the callback without `X-Service-Key` → 401.
- Call `/internal/trains/1/bookings/exists` on **gateway 5000** → 404.

### 7.4 Gateway paths for the same demo

Swagger uses direct ports. If you want to demonstrate the gateway, use these
prefixes on port 5000:

| Action | Gateway path |
|---|---|
| Register/login | `/gateway/passenger/register`, `/gateway/passenger/login` |
| Train list/search/get | `/gateway/train`, `/gateway/train/search`, `/gateway/train/{id}` |
| Add/update/delete train | `/gateway/train` (POST), `/gateway/train/{id}` (PUT/DELETE) |
| Add station/class | `/gateway/train/{id}/stations`, `/gateway/train/{id}/classes` |
| Add/update fare | `/gateway/fare`, `/gateway/fare/{id}` |
| Quote | `/gateway/fare/quote` |
| Seat check/reduce/restore | `/gateway/seats/check`, `/reduce`, `/restore` |
| Book | `/gateway/reservation/book` |
| Ticket by PNR | `/gateway/reservation/{pnr}` |
| My tickets | `/gateway/reservation/mine` |
| Cancel | `/gateway/reservation/cancel` |
| Initiate/get/confirm/refund | `/gateway/payment/initiate`, `/gateway/payment/{id}`, `/gateway/payment/confirm`, `/gateway/payment/refund` |

Do not route the payment callback through the gateway; PaymentService calls
`http://localhost:5003/api/tickets/payment-update` directly, and the gateway has
no route for it.

### 7.5 Demo talk track

1. **Structure**: five apps, four databases, one gateway; each service owns its
   data.
2. **Identity**: one JWT issuer, everyone validates; roles at each endpoint.
3. **Booking**: validate locally, quote on the server, reduce inventory
   atomically, assign seats under a lock, compensate if payment start fails.
4. **Payment**: separate money state, ownership check, callback with service key.
5. **Cancellation**: refund, restore, cancel; idempotent failure handling.
6. **Evidence**: 46 tests and the specific negative checks shown above.
7. **Honesty**: name the limitations (no real gateway payment, no distributed
   transaction, public PNR, direct refund, the shared development placeholder
   signing key) and the production fixes.
