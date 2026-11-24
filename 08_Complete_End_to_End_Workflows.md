# 08 - Complete End-to-End Workflows

This file traces each workflow from the HTTP request to the response using the
actual code. The order below is the order in which the code runs, not an assumed
business order. Where two steps look reorderable, the guide says which one comes
first and why.

## 0. Entry points and conventions

Two ways to call the system:

- **Gateway**: `http://localhost:5000/gateway/<service>/...`
- **Direct service**: `http://localhost:5001-5004/api/...`

The gateway only rewrites paths. All authentication is done inside each service.
Unless a workflow says "public", the request needs:

```http
Authorization: Bearer <JWT>
```

The flows below use fictional data: train `12127` Mumbai CSMT → Pune, class `2A`,
base fare `1.50`, multiplier `2.00`, 192 km, capacity 10. These values are
examples, not seeded data.

### Booking and payment states

```mermaid
stateDiagram-v2
    state Booking {
        [*] --> PendingPayment: POST book
        PendingPayment --> Confirmed: success callback
        PendingPayment --> PaymentFailed: failure callback / initiate failure
        PendingPayment --> Cancelled: cancel
        Confirmed --> Cancelled: cancel + refund
        PaymentFailed --> Cancelled: cancel
        Cancelled --> [*]
    }
    state Payment {
        [*] --> Pending: POST initiate
        Pending --> Success: POST confirm success
        Pending --> Failed: POST confirm failure
        Success --> Refunded: POST refund
        Failed --> [*]
        Refunded --> [*]
    }
```

## 1. Registration

**Request**

```http
POST http://localhost:5000/gateway/passenger/register
Content-Type: application/json

{
  "fullName": "Asha Patil",
  "email": "asha@example.com",
  "password": "Passw0rd!x"
}
```

**Trace**

1. Gateway rewrites `/gateway/passenger/register` to
   `/api/account/register` and forwards to 5001.
2. `AccountController.Register` calls `IAccountService.Register`
   (`PassengerService/Controllers/AccountController.cs:18-27`).
3. `AccountService.Register`:
   - Null/blank full name, email or password → 400
     `"Name, email and password are required."`
     (`PassengerService/Services/AccountService.cs:28-34`).
   - Trim name and email.
   - Name > 100 → 400.
   - Email > 100 or invalid (`MailAddress` check) → 400
     `"Email is not valid."`.
   - Password must be at least 8 characters with upper, lower, digit and a
     non-alphanumeric, non-space character → otherwise 400 with the full rule.
   - `GetByEmail` duplicate → 400 `"Email is already registered."`
     (`AccountService.cs:46-47`).
   - Hash password with PBKDF2-HMAC-SHA256, 100,000 iterations, 32-byte hash,
     16-byte random salt (`PassengerService/Helpers/SecurityHelper.cs:20-25`).
   - Create the `Passenger` row with `Role = "Passenger"`; registration can never
     create an Admin (`AccountService.cs:50-58`).
   - Save. A `DbUpdateException` (unique email race) → the same 400
     (`AccountService.cs:60-67`).
4. Controller returns **201**:

```json
{ "message": "Registration successful", "userId": 2, "role": "Passenger" }
```

**DB effect:** one `PassengerDB.dbo.Passenger` row with hash and salt; no plain
password is stored.

**Why the unique check exists twice:** the application check gives a clean
message; the unique index plus `DbUpdateException` handles two simultaneous
registrations.

## 2. Login and JWT validation

**Request**

```http
POST http://localhost:5000/gateway/passenger/login

{ "email": "asha@example.com", "password": "Passw0rd!x" }
```

**Trace**

1. Trim/validate presence → 400 `"Email and password are required."`.
2. `GetByEmail`.
3. If the email is unknown **or** the password does not verify → 401
   `"Invalid email or password."` (`AccountService.cs:77-79`). The same message
   for both cases avoids revealing which emails exist.
4. `SecurityHelper.VerifyPassword` recomputes PBKDF2 with the stored salt and
   compares with `CryptographicOperations.FixedTimeEquals`
   (`SecurityHelper.cs:27-31`).
5. `CreateToken` (`SecurityHelper.cs:33-57`):
   - HS256 symmetric key from `Jwt:Key`.
   - Issuer and audience from configuration.
   - Expiry from `Jwt:ExpiryMinutes`, default 120.
   - Claims: `UserId`, `Email`, `Role`.
