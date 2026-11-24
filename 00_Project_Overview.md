# 00 - Project Overview

This document explains the Online Railway Reservation System as it exists in the
source code today. It is a study guide for a viva, not a design proposal. Every
statement below is based on the code in this repository unless it is explicitly
marked as a limitation or as "not implemented".

## 1. The problem

A railway reservation system must let passengers find trains, see seat
availability, book seats, pay for a ticket and cancel it, while an administrator
maintains trains, routes, classes and fares. The system must also prevent simple
abuse, such as booking with a passenger token as an administrator, paying for
somebody else's booking, or calling an internal callback directly.

This project is a proof of concept (PoC). It demonstrates a working,
service-oriented implementation of those use cases with:

- four independently deployable ASP.NET Core services,
- four SQL Server databases,
- one YARP API gateway,
- JWT-based authentication and role-based authorization,
- one NUnit test project with 46 executed tests.

## 2. Objectives of the implementation

1. Separate passenger identity, train inventory, reservation and payment into
   four services with clear ownership.
2. Expose a single external entry point through the gateway on port 5000.
3. Keep each service's database private; no service reads another service's
   database.
4. Implement the complete happy path: admin setup, search, booking, payment,
   ticket viewing, cancellation and refund.
5. Implement the important failure paths: duplicate data, insufficient seats,
   failed payment, repeated callbacks, cancellation of a failed booking.
6. Apply security in depth where the PoC allows it: password hashing, JWT,
   role checks, booking ownership checks, and a service key for the internal
   payment callback.
7. Stay beginner-friendly: no message broker, no distributed transaction, no
   container orchestration, no CQRS.

## 3. Actors

| Actor | How the actor is represented | Main actions |
|---|---|---|
| Passenger | `Passenger` row with `Role = "Passenger"`; JWT with `UserId`, `Email`, `Role` | Register, login, search, quote, check seats, book, confirm or fail payment, view own tickets, cancel own booking |
| Administrator | `Passenger` row with `Role = "Admin"`, seeded at PassengerService startup | Login, create/update/delete trains, add/update stations, add classes, add/update fares |
| Internal service caller | Another microservice using a valid JWT, and for the payment callback also the `X-Service-Key` header | Check whether a train has bookings, look up a booking owner, push a payment result |
| Evaluator / developer | Swagger UI, curl, `dotnet test` | Inspect and exercise the system |

There is no separate `Admin` table. Admin and Passenger are the same entity type
with a different `Role`. This keeps login and the JWT contract uniform.

## 4. Implemented features

### 4.1 Fully implemented

- Passenger registration with trimming, email validation, password strength
  validation, duplicate-email handling and PBKDF2 hashing.
- Passenger and Admin login with JWT issuing (HS256, 120 minutes by default).
- Admin seeding at startup when `Admin:Password` is configured and no Admin row
  exists.
- Train CRUD (create, read, list, update, delete) with an Admin-only write API.
- Station add/update, class add, fare add/update.
- Train search by source, destination and date, including run-day filtering and
  per-class seat availability.
- Fare quotation: `distance * BaseFare * ClassMultiplier`, rounded to two
  decimals with `MidpointRounding.AwayFromZero`.
- Per-date, per-class seat inventory, created lazily from the class capacity.
- Booking with 1-6 passengers, PNR generation, seat number assignment,
  `PendingPayment` status, and payment initiation.
- Payment confirmation for success and failure, with booking status update and
  seat restoration on failure.
- Ticket read by PNR, own-booking list, cancellation, refund of a confirmed
  booking and seat restoration.
- Payment read, refund, and ownership checks for init, confirm, read and refund.
- Service-key protection on `POST /api/tickets/payment-update`.
- Global exception middleware in every service with a consistent `{ "message" }`
  error body.
- Gateway routing for six path families and forwarding of the `Authorization`
  header unchanged.
- 46 automated tests covering services, controllers, security behavior, route
  configuration and gateway forwarding.