6. Returns **200** `{ message, token, userId, role }`.

**How every other service accepts that token**

Each service configures `AddJwtBearer` with:

- `MapInboundClaims = false`, so claim names stay `UserId`, `Email`, `Role`.
- `RoleClaimType = "Role"`, so `[Authorize(Roles = "...")]` works.
- Issuer, audience, lifetime and signing key validation.

A request without a token to a protected action is rejected by the framework
with 401 before the controller runs. A valid token with the wrong role gets 403.
Those framework responses do not pass through `ExceptionMiddleware` and have an
empty body by default.

Why the token is issued only by PassengerService: there is one identity source
and one signing key. The other services are resource servers, not issuers.

## 3. Admin setup

All Admin operations require a token with `Role = "Admin"`. The PoC seeds one
Admin at startup from configuration (`AdminSeeder`). Registration cannot create
one.

### 3.1 Add a train

```http
POST /gateway/train
Authorization: Bearer <admin token>

{
  "trainNo": "12127",
  "name": "Mumbai Pune Express",
  "source": "Mumbai CSMT",
  "destination": "Pune",
  "departureTime": "2026-12-05T06:00:00",
  "arrivalTime": "2026-12-05T09:30:00",
  "distance": 192,
  "runDays": "mon,Tue,WED",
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

**Trace** (`TrainService.AddTrain`, `TrainService.cs:57-91`):

1. `Required` trims and validates TrainNo ≤ 10, Name ≤ 100, Source ≤ 50,
   Destination ≤ 50.
2. `NormalizeRunDays`: split, trim, case-insensitive match to
   `Mon..Sun`, remove duplicates, store as `Mon,Wed,...`; empty or invalid token
   → 400.
3. `ValidateTrainDetails`: source ≠ destination, distance > 0.
4. Duplicate train number → 409.
5. If stations were supplied, `ValidateStationSchedule`:
   - each station basic-validated (name, ≤ 50, stop > 0, distance ≥ 0);
   - stop numbers unique → 409;
   - stop 1 must exist and match the train source;
   - distance must strictly increase with stop number.
6. If classes were supplied, normalize codes to uppercase and validate against
   `1A, 2A, 3A, SL, CC, 2S, GEN`; capacity > 0; duplicate code → 409.
7. `_repo.Add(train)` inserts the train and nested stations/classes in one
   `SaveChanges`.
8. **201** `{ "message": "Train added", "trainId": 1 }`.

Important: stations and classes are optional in the request. A train can be
created with no stations or classes. Such a train is returned by `GET /api/trains`
but cannot be searched by station and cannot be quoted. This is an LLD choice,
not a bug hidden by the response.

No validation is performed on `departureTime < arrivalTime` or on station time
ordering. Those are known limitations.

### 3.2 Add a station later

`POST /gateway/train/{id}/stations` (`TrainService.cs:146-157`):

- Train must exist (404).
- Basic validation.
- If this is the first station, stop number must be 1.
- Stop number unique → 409.
- Stop 1 name must equal the train source.
- For every existing station: a lower stop must have a strictly lower distance
  and a higher stop a strictly higher distance; otherwise 400.
- 201 `{ message, stationId }`.

### 3.3 Add a class later

`POST /gateway/train/{id}/classes` (`TrainService.cs:182-196`):

- Train must exist.
- Code trimmed, uppercased and checked against the 7 allowed codes.
- Capacity > 0.
- Duplicate code → 409.
- 201 `{ message, classId }`.

### 3.4 Add a fare

`POST /gateway/fare` (`FareController.cs:19-25`, `TrainService.cs:269-294`):

- Train exists, class normalized and must exist on the train → 404.
- `BaseFare > 0`, `ClassMultiplier > 0` → else 400.
- One fare per train+class → 409.
- 201 `{ message: "Fare added", fareId }`.

### 3.5 Update and delete

- `PUT /gateway/train/{id}` updates only the scalar train fields. Nested stations
  and classes in the body are ignored (`TrainService.cs:93-122`).
- If a stop-number-1 station exists, its name must still match the new source.
- `DELETE /gateway/train/{id}` calls Reservation's internal
  `trains/{id}/bookings/exists` with the admin's token
  (`TrainService.cs:124-144`):
  - Reservation unavailable → 500 and **no delete** (fail safe).
  - Any booking exists (any status) → 409.
  - Otherwise delete; cascade removes stations, classes and availability.
  - Response **204 No Content**.

## 4. Search trains

**Request (public)**

```http
GET /gateway/train/search?from=Mumbai%20CSMT&to=Pune&date=2026-12-05
```

**Trace** (`TrainService.Search`, `TrainService.cs:198-267`):

1. From/To required, different; date not before today (local date). Errors 400.
2. Load all trains with stations and classes (`GetTrainsWithSchedule`).
3. If no loaded train has the From name → 404 `"Station not found: X."`; same for
   To. Station matching is case-insensitive and trimmed.
4. Keep trains that have both stations.
5. If such trains exist but none has From before To → 400
   `"From station must come before To station."`.
6. Iterate trains in ascending `TrainNo`:
   - Skip trains that do not run on the date (three-letter day).
   - Skip trains where either station is missing or the order is wrong.
   - For each class in code order, read `Availability` for that date.
   - **Seats available = stored availability if a row exists, otherwise the
     class SeatCapacity.** Search does not create availability rows.
7. **200**:

```json
{
  "trains": [
    {
      "trainId": 1, "trainNo": "12127", "name": "Mumbai Pune Express",
      "source": "Mumbai CSMT", "destination": "Pune",
      "seats": [{ "class": "2A", "seatsAvailable": 10 }]
    }
  ]
}
```

A train that does not run on the date returns an empty list, not an error. The
same happens when no train serves both stations.

## 5. Fare quote

**Request (any authenticated role)**

```http
POST /gateway/fare/quote
Authorization: Bearer <token>

{ "trainId": 1, "class": "2a", "fromStation": "Mumbai CSMT", "toStation": "Pune" }
```

**Trace** (`TrainService.GetQuote`, `TrainService.cs:321-348`):

1. Train exists → else 404.
2. Class trimmed/uppercased and validated against the allowed codes → else 400.
3. Fare for train+class → else 404.
4. Find From and To stations case-insensitively → else 404
   `"{From|To} station not found on this train."`.
5. `from.StopNumber >= to.StopNumber` → 400.
6. `distance = to.DistanceFromSource - from.DistanceFromSource`.
7. `farePerPassenger = round(distance × BaseFare × ClassMultiplier, 2,
   AwayFromZero)`.
8. **200** `{ trainId, class, distance, farePerPassenger }`.

The example: `192 × 1.50 × 2.00 = 576.00`. Quote calculation is server-side; the
client never supplies the price for booking.

## 6. Seat availability check

**Request (public)**

```http
POST /gateway/seats/check

{ "trainId": 1, "class": "2A", "journeyDate": "2026-12-05", "seatCount": 1 }
```

**Trace** (`TrainService.CheckSeats`, `TrainService.cs:350-355`):

1. `ValidateSeatRequest` (`TrainService.cs:514-529`): train exists; class valid
   and present on the train; date not past (local today); train runs that day;
   seat count 1-6.
2. `GetOrCreateAvailability` (`TrainService.cs:531-558`):
   - Read `Availability` by train+class+date.
   - If absent, insert `TotalSeats = SeatCapacity`, `SeatsAvailable = SeatCapacity`.
   - If two requests race, the unique index rejects one insert; the catch reads
     the winning row.
3. Return **200** `{ trainId, class, journeyDate, totalSeats, seatsAvailable }`.

Two things to notice:

- This "check" endpoint **writes** a row. It is a lazy inventory initializer.
- It is public and has no `[Authorize]`, so anyone can trigger the row creation.
  The row is harmless because it only mirrors the configured capacity, but it is
  a side effect on a read-like endpoint.

## 7. Booking: full trace

**Request**

```http
POST /gateway/reservation/book
Authorization: Bearer <passenger token>

{
  "trainId": 1,
  "class": "2A",
  "fromStation": "Mumbai CSMT",
  "toStation": "Pune",
  "journeyDate": "2026-12-05",
  "passengers": [{ "name": "Asha Patil", "age": 29 }]
}
```

```mermaid
sequenceDiagram
    participant C as Passenger
    participant G as Gateway 5000
    participant R as Reservation 5003
    participant T as Train 5002
    participant P as Payment 5004
    participant DB as ReservationDB / PaymentDB

    C->>G: POST /gateway/reservation/book
    G->>R: POST /api/tickets/book (JWT)
    R->>R: local validation (identity, fields, dates, 1-6)
    R->>T: GET /api/trains/1 (JWT)
    R->>R: class / stations / run-day checks
    R->>T: POST /api/fares/quote (JWT)
    R->>T: POST /api/seats/reduce (JWT)
    R->>R: lock; read taken seats; assign S1..; save Booking+Passengers
    R->>P: POST /api/payments/initiate (JWT)
    P->>R: GET /internal/bookings/{id}/owner (JWT)
    P-->>R: paymentId, Pending
    R-->>G: 201 BookResult
    G-->>C: 201