### 4.2 Partially implemented or intentionally limited

- Email is composed and sent through `System.Net.Mail.SmtpClient`, but the
  tracked SMTP host is a local placeholder. Failures are logged and ignored.
  Delivery is therefore not verified.
- Seat-number allocation is protected by an in-process `SemaphoreSlim`. It is
  correct for one ReservationService process, not for a multi-instance
  deployment.
- Cross-service consistency uses compensation, not distributed transactions.
  If a later step fails, the earlier database changes are not rolled back
  atomically.
- `GET /api/tickets/{pnr}` is public by design. Anyone who knows a PNR can read
  that ticket.
- The internal endpoints use a normal JWT but no separate service identity
  (except the callback's `X-Service-Key`). A valid JWT can call the booking
  existence and owner endpoints directly on port 5003.
- Payment confirmation is a simulated callback. There is no real payment
  gateway, signature verification or webhook retry queue.

### 4.3 Not implemented (do not claim otherwise)

- No refresh tokens, token revocation, logout, password reset or account lockout.
- No seat-level locking in SQL Server and no unique constraint across bookings
  for `(TrainId, JourneyDate, Class, SeatNo)`. Only `(BookingId, SeatNo)` is
  unique inside a booking.
- No background retry for failed seat restoration or failed payment callbacks.
- No TLS termination, rate limiting or WAF at the gateway.
- No distributed tracing, centralized logging or health-check endpoints.
- No automated end-to-end test against all five live processes in the test
  project. The gateway test uses an in-process stub destination.
- The project is not production-ready. Secrets must be replaced, email must be
  configured, multiple instances need a distributed seat lock, and the public
  PNR endpoint needs a product decision.

## 5. Architecture

```mermaid
flowchart LR
    U[Passenger / Admin / Swagger] -->|HTTP :5000| G[YARP API Gateway]
    G -->|/gateway/passenger| P[PassengerService :5001]
    G -->|/gateway/train /fare /seats| T[TrainManagementService :5002]
    G -->|/gateway/reservation| R[ReservationService :5003]
    G -->|/gateway/payment| PAY[PaymentService :5004]

    P --- PD[(PassengerDB)]
    T --- TD[(TrainDB)]
    R --- RD[(ReservationDB)]
    PAY --- PAD[(PaymentDB)]

    R -->|GET train, quote, reduce/restore seats| T
    R -->|POST initiate, refund| PAY
    PAY -->|GET booking owner| R
    PAY -->|POST payment-update + X-Service-Key| R
    T -->|GET train has bookings| R
```

Important properties of this diagram:

- The gateway has no business logic and no authentication logic. It forwards
  requests, including the `Authorization` header.
- The four databases are separate. There is no foreign key between databases.
- Direct service-to-service calls use the service ports (5001-5004), not the
  gateway.
- `/internal/*` routes are reachable only by calling ReservationService directly
  on port 5003.

## 6. Service responsibilities

| Service | Port | Database | Owns | Does not own |
|---|---:|---|---|---|
| PassengerService | 5001 | PassengerDB | Credentials, roles, JWT issuing, Admin seeding | Trains, bookings, payments |
| TrainManagementService | 5002 | TrainDB | Trains, stations, classes, fares, per-date availability | Who booked, whether a payment succeeded |
| ReservationService | 5003 | ReservationDB | Bookings, passengers per booking, PNR, seat numbers, booking status, cancellation orchestration, email | Train master data, payment row |
| PaymentService | 5004 | PaymentDB | Payment row, payment status, refund status, simulated confirmation | Booking status (it asks ReservationService) |
| ApiGateway | 5000 | none | Routing only | Any validation or data |

The ownership boundary is the reason for the distributed workflow. For example,
ReservationService cannot update a Payment row, and PaymentService cannot update
a Booking row. They call each other.

## 7. Technology stack and why

| Technology | Version used | Why it fits this project | Alternative and trade-off |
|---|---|---|---|
| C# / .NET 10 | `net10.0` | Modern, strongly typed, async-first, good tooling in VS Code | Java/Spring or Node would work but change the learning stack |
| ASP.NET Core Web API | 10.0.x | Controllers, model binding, filters, DI, JWT middleware built in | Minimal APIs are shorter but less explicit for a viva |
| Entity Framework Core | 10.0.15 | LINQ queries, migrations, check constraints, `ExecuteUpdateAsync` | Dapper is faster to tune but requires manual SQL and mapping |
| SQL Server Express | local `.\SQLEXPRESS` | Free, familiar, supports constraints, transactions and EF tooling | SQLite is simpler but less representative; PostgreSQL is possible |
| YARP | 2.3.0 | Configuration-based reverse proxy for .NET, easy path transforms | Ocelot is older; Nginx adds another runtime |
| JWT Bearer | `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.15 | Stateless authentication across four services | Server-side sessions need shared state |
| PBKDF2 | `Rfc2898DeriveBytes.Pbkdf2` in .NET | Standard password hashing, no extra package, configurable work factor | BCrypt/Argon2 are also good but add a dependency |
| NUnit + Moq | NUnit 3.14.0, Moq 4.20.72 | Clear fixtures, parameterized tests, easy interface mocking | xUnit is equally valid |
| Swashbuckle | 6.6.2 | Swagger UI for manual demos | NSwag is an alternative |

Package versions come from the `.csproj` files. The EF CLI version is pinned
locally in `.config/dotnet-tools.json`.

## 8. Why microservices, four databases, YARP, REST, EF Core and JWT?

These are common viva questions, so the short answers are collected here.

**Why microservices?** The domain has four natural ownership boundaries:
identity, inventory, reservation and payment. Each has a different reason to
change. The PoC also demonstrates service-to-service communication and
compensation, which a monolith would hide.

**Why four databases?** Database-per-service prevents one service from reading
or writing another service's tables. It makes ownership explicit and forces the
integration to happen through APIs. The cost is that there are no cross-database
foreign keys or transactions.

**Why YARP?** The browser or client needs one stable address. YARP gives a
single port, path-based routing, and a place to add TLS/rate limiting later.
Because it forwards the JWT unchanged, the services stay responsible for
authorization.

**Why REST/JSON over HTTP?** The operations map naturally to resources
(`/api/trains`, `/api/tickets`, `/api/payments`). JSON is easy to inspect in
Swagger and curl. For a PoC, a message broker would add infrastructure without
improving the learning outcome.

**Why EF Core?** The schema is small, the relationships are simple, and
migrations keep the database reproducible. `ExecuteUpdateAsync` still allows a
conditional SQL update for the seat-count race.

**Why JWT?** Four services must trust the same caller without a shared session
store. A signed token carries `UserId`, `Email` and `Role`, and every service
validates it locally with the same key, issuer and audience.

**Why not a shared JWT key in source control?** A secret signing key in Git is a
leaked key. All four tracked `appsettings.json` files instead contain the same
development placeholder, `REPLACE_WITH_LOCAL_DEV_JWT_SIGNING_KEY`. The startup
guard rejects only a missing key, so this predictable value is used unless the
developer overrides it through .NET user-secrets or an environment variable.
That is a documented limitation for any shared deployment. The same override
approach applies to `Admin:Password` and `InternalAuth:ServiceKey`, which are
empty in tracked configuration.

## 9. HLD-to-implementation mapping

| HLD expectation | Implementation |
|---|---|
| Passenger registration and login | `PassengerService/Controllers/AccountController.cs`, `Services/AccountService.cs`, `Helpers/SecurityHelper.cs` |
| Role-based access | `[Authorize(Roles = "Admin")]` on train/fare writes; `[Authorize(Roles = "Passenger")]` on booking, own tickets, cancel and payment confirm |
| Train and route management | `TrainManagementService/Services/TrainService.cs`, `TrainsController.cs` |
| Fare calculation | `TrainService.GetQuote` at `TrainService.cs:321` |
| Seat availability | `Availability` table, `TrainRepo.TryReduceSeats` and `TryRestoreSeats` |
| Booking and PNR | `ReservationService/Services/TicketService.cs:54`, `GeneratePnr` at line 337 |
| Payment | `PaymentService/Services/PaymentService.cs` |
| Cancellation and refund | `TicketService.CancelTicket` at line 194; `PaymentService.Refund` at line 140 |
| One external entry point | `ApiGateway/appsettings.json` routes and `Program.cs` |
| Consistency without distributed transactions | Compensation in `TicketService` and clear 500 messages |

## 10. How the pieces fit together (one request)

A booking request shows the architecture in one line:

```mermaid
sequenceDiagram
    participant C as Passenger
    participant G as Gateway
    participant R as ReservationService
    participant T as TrainManagementService
    participant P as PaymentService
    C->>G: POST /gateway/reservation/book + JWT
    G->>R: POST /api/tickets/book + JWT
    R->>T: GET /api/trains/{id}
    R->>T: POST /api/fares/quote
    R->>T: POST /api/seats/reduce
    R->>R: Save booking + assign seats
    R->>P: POST /api/payments/initiate
    P->>R: GET /internal/bookings/{id}/owner
    P-->>R: 201 paymentId
    R-->>G: 201 pnr, seats, paymentId
    G-->>C: 201 response
```

Full traces, including failure branches, are in
`08_Complete_End_to_End_Workflows.md`.

## 11. Trade-offs and known limitations

| Decision | Benefit | Cost / limitation |
|---|---|---|
| Four services, four databases | Clear ownership, independent evolution | No distributed transaction, more network calls |
| JWT with shared symmetric key | Stateless auth across services | Key rotation and revocation are not implemented |
| Admin row in the Passenger table | One login contract | Admin creation only through seeding |
| PNR is time-based | Simple and readable | Collision is possible; unique index turns it into a 500, no retry |
| Seat numbers assigned in the service | Works without a seat table | In-process lock only; no cross-booking uniqueness in SQL |
| Payment callback is synchronous HTTP | Easy to trace in a demo | No retry queue; a failed callback needs manual reconciliation |
| Public PNR lookup | Matches the LLD | No ownership enforcement |
| `GET /internal/...` uses ordinary JWT | Reuses existing auth | Not a true service identity, except for the callback key |
| Email via local SMTP placeholder | Shows the integration point | Delivery not verified |
| Docs kept in repo | Good for evaluation | `README.md` and `IMPLEMENTATION_PROGRESS.md` contain stale security statements; trust the code and this guide |

## 12. Quick facts to remember

- Gateway: `http://localhost:5000`; services: `5001`-`5004`.
- Six gateway route families: passenger, train, fare, seats, reservation,
  payment.
- Four service databases, nine tables in total:
  `Passenger`, `Train`, `Station`, `TrainClass`, `Fare`, `Availability`,
  `Booking`, `BookingPassenger`, `Payment`.
- Booking statuses: `PendingPayment`, `Confirmed`, `PaymentFailed`, `Cancelled`.
- Payment statuses: `Pending`, `Success`, `Failed`, `Refunded`.
- One JWT issuer: PassengerService. Four validators: Passenger, Train,
  Reservation, Payment.
- One internal callback key header: `X-Service-Key`.
- 46 tests, 0 failures, verified on 2026-11-25 with `dotnet test`.

## 13. Viva questions and follow-ups

**Q1. What problem does this project solve?**
It is a railway reservation PoC: an admin manages trains, routes and fares, and a
passenger searches, books, pays and cancels tickets. It is split into four
services so each part owns its data.

Follow-up: *Why not one application?* One application is simpler, but the
project is specifically demonstrating service boundaries, gateway routing and
cross-service consistency.

**Q2. Which service issues the JWT?**
PassengerService, in `SecurityHelper.CreateToken`. The other services only
validate it. This avoids four different token formats.

Follow-up: *What happens if the keys differ?* Validation fails with 401. All
four services must share the same `Jwt:Key`.

**Q3. Why is there no Admin table?**
An Admin is a `Passenger` row with `Role = "Admin"`. This keeps one credential
table and one login endpoint. The Admin is created only by `AdminSeeder`.

Follow-up: *Can someone register as Admin?* No. `AccountService.Register`
hard-codes `Role = "Passenger"`.

**Q4. Why does the gateway not check roles?**
Authorization belongs to the service that owns the resource. The gateway would
need to know every route's policy, and that would duplicate rules. It forwards
the token unchanged.

Follow-up: *Then why have a gateway at all?* One external address, path
translation, and a future place for TLS and rate limiting.

**Q5. Where is the fare calculated?**
In `TrainManagementService`, `TrainService.GetQuote` at
`TrainService.cs:321`. ReservationService calls it and trusts the result.

Follow-up: *Could ReservationService calculate it instead?* It would need fare
and station data, which belongs to TrainManagementService. That would break the
ownership boundary.

**Q6. What happens if the payment service is down during booking?**
ReservationService has already saved the booking and reduced seats. It catches
`DownstreamServiceException`, marks the booking `PaymentFailed`, restores seats
on a best-effort basis, and returns 500 with a message that says exactly what
happened.

Follow-up: *Is that atomic?* No. If the restore also fails, the seats can stay
reduced. This is a documented compensation limitation.

**Q7. Is the system production-ready?**
No. The tracked JWT key is a predictable development placeholder, the Admin
password is empty until configured, email is not configured, the seat lock is
in-process, the PNR endpoint is public, and there is no retry or reconciliation
process.

**Q8. What is the most important security addition beyond the basic HLD?**
The payment callback requires both a valid JWT and the shared `X-Service-Key`.
Without the key, an ordinary passenger who learns the URL gets 401. This is
verified by `ReservationCallbackAuthTests`.

Follow-up: *Why also keep the JWT?* The callback still needs a caller identity,
and PaymentService forwards the passenger's token. The key adds service
authentication; the JWT keeps the existing contract.

**Q9. How is a passenger prevented from reading another passenger's payment?**
`PaymentService.EnsureOwnership` calls
`GET /internal/bookings/{bookingId}/owner` on ReservationService. A mismatch
returns 404, which hides existence. Admins bypass the check.

Follow-up: *Why 404 and not 403?* 403 would confirm that the payment exists.

**Q10. How does the system stop two bookings from taking the same seat number?**
Seat-number assignment is inside a static `SemaphoreSlim`, and the repository
queries only active bookings (`PendingPayment`, `Confirmed`). The database
uniqueness is per booking, not across bookings.

Follow-up: *What if two ReservationService instances run?* The lock is per
process, so the guarantee weakens. A database-level seat allocation would be
needed.

**Q11. Why is `GET /gateway/reservation/{pnr}` public?**
It matches the LLD. The code deliberately does not enforce ownership there.
This is a known limitation, not an oversight.

**Q12. What evidence shows the project works?**
There are 46 passing NUnit tests, and the repository contains live end-to-end
verification notes against SQL Server Express and the five processes. The email
delivery and multi-instance behavior remain unverified.

Follow-up: *Are all 46 tests integration tests?* No. Most are unit/contract
tests with mocks; one configuration test reads the gateway settings and two
gateway proxy cases use an in-process destination. The live journey was
verified separately and is described in `IMPLEMENTATION_PROGRESS.md`.

**Q13. Where would you add rate limiting?**
At the gateway, because it is the single external entry point. It is not
implemented today.

**Q14. What is the first thing you would fix before deployment?**
Replace all placeholders with real secrets, configure SMTP, decide the PNR
access policy, and move seat allocation to a database-safe mechanism.