```

### 7.1 Authorization

`TicketsController.BookTicket` is `[Authorize(Roles = "Passenger")]`
(`TicketsController.cs:26-32`). An Admin token gets 403. The user id comes from
the `UserId` claim via `UserClaims.GetUserId`, never from the body.

### 7.2 Local validation before any network call

`ValidateBookRequest` (`TicketService.cs:365-391`) runs first:

- positive train id;
- class, From, To present;
- From ≠ To (case-insensitive, trimmed);
- journey date not before today's **UTC** date;
- 1 to 6 passengers;
- each name non-blank and ≤ 100 after trim;
- each age 1-120.

Why first: these are cheap and do not depend on another service. A request with
a bad date and a nonexistent train returns 400 for the date, not 404.

### 7.3 Load the train

`GET api/trains/{id}` with the caller's token (`TicketService.cs:407-417`):

- 404 → `null` → 404 `"Train not found."`.
- Transport failure or any other non-2xx → 500
  `"Train service is unavailable. Booking was not created."`.

### 7.4 Class and station checks

- Class must exist on the train, case-insensitive; the canonical stored code is
  used from here on (`TicketService.cs:68-71`).
- From and To must match station names case-insensitively (`73-76`).
- From stop must be strictly less than To stop (`78-79`).
- The date's three-letter day must be in RunDays (`81-82`, `399-405`).

Each failure is 400 with a specific message. No state has changed yet.

### 7.5 Quote

`POST api/fares/quote` (`TicketService.cs:84`, `419-438`):

- Downstream 400/404 keeps the status and message.
- Other downstream failures → 500 and no booking.
- `amount = round(FarePerPassenger × passengerCount, 2, AwayFromZero)`
  (`86`).

### 7.6 Reduce seats (first state change)

`POST api/seats/reduce` (`88`, `440-469`):

- 409 from Train → 409 `"Not enough seats available."`.
- 400/404 preserved.
- Other → 500 `"Train service is unavailable. Booking was not created."`.

TrainManagementService validates the request again, reads or lazily creates the
availability row, and performs a conditional `UPDATE ... WHERE SeatsAvailable >=
n` (`TrainRepo.TryReduceSeats`). The database decides, so two concurrent requests
cannot make availability negative.

### 7.7 Save the booking and assign seats

Only now is the `Booking` object built (`TicketService.cs:90-101`) with
`Status = PendingPayment` and a PNR.

Inside `SeatAssignmentLock` (`103-131`):

1. Read taken seat numbers for the same train, class and date, only from
   `PendingPayment` and `Confirmed` bookings.
2. `AssignSeats` chooses the lowest free `S1`, `S2`, ... (`342-357`).
3. Add one `BookingPassenger` row per passenger with the chosen seat.
4. `SaveChanges` inserts parent and children.

If anything fails, the catch restores the reduced seats on a best-effort basis
and returns 500 `"Booking could not be saved. Reserved seats were released."`.

Why lock before reading taken seats: otherwise two bookings would both see
`S1` free and both choose it. The lock is process-wide and does not protect
multiple instances.

### 7.8 Initiate payment (second state change)

`POST api/payments/initiate` with `{ bookingId, amount }` and the passenger's
token (`133-157`).

PaymentService then:

- checks its own fields;
- calls Reservation's internal owner endpoint to verify the booking belongs to
  this passenger;
- checks for an existing payment;
- inserts a `Pending` payment (unique booking id).

If the call fails, Reservation:

1. marks the booking `PaymentFailed` (best effort),
2. restores the seats (best effort),
3. returns 500 with the exact outcome.

### 7.9 Email and response

The booking email goes to the `Email` claim, subject
`Ticket booked - {PNR}`. Email failures are logged and ignored.

**201 response**

```json
{
  "message": "Ticket booked, payment pending",
  "pnr": "PNR261205061500123",
  "amount": 576.00,
  "status": "PendingPayment",
  "paymentId": 7,
  "seats": ["S1"]
}
```

### 7.10 State written

| Database | Table | Change |
|---|---|---|
| TrainDB | `Availability` | `SeatsAvailable` minus N (row created if needed) |
| ReservationDB | `Booking` | one row, `PendingPayment` |
| ReservationDB | `BookingPassenger` | one row per passenger with seat |
| PaymentDB | `Payment` | one `Pending` row |

There is no distributed transaction. The order plus compensation is the design.

## 8. Read a ticket and booking history

### 8.1 Public PNR lookup

```http
GET /gateway/reservation/PNR261205061500123
```

`TicketService.GetTicket` (`175-185`):

- trim; empty → 400;
- not found → 404;
- otherwise 200 `TicketDto` with booking fields and passengers ordered by
  `BookingPassengerId`.

This endpoint is public: it does not compare the token's user id (there is no
token requirement). Anyone with a PNR can read the ticket. This is the LLD
behavior and a privacy limitation.

### 8.2 My tickets

```http
GET /gateway/reservation/mine
Authorization: Bearer <passenger token>
```

`GetMyTickets` (`187-192`) requires a positive user id and returns
`{ "tickets": [...] }` for that user, newest booking id first. A passenger cannot
see another passenger's list.

## 9. Payment initiation outside booking

Normally Reservation calls this. It is also directly callable:

```http
POST /gateway/payment/initiate
Authorization: Bearer <passenger token>

{ "bookingId": 10, "amount": 576.00 }
```

`PaymentService.Initiate` (`PaymentService.cs:35-74`):

1. `BookingId > 0`, `Amount > 0`.
2. `GetCaller` and ownership check **before** the duplicate check.
3. Existing payment → 409.
4. Insert `Pending`; unique-index race → 409.
5. 201.

The amount is accepted from the caller and is not compared with the booking
amount. In the normal flow it comes from Reservation's quote, but a direct caller
could send a different value for their own booking.

## 10. Payment success

```http
POST /gateway/payment/confirm
Authorization: Bearer <passenger token>

{ "paymentId": 7, "isSuccess": true, "transactionRef": "TXN20261205001" }
```

### Step A - PaymentService

1. `[Authorize(Roles = "Passenger")]`.
2. Payment id positive; payment exists (404).
3. Ownership check via Reservation internal owner endpoint.
4. Status must be `Pending` (409 otherwise).
5. Normalize `TransactionRef` (trim, null, max 40).
6. Set `Status = Success`, save the payment row.
7. `POST http://localhost:5003/api/tickets/payment-update` directly (not through
   the gateway) with:
   - the passenger's `Authorization` header,
   - `X-Service-Key: <InternalAuth:ServiceKey>`,
   - `{ bookingId, paymentStatus: "Success", transactionRef }`.

### Step B - Reservation callback

`TicketsController.UpdatePayment` checks the service key first (constant time)
and requires a JWT. Then `TicketService.UpdatePayment`:

1. booking id valid; status is `Success` or `Failed`; booking exists;
2. booking not `Cancelled`;
3. if already `Confirmed` → return 200 (idempotent, no second email);
4. if not `PendingPayment` → 409;
5. set `Confirmed`, save;
6. send `Payment successful - {PNR}` email (best effort).

### Step C - Response

PaymentService returns:

```json
{
  "message": "Payment successful",
  "paymentId": 7,
  "status": "Success",
  "bookingStatus": "Confirmed"
}
```

The `bookingStatus` is the value returned by Reservation, not a value read from
PaymentDB.

### Failure window

If Reservation is unavailable or rejects the callback, PaymentService returns
500 after its payment row is already `Success`. There is no retry. Confirming
again returns 409 because the payment is no longer `Pending`. The booking can
remain `PendingPayment`. This is a documented consistency limitation.

## 11. Payment failure

Same endpoint with `"isSuccess": false`.

1. Payment row becomes `Failed` and is saved.
2. Callback sends `PaymentStatus: "Failed"`.
3. Reservation:
   - already `PaymentFailed` → 200 idempotent (no second restore);
   - not `PendingPayment` → 409;
   - set `PaymentFailed`, save;
   - strictly restore seats. Failure here → 500
     `"Booking was marked PaymentFailed but the reserved seats could not be
     restored."`;
   - send `Payment failed - {PNR}` email.
4. Payment response: `status: "Failed"`, `bookingStatus: "PaymentFailed"`.

Seat restoration is a conditional `UPDATE` that cannot push
`SeatsAvailable` above `TotalSeats`. If it would, Train returns 409, which the
Reservation restore treats as a downstream failure and turns into 500.

## 12. Cancellation

```http
POST /gateway/reservation/cancel
Authorization: Bearer <passenger token>

{ "pnr": "PNR261205061500123" }
```

```mermaid
sequenceDiagram
    participant C as Passenger
    participant R as Reservation
    participant P as Payment
    participant T as Train

    C->>R: POST /api/tickets/cancel
    R->>R: load booking, ownership, status
    alt Confirmed
        R->>P: POST /api/payments/refund (JWT)
        P->>P: ownership; Success -> Refunded
        R->>T: POST /api/seats/restore
    else PendingPayment
        R->>T: POST /api/seats/restore
    else PaymentFailed
        R->>R: no seat change (already restored)
    end
    R->>R: status = Cancelled; save; email
    R-->>C: 200 CancelResult
```

`TicketService.CancelTicket` (`194-250`) exact order:

1. Require user; trim PNR; empty → 400.
2. Load by PNR; missing → 404.
3. Not the owner → 404 (not 403), to hide existence.
4. Already `Cancelled` → 409.
5. Branch on the current status:
   - **Confirmed**: refund first, then restore seats strictly.
   - **PendingPayment**: restore seats strictly.
   - **PaymentFailed**: do nothing; the seats were already restored when the
     payment failed.
   - Anything else → 409.
6. Set `Cancelled` and save.
7. Send cancellation email (best effort).
8. 200:

```json
{ "message": "Ticket cancelled and payment refunded",
  "pnr": "PNR261205061500123", "status": "Cancelled" }
```

For a `PendingPayment` booking the message is `"Ticket cancelled"`. For
`PaymentFailed` it is also `"Ticket cancelled"`.

### What if the payment is already refunded?

`RefundAsync` (`513-529`) treats a downstream 409 as "already refunded" and
continues. Payment returns 409 only for `Refunded` (or non-success). Since the
booking is `Confirmed`, the payment should be `Success`, so 409 means a prior
refund. This makes a retried cancellation finish.

### Failure windows

- Refund fails (not 409): 500
  `"Payment could not be refunded. The booking was not cancelled."`; booking
  stays `Confirmed`, seats remain held.
- Refund succeeds but restore fails: 500
  `"Reserved seats could not be restored. The booking was not cancelled."`;
  booking stays `Confirmed` while the payment is `Refunded`. This is a
  reconciliation gap, deliberately chosen over releasing seats before the money
  is returned.

## 13. Refund outside cancellation

```http
POST /gateway/payment/refund
Authorization: Bearer <passenger token>

{ "bookingId": 10 }
```

1. Booking id positive; payment exists (404).
2. Ownership check.
3. Already `Refunded` → 409.
4. Not `Success` → 409.
5. Set `Refunded`, save.

This endpoint does **not** notify Reservation, restore seats, or change the
booking. In the intended flow it is called only by Reservation cancellation.
Because any authenticated passenger can call it and ownership passes for their
own booking, a passenger can refund while the booking remains `Confirmed`. This
is a known limitation, not an intended feature.

## 14. Exception handling path

Every service registers `ExceptionMiddleware` before Swagger, authentication and
controllers.

```mermaid
flowchart LR
    A[Request] --> M[ExceptionMiddleware]
    M --> AU[Authentication / Authorization]
    AU --> C[Controller]
    C --> S[Service]
    S -->|ApiException| M
    S -->|other Exception| M
    M -->|ApiException| J["{ statusCode, message }"]
    M -->|unknown| K["500 { message: 'An unexpected error occurred.' }"]
```

- `ApiException` sets the status and writes `{ "message": "..." }`.
- Any other exception is logged and becomes 500 with the generic message; no
  stack trace is returned.
- Framework 401/403 responses happen before the controller and are not produced
  by this middleware.
- `ApiException` in the callback service key check is thrown inside the
  controller and does go through the middleware.
- HTTP client failures are converted into `DownstreamServiceException` and then
  into `ApiException` by the calling service, so downstream transport details do
  not leak to the client.

## 15. Email workflow

Email is sent by ReservationService only:

| Event | Subject | Recipient |
|---|---|---|
| Booking created | `Ticket booked - {PNR}` | `Email` claim |
| Payment success callback | `Payment successful - {PNR}` | `Email` claim |
| Payment failure callback | `Payment failed - {PNR}` | `Email` claim |
| Cancellation | `Ticket cancelled - {PNR}` | `Email` claim |

`SendEmailSafeAsync` (`531-545`) skips a blank recipient, catches every
exception, and logs a warning. SMTP settings are placeholders in the PoC, so live
delivery is not verified. Email never changes the business outcome.

## 16. Cross-service failure matrix

| Failed dependency | Workflow | Result |
|---|---|---|
| PassengerService | Register/login | Request fails; existing tokens continue until expiry |
| PassengerService | Booking with a still-valid token | Works; JWT validation is local |
| TrainManagementService | Search, quote, seats | 5xx from that call; booking fails before any DB write |
| TrainManagementService | Booking after seats reduced | Save path still runs; if save fails, best-effort restore calls Train again and may also fail |
| TrainManagementService | Cancellation restore | 500; booking not cancelled |
| ReservationService | Payment ownership check | 500; no payment write |
| ReservationService | Payment callback | 500 after payment saved; booking may be stale |
| ReservationService | Train delete guard | 500 and no delete (fail safe) |
| PaymentService | Booking payment initiation | Booking marked failed, seats restored, 500 |
| PaymentService | Cancellation refund | 500; booking stays active |
| SMTP | Any email | Logged only; business outcome unaffected |

## 17. Concurrency and simultaneous operations

| Scenario | Mechanism | Outcome |
|---|---|---|
| Two passengers book the last seats | Conditional `UPDATE` on `SeatsAvailable` | One succeeds; the other gets 409 |
| Two bookings in the same class/date choose seats | `static SemaphoreSlim` | Seat numbers are assigned one at a time in this process |
| Two payments for one booking | Unique `BookingId` index + `DbUpdateException` | One succeeds; the other gets 409 |
| Two availability rows created | Unique index + read-back | One row, both requests succeed |
| Two success callbacks | Status check | First confirms; second returns 200 without changing anything |
| Two failure callbacks | Status check | First fails and restores; second returns 200 without a second restore |
| Success and failure callbacks race | Status checks | The first terminal transition wins; the other gets 409 |
| Two cancellations | Status check | One succeeds; the other sees `Cancelled` and gets 409 |
| Two direct refunds | No concurrency token | Both can pass the check and return 200; last write wins |
| Two confirms | No concurrency token | Both can pass the Pending check and save; callbacks may conflict |

The database constraints protect the most damaging invariants (negative seats,
duplicate payment). The process lock and status checks handle the common cases.
The gaps are listed honestly: no distributed lock, no row version, no retry.

## 18. Workflow summary table

| Workflow | Public? | Auth | Main writes | Main reads | Cross-service |
|---|---|---|---|---|---|
| Register | yes | none | PassengerDB | — | — |
| Login | yes | none | — | PassengerDB | — |
| Add train/station/class | no | Admin | TrainDB | TrainDB | — |
| Add fare | no | Admin | TrainDB | TrainDB | — |
| Search | yes | none | — | TrainDB | — |
| Quote | no | any JWT | — | TrainDB | — |
| Seat check | yes | none | TrainDB (lazy) | TrainDB | — |
| Book | no | Passenger | TrainDB seats, ReservationDB, PaymentDB | TrainDB | Train ×3, Payment |
| Read PNR | yes | none | — | ReservationDB | — |
| My tickets | no | Passenger | — | ReservationDB | — |
| Initiate payment | no | any JWT | PaymentDB | ReservationDB (owner) | Reservation |
| Confirm payment | no | Passenger | PaymentDB → booking | ReservationDB | Reservation callback |
| Cancel | no | Passenger | ReservationDB, PaymentDB, TrainDB | ReservationDB | Payment, Train |
| Refund direct | no | any JWT | PaymentDB | ReservationDB (owner) | Reservation |
| Delete train | no | Admin | TrainDB | ReservationDB | Reservation |
| Internal owner | no (direct port) | any JWT | — | ReservationDB | — |
| Payment callback | no (direct port) | JWT + service key | ReservationDB, TrainDB | ReservationDB | Train |

## 19. Cross-questions

**Q1. Why is validation before the train call?**
It rejects bad input without a network hop, and it gives deterministic messages
for local errors. It also means the reported error is not influenced by an
unrelated downstream failure.

**Q2. Why is the booking saved before payment is initiated?**
Payment needs a booking id and an amount. The booking must exist first. If
payment initiation fails, the booking is marked failed and seats are restored.

**Q3. Why reduce seats before saving the booking?**
To reserve inventory before creating the ticket. The reverse order could create a
ticket with no available seat. The price is compensation if the second step
fails.

**Q4. What exactly happens if the process crashes after reducing seats but before
saving the booking?**
Seats stay reduced with no booking. There is no automatic reconciliation. This is
the main consistency limitation of the compensation approach.

**Q5. Why does search fall back to capacity instead of creating availability?**
Search is a read-only listing for dates that may never be booked. Creating rows
for every train/class/date would explode the table. The row is created by
`check`/`reduce` when inventory is actually used.

**Q6. Why does the seat check create a row if it is "check"?**
Because availability is lazily initialized from capacity on first use. The
endpoint name reflects the main intent, not the side effect.

**Q7. Why does payment confirmation call Reservation instead of writing the
booking database?**
Each service owns its database. Payment cannot update BookingDB. The callback is
the only supported way to change booking status.

**Q8. Why is the callback not routed through the gateway?**
It is internal and uses a service key. Excluding `/internal` and calling the
service directly keeps it out of the public surface.

**Q9. What happens if the payment callback times out after Reservation
committed?**
Reservation has the new status, Payment returns 500, and the payment row is
already saved. A retry gets 409. The booking is actually correct; the reported
error is conservative. This is a failure-window trade-off.

**Q10. Why refund before restoring seats on cancellation?**
If the refund fails, nothing is released and the booking stays valid. If the
restore fails after the refund, the booking stays `Confirmed` and visible for
reconciliation. The alternative could oversell the released seats.

**Q11. Why does a `PaymentFailed` cancellation not restore seats?**
The failure path restored them already. Restoring again would exceed the total,
and the conditional update would reject it.

**Q12. Why can the same cancellation be retried after a 409 from refund?**
`RefundAsync` treats 409 as "already refunded". The retry then proceeds to seat
restore and cancellation.

**Q13. Can another passenger cancel my booking?**
No. The service loads the booking and compares `UserId`; a mismatch returns 404.

**Q14. Can another passenger read my booking by PNR?**
Yes. The PNR endpoint is public and intentionally not ownership-checked in this
PoC. This is a privacy limitation.

**Q15. What prevents negative seats under concurrency?**
The conditional SQL update in `TrainRepo.TryReduceSeats`: it only decrements when
`SeatsAvailable >= count`, and the database evaluates the condition atomically
for that row.

**Q16. What prevents two bookings from getting the same seat number?**
The static assignment lock plus reading taken seats inside the lock. It is
single-process only.

**Q17. Why is the lock static?**
The service is scoped per request, so a static lock is shared by all requests in
the process. An instance lock would not coordinate them.

**Q18. What is the difference between 409 during booking and 500?**
409 means a business conflict: not enough seats, duplicate payment, already
cancelled, invalid status. 500 means an unexpected failure or a dependency that
could not complete the operation. The code maps these deliberately.

**Q19. Why are downstream 400/404 errors preserved?**
They are meaningful to this client: a missing fare or invalid class should not
look like an outage. Only transport failures and unexpected statuses become 500.

**Q20. Where does the booking amount come from?**
From the quote: `FarePerPassenger × passengerCount`, rounded to 2 decimals away
from zero. The client cannot set it.

**Q21. Why is the transaction reference not stored on the booking?**
The booking schema has no such column and the LLD does not require it. It lives
in PaymentDB. Reservation's callback DTO carries it but ignores it. This is an
audit gap.

**Q22. What if SMTP is unavailable?**
The booking, payment and cancellation still succeed; the send is caught and
logged. Email is not a business invariant.

**Q23. What happens if TrainManagementService is down during search?**
The client receives a 502/5xx through the gateway (YARP proxy error) or a
connection failure on the direct port. The gateway has no retry. The service
itself is not involved, so no DB change happens.

**Q24. What happens if PaymentService is down during cancellation?**
Reservation returns 500 and does not cancel. Seats stay held. The user can retry
after Payment recovers.

**Q25. Why is the admin token checked at the controller and not in the gateway?**
The gateway does not validate JWTs. Each service enforces its own role rules, so
direct service calls are protected too.
