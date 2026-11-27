# Online Railway Reservation System — Internal Evaluation Master Guide

Prepared for the internal technical evaluation on 2026-11-27. This guide is based on the actual
repository at `C:\CG\OnlineRailwayReservationSystem`, inspected from the current source; the recorded
test run is from 2026-11-27. It uses the security fixes already committed and the current NUnit suite
(46 tests).

**How to use this document**

- Read Sections A–F once, slowly, to understand the system.
- Rehearse Sections G and O out loud; that is what you will actually do in the room.
- Use Section L when the evaluator opens a random file.
- Use Section N for cross-questioning and Section P for last-minute revision.
- Every code reference has the form `Relative/Path/File.cs:line`.
- No real secret is printed anywhere in this document. Placeholder configuration, empty slots and
  obviously fabricated test strings are described; actual keys, passwords and credentials are not.

---

## Table of Contents

- [SECTION A — Introduction, Project Overview and Architecture](#section-a--introduction-project-overview-and-architecture)
  - [A1. Self-introduction](#a1-self-introduction)
  - [A2. Project introduction](#a2-project-introduction)
  - [A3. Architecture](#a3-architecture)
  - [A4. Complete YARP API Gateway implementation](#a4-complete-yarp-api-gateway-implementation)
- [SECTION B — LLD, Requirements and Database Design](#section-b--lld-requirements-and-database-design)
  - [B1. LLD explanation](#b1-lld-explanation)
  - [B2. LLD diagrams](#b2-lld-diagrams)
  - [B3. Requirements](#b3-requirements)
  - [B4. Database design](#b4-database-design)
  - [B5. Entity Framework Core](#b5-entity-framework-core)
- [SECTION C — Complete Project Execution Flow](#section-c--complete-project-execution-flow)
  - [C1. Application startup](#c1-application-startup)
  - [C2. Complete HTTP request execution](#c2-complete-http-request-execution)
  - [C3. Registration flow through every file](#c3-registration-flow-through-every-file)
  - [C4. Login flow](#c4-login-flow)
  - [C5. Admin workflow](#c5-admin-workflow)
  - [C6. Passenger workflow](#c6-passenger-workflow)
  - [C7. Inter-service communication](#c7-inter-service-communication)
- [SECTION D — Dependency Injection and Repository Pattern](#section-d--dependency-injection-and-repository-pattern)
- [SECTION E — JWT, Authentication and Security](#section-e--jwt-authentication-and-security)
- [SECTION F — Exception Handling and Middleware](#section-f--exception-handling-and-middleware)
- [SECTION G — Swagger, REST APIs and Practical Demonstration](#section-g--swagger-rest-apis-and-practical-demonstration)
  - [G1. Swagger implementation](#g1-swagger-implementation)
  - [G2. Complete API reference](#g2-complete-api-reference)
  - [G3. Complete Swagger demonstration script](#g3-complete-swagger-demonstration-script)
- [SECTION H — Complete Validations](#section-h--complete-validations)
- [SECTION I — Unit Testing, NUnit and Moq](#section-i--unit-testing-nunit-and-moq)
- [SECTION J — C# Fundamentals and Coding Questions](#section-j--c-fundamentals-and-coding-questions)
- [SECTION K — API and Web Concepts](#section-k--api-and-web-concepts)
- [SECTION L — Random Source Code Explanation Preparation](#section-l--random-source-code-explanation-preparation)
- [SECTION M — Challenges, Design Decisions and Future Scope](#section-m--challenges-design-decisions-and-future-scope)
- [SECTION N — Master Viva and Cross-Questioning](#section-n--master-viva-and-cross-questioning)
- [SECTION O — Tomorrow's Evaluation Execution Checklist](#section-o--tomorrows-evaluation-execution-checklist)
- [SECTION P — Last-Minute Revision](#section-p--last-minute-revision)
- [Verification Summary](#verification-summary)

---

# SECTION A — Introduction, Project Overview and Architecture

## A1. Self-introduction

**Spoken answer (about 50 seconds)**

> Good morning sir. I am a Computer Engineering graduate currently in training, where I have been
> learning C#, .NET and ASP.NET Core. My main project in this training is an Online Railway
> Reservation System, a backend built as four ASP.NET Core Web API microservices behind a YARP API
> gateway. I implemented passenger registration and JWT login, admin management of trains, stations,
> classes and fares, train search, fare calculation, seat availability, booking with PNR and seat
> numbers, payment confirmation, cancellation with refund and seat restoration, and email
> notifications. I also wrote the SQL Server database layer with Entity Framework Core, added
> role-based authorization and service-to-service protection, and covered the behaviour with
> NUnit and Moq tests. In this evaluation I can walk you through the code and demonstrate the complete
> flow using Swagger.

Do not claim years of experience, certifications or achievements that are not true. If asked about
your background, keep it factual: graduate, trainee, this project.

## A2. Project introduction

### 30-second version

> The project is a backend proof of concept for an online railway reservation system. A passenger
> registers and logs in, searches trains by route and date, checks fare and seats, books one to six
> passengers, confirms or fails a simulated payment, views tickets, and cancels with refund. An
> administrator manages trains, stations, classes and fares. The system is split into four
> microservices, each with its own SQL Server database, and all external traffic enters through a
> YARP gateway.

### Two-minute version

> The problem is that a railway reservation backend has several concerns that change at different
> speeds: identity, timetable and inventory, bookings, and payments. I separated those concerns into
> four services. PassengerService owns registration, login and the seeded administrator. It is the
> only service that issues JWTs. TrainManagementService owns trains, stations, classes, fare rules,
> search and per-date seat inventory. ReservationService owns bookings, booking passengers, PNRs,
> seat numbers, cancellation and email notifications. PaymentService owns payment records and the
> simulated payment lifecycle. A YARP gateway on port 5000 exposes six clean path families and
> forwards the Authorization header unchanged, while services validate the JWT themselves.
>
> Services share data only through HTTP. ReservationService asks TrainManagementService for a fare
> quote, then asks it to reduce seats, then asks PaymentService to create a pending payment. When the
> passenger confirms, PaymentService saves the result and calls an internal ReservationService
> endpoint with a service key. Cancellation reverses the flow: PaymentService refunds, and
> TrainManagementService restores seats. Because there is no distributed transaction, the code uses
> compensation steps and careful ordering, and the known failure windows are documented.
>
> Data is stored in four SQL Server databases with nine tables. Each database has real foreign keys
> inside itself; cross-service identifiers such as Booking.UserId and Payment.BookingId are logical
> references only. The code is layered: controller, service, repository, EF Core DbContext. DTOs keep
> entities off the wire. Security uses PBKDF2 password hashing, HS256 JWTs with UserId, Email and Role
> claims, role-based authorization, booking-ownership checks and an X-Service-Key header for the
> payment callback. The current automated suite has 46 NUnit tests using Moq and a small in-process
> gateway test.

### Problem statement

A railway operator needs one backend where passengers can find a train, know the fare and seat
availability, reserve seats for several travellers, pay, and cancel. The operator also needs a
controlled admin channel to maintain the timetable and pricing, and the system must keep booking,
payment and seat data consistent even though they live in different services.

### Project objectives

1. Passenger registration and JWT login; one seeded administrator.
2. Admin management of trains, stations, classes and fares.
3. Train search by source, destination and journey date.
4. Distance-based fare quotation and per-date seat availability.
5. Booking for one to six passengers with PNR and seat numbers.
6. Pending payment at booking time; confirmation or failure updates the booking.
7. Cancellation with refund and seat restoration.
8. Email notification through SMTP without letting email failure break a booking.
9. A single gateway entry point that forwards the JWT.
10. Automated tests for services, security, configuration and gateway routing.

### Actors

| Actor | How it exists in the system | What it can do |
|---|---|---|
| Passenger | A `Passenger` row with `Role = "Passenger"` | Register, log in, search, quote, check seats, book, confirm or fail payment, view own tickets, cancel own booking |
| Administrator | A `Passenger` row with `Role = "Admin"`, seeded at PassengerService startup | Log in, create/update/delete trains, add/update stations, add classes, add/update fares |
| Internal service caller | A microservice using a forwarded JWT, and for the payment callback also `X-Service-Key` | Check whether a train has bookings, look up a booking owner, push a payment result |
| Email system | SMTP server configured in ReservationService | Receive booking, payment and cancellation emails |
| Evaluator/developer | Swagger UI, `dotnet test` | Inspect and demonstrate the system |

There is no Admin table. Admin and Passenger are the same entity with a different `Role`. That keeps
one login path, one JWT contract and one user table.

### Main features

- Registration with trimming, email validation, password strength, duplicate-email handling, PBKDF2
  hashing and forced `Passenger` role.
- Login for Passenger and Admin, returning a JWT.
- Startup seeding of exactly one Admin when credentials are configured and no Admin exists.
- Train CRUD, station maintenance, class creation, fare rule maintenance, all Admin-only on writes.
- Search by source, destination and date with run-day filtering and seat counts per class.
- Fare quote = `distance × BaseFare × ClassMultiplier`, rounded to two decimals away from zero.
- Lazy per-date seat inventory created from class capacity.
- Booking for 1–6 passengers, PNR, seat numbers, `PendingPayment` status, payment initiation.
- Payment confirm/fail, booking status update, seat restore on failure.
- Ticket by PNR, own-booking list, cancellation by status, refund, seat restore.
- Payment read/refund with booking-ownership checks; service-key protected callback.
- Global exception middleware in every service with a consistent `{ "message" }` error body.
- Gateway routing for six path families with Authorization forwarding.
- 46 automated tests.

### Technology stack and purpose

| Technology | Version / configuration in this repo | Purpose in this project |
|---|---|---|
| C# / .NET | `net10.0` | Language and runtime for all services |
| ASP.NET Core Web API | Controllers + `[ApiController]` | HTTP endpoints and JSON |
| Entity Framework Core | 10.0.15, SQL Server provider | ORM, LINQ queries, migrations |
| SQL Server Express | `.\SQLEXPRESS`, trusted connection | Four relational databases |
| JWT Bearer authentication | `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.15 | Token validation in each service |
| `System.IdentityModel.Tokens.Jwt` | transitively with JwtBearer | Token creation in PassengerService |
| PBKDF2 | `Rfc2898DeriveBytes.Pbkdf2`, SHA-256, 100,000 iterations, 32-byte hash, 16-byte salt | Password hashing |
| YARP | `Yarp.ReverseProxy` 2.3.0 | API gateway / reverse proxy |
| Swagger / Swashbuckle | `Swashbuckle.AspNetCore` 6.6.2 | Interactive API documentation on each service |
| HttpClient | typed clients via `AddHttpClient` | Synchronous REST calls between services |
| SMTP | `System.Net.Mail.SmtpClient` | Booking, payment and cancellation emails |
| NUnit | 3.14.0 | Test framework |
| Moq | 4.20.72 | Mocking interfaces in unit tests |
| `Microsoft.AspNetCore.Mvc.Testing` | 10.0.15 | In-process gateway integration test |

Not used: RabbitMQ, Kafka, Redis, Docker, Angular frontend, real payment gateway.

## A3. Architecture

### What is microservices architecture?

Microservices architecture builds one system as several independently deployable services, each
owning a business capability and usually its own data store. Services communicate through network
calls instead of in-process method calls.

### Why this project uses microservices

- The four areas change for different reasons: identity, timetable/inventory, bookings, payments.
- Each service can be reasoned about, tested and deployed separately.
- Each database is owned by exactly one service, so no service reaches into another service's tables.
- The training project explicitly required a microservices design with a gateway.

### Monolith versus microservices (spoken comparison)

> In a monolith, all modules run in one process and usually share one database. A call between
> booking and payment is just a method call, and a database transaction can cover both. That is
> simpler. In this project we chose microservices because the requirement was to practise service
> boundaries and an API gateway. The price is that a cross-service operation is now several HTTP
> calls, so we lose a single ACID transaction. We handle that with compensation logic, idempotent
> callbacks and clear status machines, and we document the remaining failure windows honestly.

| Aspect | Monolith | This microservices project |
|---|---|---|
| Deployment | One unit | Five processes (four services + gateway) |
| Data | One database possible | Four databases, one owner each |
| Cross-module call | Method call | HTTP + JSON |
| Transaction | One local transaction | Local transactions + compensation |
| Failure handling | Exceptions in-process | Timeouts, 5xx, retries, compensation |
| Testing | In-process | Unit tests plus targeted integration tests |
| Operational cost | Lower | Higher |

### Why these four services

| Service | Responsibility | Port | Database | Key tables |
|---|---|---|---|---|
| PassengerService | Registration, login, JWT issuing, seeded Admin | 5001 | PassengerDB | `Passenger` |
| TrainManagementService | Trains, stations, classes, fares, search, seat inventory | 5002 | TrainDB | `Train`, `Station`, `TrainClass`, `Fare`, `Availability` |
| ReservationService | Booking, PNR, seat numbers, ticket reads, cancellation, email | 5003 | ReservationDB | `Booking`, `BookingPassenger` |
| PaymentService | Pending payment, confirmation, failure, refund | 5004 | PaymentDB | `Payment` |
| ApiGateway | Single entry point, path routing, header forwarding | 5000 | none | none |

Why each has its own database: the owner is unambiguous. Only TrainManagementService writes
availability; only ReservationService writes bookings. There are no cross-database foreign keys, so a
schema change in one service cannot break another database. The cost is that referential integrity
across services is logical and must be enforced by workflow and validation.

### Layered architecture inside every service

```
HTTP request
   |
Controller        (routing, status codes, claims extraction)
   |
Service           (business rules, validation, orchestration)
   |
Repository        (EF Core queries and persistence)
   |
DbContext         (change tracking, mapping, constraints)
   |
SQL Server database
```

- **Controller**: `[ApiController]`, route attributes, `[Authorize]`, returns `IActionResult`.
- **Service**: business decisions and validation; throws `ApiException` with an HTTP status.
- **Repository**: interface + EF Core implementation; no HTTP concerns.
- **DTO**: request/response shapes; entities never leave the API.
- **Model/entity**: database shape with navigation properties.
- **DbContext**: `DbSet`, Fluent API, indexes, check constraints.
- **Helper**: `SecurityHelper`, `AdminSeeder`, `ApiException`, `ExceptionMiddleware`, `UserClaims`,
  `EmailSender`.
- **Client**: typed `HttpClient` wrappers for other services (`TrainClient`, `PaymentClient`,
  `ReservationClient`).

How the layers communicate: controller calls a service interface; the service calls repository or
client interfaces; the repository calls the DbContext. Dependency injection provides the concrete
objects. The service layer never sees `HttpContext` directly except through `IHttpContextAccessor`
where it must forward the current Authorization header or read the caller's email.

### Separation of concerns, cohesion and coupling

- Controllers only translate HTTP to service calls.
- Services own rules such as "1 to 6 passengers" and "refund before restoring seats".
- Repositories own query shape and persistence.
- Clients own timeouts, headers and error translation.
- Result: high cohesion inside each class and low coupling between layers, because each layer
  depends on interfaces, not concrete classes.

### SOLID principles actually visible

| Principle | Actual evidence |
|---|---|
| Single Responsibility | `AccountService` handles register/login only; `EmailSender` only sends mail; `SecurityHelper` only security primitives |
| Open/Closed | Services depend on `IPassengerRepo`, `IBookingRepo`, `ITrainClient`, `IPaymentClient`, so an implementation can be replaced without editing business logic |
| Liskov Substitution | `PassengerRepo` and `BookingRepo` are usable wherever their interfaces are expected; tests substitute mocks |
| Interface Segregation | Small interfaces: `IEmailSender` has one method; `IReservationClient` in TrainService has one method |
| Dependency Inversion | High-level services depend on abstractions registered in `Program.cs` (`AddScoped<ITicketService, TicketService>`) |

### Architecture justification and important decisions

1. Four services, not one, because the learning objective was service boundaries and a gateway.
2. Database per service because ownership must be clear and no shared tables are allowed.
3. Synchronous REST because the workflow is request/response and the project explicitly avoids
   message brokers.
4. JWT because it is stateless and every service can validate it without calling PassengerService.
5. YARP because it is a .NET-native reverse proxy configured from JSON.
6. Compensation instead of distributed transactions because SQL Server distributed transactions were
   out of scope.
7. Manual validation in services because the business rules are conditional and easier to read and
   test in one place.
8. Service key on the callback because a valid passenger JWT alone must not be able to change a
   booking's payment state.

### Architecture diagram (actual implementation)

```mermaid
flowchart LR
    C[Client / Swagger / curl] -->|HTTP| G[YARP API Gateway :5000]
    G -->|/gateway/passenger/*| P[PassengerService :5001]
    G -->|/gateway/train/* /gateway/fare/* /gateway/seats/*| T[TrainManagementService :5002]
    G -->|/gateway/reservation/*| R[ReservationService :5003]
    G -->|/gateway/payment/*| Y[PaymentService :5004]
    P --- PD[(PassengerDB)]
    T --- TD[(TrainDB)]
    R --- RD[(ReservationDB)]
    Y --- YD[(PaymentDB)]
    R -->|HTTP: quote, seats| T
    R -->|HTTP: initiate, refund| Y
    Y -->|HTTP internal: owner, payment-update| R
    T -->|HTTP internal: bookings/exists| R
    R -->|SMTP| S[SMTP server]
```

Note: clients may also call a service port directly during development. The gateway is the single
external entry point by design, but it does not block direct access to 5001–5004 on a developer
machine.

## A4. Complete YARP API Gateway implementation

### Concepts

- **API Gateway**: one entry point in front of several services. Clients see one base URL; the
  gateway decides which service receives each path.
- **Reverse proxy**: a server-side proxy that accepts a client request and forwards it to an internal
  server. The client is not told the internal address.
- **YARP** ("Yet Another Reverse Proxy"): a Microsoft .NET library for building reverse proxies.
  Routing and clusters can be configured in `appsettings.json`.
- **Route**: a match rule plus a cluster and optional transforms.
- **Cluster**: a logical destination group; contains one or more addresses.
- **Transform**: a change applied to the forwarded request, for example rewriting the path.
- **Destination**: the actual upstream address such as `http://localhost:5002/`.

### Why YARP in this project

YARP is .NET-native, needs no extra server process, is configured from the same `appsettings.json`
pattern as the services, and supports path transforms and header forwarding without custom code. It
also builds on `HttpClient` internals, so the behaviour is familiar.

### Where it is implemented

- [ApiGateway/Program.cs](ApiGateway/Program.cs) — 12 lines of gateway logic.
- [ApiGateway/appsettings.json](ApiGateway/appsettings.json) — all six routes and four clusters.
- [ApiGateway/Properties/launchSettings.json](ApiGateway/Properties/launchSettings.json) — port 5000.
- Packages: `Yarp.ReverseProxy` 2.3.0 and `Swashbuckle.AspNetCore` 6.6.2 (the Swashbuckle reference
  is present but the gateway does not register Swagger).

### Program.cs, line by line

```csharp
// ApiGateway/Program.cs:1-14
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.MapGet("/", () => "Railway Reservation API Gateway");
app.MapReverseProxy();

app.Run();

public partial class Program { }
```

- `WebApplication.CreateBuilder(args)` reads configuration and sets up the host.
- `AddReverseProxy()` registers YARP services in DI.
- `LoadFromConfig(...)` binds the `ReverseProxy` section to routes, clusters and transforms.
- `MapGet("/", ...)` gives a tiny health/identity response at the root.
- `MapReverseProxy()` registers the proxy middleware that matches incoming requests to routes.
- `public partial class Program` allows the test project to reference this assembly; the gateway
  tests additionally use `ApiGatewayTestEntryPoint` (see Section I).

There is no `app.UseAuthentication()` or `app.UseAuthorization()` in the gateway. The gateway does
not validate JWTs. It forwards the `Authorization` header, and each destination service validates the
token with its own JWT bearer configuration.

### Actual routes

From `ReverseProxy:Routes` in [ApiGateway/appsettings.json](ApiGateway/appsettings.json):

| Route key | Incoming path | Transform | Cluster | Destination |
|---|---|---|---|---|
| `passenger` | `/gateway/passenger/{**catch-all}` | `/api/account/{**catch-all}` | `passenger` | `http://localhost:5001/` |
| `train` | `/gateway/train/{**catch-all}` | `/api/trains/{**catch-all}` | `train` | `http://localhost:5002/` |
| `fare` | `/gateway/fare/{**catch-all}` | `/api/fares/{**catch-all}` | `train` | `http://localhost:5002/` |
| `seats` | `/gateway/seats/{**catch-all}` | `/api/seats/{**catch-all}` | `train` | `http://localhost:5002/` |
| `reservation` | `/gateway/reservation/{**catch-all}` | `/api/tickets/{**catch-all}` | `reservation` | `http://localhost:5003/` |
| `payment` | `/gateway/payment/{**catch-all}` | `/api/payments/{**catch-all}` | `payment` | `http://localhost:5004/` |

```json
// ApiGateway/appsettings.json:3-21 (first two routes shown)
"Routes": {
  "passenger": {
    "ClusterId": "passenger",
    "Match": { "Path": "/gateway/passenger/{**catch-all}" },
    "Transforms": [ { "PathPattern": "/api/account/{**catch-all}" } ]
  },
  "train": {
    "ClusterId": "train",
    "Match": { "Path": "/gateway/train/{**catch-all}" },
    "Transforms": [ { "PathPattern": "/api/trains/{**catch-all}" } ]
  }
}
```

```json
// ApiGateway/appsettings.json:59-80 (clusters)
"Clusters": {
  "passenger": { "Destinations": { "passenger": { "Address": "http://localhost:5001/" } } },
  "train":     { "Destinations": { "train":     { "Address": "http://localhost:5002/" } } },
  "reservation": { "Destinations": { "reservation": { "Address": "http://localhost:5003/" } } },
  "payment":   { "Destinations": { "payment":   { "Address": "http://localhost:5004/" } } }
}
```

Notice that `fare` and `seats` reuse the `train` cluster, so three routes point to
TrainManagementService and there are only four clusters for four services.

### Request and response forwarding

1. A client sends `POST http://localhost:5000/gateway/reservation/book` with a JSON body and
   `Authorization: Bearer ...`.
2. YARP matches the `reservation` route.
3. The `PathPattern` transform rewrites the path to `/api/tickets/book`.
4. YARP opens an HTTP request to `http://localhost:5003/` with the rewritten path, the original
   method, body and headers. The `Authorization` header is forwarded by default.
5. ReservationService handles the request and returns status, headers and body.
6. YARP copies the response back to the client. Status codes such as 201, 400, 401, 403, 404, 409 and
   500 pass through unchanged.

### Authorization forwarding and where JWT validation happens

- The gateway does not decode or validate the token.
- The gateway forwards the header.
- Each service calls `AddAuthentication().AddJwtBearer(...)` and `UseAuthentication()` and
  `UseAuthorization()`.
- Therefore: authentication and authorization happen in the individual microservices, not at the
  gateway. This is a deliberate, simple choice for a POC. A production gateway could also validate
  tokens to reject bad traffic earlier.

### Internal calls versus gateway routing

| Path | Goes through YARP? | Why |
|---|---|---|
| Browser/Swagger to `/gateway/...` | Yes | Public entry point |
| ReservationService to TrainManagementService | No | Typed `HttpClient` to port 5002 |
| ReservationService to PaymentService | No | Typed `HttpClient` to port 5004 |
| PaymentService to ReservationService | No | Typed `HttpClient` to port 5003 |
| TrainManagementService to ReservationService | No | Typed `HttpClient` to port 5003 |
| Anything under `/internal/*` | No route exists | Gateway cannot reach it |

YARP has no route that starts with `/internal`, so the internal endpoints on ReservationService are
reachable only by direct service-to-service calls. They are still protected by `[Authorize]` and, for
the payment callback, by `X-Service-Key`.

### Spoken answer

> The gateway is deliberately thin. YARP loads six routes from configuration. Each route rewrites a
> `/gateway/...` prefix to the internal `/api/...` path. The gateway does not do authentication; it
> passes the Authorization header through, and each microservice validates the JWT itself. Internal
> service calls do not go through the gateway at all. They use typed HttpClients against the
> service's own port, and the internal endpoints are outside every gateway route.

### Likely follow-ups

- *"Why not validate JWT at the gateway?"* You could, and it would reject bad tokens earlier, but
  each service must validate anyway because it can be called directly. Doing it in the services keeps
  one source of truth for claims and roles.
- *"What happens if a destination is down?"* YARP returns a 502-class error from the proxy. It does
  not retry by default in this configuration.
- *"Why does the gateway reference Swashbuckle?"* The package is in the project file, but the gateway
  does not call `AddSwaggerGen`; only the four services expose Swagger.
- *"Why `PathPattern` instead of `PathRemovePrefix`?"* `PathPattern` maps the whole path explicitly,
  which makes the internal route visible in configuration.

---

# SECTION B — LLD, Requirements and Database Design

## B1. LLD explanation

### HLD versus LLD

- **HLD (High-Level Design)**: the system at a coarse level — services, major components, actors,
  technology choices, external integrations and main data flows.
- **LLD (Low-Level Design)**: how the HLD will be built — requirements mapped to modules, database
  tables with columns, class responsibilities, API catalogue, validation rules, sequence of calls,
  status codes and testing strategy.
- **Why LLD before code**: it forces decisions about ownership, naming, contracts and error codes
  before implementation, and it gives testers a specification.

### The LLD that exists in this repository

The final LLD is available as an extracted text file, [_lld_extract.txt](_lld_extract.txt) (the
original Word document was converted during development; `.lld_work/` also holds rendered diagram
images). It is titled "Online Railway Ticket Reservation System POC — Low Level Design", version 1.0,
dated 20/11/2026. Its sections are:

1. Purpose
2. Intended Audience
3. Project Background and Objectives
4. Requirements (FR-01 to FR-15, NFRs)
5. Design Patterns
6. Flow Diagram (booking and cancellation)
7. Use Case Diagram
8. Architecture Diagram and microservice responsibilities
9. Entity-Relationship Diagram
10. Database Tables
11. Class Diagram
12. Sequence Diagrams (booking/payment, cancellation, admin train update)
13. Solution Steps
14. Class Names
15. Validations
16. API Catalogue
17. HTTP Status Codes
18. Testing Strategy (TC-01 to TC-18)
19. Sample API Requests/Responses

The LLD's gateway table uses `/gateway/passenger|train|fare|seats|reservation|payment/...`, which
matches the actual YARP configuration. Its database chapter lists the same nine tables. Its
validation chapter matches most of the implemented validations. Differences are listed in B1.1.

### How to walk the evaluator through the LLD

1. Start with Section 3: one paragraph describing what the system does and the seeded Admin.
2. Show Section 8: four services, ports, databases, SMTP.
3. Show Section 9/10: nine tables and the two kinds of lines — real foreign keys inside a database
   and logical references across databases.
4. Show Section 11: one combined class diagram, controller → service → repo → DbContext, plus HTTP
   clients.
5. Show Section 12: booking, cancellation and admin update sequences.
6. Show Section 15/16/17: validations, API catalogue, status codes.
7. Show Section 18: how testing was planned; then explain that the current automated suite has 46
   tests, which is a superset of the planned TC-01..TC-18 scenarios.

### How the LLD maps to the source

| LLD area | Source evidence |
|---|---|
| Architecture and ports | `launchSettings.json` in each project; gateway `appsettings.json` |
| Database tables | `*DbContext.cs` Fluent API and `Migrations/*` |
| Classes | Controllers, Services, Repositories, Clients, Helpers listed in the project tree |
| Sequence booking | `TicketService.BookTicket` (`ReservationService/Services/TicketService.cs:54`) |
| Sequence cancellation | `TicketService.CancelTicket` (`:194`) |
| Sequence admin update | `TrainsController.UpdateTrain` (`TrainManagementService/Controllers/TrainsController.cs:46`) |
| Validations | `AccountService`, `TrainService`, `TicketService`, `PaymentService` |
| API catalogue | Controller routes + gateway routes |
| Status codes | Controllers, services, `ExceptionMiddleware` |
| Testing strategy | `Railway.Tests/*` |

### B1.1 LLD versus current implementation (explain separately)

| Topic | LLD | Current implementation | Assessment |
|---|---|---|---|
| Test cases | TC-01..TC-18 planned | 46 executable NUnit tests in 11 fixtures | Implemented beyond plan |
| Cancel flow | "refund, restore seats, set Cancelled" | Branch by status: Confirmed refunds then restores; PendingPayment only restores; PaymentFailed only cancels | Refined implementation; safer than a single path |
| Admin seeding | One Admin if none exists | Skips if credentials missing or email already used, logs a warning | Implemented with extra safeguards |
| Internal endpoints | Not in API catalogue | `internal/trains/{id}/bookings/exists` and `internal/bookings/{id}/owner` exist, protected by JWT | Added after LLD for security and deletion guard |
| Payment callback | "Authenticated" | Requires `[Authorize]` **and** valid `X-Service-Key` | Security hardening after LLD |
| Payment amount | Amount greater than 0 | Amount greater than 0 but caller-supplied and not compared with booking amount | Known limitation |
| Gateway routing | Table of six paths | Same six paths; no `/internal` route | Matches |
| Class diagram methods | `GetSeats`, `AssignSeats(count)` | `GetTakenSeats`, `AssignSeats(count, takenSeats)`, plus `GetBookingOwner`, `HasBookingsForTrain` | Evolved for seat safety and security |
| Program.cs seed | "Add SeedAdmin() in Program.cs" | `AdminSeeder` service invoked from `Program.cs` inside a scope | Better separation |

## B2. LLD diagrams

The LLD extract contains textual renderings of these diagrams; the rendered images are under
`.lld_work/figs/`. Treat the images as the visual source and the text as the transcription. If an
image is missing when you present, use the descriptions below.

### 1. Booking and cancellation flow diagram (LLD Section 6)

- Start: passenger sends train, class, from, to, date and the passenger list.
- Validate JWT and input; return 400/404 when the train or stations are invalid.
- Ask TrainManagementService for the fare quote.
- Ask TrainManagementService to reduce seats; 409 when seats are unavailable.
- Generate PNR, assign seat numbers, save the booking as `PendingPayment`.
- Ask PaymentService to start a payment (`Pending`).
- Return 201.
- Cancellation: find booking for the user, 404 if not found, 409 if already cancelled, refund,
  restore seats, set `Cancelled`, return 200.

How to explain: this is the happy path plus the two expected failures (validation and no seats). In
the code, the cancellation branch also handles `PendingPayment` and `PaymentFailed`, which the LLD
diagram simplifies.

### 2. Use case diagram (Section 7)

Actors: Passenger, Admin (seeded) and the Email System (SMTP). Use cases: Register, Login, Search
Trains, Book Ticket, Confirm Payment, View Tickets, Cancel Ticket, Manage Trains, Manage Schedule
(Stations), Manage Classes, Manage Fares, Send Email. Two `«include»` links show booking including
payment start and cancellation including refund/email.

How to explain: the diagram is about *who can initiate what*, not about HTTP. Admin has no
registration use case by design.

### 3. Architecture diagram (Section 8)

Client (Swagger/curl) → YARP Gateway 5000 → four services with their databases; SMTP is used only by
ReservationService. Services call each other over HTTP.

### 4. Entity-Relationship diagram (Section 9)

Boxes for the nine tables grouped by database. Solid lines are physical foreign keys: `Station`,
`TrainClass`, `Fare`, `Availability` → `Train`; `BookingPassenger` → `Booking`. Dashed lines are
logical references: `Booking.UserId` → `Passenger`, `Booking.TrainId` → `Train`, `Payment.BookingId`
→ `Booking`. Cardinalities: one Train has many Stations/Classes/Fares/Availabilities; one Booking has
many BookingPassengers.

How to explain: the dashed lines are the important part. They are not database constraints; they are
workflow references that the services validate.

### 5. Database schema diagram (Section 10)

Same nine tables with column types, primary keys, unique keys and the columns added beyond the
reference model (`RunDays`, `ClassMultiplier`, `Station`, `TrainClass`, `BookingPassenger`, booking
station snapshots). The `†` marks in the LLD mean "added because the requirements need it".

### 6. Class diagram (Section 11)

One combined diagram for all services, grouped by service. Each service shows Controller → Service →
Repo → DbContext, with helpers in green (SecurityHelper, AdminSeeder, EmailSender) and HTTP clients
(TrainClient, PaymentClient, ReservationClient). DTOs are intentionally omitted for clarity.

How to explain: pick one vertical slice, for example PassengerService: AccountController →
AccountService → PassengerRepo → PassengerDbContext, plus SecurityHelper and AdminSeeder. Then say
the other services repeat the same shape. Mention that the class diagram predates the internal
endpoints and ownership methods; the current `ITicketService` also has `HasBookingsForTrain` and
`GetBookingOwner`.

### 7. Sequence diagrams (Section 12)

- **Booking and payment**: passenger → gateway → Reservation → TrainManagement (quote, reduce) →
  Payment (initiate) → back to passenger; then confirm payment → Payment → Reservation
  `payment-update` → email → response.
- **Cancellation**: passenger → gateway → Reservation → Payment refund → Train restore → 200.
- **Admin train update**: Admin logs in through PassengerService, then PUT through the gateway to
  TrainManagementService; DB update; 200. A passenger token yields 403.

How to explain with the actual code: in the booking sequence, the actual order is reduce seats
*before* saving the booking, and if payment initiation fails the booking is marked `PaymentFailed`
and seats are restored. That compensation is not drawn in the LLD figure but is visible in
`TicketService.BookTicket`.

### Diagrams not present in the LLD

There is no separate data-flow diagram, component diagram or activity diagram in the LLD. Do not
claim one exists. The flow diagram and sequence diagrams cover the dynamic view, the architecture
diagram covers components, and the ER/class diagrams cover structure.

## B3. Requirements

### Functional requirements (from LLD Section 4.1) and implementation

| ID | Requirement | Implemented in | Status |
|---|---|---|---|
| FR-01 | Register with name, email, unique email, hashed password, role Passenger | `AccountService.Register`, `SecurityHelper.HashPassword`, unique index on `Passenger.Email` | Implemented |
| FR-02 | Login for Passenger/Admin, JWT with UserId, Email, Role | `AccountService.Login`, `SecurityHelper.CreateToken` | Implemented |
| FR-03 | One seeded Admin, no Admin API/table | `AdminSeeder.SeedAdmin` | Implemented (requires `Admin:Password` configuration) |
| FR-04 | Admin adds/updates/deletes trains; everyone views | `TrainsController`, role `Admin` on writes | Implemented |
| FR-05 | Admin adds/updates stations | `TrainsController.AddStation/UpdateStation` | Implemented |
| FR-06 | Admin adds classes with capacity | `TrainsController.AddClass` | Implemented |
| FR-07 | Admin adds/updates fares | `FareController` | Implemented |
| FR-08 | Search by From, To, Date with seats | `TrainService.Search` | Implemented |
| FR-09 | Check, reduce, restore seats per train/class/date | `SeatsController`, `TrainRepo.TryReduceSeats/TryRestoreSeats` | Implemented |
| FR-10 | Book 1–6 travellers, fare, seats, PNR, PendingPayment | `TicketService.BookTicket` | Implemented |
| FR-11 | View ticket by PNR and own bookings | `TicketsController.GetTicket/GetMyTickets` | Implemented (PNR lookup is public) |
| FR-12 | Cancel with seat release and refund | `TicketService.CancelTicket` | Implemented with per-status rules |
| FR-13 | Pending payment created at booking; confirm success/fail; refund on cancel | `PaymentService`, `PaymentClient`, callback | Implemented |
| FR-14 | Email booking/payment/cancellation via SMTP | `EmailSender`, called through `SendEmailSafeAsync` | Implemented; delivery not verified locally |
| FR-15 | YARP gateway as single entry point, forwards JWT | `ApiGateway` | Implemented for six path families |

### Non-functional requirements and honest status

| Area | Requirement | Evidence | Status |
|---|---|---|---|
| Technology | ASP.NET Core, Swagger, SQL Server, EF Core | csproj files, Program.cs | Met |
| Data ownership | One DB per service, no cross-DB FKs | Four connection strings, no cross-context FKs | Met |
| Security | JWT auth, role authorization, password hashing | Program.cs, `[Authorize]`, PBKDF2 | Met with known limits (see E) |
| Input validation | Validate before DB operations, proper status codes | Service-layer validation + `ApiException` | Met for documented rules |
| Reliability | Email failure must not fail booking/payment | `SendEmailSafeAsync` catches all | Met |
| Reliability | Cross-service consistency | Compensation logic, no distributed transaction | Partial |
| Performance | Reasonable query shape | `AsNoTracking` for availability, conditional updates, indexes | Partial; no load testing performed |
| Scalability | Multiple instances | In-process semaphore for seat numbers | Not met for multi-instance |
| Maintainability | Layering, DI, DTOs, tests | Interfaces, projects, 46 tests | Met |
| Usability | Swagger on each service | `UseSwagger/UseSwaggerUI` | Met |
| Testability | Interfaces and mocks | Moq tests | Met for unit level |
| Security hardening | Secrets management | Placeholder JWT key, empty tracked service key/password, user-secrets support | Partial; must configure locally |

Do not say "all non-functional requirements are fully satisfied". Reliability under concurrency,
scalability and secret management are explicitly partial.

## B4. Database design

### The four databases and nine tables

| Database | Service | Tables | Physical FKs | Logical references |
|---|---|---|---|---|
| PassengerDB | PassengerService | `Passenger` | none | none |
| TrainDB | TrainManagementService | `Train`, `Station`, `TrainClass`, `Fare`, `Availability` | Station/TrainClass/Fare/Availability → Train | none |
| ReservationDB | ReservationService | `Booking`, `BookingPassenger` | BookingPassenger → Booking | Booking.UserId → Passenger; Booking.TrainId → Train |
| PaymentDB | PaymentService | `Payment` | none | Payment.BookingId → Booking |

SQL Server is reached at `.\SQLEXPRESS` with `Trusted_Connection=True`. EF Core uses `nvarchar(n)`
for bounded strings, `varbinary(max)` for the byte-array password fields, `datetime2` for `DateTime`,
`time` for `TimeOnly`, `date` for `DateOnly`, and `decimal(10,2)` / `decimal(5,2)` for money and
multipliers.

### Table: Passenger (PassengerDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| UserId | int | PK, identity | Referenced logically by Booking.UserId |
| FullName | nvarchar(100) | required | Trimmed before save |
| Email | nvarchar(100) | required, **unique index** | Stored trimmed; uniqueness is also checked in the service |
| PasswordHash | varbinary(max) | required | PBKDF2 SHA-256, 32 bytes |
| PasswordSalt | varbinary(max) | required | 16 random bytes |
| Role | nvarchar(20) | required | `Passenger` or `Admin`; registration always writes Passenger |

Why: one identity table for both actors; no Admin table. The unique index is the final guard against
two simultaneous registrations with the same email.

### Table: Train (TrainDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| TrainId | int | PK, identity | Logical reference from Booking.TrainId |
| TrainNo | nvarchar(10) | required, unique index | Checked in service; 409 on duplicate |
| Name | nvarchar(100) | required | |
| Source | nvarchar(50) | required | Must differ from Destination (check constraint) |
| Destination | nvarchar(50) | required | |
| DepartureTime | datetime2 | required by model | Date-time stored in the timetable |
| ArrivalTime | datetime2 | required by model | |
| Distance | int | check `> 0` | Total route distance |
| RunDays | nvarchar(30) | required | Normalized comma list, e.g. `Mon,Wed,Fri,Sat` |

Checks: `CK_Train_Distance`, `CK_Train_SourceDestination`. Unique: `IX_Train_TrainNo`.

### Table: Station (TrainDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| StationId | int | PK, identity | |
| TrainId | int | FK → Train, cascade | |
| StationName | nvarchar(50) | required | Search and booking match by name (case-insensitive) |
| StopNumber | int | check `> 0`; unique with TrainId | Stop 1 must be the train source |
| DistanceFromSource | int | check `>= 0` | Must increase with StopNumber |
| ArrivalTime | time | | Not validated beyond model binding |
| DepartureTime | time | | |

Unique index `(TrainId, StopNumber)` and checks `CK_Station_StopNumber`,
`CK_Station_Distance`.

### Table: TrainClass (TrainDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| ClassId | int | PK, identity | |
| TrainId | int | FK → Train, cascade | |
| ClassCode | nvarchar(10) | check in `1A,2A,3A,SL,CC,2S,GEN`; unique with TrainId | Normalized to upper case |
| SeatCapacity | int | check `> 0` | Source value for a date's TotalSeats |

### Table: Fare (TrainDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| FareId | int | PK, identity | |
| TrainId | int | FK → Train, cascade | |
| Class | nvarchar(20) | check in the seven codes; unique with TrainId | |
| BaseFare | decimal(10,2) | check `> 0` | Fare per kilometre |
| ClassMultiplier | decimal(5,2) | check `> 0` | Multiplier for the class |

Unique index `(TrainId, Class)`. Checks `CK_Fare_BaseFare`, `CK_Fare_ClassMultiplier`,
`CK_Fare_Class`.

### Table: Availability (TrainDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| InventoryId | int | PK, identity | |
| TrainId | int | FK → Train, cascade | |
| JourneyDate | date | unique with TrainId and Class | One row per train/date/class |
| Class | nvarchar(20) | check in the seven codes | |
| TotalSeats | int | check `> 0` | Copied from TrainClass.SeatCapacity on first use |
| SeatsAvailable | int | check `>= 0` and `<= TotalSeats` | Changed by conditional UPDATE |

Unique index `(TrainId, JourneyDate, Class)`. This row is created lazily by
`GetOrCreateAvailability` (`TrainService.cs:531-558`). If two requests race to create it, the unique
index rejects the second insert and the code reads the existing row.

### Table: Booking (ReservationDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| BookingId | int | PK, identity | Logical reference from Payment.BookingId |
| UserId | int | check `> 0` | Logical reference to Passenger; **not indexed** |
| TrainId | int | check `> 0` | Logical reference to Train; **not indexed** |
| PNR | nvarchar(20) | unique index, `LEN > 0` | `"PNR" + yyMMddHHmmssfff` |
| Class | nvarchar(20) | check in the seven codes | |
| JourneyDate | date | required | |
| FromStation | nvarchar(50) | required, `<> ToStation` | Snapshot of the station name |
| ToStation | nvarchar(50) | required | Snapshot |
| Amount | decimal(10,2) | check `> 0` | Fare per passenger × passenger count |
| Status | nvarchar(20) | check in `PendingPayment, Confirmed, PaymentFailed, Cancelled` | |

### Table: BookingPassenger (ReservationDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| BookingPassengerId | int | PK, identity | |
| BookingId | int | FK → Booking, cascade | |
| PassengerName | nvarchar(100) | required | Trimmed in the service |
| Age | int | check `BETWEEN 1 AND 120` | |
| SeatNo | nvarchar(10) | required, `LEN > 0`; unique with BookingId | `S1`, `S2`, ... |

The unique index `(BookingId, SeatNo)` prevents duplicate seat strings inside one booking. Cross-
booking uniqueness is enforced in `AssignSeats` with the list of taken seats plus an in-process lock.

### Table: Payment (PaymentDB)

| Column | Type | Key / constraint | Notes |
|---|---|---|---|
| PaymentId | int | PK, identity | |
| BookingId | int | check `> 0`; **unique index** | One payment per booking, logical reference |
| Amount | decimal(10,2) | check `> 0` | Caller-supplied at initiation |
| Status | nvarchar(20) | check in `Pending, Success, Failed, Refunded` | |
| TransactionRef | nvarchar(40) | nullable | Trimmed; rejected above 40 characters |

### Database concepts with project examples

- **Primary key**: `Passenger.UserId`, `Booking.BookingId`. Uniquely identifies a row. EF treats an
  `int` key as identity by convention.
- **Foreign key**: `BookingPassenger.BookingId` → `Booking.BookingId`. Enforced by SQL Server.
- **Unique key / unique index**: `Passenger.Email`, `Train.TrainNo`, `Payment.BookingId`,
  `Availability (TrainId,JourneyDate,Class)`. A unique index is the physical mechanism; "unique key"
  is the logical constraint.
- **Identity column**: generated by SQL Server on insert; `ValueGeneratedOnAdd()` in Fluent API.
- **One-to-one**: Booking ↔ Payment is logically one-to-one because `Payment.BookingId` is unique,
  but there is no physical FK because they are in different databases.
- **One-to-many**: Train → Stations/Classes/Fares/Availabilities; Booking → BookingPassengers.
  Navigation lists are `Train.Stations`, `Booking.BookingPassengers`.
- **Navigation properties**: properties that represent relationships, for example
  `BookingPassenger.Booking` and `Booking.BookingPassengers`. They let LINQ include related rows.
- **Logical reference across service databases**: `Booking.UserId`, `Booking.TrainId`,
  `Payment.BookingId`. No SQL foreign key is possible across databases owned by different services;
  the workflow validates them.
- **Physical FK versus logical reference**: physical FK guarantees the row exists at write time;
  logical reference only records an ID and depends on service checks and workflow.
- **Cascade delete**: deleting a Train deletes its Stations/Classes/Fares/Availabilities; deleting a
  Booking deletes its BookingPassengers. Configured with `OnDelete(DeleteBehavior.Cascade)`.
- **Referential integrity**: inside TrainDB and ReservationDB it is enforced by SQL Server; across
  services it is a workflow property, not a database guarantee.
- **1NF**: every column is atomic — no repeated passenger list inside Booking; passengers are rows in
  BookingPassenger.
- **2NF**: non-key columns depend on the whole key — Station data depends on StationId, not part of a
  composite key.
- **3NF**: no transitive dependency — TrainClass holds capacity, Availability holds date-specific
  counts; the count is not duplicated in TrainClass.
- **Database constraints versus application validations**: constraints are the last line of defence
  (age 1–120, amount > 0, status set). Application validation gives friendly messages and can check
  cross-row rules (duplicate email message, seats available, ownership) that a simple constraint
  cannot.

### Why Booking and BookingPassenger are separate

One booking can contain 1–6 travellers. Each traveller has a name, age and seat number, and the seat
must be unique inside the booking. If passengers were columns on Booking, the table would need
repeating groups (`Passenger1Name`, `Passenger1Age`, ...), which violates 1NF and caps the design.
Separate rows also make seat assignment, ticket rendering and the taken-seat query natural.

### Why TrainClass and Availability are separate

TrainClass is the timetable definition: "this train has a 3A class with capacity 60". Availability is
the date-specific inventory: "on 2026-12-05, 3A has 60 total and 58 available". Capacity is a
property of the class; remaining seats change per date. Keeping them separate avoids copying the
class definition for every date and makes the conditional seat update a single-row operation.

### Why cross-service identifiers are logical references

SQL Server cannot enforce a foreign key to a table in another database (and definitely not across
services that may later move to different servers). Coupling the databases with a physical FK would
also defeat service ownership. Instead, the services exchange IDs over HTTP, validate ownership and
existence, and document that referential integrity across services is a workflow guarantee.

## B5. Entity Framework Core

- **ORM**: maps C# objects to relational rows. EF Core is the ORM used here.
- **DbContext**: the unit of work and gateway to the database. Examples:
  `PassengerDbContext`, `TrainDbContext`, `ReservationDbContext`, `PaymentDbContext`.
- **DbSet**: a queryable table. Example: `public DbSet<Booking> Bookings => Set<Booking>();`
  (`ReservationService/Data/ReservationDbContext.cs:12`).
- **Entity models**: plain classes such as `Booking`, `Payment`, `Train`.
- **Fluent API**: configuration in `OnModelCreating`, for example
  `entity.HasIndex(p => p.BookingId).IsUnique();` (`PaymentDbContext.cs:30`).
- **Data annotations**: attributes such as `[Required]` or `[MaxLength]`. This project does not use
  them; all mapping is Fluent API.
- **Navigation properties**: `Booking.BookingPassengers`, `Train.Stations`.
- **LINQ**: queries such as
  `_db.Bookings.Where(b => b.UserId == userId).Include(b => b.BookingPassengers).ToListAsync()`
  (`BookingRepo.cs:53-60`).
- **Change tracking**: when a tracked entity is modified, `SaveChangesAsync` generates UPDATE.
  `TrainRepo.GetSeats` deliberately uses `AsNoTracking()` (`TrainRepo.cs:93-98`) so a read after a
  conditional bulk update returns fresh values rather than a cached tracked row.
- **SaveChangesAsync**: persists all pending changes in one local transaction.
- **Migrations**: versioned schema changes. TrainDB has `InitialCreate` plus
  `AddTrainCheckConstraints`; the other services have `InitialCreate`.
- **Migration Up()/Down()**: `Up` applies the schema change, `Down` reverses it. EF generates them;
  the project does not hand-edit them.
- **Model snapshot**: `*DbContextModelSnapshot.cs` records the current model so EF can compute the
  next migration.
- **DbContextFactory**: `IDesignTimeDbContextFactory<T>` implementations let `dotnet ef` build the
  context without starting the web host. Example:
  `PassengerService/Data/PassengerDbContextFactory.cs:8-24`.
- **Database.Migrate()**: called at startup in Development (outside the `Testing` environment), for
  example `PassengerService/Program.cs:69-75`.
- **Connection strings**: `ConnectionStrings:PassengerDB`, `TrainDB`, `ReservationDB`, `PaymentDB`,
  all pointing at `.\SQLEXPRESS` with trusted connection.

### Actual DbContext snippet

```csharp
// ReservationService/Data/ReservationDbContext.cs:17-49 (abridged)
modelBuilder.Entity<Booking>(entity =>
{
    entity.ToTable("Booking", table =>
    {
        table.HasCheckConstraint("CK_Booking_UserId", "[UserId] > 0");
        table.HasCheckConstraint("CK_Booking_TrainId", "[TrainId] > 0");
        table.HasCheckConstraint("CK_Booking_PNR", "LEN([PNR]) > 0");
        table.HasCheckConstraint("CK_Booking_Class",
            "[Class] IN ('1A','2A','3A','SL','CC','2S','GEN')");
        table.HasCheckConstraint("CK_Booking_Stations", "[FromStation] <> [ToStation]");
        table.HasCheckConstraint("CK_Booking_Amount", "[Amount] > 0");
        table.HasCheckConstraint("CK_Booking_Status",
            "[Status] IN ('PendingPayment','Confirmed','PaymentFailed','Cancelled')");
    });

    entity.HasKey(b => b.BookingId);
    entity.Property(b => b.PNR).HasMaxLength(20).IsRequired();
    entity.HasIndex(b => b.PNR).IsUnique();
    entity.HasMany(b => b.BookingPassengers)
        .WithOne(p => p.Booking)
        .HasForeignKey(p => p.BookingId)
        .OnDelete(DeleteBehavior.Cascade);
});
```

Line-by-line meaning: `ToTable` names the physical table; each `HasCheckConstraint` adds a SQL check;
`HasKey` sets the primary key; `HasMaxLength/IsRequired` shape the column; `HasIndex(...).IsUnique()`
creates the unique index; `HasMany/WithOne/HasForeignKey` configures the one-to-many; `OnDelete`
configures cascade.

### DbContextFactory snippet

```csharp
// PassengerService/Data/PassengerDbContextFactory.cs:8-24
public class PassengerDbContextFactory : IDesignTimeDbContextFactory<PassengerDbContext>
{
    public PassengerDbContext CreateDbContext(string[] args)
    {
        var configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json")
            .AddJsonFile("appsettings.Development.json", optional: true)
            .Build();

        var options = new DbContextOptionsBuilder<PassengerDbContext>()
            .UseSqlServer(configuration.GetConnectionString("PassengerDB"))
            .Options;

        return new PassengerDbContext(options);
    }
}
```

Why: design-time tools such as `dotnet ef migrations add` need a context. Without this factory they
would try to start the web host and execute the app startup path. This class builds only configuration
and options.

### SQL DELETE, TRUNCATE and DROP (conceptual, not executed)

```sql
-- Delete selected rows; WHERE is optional; triggers fire; can be rolled back in a transaction.
DELETE FROM BookingPassenger WHERE BookingId = 10;

-- Remove all rows quickly; resets the identity counter; cannot use WHERE; foreign keys must allow it.
TRUNCATE TABLE BookingPassenger;

-- Remove the entire table definition, data, indexes and constraints. Very destructive.
DROP TABLE BookingPassenger;
```

- `DELETE` is row-level DML, logged per row, supports `WHERE`.
- `TRUNCATE` is a bulk operation, faster, no `WHERE`, resets identity, and is blocked when a
  referencing FK exists.
- `DROP` is DDL; the table and everything in it disappear.
- None of these commands is run by the application at runtime. Schema changes use EF migrations, which
  create/alter rather than drop data.

---

# SECTION C — Complete Project Execution Flow

## C1. Application startup

### What happens when you run `dotnet run`

1. The .NET host loads the project assembly and finds the top-level statements in `Program.cs`.
2. `WebApplication.CreateBuilder(args)` creates the builder, loads `appsettings.json`,
   `appsettings.{Environment}.json`, environment variables, command-line arguments and (when
   configured) user-secrets.
3. Services are registered into the dependency-injection container.
4. `builder.Build()` creates the `WebApplication` and the root service provider.
5. Middleware is added to the pipeline in a defined order.
6. Controllers are mapped.
7. In the `Development` environment (and any environment except `Testing`), the database is migrated
   and, in PassengerService, the Admin is seeded inside a DI scope.
8. `app.Run()` starts Kestrel on the URL from `launchSettings.json` (5000–5004).

### Configuration loading and precedence

ASP.NET Core reads configuration from multiple providers. Later providers override earlier ones.
In practice: `appsettings.json` → `appsettings.Development.json` → environment variables →
command line. User-secrets are added in Development when a `UserSecretsId` exists. All five projects
have a `UserSecretsId`, so `dotnet user-secrets set` works for local overrides.

This matters because the tracked files deliberately leave sensitive slots empty or non-secret:

- `Jwt:Key` is the same development placeholder in all four services. It is not a secret, but it is
  not safe for production.
- `Admin:Password` is empty in `PassengerService/appsettings.json:14`, so Admin seeding is skipped
  unless you configure a password locally.
- `InternalAuth:ServiceKey` is empty in ReservationService and PaymentService, and both services
  **refuse to start** until it is configured (`ReservationService/Program.cs:37-40`,
  `PaymentService/Program.cs:38-41`).
- SMTP credentials are empty; the SMTP host is `localhost`.

### Common registration pattern (all services)

```csharp
// Representative of all four services, e.g. TrainManagementService/Program.cs:14-58
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options => { /* Bearer scheme */ });

builder.Services.AddDbContext<TrainDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("TrainDB")));

var jwtKey = builder.Configuration["Jwt:Key"]
    ?? throw new InvalidOperationException("Jwt:Key is missing.");
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.RequireHttpsMetadata = false;
        options.MapInboundClaims = false;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateIssuerSigningKey = true,
            ValidateLifetime = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey)),
            RoleClaimType = "Role"
        };
    });
builder.Services.AddAuthorization();

builder.Services.AddScoped<ITrainRepo, TrainRepo>();
builder.Services.AddScoped<ITrainService, TrainService>();
builder.Services.AddHttpContextAccessor();
```

### Common middleware pipeline

```csharp
// Present in all four services, e.g. ReservationService/Program.cs:85-90
app.UseMiddleware<ExceptionMiddleware>();
app.UseSwagger();
app.UseSwaggerUI();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

Why this order:

- `ExceptionMiddleware` is outermost so it catches exceptions from everything inside.
- Swagger is unauthenticated so the evaluator can open `/swagger` without a token.
- `UseAuthentication` must run before `UseAuthorization`; authorization needs the populated
  `HttpContext.User`.
- `MapControllers` is last because endpoints execute after all middleware.

### Unique startup details per service

**PassengerService** (`PassengerService/Program.cs`)

- JWT key guard at line 35.
- Registers `IPassengerRepo`, `SecurityHelper`, `IAccountService`, `AdminSeeder` (lines 55-58).
- After `Build`, if the environment is not `Testing`: `db.Database.Migrate()` then
  `SeedAdmin()` inside a scope (lines 69-75).
- Seeding reads `Admin:Email`, `Admin:Password`, `Admin:FullName`; if password/email missing, logs a
  warning and returns; if an Admin already exists, returns; if the email belongs to a Passenger,
  returns.

**TrainManagementService** (`TrainManagementService/Program.cs`)

- JWT key guard at line 36.
- Registers `ITrainRepo`, `ITrainService`, `IHttpContextAccessor` (lines 56-58).
- Requires `ServiceUrls:ReservationService` (lines 60-61).
- Registers a typed client `IReservationClient` with a 10-second timeout (lines 62-66). The typed
  client is used only for the train-deletion booking guard.
- Migrates the database outside `Testing` (lines 77-82).

**ReservationService** (`ReservationService/Program.cs`)

- JWT key guard and **service key guard** (lines 36-40). Missing `InternalAuth:ServiceKey` is fatal.
- Registers `IBookingRepo`, `ITicketService`, `IHttpContextAccessor` (lines 60-62).
- Binds `SmtpOptions` and registers `IEmailSender` (lines 64-65).
- Requires `ServiceUrls:TrainManagementService` and `ServiceUrls:PaymentService`, registers two typed
  clients with 10-second timeouts (lines 67-81).
- Migrates outside `Testing` (lines 92-97).

**PaymentService** (`PaymentService/Program.cs`)

- JWT key guard and service key guard (lines 37-41).
- Registers `IPaymentRepo`, `IPaymentService` (aliased because the class and namespace share the name),
  `IHttpContextAccessor` (lines 61-63).
- Requires `ServiceUrls:ReservationService` and registers the typed `IReservationClient` (lines 65-71).
- Migrates outside `Testing` (lines 82-87).

**ApiGateway** (`ApiGateway/Program.cs:1-14`)

- `AddReverseProxy().LoadFromConfig(...)`; root GET; `MapReverseProxy()`; no auth, no Swagger, no
  database.

### Ports and URLs

| Application | HTTP URL | Swagger |
|---|---|---|
| ApiGateway | http://localhost:5000 | none |
| PassengerService | http://localhost:5001 | http://localhost:5001/swagger |
| TrainManagementService | http://localhost:5002 | http://localhost:5002/swagger |
| ReservationService | http://localhost:5003 | http://localhost:5003/swagger |
| PaymentService | http://localhost:5004 | http://localhost:5004/swagger |

### Startup order that works

1. SQL Server Express running.
2. Set `InternalAuth:ServiceKey` for ReservationService and PaymentService (same value, through
   user-secrets or environment variables).
3. Set `Admin:Password` for PassengerService if you need the seeded Admin.
4. Start PassengerService, TrainManagementService, ReservationService, PaymentService.
5. Start ApiGateway last (it can start earlier, but destinations must be up before you use them).

## C2. Complete HTTP request execution

### The general path

```
Client
  → YARP gateway (path match and rewrite)
  → destination microservice Kestrel
  → ExceptionMiddleware
  → routing
  → authentication middleware
  → authorization middleware
  → controller action
  → service
  → repository or typed HttpClient
  → DbContext / SQL Server or another service
  → response object
  → JSON serialization
  → back through gateway
  → client
```

### Scenario 1: anonymous request

Example: `GET http://localhost:5000/gateway/train/search?from=Kalyan&to=Pune&date=2026-12-05`.

- Gateway matches `train` and rewrites to `/api/trains/search`.
- TrainManagementService: exception middleware → routing → authentication (no token, but the endpoint
  has no `[Authorize]`, so the request continues) → controller `Search` →
  `TrainService.Search` → `TrainRepo.GetTrainsWithSchedule` + `GetSeats` → SQL Server → JSON `{ trains }`.
- Result: 200. No user identity is needed.

### Scenario 2: protected request

Example: `POST http://localhost:5000/gateway/reservation/book` with a Passenger token.

- Gateway rewrites to `/api/tickets/book` and forwards `Authorization`.
- ReservationService exception middleware wraps everything.
- Authentication middleware reads the Bearer token, validates signature, issuer, audience, lifetime
  and sets `HttpContext.User` with claims `UserId`, `Email`, `Role`.
- Authorization checks `[Authorize(Roles = "Passenger")]`. A missing/invalid token stops with 401; a
  valid Admin token stops with 403; neither reaches the controller.
- Controller calls `UserClaims.GetUserId(User)` and `ITicketService.BookTicket`.
- Service validates, calls TrainManagementService (train read, quote, reduce), saves the booking,
  calls PaymentService initiate, sends email, returns `BookResult`.
- Controller returns 201 with the result.

Error path: if the service throws `ApiException`, the exception middleware converts it to the
specified status and `{ "message": "..." }`. If an unexpected exception escapes, it logs and returns
500 with a generic message.

### Scenario 3: internal service-to-service call

Example: PaymentService → ReservationService for ownership.

- No gateway. `ReservationClient` uses `HttpClient` with `BaseAddress` 5003.
- It calls `GET internal/bookings/{bookingId}/owner` and forwards the caller's Authorization header.
- ReservationService validates the JWT (`[Authorize]` on `InternalController`), reads the booking and
  returns `{ bookingId, userId }`.
- On 404, the client returns null; on transport failure, it throws
  `ReservationServiceUnavailableException`, which PaymentService converts to a 500 with a clear
  message.

Example: PaymentService → ReservationService payment callback.

- It calls `POST api/tickets/payment-update`, forwards Authorization, and adds `X-Service-Key`.
- ReservationService requires a valid JWT **and** a matching service key; otherwise the controller
  throws 401 before calling the ticket service.

Example: TrainManagementService → ReservationService deletion guard.

- It calls `GET internal/trains/{trainId}/bookings/exists` with the Admin's Authorization header.
- If ReservationService is unreachable, deletion fails safe with 500 instead of deleting.

### Where the flow differs

| Case | Difference |
|---|---|
| Anonymous endpoint | No token needed; authentication middleware runs but does not challenge |
| Protected endpoint | 401 before controller; 403 before controller for the wrong role |
| Internal endpoint | Direct port call, JWT always required; callback also needs `X-Service-Key` |
| Gateway | No auth; only routing and header forwarding |
| Model-binding failure | `[ApiController]` returns a 400 validation-problem response before the action runs |
| Business-rule failure | `ApiException` handled by `ExceptionMiddleware` with a `{ message }` body |
| Downstream failure | Typed client throws `DownstreamServiceException`, service translates to 500/409/404 |

## C3. Registration flow through every file

### The request

Direct: `POST http://localhost:5001/api/account/register`
Through gateway: `POST http://localhost:5000/gateway/passenger/register`

```json
{
  "fullName": "Rohan Mehta",
  "email": "rohan@example.com",
  "password": "Rohan@1234"
}
```

### Step 1 — Gateway (optional path)

If the request uses port 5000, YARP matches `/gateway/passenger/{**catch-all}` and rewrites it to
`/api/account/{**catch-all}`, then forwards to `http://localhost:5001/`. The body and headers are
unchanged. No JWT is required.

### Step 2 — Routing and model binding

`AccountController` is decorated with `[ApiController]` and `[Route("api/account")]`
(`PassengerService/Controllers/AccountController.cs:7-8`). ASP.NET Core matches
`POST api/account/register` to the `Register` action.

```csharp
// PassengerService/Controllers/AccountController.cs:18-28
[HttpPost("register")]
public async Task<IActionResult> Register(SignUpRequest request)
{
    var (userId, role) = await _accounts.Register(request);
    return StatusCode(StatusCodes.Status201Created, new
    {
        message = "Registration successful",
        userId,
        role
    });
}
```

The JSON body is bound to `SignUpRequest` (`PassengerService/DTOs/SignUpRequest.cs:3-8`). The DTO has
only three string properties with `= string.Empty` defaults. There are no data-annotation
attributes, so missing JSON fields become empty strings and are rejected in the service.

`SignUpRequest.cs`:

```csharp
public class SignUpRequest
{
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}
```

### Step 3 — Controller to service interface

The controller receives `IAccountService` through constructor injection. `Register` returns a tuple
`(int UserId, string Role)`, so the controller can build the 201 body without exposing the entity. The
interface is declared at `PassengerService/Services/AccountService.cs:9-13`.

### Step 4 — Service validation and hashing

```csharp
// PassengerService/Services/AccountService.cs:26-70 (abridged)
public async Task<(int UserId, string Role)> Register(SignUpRequest request)
{
    if (request == null
        || string.IsNullOrWhiteSpace(request.FullName)
        || string.IsNullOrWhiteSpace(request.Email)
        || string.IsNullOrWhiteSpace(request.Password))
    {
        throw new ApiException(400, "Name, email and password are required.");
    }

    var fullName = request.FullName.Trim();
    var email = request.Email.Trim();

    if (fullName.Length > 100)
        throw new ApiException(400, "Name cannot be longer than 100 characters.");
    if (email.Length > 100 || !SecurityHelper.IsValidEmail(email))
        throw new ApiException(400, "Email is not valid.");
    if (!SecurityHelper.IsStrongPassword(request.Password))
        throw new ApiException(400,
            "Password must be at least 8 characters and include an uppercase letter, " +
            "a lowercase letter, a digit and a special character.");

    if (await _repo.GetByEmail(email) != null)
        throw new ApiException(400, "Email is already registered.");

    var (hash, salt) = _security.HashPassword(request.Password);
    var passenger = new Passenger
    {
        FullName = fullName,
        Email = email,
        PasswordHash = hash,
        PasswordSalt = salt,
        Role = "Passenger"
    };

    try
    {
        await _repo.Add(passenger);
    }
    catch (DbUpdateException)
    {
        throw new ApiException(400, "Email is already registered.");
    }

    return (passenger.UserId, passenger.Role);
}
```

Line-by-line:

- `request == null || IsNullOrWhiteSpace(...)` — required-field check. `IsNullOrWhiteSpace` rejects
  `"   "` as well as null/empty.
- `Trim()` — removes surrounding spaces before storing; the test
  `Register_WithValidData_CreatesPassengerWithHashedPassword` asserts that `"  Rohan Mehta  "` becomes
  `"Rohan Mehta"`.
- Length checks mirror the database column limits (`100`, `100`).
- `IsValidEmail` uses `System.Net.Mail.MailAddress` and requires the parsed address to equal the input
  (`SecurityHelper.cs:59-70`). This rejects `not-an-email`.
- `IsStrongPassword` requires at least 8 characters, an uppercase letter, a lowercase letter, a digit
  and a non-alphanumeric, non-space character (`SecurityHelper.cs:72-81`).
- `GetByEmail` checks for an existing account case-insensitively. The repository lowercases both
  sides (`PassengerRepo.cs:23-27`).
- `HashPassword` generates a 16-byte random salt and a 32-byte PBKDF2-SHA256 hash with 100,000
  iterations (`SecurityHelper.cs:20-25`).
- The entity sets `Role = "Passenger"` unconditionally. There is no role field in the request, so
  registration cannot create an Admin.
- The `try/catch (DbUpdateException)` handles the race where two requests pass the email check and
  the unique index rejects the second insert. The response is still a friendly 400.
- The service returns the generated `UserId` (EF fills it after `SaveChangesAsync`) and the role.

### Step 5 — Repository and DbContext

```csharp
// PassengerService/Repositories/PassengerRepo.cs:29-33
public async Task Add(Passenger passenger)
{
    _db.Passengers.Add(passenger);
    await _db.SaveChangesAsync();
}
```

`PassengerDbContext` maps `Passenger` to table `Passenger`, with a unique index on `Email`
(`PassengerDbContext.cs:14-27`). `SaveChangesAsync` issues an INSERT; SQL Server generates `UserId`
and EF writes it back to the entity.

### Step 6 — Response

Controller returns `201 Created` with:

```json
{
  "message": "Registration successful",
  "userId": 2,
  "role": "Passenger"
}
```

The `userId` value depends on the database identity sequence; never hard-code it in a demo. Copy it
from the response only if the next step needs it; login uses the email, not the ID.

### What can go wrong

| Input | Result |
|---|---|
| Missing/blank field | 400 `Name, email and password are required.` |
| Name > 100 chars | 400 `Name cannot be longer than 100 characters.` |
| Bad email | 400 `Email is not valid.` |
| Weak password | 400 with the strength message |
| Existing email | 400 `Email is already registered.` |
| Two simultaneous same-email requests | One 201, one 400 from the unique-index catch |
| Database unavailable | 500 from the global exception middleware |

### Spoken answer

> Registration goes gateway → AccountController → IAccountService → AccountService. The service trims
> the input, validates required fields, lengths, email format, password strength and duplicate email,
> then hashes the password with PBKDF2 and a random salt. The role is hard-coded to Passenger. The
> repository saves through EF Core, and the unique email index is the final guard if two requests
> race. The controller returns 201 with only the message, user ID and role.

## C4. Login flow

### Request

`POST /api/account/login` (gateway: `/gateway/passenger/login`)

```json
{ "email": "rohan@example.com", "password": "Rohan@1234" }
```

### Controller

```csharp
// PassengerService/Controllers/AccountController.cs:30-35
[HttpPost("login")]
public async Task<IActionResult> Login(SignInRequest request)
{
    var response = await _accounts.Login(request);
    return Ok(response);
}
```

### Service

```csharp
// PassengerService/Services/AccountService.cs:72-88
public async Task<SignInResponse> Login(SignInRequest request)
{
    if (request == null || string.IsNullOrWhiteSpace(request.Email)
        || string.IsNullOrWhiteSpace(request.Password))
        throw new ApiException(400, "Email and password are required.");

    var passenger = await _repo.GetByEmail(request.Email);
    if (passenger == null
        || !_security.VerifyPassword(request.Password, passenger.PasswordHash, passenger.PasswordSalt))
        throw new ApiException(401, "Invalid email or password.");

    return new SignInResponse
    {
        Message = "Login successful",
        Token = _security.CreateToken(passenger),
        UserId = passenger.UserId,
        Role = passenger.Role
    };
}
```

Line-by-line:

- Required-field check returns 400.
- `GetByEmail` trims and lowercases for lookup, so `ROHAN@EXAMPLE.COM` finds the same row.
- One combined check for "user not found" and "wrong password" returns the same 401 message. This
  avoids revealing whether an email exists.
- `VerifyPassword` recomputes PBKDF2 with the stored salt and uses
  `CryptographicOperations.FixedTimeEquals` to compare (`SecurityHelper.cs:27-31`).
- `CreateToken` builds the JWT (next part).
- Response contains the message, token, user ID and role.

### Token creation

```csharp
// PassengerService/Helpers/SecurityHelper.cs:33-57
public string CreateToken(Passenger passenger)
{
    var keyText = _config["Jwt:Key"] ?? throw new InvalidOperationException("Jwt:Key is missing.");
    var minutes = int.TryParse(_config["Jwt:ExpiryMinutes"], out var value) ? value : 120;
    var credentials = new SigningCredentials(
        new SymmetricSecurityKey(Encoding.UTF8.GetBytes(keyText)),
        SecurityAlgorithms.HmacSha256);

    var claims = new[]
    {
        new Claim("UserId", passenger.UserId.ToString()),
        new Claim("Email", passenger.Email),
        new Claim("Role", passenger.Role)
    };

    var token = new JwtSecurityToken(
        issuer: _config["Jwt:Issuer"],
        audience: _config["Jwt:Audience"],
        claims: claims,
        expires: DateTime.UtcNow.AddMinutes(minutes),
        signingCredentials: credentials);

    return new JwtSecurityTokenHandler().WriteToken(token);
}
```

- Key comes from `Jwt:Key`; expiry from `Jwt:ExpiryMinutes` with a 120-minute fallback.
- HS256 is symmetric: the same key signs and validates.
- Claims use the LLD names exactly: `UserId`, `Email`, `Role`.
- Issuer and audience are `RailwayReservation` in configuration.
- `expires` is UTC now plus 120 minutes.
- `WriteToken` produces the three-part Base64URL token.

### How Admin and Passenger share login

There is no separate Admin login endpoint and no Admin table. Admin is a `Passenger` row with
`Role = "Admin"`. Login only checks email and password, then puts the stored role into the token.
Authorization later reads `Role` through `RoleClaimType = "Role"`. The tests
`Login_WithSeededAdminCredentials_ReturnsAdminRoleClaim` and
`Login_WithValidPassengerCredentials_ReturnsJwt` prove both paths.

### Spoken answer

> Login is one endpoint for both actors. The service finds the user by a case-insensitive email
> lookup, verifies the PBKDF2 hash with a fixed-time comparison, and issues an HS256 JWT with
> UserId, Email and Role claims, a 120-minute lifetime and the configured issuer and audience. The
> role in the token is whatever is stored in the Passenger row, which is how the seeded Admin gets
> Admin role without a separate login flow.

### Follow-ups

- *"Why one error message for wrong email and wrong password?"* It prevents account enumeration.
- *"Why include the role in the token?"* Other services must authorize without a database call to
  PassengerDB.
- *"What if the user is deleted after login?"* The token remains valid until it expires; the other
  services do not check the Passenger row. This is a stateless-token trade-off and a known
  limitation.

## C5. Admin workflow

### 1. Admin seeding

At PassengerService startup, outside the `Testing` environment, `Program.cs` resolves `AdminSeeder` in
a scope and calls `SeedAdmin()` (`Program.cs:69-75`).

```csharp
// PassengerService/Helpers/AdminSeeder.cs:21-53 (abridged)
public async Task SeedAdmin()
{
    if (await _repo.AdminExists())
        return;

    var email = _config["Admin:Email"];
    var password = _config["Admin:Password"];
    var fullName = _config["Admin:FullName"];
    if (string.IsNullOrWhiteSpace(email) || string.IsNullOrWhiteSpace(password))
    {
        _logger.LogWarning("Admin:Email or Admin:Password is missing. Admin account was not seeded.");
        return;
    }

    if (await _repo.GetByEmail(email) != null)
    {
        _logger.LogWarning("Admin email {Email} is already used. Admin account was not seeded.", email);
        return;
    }

    var (hash, salt) = _security.HashPassword(password);
    await _repo.Add(new Passenger
    {
        FullName = string.IsNullOrWhiteSpace(fullName) ? "Railway Admin" : fullName.Trim(),
        Email = email.Trim(),
        PasswordHash = hash,
        PasswordSalt = salt,
        Role = "Admin"
    });
}
```

Behaviour:

- Exactly one Admin is intended: if any Admin row exists, seeding stops.
- If the password is not configured, no Admin is created and a warning is logged. In the tracked
  `appsettings.json`, `Admin:Password` is empty, so you must configure it locally for a demo.
- The Admin password is hashed with the same PBKDF2 helper; it is never stored in plain text.
- Restarting the service does not create a second Admin.

### 2. Admin login

`POST /gateway/passenger/login` with the configured Admin email and password. The response contains a
JWT whose `Role` claim is `Admin`. Paste it into Swagger's Authorize dialog on ports 5002, 5003 and
5004 (the token is valid in every service because they share the issuer, audience and key).

### 3. Train creation

`POST /gateway/train` (internal `/api/trains`), role Admin.

```json
{
  "trainNo": "12951",
  "name": "Demo Rajdhani",
  "source": "Mumbai CSMT",
  "destination": "Pune",
  "departureTime": "2026-12-05T06:00:00",
  "arrivalTime": "2026-12-05T10:00:00",
  "distance": 192,
  "runDays": "Mon,Wed,Fri,Sat",
  "stations": [
    { "stationName": "Mumbai CSMT", "stopNumber": 1, "distanceFromSource": 0,
      "arrivalTime": "06:00:00", "departureTime": "06:00:00" },
    { "stationName": "Lonavala", "stopNumber": 2, "distanceFromSource": 128,
      "arrivalTime": "08:00:00", "departureTime": "08:05:00" },
    { "stationName": "Pune", "stopNumber": 3, "distanceFromSource": 192,
      "arrivalTime": "10:00:00", "departureTime": "10:00:00" }
  ],
  "classes": [
    { "classCode": "2A", "seatCapacity": 10 },
    { "classCode": "3A", "seatCapacity": 60 }
  ]
}
```

Flow: `TrainsController.AddTrain` (`TrainsController.cs:38-44`) → `TrainService.AddTrain`
(`TrainService.cs:57-91`) → required-field checks → `ValidateTrainDetails` (source ≠ destination,
distance > 0) → duplicate TrainNo check (409) → optional station schedule validation (stop 1 must be
the source, distances increase, stop numbers unique) → optional class validation (valid code,
capacity > 0, unique class) → `TrainRepo.Add` → 201 `{ "message": "Train added", "trainId": ... }`.

### 4. Station creation and update

- `POST /api/trains/{id}/stations` with `{ stationName, stopNumber, distanceFromSource, arrivalTime,
  departureTime }` → 201 `{ message, stationId }`.
- `PUT /api/trains/{id}/stations/{stationId}` → 200 `{ message }`.
- `TrainService.ValidateStation` enforces: name required and at most 50 characters; stop number > 0;
  distance ≥ 0; first station must be stop 1; stop numbers unique; stop 1 must be the train source;
  distance must increase with stop number.
- Station arrival/departure times are stored but there is no business rule comparing them. This is a
  known simplification.

### 5. Class creation

`POST /api/trains/{id}/classes` with `{ classCode, seatCapacity }` → 201 `{ message, classId }`.
Codes are normalized to upper case and must be one of `1A, 2A, 3A, SL, CC, 2S, GEN`; capacity must be
greater than zero; duplicate class per train returns 409.

### 6. Fare configuration

`POST /api/fares` with `{ trainId, class, baseFare, classMultiplier }` → 201 `{ message, fareId }`.
The train must exist, the class must exist on the train, both numbers must be positive, and a second
fare for the same train and class returns 409. `PUT /api/fares/{id}` updates the amounts with the
same checks and a duplicate guard that excludes the fare being edited.

Fare meaning: `BaseFare` is a per-kilometre rate and `ClassMultiplier` scales it by class. The quote
for a segment is:

```
distance = ToStation.DistanceFromSource - FromStation.DistanceFromSource
farePerPassenger = round(distance * BaseFare * ClassMultiplier, 2, AwayFromZero)
```

For 138 km with `BaseFare = 1.5` and `ClassMultiplier = 2.0`, the result is `414.00`, which is the
LLD example and the assertion in `GetQuote_ForLlDExample_Returns414`.

### 7. Train update

`PUT /api/trains/{id}` with the same shape as creation, but stations and classes are not edited here.
The service checks: train exists (404), required fields, duplicate TrainNo excluding itself (409),
and if a stop-1 station exists its name must still equal the new source (400). Then it updates the
scalar fields.

### 8. Train deletion and restrictions

`DELETE /api/trains/{id}` → **204 No Content** on success.

```csharp
// TrainManagementService/Services/TrainService.cs:124-144
public async Task DeleteTrain(int id)
{
    var train = await _repo.GetTrain(id) ?? throw new ApiException(404, "Train not found.");

    var authorization = _httpContextAccessor.HttpContext?.Request.Headers.Authorization.ToString();
    bool hasBookings;
    try
    {
        hasBookings = await _reservationClient.HasBookingsForTrain(id, authorization);
    }
    catch (ReservationServiceUnavailableException)
    {
        // Fail safe: never delete a train when we cannot rule out historical bookings.
        throw new ApiException(500, "Train deletion could not be verified because ReservationService is unavailable.");
    }

    if (hasBookings)
        throw new ApiException(409, "Train has bookings and cannot be deleted.");

    await _repo.Delete(train);
}
```

- The guard is cross-service because bookings live in ReservationDB. It forwards the Admin token to
  the internal endpoint `internal/trains/{id}/bookings/exists`.
- If ReservationService is down, deletion is refused with 500 (fail safe).
- If any booking row exists for the train, including cancelled ones, deletion returns 409.
- If allowed, cascade delete removes stations, classes, fares and availability inside TrainDB.
- Historical bookings in ReservationDB keep their logical `TrainId`; the train row is gone, so
  ticket views still show the stored TrainId but the timetable no longer exists. This is a known
  consequence of logical references.

### Spoken answer for the admin flow

> The Admin is seeded once at PassengerService startup when a password is configured. Login is the
> normal login and simply returns a token with Role Admin. On the train service, write endpoints are
> decorated with `[Authorize(Roles = "Admin")]`, so a Passenger token gets 403. Creating a train can
> include stations and classes; each is validated. Fares are added separately. Deletion calls
> ReservationService first, because a train with bookings must not be deleted, and if that call fails
> we refuse to delete rather than risk orphaning bookings.

## C6. Passenger workflow

### 1. Registration and login

Covered in C3 and C4. After login, paste the Passenger token into Swagger on ports 5002, 5003 and
5004. The token is accepted by every service because they share the signing contract.

### 2. Train search

`GET /gateway/train/search?from=Kalyan&to=Pune&date=2026-12-05` (anonymous).

`TrainService.Search` (`TrainService.cs:198-267`):

- Validates from/to present, different, and date not in the past.
- Loads all trains with stations and classes.
- Returns 404 if either station name is unknown across all trains.
- Returns 400 if trains contain both stations but not in the correct stop order.
- Filters by `RunsOn` and stop order, then loads availability per class for the date.
- If no availability row exists, reports the class capacity as available (read-only fallback); it
  does not create a row during search.
- Response: `{ "trains": [ { trainId, trainNo, name, source, destination, seats: [ { class,
  seatsAvailable } ] } ] }`.

### 3. Fare quote

`POST /gateway/fare/quote`, any authenticated user (Passenger or Admin).

Body: `{ trainId, class, fromStation, toStation }`. `TrainService.GetQuote`
(`TrainService.cs:321-348`) loads the train, normalizes the class, finds the fare, finds both
stations, checks stop order, computes distance and fare per passenger. 404 when the train, fare or
station is missing; 400 when the class code or stop order is invalid.

### 4. Seat availability check

`POST /gateway/seats/check` (anonymous), body `{ trainId, class, journeyDate, seatCount }`.

`CheckSeats` validates the train, class, date (not past), run day and seat count (1–6), then
`GetOrCreateAvailability` creates the row from class capacity on first use or returns the existing
row. This is the point where an Availability row is created.

### 5. Booking (one request, 1–6 passengers)

`POST /gateway/reservation/book`, role Passenger.

```json
{
  "trainId": 1,
  "class": "2A",
  "fromStation": "Mumbai CSMT",
  "toStation": "Pune",
  "journeyDate": "2026-12-05",
  "passengers": [
    { "name": "Rohan Mehta", "age": 30 },
    { "name": "Neha Mehta", "age": 28 }
  ]
}
```

This is the railway version of "order two medicines in one order": one booking request contains a
list of passengers, and the backend treats it as one booking with several booking-passenger rows.

Actual order inside `TicketService.BookTicket` (`TicketService.cs:54-173`):

1. `RequireUser` and `ValidateBookRequest` (train id, class/stations required, stations different,
   date not past, 1–6 passengers, each name 1–100 chars, age 1–120).
2. Read the Authorization header to forward.
3. Fetch the train from TrainManagementService (`GET api/trains/{id}`); 404 if missing; 500 if
   unreachable.
4. Verify the class exists on the train (400 if not).
5. Find from/to stations by name and check stop order (400 if missing or reversed).
6. Check the train runs on the journey date (400 if not).
7. Request a quote (`POST api/fares/quote`); 400/404 are forwarded, other failures become 500.
8. Compute `amount = round(farePerPassenger * seatCount, 2, AwayFromZero)`.
9. Ask TrainManagementService to reduce seats (`POST api/seats/reduce`). A 409 becomes
   `409 Not enough seats available.`; 400/404 are forwarded.
10. Build the `Booking` with `PendingPayment`, a PNR and the station-name snapshots.
11. Enter `SeatAssignmentLock` (a static `SemaphoreSlim`), load taken seats for the same
    train/class/date from active bookings, assign `S1, S2, ...`, add `BookingPassenger` rows, save.
12. If saving fails, log, restore seats best-effort and return 500.
13. Ask PaymentService to initiate (`POST api/payments/initiate`). If it fails, mark the booking
    `PaymentFailed`, try to save, restore seats best-effort, return 500 with an explicit message.
14. Send the booking email best-effort to the token's `Email` claim.
15. Return 201 `{ message, pnr, amount, status, paymentId, seats }`.

PNR: `"PNR" + DateTime.Now.ToString("yyMMddHHmmssfff")` → `PNR` plus 15 digits
(`TicketService.cs:337-340`). The test asserts `^PNR\d{15}$`.

Seat assignment: `AssignSeats(count, takenSeats)` puts taken seats into a case-insensitive hash set
and returns the lowest `S<n>` strings not already used (`TicketService.cs:342-357`). The lock protects
two requests in the same process from reading the same taken set; it does not protect multiple
ReservationService instances.

Tables affected: TrainDB `Availability.SeatsAvailable` decreases; ReservationDB `Booking` and
`BookingPassenger` gain rows; PaymentDB `Payment` gains a Pending row.

### 6. Payment confirmation

`POST /gateway/payment/confirm`, role Passenger.

Body: `{ paymentId, isSuccess, transactionRef }`.

`PaymentService.Confirm` (`PaymentService.cs:76-120`):

1. Validate PaymentId > 0.
2. Load payment (404 if missing).
3. Build the caller from claims and **verify ownership before the status check** (404 if not owner).
4. Require `Pending` (409 otherwise).
5. Normalize the transaction reference (trim, null if empty, 400 if > 40).
6. Set `Success` or `Failed` and save.
7. Call ReservationService `POST api/tickets/payment-update` with the forwarded passenger token and
   `X-Service-Key`.
8. Return 200 `{ message, paymentId, status, bookingStatus }`.

The callback (`TicketService.UpdatePayment`, `TicketService.cs:252-315`):

- Requires a valid BookingId and a payment status of `Success` or `Failed`; otherwise 400.
- Loads the booking (404) and rejects a cancelled booking (409).
- On success: if already Confirmed, returns idempotently; if PendingPayment, sets Confirmed and
  sends the payment email; any other status is 409.
- On failure: if already PaymentFailed, returns idempotently (does not restore seats twice); if
  PendingPayment, sets PaymentFailed, restores seats strictly, and sends the failure email; any
  other status is 409.

Note the failure window: PaymentService saves the payment first. If the booking callback fails, the
payment is Success or Failed but the booking may remain PendingPayment. The PaymentService response
is 500 with a message saying the booking update failed; it does not pretend the booking changed. This
is a documented limitation, not a hidden success.

### 7. Booking confirmation, PNR lookup and history

- Confirmed booking: `Payment.Success` + `Booking.Confirmed`.
- `GET /gateway/reservation/{pnr}` is **anonymous**. Anyone who knows the PNR can read that ticket.
- `GET /gateway/reservation/mine`, role Passenger, returns `{ tickets: [...] }` for the `UserId`
  claim.
- Ticket data includes booking id, PNR, train id, class, journey date, stations, amount, status and
  passengers with names, ages and seat numbers.

### 8. Cancellation

`POST /gateway/reservation/cancel`, role Passenger, body `{ pnr }`.

`TicketService.CancelTicket` (`TicketService.cs:194-250`):

- Requires a user and non-empty PNR.
- Loads the booking by PNR (404).
- If the booking belongs to another user, returns 404, not 403, so existence is not revealed.
- Already Cancelled → 409.
- Per-status behaviour:

| Booking status | Refund? | Restore seats? | New status | Message |
|---|---|---|---|---|
| `Confirmed` | Yes, PaymentService refund first | Yes, strictly | `Cancelled` | "Ticket cancelled and payment refunded" |
| `PendingPayment` | No | Yes, strictly | `Cancelled` | "Ticket cancelled" |
| `PaymentFailed` | No | No (already restored by the failure path) | `Cancelled` | "Ticket cancelled" |
| Other | — | — | 409 | Cannot be cancelled |

- A refund 409 from PaymentService means "already refunded" and is tolerated; the cancellation
  continues.
- A refund failure or a strict restore failure returns 500 and the booking is not marked Cancelled.
  This keeps money and seats consistent with the status.
- Success sends a cancellation email best-effort and returns 200 `{ message, pnr, status }`.

### 9. Email notifications

ReservationService sends four email types through `IEmailSender`:

- Booking created (after payment initiation succeeds).
- Payment successful (inside the success callback).
- Payment failed (inside the failure callback).
- Ticket cancelled.

`SendEmailSafeAsync` (`TicketService.cs:531-545`) catches every exception and only logs a warning.
Email is never allowed to fail a booking or a payment, as the LLD requires. Locally the SMTP host is
`localhost` and no mail server is assumed, so delivery is not verified.

### 10. Status machines

Booking:

```
PendingPayment ──payment success──> Confirmed ──cancel──> Cancelled
       │                                  (refund + restore)
       ├──payment failure──> PaymentFailed ──cancel──> Cancelled (no restore)
       └──cancel────────────> Cancelled (restore only)
```

Payment:

```
Pending ──confirm true──> Success ──refund──> Refunded
   └────confirm false───> Failed
```

Seats (Availability.SeatsAvailable):

```
reduce (conditional UPDATE requires SeatsAvailable >= count)
restore (conditional UPDATE requires SeatsAvailable <= TotalSeats - count)
```

### Tables affected per operation

| Operation | PassengerDB | TrainDB | ReservationDB | PaymentDB |
|---|---|---|---|---|
| Register/login | insert / read Passenger | — | — | — |
| Search/quote | — | read Train/Station/Class/Fare/Availability | — | — |
| Check seats | — | insert/read Availability | — | — |
| Book | — | reduce Availability | insert Booking + BookingPassenger | insert Payment (Pending) |
| Confirm payment | — | restore on failure | update Booking status | update Payment |
| View ticket/history | — | — | read Booking + BookingPassenger | — |
| Cancel | — | restore Availability | update Booking | update Payment (refund) |

## C7. Inter-service communication

### Synchronous versus asynchronous

- **Synchronous**: the caller sends a request and waits for the response. If the callee is slow or
  down, the caller waits or fails. Implementation: HTTP + JSON.
- **Asynchronous**: the caller publishes a message and continues; another process consumes it later.
  Implementation: a broker such as RabbitMQ or Kafka.

This project uses only synchronous HTTP. There is no message broker. The LLD and implementation both
treat the booking workflow as request/response: the passenger expects a PNR and payment id in the
same HTTP response.

Why synchronous: it is simpler to trace and demonstrate; the project scope explicitly excluded
brokers; every step needs the previous result (quote before amount, reduce before save, booking id
before payment). The cost is that a downstream outage becomes a visible 500 and there is no built-in
retry or queue.

### HttpClient and typed clients

Each consuming service registers a typed client:

```csharp
// ReservationService/Program.cs:67-81
var trainServiceUrl = builder.Configuration["ServiceUrls:TrainManagementService"]
    ?? throw new InvalidOperationException("ServiceUrls:TrainManagementService is missing.");
builder.Services.AddHttpClient<ITrainClient, TrainClient>(client =>
{
    client.BaseAddress = new Uri(trainServiceUrl.TrimEnd('/') + "/");
    client.Timeout = TimeSpan.FromSeconds(10);
});

var paymentServiceUrl = builder.Configuration["ServiceUrls:PaymentService"]
    ?? throw new InvalidOperationException("ServiceUrls:PaymentService is missing.");
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri(paymentServiceUrl.TrimEnd('/') + "/");
    client.Timeout = TimeSpan.FromSeconds(10);
});
```

- `AddHttpClient<TInterface, TImplementation>` registers the client class and injects a configured
  `HttpClient`.
- `BaseAddress` makes relative paths such as `api/fares/quote` resolve correctly.
- A 10-second timeout prevents a hung downstream call from hanging the request forever.
- Typed clients are transient by default; `HttpClient` instances are pooled by the handler.

### Serialization

Requests use `JsonContent.Create(...)`, which uses the web JSON defaults: camelCase property names
and case-insensitive reading. Responses are read with `ReadFromJsonAsync<T>()`. The DTO classes in
`ReservationService/Clients/TrainClient.cs` and `PaymentClient.cs` mirror the JSON contracts of the
callee. ASP.NET Core produces camelCase JSON, which is why the response DTOs work with PascalCase C#
properties.

### Forwarding JWT

Every client copies the incoming Authorization header:

```csharp
// ReservationService/Clients/HttpClientHelpers.cs:7-11
public static void AddAuthorization(HttpRequestMessage request, string? authorizationHeader)
{
    if (!string.IsNullOrWhiteSpace(authorizationHeader))
        request.Headers.TryAddWithoutValidation("Authorization", authorizationHeader);
}
```

Why forward: the downstream endpoint has `[Authorize]` or `[Authorize(Roles = "Passenger")]`, so it
needs the caller's identity. Forwarding also lets ReservationService pass the passenger's identity to
PaymentService, which uses it for ownership checks and for the email claim on the callback.

### Service-to-service authentication

Two mechanisms exist:

1. **JWT** on every internal endpoint. `InternalController` has `[Authorize]`; the internal payment
   callback also has `[Authorize]`.
2. **`X-Service-Key`** only on the payment callback (`POST /api/tickets/payment-update`).

The callback check:

```csharp
// ReservationService/Controllers/TicketsController.cs:56-76
[HttpPost("payment-update")]
[Authorize]
public async Task<IActionResult> UpdatePayment([FromBody] PaymentUpdate update)
{
    if (!HasValidServiceKey())
        throw new ApiException(401, "Service authentication is required.");

    return Ok(await _service.UpdatePayment(update));
}

private bool HasValidServiceKey()
{
    var provided = Request.Headers[ServiceKeyHeader].ToString();
    if (string.IsNullOrEmpty(_serviceKey) || string.IsNullOrEmpty(provided))
        return false;

    var expected = Encoding.UTF8.GetBytes(_serviceKey);
    var actual = Encoding.UTF8.GetBytes(provided);
    return expected.Length == actual.Length &&
           CryptographicOperations.FixedTimeEquals(expected, actual);
}
```

The caller adds it:

```csharp
// PaymentService/Clients/ReservationClient.cs:83-85
AddAuthorization(request, authorizationHeader);
if (!string.IsNullOrWhiteSpace(_serviceKey))
    request.Headers.TryAddWithoutValidation(ServiceKeyHeader, _serviceKey);
```

The service key is configured through `InternalAuth:ServiceKey`, and both ReservationService and
PaymentService refuse to start without it. The key is compared in constant time, and the length is
checked first. The actual value must be set locally; it is empty in the tracked files.

Why both a JWT and a key: the JWT proves a user identity, but any passenger token could otherwise call
the callback directly. The key proves the caller is the payment service. A production design would use
a per-service identity, mutual TLS or signed service tokens.

### Every actual inter-service path

| # | Caller | Callee | Method and path | Auth | Purpose | Failure mapping |
|---|---|---|---|---|---|---|
| 1 | Reservation | Train | `GET api/trains/{id}` | JWT | Load train, stations, classes | 404 → booking 404; transport → 500 |
| 2 | Reservation | Train | `POST api/fares/quote` | JWT | Fare per passenger | 400/404 forwarded; other → 500 |
| 3 | Reservation | Train | `POST api/seats/reduce` | JWT | Reserve seats | 409 → "Not enough seats"; 400/404 forwarded; other → 500 |
| 4 | Reservation | Train | `POST api/seats/restore` | JWT | Release seats on failure/cancel | Best-effort or strict 500 |
| 5 | Reservation | Payment | `POST api/payments/initiate` | JWT | Create Pending payment | Transport/5xx → booking PaymentFailed + restore + 500 |
| 6 | Reservation | Payment | `POST api/payments/refund` | JWT | Refund on cancel | 409 tolerated as already refunded; other → 500, booking stays |
| 7 | Payment | Reservation | `GET internal/bookings/{id}/owner` | JWT | Ownership check | 404 → payment 404; transport → 500 |
| 8 | Payment | Reservation | `POST api/tickets/payment-update` | JWT + `X-Service-Key` | Push payment result | Failure → 500 "payment recorded, booking update failed" |
| 9 | Train | Reservation | `GET internal/trains/{id}/bookings/exists` | JWT | Deletion guard | Transport/5xx → deletion 500; bookings → deletion 409 |

There is no direct Train → Payment call and no Payment → Train call.

### Booking sequence (actual)

```mermaid
sequenceDiagram
    participant P as Passenger
    participant G as YARP Gateway
    participant R as ReservationService
    participant T as TrainManagementService
    participant Y as PaymentService
    P->>G: POST /gateway/reservation/book + JWT
    G->>R: POST /api/tickets/book + JWT
    R->>T: GET /api/trains/{id}
    T-->>R: train + stations + classes
    R->>T: POST /api/fares/quote
    T-->>R: farePerPassenger
    R->>T: POST /api/seats/reduce
    T-->>R: seats reduced (or 409)
    R->>R: save Booking + BookingPassengers (PendingPayment)
    R->>Y: POST /api/payments/initiate
    Y->>R: GET internal/bookings/{id}/owner
    R-->>Y: owner userId
    Y-->>R: paymentId (Pending)
    R-->>G: 201 BookResult
    G-->>P: 201 BookResult
```

Note the ownership check on initiate: PaymentService calls ReservationService before creating the
payment. This happens for every initiation, including the one made by ReservationService, because
the passenger token is forwarded.

### Payment confirmation sequence (actual)

```mermaid
sequenceDiagram
    participant P as Passenger
    participant G as YARP Gateway
    participant Y as PaymentService
    participant R as ReservationService
    participant S as SMTP
    P->>G: POST /gateway/payment/confirm + JWT
    G->>Y: POST /api/payments/confirm
    Y->>R: GET internal/bookings/{id}/owner
    R-->>Y: owner
    Y->>Y: save payment Success/Failed
    Y->>R: POST /api/tickets/payment-update + JWT + X-Service-Key
    alt success
        R->>R: Booking.Confirmed
        R->>S: payment success email (best effort)
    else failure
        R->>R: Booking.PaymentFailed
        R->>R: restore seats strictly
        R->>S: payment failed email (best effort)
    end
    R-->>Y: bookingStatus
    Y-->>G: 200 ConfirmResult
    G-->>P: 200 ConfirmResult
```

### Cancellation sequence (actual)

```mermaid
sequenceDiagram
    participant P as Passenger
    participant G as YARP Gateway
    participant R as ReservationService
    participant Y as PaymentService
    participant T as TrainManagementService
    P->>G: POST /gateway/reservation/cancel + JWT
    G->>R: POST /api/tickets/cancel
    alt Confirmed
        R->>Y: POST /api/payments/refund
        Y-->>R: Refunded (or 409 already refunded)
        R->>T: POST /api/seats/restore (strict)
    else PendingPayment
        R->>T: POST /api/seats/restore (strict)
    else PaymentFailed
        R->>R: no refund, no restore
    end
    R->>R: Booking.Cancelled
    R-->>G: 200 CancelResult
    G-->>P: 200 CancelResult
```

### How statuses change through the workflow

- Booking starts `PendingPayment`.
- Payment starts `Pending`.
- Confirm success → Payment `Success`, Booking `Confirmed`.
- Confirm failure → Payment `Failed`, Booking `PaymentFailed`, seats restored.
- Cancel `Confirmed` → Payment `Refunded`, Booking `Cancelled`, seats restored.
- Cancel `PendingPayment` → Booking `Cancelled`, seats restored; Payment stays `Pending`.
- Cancel `PaymentFailed` → Booking `Cancelled`; no refund and no second restore.
- Duplicate success callback on a Confirmed booking returns the current status without a second
  email or update. Duplicate failure callback on PaymentFailed returns without a second restore.

### What happens when a downstream operation fails

| Failure point | Actual behaviour | User sees |
|---|---|---|
| Train service down during train read | Booking not created, no seats touched | 500 "Train service is unavailable. Booking was not created." |
| Train service down during quote | Booking not created | 500 same message |
| Train service down during reduce | Booking not created | 500 same message |
| Seats insufficient | No booking saved; no payment initiated | 409 "Not enough seats available." |
| Payment initiate fails after seats reduced | Booking saved as PaymentFailed (best effort), seats restored best-effort | 500 explaining PaymentFailed and released seats |
| Booking save fails after seats reduced | Seats restored best-effort | 500 "Booking could not be saved. Reserved seats were released." |
| ReservationService down during confirm | Payment row already updated; no fake booking success | 500 "Payment was recorded as Success/Failed, but the booking update failed..." |
| ReservationService down during ownership check | Payment operation refused | 500 ownership could not be verified |
| ReservationService down during refund | Booking not cancelled | 500 "Payment could not be refunded. The booking was not cancelled." |
| ReservationService down during train delete guard | Deletion refused | 500 |
| Email fails | Ignored after logging | Normal success response |

### Spoken answer

> All service-to-service calls are synchronous HTTP through typed HttpClients with a ten-second
> timeout. The caller forwards the user's JWT, and the payment callback also adds a constant-time
> checked X-Service-Key. The internal endpoints are outside every gateway route. Because there is no
> distributed transaction, the code orders the steps so the most reversible failure happens first:
> reduce seats, save the booking with a restore on failure, then initiate payment with a
> PaymentFailed plus restore on failure. Cancellation refunds before restoring seats for a confirmed
> booking, and refuses to cancel if a strict step fails.

---

# SECTION D — Dependency Injection and Repository Pattern

### What is a dependency?

A dependency is an object that a class needs to do its job. `TicketService` depends on a booking
repository, a train client, a payment client, an email sender, an HTTP context accessor and a
logger. `AccountController` depends on `IAccountService`.

### What is dependency injection and why is it required?

Dependency injection (DI) means a class receives its dependencies from outside instead of creating
them. Benefits:

- Testability: tests pass mocks for the interfaces.
- Loose coupling: a class depends on `IBookingRepo`, not `BookingRepo`.
- One place to configure lifetimes and connection details.
- No duplicated `new` calls or manual disposal.

### Injection styles

- **Constructor injection**: dependencies are constructor parameters. Used everywhere in this
  project.
- **Property injection**: the container sets a public property. Not used.
- **Method injection**: a dependency is passed to one method. Not used for services, though normal
  method parameters obviously exist (`BookTicket(request, userId)`).

### Why constructor injection

It makes dependencies explicit and mandatory, and the object is never in a half-initialized state.
Fields are `private readonly`, so they cannot be replaced accidentally:

```csharp
// ReservationService/Services/TicketService.cs:31-52 (abridged)
private readonly IBookingRepo _repo;
private readonly ITrainClient _trainClient;
private readonly IPaymentClient _paymentClient;
private readonly IEmailSender _emailSender;
private readonly IHttpContextAccessor _httpContextAccessor;
private readonly ILogger<TicketService> _logger;

public TicketService(
    IBookingRepo repo,
    ITrainClient trainClient,
    IPaymentClient paymentClient,
    IEmailSender emailSender,
    IHttpContextAccessor httpContextAccessor,
    ILogger<TicketService> logger)
{
    _repo = repo;
    _trainClient = trainClient;
    _paymentClient = paymentClient;
    _emailSender = emailSender;
    _httpContextAccessor = httpContextAccessor;
    _logger = logger;
}
```

### Dependency inversion and inversion of control

- **Dependency inversion principle (DIP)**: high-level policy should not depend on low-level detail;
  both should depend on abstractions. `TicketService` depends on `IBookingRepo` and `ITrainClient`,
  not on EF Core or `HttpClient` details.
- **Inversion of control (IoC)**: the framework, not the class, creates and wires objects. ASP.NET
  Core's container is the IoC container.

### Interface versus implementation

An interface declares what is needed; a class implements how. Example:
`IEmailSender` has `SendEmailAsync(string to, string subject, string body)`
(`ReservationService/Helpers/EmailSender.cs:17-20`), and `EmailSender` implements it with SMTP. Tests
mock the interface and never contact SMTP.

### Lifetimes actually used

| Lifetime | Meaning | Registered here |
|---|---|---|
| Transient | New instance each resolution | Typed HttpClients (`ITrainClient`, `IPaymentClient`, `IReservationClient`) |
| Scoped | One instance per HTTP request | Repositories, application services, `SecurityHelper`, `AdminSeeder`, DbContexts |
| Singleton | One instance for the process | `IHttpContextAccessor` (framework default), logging, YARP services |

Registrations:

```csharp
// PassengerService/Program.cs:55-58
builder.Services.AddScoped<IPassengerRepo, PassengerRepo>();
builder.Services.AddScoped<SecurityHelper>();
builder.Services.AddScoped<IAccountService, AccountService>();
builder.Services.AddScoped<AdminSeeder>();

// ReservationService/Program.cs:60-65
builder.Services.AddScoped<IBookingRepo, BookingRepo>();
builder.Services.AddScoped<ITicketService, TicketService>();
builder.Services.AddHttpContextAccessor();
builder.Services.Configure<SmtpOptions>(builder.Configuration.GetSection("Smtp"));
builder.Services.AddScoped<IEmailSender, EmailSender>();
```

`AddDbContext<T>` registers the context as scoped by default. A request gets one context, shared by
the repository and the service for that request.

### DbContext lifecycle

- Scoped: one context per HTTP request. It caches tracked entities for the request and is disposed at
  the end.
- Must not be a singleton: a singleton context would accumulate tracked entities forever, is not
  thread-safe, and would share a connection/state across concurrent requests.
- A scoped context also cannot be injected into a singleton (captive dependency). The project avoids
  this by keeping services and repositories scoped.
- `AddDbContextFactory` is not used at runtime; the design-time factories implement
  `IDesignTimeDbContextFactory` only for `dotnet ef`.

### Typed HttpClient lifecycle

`AddHttpClient<TInterface, TImplementation>` registers the typed client as transient. The underlying
`HttpMessageHandler` is pooled and rotated by the factory, which avoids socket exhaustion. This is why
the project does not create `new HttpClient()` inside services.

### How the container resolves an entire dependency chain

For `POST /api/tickets/book`:

1. The routing/controller activator asks the container for `TicketsController`.
2. `TicketsController` needs `ITicketService` and `IConfiguration`.
3. The container resolves `ITicketService` to `TicketService`.
4. `TicketService` needs `IBookingRepo`, `ITrainClient`, `IPaymentClient`, `IEmailSender`,
   `IHttpContextAccessor`, `ILogger<TicketService>`.
5. `IBookingRepo` resolves to `BookingRepo`, which needs `ReservationDbContext`.
6. `ReservationDbContext` was registered with options containing the `ReservationDB` connection
   string.
7. The typed clients receive configured `HttpClient` objects.
8. The whole graph is built once per request scope and disposed at the end.

If a registration is missing, the request fails with an "Unable to resolve service" exception; this
is a common evaluation question and the fix is to add the missing `AddScoped`/`AddHttpClient` line.

### Why a repository layer when EF Core already provides DbContext/DbSet

Reasons:

- It gives each service a small, named API (`GetTakenSeats`, `TryReduceSeats`) rather than exposing
  arbitrary LINQ everywhere.
- Business services can be unit tested with a mocked `IBookingRepo`; EF Core and SQL Server are not
  needed in tests.
- Query changes stay in one place.
- It keeps `DbContext` out of controllers and out of business rules.

Disadvantages:

- Extra classes and mapping for simple CRUD.
- A generic repository can hide useful EF features; this project uses targeted methods instead.
- Some purists argue EF Core's `DbSet` is already a repository; that is a valid alternative.

Alternatives: use `DbContext` directly in services; use a query object/handler (CQRS-lite); use a
third-party repository library. This project chose thin, explicit repositories.

### Spoken answer

> Every service is wired with constructor injection. Repositories, services and DbContexts are
> scoped, typed HttpClients are transient, and infrastructure such as logging and the HTTP context
> accessor is singleton. The service depends on interfaces, which is what allows Moq tests. I keep a
> repository layer because it gives the business layer a small set of named database operations and
> removes EF Core from unit tests; the trade-off is a little extra code.

---

# SECTION E — JWT, Authentication and Security

### Authentication versus authorization

- **Authentication**: who are you? Proved by a valid token or credentials. Failure → 401.
- **Authorization**: are you allowed? Checked by `[Authorize]` roles or ownership rules. Failure →
  403 (or 404 when existence must be hidden).

### JWT basics

- **JWT** = JSON Web Token. Three Base64URL parts: header.payload.signature.
- **Header**: algorithm and type, for example `{"alg":"HS256","typ":"JWT"}`.
- **Payload**: claims, for example `UserId`, `Email`, `Role`, `iss`, `aud`, `exp`.
- **Signature**: HMAC-SHA256 over header and payload using the shared key. Any change to the payload
  invalidates the signature.
- **Claims**: statements about the subject. This project uses `UserId`, `Email`, `Role`, plus
  registered claims `iss`, `aud`, `exp`.
- **Issuer/audience**: both `RailwayReservation`; validation checks both.
- **Expiration**: `exp` set from `Jwt:ExpiryMinutes` (120).
- **Signing key**: configured in `Jwt:Key`.
- **Symmetric signing**: HS256 uses one shared secret for signing and verification.
- **Base64URL**: URL-safe base64 without padding; not encryption.
- **Signed vs encrypted**: a JWT is normally signed, not encrypted. Anyone can read the payload; they
  cannot alter it undetected. Do not put secrets in claims.
- **Bearer token**: sent as `Authorization: Bearer <token>`.
- **Access token**: short-lived credential for API calls; this is what the project issues.
- **Refresh token**: long-lived token used to obtain a new access token. **Not implemented.**
- **ID token**: authentication result for an OIDC client. Not used.

### Where JWT is implemented

| Concern | File and line |
|---|---|
| Token creation | `PassengerService/Helpers/SecurityHelper.cs:33-57` |
| Claims | `SecurityHelper.cs:41-47` |
| Expiry | `SecurityHelper.cs:36`, `:53` |
| Validation setup | `PassengerService/Program.cs:35-52`; `TrainManagementService/Program.cs:36-53`; `ReservationService/Program.cs:36-57`; `PaymentService/Program.cs:37-58` |
| Role authorization | `[Authorize(Roles = "Admin")]` on train/fare write endpoints; `[Authorize(Roles = "Passenger")]` on booking/cancel/mine/confirm |
| User identity extraction | `ReservationService/Helpers/UserClaims.cs:7-14`; `PaymentService/Services/PaymentService.cs:167-178` |
| Swagger bearer scheme | `Program.cs:16-31` in each service |

### Validation parameters

```csharp
// Same shape in all four services, e.g. PassengerService/Program.cs:36-52
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.RequireHttpsMetadata = false;
        options.MapInboundClaims = false;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateIssuerSigningKey = true,
            ValidateLifetime = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey)),
            RoleClaimType = "Role"
        };
    });
```

- `ValidateIssuer` / `ValidateAudience`: the token must be for this system.
- `ValidateIssuerSigningKey`: the signature must verify with the configured key.
- `ValidateLifetime`: `exp` and `nbf` are checked. The default clock skew is 5 minutes; the tests set
  `ClockSkew = TimeSpan.Zero` for determinism.
- `MapInboundClaims = false`: stops the handler from renaming claims such as `sub`; the custom claim
  names stay exactly `UserId`, `Email`, `Role`.
- `RoleClaimType = "Role"`: `[Authorize(Roles = "...")]` looks at the `Role` claim.
- `RequireHttpsMetadata = false`: allows HTTP in local development. Production should use HTTPS.

### How identity is extracted

```csharp
// ReservationService/Helpers/UserClaims.cs:7-14
public static int GetUserId(ClaimsPrincipal user)
{
    var value = user.FindFirst("UserId")?.Value;
    if (int.TryParse(value, out var userId) && userId > 0)
        return userId;

    throw new ApiException(401, "User identity is missing.");
}
```

PaymentService reads `UserId` and `Role` similarly and keeps the raw Authorization header for
downstream calls (`PaymentService.cs:167-178`). If the claim is missing or invalid, the operation
returns 401.

### Role-based authorization in practice

- `[Authorize(Roles = "Admin")]`: add/update/delete train, add/update station, add class, add/update
  fare.
- `[Authorize(Roles = "Passenger")]`: book ticket, my tickets, cancel, payment confirm.
- `[Authorize]`: fare quote, seat reduce/restore, payment initiate/get/refund, payment-update
  callback, internal endpoints.
- No `[AllowAnonymous]` attribute is used. Anonymous endpoints simply have no authorize attribute.

A Passenger calling an Admin endpoint gets 403 before the controller method runs. An Admin calling a
Passenger-only endpoint such as `POST /api/tickets/book` also gets 403, because the role does not
match.

### Ownership authorization

Ownership is business-level authorization and is separate from `[Authorize]`:

- **Booking/cancel/mine**: `CancelTicket` compares `booking.UserId` with the token's `UserId` and
  returns 404 for another user. `GetMyTickets` filters by the token's user.
- **Payment**: `EnsureOwnership` calls ReservationService for the booking owner before any
  initiate/confirm/get/refund operation. Admins bypass the check deliberately for read/refund
  operations; passengers must own the booking. Another user gets 404, not 403, to avoid leaking
  existence.

### 401 versus 403

| Situation | Status | Source |
|---|---|---|
| No token on a protected endpoint | 401 | JWT middleware + challenge |
| Invalid signature, wrong issuer/audience, expired token | 401 | JWT middleware |
| Valid token, wrong role | 403 | Authorization middleware |
| Valid token, no `UserId` claim where code requires it | 401 | `UserClaims`/`GetCaller` throws `ApiException(401)` |
| Valid Passenger token, callback without service key | 401 | `TicketsController` throws `ApiException(401)` |
| Valid token, booking belongs to another user | 404 | Ownership check hides existence |
| Valid token, ownership cannot be verified because ReservationService is down | 500 | `EnsureOwnership` |

Note the body difference: a middleware 401/403 usually has no `{ message }` body, while an
`ApiException` 401/403 produced by the service key or claims helper does have the project's
`{ "message": "..." }` shape through `ExceptionMiddleware`.

### What happens on token problems

- **Expired token**: validation fails, request stops with 401. The user must log in again. There is
  no refresh flow.
- **Modified payload**: the signature no longer matches, so validation fails with 401.
- **PassengerService unavailable after login**: tokens still validate in the other services, because
  they only need the shared key and issuer/audience. New logins and registrations fail, but existing
  tokens keep working until they expire. There is no revocation list.
- **Token issued by another system with a different key**: signature fails, 401.

### Swagger and gateway

- Each service registers a Bearer security definition and requirement
  (`PassengerService/Program.cs:16-31`), so the Swagger UI shows an Authorize button. Paste the raw
  token; Swagger adds `Bearer `.
- Swagger UI is served on each service's own port. The gateway does not expose Swagger.
- The gateway forwards `Authorization` unchanged and does not validate it.

### Packages

- `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.15 in all four services.
- `System.IdentityModel.Tokens.Jwt` comes with the JwtBearer dependency and is used directly in
  `SecurityHelper` for `JwtSecurityToken` and `JwtSecurityTokenHandler`.

### Password security

**Hashing versus encryption versus encoding**

- Encoding (Base64) is reversible and offers no secrecy.
- Encryption is reversible with a key; you can recover the plaintext.
- Hashing is one-way. Passwords are hashed, never encrypted or encoded.

**PBKDF2 in this project**

- Algorithm: PBKDF2-HMAC-SHA256.
- Iterations: 100,000.
- Salt: 16 random bytes per user from `RandomNumberGenerator.GetBytes(16)`.
- Hash: 32 bytes.
- Verification: recompute with the stored salt, compare with `FixedTimeEquals`.
- The database stores hash and salt as `varbinary(max)`; plaintext is never stored.

```csharp
// PassengerService/Helpers/SecurityHelper.cs:20-31
public (byte[] Hash, byte[] Salt) HashPassword(string password)
{
    var salt = RandomNumberGenerator.GetBytes(16);
    var hash = Rfc2898DeriveBytes.Pbkdf2(password, salt, 100_000, HashAlgorithmName.SHA256, 32);
    return (hash, salt);
}

public bool VerifyPassword(string password, byte[] hash, byte[] salt)
{
    var computed = Rfc2898DeriveBytes.Pbkdf2(password, salt, 100_000, HashAlgorithmName.SHA256, 32);
    return CryptographicOperations.FixedTimeEquals(computed, hash);
}
```

**Salt**: a unique random value per password, so identical passwords produce different hashes and
precomputed rainbow tables do not work.

**Iterations**: slow down brute force. 100,000 is a reasonable development value; production should
tune it to hardware and consider a memory-hard algorithm such as Argon2id.

**Timing attacks**: a normal byte comparison can return early on the first mismatch, leaking timing
information. `FixedTimeEquals` compares in constant time for equal-length arrays.

**Admin password**: hashed by the same helper during seeding. The tracked password slot is empty and
must be configured locally; it is never printed in this document. The tests use test-only
configuration values.

**Why registration cannot create an Admin**: `SignUpRequest` has no role field, and
`AccountService.Register` hard-codes `Role = "Passenger"` (`AccountService.cs:50-58`). Privilege
escalation through registration is therefore impossible by construction.

### Latest security improvements present in the code

1. **Payment initiation ownership before duplicate check** (`PaymentService.cs:42-49`). Without it,
   another passenger could probe whether a booking already has a payment by watching 409 versus 201.
2. **Ownership on confirm, get and refund** (`PaymentService.cs:84-85`, `:127-128`, `:148-149`).
   Refund ownership was the highest-impact gap, because refund changes money state.
3. **Service key on the payment callback** (`TicketsController.cs:56-76`) plus constant-time compare.
4. **Train deletion guard** (`TrainService.DeleteTrain`, `:124-144`) with fail-safe behaviour when
   ReservationService is unavailable.
5. **Admin bypass limited to payment operations**, where the role check happened earlier; booking and
   cancellation ownership are still passenger-only.

### Known security limitations

- The tracked `Jwt:Key` is the same development placeholder in all four services. Startup rejects a
  *missing* key but not the placeholder. Anyone with the repository knows it, so real deployments
  must override it identically in every service (user-secrets/environment) and rotate it.
- The internal endpoints (`internal/...`) require a JWT but no separate service identity. Any valid
  user token can call them directly on port 5003. Only the callback has an additional service key.
- `GET /api/tickets/{pnr}` is public by design; anyone with a PNR can read the ticket.
- No refresh tokens, revocation or token versioning.
- No rate limiting or account lockout.
- HTTP is used locally; `RequireHttpsMetadata = false`.
- Payment amount is caller-supplied and not compared with the booking amount.

### Spoken answer

> Authentication uses JWT Bearer tokens. PassengerService signs HS256 tokens with UserId, Email and
> Role claims and a 120-minute expiry. Every service validates issuer, audience, signing key and
> lifetime itself, with MapInboundClaims off and RoleClaimType set to Role, so role checks work with
> the literal claim name. Authorization is `[Authorize(Roles = ...)]` for endpoints, plus ownership
> checks for bookings and payments. Passwords use PBKDF2-SHA256 with 100,000 iterations, a 16-byte
> random salt and a 32-byte hash, and verification uses a fixed-time comparison. The payment callback
> additionally needs X-Service-Key so a normal passenger token cannot forge a payment result. The
> tracked JWT key is only a development placeholder, so a real deployment must override it.

---

# SECTION F — Exception Handling and Middleware

### Core concepts

- **Exception**: a runtime error that interrupts normal flow. Example: database unreachable.
- **Compile-time error versus runtime exception**: a compile error prevents building (wrong type,
  missing method). A runtime exception happens while the program runs (null, network, SQL).
- **try/catch/finally/throw**: `try` protects code, `catch` handles, `finally` always runs (used for
  releasing the seat lock), `throw` raises or rethrows.
- **Custom exception**: `ApiException` carries an HTTP status and a message.
- **Exception propagation**: an unhandled exception bubbles up the call stack until a `catch` or the
  middleware handles it.
- **Middleware**: a component in the ASP.NET Core pipeline with a `RequestDelegate _next`. It can act
  before and after the next component.
- **RequestDelegate**: `Task RequestDelegate(HttpContext context)`.
- **HttpContext**: the request, response, user, headers and request services.
- **Global versus local handling**: local `try/catch` handles one operation; global middleware
  handles everything that escapes.

### Where exception handling lives

| File | Purpose |
|---|---|
| `PassengerService/Helpers/ApiException.cs` | Business exception with `StatusCode` |
| `PassengerService/Helpers/ExceptionMiddleware.cs` | Converts exceptions to JSON |
| Same two files copied in TrainManagementService, ReservationService, PaymentService | Each service is self-contained |
| `Program.cs` of each service | `app.UseMiddleware<ExceptionMiddleware>()` first |
| `ReservationService/Clients/DownstreamServiceException.cs` | Downstream failure with service name and optional status |
| Typed clients | Translate transport errors to downstream exceptions |
| Services | Translate downstream failures to `ApiException` |

There is no separate logging framework; `ILogger<T>` is used inside services and middleware.

### ApiException

```csharp
// PassengerService/Helpers/ApiException.cs:4-12
public class ApiException : Exception
{
    public ApiException(int statusCode, string message) : base(message)
    {
        StatusCode = statusCode;
    }

    public int StatusCode { get; }
}
```

Why: the service layer should not reference `HttpContext` or `IActionResult`. It throws a business
failure with the intended HTTP status, and one middleware maps it.

### ExceptionMiddleware

```csharp
// PassengerService/Helpers/ExceptionMiddleware.cs:14-33
public async Task Invoke(HttpContext context)
{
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
        context.Response.StatusCode = StatusCodes.Status500InternalServerError;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new { message = "An unexpected error occurred." });
    }
}
```

Line-by-line:

- The method is named `Invoke` by convention; middleware needs a public
  `Task Invoke(HttpContext)` or `InvokeAsync(HttpContext)`.
- `_next(context)` runs the rest of the pipeline.
- The first catch handles known business failures and preserves the status and message.
- The second catch logs the full exception and hides details from the caller, returning a generic
  500. Stack traces and SQL details must not leak to clients.
- The response is always `application/json` with a `message` property.

Registration:

```csharp
// PassengerService/Program.cs:62
app.UseMiddleware<ExceptionMiddleware>();
```

It is the first middleware so it wraps routing, authentication, authorization and controllers. If it
were registered after `MapControllers`, controller exceptions would not reach it.

### Error response shapes

| Source | Shape |
|---|---|
| `ApiException` through middleware | `{ "message": "..." }` with the exception status |
| Unexpected exception through middleware | `{ "message": "An unexpected error occurred." }` with 500 |
| JWT middleware 401/403 | Usually empty body; WWW-Authenticate header on 401 |
| `[ApiController]` model-binding failure | RFC 7807 `ProblemDetails` with 400 and field errors |
| YARP destination unreachable | Proxy-generated 502-class response |

This is why the project's own errors are consistent but framework errors may have a different body.
If the evaluator asks "does every error use the same structure?", the honest answer is: all
application errors do; framework authentication and model-binding errors are produced by ASP.NET and
use their own formats.

### Model binding versus business validation

- Malformed JSON or a wrong type (for example a string where an int is required) is caught by model
  binding before the action runs; `[ApiController]` returns 400 automatically.
- A missing property becomes a default value (0 or empty string) and reaches the service, which
  throws `ApiException(400)`. This project relies on the service checks for required fields.
- Cross-field rules (from before to, 1–6 passengers) are manual business validation.

### Flow 1: duplicate registration email

1. Passenger submits an existing email.
2. `AccountService.Register` calls `_repo.GetByEmail(email)` and finds a row.
3. Throws `ApiException(400, "Email is already registered.")`.
4. `ExceptionMiddleware` catches, sets 400, writes `{ "message": "Email is already registered." }`.
5. Response returns through the controller pipeline and the gateway.
6. No INSERT occurs.
7. If two requests race, the repository throws `DbUpdateException`, the service converts it to the same
   400 message, and middleware returns it.

### Flow 2: insufficient seat availability

1. Passenger books 2 seats but only 1 is left.
2. ReservationService calls TrainManagementService `POST api/seats/reduce`.
3. `TrainRepo.TryReduceSeats` executes a conditional UPDATE; zero rows are affected.
4. `TrainService.ReduceSeats` throws `ApiException(409, "Not enough seats available.")`.
5. TrainManagementService's middleware returns 409 with that message.
6. `TrainClient.SendSeatRequest` sees a non-success response and throws
   `DownstreamServiceException("TrainManagementService", 409, message)`.
7. `TicketService.ReduceSeatsAsync` catches status 409 and throws
   `ApiException(409, "Not enough seats available.")`.
8. ReservationService's middleware returns 409.
9. The booking is never saved and no payment is initiated. The test
   `BookTicket_WhenNotEnoughSeats_Returns409AndDoesNotCreateBooking` verifies this.

### Flow 3: unexpected database or downstream failure

**Database failure**: a repository call throws `SqlException` or `DbUpdateException` that the service
does not recognise. It escapes to `ExceptionMiddleware`, which logs it and returns 500 with the
generic message. The client never sees the SQL error.

**Downstream transport failure** during booking: `HttpClient` throws
`HttpRequestException`/`TaskCanceledException`. The typed client wraps it in
`DownstreamServiceException` with no status. `GetTrainAsync`/`Quote`/`Reduce` translate that to
`ApiException(500, "Train service is unavailable. Booking was not created.")`. The message is
specific because the failure point is known, but no internal details are exposed.

**Payment initiation failure**: the booking exists with `PendingPayment`. The service marks it
`PaymentFailed`, tries to save, restores seats best-effort, and throws
`ApiException(500, "... booking is marked PaymentFailed and the reserved seats were released.")`.
If the follow-up save also fails, that secondary exception is logged and the original 500 is still
returned.

### Edge case: response already started

`ExceptionMiddleware` does not check `context.Response.HasStarted`. If an exception occurs after
headers or part of the body were written, writing a new status/body can fail. In this project the
services generally build a result and let the framework serialize it at the end, so the middleware
sees exceptions before the response starts. This is a known simplification.

### Spoken answer

> Each service has a custom ApiException that carries an HTTP status and a message, and one
> ExceptionMiddleware registered first in the pipeline. Business failures are thrown as ApiException
> and come back as `{ message }` with the intended status. Anything unexpected is logged and becomes a
> generic 500 so internals are not leaked. ASP.NET's own 401/403 and model-binding 400 responses are
> separate framework responses with their own formats.

---

# SECTION G — Swagger, REST APIs and Practical Demonstration

## G1. Swagger implementation

### Concepts

- **Swagger/OpenAPI**: a specification that describes HTTP endpoints, request and response schemas,
  parameters and security schemes in a machine-readable document.
- **Swagger UI**: an interactive HTML page that reads the OpenAPI document and lets you call
  endpoints.
- **Why used**: it is the project's only frontend and the fastest way to demonstrate the backend.
- **Packages**: `Swashbuckle.AspNetCore` 6.6.2 in each service. The gateway project references the
  package but does not register Swagger.

### Registration in each service

```csharp
// PassengerService/Program.cs:13-31 (same pattern in all four)
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo { Title = "Passenger Service", Version = "v1" });
    var scheme = new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "Paste the token returned by login.",
        Reference = new OpenApiReference
        {
            Type = ReferenceType.SecurityScheme,
            Id = "Bearer"
        }
    };
    options.AddSecurityDefinition("Bearer", scheme);
    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        { scheme, Array.Empty<string>() }
    });
});
```

Middleware:

```csharp
app.UseSwagger();
app.UseSwaggerUI();
```

- `AddEndpointsApiExplorer` collects endpoint metadata for the OpenAPI document.
- `SwaggerDoc` names the document version.
- `AddSecurityDefinition` declares a Bearer HTTP scheme; `AddSecurityRequirement` applies it so the
  Authorize button appears.
- `UseSwagger` serves the JSON document, `UseSwaggerUI` serves the HTML page.
- Swagger discovers controllers through the `[ApiController]`, `[Route]` and HTTP attributes.

### URLs

- `http://localhost:5001/swagger`
- `http://localhost:5002/swagger`
- `http://localhost:5003/swagger`
- `http://localhost:5004/swagger`
- No Swagger at port 5000. The gateway has no OpenAPI endpoint.

### How to authorize

1. Call login on 5001.
2. Copy the `token` value only.
3. Click Authorize on each service's Swagger page, paste the token, click Authorize.
4. Swagger sends `Authorization: Bearer <token>` on the next requests.

Authorize separately on 5002, 5003 and 5004; each Swagger page is its own browser context.

## G2. Complete API reference

Legend: **Auth** is the requirement after routing; **Role** is the role needed when applicable.
Failure codes list the expected business failures; 500 is always possible for unexpected errors.

### PassengerService

| # | Method and direct URL | Gateway URL | Purpose | Auth / Role | Body or parameters | Success | Expected failures | Controller.Method |
|---|---|---|---|---|---|---|---|---|
| 1 | POST `/api/account/register` | `/gateway/passenger/register` | Register passenger | None | `fullName`, `email`, `password` | 201 | 400 | `AccountController.Register` |
| 2 | POST `/api/account/login` | `/gateway/passenger/login` | Login Passenger/Admin | None | `email`, `password` | 200 | 400, 401 | `AccountController.Login` |

### TrainManagementService

| # | Method and direct URL | Gateway URL | Purpose | Auth / Role | Body or parameters | Success | Expected failures | Controller.Method |
|---|---|---|---|---|---|---|---|---|
| 3 | GET `/api/trains` | `/gateway/train` | List trains | None | — | 200 | — | `TrainsController.GetTrains` |
| 4 | GET `/api/trains/search` | `/gateway/train/search` | Search by route/date | None | `from`, `to`, `date` | 200 | 400, 404 | `TrainsController.Search` |
| 5 | GET `/api/trains/{id}` | `/gateway/train/{id}` | Train with stations/classes | None | `id` | 200 | 404 | `TrainsController.GetTrain` |
| 6 | POST `/api/trains` | `/gateway/train` | Add train (+ optional stations/classes) | JWT / Admin | `TrainDto` | 201 | 400, 401, 403, 409 | `TrainsController.AddTrain` |
| 7 | PUT `/api/trains/{id}` | `/gateway/train/{id}` | Update train scalars | JWT / Admin | `TrainDto` | 200 | 400, 401, 403, 404, 409 | `TrainsController.UpdateTrain` |
| 8 | DELETE `/api/trains/{id}` | `/gateway/train/{id}` | Delete train if no bookings | JWT / Admin | `id` | 204 | 401, 403, 404, 409, 500 | `TrainsController.DeleteTrain` |
| 9 | POST `/api/trains/{id}/stations` | `/gateway/train/{id}/stations` | Add station | JWT / Admin | `StationDto` | 201 | 400, 401, 403, 404, 409 | `TrainsController.AddStation` |
| 10 | PUT `/api/trains/{id}/stations/{stationId}` | `/gateway/train/{id}/stations/{stationId}` | Update station | JWT / Admin | `StationDto` | 200 | 400, 401, 403, 404, 409 | `TrainsController.UpdateStation` |
| 11 | POST `/api/trains/{id}/classes` | `/gateway/train/{id}/classes` | Add class and capacity | JWT / Admin | `ClassDto` | 201 | 400, 401, 403, 404, 409 | `TrainsController.AddClass` |
| 12 | POST `/api/fares` | `/gateway/fare` | Add fare rule | JWT / Admin | `FareDto` | 201 | 400, 401, 403, 404, 409 | `FareController.AddFare` |
| 13 | PUT `/api/fares/{id}` | `/gateway/fare/{id}` | Update fare rule | JWT / Admin | `FareDto` | 200 | 400, 401, 403, 404, 409 | `FareController.UpdateFare` |
| 14 | POST `/api/fares/quote` | `/gateway/fare/quote` | Fare per passenger | JWT | `QuoteRequest` | 200 | 400, 401, 404 | `FareController.GetQuote` |
| 15 | POST `/api/seats/check` | `/gateway/seats/check` | Check seats (creates availability row) | None | `SeatRequest` | 200 | 400, 404 | `SeatsController.CheckSeats` |
| 16 | POST `/api/seats/reduce` | `/gateway/seats/reduce` | Reserve seats | JWT | `SeatRequest` | 200 | 400, 401, 404, 409 | `SeatsController.ReduceSeats` |
| 17 | POST `/api/seats/restore` | `/gateway/seats/restore` | Release seats | JWT | `SeatRequest` | 200 | 400, 401, 404, 409 | `SeatsController.RestoreSeats` |

### ReservationService

| # | Method and direct URL | Gateway URL | Purpose | Auth / Role | Body or parameters | Success | Expected failures | Controller.Method |
|---|---|---|---|---|---|---|---|---|
| 18 | POST `/api/tickets/book` | `/gateway/reservation/book` | Book 1–6 passengers | JWT / Passenger | `BookRequest` | 201 | 400, 401, 403, 404, 409, 500 | `TicketsController.BookTicket` |
| 19 | GET `/api/tickets/{pnr}` | `/gateway/reservation/{pnr}` | Ticket by PNR (public) | None | `pnr` | 200 | 400, 404 | `TicketsController.GetTicket` |
| 20 | GET `/api/tickets/mine` | `/gateway/reservation/mine` | Own bookings | JWT / Passenger | — | 200 | 401, 403 | `TicketsController.GetMyTickets` |
| 21 | POST `/api/tickets/cancel` | `/gateway/reservation/cancel` | Cancel own booking | JWT / Passenger | `pnr` | 200 | 400, 401, 403, 404, 409, 500 | `TicketsController.CancelTicket` |
| 22 | POST `/api/tickets/payment-update` | not exposed | Payment result callback | JWT + `X-Service-Key` | `bookingId`, `paymentStatus`, `transactionRef` | 200 | 400, 401, 404, 409, 500 | `TicketsController.UpdatePayment` |
| 23 | GET `/internal/trains/{trainId}/bookings/exists` | not exposed | Deletion guard | JWT | `trainId` | 200 | 401 | `InternalController.TrainHasBookings` |
| 24 | GET `/internal/bookings/{bookingId}/owner` | not exposed | Ownership lookup | JWT | `bookingId` | 200 | 400, 401, 404 | `InternalController.GetBookingOwner` |

### PaymentService

| # | Method and direct URL | Gateway URL | Purpose | Auth / Role | Body or parameters | Success | Expected failures | Controller.Method |
|---|---|---|---|---|---|---|---|---|
| 25 | POST `/api/payments/initiate` | `/gateway/payment/initiate` | Create Pending payment | JWT | `bookingId`, `amount` | 201 | 400, 401, 404, 409, 500 | `PaymentsController.Initiate` |
| 26 | POST `/api/payments/confirm` | `/gateway/payment/confirm` | Confirm success/failure | JWT / Passenger | `paymentId`, `isSuccess`, `transactionRef` | 200 | 400, 401, 403, 404, 409, 500 | `PaymentsController.Confirm` |
| 27 | GET `/api/payments/{id}` | `/gateway/payment/{id}` | Read payment | JWT | `id` | 200 | 401, 404, 500 | `PaymentsController.GetPayment` |
| 28 | POST `/api/payments/refund` | `/gateway/payment/refund` | Mark refunded | JWT | `bookingId` | 200 | 400, 401, 404, 409, 500 | `PaymentsController.Refund` |

### Internal endpoints that must not be publicly exposed

- `GET /internal/trains/{trainId}/bookings/exists`
- `GET /internal/bookings/{bookingId}/owner`
- `POST /api/tickets/payment-update` is technically under a public-looking path but is not routed by
  the gateway either, because the gateway maps only `/gateway/*`. It is still callable directly on
  port 5003 and is protected by JWT + service key.

The gateway has no route for `/internal/*`, so these paths cannot be reached through port 5000. The
services' own ports are reachable on a developer machine, which is why authorization checks exist.

### Route-order note

`GET /api/tickets/mine` and `GET /api/tickets/{pnr}` share a shape. ASP.NET Core routing prefers the
literal segment `mine` over the parameter, so `mine` reaches `GetMyTickets` and a PNR such as
`PNR261205081530123` reaches `GetTicket`.

## G3. Complete Swagger demonstration script

### Before you start (5 minutes)

1. SQL Server Express is running and the four databases exist (migrations create them on first run
   if the databases exist; `Database.Migrate()` applies pending migrations).
2. Configure locally, without committing values:
   - `Admin:Password` for PassengerService (user-secrets or environment variable).
   - `InternalAuth:ServiceKey` for ReservationService **and** PaymentService, same value.
   - Optionally override `Jwt:Key` in all four services with the same strong value. If you leave the
     tracked development placeholder, the demo still works because all services share it, but say
     clearly that it is development-only.
3. Start the services in this order: PassengerService (5001), TrainManagementService (5002),
   ReservationService (5003), PaymentService (5004), ApiGateway (5000).
4. Open the four Swagger pages in separate browser tabs.

**Dataset used throughout**

- Train: `12951`, "Demo Rajdhani", Mumbai CSMT → Pune, 192 km, runs `Mon,Wed,Fri,Sat`.
- Stations: Mumbai CSMT (stop 1, 0 km), Lonavala (stop 2, 128 km), Pune (stop 3, 192 km).
- Classes: 2A capacity 10, 3A capacity 60.
- Fare: 2A `baseFare = 1.5`, `classMultiplier = 2.0`.
- Journey date: `2026-12-05`, which is a Saturday, so it matches the run days. If your evaluation is
  after that date, choose the next Saturday and keep `runDays` including `Sat`.
- Passenger: a new email such as `demo.passenger@example.com` with a password meeting the strength
  rule (at least 8 characters, upper, lower, digit, special). Do not use any real personal password.

### Step 1 — Register a Passenger (5001 Swagger)

- Open `http://localhost:5001/swagger`, expand `POST /api/account/register`, "Try it out".
- Body:

```json
{
  "fullName": "Demo Passenger",
  "email": "demo.passenger@example.com",
  "password": "Demo@12345"
}
```

- Execute. Expect **201**:

```json
{ "message": "Registration successful", "userId": 2, "role": "Passenger" }
```

- Database: one row in PassengerDB `Passenger` with a PBKDF2 hash and salt.
- Explain: "The role is forced to Passenger; the password is hashed, not stored."
- If the email exists, expect 400. Use a fresh email or continue with login.

### Step 2 — Login as Passenger (5001 Swagger)

- `POST /api/account/login` body:

```json
{ "email": "demo.passenger@example.com", "password": "Demo@12345" }
```

- Expect **200** with `message`, `token`, `userId`, `role`. Copy the `token` only.
- Explain: "This JWT has UserId, Email and Role claims and expires in 120 minutes."
- Authorize this token on 5002, 5003 and 5004 Swagger pages (Authorize button, paste, Authorize).

### Step 3 — Login as Admin (5001 Swagger)

- Use the configured Admin email and password (the tracked email is `admin@railway.com`; the password
  must have been configured locally before startup). Do not print the password.
- Expect **200** with `role = "Admin"`. Copy this token separately.
- Authorize the Admin token on **5002** only for now. (Also authorize on 5003/5004 if you want to
  demonstrate that Admin can read payments, but not book or cancel.)
- If login returns 401, the seeded Admin was not created. Check that `Admin:Password` was set before
  PassengerService started and that no Admin with that email already exists with a different
  password.

### Step 4 — Create the train (5002 Swagger, Admin token)

- `POST /api/trains`, body:

```json
{
  "trainNo": "12951",
  "name": "Demo Rajdhani",
  "source": "Mumbai CSMT",
  "destination": "Pune",
  "departureTime": "2026-12-05T06:00:00",
  "arrivalTime": "2026-12-05T10:00:00",
  "distance": 192,
  "runDays": "Mon,Wed,Fri,Sat",
  "stations": [
    { "stationName": "Mumbai CSMT", "stopNumber": 1, "distanceFromSource": 0,
      "arrivalTime": "06:00:00", "departureTime": "06:00:00" },
    { "stationName": "Lonavala", "stopNumber": 2, "distanceFromSource": 128,
      "arrivalTime": "08:00:00", "departureTime": "08:05:00" },
    { "stationName": "Pune", "stopNumber": 3, "distanceFromSource": 192,
      "arrivalTime": "10:00:00", "departureTime": "10:00:00" }
  ],
  "classes": [
    { "classCode": "2A", "seatCapacity": 10 },
    { "classCode": "3A", "seatCapacity": 60 }
  ]
}
```

- Expect **201** `{ "message": "Train added", "trainId": 1 }`. Copy `trainId`.
- Database: `Train`, three `Station`, two `TrainClass` rows. No `Availability` yet.
- Explain: "Stations and classes can be created with the train. Stop 1 must equal the source, and
  distances must increase."

### Step 5 — Add the fare (5002 Swagger, Admin token)

- `POST /api/fares`, body:

```json
{ "trainId": 1, "class": "2A", "baseFare": 1.5, "classMultiplier": 2.0 }
```

- Expect **201** `{ "message": "Fare added", "fareId": 1 }`.
- Database: one `Fare` row.
- Explain: "Fare per km times class multiplier; the quote multiplies by the segment distance."

### Step 6 — Search as a Passenger (5002 Swagger, no token needed)

- `GET /api/trains/search` parameters: `from = Kalyan` would be unknown in this dataset, so use
  `from = Mumbai CSMT`, `to = Pune`, `date = 2026-12-05`.
- Expect **200**:

```json
{
  "trains": [
    {
      "trainId": 1, "trainNo": "12951", "name": "Demo Rajdhani",
      "source": "Mumbai CSMT", "destination": "Pune",
      "seats": [
        { "class": "2A", "seatsAvailable": 10 },
        { "class": "3A", "seatsAvailable": 60 }
      ]
    }
  ]
}
```

- Explain: "Search filters by run day and returns the capacity when no date row exists yet."

### Step 7 — Fare quote (5002 Swagger, Passenger token)

- `POST /api/fares/quote`, body:

```json
{ "trainId": 1, "class": "2A", "fromStation": "Mumbai CSMT", "toStation": "Pune" }
```

- Expect **200**:

```json
{ "trainId": 1, "class": "2A", "distance": 192, "farePerPassenger": 576.00 }
```

- Explain: "192 km × 1.5 × 2.0 = 576.00 per passenger."

### Step 8 — Check seats (5002 Swagger, no token)

- `POST /api/seats/check`, body:

```json
{ "trainId": 1, "class": "2A", "journeyDate": "2026-12-05", "seatCount": 2 }
```

- Expect **200** `{ "trainId": 1, "class": "2A", "journeyDate": "2026-12-05", "totalSeats": 10,
  "seatsAvailable": 10 }`.
- Database: creates the first `Availability` row with total 10, available 10.
- Explain: "Availability is created lazily from class capacity; the check itself does not reduce."

### Step 9 — Book two passengers (5003 Swagger, Passenger token)

- `POST /api/tickets/book`, body:

```json
{
  "trainId": 1,
  "class": "2A",
  "fromStation": "Mumbai CSMT",
  "toStation": "Pune",
  "journeyDate": "2026-12-05",
  "passengers": [
    { "name": "Demo Passenger", "age": 30 },
    { "name": "Second Passenger", "age": 28 }
  ]
}
```

- Expect **201**:

```json
{
  "message": "Ticket booked, payment pending",
  "pnr": "PNR...15 digits...",
  "amount": 1152.00,
  "status": "PendingPayment",
  "paymentId": 1,
  "seats": ["S1", "S2"]
}
```

- Copy `pnr` and `paymentId`. Never assume the numeric ID; read it from the response.
- Database: 2A availability 10 → 8; one Booking; two BookingPassenger rows; one Pending Payment.
- Explain: "ReservationService quoted 576, reduced two seats, assigned S1 and S2, saved the booking,
  then asked PaymentService to create a pending payment. Email failure cannot break this flow."

### Step 10 — View the ticket and history (5003 Swagger)

- `GET /api/tickets/{pnr}` with the PNR (no token) → **200** with booking details and passengers.
- Explain: "PNR read is intentionally public in this POC; that is a documented limitation."
- `GET /api/tickets/mine` with the Passenger token → **200** `{ "tickets": [ ... ] }` containing the
  booking.
- Database: reads only.

### Step 11 — Check payment and confirm (5004 Swagger, Passenger token)

- `GET /api/payments/{paymentId}` → **200** with `status = "Pending"`.
- `POST /api/payments/confirm` body:

```json
{ "paymentId": 1, "isSuccess": true, "transactionRef": "TXN20261205001" }
```

- Expect **200** `{ "message": "Payment successful", "paymentId": 1, "status": "Success",
  "bookingStatus": "Confirmed" }`.
- Database: Payment `Success`; Booking `Confirmed`; availability already reduced.
- Explain: "PaymentService saves the payment, then calls the internal Reservation callback with the
  passenger token and X-Service-Key. ReservationService marks the booking Confirmed and sends the
  email best-effort."

### Step 12 — Verify confirmation (5003 and 5004 Swagger)

- `GET /api/tickets/mine` → the booking now shows `Confirmed`.
- `GET /api/payments/1` → `Success`.
- Explain: "The booking status and payment status agree after the callback."

### Step 13 — Cancel and verify refund/restore (5003 Swagger, Passenger token)

- `POST /api/tickets/cancel` body `{ "pnr": "<copied PNR>" }`.
- Expect **200** `{ "message": "Ticket cancelled and payment refunded", "pnr": "...", "status":
  "Cancelled" }`.
- Database: Booking `Cancelled`; Payment `Refunded`; Availability 8 → 10.
- Verify:
  - `GET /api/payments/1` → `Refunded`.
  - `POST /api/seats/check` for 2A on the date → `seatsAvailable = 10`.
- Explain: "For a Confirmed booking, cancellation refunds first, then restores seats strictly, then
  marks Cancelled. A retry is safe because a 409 'already refunded' is tolerated."

### Step 14 — Payment failure path (second booking)

- Create a second booking with the same body but a different passenger set (for example 3A, two new
  names). Copy its PNR and paymentId. Availability 3A drops by two.
- `POST /api/payments/confirm` with:

```json
{ "paymentId": 2, "isSuccess": false, "transactionRef": "TXN-FAILED-002" }
```

- Expect **200** with `status = "Failed"` and `bookingStatus = "PaymentFailed"`.
- Verify seats for 3A are restored to 60 and the booking shows `PaymentFailed`.
- `POST /api/tickets/cancel` with the second PNR → **200** `{ "status": "Cancelled" }`, message
  "Ticket cancelled"; no refund and no second restore.
- Explain: "A failed payment restores seats in the callback. Cancelling a PaymentFailed booking only
  changes its status, because the seats were already restored."

### Step 15 — Negative demonstration: authentication and authorization

| Test | Where | Expect | What to say |
|---|---|---|---|
| `POST /api/tickets/book` with Authorize cleared | 5003 | 401 | "No token; authentication fails before the controller." |
| Same with Admin token | 5003 | 403 | "Valid token, wrong role; authorization fails." |
| `POST /api/trains` with Passenger token | 5002 | 403 | "Admin-only write endpoint." |
| Register the same email again | 5001 | 400 "Email is already registered." | "Duplicate check and unique index." |
| Login with a wrong password | 5001 | 401 "Invalid email or password." | "Same message for unknown email and wrong password." |
| Search with a past date | 5002 | 400 "Journey date cannot be in the past." | "Service-level validation." |
| Search with `from = Pune`, `to = Mumbai CSMT` | 5002 | 400 "From station must come before To station." | "Stop order is validated." |
| Book a train on a day it does not run | 5003 | 400 "Train does not run on the selected date." | "Run-day filter uses the journey date." |
| Book 0 or 7 passengers | 5003 | 400 "A booking must have between 1 and 6 passengers." | "Passenger count rule." |
| Book with age 0 or 121 | 5003 | 400 "Passenger age must be between 1 and 120." | "Age rule mirrors the check constraint." |
| Confirm the same payment again | 5004 | 409 "Only pending payments can be confirmed." | "Status machine." |
| Cancel the same booking again | 5003 | 409 "Booking is already cancelled." | "Idempotency is not silent for cancel." |
| Register a second passenger and cancel the first passenger's PNR | 5003 | 404 "Booking not found." | "Ownership hides existence with 404." |
| `POST /api/payments/initiate` for an existing booking (as its owner) | 5004 | 409 "A payment already exists." | "One payment per booking; ownership is checked before the duplicate check." |

### Step 16 — Negative demonstration: callback without service key

Use `curl` or PowerShell `Invoke-RestMethod` with a Passenger token and **no** `X-Service-Key`:

```bash
curl -i -X POST http://localhost:5003/api/tickets/payment-update \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <passenger token>" \
  -d "{\"bookingId\":1,\"paymentStatus\":\"Success\",\"transactionRef\":\"HACK\"}"
```

Expect **401** `{ "message": "Service authentication is required." }`. Explain: "A normal passenger
token is not enough for the callback; the service key proves the caller is PaymentService." Do not
paste real tokens into shared screens; this is a local demo.

### Step 17 — Gateway demonstration

Swagger pages call service URLs directly. To prove the gateway, use one or two curl calls on port
5000:

```bash
# anonymous search through the gateway
curl "http://localhost:5000/gateway/train/search?from=Mumbai%20CSMT&to=Pune&date=2026-12-05"

# login through the gateway
curl -X POST http://localhost:5000/gateway/passenger/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"demo.passenger@example.com\",\"password\":\"Demo@12345\"}"
```

Expected: the same JSON as the direct service call. Explain: "YARP rewrote
`/gateway/train/...` to `/api/trains/...` and forwarded the request to 5002; the gateway does not
validate the token."

### Step 18 — Closing explanation

> The demonstration covered the complete lifecycle: identity, admin setup, search, quote, seats,
> booking for two passengers, payment success, ticket read, cancellation with refund and seat
> restoration, payment failure, and the main negative cases. The data changes were visible in the four
> databases, and the only externally visible entry point in production would be the gateway.

---

# SECTION H — Complete Validations

### How validation is implemented in this project

1. **Model binding**: JSON types must match DTO types. A string in an `int` field or malformed JSON
   is rejected by `[ApiController]` with a 400 `ProblemDetails` before the action.
2. **Manual business validation**: `if` checks in services throw `ApiException(status, message)`.
   This is the main mechanism.
3. **Database constraints**: check constraints, unique indexes, max lengths and required columns are
   the final guard.
4. **Authentication/authorization**: JWT validation, roles, ownership, service key.
5. **Data annotations**: **none are used** in the DTOs. Do not claim `[Required]` attributes exist.

### PassengerService validations

| Rule | Why | Where | Condition | Invalid example | Status / message |
|---|---|---|---|---|---|
| Name, email, password required | Avoid empty accounts | `AccountService.Register` `:28-34` | `IsNullOrWhiteSpace` | `{ "fullName": " " }` | 400 `Name, email and password are required.` |
| Name ≤ 100 chars | Matches column | `AccountService.cs:39-40` | `fullName.Length > 100` | 101-char name | 400 `Name cannot be longer than 100 characters.` |
| Email ≤ 100 and valid format | Matches column and prevents junk | `:41-42`, `SecurityHelper.IsValidEmail` `:59-70` | `MailAddress` parse + equality | `not-an-email` | 400 `Email is not valid.` |
| Password strength | Minimum account security | `:43-44`, `SecurityHelper.IsStrongPassword` `:72-81` | length ≥ 8, upper, lower, digit, special | `password` | 400 with the full strength message |
| Email unique | One account per email | `:46-47`; `DbUpdateException` `:64-67`; unique index `PassengerDbContext.cs:22` | repository query + DB index | existing email | 400 `Email is already registered.` |
| Role forced to Passenger | Prevent self-service Admin | `:50-58` | hard-coded assignment | adding a role field has no effect | — |
| Login fields required | Avoid pointless lookup | `AccountService.Login` `:74-75` | `IsNullOrWhiteSpace` | empty body | 400 `Email and password are required.` |
| Credentials check | Prevent login | `:77-79` | user null or hash mismatch | wrong password | 401 `Invalid email or password.` |

### TrainManagementService validations

| Rule | Why | Where | Condition | Invalid example | Status / message |
|---|---|---|---|---|---|
| Train required fields + max lengths | Valid record | `TrainService.Required` `:394-402`, `AddTrain` `:61-64` | trim empty or length > max | blank TrainNo | 400 `{field} is required.` / `cannot exceed ...` |
| Source ≠ Destination | Meaningful route | `ValidateTrainDetails` `:386-392` | case-insensitive equality | both `Pune` | 400 `Source and Destination must be different.` |
| Distance > 0 | Fare distance | same | `Distance <= 0` | `0` | 400 `Distance must be greater than zero.` |
| TrainNo unique | Identity of train | `AddTrain` `:73-74`; unique index `TrainDbContext.cs:29` | repo check + DB | duplicate 12951 | 409 `A train with this TrainNo already exists.` |
| RunDays required and valid | Search day filter | `NormalizeRunDays` `:404-420` | no tokens; token not in Mon..Sun | `Mon,Funday` | 400 `Invalid run day: Funday.` |
| Station name required ≤ 50 | Valid stop | `BasicValidateStation` `:479-489` | blank or > 50 | blank name | 400 |
| StopNumber > 0 | Ordering | same | `<= 0` | 0 | 400 |
| DistanceFromSource ≥ 0 | Valid distance | same | `< 0` | -5 | 400 |
| Stop numbers unique per train | One stop per position | batch `:446-448`, single `:498-499`; unique index | duplicate | two stop 2 | 409 `StopNumber must be unique per train.` |
| Stop 1 must be the source | Consistent route | batch `:450-453`, single `:501-503` | name mismatch | stop 1 = Lonavala | 400 `Station with StopNumber 1 must be the train source.` |
| Distances increase with stop | Fareable segment | batch `:455-460`, single `:505-511` | non-increasing | stop 3 distance 100 | 400 `Station distance must increase with StopNumber.` |
| First station must be stop 1 | Complete schedule | `:495-496` | first added stop ≠ 1 | first stop 2 | 400 `The first station must have StopNumber 1 (the source).` |
| Class code in allowed set | Supported classes | `NormalizeClassCode` `:429-435`; check constraint | not in seven codes | `EC` | 400 `Invalid class code: EC.` |
| Capacity > 0 | Positive inventory | `ValidateClass` `:472-477`; check constraint | `<= 0` | 0 | 400 `SeatCapacity must be greater than zero.` |
| Class unique per train | One capacity per class | `:191-192`, `ValidateClasses` `:463-470`; unique index | duplicate | two 2A | 409 `This class already exists for the train.` |
| Update train exists | Correct target | `UpdateTrain` `:95` | null | id 999 | 404 `Train not found.` |
| Update keeps stop-1 source | Consistency | `:106-108` | existing stop 1 name ≠ new source | rename source | 400 |
| Update TrainNo unique excluding self | No collision | `:103-104` | repo `TrainNoExists(trainNo, id)` | duplicate | 409 |
| Delete train exists | Correct target | `DeleteTrain` `:126` | null | id 999 | 404 |
| Delete blocked by bookings | Protect history | `:140-141` | `hasBookings` | booked train | 409 `Train has bookings and cannot be deleted.` |
| Delete fails safe if Reservation down | Do not orphan | `:134-138` | downstream failure | 5003 stopped | 500 |
| Station train exists / station exists | Correct target | `AddStation` `:148`, `UpdateStation` `:161-165` | null | wrong id | 404 |
| Search fields present/different | Valid query | `Search` `:200-203` | blank or equal | from = to | 400 |
| Search date not past | Sensible result | `:204-205` | `< today` | yesterday | 400 `Journey date cannot be in the past.` |
| Search stations known | Helpful error | `:209-217` | no train has the name | `Atlantis` | 404 `Station not found: Atlantis.` |
| Search stop order | Direction matters | `:223-231` | no train has from before to | reversed | 400 `From station must come before To station.` |
| Fare train/class exist | Valid fare target | `AddFare` `:271-275` | null | missing class | 404 |
| Fare values positive | No free/negative charge | `:276-279`; check constraints | `<= 0` | -1 | 400 |
| Fare unique per train/class | One rule | `:281-282`; unique index | duplicate | two 2A | 409 |
| Update fare excludes self | Allow same values | `:309-311` | duplicate with other id | — | 409 |
| Quote train/fare/stations/order | Correct price | `GetQuote` `:323-333` | missing or reversed | reversed | 404 or 400 |
| Seat train/class exist | Valid inventory | `ValidateSeatRequest` `:514-520` | null | wrong id | 404 |
| Seat date not past | Sensible | `:521-522` | `< today` | yesterday | 400 |
| Seat run day | Train operates | `:523-524` | `!RunsOn` | wrong weekday | 400 `Train does not run on the selected date.` |
| Seat count 1–6 | Matches booking rule | `:525-526` | outside range | 0 or 7 | 400 |
| Reduce enough seats | No oversell | `ReduceSeats` `:362-364`; `TryReduceSeats` `:101-113` | conditional UPDATE 0 rows | 11 of 10 | 409 `Not enough seats available.` |
| Restore not above total | Data integrity | `RestoreSeats` `:377-379`; `TryRestoreSeats` `:116-128` | conditional UPDATE 0 rows | restore beyond total | 409 `Seats cannot be restored beyond total seats.` |
| Restore existing row | Nothing to restore | `:374-375` | null | no row | 404 `Seat availability not found.` |

Not implemented at TrainManagementService: validation that station arrival/departure times are
ordered or plausible; validation that train departure/arrival datetimes match the stations; capacity
sum limits. These are known simplifications.

### ReservationService validations

| Rule | Why | Where | Condition | Invalid example | Status / message |
|---|---|---|---|---|---|
| User identity present | Booking needs an owner | `RequireUser` `:359-363` | `userId <= 0` | missing claim | 401 `User identity is missing.` |
| TrainId > 0 | Valid train | `ValidateBookRequest` `:367-368` | `<= 0` | 0 | 400 |
| Class/from/to required | Complete request | `:369-374` | blank | blank class | 400 |
| From ≠ To | Meaningful segment | `:375-376` | case-insensitive equal | same station | 400 |
| Journey date not past | Sensible | `:377-378` | `< UtcNow` date | yesterday | 400 |
| 1–6 passengers | Business rule | `:379-380` | count outside 1..6 | 0 or 7 | 400 |
| Passenger name required ≤ 100 | Ticket data | `:382-387` | blank or > 100 | blank | 400 |
| Age 1–120 | Ticket data | `:388-389`; DB check | outside | 0 | 400 |
| Train exists | Cross-service | `:64-66` | null from TrainManagement | bad id | 404 |
| Class exists on train | Cross-service | `:68-70` | no match | `GEN` not added | 400 |
| Stations exist on train | Cross-service | `:73-76` | no match | typo | 400 |
| Stop order | Direction | `:78-79` | from stop ≥ to stop | reversed | 400 |
| Run day | Train operates | `:81-82` | `!RunsOn` | wrong weekday | 400 |
| Quote success | Price required | `RequestQuoteAsync` `:419-438` | downstream failure | 5002 down | 500; 400/404 forwarded |
| Seats available | No oversell | `ReduceSeatsAsync` `:440-469` | downstream 409 | too many | 409 `Not enough seats available.` |
| Get ticket PNR non-empty | Valid lookup | `GetTicket` `:177-179` | blank | blank | 400 `PNR is required.` |
| Get ticket exists | Correct PNR | `:181-182` | null | unknown | 404 `Booking not found.` |
| Cancel PNR non-empty | Valid lookup | `CancelTicket` `:198-200` | blank | blank | 400 |
| Cancel booking exists | Correct PNR | `:202-203` | null | unknown | 404 |
| Cancel ownership | Privacy | `:205-207` | `booking.UserId != userId` | another user's PNR | 404 `Booking not found.` |
| Not already cancelled | Status rule | `:209-210` | Cancelled | cancel twice | 409 |
| Cancellable status | Status machine | switch `:215-233` | other status | — | 409 |
| Payment update BookingId valid | Callback contract | `UpdatePayment` `:254-255` | `<= 0` | 0 | 400 |
| Payment status Success/Failed only | Callback contract | `:257-261` | other string | `Pending` | 400 |
| Booking exists | Callback target | `:263-264` | null | bad id | 404 |
| Booking not cancelled | Status rule | `:266-267` | Cancelled | — | 409 |
| Success only from PendingPayment | Status machine | `:269-278` | other status | Confirmed then fail | 409 |
| Failure only from PendingPayment | Status machine | `:285-295` | other status | — | 409 |
| Idempotent duplicate success | Retry safety | `:271-272` | already Confirmed | repeat | 200 current status |
| Idempotent duplicate failure | Do not restore twice | `:287-289` | already PaymentFailed | repeat | 200 current status |
| Internal BookingId > 0 | Valid owner lookup | `GetBookingOwner` `:324-325` | `<= 0` | 0 | 400 |
| Internal booking exists | Correct target | `:327-328` | null | bad id | 404 |

Not implemented: PNR format validation beyond non-empty (a PNR must come from the generator, but the
read/cancel endpoints accept any non-empty string and then return 404); checking that passenger names
are unique; checking that the same physical passenger does not appear twice; preventing booking a
journey date beyond a booking window.

### PaymentService validations

| Rule | Why | Where | Condition | Invalid example | Status / message |
|---|---|---|---|---|---|
| BookingId > 0 | Valid target | `Initiate` `:37-38` | `<= 0` | 0 | 400 |
| Amount > 0 | No zero/negative payment | `:39-40`; DB check | `<= 0` | 0 | 400 |
| Ownership before duplicate | Do not leak existence | `:42-49` | owner mismatch | another user's booking | 404 before 409 |
| One payment per booking | Business rule | `:47-49`; unique index `PaymentDbContext.cs:30`; `DbUpdateException` `:58-66` | existing or race | second initiate | 409 |
| PaymentId > 0 | Valid target | `Confirm` `:78-79` | `<= 0` | 0 | 400 |
| Payment exists | Correct target | `:81-82` | null | 999 | 404 |
| Ownership | Privacy | `:84-85` | mismatch | another user | 404 |
| Only Pending can confirm | Status machine | `:87-88` | not Pending | confirm twice | 409 |
| TransactionRef ≤ 40 | Column limit | `NormalizeTransactionRef` `:202-210` | length > 40 | 41 chars | 400 |
| Callback failure reported | Do not fake booking update | `:95-111` | Reservation down | 5003 stopped | 500 with explicit message |
| Get payment exists/owned | Privacy | `:124-128` | null/mismatch | another user's id | 404 |
| Refund BookingId > 0 | Valid target | `Refund` `:142-143` | `<= 0` | 0 | 400 |
| Refund payment exists | Correct target | `:145-146` | null | bad id | 404 |
| Refund ownership | Privacy | `:148-149` | mismatch | another user | 404 |
| Not already refunded | Status machine | `:151-152` | Refunded | refund twice | 409 |
| Only Success can refund | Status machine | `:153-154` | Pending/Failed | refund pending | 409 |
| Caller has UserId | Identity | `GetCaller` `:167-178` | non-int claim | malformed token | 401 |

Not implemented: comparing `Amount` with the booking amount; validating transaction reference format
beyond length; updating the booking when the direct refund endpoint is used (known limitation);
preventing a refund for a booking already cancelled outside the cancel flow.

### Authentication, authorization and service-key checks

| Check | Where | Failure |
|---|---|---|
| Public (no token) | train list/get/search, seat **check**, get ticket by PNR, register, login, Swagger | — |
| Any authenticated user | fare quote, seat **reduce/restore**, payment initiate/get/refund, `/internal/*` | 401 |
| Admin role on train/fare writes | `[Authorize(Roles = "Admin")]` | 403 |
| Passenger role on book/mine/cancel/confirm | `[Authorize(Roles = "Passenger")]` | 403 |
| Service key on payment callback | `TicketsController.HasValidServiceKey` `:66-76` | 401 `{ message }` |
| Booking ownership on cancel | `TicketService.CancelTicket` `:205-207` | 404 |
| Booking ownership on payment operations | `PaymentService.EnsureOwnership` `:180-200` | 404 or 500 |

### Difference between validation types

- **Data annotation**: attributes on DTO properties. Not used.
- **Model-binding**: type/shape validation by ASP.NET Core. Used implicitly.
- **Manual business validation**: service `if` checks. Used heavily.
- **Database constraints**: check/unique/required. Used as the final guard.
- **Authentication/authorization**: identity and permission checks, separate from data validity.

### Negative-testing checklist for Swagger

- [ ] Register with an existing email → 400.
- [ ] Register with `not-an-email` → 400.
- [ ] Register with `password` (weak) → 400.
- [ ] Login with a wrong password → 401.
- [ ] Create a train with a duplicate TrainNo → 409.
- [ ] Create a train with source = destination → 400.
- [ ] Create a train with distance 0 → 400.
- [ ] Create a train with an invalid run day → 400.
- [ ] Add a station with a duplicate stop number → 409.
- [ ] Add a station with a decreasing distance → 400.
- [ ] Add a class with code `EC` → 400.
- [ ] Add the same class twice → 409.
- [ ] Add a fare with base fare 0 → 400.
- [ ] Add a duplicate fare → 409.
- [ ] Search with a past date → 400.
- [ ] Search with an unknown station → 404.
- [ ] Search with reversed stations → 400.
- [ ] Quote with reversed stations → 400.
- [ ] Check seats on a non-running day → 400.
- [ ] Reduce more seats than available → 409.
- [ ] Restore beyond total seats → 409.
- [ ] Book with 0 or 7 passengers → 400.
- [ ] Book with age 0 → 400.
- [ ] Book with a blank passenger name → 400.
- [ ] Book without a token → 401.
- [ ] Book with an Admin token → 403.
- [ ] Book a reversed segment → 400.
- [ ] Cancel someone else's PNR → 404.
- [ ] Cancel twice → 409.
- [ ] Confirm a payment twice → 409.
- [ ] Initiate a second payment for the same booking → 409.
- [ ] Refund a pending payment → 409.
- [ ] Refund twice → 409.
- [ ] Call the payment callback without a service key → 401.
- [ ] Call an Admin endpoint with a Passenger token → 403.
- [ ] Create a train with a Passenger token → 403.
- [ ] Delete a train that has bookings → 409.

---

# SECTION I — Testing

### I1. Testing concepts in simple words

- **Unit test**: tests one class in isolation. Dependencies (repositories, HTTP clients, email)
  are replaced by fakes (mocks). Fast, no database, no network.
- **Integration test**: tests several real components together, often through HTTP.
- **End-to-end test**: tests the whole running system. This project has none.
- **Test fixture**: a class holding related tests plus setup/cleanup code (`[TestFixture]`).
- **Arrange / Act / Assert (AAA)**: prepare inputs, call the method, check the result.
- **Mock**: a fake object that records calls and returns configured values (Moq).
- **Strict vs loose mock**: strict throws if an unconfigured call happens; loose returns defaults.

### I2. Tools actually used

| Tool | Version | Purpose | Where |
|---|---|---|---|
| NUnit | 3.14.0 | test framework (attributes, asserts) | every test file |
| NUnit3TestAdapter | 4.5.0 | runs NUnit in `dotnet test` / Test Explorer | `Railway.Tests.csproj` |
| Microsoft.NET.Test.Sdk | 17.8.0 | test host | csproj |
| Moq | 4.20.72 | mocks for repositories, clients, email | test files |
| Microsoft.AspNetCore.Mvc.Testing | 10.0.15 | in-memory gateway integration tests | `GatewayForwardingTests.cs` |
| coverlet.collector | 6.0.0 | optional code-coverage collector | csproj |

The suite does **not** use EF Core InMemory or a real SQL Server. Repository interfaces are mocked,
so tests never touch the databases.

### I3. Test project layout

```
Railway.Tests/
  TestConfig.cs                 # in-memory configuration with TEST-ONLY values
  ReservationTestBase.cs        # shared setup for Reservation tests (loose mocks)
  AccountServiceTests.cs        # PassengerService
  AdminSeederTests.cs           # PassengerService
  TrainServiceTests.cs          # TrainManagementService
  TrainControllerTests.cs       # TrainManagementService authorization attributes
  ReservationBookingTests.cs    # ReservationService booking
  ReservationCancelAndReadTests.cs
  ReservationPaymentCallbackTests.cs
  ReservationCallbackAuthTests.cs
  ReservationPaymentClientTests.cs
  PaymentServiceTests.cs        # PaymentService
  GatewayRouteConfigTests.cs    # gateway configuration file
  GatewayForwardingTests.cs     # gateway over in-memory HTTP
```

### I4. Test count per service (actual)

| Service | Fixtures | Cases |
|---|---|---|
| PassengerService | `AccountServiceTests` (6), `AdminSeederTests` (2) | **8** |
| TrainManagementService | `TrainServiceTests` (11), `TrainAuthorizationTests` (1) | **12** |
| ReservationService | `ReservationBookingTests` (4), `ReservationCancelTests` (3), `ReservationPaymentCallbackTests` (2), `ReservationCallbackAuthTests` (2), `ReservationPaymentClientTests` (1) | **12** |
| PaymentService | `PaymentServiceTests` | **11** |
| ApiGateway | `GatewayRouteConfigTests` (1), `GatewayForwardingTests` (2) | **3** |
| **Total** | **12 fixtures** | **46** |

Kind of test: **43 unit tests**, **1 configuration test** (gateway routes read from
`appsettings.json`), **2 in-process integration tests** (gateway + a stub destination server over
real HTTP on localhost). There are no live-database or cross-process tests.

### I5. Every test: scenario and expected result

#### AccountServiceTests (6)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `Register_WithValidData_CreatesPassengerWithHashedPassword` | valid sign-up, whitespace around name/email | user saved with trimmed values, role Passenger, hash+salt set, correct password verifies, wrong password does not |
| 2 | `Register_WithExistingEmail_ReturnsBadRequest` | email already in repository | `ApiException` 400, message contains "already registered", `Add` never called |
| 3 | `Register_WithInvalidData_ReturnsBadRequest` (`[TestCase]`) | invalid email `not-an-email` | 400, no insert |
| 4 | `Login_WithValidPassengerCredentials_ReturnsJwt` | correct password | JWT returned with Passenger role and user id |
| 5 | `Login_WithWrongPassword_ReturnsUnauthorized` | wrong password | 401 |
| 6 | `Login_WithSeededAdminCredentials_ReturnsAdminRoleClaim` | seeded Admin row | JWT contains `Role = Admin` |

The suite uses `MockBehavior.Strict` here, so an unexpected repository call fails the test.

#### AdminSeederTests (2)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `SeedAdmin_WhenNoAdminExists_CreatesHashedAdminRow` | empty DB, config has Admin:Password | one Admin row with hash+salt, password verifies |
| 2 | `SeedAdmin_WhenConfigurationIsMissing_DoesNotInsertAdmin` | no Admin:Password | no insert |

#### TrainServiceTests (11)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `AddTrain_WithValidData_TrimsAndNormalizesAndSaves` | valid train | values trimmed, run days normalized, saved |
| 2 | `AddTrain_WithDuplicateTrainNo_Returns409` | existing TrainNo | 409, no save |
| 3 | `DeleteTrain_WhenBookingsExist_Returns409AndKeepsTrain` | reservation reports bookings | 409, no delete |
| 4 | `AddStation_WithValidData_SavesStation` | valid station | saved |
| 5 | `AddClass_WithValidData_NormalizesAndSaves` | class `2a` | normalized to `2A`, saved |
| 6 | `AddFare_WithValidData_SavesFare` | valid fare | saved |
| 7 | `GetQuote_ForLlDExample_Returns414` | 138 km, base 1.5 × multiplier 2.0 | 414.00 |
| 8 | `Search_OnRunningDate_ReturnsTrainWithSeats` | running day, no availability row | train returned, seats default to capacity 10 |
| 9 | `Search_WhenTrainDoesNotRunOnDate_ReturnsNoTrains` | wrong weekday | empty list, no seat lookup |
| 10 | `ReduceSeats_WithInsufficientSeats_Returns409` | 1 seat left, request 2 | 409 "Not enough seats" |
| 11 | `SeatRequest_ForPastDate_Returns400` | yesterday | 400 |

#### TrainAuthorizationTests (1)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `TrainManagementActions_RequireAdminRole` (`[TestCase]`) | reflection on the AddTrain action | an `AuthorizeAttribute` with `Roles = "Admin"` is present |

#### ReservationBookingTests (4)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `BookTicket_WithValidData_ReturnsPendingBooking` | 2 passengers, 3A, 414 each | message, PNR matches `^PNR\d{15}$`, amount 828, status PendingPayment, payment id 7, seats S1/S2, saved entity correct, reduce once, initiate once, email once, no restore |
| 2 | `BookTicket_WithPastDate_Returns400` | yesterday | 400 before any downstream call |
| 3 | `BookTicket_WhenNotEnoughSeats_Returns409AndDoesNotCreateBooking` | train service returns 409 | 409, no booking, no payment, no restore |
| 4 | `BookTicket_WhenPaymentInitiationFails_MarksPaymentFailedAndRestoresSeats` | payment service down | 500 mentioning PaymentFailed and released seats, booking saved as PaymentFailed, seats restored once, no email |

#### ReservationCancelTests (3)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `CancelTicket_Confirmed_RefundsRestoresAndCancels` | Confirmed booking | refund called, seats restored, status Cancelled |
| 2 | `CancelTicket_PaymentFailed_CancelsWithoutRestoreOrRefund` | PaymentFailed booking | cancelled only; no refund, no restore |
| 3 | `CancelTicket_ForAnotherPassenger_Returns404` | different user id | 404, no changes |

#### ReservationPaymentCallbackTests (2)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `UpdatePayment_Success_ConfirmsBooking` | Success from PendingPayment | Confirmed, saved |
| 2 | `UpdatePayment_Failure_MarksPaymentFailedAndRestoresSeatsOnce` | Failed from PendingPayment | PaymentFailed, seats restored exactly once |

#### ReservationCallbackAuthTests (2)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `UpdatePayment_FromAuthenticatedPassengerWithoutServiceKey_Returns401` | valid JWT claims, no `X-Service-Key` | 401, service never called |
| 2 | `UpdatePayment_WithValidServiceKey_DelegatesToTicketService` | correct key | 200 with response, service called once |

#### ReservationPaymentClientTests (1)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `SendPaymentUpdate_IncludesServiceKeyAndForwardsPassengerAuthorization` | capturing HTTP handler | request carries `X-Service-Key` and the passenger `Authorization` header |

#### PaymentServiceTests (11)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `Initiate_WithValidData_CreatesPendingPayment` | valid request | Pending payment saved |
| 2 | `Initiate_WithNonPositiveAmount_Returns400` | amount 0 | 400 |
| 3 | `Initiate_WhenPaymentAlreadyExists_Returns409` | duplicate booking | 409 |
| 4 | `Initiate_ForAnotherPassenger_Returns404BeforeDuplicateCheck` | non-owner + duplicate | 404 (not 409), no existence leak |
| 5 | `Confirm_Success_UpdatesPaymentAndCallsReservationService` | Pending payment | Success saved, callback with Success |
| 6 | `Confirm_Failure_UpdatesPaymentToFailedAndBookingToPaymentFailed` | Pending payment, failure | Failed saved, callback Failed |
| 7 | `Confirm_WhenPaymentIsNotPending_Returns409` | already Success | 409 |
| 8 | `Confirm_ForAnotherPassenger_Returns404AndDoesNotUpdate` | non-owner | 404, no update |
| 9 | `Refund_ForSuccessfulPayment_MarksRefunded` | Success payment | Refunded |
| 10 | `Refund_ForAnotherPassenger_Returns404AndDoesNotUpdate` | non-owner | 404 |
| 11 | `Refund_WhenAlreadyRefunded_Returns409` | refund twice | 409 |

#### GatewayRouteConfigTests (1)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `Gateway_DefinesExactlySixRoutes` | reads ApiGateway `appsettings.json` | route keys exactly passenger, train, fare, seats, reservation, payment |

#### GatewayForwardingTests (2)

| # | Test | Scenario | Expected |
|---|---|---|---|
| 1 | `Gateway_ForwardsAuthorizationHeaderUnchanged` | GET through gateway to a stub server | destination receives the same `Authorization` header |
| 2 | `InternalEndpoints_AreNotExposedThroughTheGateway` (`[TestCase]`) | `/internal/...` via gateway | 404 and the stub destination is never hit |

The fixture is `[NonParallelizable]` and starts a real Kestrel stub on a free localhost port,
then launches the gateway with `WebApplicationFactory<ApiGatewayTestEntryPoint>`.

### I6. Representative tests line by line

#### Example 1 — `AccountServiceTests.Register_WithValidData_CreatesPassengerWithHashedPassword`

File `Railway.Tests/AccountServiceTests.cs`, lines 28–60.

```csharp
[Test]
public async Task Register_WithValidData_CreatesPassengerWithHashedPassword()
{
    Passenger? saved = null;
    _repo.Setup(r => r.GetByEmail("rohan@example.com")).ReturnsAsync((Passenger?)null);
    _repo.Setup(r => r.Add(It.IsAny<Passenger>()))
        .Callback<Passenger>(p =>
        {
            p.UserId = 2;
            saved = p;
        })
        .Returns(Task.CompletedTask);

    var result = await _service.Register(new SignUpRequest
    {
        FullName = "  Rohan Mehta  ",
        Email = "  rohan@example.com  ",
        Password = "Rohan@1234"
    });

    Assert.Multiple(() =>
    {
        Assert.That(result.UserId, Is.EqualTo(2));
        Assert.That(result.Role, Is.EqualTo("Passenger"));
        Assert.That(saved, Is.Not.Null);
        Assert.That(saved!.FullName, Is.EqualTo("Rohan Mehta"));
        Assert.That(saved.Email, Is.EqualTo("rohan@example.com"));
        Assert.That(saved.Role, Is.EqualTo("Passenger"));
        Assert.That(saved.PasswordHash, Is.Not.Empty);
        Assert.That(saved.PasswordSalt, Is.Not.Empty);
        Assert.That(_security.VerifyPassword("Rohan@1234", saved.PasswordHash, saved.PasswordSalt), Is.True);
        Assert.That(_security.VerifyPassword("Wrong@1234", saved.PasswordHash, saved.PasswordSalt), Is.False);
    });
}
```

Line by line:

- `[Test]` marks a runnable NUnit test.
- `async Task` test is awaited by NUnit.
- `saved` captures the entity the service passes to the repository.
- `Setup(...).ReturnsAsync((Passenger?)null)` makes the "email not taken" check pass.
- `Callback<Passenger>` runs when `Add` is called; it simulates the database identity by setting
  `UserId = 2`, and keeps a reference for assertions.
- `Returns(Task.CompletedTask)` matches the repository method's `Task` return type.
- `await _service.Register(...)` is the **Act** step; whitespace is intentional to prove trimming.
- `Assert.Multiple` collects all failures instead of stopping at the first.
- The two `VerifyPassword` calls prove the stored value is a real salted hash, not plain text.

#### Example 2 — `ReservationBookingTests.BookTicket_WithValidData_ReturnsPendingBooking`

File `Railway.Tests/ReservationBookingTests.cs`, lines 16–57 (abridged to the main steps).

```csharp
SetupSuccessfulBookingClients();
Booking? saved = null;
Repo.Setup(r => r.Add(It.IsAny<Booking>()))
    .Callback<Booking>(b => { b.BookingId = 10; saved = b; })
    .Returns(Task.CompletedTask);
var request = MakeBookRequest();

var result = await Service.BookTicket(request, 2);

Assert.That(result.Pnr, Does.Match(@"^PNR\d{15}$"));
Assert.That(result.Amount, Is.EqualTo(828.00m));
Assert.That(result.Status, Is.EqualTo(BookingStatuses.PendingPayment));
Assert.That(result.Seats, Is.EqualTo(new[] { "S1", "S2" }));
...
Train.Verify(c => c.ReduceSeats(..., Times.Once));
Payment.Verify(c => c.Initiate(10, 828.00m, PassengerToken), Times.Once);
Train.Verify(c => c.RestoreSeats(..., Times.Never));
```

- `SetupSuccessfulBookingClients()` configures train, fare, seats, repository, payment and email
  mocks so the happy path can run.
- `Callback` gives the saved booking an id, simulating an identity column.
- `BookTicket(request, 2)` is called with the user id — the controller would normally read it from
  JWT claims; here it is passed directly.
- `Does.Match` checks the PNR pattern.
- `Verify(..., Times.Once/Never)` proves the side-effect *order*: seats reduced exactly once,
  payment initiated exactly once, and **no** compensation restore on success.

This is the important teaching point: the test asserts workflow behaviour, not only the return value.

#### Example 3 — `ReservationCallbackAuthTests.UpdatePayment_FromAuthenticatedPassengerWithoutServiceKey_Returns401`

File `Railway.Tests/ReservationCallbackAuthTests.cs`, lines 27–42.

```csharp
var controller = CreateController(serviceKey: null);
controller.HttpContext.User = new ClaimsPrincipal(new ClaimsIdentity(new[]
{
    new Claim("UserId", "2"),
    new Claim("Role", "Passenger")
}, "Test"));
controller.Request.Headers.Authorization = "Bearer passenger-token";

var exception = Assert.ThrowsAsync<ApiException>(
    () => controller.UpdatePayment(new PaymentUpdate { BookingId = 10, PaymentStatus = "Success" }));

Assert.That(exception!.StatusCode, Is.EqualTo(401));
_tickets.Verify(s => s.UpdatePayment(It.IsAny<PaymentUpdate>()), Times.Never);
```

- `CreateController(null)` builds the real `TicketsController` with an in-memory configuration.
- The fake `ClaimsPrincipal` simulates an authenticated passenger; crucially there is **no**
  `X-Service-Key` header.
- `Assert.ThrowsAsync<ApiException>` captures the rejection.
- `Times.Never` proves the business service was never reached — authentication failed at the
  controller guard, not later.

What this test does **not** prove: that ASP.NET Core's JWT middleware accepts a real token. It calls
the controller method directly, so `[Authorize]` is bypassed. The JWT itself is not validated here.

### I7. Run the suite

```bash
dotnet test Railway.Tests/Railway.Tests.csproj
dotnet test Railway.Tests/Railway.Tests.csproj --filter "FullyQualifiedName~PaymentServiceTests"
dotnet test Railway.Tests/Railway.Tests.csproj --filter "Name=GetQuote_ForLlDExample_Returns414"
dotnet test Railway.Tests/Railway.Tests.csproj --logger "console;verbosity=normal"
```

You can also open the solution in Visual Studio or VS Code (C# Dev Kit / Test Explorer) and run
individual tests.

### I8. Actual result (verified)

Run on 2026-11-27:

```
Passed!  - Failed: 0, Passed: 46, Skipped: 0, Total: 46, Duration: 2 s
```

These are **mocked unit tests plus two in-process gateway tests**. They do not replace a live
end-to-end run against SQL Server and five running processes.

### I9. What the suite does not prove

- Real SQL Server behaviour: constraints, cascade deletes, unique-index races.
- Real JWT validation and `[Authorize]` role checks (controllers are called directly in most tests).
- Real HTTP between the four business services (only the gateway is exercised over HTTP, against a stub).
- SMTP delivery (email is mocked).
- Multi-process seat concurrency (`SeatAssignmentLock` is per process).
- Swagger UI or model binding.

### I10. Spoken answer

> "We have 46 automated tests in one NUnit project. Forty-three are mock-based unit tests for
> services and controllers, one reads the gateway configuration, and two start the gateway in
> memory and verify header forwarding and that internal endpoints are not exposed. All 46 pass in
> about two seconds. They are fast and deterministic because they never touch SQL Server, SMTP or
> the other services. We also ran the system live through Swagger to check the real workflow, but
> that live run is manual, not automated."

---

# SECTION J — OOP, C# Language Features, Async and Fibonacci

### J1. The four OOP pillars in this project

#### Class and object

A **class** is a blueprint; an **object** is one instance in memory.

- Class `Booking` (`ReservationService/Models/Booking.cs`) describes a ticket record.
- Object: `var booking = new Booking { ... }` in `TicketService.BookTicket`
  (`ReservationService/Services/TicketService.cs:142`) is one concrete booking being prepared.
- Class `Payment` (`PaymentService/Models/Payment.cs`); object created in `PaymentService.Initiate`.

#### Encapsulation

Encapsulation means hiding internal details and exposing only what callers need.

- `TicketService` keeps its dependencies in `private readonly` fields (`_repo`, `_trainClient`,
  `_paymentClient`, `_emailSender`, `_httpContextAccessor`, `_logger`). Callers cannot reach them.
- Validation lives in **private** methods (`ValidateBookRequest`, `RequireUser`,
  `RestoreSeatsStrictAsync`), so external code cannot call them out of order.
- `SecurityHelper.HashPassword` hides salt generation and PBKDF2 inside one method; `AccountService`
  only receives hash and salt strings.
- `SeatAssignmentLock` is a private static `SemaphoreSlim` — the outside world cannot release it.
- DTOs expose only request/response fields; entities are not returned raw.

Simple compilable example:

```csharp
public class BankAccount
{
    private decimal _balance;

    public decimal Balance => _balance;

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Amount must be positive.");
        _balance += amount;
    }
}

var account = new BankAccount();
account.Deposit(500);
Console.WriteLine(account.Balance); // 500
```

The field is private; the only way to change it is `Deposit`, which enforces the rule.

#### Abstraction

Abstraction exposes *what* something does, not *how*.

- `IPassengerRepo`, `IBookingRepo`, `IPaymentRepo` — data access contracts.
- `ITrainClient`, `IPaymentClient`, `IReservationClient` — inter-service contracts.
- `IEmailSender` — notification contract.
- `ITicketService` — business contract used by `TicketsController`.

`TicketService` depends on `ITrainClient`, not on `HttpClient`, URLs or JSON. Tests replace the
interface with a mock; production injects the typed client.

#### Inheritance

A class reuses another class.

- `ApiException : Exception` (`PassengerService/Helpers/ApiException.cs:4`) adds `StatusCode`.
- `DownstreamServiceException : Exception` in `ReservationService/Clients` carries service name and
  optional status.
- Every controller inherits `ControllerBase` (which gives `Ok`, `NotFound`, `Request`, `User`).
- Every DbContext inherits `DbContext` and **overrides** `OnModelCreating` — e.g.
  `ReservationDbContext.cs:51`, `PaymentDbContext.cs:36`, `TrainDbContext`, `PassengerDbContext`.
- In tests, `ReservationTestBase` is an abstract base for three fixtures; `GatewayFactory` derives
  from `WebApplicationFactory<ApiGatewayTestEntryPoint>`.

Inheritance is used only where a true "is-a" relation exists. Business services do **not** inherit
from each other; they implement interfaces instead.

#### Polymorphism

**Compile-time (overloading)**: same method name, different parameter lists, chosen by the compiler.
The project mostly uses optional parameters and DTO objects rather than overloads. Example:

```csharp
public static class Formatter
{
    public static string Describe(int age) => $"Age {age}";
    public static string Describe(string name) => $"Name {name}";
}
```

**Runtime (overriding / interface dispatch)**: the variable type is the interface, the object is a
concrete class, and the call is resolved at runtime.

```csharp
ITrainClient client = new TrainClient(httpClient);   // production
// ITrainClient client = mockTrainClient.Object;      // test
var train = await client.GetTrain(1, token);          // whichever implementation runs
```

Same call site, different behaviour. This is the mechanism that makes unit testing possible.

Real override example (`ReservationDbContext`):

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // table names, keys, indexes, check constraints, relationships
}
```

`DbContext.SaveChangesAsync` calls this override during model building.

#### Interface vs abstract class

| Aspect | Interface | Abstract class |
|---|---|---|
| Purpose | Contract only | Partial implementation + contract |
| State/fields | No instance fields | Can have fields |
| Multiple | A class can implement many | Only one base class |
| Used here | `ITicketService`, `IBookingRepo`, `ITrainClient`, `IEmailSender` | `ReservationTestBase` (tests only) |

Production code uses interfaces. `ReservationTestBase` is the only abstract class, and it exists only
to share test setup. No abstract class exists in production services — that is a deliberate,
consistent choice.

### J2. C# keywords and syntax actually used

| Keyword / syntax | Meaning | Real usage |
|---|---|---|
| `public` | visible everywhere | controllers, DTO properties |
| `private` | visible inside the class | `TicketService._repo`, helper methods |
| `protected` | visible to derived classes | `ReservationTestBase` members |
| `internal` | visible inside the assembly | `RepoLayout` in tests |
| `readonly` | assigned once | `private readonly IBookingRepo _repo;` |
| `const` | compile-time constant | `PassengerToken = "Bearer passenger-token"` in tests |
| `static` | belongs to the type | `SeatAssignmentLock`, `GeneratePnr`, `RepoLayout.Root` |
| `sealed` | cannot be inherited | `ApiGatewayTestEntryPoint`, `GatewayFactory`, `CapturingHandler` in tests |
| `virtual` | can be overridden | `ReservationTestBase.SetUp` |
| `override` | replaces a base member | `OnModelCreating` in every DbContext; `ConfigureWebHost` in `GatewayFactory` |
| `var` | inferred type | `var booking = new Booking {...}` |
| `new` | create object | everywhere |
| `this` | current object | not needed; fields are referenced directly |
| `base` | base-class member | rarely needed; `ControllerBase` members used directly |
| `get; set;` | property accessors | all models and DTOs |
| `string?` / `Passenger?` | nullable reference/value | optional email claim, nullable lookups |
| `??` | null-coalescing | `RunDays ?? string.Empty` |
| `?.` | null-conditional | `HttpContext?.User` |
| lambda `x => ...` | inline function | LINQ, Moq `Setup` |
| generics `<T>` | type parameter | `List<BookingPassenger>`, `Task<T>`, `Mock<T>` |
| tuple `(a, b)` | lightweight group | `foreach (var (cluster, destinationName) in ...)` in gateway test |
| object initializer `{ }` | set properties at creation | `new Booking { UserId = userId, ... }` |
| LINQ | query collections | `.Select`, `.Any`, `.FirstOrDefault`, `.OrderBy` |

Why `readonly` is used: injected dependencies must not be replaced after construction. It makes the
class easier to reason about and prevents accidental reassignment.

Why `static` is used sparingly: `SeatAssignmentLock` must be shared by every request in the process,
so a per-instance field would defeat the lock. `GeneratePnr` is stateless, so static is safe.

### J3. async and await

#### The idea

- A `Task` represents work that finishes later.
- `async` lets a method use `await` and return a `Task` / `Task<T>`.
- `await` pauses the method and gives the thread back to the server while waiting. It does **not**
  start a new thread.
- `Task<T>` carries a result; `Task` carries only completion.
- Exceptions inside an awaited task are re-thrown at the `await`, so `try/catch` works normally.

#### Why this project is async

- **Database**: `SaveChangesAsync`, `FirstOrDefaultAsync`, `ToListAsync`, `ExecuteUpdateAsync` release
  the thread while SQL Server works.
- **HTTP**: `HttpClient.SendAsync` / `GetFromJsonAsync` release the thread while another service
  responds.
- Under load, fewer threads are blocked, so the same server handles more requests.

#### Where it appears

| Code | File / line | What is awaited |
|---|---|---|
| `Task<BookingResultDto> BookTicket(...)` | `TicketService.cs:54` | repository, train client, payment client, email |
| `await _repo.Add(booking);` | `TicketService.cs:149` | EF Core insert |
| `await _trainClient.ReduceSeats(...)` | `TicketService.cs:91` | HTTP |
| `await _paymentClient.Initiate(...)` | `TicketService.cs:139` | HTTP |
| `await _repo.SaveChangesAsync()` | `TrainRepo.cs` / other repos | EF Core |
| `Task<PaymentResponse> Initiate(...)` | `PaymentService.cs:35` | repository + HTTP callback |
| `await _reservationClient.SendPaymentUpdate(...)` | `PaymentService.cs:95` | HTTP |

No `Task.Run`, no `Thread`, no `Parallel.ForEach`, and no explicit `CancellationToken` are used.
Background work is not fired and forgotten: every call is awaited so failures are observed.

#### Async C# vs synchronous REST

These are different layers and often confused:

- **Async C#**: the server does not block a thread while waiting. The HTTP response still waits for
  the work to finish. The client sees one normal request/response.
- **Synchronous REST**: the client sends a request and waits for the final response, as opposed to
  asynchronous messaging (queues, webhooks, `202 Accepted` + polling).
- This project uses **async C#** and **synchronous REST**. There are no message queues. A call from
  Reservation to Payment is a normal awaited HTTP request.

#### Spoken answer

> "We use async all the way down because every request touches SQL Server and often another service.
> Awaiting frees the thread while the database or HTTP call is in flight, which improves scalability.
> It is still a synchronous REST call from the caller's point of view — the client waits for the
> response. We avoid blocking calls like `.Result` because they can deadlock and waste threads."

### J4. Fibonacci practice task (standalone)

This is **not part of the project**. It is a common warm-up question.

The sequence: `0, 1, 1, 2, 3, 5, 8, 13, ...` — each number is the sum of the two before it.

#### Version with a `for` loop

```csharp
public static long FibonacciWithFor(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    if (n == 0) return 0;
    if (n == 1) return 1;

    long previous = 0;
    long current = 1;

    for (int i = 2; i <= n; i++)
    {
        long next = previous + current;
        previous = current;
        current = next;
    }

    return current;
}
```

Line by line:

1. `n` is the position; negative input is invalid.
2. Positions 0 and 1 are defined directly as 0 and 1.
3. `previous` holds F(i−2), `current` holds F(i−1).
4. Loop starts at position 2 because the first two are known.
5. `next` is the new Fibonacci number.
6. Shift the window forward.
7. After the loop, `current` is F(n).

Output: `FibonacciWithFor(0)` → 0, `(1)` → 1, `(2)` → 1, `(3)` → 2, `(7)` → 13.

Dry run for `n = 5`:

| i | previous | current | next |
|---|---|---|---|
| start | 0 | 1 | — |
| 2 | 0 | 1 | 1 |
| 3 | 1 | 1 | 2 |
| 4 | 1 | 2 | 3 |
| 5 | 2 | 3 | 5 |

Result 5. Correct.

Complexity: **O(n) time**, **O(1) extra space**.

#### Version with a `while` loop

```csharp
public static long FibonacciWithWhile(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));

    long previous = 0;
    long current = 1;
    int i = 0;

    while (i < n)
    {
        long next = previous + current;
        previous = current;
        current = next;
        i++;
    }

    return previous;
}
```

Here the loop runs `n` times; `previous` ends as F(n). Same O(n) time and O(1) space.

Follow-up questions you may hear:

- Why not recursion? Naive recursion is O(2^n) and can overflow the stack.
- What about large `n`? `long` overflows around F(92); use `BigInteger`.
- What is the space cost? Constant with the loop; linear with memoisation.

---

# SECTION K — API and Web Concepts, HTTP, REST, CORS

### K1. Core ideas

- **API**: a defined way for software to talk to software.
- **Web API**: an HTTP-based API. Clients send HTTP requests; the server sends HTTP responses.
- **REST**: a style where URLs identify **resources** and HTTP **methods** express the action.
  Responses are usually JSON and calls are stateless: each request carries its own token.
- **Endpoint**: one method + URL pattern, e.g. `POST /api/tickets/book`.
- **Resource**: a thing, e.g. a booking, a payment, a train.

### K2. Parts of an HTTP request

| Part | Meaning | Project example |
|---|---|---|
| Method | action | `POST` |
| URL / path | resource | `/api/tickets/book` |
| Route parameter | value inside the path | `/api/trains/5` → `id = 5`; `/api/tickets/PNR...` → `pnr` |
| Query string | optional filters | `/api/trains/search?from=Pune&to=Mumbai&date=2026-12-05` |
| Headers | metadata | `Authorization: Bearer <token>`, `Content-Type: application/json`, `X-Service-Key` |
| Body | data payload | booking JSON |

The response has a **status code**, **headers** and an optional **body**.

### K3. JSON and serialization

- **JSON** is a text format of objects, arrays, strings, numbers, booleans and null.
- **Serialization** converts a C# object to JSON (response). **Deserialization** does the reverse
  (request body, or an inter-service response).
- ASP.NET Core uses `System.Text.Json` by default and writes **camelCase** property names, so
  `BookingId` becomes `bookingId`.
- The typed HttpClient path in Reservation/Payment uses the same web defaults, so DTOs round-trip
  consistently between services.
- Enums are not used in JSON contracts; statuses are **strings** such as `PendingPayment`,
  `Confirmed`, `Cancelled`, `PaymentFailed`. This keeps the contract readable and stable.
- Dates: `JourneyDate` is a `DateOnly` and arrives as `"2026-12-05"`; timestamps are `DateTime` in
  UTC. Clients must send the right format or model binding returns 400.

### K4. Controller concepts

- **`ControllerBase`**: base class for APIs. Provides `Ok()`, `Created()`, `NoContent()`,
  `BadRequest()`, `NotFound()`, `User`, `Request`, `Response`. No views.
- **`[ApiController]`**: enables automatic 400 for model-binding errors, required body inference and
  automatic problem-details formatting.
- **`[Route("api/[controller]")]`**: builds the route from the controller name.
- **`IActionResult`**: a controller return type that can be 200, 201, 204, 4xx, etc.
  `ActionResult<T>` carries a typed body plus the status.
- **Model binding**: ASP.NET Core fills action parameters from the route, query string, headers or
  JSON body according to parameter type and attributes (`[FromBody]`, `[FromQuery]`,
  `[FromRoute]`). A type mismatch fails binding → automatic 400.
- **Action**: the public method that handles one endpoint.

Project mapping:

| Concept | Example |
|---|---|
| `[ApiController]` | every controller, e.g. `TicketsController.cs:14` |
| Route | `[Route("api/tickets")]`, `[HttpPost("book")]` |
| Route parameter | `GetTicket(string pnr)` |
| Query parameters | `TrainService.Search(from, to, date)` |
| `[FromBody]` | `BookTicket([FromBody] BookRequest request)` |
| `[Authorize]` | class or action level |
| `ActionResult<T>` | `Task<ActionResult<BookingResultDto>>` |

### K5. HTTP methods used

| Method | Meaning | Used here | Idempotent? |
|---|---|---|---|
| GET | read, no change | search trains, get train, quote is POST, get ticket, get payment, internal checks | Yes |
| POST | create or trigger | register, login, book, cancel, confirm, refund, initiate, add train/station/class/fare, seat check/reduce/restore, payment callback | Not by default |
| PUT | full update at a known URL | update train, update station, update fare | Yes (same body twice = same state) |
| DELETE | remove | delete train | Yes in effect, but the second call returns 404 |
| PATCH | partial update | **not used anywhere** | — |

**PUT vs PATCH**: PUT replaces the resource with the body you send; PATCH changes only the fields
present. This project uses PUT with full DTOs for train, station and fare updates, and does not
implement PATCH.

**Idempotency in practice**:

- `PUT /api/trains/5` twice with the same body: same final state.
- `DELETE /api/trains/5` twice: first 204, second 404. The state is the same (deleted), but the
  response differs.
- `POST /api/tickets/cancel` twice: second returns 409 — deliberately **not** idempotent.
- `POST /api/tickets/payment-update`: **designed to be idempotent** — repeating `Success` on a
  Confirmed booking or `Failed` on a PaymentFailed booking returns 200 without side effects.
- `POST /api/payments/initiate` twice: second returns 409 because one payment per booking is allowed.
- Seat reduce/restore: not idempotent; each call changes the count, so retries must be deliberate.

### K6. Status codes actually returned

| Code | Meaning | Where in this project |
|---|---|---|
| 200 OK | success with body | login, search, quote, seat check/reduce/restore, get ticket, `mine`, cancel, payment callback, confirm, refund, get payment, PUT updates, internal checks |
| 201 Created | new resource | register, book, initiate payment, add train, add station, add class, add fare |
| 204 No Content | success, no body | DELETE train |
| 400 Bad Request | invalid input | validation failures, wrong payment status value, callback booking id ≤ 0 |
| 401 Unauthorized | no/invalid token, bad service key | missing token, expired/modified token, callback without key |
| 403 Forbidden | valid token, wrong role | Passenger calling an Admin endpoint, Admin calling book |
| 404 Not Found | resource missing or hidden | unknown train/booking/payment, another user's booking (privacy) |
| 409 Conflict | state/business conflict | duplicate email, duplicate train/class/fare, insufficient seats, already cancelled, duplicate payment, refund twice |
| 500 Internal Server Error | unexpected failure or downstream failure | DB failure, downstream service down, payment saved but booking not updated |

Codes **not** used: 202 Accepted, 206, 301/302, 304, 405, 415, 429, 503 from the services themselves.
YARP can return **502** when a destination is unreachable; that is produced by the gateway, not by
the four services.

### K7. CORS

**CORS (Cross-Origin Resource Sharing)** is a browser rule: JavaScript loaded from one origin
(scheme + host + port) may not read responses from a different origin unless the server explicitly
allows it with `Access-Control-Allow-*` headers. Non-browser clients (curl, Postman, server-to-server
`HttpClient`) are not restricted by CORS.

**Current state: CORS is not implemented.** There is no `AddCors` or `UseCors` anywhere in the five
projects.

Why that is acceptable here:

- Swagger UI is served by the **same** service it calls, so it is same-origin; CORS is irrelevant.
- The gateway is called by curl/Postman or by server-to-server code; CORS is irrelevant.
- The project has no browser frontend running on a different port.

If a separate browser frontend were added later (for example, a React app on `http://localhost:3000`
calling the gateway on `http://localhost:5000`), CORS would become necessary: the API would need a
named policy allowing that origin, the methods and the `Authorization`/`Content-Type` headers, plus
`app.UseCors(...)` in the pipeline. That is a **future enhancement**, not a current bug in this
setup. Do not claim CORS challenges were solved — no CORS problem exists yet.

### K8. Spoken answer

> "The system is a set of REST-style JSON APIs. Each service exposes controllers with attribute
> routing. GET reads, POST creates or triggers a workflow, PUT updates, DELETE removes the train,
> and we do not use PATCH. Model binding fills parameters from the route, query or body, and
> `[ApiController]` turns malformed requests into 400 problem-details responses automatically.
> Status codes are meaningful: 201 for creation, 204 for delete, 401 versus 403 for authentication
> versus role, 404 also used to hide other users' bookings, and 409 for business conflicts.
> CORS is not configured because there is no separate browser frontend; Swagger is same-origin. If
> we added one, we would add a named CORS policy."

---

# SECTION L — Important Code Snippets (with 10-point explanations)

Each snippet lists: (1) file, (2) class/method, (3) line, (4) code, (5) line explanation,
(6) C# concept, (7) why, (8) effect if removed, (9) likely question, (10) spoken answer.

### L1. JWT validation in PassengerService

- **File / class / line**: `PassengerService/Program.cs`, top-level statement, 35–52.

```csharp
var jwtKey = builder.Configuration["Jwt:Key"] ?? throw new InvalidOperationException("Jwt:Key is missing.");
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.RequireHttpsMetadata = false;
        options.MapInboundClaims = false;
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateIssuerSigningKey = true,
            ValidateLifetime = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwtKey)),
            RoleClaimType = "Role"
        };
    });
```

- **Line explanation**: reads the key or fails; registers the JWT bearer handler; disables HTTPS
  metadata (local HTTP); keeps claim names unchanged; validates issuer, audience, signature and
  lifetime; tells the role system to read the custom `Role` claim.
- **C# concept**: builder pattern (`AddAuthentication().AddJwtBearer()`), lambda configuration,
  null-coalescing throw.
- **Why**: every protected endpoint must trust the same token rules.
- **If removed**: `[Authorize]` has no scheme and protected calls fail with 500 or 401.
- **Likely question**: "Where is the token checked?" — here, by the JwtBearer middleware.
- **Spoken answer**: "We register JWT bearer authentication with issuer, audience, signature and
  lifetime checks, and we map roles from our custom `Role` claim."

### L2. Passenger pipeline, migration and seeding

- **File / class / line**: `PassengerService/Program.cs`, top-level, 62–75.

```csharp
app.UseMiddleware<ExceptionMiddleware>();
app.UseSwagger();
app.UseSwaggerUI();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

if (!app.Environment.IsEnvironment("Testing"))
{
    using var scope = app.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<PassengerDbContext>();
    db.Database.Migrate();
    await scope.ServiceProvider.GetRequiredService<AdminSeeder>().SeedAdmin();
}
```

- **Line explanation**: exception handling wraps everything after it; Swagger only in this service;
  authentication before authorization; controllers mapped; in non-Testing environments, migrate the
  DB and seed the Admin inside a scope.
- **C# concept**: middleware ordering, `using` scope disposal, environment check.
- **Why**: correct order means exceptions from auth also return JSON, and the DB is ready at startup.
- **If removed/moved**: exception middleware after auth would miss auth errors; skipping migration
  would fail on a fresh DB.
- **Likely question**: "Why check Testing?" — tests must not connect to SQL Server.
- **Spoken answer**: "The pipeline puts the error middleware first, then Swagger, authentication and
  authorization, and startup migrates and seeds only outside the Testing environment."

### L3. Fail-fast service-key check

- **File / class / line**: `ReservationService/Program.cs`, top-level, 36–40 (Payment mirrors at 37–41).

```csharp
var jwtKey = builder.Configuration["Jwt:Key"] ?? throw new InvalidOperationException("Jwt:Key is missing.");
var internalServiceKey = builder.Configuration["InternalAuth:ServiceKey"];
if (string.IsNullOrWhiteSpace(internalServiceKey))
    throw new InvalidOperationException(
        "InternalAuth:ServiceKey is missing. Set it with dotnet user-secrets or an InternalAuth__ServiceKey environment variable.");
```

- **Line explanation**: requires a JWT key; requires a non-empty internal service key before the app
  starts.
- **C# concept**: configuration lookup, `string.IsNullOrWhiteSpace`, throwing during startup.
- **Why**: a missing callback key would silently make the payment callback unauthenticated or broken.
- **If removed**: the app starts with an empty key, and every callback would return 401 (fail closed)
  or, worse, an accidentally empty header would be accepted if the comparison were written poorly.
- **Likely question**: "How do you prevent a missing secret?" — startup validation.
- **Spoken answer**: "Reservation and Payment refuse to start if the internal service key is missing,
  so a misconfiguration is caught immediately, not at the first payment."

### L4. Typed HttpClients for inter-service calls

- **File / class / line**: `ReservationService/Program.cs`, top-level, 67–81.

```csharp
var trainServiceUrl = builder.Configuration["ServiceUrls:TrainManagementService"]
    ?? throw new InvalidOperationException("ServiceUrls:TrainManagementService is missing.");
builder.Services.AddHttpClient<ITrainClient, TrainClient>(client =>
{
    client.BaseAddress = new Uri(trainServiceUrl.TrimEnd('/') + "/");
    client.Timeout = TimeSpan.FromSeconds(10);
});

var paymentServiceUrl = builder.Configuration["ServiceUrls:PaymentService"]
    ?? throw new InvalidOperationException("ServiceUrls:PaymentService is missing.");
builder.Services.AddHttpClient<IPaymentClient, PaymentClient>(client =>
{
    client.BaseAddress = new Uri(paymentServiceUrl.TrimEnd('/') + "/");
    client.Timeout = TimeSpan.FromSeconds(10);
});
```

- **Line explanation**: reads each base URL; registers a typed client with a trailing-slash base
  address and a 10-second timeout.
- **C# concept**: generic method, DI factory with a configuration lambda.
- **Why**: centralises base URL and timeout and gets a correctly managed `HttpClient` handler.
- **If removed**: clients cannot be resolved, or each call would construct its own `HttpClient`,
  risking socket exhaustion.
- **Likely question**: "Why is the trailing slash added?" — relative paths like `api/trains/...`
  must resolve against the service root.
- **Spoken answer**: "We register typed clients so the base address and timeout live in one place and
  the handler lifetime is managed by the factory."

### L5. PaymentService registrations

- **File / class / line**: `PaymentService/Program.cs`, top-level, 61–71.

```csharp
builder.Services.AddScoped<IPaymentRepo, PaymentRepo>();
builder.Services.AddScoped<IPaymentService, PaymentServiceImpl>();
builder.Services.AddHttpContextAccessor();

var reservationServiceUrl = builder.Configuration["ServiceUrls:ReservationService"]
    ?? throw new InvalidOperationException("ServiceUrls:ReservationService is missing.");
builder.Services.AddHttpClient<IReservationClient, ReservationClient>(client =>
{
    client.BaseAddress = new Uri(reservationServiceUrl.TrimEnd('/') + "/");
    client.Timeout = TimeSpan.FromSeconds(10);
});
```

- **Line explanation**: scoped repository and service; accessor for claims/header; typed client to
  Reservation.
- **C# concept**: alias `using PaymentServiceImpl = ...` because the class and namespace share a name.
- **Why**: constructor injection needs all of these registered, and the alias avoids a name clash.
- **If removed**: DI throws "unable to resolve service" at the first request.
- **Likely question**: "Why `AddHttpContextAccessor`?" — the service reads `UserId`, `Role` and the
  `Authorization` header from the current request.
- **Spoken answer**: "Payment registers its repository, service, HTTP context accessor and the
  Reservation typed client."

### L6. Gateway in six lines

- **File / class / line**: `ApiGateway/Program.cs`, top-level, 3–10.

```csharp
builder.Services
    .AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.MapGet("/", () => "Railway Reservation API Gateway");
app.MapReverseProxy();
```

- **Line explanation**: loads routes/clusters from configuration; adds a root health string; maps the
  proxy middleware.
- **C# concept**: fluent builder, minimal API `MapGet`.
- **Why**: configuration-driven proxy means no code change to add a route.
- **If removed**: the gateway has no routes and every `/gateway/...` call is 404.
- **Likely question**: "Does the gateway validate JWT?" — no; services do.
- **Spoken answer**: "YARP is configured entirely from `ReverseProxy` config and maps every request
  through `MapReverseProxy`; authentication stays in the services."

### L7. Gateway route, transform and cluster

- **File / class / line**: `ApiGateway/appsettings.json`, `ReverseProxy`, 3–20 and 59–80.

```json
"passenger": {
  "ClusterId": "passenger",
  "Match": { "Path": "/gateway/passenger/{**catch-all}" },
  "Transforms": [ { "PathPattern": "/api/account/{**catch-all}" } ]
},
...
"passenger": {
  "Destinations": {
    "passenger": { "Address": "http://localhost:5001/" }
  }
}
```

- **Line explanation**: the public path is `/gateway/passenger/...`; the transform rewrites it to
  `/api/account/...`; the cluster destination is port 5001.
- **C# concept**: JSON configuration binding, catch-all route parameter.
- **Why**: clients get one stable URL prefix per capability while services keep `/api/...` routes.
- **If removed**: no rewrite → 404 at the service; wrong port → 502.
- **Likely question**: "Can the gateway reach `/internal`?" — no route matches it.
- **Spoken answer**: "Each route matches `/gateway/{capability}` and rewrites to the service's
  `/api/...` path, then forwards to the right port."

### L8. Central exception handling

- **File / class / line**: `PassengerService/Helpers/ExceptionMiddleware.cs`, `Invoke`, 14–33;
  `ApiException.cs`, 4–12.

```csharp
public async Task Invoke(HttpContext context)
{
    try { await _next(context); }
    catch (ApiException ex)
    {
        context.Response.StatusCode = ex.StatusCode;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new { message = ex.Message });
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Unexpected error");
        context.Response.StatusCode = StatusCodes.Status500InternalServerError;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new { message = "An unexpected error occurred." });
    }
}
```

- **Line explanation**: known business errors keep their status and message; anything else is logged
  and hidden behind a generic 500.
- **C# concept**: custom exception type, `catch` ordering, async middleware convention.
- **Why**: controllers stay free of try/catch and internal details are not leaked.
- **If removed**: unhandled exceptions produce a non-JSON 500 and business errors lose their status.
- **Likely question**: "Is every error the same shape?" — no: this gives `{ message }`, model binding
  gives ProblemDetails.
- **Spoken answer**: "A single middleware converts `ApiException` into its status and message and
  hides unexpected exceptions behind a logged 500."

### L9. Registration validation and hashing

- **File / class / line**: `PassengerService/Services/AccountService.cs`, `Register`, 26–70.

```csharp
if (request == null
    || string.IsNullOrWhiteSpace(request.FullName)
    || string.IsNullOrWhiteSpace(request.Email)
    || string.IsNullOrWhiteSpace(request.Password))
{
    throw new ApiException(400, "Name, email and password are required.");
}
...
var (hash, salt) = _security.HashPassword(request.Password);
var passenger = new Passenger
{
    FullName = fullName,
    Email = email,
    PasswordHash = hash,
    PasswordSalt = salt,
    Role = "Passenger"
};
try { await _repo.Add(passenger); }
catch (DbUpdateException) { throw new ApiException(400, "Email is already registered."); }
return (passenger.UserId, passenger.Role);
```

- **Line explanation**: validates, trims, checks uniqueness, hashes, forces Passenger role, saves,
  converts a DB unique violation into the same friendly 400.
- **C# concept**: tuple return `(int, string)`, tuple deconstruction `var (hash, salt)`, exception
  translation.
- **Why**: invalid or duplicate accounts are rejected before any write, and the role cannot be
  escalated.
- **If removed**: duplicate or weak accounts could be created, or a caller could choose Admin.
- **Likely question**: "Why catch `DbUpdateException`?" — two simultaneous registrations can both
  pass the query; the unique index rejects the second.
- **Spoken answer**: "Registration validates input, hashes the password, forces the Passenger role,
  and turns the database's unique-email error into a clean 400."

### L10. PBKDF2 hash and constant-time verify

- **File / class / line**: `PassengerService/Helpers/SecurityHelper.cs`, 20–31.

```csharp
public (byte[] Hash, byte[] Salt) HashPassword(string password)
{
    var salt = RandomNumberGenerator.GetBytes(16);
    var hash = Rfc2898DeriveBytes.Pbkdf2(password, salt, 100_000, HashAlgorithmName.SHA256, 32);
    return (hash, salt);
}

public bool VerifyPassword(string password, byte[] hash, byte[] salt)
{
    var computed = Rfc2898DeriveBytes.Pbkdf2(password, salt, 100_000, HashAlgorithmName.SHA256, 32);
    return CryptographicOperations.FixedTimeEquals(computed, hash);
}
```

- **Line explanation**: 16-byte random salt; PBKDF2-SHA256 with 100,000 iterations producing 32
  bytes; comparison in constant time.
- **C# concept**: value tuples, static crypto APIs.
- **Why**: slow hashing resists brute force; a unique salt defeats rainbow tables; constant-time
  comparison avoids timing leaks.
- **If removed**: plain-text or unsalted hashes would be stored, or comparison would leak timing.
- **Likely question**: "Why not SHA256 alone?" — it is fast, so attackers can try billions per second.
- **Spoken answer**: "Passwords are never stored. We store a random salt and a PBKDF2-SHA256 hash with
  100,000 iterations, and verify with a constant-time comparison."

### L11. Creating the JWT

- **File / class / line**: `PassengerService/Helpers/SecurityHelper.cs`, `CreateToken`, 33–57.

```csharp
var keyText = _config["Jwt:Key"] ?? throw new InvalidOperationException("Jwt:Key is missing.");
var minutes = int.TryParse(_config["Jwt:ExpiryMinutes"], out var value) ? value : 120;
var credentials = new SigningCredentials(
    new SymmetricSecurityKey(Encoding.UTF8.GetBytes(keyText)),
    SecurityAlgorithms.HmacSha256);

var claims = new[]
{
    new Claim("UserId", passenger.UserId.ToString()),
    new Claim("Email", passenger.Email),
    new Claim("Role", passenger.Role)
};

var token = new JwtSecurityToken(
    issuer: _config["Jwt:Issuer"],
    audience: _config["Jwt:Audience"],
    claims: claims,
    expires: DateTime.UtcNow.AddMinutes(minutes),
    signingCredentials: credentials);
return new JwtSecurityTokenHandler().WriteToken(token);
```

- **Line explanation**: builds an HMAC-SHA256 key, adds the three LLD claims, sets issuer, audience
  and expiry, then serialises the token.
- **C# concept**: object initialisers, named arguments, `out var` in `TryParse`.
- **Why**: every service can validate one consistent token format.
- **If removed**: login cannot return a usable token.
- **Likely question**: "Can the token be changed?" — no, the signature would fail.
- **Spoken answer**: "PassengerService signs an HS256 token containing UserId, Email and Role, with a
  two-hour lifetime by default."

### L12. Admin seeding

- **File / class / line**: `PassengerService/Helpers/AdminSeeder.cs`, `SeedAdmin`, 21–53.

```csharp
if (await _repo.AdminExists())
    return;

var email = _config["Admin:Email"];
var password = _config["Admin:Password"];
var fullName = _config["Admin:FullName"];
if (string.IsNullOrWhiteSpace(email) || string.IsNullOrWhiteSpace(password))
{
    _logger.LogWarning("Admin:Email or Admin:Password is missing. Admin account was not seeded.");
    return;
}
...
var (hash, salt) = _security.HashPassword(password);
await _repo.Add(new Passenger
{
    FullName = string.IsNullOrWhiteSpace(fullName) ? "Railway Admin" : fullName.Trim(),
    Email = email.Trim(),
    PasswordHash = hash,
    PasswordSalt = salt,
    Role = "Admin"
});
```

- **Line explanation**: one Admin only; missing config logs a warning instead of crashing; the
  password is hashed like any other.
- **C# concept**: early return, null-coalescing expression.
- **Why**: Admin exists without an Admin registration API, and restarting does not duplicate it.
- **If removed**: no Admin could log in, so trains/fares could not be created.
- **Likely question**: "Where does the password come from?" — local configuration/user-secrets; the
  value is not committed.
- **Spoken answer**: "At startup we seed exactly one Admin from local configuration, hashed the same
  way as passengers; there is no public Admin registration."

### L13. AddTrain orchestration

- **File / class / line**: `TrainManagementService/Services/TrainService.cs`, `AddTrain`, 57–91.

```csharp
var train = new Train
{
    TrainNo = Required(dto.TrainNo, "TrainNo", 10),
    Name = Required(dto.Name, "Name", 100),
    Source = Required(dto.Source, "Source", 50),
    Destination = Required(dto.Destination, "Destination", 50),
    DepartureTime = dto.DepartureTime,
    ArrivalTime = dto.ArrivalTime,
    Distance = dto.Distance,
    RunDays = NormalizeRunDays(dto.RunDays)
};
ValidateTrainDetails(train);
if (await _repo.TrainNoExists(train.TrainNo))
    throw new ApiException(409, "A train with this TrainNo already exists.");
...
await _repo.Add(train);
return train.TrainId;
```

- **Line explanation**: normalises required fields, normalises run days, validates source/distance,
  checks uniqueness, optionally validates nested stations/classes, saves once.
- **C# concept**: object initialiser, helper methods returning trimmed strings.
- **Why**: one aggregate insert keeps train, stations and classes consistent.
- **If removed**: invalid or duplicate trains enter the system.
- **Likely question**: "Why validate nested stations here?" — they arrive in the same request and must
  satisfy the same rules as the separate endpoints.
- **Spoken answer**: "AddTrain normalises and validates the train and its optional nested schedule
  before a single save."

### L14. Run-day normalization

- **File / class / line**: `TrainManagementService/Services/TrainService.cs`, `NormalizeRunDays`,
  404–420.

```csharp
var tokens = (runDays ?? string.Empty).Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
if (tokens.Length == 0)
    throw new ApiException(400, "RunDays is required.");

var normalized = new List<string>();
foreach (var token in tokens)
{
    var day = ValidDays.FirstOrDefault(d => string.Equals(d, token, StringComparison.OrdinalIgnoreCase))
        ?? throw new ApiException(400, $"Invalid run day: {token}.");
    if (!normalized.Contains(day))
        normalized.Add(day);
}
return string.Join(",", normalized);
```

- **Line explanation**: splits on commas, removes blanks, validates each token against Mon..Sun,
  de-duplicates and rejoins.
- **C# concept**: `Split` options enum, `FirstOrDefault` with null-coalescing throw, `Contains`.
- **Why**: `"mon, MON, Tue"` becomes `"Mon,Tue"`, so search matching is reliable.
- **If removed**: invalid or duplicated days would make `RunsOn` unreliable.
- **Likely question**: "Case sensitivity?" — validation and matching are case-insensitive.
- **Spoken answer**: "Run days are normalised into a canonical comma-separated list."

### L15. Train search

- **File / class / line**: `TrainManagementService/Services/TrainService.cs`, `Search`, 198–267.

```csharp
if (string.IsNullOrWhiteSpace(from) || string.IsNullOrWhiteSpace(to))
    throw new ApiException(400, "From and To are required.");
if (string.Equals(from.Trim(), to.Trim(), StringComparison.OrdinalIgnoreCase))
    throw new ApiException(400, "From and To must be different.");
if (date < DateOnly.FromDateTime(DateTime.Today))
    throw new ApiException(400, "Journey date cannot be in the past.");

var trains = await _repo.GetTrainsWithSchedule();
...
foreach (var train in trains.Where(t => RunsOn(t.RunDays, date)).OrderBy(t => t.TrainNo))
{
    ...
    foreach (var trainClass in train.Classes.OrderBy(c => c.ClassCode))
    {
        var availability = await _repo.GetSeats(train.TrainId, trainClass.ClassCode, date);
        item.Seats.Add(new SeatAvailabilityItem
        {
            Class = trainClass.ClassCode,
            SeatsAvailable = availability?.SeatsAvailable ?? trainClass.SeatCapacity
        });
    }
    results.Add(item);
}
```

- **Line explanation**: validates input, loads schedules, checks known stations and stop order, filters
  by run day, and reports seats per class (defaulting to capacity when no row exists).
- **C# concept**: LINQ `Any`/`Where`/`OrderBy`, null-conditional + null-coalescing.
- **Why**: one call gives the booking UI everything needed.
- **If removed**: no train discovery and no seat preview.
- **Likely question**: "Why default to capacity?" — no availability row means no booking yet, so all
  seats are free.
- **Spoken answer**: "Search validates stations and direction, filters by weekday, and returns seat
  counts per class."

### L16. Fare quote

- **File / class / line**: `TrainManagementService/Services/TrainService.cs`, `GetQuote`, 321–348.

```csharp
var train = await _repo.GetTrain(request.TrainId) ?? throw new ApiException(404, "Train not found.");
var classCode = NormalizeClassCode(request.Class);
var fare = await _repo.GetFare(train.TrainId, classCode)
    ?? throw new ApiException(404, "Fare not found for this train and class.");
var from = FindStation(train, request.FromStation, "From");
var to = FindStation(train, request.ToStation, "To");
if (from.StopNumber >= to.StopNumber)
    throw new ApiException(400, "From station must come before To station.");

var distance = to.DistanceFromSource - from.DistanceFromSource;
var farePerPassenger = Math.Round(
    distance * fare.BaseFare * fare.ClassMultiplier,
    2,
    MidpointRounding.AwayFromZero);
```

- **Line explanation**: validates train, class and stations; computes the segment distance; multiplies
  by base fare and class multiplier; rounds to 2 decimals, half away from zero.
- **C# concept**: `Math.Round` overload with `MidpointRounding`, null-coalescing throw.
- **Why**: money must be deterministic and finish at two decimals, not banker's rounding.
- **If removed**: no price for booking and inconsistent totals.
- **Likely question**: "Why away from zero?" — it matches standard commercial rounding; the LLD
  example 138 × 1.5 × 2 = 414 is exact either way, but .005 cases differ.
- **Spoken answer**: "The quote is segment distance times base fare times class multiplier, rounded
  half away from zero to two decimals."

### L17. Lazy availability creation with a race guard

- **File / class / line**: `TrainManagementService/Services/TrainService.cs`,
  `GetOrCreateAvailability`, 531–558.

```csharp
var existing = await _repo.GetSeats(train.TrainId, classCode, date);
if (existing != null)
    return existing;

var capacity = train.Classes.First(c => c.ClassCode == classCode).SeatCapacity;
var availability = new Availability
{
    TrainId = train.TrainId,
    Class = classCode,
    JourneyDate = date,
    TotalSeats = capacity,
    SeatsAvailable = capacity
};

try
{
    await _repo.Add(availability);
    return availability;
}
catch (DbUpdateException)
{
    return await _repo.GetSeats(train.TrainId, classCode, date)
        ?? throw new ApiException(500, "Seat availability could not be created.");
}
```

- **Line explanation**: reuse an existing row; otherwise create it from class capacity; if a concurrent
  request created it first, the unique index throws and the row is read back.
- **C# concept**: `First` (throws if absent), exception-as-control-flow for a known race.
- **Why**: rows are created only when needed, without duplicate rows.
- **If removed**: either 500s on the first concurrent check or duplicate availability rows.
- **Likely question**: "Why not create rows when a train is added?" — dates are unbounded; lazy
  creation avoids millions of empty rows.
- **Spoken answer**: "Availability is created on first touch; a unique index plus catch-and-read
  handles two requests racing to create the same row."

### L18. Atomic seat reduction

- **File / class / line**: `TrainManagementService/Repositories/TrainRepo.cs`, `TryReduceSeats`,
  101–113.

```csharp
var affected = await _db.Availabilities
    .Where(a => a.InventoryId == inventoryId && a.SeatsAvailable >= count)
    .ExecuteUpdateAsync(setters => setters.SetProperty(
        a => a.SeatsAvailable,
        a => a.SeatsAvailable - count));

return affected == 1;
```

- **Line explanation**: one conditional SQL UPDATE; it only affects the row if enough seats remain;
  zero rows means "not enough".
- **C# concept**: expression trees in `Where`/`SetProperty`, async EF Core bulk update.
- **Why**: check-then-update in C# would race; the condition and decrement happen in one statement.
- **If removed**: two bookings could both take the last seat.
- **Likely question**: "Why not load, subtract, save?" — two requests could read the same count.
- **Spoken answer**: "Seat reduction is a single conditional UPDATE, so the database itself decides
  who gets the last seat."

### L19. Atomic seat restore with an upper bound

- **File / class / line**: `TrainManagementService/Repositories/TrainRepo.cs`, `TryRestoreSeats`,
  116–128.

```csharp
var affected = await _db.Availabilities
    .Where(a => a.InventoryId == inventoryId && a.SeatsAvailable <= a.TotalSeats - count)
    .ExecuteUpdateAsync(setters => setters.SetProperty(
        a => a.SeatsAvailable,
        a => a.SeatsAvailable + count));

return affected == 1;
```

- **Line explanation**: increments only while the result would not exceed `TotalSeats`; otherwise no
  row is affected and the service returns 409.
- **C# concept**: same bulk-update API, arithmetic inside the SQL predicate.
- **Why**: a double restore would otherwise create seats out of nothing.
- **If removed**: repeated compensation could push availability above capacity.
- **Likely question**: "Can a legitimate restore ever be rejected?" — only if data is already
  inconsistent or the booking was restored twice.
- **Spoken answer**: "Restore is also a conditional UPDATE, bounded by TotalSeats."

### L20. Delete guard across services

- **File / class / line**: `TrainManagementService/Services/TrainService.cs`, `DeleteTrain`, 124–144.

```csharp
var train = await _repo.GetTrain(id) ?? throw new ApiException(404, "Train not found.");
var authorization = _httpContextAccessor.HttpContext?.Request.Headers.Authorization.ToString();
bool hasBookings;
try
{
    hasBookings = await _reservationClient.HasBookingsForTrain(id, authorization);
}
catch (ReservationServiceUnavailableException)
{
    throw new ApiException(500, "Train deletion could not be verified because ReservationService is unavailable.");
}
if (hasBookings)
    throw new ApiException(409, "Train has bookings and cannot be deleted.");
await _repo.Delete(train);
```

- **Line explanation**: forwards the caller's header to an internal Reservation check; if that check
  cannot run, deletion fails safe; bookings block deletion.
- **C# concept**: null-conditional access, try/catch mapping between exception types.
- **Why**: physical cascade delete would destroy booking history; cross-service data has no FK.
- **If removed**: trains with sold tickets could vanish, orphaning bookings.
- **Likely question**: "Why not rely on a foreign key?" — bookings live in another database.
- **Spoken answer**: "Before deleting, TrainService asks Reservation whether bookings exist; if the
  answer is unavailable we refuse to delete."

### L21. Booking validation and cross-service checks

- **File / class / line**: `ReservationService/Services/TicketService.cs`, `BookTicket`, 54–88.

```csharp
RequireUser(userId);
ValidateBookRequest(request);

var authorization = AuthorizationHeader;
...
var train = await GetTrainAsync(request.TrainId, authorization);
if (train == null) throw new ApiException(404, "Train not found.");

var trainClass = train.Classes.FirstOrDefault(c =>
    string.Equals(c.ClassCode, classCode, StringComparison.OrdinalIgnoreCase))
    ?? throw new ApiException(400, "Class is not available on this train.");

var from = FindStation(train, fromInput)
    ?? throw new ApiException(400, "FromStation was not found on this train.");
var to = FindStation(train, toInput)
    ?? throw new ApiException(400, "ToStation was not found on this train.");

if (from.StopNumber >= to.StopNumber)
    throw new ApiException(400, "From station must come before To station.");
if (!RunsOn(train.RunDays, request.JourneyDate))
    throw new ApiException(400, "Train does not run on the selected date.");

var quote = await RequestQuoteAsync(request.TrainId, classCode, from.StationName, to.StationName, authorization);
```

- **Line explanation**: identity, local shape validation, train fetch, class/station resolution,
  direction and weekday checks, then pricing.
- **C# concept**: `FirstOrDefault` + `?? throw`, case-insensitive comparison.
- **Why**: all booking rules are enforced before seats are touched.
- **If removed**: invalid segments could reserve seats and create unpriceable bookings.
- **Likely question**: "Why fetch the train instead of trusting the request?" — station and class
  names must be canonical, and the run day must be checked.
- **Spoken answer**: "Booking validates the request, resolves the train's real class and stations, and
  checks direction and run day before taking seats."

### L22. Seat assignment under a process lock

- **File / class / line**: `ReservationService/Services/TicketService.cs`, 103–131.

```csharp
await SeatAssignmentLock.WaitAsync();
try
{
    var takenSeats = await _repo.GetTakenSeats(booking.TrainId, classCode, booking.JourneyDate);
    var seats = AssignSeats(seatCount, takenSeats);

    for (var i = 0; i < seatCount; i++)
    {
        booking.BookingPassengers.Add(new BookingPassenger
        {
            PassengerName = request.Passengers[i].Name.Trim(),
            Age = request.Passengers[i].Age,
            SeatNo = seats[i]
        });
    }

    await _repo.Add(booking);
}
catch (Exception ex)
{
    _logger.LogError(ex, "Booking could not be saved ...");
    await RestoreSeatsBestEffortAsync(...);
    throw new ApiException(500, "Booking could not be saved. Reserved seats were released.");
}
finally
{
    SeatAssignmentLock.Release();
}
```

- **Line explanation**: serialises seat selection inside one process; reads taken seats; assigns free
  ones; saves booking and passengers; on failure restores inventory and rethrows.
- **C# concept**: `SemaphoreSlim`, `try/catch/finally`, `await` inside a lock-released block.
- **Why**: the DB unique index only covers `(BookingId, SeatNo)`; cross-booking seat uniqueness needs
  this coordination.
- **If removed**: two simultaneous bookings in one instance could pick the same seat numbers.
- **Likely question**: "Does this work across multiple servers?" — no; it is per process. A DB-level
  unique index or serializable transaction would be needed.
- **Spoken answer**: "Seat numbers are chosen under a process-wide semaphore, and inventory is
  restored if saving fails."

### L23. Payment initiation compensation

- **File / class / line**: `ReservationService/Services/TicketService.cs`, 133–157.

```csharp
InitiatePaymentResult payment;
try
{
    payment = await _paymentClient.Initiate(booking.BookingId, booking.Amount, authorization);
}
catch (DownstreamServiceException ex)
{
    _logger.LogError(ex, "Payment initiation failed for booking {BookingId}.", booking.BookingId);
    booking.Status = BookingStatuses.PaymentFailed;
    try { await _repo.Update(booking); }
    catch (Exception updateEx) { _logger.LogError(updateEx, "..."); }

    await RestoreSeatsBestEffortAsync(booking.TrainId, booking.Class, booking.JourneyDate, seatCount, authorization);

    throw new ApiException(500, "Booking was created but payment could not be started. The booking is marked PaymentFailed and the reserved seats were released.");
}
```

- **Line explanation**: if payment cannot start, mark the booking PaymentFailed, restore seats, and
  return an explicit 500.
- **C# concept**: nested try/catch, best-effort side effects, exception with a precise message.
- **Why**: without compensation the customer would hold seats with no payable booking.
- **If removed**: seats leak on every payment outage.
- **Likely question**: "Why not delete the booking?" — the booking id may already be referenced; a
  terminal PaymentFailed status preserves auditability.
- **Spoken answer**: "If payment initiation fails we mark the booking PaymentFailed and release the
  seats, then report exactly what happened."

### L24. PNR and seat allocation helpers

- **File / class / line**: `ReservationService/Services/TicketService.cs`, 337–357.

```csharp
public static string GeneratePnr()
{
    return "PNR" + DateTime.Now.ToString("yyMMddHHmmssfff", CultureInfo.InvariantCulture);
}

public static List<string> AssignSeats(int count, IEnumerable<string> takenSeats)
{
    var used = new HashSet<string>(takenSeats ?? Array.Empty<string>(), StringComparer.OrdinalIgnoreCase);
    var seats = new List<string>();
    var number = 1;
    while (seats.Count < count)
    {
        var seat = "S" + number;
        if (used.Add(seat)) seats.Add(seat);
        number++;
    }
    return seats;
}
```

- **Line explanation**: PNR = `PNR` + timestamp to milliseconds; seats are lowest free numbers,
  skipping taken ones.
- **C# concept**: `HashSet.Add` returns false when the item exists; `Array.Empty<T>()`.
- **Why**: simple, readable, unique enough for a PoC; no gaps among free seats.
- **If removed**: no ticket identifier and duplicate seat numbers.
- **Likely question**: "Is the PNR guaranteed unique?" — practically for this scale; the unique index
  would reject a collision.
- **Spoken answer**: "The PNR is a timestamp-based string, and seats are the lowest available numbers."

### L25. Cancellation per status

- **File / class / line**: `ReservationService/Services/TicketService.cs`, `CancelTicket`, 194–250.

```csharp
var booking = await _repo.GetByPnr(trimmed) ?? throw new ApiException(404, "Booking not found.");
if (booking.UserId != userId)
    throw new ApiException(404, "Booking not found.");
if (booking.Status == BookingStatuses.Cancelled)
    throw new ApiException(409, "Booking is already cancelled.");

switch (booking.Status)
{
    case BookingStatuses.Confirmed:
        await RefundAsync(booking.BookingId, authorization);
        await RestoreSeatsStrictAsync(booking, authorization);
        message = "Ticket cancelled and payment refunded";
        break;
    case BookingStatuses.PendingPayment:
        await RestoreSeatsStrictAsync(booking, authorization);
        break;
    case BookingStatuses.PaymentFailed:
        break;
    default:
        throw new ApiException(409, $"Booking in status {booking.Status} cannot be cancelled.");
}
booking.Status = BookingStatuses.Cancelled;
await _repo.Update(booking);
```

- **Line explanation**: ownership is hidden as 404; each status has a deliberate compensation path;
  only then is the booking cancelled.
- **C# concept**: `switch` statement, constants class.
- **Why**: refunding a pending payment or restoring seats twice would corrupt money/inventory.
- **If removed**: wrong refunds or double restores.
- **Likely question**: "Why 404 for another user's PNR?" — to avoid revealing that the PNR exists.
- **Spoken answer**: "Cancellation depends on status: confirmed refunds and restores, pending only
  restores, failed only cancels."

### L26. Strict restore vs tolerant refund

- **File / class / line**: `ReservationService/Services/TicketService.cs`, 494–529.

```csharp
private async Task RestoreSeatsStrictAsync(Booking booking, string? authorization)
{
    try
    {
        await _trainClient.RestoreSeats(new SeatRequestModel { ... }, authorization);
    }
    catch (DownstreamServiceException ex)
    {
        _logger.LogError(ex, "Seat restore failed for booking {BookingId}.", booking.BookingId);
        throw new ApiException(500, "Reserved seats could not be restored. The booking was not cancelled.");
    }
}

private async Task RefundAsync(int bookingId, string? authorization)
{
    try { await _paymentClient.Refund(bookingId, authorization); }
    catch (DownstreamServiceException ex) when (ex.StatusCode == 409)
    {
        _logger.LogWarning(ex, "Refund for booking {BookingId} was already processed.", bookingId);
    }
    catch (DownstreamServiceException ex)
    {
        throw new ApiException(500, "Payment could not be refunded. The booking was not cancelled.");
    }
}
```

- **Line explanation**: seat restore must fully succeed or cancellation aborts; a 409 from refund means
  "already refunded" and is tolerated; other refund errors abort.
- **C# concept**: exception filters (`when`), different policies for different downstream semantics.
- **Why**: refunds are naturally idempotent; seat restore is not, so it must be strict.
- **If removed**: cancellation could proceed after a failed restore (seat leak) or fail on an
  already-refunded payment.
- **Likely question**: "Why tolerate only 409?" — that is the service's signal for already refunded.
- **Spoken answer**: "Restore is strict because it is not idempotent; refund treats 409 as already
  done."

### L27. Idempotent payment callback

- **File / class / line**: `ReservationService/Services/TicketService.cs`, `UpdatePayment`, 263–315.

```csharp
var booking = await _repo.GetById(update.BookingId) ?? throw new ApiException(404, "Booking not found.");
if (booking.Status == BookingStatuses.Cancelled)
    throw new ApiException(409, "Booking is already cancelled.");

if (isSuccess)
{
    if (booking.Status == BookingStatuses.Confirmed)
        return MapPaymentUpdate(booking);

    if (booking.Status != BookingStatuses.PendingPayment)
        throw new ApiException(409, $"Booking cannot be confirmed from status {booking.Status}.");
    booking.Status = BookingStatuses.Confirmed;
    await _repo.Update(booking);
    ...
}
else
{
    if (booking.Status == BookingStatuses.PaymentFailed)
        return MapPaymentUpdate(booking);

    if (booking.Status != BookingStatuses.PendingPayment)
        throw new ApiException(409, $"Booking cannot be failed from status {booking.Status}.");
    booking.Status = BookingStatuses.PaymentFailed;
    await _repo.Update(booking);
    try { await RestoreSeatsStrictAsync(booking, AuthorizationHeader); }
    catch (ApiException) { throw new ApiException(500, "Booking was marked PaymentFailed but the reserved seats could not be restored."); }
}
```

- **Line explanation**: repeat success or repeat failure returns the current state without side
  effects; pending transitions are allowed; anything else conflicts.
- **C# concept**: guard clauses, early returns.
- **Why**: PaymentService may retry; repeating must not restore seats twice.
- **If removed**: a retried failure callback would inflate availability.
- **Likely question**: "Why not just always update?" — side effects would repeat.
- **Spoken answer**: "The callback is idempotent: repeating the same outcome returns the current
  status, and only a pending booking transitions."

### L28. Service-key verification

- **File / class / line**: `ReservationService/Controllers/TicketsController.cs`, `UpdatePayment` and
  `HasValidServiceKey`, 56–76.

```csharp
if (!HasValidServiceKey())
    throw new ApiException(401, "Service authentication is required.");
return Ok(await _service.UpdatePayment(update));
...
var provided = Request.Headers[ServiceKeyHeader].ToString();
if (string.IsNullOrEmpty(_serviceKey) || string.IsNullOrEmpty(provided))
    return false;
var expected = Encoding.UTF8.GetBytes(_serviceKey);
var actual = Encoding.UTF8.GetBytes(provided);
return expected.Length == actual.Length &&
       CryptographicOperations.FixedTimeEquals(expected, actual);
```

- **Line explanation**: a valid JWT alone is insufficient; the header must match the configured key;
  length check avoids exceptions; comparison is constant time.
- **C# concept**: header indexer, byte encoding, cryptographic comparison.
- **Why**: a passenger could otherwise post a fake "Success" for their booking.
- **If removed**: any authenticated user could confirm their own payment.
- **Likely question**: "Why constant-time compare?" — to avoid leaking the key through response timing.
- **Spoken answer**: "The callback requires both a valid token and an `X-Service-Key` compared in
  constant time against configuration."

### L29. Downstream failure mapping in a typed client

- **File / class / line**: `ReservationService/Clients/PaymentClient.cs`, `Initiate`, 23–51.

```csharp
using var request = new HttpRequestMessage(HttpMethod.Post, "api/payments/initiate")
{
    Content = JsonContent.Create(new InitiatePaymentRequest { BookingId = bookingId, Amount = amount })
};
HttpClientHelpers.AddAuthorization(request, authorizationHeader);

using var response = await _http.SendAsync(request);
if (!response.IsSuccessStatusCode)
    throw await CreateFailureAsync(response);

var result = await response.Content.ReadFromJsonAsync<InitiatePaymentResult>();
if (result == null || result.PaymentId <= 0 || string.IsNullOrWhiteSpace(result.Status))
    throw new DownstreamServiceException(ServiceName, null, "PaymentService returned an invalid initiation response.");
...
catch (Exception ex) when (IsTransportFailure(ex))
{
    throw Unreachable(ex);
}
```

- **Line explanation**: builds the call, forwards the caller's token, maps non-2xx and invalid bodies
  to a domain exception, maps transport failures to "unreachable".
- **C# concept**: `using` for disposal, `JsonContent`, typed `ReadFromJsonAsync`, exception filter.
- **Why**: callers get one predictable exception type with a status code when present.
- **If removed**: raw `HttpRequestException`/`JsonException` would leak and lose the status contract.
- **Likely question**: "Why forward the token?" — PaymentService needs the caller identity for
  ownership checks.
- **Spoken answer**: "The client turns every downstream outcome into `DownstreamServiceException`,
  preserving the HTTP status when there is one."

### L30. Sending the callback with the service key

- **File / class / line**: `PaymentService/Clients/ReservationClient.cs`, `SendPaymentUpdate`,
  73–110.

```csharp
using var request = new HttpRequestMessage(HttpMethod.Post, "api/tickets/payment-update")
{
    Content = JsonContent.Create(update)
};
AddAuthorization(request, authorizationHeader);
if (!string.IsNullOrWhiteSpace(_serviceKey))
    request.Headers.TryAddWithoutValidation(ServiceKeyHeader, _serviceKey);

using var response = await _http.SendAsync(request);
if (!response.IsSuccessStatusCode)
    throw new ReservationServiceUnavailableException(
        $"ReservationService returned HTTP {(int)response.StatusCode} for the payment update.");

var result = await response.Content.ReadFromJsonAsync<PaymentUpdateResult>();
if (result == null || result.BookingId != update.BookingId || string.IsNullOrWhiteSpace(result.BookingStatus))
    throw new ReservationServiceUnavailableException("ReservationService returned an invalid payment update response.");
```

- **Line explanation**: sends both headers, treats any non-2xx as unavailable, validates the response
  refers to the same booking.
- **C# concept**: `TryAddWithoutValidation` (header values are pre-formed), response validation.
- **Why**: the callback is authenticated and cannot be mistaken for another booking's result.
- **If removed**: callback returns 401, and payments would be saved without booking updates.
- **Likely question**: "Where does Payment get the service key?" — its own configuration; both
  services must share the same locally configured value.
- **Spoken answer**: "PaymentService adds the service key and the passenger token, and validates that
  the response matches the booking it updated."

### L31. Extracting the user id from claims

- **File / class / line**: `ReservationService/Helpers/UserClaims.cs`, `GetUserId`, 7–14.

```csharp
public static int GetUserId(ClaimsPrincipal user)
{
    var value = user.FindFirst("UserId")?.Value;
    if (int.TryParse(value, out var userId) && userId > 0)
        return userId;
    throw new ApiException(401, "User identity is missing.");
}
```

- **Line explanation**: reads the custom claim, parses it, rejects missing/non-positive values.
- **C# concept**: null-conditional, `int.TryParse` with `out`, static helper.
- **Why**: the claim is the single source of identity; never trust a body-supplied user id.
- **If removed**: booking and "my tickets" could not be tied to the caller.
- **Likely question**: "Could a caller spoof UserId?" — no; the claim comes from the signed token.
- **Spoken answer**: "We read `UserId` from the validated JWT claims and reject the request if it is
  missing."

### L32. Payment initiation and ownership-first duplicate check

- **File / class / line**: `PaymentService/Services/PaymentService.cs`, `Initiate`, 35–74.

```csharp
if (request.BookingId <= 0) throw new ApiException(400, "BookingId is required.");
if (request.Amount <= 0) throw new ApiException(400, "Amount must be greater than zero.");

var caller = GetCaller();
await EnsureOwnership(request.BookingId, caller);

var existing = await _repo.GetByBookingId(request.BookingId);
if (existing != null)
    throw new ApiException(409, "A payment already exists for this booking.");

var payment = new Payment { BookingId = request.BookingId, Amount = request.Amount, Status = PaymentStatuses.Pending };
try { await _repo.Add(payment); }
catch (DbUpdateException)
{
    throw new ApiException(409, "A payment already exists for this booking.");
}
```

- **Line explanation**: validates, checks ownership **before** duplicates, creates Pending, translates a
  unique-index race into 409.
- **C# concept**: guard clauses, exception translation.
- **Why**: checking duplicates first would tell a stranger that a payment exists (existence leak).
- **If removed**: ownership ordering bug; concurrent double initiation could succeed.
- **Likely question**: "Why is Amount not compared with booking?" — known limitation; it is
  caller-supplied and currently not verified against Reservation's booking amount.
- **Spoken answer**: "Initiate validates, verifies ownership, then checks for an existing payment; the
  unique index is the final guard."

### L33. Caller and ownership resolution

- **File / class / line**: `PaymentService/Services/PaymentService.cs`, `GetCaller` / `EnsureOwnership`,
  167–200.

```csharp
private Caller GetCaller()
{
    var context = _httpContextAccessor.HttpContext;
    var userIdText = context?.User.FindFirst("UserId")?.Value;
    if (!int.TryParse(userIdText, out var userId))
        throw new ApiException(401, "Authentication is required.");
    var role = context?.User.FindFirst("Role")?.Value ?? string.Empty;
    var authorization = context?.Request.Headers.Authorization.ToString();
    return new Caller(userId, role, string.IsNullOrWhiteSpace(authorization) ? null : authorization);
}

private async Task EnsureOwnership(int bookingId, Caller caller)
{
    if (string.Equals(caller.Role, "Admin", StringComparison.OrdinalIgnoreCase))
        return;
    BookingOwnerResult? owner;
    try { owner = await _reservationClient.GetBookingOwner(bookingId, caller.Authorization); }
    catch (ReservationServiceUnavailableException)
    {
        throw new ApiException(500, "Payment ownership could not be verified because ReservationService is unavailable.");
    }
    if (owner == null || owner.UserId != caller.UserId)
        throw new ApiException(404, "Payment not found.");
}
```

- **Line explanation**: builds a caller record; Admins bypass ownership; otherwise asks Reservation
  who owns the booking; mismatch or missing returns 404; an unavailable check returns 500.
- **C# concept**: private record for a value object, null-conditional chain.
- **Why**: Payment has no `UserId` column, so ownership is remote; 404 avoids existence leaks.
- **If removed**: any passenger could read/confirm/refund another passenger's payment.
- **Likely question**: "Why 500 when the check is unavailable?" — never allow an unverified operation;
  failing closed is safer than guessing.
- **Spoken answer**: "Payment ownership is checked against ReservationService, with Admins exempt and
  failures closed."

### L34. Confirmation with explicit partial-failure handling

- **File / class / line**: `PaymentService/Services/PaymentService.cs`, `Confirm`, 76–120.

```csharp
var payment = await _repo.GetById(request.PaymentId) ?? throw new ApiException(404, "Payment not found.");
var caller = GetCaller();
await EnsureOwnership(payment.BookingId, caller);
if (payment.Status != PaymentStatuses.Pending)
    throw new ApiException(409, "Only pending payments can be confirmed.");

var transactionRef = NormalizeTransactionRef(request.TransactionRef);
payment.Status = request.IsSuccess ? PaymentStatuses.Success : PaymentStatuses.Failed;
payment.TransactionRef = transactionRef;
await _repo.Update(payment);

PaymentUpdateResult update;
try { update = await _reservationClient.SendPaymentUpdate(...); }
catch (ReservationServiceUnavailableException)
{
    throw new ApiException(500, $"Payment was recorded as {payment.Status}, but the booking update failed because ReservationService is unavailable.");
}
```

- **Line explanation**: validates ownership/status, stores the result first, then notifies Reservation;
  if notification fails, the response says exactly what was saved.
- **C# concept**: ternary for status, try/catch around an external call.
- **Why**: the payment attempt really happened; losing that record would be worse than a partial update.
- **If removed**: either the payment is lost or the caller is misled about the booking state.
- **Likely question**: "Is this atomic?" — no; it is a compensation-style design with an honest 500.
- **Spoken answer**: "Payment is saved before the callback; if the callback fails we return a 500 that
  states the payment status and that the booking was not updated."

### L35. Refund rules

- **File / class / line**: `PaymentService/Services/PaymentService.cs`, `Refund`, 140–165.

```csharp
if (request.BookingId <= 0) throw new ApiException(400, "BookingId is required.");
var payment = await _repo.GetByBookingId(request.BookingId) ?? throw new ApiException(404, "Payment not found.");
var caller = GetCaller();
await EnsureOwnership(payment.BookingId, caller);

if (payment.Status == PaymentStatuses.Refunded)
    throw new ApiException(409, "Payment has already been refunded.");
if (payment.Status != PaymentStatuses.Success)
    throw new ApiException(409, "Only a successful payment can be refunded.");

payment.Status = PaymentStatuses.Refunded;
await _repo.Update(payment);
```

- **Line explanation**: only a successful payment can be refunded; refunding twice conflicts.
- **C# concept**: ordered guard clauses.
- **Why**: refunding a pending/failed payment would create money from nothing.
- **If removed**: invalid refunds and repeated refunds.
- **Likely question**: "Does this update the booking?" — no; the booking is updated by the cancel flow.
  A direct refund leaves the booking Confirmed — a known limitation.
- **Spoken answer**: "Refund requires a successful, not-yet-refunded payment and only changes the
  payment state; the cancel flow updates the booking."

### L36. Transaction reference normalization

- **File / class / line**: `PaymentService/Services/PaymentService.cs`, `NormalizeTransactionRef`,
  202–210.

```csharp
var trimmed = transactionRef?.Trim();
if (string.IsNullOrEmpty(trimmed))
    return null;
if (trimmed.Length > 40)
    throw new ApiException(400, "TransactionRef cannot exceed 40 characters.");
return trimmed;
```

- **Line explanation**: trims, maps blank to null, enforces the column length.
- **C# concept**: null-conditional, early returns.
- **Why**: avoids a database truncation error and stores clean values.
- **If removed**: an over-long reference would throw at `SaveChanges` and become a 500.
- **Likely question**: "Why nullable?" — a payment attempt may have no reference.
- **Spoken answer**: "The transaction reference is optional, trimmed and limited to the column size."

### L37. PassengerDbContext configuration

- **File / class / line**: `PassengerService/Data/PassengerDbContext.cs`, `OnModelCreating`, 14–26.

```csharp
modelBuilder.Entity<Passenger>(entity =>
{
    entity.ToTable("Passenger");
    entity.HasKey(p => p.UserId);
    entity.Property(p => p.FullName).HasMaxLength(100).IsRequired();
    entity.Property(p => p.Email).HasMaxLength(100).IsRequired();
    entity.HasIndex(p => p.Email).IsUnique();
    entity.Property(p => p.PasswordHash).IsRequired();
    entity.Property(p => p.PasswordSalt).IsRequired();
    entity.Property(p => p.Role).HasMaxLength(20).IsRequired();
});
```

- **Line explanation**: singular table, key, lengths, required fields, unique email.
- **C# concept**: Fluent API with lambdas and chained calls.
- **Why**: schema matches the LLD and guards data even if the service check is bypassed.
- **If removed**: EF conventions would produce different column rules and no email uniqueness.
- **Likely question**: "Why not data annotations?" — this project deliberately uses Fluent API in one
  place per context.
- **Spoken answer**: "Each context configures its table, keys, lengths and indexes with the Fluent
  API; there are no data annotations."

### L38. ReservationDbContext relationships and checks

- **File / class / line**: `ReservationService/Data/ReservationDbContext.cs`, `OnModelCreating`, 17–68.

```csharp
entity.ToTable("Booking", table =>
{
    table.HasCheckConstraint("CK_Booking_PNR", "LEN([PNR]) > 0");
    table.HasCheckConstraint("CK_Booking_Class", "[Class] IN ('1A','2A','3A','SL','CC','2S','GEN')");
    table.HasCheckConstraint("CK_Booking_Stations", "[FromStation] <> [ToStation]");
    table.HasCheckConstraint("CK_Booking_Amount", "[Amount] > 0");
    table.HasCheckConstraint("CK_Booking_Status", "[Status] IN ('PendingPayment','Confirmed','PaymentFailed','Cancelled')");
});
entity.HasIndex(b => b.PNR).IsUnique();
entity.HasMany(b => b.BookingPassengers)
    .WithOne(p => p.Booking)
    .HasForeignKey(p => p.BookingId)
    .OnDelete(DeleteBehavior.Cascade);
...
entity.HasIndex(p => new { p.BookingId, p.SeatNo }).IsUnique();
```

- **Line explanation**: check constraints mirror business rules; PNR unique; one-to-many with cascade;
  seat unique inside a booking.
- **C# concept**: method-chaining, composite index, relationship configuration.
- **Why**: the database enforces invariants that application code might miss.
- **If removed**: invalid statuses/amounts could be written by any bug or manual SQL.
- **Likely question**: "Is seat unique across bookings?" — no; only within one booking. Cross-booking
  uniqueness is handled by the service lock and is a known limitation.
- **Spoken answer**: "Booking has database checks for status, amount, PNR, stations and class, a unique
  PNR, cascade to passengers, and seat uniqueness inside each booking."

### L39. PaymentDbContext

- **File / class / line**: `PaymentService/Data/PaymentDbContext.cs`, `OnModelCreating`, 14–35.

```csharp
entity.ToTable("Payment", table =>
{
    table.HasCheckConstraint("CK_Payment_BookingId", "[BookingId] > 0");
    table.HasCheckConstraint("CK_Payment_Amount", "[Amount] > 0");
    table.HasCheckConstraint("CK_Payment_Status", "[Status] IN ('Pending','Success','Failed','Refunded')");
});
entity.HasKey(p => p.PaymentId);
entity.Property(p => p.PaymentId).ValueGeneratedOnAdd();
entity.Property(p => p.BookingId).IsRequired();
entity.HasIndex(p => p.BookingId).IsUnique();
entity.Property(p => p.Amount).HasColumnType("decimal(10,2)").IsRequired();
```

- **Line explanation**: one payment per booking via unique index; money as `decimal(10,2)`; status
  limited by a check.
- **C# concept**: Fluent API chain, `HasColumnType` for precision.
- **Why**: prevents duplicate charges and invalid amounts.
- **If removed**: two payments could exist for one booking; money could be stored as a float.
- **Likely question**: "Why decimal not double?" — binary floating point cannot represent money exactly.
- **Spoken answer**: "Payment stores money as decimal(10,2), enforces positive amount and valid status,
  and allows only one payment per booking."

### L40. Booking aggregate with navigation

- **File / class / line**: `ReservationService/Models/Booking.cs`, 3–17.

```csharp
public class Booking
{
    public int BookingId { get; set; }
    public int UserId { get; set; }
    public int TrainId { get; set; }
    public string PNR { get; set; } = string.Empty;
    public string Class { get; set; } = string.Empty;
    public DateOnly JourneyDate { get; set; }
    public string FromStation { get; set; } = string.Empty;
    public string ToStation { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public string Status { get; set; } = BookingStatuses.PendingPayment;

    public List<BookingPassenger> BookingPassengers { get; set; } = new();
}
```

- **Line explanation**: scalar booking fields plus a navigation collection; default status is Pending.
- **C# concept**: auto-properties, collection initializer, non-null default.
- **Why**: booking and passengers are saved together as one aggregate.
- **If removed**: no ticket header or passenger list.
- **Likely question**: "Why is `TrainId` an int, not a navigation?" — the train is in another database.
- **Spoken answer**: "Booking holds the ticket header and a navigation list of passengers; TrainId and
  UserId are logical references, not physical foreign keys."

### L41. Strict mock registration test

- **File / class / line**: `Railway.Tests/AccountServiceTests.cs`, 28–60.

```csharp
_repo.Setup(r => r.GetByEmail("rohan@example.com")).ReturnsAsync((Passenger?)null);
_repo.Setup(r => r.Add(It.IsAny<Passenger>()))
    .Callback<Passenger>(p => { p.UserId = 2; saved = p; })
    .Returns(Task.CompletedTask);

var result = await _service.Register(new SignUpRequest { ... });

Assert.Multiple(() =>
{
    Assert.That(saved!.PasswordHash, Is.Not.Empty);
    Assert.That(_security.VerifyPassword("Rohan@1234", saved.PasswordHash, saved.PasswordSalt), Is.True);
});
```

- **Line explanation**: stubs only the calls the service should make; captures the saved entity;
  verifies hashing behaviour.
- **C# concept**: Moq `Setup`/`ReturnsAsync`/`Callback`, `Assert.Multiple`.
- **Why**: strict mocks fail on unexpected calls, proving the service takes the expected path.
- **If removed**: registration hashing and trimming would be unverified.
- **Likely question**: "Why `MockBehavior.Strict`?" — to catch accidental extra repository calls.
- **Spoken answer**: "The test configures exactly the expected repository calls and asserts the stored
  password is a verifiable hash."

### L42. Workflow test with call verification

- **File / class / line**: `Railway.Tests/ReservationBookingTests.cs`, 16–57.

```csharp
var result = await Service.BookTicket(request, 2);

Assert.That(result.Pnr, Does.Match(@"^PNR\d{15}$"));
Assert.That(result.Amount, Is.EqualTo(828.00m));
Assert.That(result.Status, Is.EqualTo(BookingStatuses.PendingPayment));

Train.Verify(c => c.ReduceSeats(It.Is<SeatRequestModel>(r => r.SeatCount == 2), PassengerToken), Times.Once);
Payment.Verify(c => c.Initiate(10, 828.00m, PassengerToken), Times.Once);
Train.Verify(c => c.RestoreSeats(It.IsAny<SeatRequestModel>(), It.IsAny<string?>()), Times.Never);
```

- **Line explanation**: asserts the result and the side effects; `Times.Never` proves no compensation
  ran on success.
- **C# concept**: Moq `Verify`, `It.Is<T>` matcher, regular-expression constraint.
- **Why**: outcome-only tests would miss wrong call order or a stray restore.
- **If removed**: a success path that restores seats would go unnoticed.
- **Likely question**: "Does this prove the HTTP endpoint works?" — no; it calls the service directly.
- **Spoken answer**: "The booking test checks the returned booking and verifies each downstream call
  happened exactly once, with no compensation on success."

### L43. Gateway integration test

- **File / class / line**: `Railway.Tests/GatewayForwardingTests.cs`, 94–119.

```csharp
using var request = new HttpRequestMessage(HttpMethod.Get, "/gateway/train/5");
request.Headers.TryAddWithoutValidation("Authorization", "Bearer phase6-token-value");
using var response = await _gateway.SendAsync(request);
var echo = await response.Content.ReadFromJsonAsync<Echo>(WebJson);
Assert.That(echo!.Authorization, Is.EqualTo("Bearer phase6-token-value"));

using var internalResponse = await _gateway.GetAsync("/internal/trains/1/bookings/exists");
Assert.That(internalResponse.StatusCode, Is.EqualTo(HttpStatusCode.NotFound));
```

- **Line explanation**: sends a request through the real gateway to a stub destination, checks header
  pass-through, and proves internal paths are unreachable.
- **C# concept**: `WebApplicationFactory`, `HttpRequestMessage`, JSON deserialisation.
- **Why**: forwarding behaviour and internal-route isolation are gateway-specific risks.
- **If removed**: a transform could accidentally drop `Authorization` or expose `/internal`.
- **Likely question**: "Is the destination the real TrainManagementService?" — no, a stub; the test is
  in-process and does not need the databases.
- **Spoken answer**: "We start the gateway in memory with a stub destination, verify tokens pass
  through unchanged and internal endpoints return 404."

---

# SECTION M — Design Decisions, Challenges, Limitations and Future Enhancements

### M1. Design decisions and the reasoning behind them

| Decision | Why | Alternative | Trade-off accepted |
|---|---|---|---|
| Four business services instead of one monolith | Each capability owns its data and can scale/deploy independently; matches the LLD | Single layered app | More projects, config, network calls |
| Database per service | No shared schema; each service can evolve independently | Shared DB | No joins/FKs across services; logical references |
| YARP gateway | One entry point, path centralisation, simple config-driven routing | Ocelot, NGINX, direct ports | Extra hop; gateway is a single point of failure |
| JWT issued only by PassengerService | One identity authority; services validate statelessly | Session cookies, central auth server | Key distribution across four services; no revocation |
| Roles Passenger/Admin | Simple authorization model matching the actors | Claims/permissions framework | Coarse-grained |
| PBKDF2-SHA256, 100k iterations | Slow hashing, salted, standard library | BCrypt/Argon2 | CPU cost per login; SHA256 not memory-hard |
| Repository interfaces | Testability, separation from EF Core | DbContext directly in services | Extra layer and mapping |
| Constructor DI | Explicit dependencies, testable | Service locator | Longer constructors |
| DTOs separate from entities | Stable API contracts, no overposting | Expose entities | Mapping code |
| Central exception middleware | Consistent error shape, thin controllers | try/catch per action | Two error shapes exist (middleware vs model binding) |
| REST + JSON | Standard, easy to test with Swagger/curl | gRPC, messaging | No built-in async messaging |
| NUnit + Moq | Simple, fast, well-known | xUnit, integration-only | Mocks do not prove real DB/HTTP |
| Swagger on services only | Minimal gateway; each service documents itself | Gateway-only docs | Four tabs to manage |
| SMTP best-effort | Email must not break booking | Transactional outbox | Delivery is not guaranteed |
| Simulated payment | No real gateway in a PoC | Stripe/Razorpay sandbox | Caller-supplied amount is not verified |

### M2. Genuine challenges (real problems met in this project)

1. **Seat race between two bookings**
   - Problem: two requests could read the same "last seat" and both reserve.
   - Why: separate read and write operations are not atomic.
   - How: a conditional SQL `UPDATE` (`TryReduceSeats`) plus a process-wide `SemaphoreSlim` for seat
     number assignment.
   - Files: `TrainRepo.cs:101-113`, `TicketService.cs:103-131`.
   - Learning: push the invariant into the database wherever possible.
   - Not fully solved: the semaphore is per process, so multi-instance deployment still needs a
     DB-level seat uniqueness constraint.

2. **Cross-service consistency without distributed transactions**
   - Problem: booking row, seat inventory and payment live in three databases.
   - Why: no shared transaction or two-phase commit.
   - How: strict ordering plus compensation — reduce seats, save booking, initiate payment; on
     failure mark PaymentFailed and restore seats.
   - Files: `TicketService.cs:88-157`, `RestoreSeatsStrictAsync` `:494-511`.
   - Learning: design explicit failure paths for every remote call.
   - Not fully solved: a crash between two steps can still leave a recoverable inconsistency; retries
     and reconciliation are future work.

3. **Callback security and ownership leaks**
   - Problem: a passenger could call the payment callback for their own booking, and duplicate checks
     could reveal another user's payment.
   - Why: the callback is an internal endpoint but shares the public controller.
   - How: require `X-Service-Key` with constant-time comparison; run ownership checks **before**
     duplicate checks and return 404 rather than 403.
   - Files: `TicketsController.cs:56-76`, `PaymentService.cs:42-45`, `:180-200`.
   - Learning: order of checks matters for both security and privacy.

4. **Duplicate email under concurrency**
   - Problem: two simultaneous registrations both pass the "email exists" query.
   - How: unique index plus `DbUpdateException` translation into the same 400 message.
   - Files: `PassengerDbContext.cs:22`, `AccountService.cs:60-67`.
   - Learning: the database must be the final arbiter of uniqueness.

5. **Deleting a train that has bookings, across databases**
   - Problem: no FK from `Booking.TrainId` to `Train`; cascade would destroy history.
   - How: internal Reservation endpoint checks bookings; if Reservation is unavailable, deletion fails
     safe with 500.
   - Files: `TrainService.cs:124-144`, `InternalController.cs`.
   - Learning: cross-service invariants need an explicit check, not a schema constraint.

6. **Keeping the payment record when the callback fails**
   - Problem: the customer's payment attempt really happened, but Reservation may not accept the
     update.
   - How: save payment first; on callback failure return a 500 that states the recorded status and
     that the booking was not updated.
   - Files: `PaymentService.cs:90-111`.
   - Learning: honesty in partial-failure messages is better than silent inconsistency.

7. **Configuration drift and documentation drift**
   - Problem: README/implementation notes aged faster than the code; earlier reports over-claimed
     test counts and callback behaviour.
   - How: this guide was rebuilt from the current source, and all counts were re-verified.
   - Learning: treat code as the source of truth; verify claims by running commands.

These are the real challenges. Do not claim that multi-instance locking, distributed transactions or
message-based reliability were solved — they were not.

### M3. Current limitations (honest list)

| Limitation | Detail | Impact |
|---|---|---|
| Placeholder JWT key in tracked config | Startup checks presence, not strength/placeholder value | Unsafe if used unchanged outside local dev |
| Empty tracked Admin password and service key | Must be supplied via user-secrets/environment; startup fails only for the service key | Admin missing or services refusing to start if not configured |
| Public ticket lookup | `GET /api/tickets/{pnr}` has no `[Authorize]` and no ownership check | Anyone with a PNR can read it |
| Internal endpoints use only JWT | `/internal/*` is not reachable via the gateway but is reachable directly on the service port by any authenticated user | Internal data exposure on a trusted network |
| Per-process seat lock | `SeatAssignmentLock` is a static semaphore in one process | Multi-instance deployment can duplicate seat numbers |
| No distributed transaction | Compensation, not atomicity | Crash windows can leave inconsistent state |
| Payment amount is caller-supplied | Not compared with the booking amount | A caller could initiate a payment for a different amount |
| Direct refund leaves booking Confirmed | Refund endpoint changes only the payment | Inconsistent state if used outside cancel flow |
| No refresh tokens/revocation | JWT valid until expiry (120 min default) | Stolen token usable until expiry |
| No rate limiting/lockout | Login and callback can be brute-forced | Weak against online guessing |
| HTTP only | No HTTPS configuration | Tokens sent in clear text outside localhost |
| No CORS | No browser frontend exists | A future frontend would need a policy |
| SMTP unverified | Delivery not tested end-to-end | Emails may silently fail (logged only) |
| `Booking.UserId`/`TrainId` unindexed | Only PK/PNR/seat indexes exist | Slower lookups at large scale |
| No booking window limit | Any future date accepted | Users can book far ahead |
| No pagination | "My tickets" returns all | Large responses over time |
| No health checks/metrics | Only a root string on the gateway | Harder operations monitoring |

### M4. Future enhancements

1. Browser frontend consuming the gateway (with a proper CORS policy).
2. Real payment gateway (Razorpay/Stripe sandbox) with webhook signature verification.
3. Refresh tokens, token revocation and short access-token lifetimes.
4. Password reset via time-limited email token.
5. Rate limiting and account lockout.
6. HTTPS everywhere and secret management (user-secrets locally, Key Vault/Secrets Manager deployed).
7. Distributed concurrency: DB unique index on seats per train/date or serializable transactions.
8. Cross-service consistency: outbox pattern, retries with idempotency keys, reconciliation job.
9. Resilience: Polly retries/circuit breakers for inter-service calls.
10. Observability: health checks, structured logs, metrics, tracing.
11. Containerisation and CI/CD (Docker, GitHub Actions, migrations on deploy).
12. Ownership enforcement on ticket reads, and internal-endpoint protection via a dedicated network or
    service identity.

---

# SECTION N — Cross-Questioning Bank (Q&A)

Answers are intentionally short. Where a scenario is imperfect, the **actual** behaviour is stated
first, then the **ideal** design.

### N1. Architecture and fundamentals

**Q1. What is this project in one sentence?**
An online railway reservation PoC built as four ASP.NET Core Web APIs behind a YARP gateway, with a
database per service, JWT authentication, a multi-step booking/payment/cancellation workflow, and an
NUnit test suite.

**Q2. Why microservices instead of a monolith?**
Independent data ownership and independent scaling/deployment. The trade-off is more network calls,
more configuration and no cross-service transactions. For this project size a monolith would also be
reasonable; microservices were chosen to match the LLD and to demonstrate service boundaries.

**Q3. Why exactly four services?**
They match four business capabilities: identity (Passenger), catalogue/inventory (TrainManagement),
ticket lifecycle (Reservation) and payment (Payment). Each has a clear owner of its data.

**Q4. What data does each service own?**
Passenger owns accounts. TrainManagement owns trains, stations, classes, fares and per-date seat
availability. Reservation owns bookings and passengers on bookings. Payment owns payments. The
gateway owns no data.

**Q5. Why a database per service?**
No shared schema, so services can evolve independently and a failure is contained. The cost is that
joins and foreign keys across services are impossible.

**Q6. How do services talk to each other?**
Synchronous HTTP with typed `HttpClient`s: Reservation → TrainManagement and Payment; Payment →
Reservation (ownership and callback); TrainManagement → Reservation (bookings-exist check). The
caller's `Authorization` header is forwarded.

**Q7. Why not let one service read another's database?**
That would create hidden coupling and break ownership. All cross-service access goes through APIs.

**Q8. Why is there a gateway?**
One stable public base URL and central routing. Clients call `/gateway/{capability}/...` instead of
remembering four ports.

**Q9. Why YARP?**
It is Microsoft's reverse proxy library, configuration-driven, and needs only two lines in
`Program.cs`. Alternatives: Ocelot, NGINX, Azure API Management.

**Q10. Does the gateway validate JWT?**
No. It forwards the `Authorization` header unchanged, and each service validates the token.

**Q11. Trace a booking request end to end.**
Client → gateway (optional) → Reservation `/api/tickets/book` → JWT/role check → validation → train
lookup → quote → seat reduce → booking save → payment initiate → email → 201.

**Q12. What is a logical reference?**
An id stored without a database foreign key, e.g. `Booking.TrainId` or `Payment.BookingId`. The
referenced row lives in another database, so integrity is enforced by service checks.

**Q13. Where is a booking linked to a train?**
`Booking.TrainId` is a logical reference. There is no FK; TrainManagement and Reservation are separate
databases.

**Q14. What happens if TrainManagementService is down during booking?**
The train lookup/quote/reduce call fails; Reservation returns an error (usually 500 mapped from a
downstream failure) and no booking is created. Because the failure happens before the booking save,
there is nothing to compensate.

**Q15. What if TrainManagementService is down during search?**
Train search itself is served by TrainManagementService; through the gateway the client gets a 502,
and a direct call simply fails to connect.

**Q16. What if TrainManagementService is down during cancellation?**
Seat restore is strict. The refund may already have succeeded, then cancellation aborts with 500
"seats could not be restored, booking was not cancelled". This is a real partial failure: money is
refunded but the booking stays Confirmed. Ideal: a retry/reconciliation job or a saga.

**Q17. What if ReservationService is down when an Admin deletes a train?**
The deletion check fails safe with 500: the train is not deleted because bookings cannot be ruled out.

**Q18. What if ReservationService is down during payment confirmation?**
Payment is saved first, then the callback fails, so Payment returns 500 stating the payment status and
that the booking was not updated. The booking stays PendingPayment. Ideal: retry the callback with an
idempotency key and reconcile.

### N2. Authentication, authorization and secrets

**Q19. Authentication vs authorization?**
Authentication proves who you are (valid JWT). Authorization decides what you may do (role, ownership,
service key).

**Q20. What are the three JWT parts?**
Header (algorithm/type), payload (claims), signature (HMAC over header+payload). They are Base64URL
encoded and separated by dots.

**Q21. What algorithm is used?**
HS256 — HMAC with SHA-256 and a shared symmetric key.

**Q22. Who issues tokens?**
Only PassengerService, in `SecurityHelper.CreateToken`, during login.

**Q23. Who validates tokens?**
All four services via `AddJwtBearer`. The gateway does not validate.

**Q24. Why must all services share the same key?**
HS256 validation recomputes the signature with the same secret. A different key means every token is
rejected with 401.

**Q25. Which claims are used?**
`UserId`, `Email`, `Role`. `RoleClaimType = "Role"` makes `[Authorize(Roles="Admin")]` work.

**Q26. What is `MapInboundClaims = false`?**
It stops the handler renaming claims (for example `role` → a long URI). Our custom claim names stay
exactly as issued.

**Q27. How long is a token valid?**
`Jwt:ExpiryMinutes`, defaulting to 120 minutes if missing or unparsable. There is no refresh token.

**Q28. What is clock skew?**
The default tolerance (about 5 minutes) for clock differences when checking expiry. Tests set it to
zero. It is not configured explicitly in production.

**Q29. What response does an expired token get?**
401 from the JWT middleware. The body is the framework's ProblemDetails, not the app's `{message}`.

**Q30. What if someone modifies the payload?**
The signature no longer matches → 401.

**Q31. What about the "alg: none" attack?**
The handler requires a signing key and validates the signature; unsigned tokens are rejected.

**Q32. 401 vs 403?**
401 = missing/invalid credentials, or a missing service key. 403 = authenticated but wrong role.

**Q33. Why do you return 404 for another user's booking instead of 403?**
To avoid confirming that the PNR exists. It is a privacy choice. 403 would leak existence.

**Q34. Can a passenger call the payment callback for their own booking?**
No — despite a valid Passenger token they lack `X-Service-Key`, so `UpdatePayment` returns 401 before
the service is called. Tested by `ReservationCallbackAuthTests`.

**Q35. Why a service key in addition to JWT?**
The callback is a machine-to-machine operation. A JWT proves a user; the key proves the calling
service. A passenger cannot forge a payment result.

**Q36. How is the service key compared?**
UTF-8 bytes, length check, `CryptographicOperations.FixedTimeEquals` — constant time.

**Q37. How are passwords stored?**
Never plain text. A random 16-byte salt and a PBKDF2-SHA256 hash with 100,000 iterations, 32 bytes
output.

**Q38. Why PBKDF2 and not SHA256?**
PBKDF2 is deliberately slow and salted, resisting brute force and rainbow tables. Plain SHA256 is too
fast.

**Q39. Why `FixedTimeEquals` for password verification?**
Normal comparison can return early, leaking how many bytes matched. Constant-time comparison removes
that timing signal.

**Q40. Why can't registration create an Admin?**
`Role` is hard-coded to `Passenger`. The only Admin is seeded at startup. Otherwise anyone could
self-promote.

**Q41. What happens to the Admin on restart?**
`AdminExists()` short-circuits seeding, so no duplicate is created.

**Q42. What if `Admin:Password` is missing?**
The seeder logs a warning and starts without an Admin. Admin-only operations then cannot be performed.

**Q43. Can an Admin book a ticket?**
No. `BookTicket` requires the Passenger role, so an Admin gets 403. In practice Admins manage trains
and fares; booking is a passenger action.

**Q44. Can an Admin confirm a payment?**
No — `confirm` requires Passenger. Admin can initiate/get/refund because those use `[Authorize]` plus
an Admin bypass for ownership. This asymmetry is a known design quirk.

**Q45. Is the public ticket endpoint protected?**
No. `GET /api/tickets/{pnr}` has no `[Authorize]` and no ownership check; knowing the PNR is enough.
This is a documented limitation.

**Q46. Are internal endpoints exposed through the gateway?**
No route matches `/internal/*`, verified by an integration test. They are reachable directly on port
5003 by any authenticated user, though.

**Q47. What is the biggest secret-handling weakness?**
Tracked config contains a placeholder JWT key, and startup checks only that the key exists, not that
it is strong or changed. Real deployments must override it.

### N3. Booking, payment, cancellation and concurrency

**Q48. List the booking steps in order.**
Validate → fetch train → resolve class/stations → check direction/run day → quote → reduce seats →
generate PNR → assign seats under lock → save booking → initiate payment → email → 201.

**Q49. Why quote before reducing seats?**
Pricing must succeed before inventory is touched. A quote failure then requires no compensation.

**Q50. Why reduce seats before saving the booking?**
It is the contention point. Doing it first avoids saving a booking that has no inventory. The cost is
that a later save failure needs a restore.

**Q51. What if saving the booking fails?**
The catch block logs, restores seats best-effort, and returns 500 "reserved seats were released".

**Q52. What if payment initiation fails?**
The booking is marked PaymentFailed, seats are restored, and a 500 explains both facts. The booking
remains visible for audit.

**Q53. Why not delete the booking instead?**
A booking id may already have been referenced, and a terminal PaymentFailed row preserves history.
Deletion would also hide the failure from support.

**Q54. How is the PNR generated?**
`"PNR" + yyMMddHHmmssfff` from local time. The unique index is the final collision guard.

**Q55. How are seats chosen?**
Lowest free `S1, S2, ...`, skipping seats already taken for that train/class/date.

**Q56. Two passengers try to book the last seat simultaneously. Actual?**
The conditional `UPDATE ... WHERE SeatsAvailable >= n` lets only one succeed; the other gets 409 "Not
enough seats". Seat numbers are also assigned under a process-wide semaphore.

**Q57. Is that concurrency-safe across multiple server instances?**
No. The semaphore is per process, and seat numbers are not unique across bookings in the database
(the index is `(BookingId, SeatNo)`). Ideal: a unique index on train/date/class/seat or a serializable
transaction.

**Q58. Two people register the same email simultaneously. Actual?**
Both may pass the pre-check, but the unique email index rejects one insert; `DbUpdateException` is
translated to the same 400 "already registered".

**Q59. Payment succeeds but the booking confirmation callback fails. Actual?**
Payment is recorded as Success; Payment returns 500 saying the booking was not updated. Booking stays
PendingPayment. Ideal: retry/reconcile, or a saga with an outbox.

**Q60. Payment fails after seats were reduced. Actual?**
The failure callback transitions PendingPayment → PaymentFailed and restores seats exactly once.
Repeating the failure callback does nothing else.

**Q61. Payment success callback arrives twice. Actual?**
The second call sees Confirmed and returns 200 with the current status; no duplicate email or state
change.

**Q62. Payment failure callback arrives twice. Actual?**
The second call sees PaymentFailed and returns 200; seats are not restored again.

**Q63. Cancel a Confirmed booking. Actual?**
Refund is called (a 409 means already refunded and is tolerated), then seats are restored strictly,
then the booking becomes Cancelled.

**Q64. Cancel a PendingPayment booking. Actual?**
Seats are restored strictly; there is no refund because nothing was captured.

**Q65. Cancel a PaymentFailed booking. Actual?**
Only the status changes to Cancelled; seats were already restored on failure.

**Q66. Cancel twice. Actual?**
409 "already cancelled".

**Q67. Cancel another passenger's booking. Actual?**
404 "Booking not found" — existence is hidden.

**Q68. What if the refund succeeds but seat restore fails during cancel?**
Cancellation aborts with 500; the booking stays Confirmed although money is refunded. Known partial
failure.

**Q69. What if a train with bookings is deleted?**
The guard returns 409. The check is cross-service because bookings live in ReservationDB.

**Q70. What if the train-deletion check service is unavailable?**
500 and no deletion — fail safe.

**Q71. Can a refund be called directly?**
Yes, by an authenticated owner (or Admin). It only changes the payment to Refunded; the booking stays
Confirmed. This is a documented inconsistency; the cancel flow is the intended path.

**Q72. Is the payment amount verified against the booking?**
No. Amount is caller-supplied in `Initiate` and only checked for `> 0`. Known limitation.

**Q73. Booking status machine?**
PendingPayment → Confirmed (success callback) or PaymentFailed (failure/payment-init failure);
PendingPayment or Confirmed or PaymentFailed → Cancelled. Cancelled is terminal.

**Q74. Payment status machine?**
Pending → Success or Failed; Success → Refunded. No transitions out of Refunded.

**Q75. Who owns each status?**
Reservation owns booking status. Payment owns payment status. Each service changes only its own row.

**Q76. Why keep BookingPassenger as a separate table?**
One booking has 1–6 passengers. Storing them in one row would violate 1NF and make seat/name handling
awkward. The separate table models a one-to-many relationship.

**Q77. Why not store passengers as JSON?**
A relational child table allows constraints, indexes and querying per passenger; JSON would hide the
structure from the database.

**Q78. Why is seat assignment not in the database?**
Seats are an application concept (`S1...Sn`), while inventory is a count. Only per-booking uniqueness
is enforced by the DB; cross-booking uniqueness is a service concern.

### N4. Data, EF Core and SQL

**Q79. What is an ORM?**
An Object-Relational Mapper translates C# objects to tables/rows and back. EF Core is the ORM here.

**Q80. What is a DbContext?**
The unit of work and gateway to the database: it holds DbSets, change tracking and the model
configuration.

**Q81. What is a DbSet?**
A queryable representation of a table, e.g. `DbSet<Booking> Bookings`.

**Q82. Fluent API vs data annotations?**
This project uses the Fluent API in `OnModelCreating` only — no data annotations.

**Q83. What does a migration contain?**
`Up` applies schema changes, `Down` reverts them, plus a model snapshot. `Database.Migrate()` applies
pending migrations at startup (outside Testing).

**Q84. What is the model snapshot?**
A file representing the current model, used to compute the next migration's differences.

**Q85. Why `AsNoTracking` for seat reads?**
The row is read after a conditional UPDATE; tracking could return a stale cached entity. No-tracking
queries always read fresh values and are cheaper.

**Q86. What does `ExecuteUpdateAsync` do?**
Runs a single SQL UPDATE without loading entities, so the predicate and change are atomic in the
database.

**Q87. How does change tracking work?**
EF tracks loaded entities; `SaveChangesAsync` generates INSERT/UPDATE/DELETE for changed ones.

**Q88. What is a navigation property?**
A reference to a related entity/collection, e.g. `Booking.BookingPassengers`. It expresses the model;
loading it requires `Include` or projection.

**Q89. Cascade delete here?**
Train → stations/classes/fares/availability and Booking → BookingPassengers. Bookings themselves are
guarded at the service level, not by cascade.

**Q90. List the unique indexes.**
Passenger.Email; Train.TrainNo; (TrainId, StopNumber); (TrainId, ClassCode); (TrainId, Class) on Fare;
(TrainId, JourneyDate, Class) on Availability; Booking.PNR; (BookingId, SeatNo); Payment.BookingId.

**Q91. Why is `Booking.UserId` not indexed?**
An omission. "My tickets" filters by user, so a large dataset would benefit from an index. Known
limitation.

**Q92. Why decimal for money?**
`decimal(10,2)` is exact for base-10 money; `double` is binary floating point and can produce
rounding errors.

**Q93. Why `DateOnly` for the journey date?**
A journey is a calendar date, not a timestamp; it also avoids time-zone drift.

**Q94. What is 1NF/2NF/3NF here?**
Atomic columns, no repeating passenger groups (separate table), and non-key columns depend only on
the key. Example of 3NF: fare multiplier is stored once per train/class, not repeated per booking.

**Q95. Why singular table names?**
They match the LLD (`Passenger`, `Booking`, `Payment`), even though DbSet names are plural.

**Q96. Is there referential integrity across services?**
No physical FK. `Booking.TrainId`, `Booking.UserId` and `Payment.BookingId` are logical references
checked by service logic.

**Q97. What if SQL Server is unavailable?**
Startup migration throws and the service does not start; at runtime, EF exceptions become 500
(generic message). The system cannot degrade gracefully without a database.

**Q98. Can a DbContext be a singleton?**
No. It is not thread-safe and tracks state. It is registered scoped, one per request.

### N5. HTTP, REST and errors

**Q99. What makes this API RESTful?**
Resource-oriented URLs, HTTP verbs for actions, JSON representations, stateless requests with tokens.

**Q100. PUT vs PATCH?**
PUT replaces with the full body; PATCH changes selected fields. Only PUT is implemented.

**Q101. Which operations are idempotent?**
GET; PUT updates; the payment callback for repeated outcomes; DELETE in state though not in response.
Cancel, initiate and seat changes are not idempotent.

**Q102. Why 201 vs 200?**
201 when a resource is created (register, book, add train/station/class/fare, initiate payment); 200
for successful reads/updates/actions.

**Q103. Where is 204 used?**
Only `DELETE /api/trains/{id}`.

**Q104. Why 409 so often?**
It represents state conflicts: duplicates, insufficient seats, already cancelled/refunded, payment
already exists. 400 is malformed/invalid input, 404 is missing/hidden.

**Q105. Why is the error body not always the same shape?**
`ApiException` and unexpected errors return `{ "message": ... }`; model-binding errors return
ProblemDetails; JWT failures return an empty 401 with a `WWW-Authenticate` header. Not unified.

**Q106. Why is the exception middleware first?**
It must wrap authentication, authorization, model binding and controllers so their exceptions are
translated. If it were after `UseAuthentication`, earlier failures would bypass it.

**Q107. Where does 502 come from?**
YARP when a cluster destination is unreachable. The four services never produce 502 themselves.

**Q108. What are the gateway route prefixes?**
`/gateway/passenger`, `/gateway/train`, `/gateway/fare`, `/gateway/seats`,
`/gateway/reservation`, `/gateway/payment`.

**Q109. Does Swagger exist on the gateway?**
No. Swashbuckle is referenced but Swagger is not registered there; only the four services expose it.

**Q110. What is CORS and is it configured?**
A browser cross-origin rule. Not configured, and not needed for Swagger (same origin) or
server-to-server calls. A separate browser frontend would require it.

**Q111. How is JSON formatted?**
`System.Text.Json` with camelCase by default. Statuses are strings, dates are ISO `yyyy-MM-dd` for
`DateOnly`.

### N6. Testing

**Q112. How many tests and what kinds?**
46 total: 43 unit, 1 gateway configuration, 2 in-process gateway integration. All pass in about two
seconds.

**Q113. Why mock instead of using a real database?**
Speed and determinism, and the ability to force failures (payment down, insufficient seats) that are
hard to reproduce live.

**Q114. Strict vs loose mocks?**
Account/Admin tests use strict mocks to catch unexpected calls. Reservation tests use loose mocks
because many collaborators are optional on a given path.

**Q115. What does a mock test not prove?**
Real SQL constraints, JWT middleware, real HTTP contracts, SMTP, and multi-process concurrency.

**Q116. What is AAA?**
Arrange (setup), Act (call), Assert (verify). Every test follows it.

**Q117. What does `Assert.Multiple` do?**
Runs all assertions and reports every failure, instead of stopping at the first.

**Q118. What is `Times.Never` used for?**
Proving an operation did not happen, e.g. no payment call when seats are insufficient, no restore on
success.

**Q119. How is the gateway tested without the real services?**
A stub Kestrel server echoes request data; gateway destinations are overridden via environment
variables; `WebApplicationFactory<ApiGatewayTestEntryPoint>` hosts the gateway.

**Q120. Are these tests live end-to-end tests?**
No, except the two gateway integration tests which are in-process. The full workflow was verified
manually through Swagger, not automated.

### N7. C#, OOP and async

**Q121. Encapsulation example?**
`TicketService` keeps collaborators private and exposes only `ITicketService`; validation helpers are
private so callers cannot bypass them.

**Q122. Abstraction example?**
`ITrainClient` hides HTTP details; `TicketService` depends on the contract, tests substitute a mock.

**Q123. Polymorphism example?**
The same `ITrainClient` call resolves to `TrainClient` in production and a Moq proxy in tests.

**Q124. Interface vs abstract class?**
Interfaces define contracts and allow multiple implementation; abstract classes share code/state.
Production uses interfaces; `ReservationTestBase` is the only abstract class, in tests.

**Q125. Why `readonly` fields?**
Dependencies are fixed at construction; reassignment would be a bug.

**Q126. Why is `SeatAssignmentLock` static?**
It must be shared by all requests in the process. A per-instance semaphore would lock nothing.

**Q127. What does `async/await` actually do?**
It frees the current thread while awaiting I/O and resumes when the operation completes.

**Q128. Does async create a thread?**
No. It may use an I/O completion thread to resume, but it does not start a thread per call.

**Q129. Why avoid `.Result`/`.Wait()`?**
They block threads and can deadlock; the codebase always awaits.

**Q130. Is the REST call asynchronous just because the C# is async?**
No. It is a synchronous request/response from the client's perspective; async C# only avoids blocking
server threads.

**Q131. What does `Task<T>` represent?**
Work that will produce a `T` later, with exceptions surfaced at the await.

### N8. Operations and final scenarios

**Q132. In what order should services start?**
SQL Server first, then Passenger (seeds Admin), TrainManagement, Reservation, Payment, then the
gateway. The business services do not require each other at startup, only at request time.

**Q133. What ports are used?**
Gateway 5000; Passenger 5001; TrainManagement 5002; Reservation 5003; Payment 5004.

**Q134. Where is Swagger?**
`http://localhost:5001/swagger` through `http://localhost:5004/swagger`. Not on 5000.

**Q135. What happens on first start?**
`Database.Migrate()` creates/updates each schema; Passenger also seeds the Admin if configured.

**Q136. What if the JWT key differs between services?**
Login succeeds, but every protected call in the mismatched service returns 401.

**Q137. What if the service key differs between Reservation and Payment?**
The callback returns 401; Payment reports a 500 after recording the payment.

**Q138. What if a port is already in use?**
The service fails to start with an address-in-use error; change the port in launch settings or stop the
conflicting process.

**Q139. Is there a health endpoint?**
Only the gateway root returns a string. There are no health checks or readiness probes.

**Q140. How do you check a service is running?**
Open its `/swagger` page, call a GET endpoint, or inspect `netstat -ano | findstr :5001` (and the other
ports).

**Q141. How would you demonstrate the full workflow in two minutes?**
Admin login → create train with stations/classes → add fare → passenger register/login → search →
quote → book two passengers → confirm payment → show Confirmed ticket → cancel → show refund and
restored seats.

**Q142. What is the single most important design idea to remember?**
Each service owns its data and communicates over HTTP; consistency is achieved by ordering and
compensation rather than distributed transactions.

---

# SECTION O — Windows Laptop Checklist for the Evaluation

### O1. Before you start (once)

1. **.NET SDK 10**
   ```bash
   dotnet --version
   dotnet --list-sdks
   ```
   You need a `10.x` SDK. The projects target `net10.0`.

2. **SQL Server Express** with a default instance named `SQLEXPRESS`, Windows authentication enabled.
   The tracked connection strings use:
   ```
   Server=.\SQLEXPRESS;Database=<name>;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True
   ```
   Databases: `PassengerDB`, `TrainDB`, `ReservationDB`, `PaymentDB`. You do **not** need to create
   them manually; startup migrations create them.

   Optional connectivity check (does not modify anything):
   ```bash
   sqlcmd -S .\SQLEXPRESS -E -Q "SELECT @@VERSION"
   ```

3. **Restore and build**
   ```bash
   dotnet restore OnlineRailwayReservationSystem.sln
   dotnet build OnlineRailwayReservationSystem.sln
   ```
   Expect 0 errors. Warnings should be reviewed, but the build must succeed.

4. **Free the ports** 5000–5004. Check:
   ```bash
   netstat -ano | findstr ":5000 :5001 :5002 :5003 :5004"
   ```
   Do not kill unknown processes without confirming what they are.

### O2. Required local secrets (values are NOT stored in the repository)

The tracked config has:
- `Admin:Password` = empty → Admin will **not** be seeded.
- `InternalAuth:ServiceKey` = empty in Reservation and Payment → those two services **refuse to start**.
- `Jwt:Key` = the same **tracked placeholder value** in all four (so local tokens validate across
  services; the value itself is not reproduced here).

Set local values **without editing tracked files**. Use user-secrets (recommended):

```bash
dotnet user-secrets init --project PassengerService
dotnet user-secrets set "Admin:Password" "<choose-a-local-admin-password>" --project PassengerService

dotnet user-secrets init --project ReservationService
dotnet user-secrets set "InternalAuth:ServiceKey" "<choose-a-local-service-key>" --project ReservationService

dotnet user-secrets init --project PaymentService
dotnet user-secrets set "InternalAuth:ServiceKey" "<choose-a-local-service-key>" --project PaymentService
```

Use the **same** service key in Reservation and Payment. Or use environment variables in the same
terminal that starts the process:

```text
Admin__Password=<...>
InternalAuth__ServiceKey=<...>
```

The Admin password is not checked by the registration strength validator, but choose a strong value
anyway; the seeder hashes it with the same PBKDF2 path.

**Important:** the Admin is seeded only if no Admin exists. If an Admin row already exists with a
different password, changing `Admin:Password` will not update it. Do not reset the database during the
evaluation; either use the existing local Admin password or accept that Admin login will fail.

### O3. Start the five applications

Use five terminals (order matters only for the first run):

```bash
dotnet run --project PassengerService          # 5001
dotnet run --project TrainManagementService    # 5002
dotnet run --project ReservationService        # 5003
dotnet run --project PaymentService            # 5004
dotnet run --project ApiGateway                # 5000
```

On first start, each service runs `Database.Migrate()`. Passenger also seeds the Admin.

### O4. URLs

| App | URL |
|---|---|
| Gateway | `http://localhost:5000/` (root returns a string) |
| Passenger Swagger | `http://localhost:5001/swagger` |
| Train Swagger | `http://localhost:5002/swagger` |
| Reservation Swagger | `http://localhost:5003/swagger` |
| Payment Swagger | `http://localhost:5004/swagger` |

The gateway has **no Swagger UI**.

### O5. Test command

```bash
dotnet test Railway.Tests/Railway.Tests.csproj
```

Expected: `Passed: 46, Failed: 0, Skipped: 0`.

### O6. Suggested demo sequence

1. Passenger Swagger: register a passenger.
2. Passenger Swagger: login passenger; copy token.
3. Passenger Swagger: login Admin (configured email + local password); copy token.
4. Train Swagger: authorize with Admin token; create train, stations, class, fare.
5. Train Swagger: search and quote (passenger token).
6. Reservation Swagger: book two passengers (passenger token).
7. Payment Swagger: confirm success (passenger token).
8. Reservation Swagger: view ticket, confirm status.
9. Reservation Swagger: cancel (refund + seat restore).
10. Payment/Train Swagger: verify payment Refunded and seats restored.

Full JSON for every step is in Section G3.

### O7. Common startup/runtime errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Startup exception "InternalAuth:ServiceKey is missing" | Reservation or Payment has no key | Set the local secret/env var |
| Admin login 401 | Admin not seeded (empty password) or existing Admin has a different password | Configure the password before first run, or use the existing one |
| 401 on every protected call | JWT key differs between services, or token expired | Keep the same key in all four; log in again |
| 403 on a train write | Passenger token used | Use the Admin token |
| 500 on payment ownership | ReservationService not running | Start 5003 |
| 502 through gateway | Destination service not running or wrong port | Start the service; check its port |
| "Cannot open database" | SQL Express missing/stopped, or Windows auth issue | Start the service, verify instance name |
| Port already in use | Another process holds 5000–5004 | Find the owner with `netstat -ano`, stop only if safe, or change the launch port |
| Email not received | No local SMTP on `localhost:25` | Expected; email is best-effort and logged |
| Callback 401 | Missing/wrong `X-Service-Key` | Use the same configured key; call via Payment, not by hand |
| Gateway 404 on `/internal/...` | By design | Internal endpoints are not routed |
| Migration error on startup | DB schema drift or permissions | Do **not** drop the DB; inspect the error and apply the missing migration |

### O8. Verify what is running

- `http://localhost:500X/swagger` loads.
- `netstat -ano | findstr :500X` shows a listener.
- Gateway root `http://localhost:5000/` returns "Railway Reservation API Gateway".
- A simple anonymous GET such as `http://localhost:5002/api/trains` returns 200.

Do not reset, drop or recreate databases unless the user explicitly asks.

---

# SECTION P — Last-Minute Revision

### P1. Priority study plan

**P0 — must know cold (tonight, 90 minutes)**
1. Architecture diagram and the four service responsibilities.
2. Booking sequence and every compensation path.
3. JWT: issue, validate, claims, 401 vs 403, service key.
4. Password hashing parameters and why.
5. Cancellation rules per status.
6. 46 tests: kinds and what they do not prove.
7. Ports, DBs, Swagger URLs, configuration needed to start.

**P1 — should know (tonight, 60 minutes)**
8. EF Core: DbContext, migrations, Fluent API, check/unique constraints.
9. Middleware order and the two error shapes.
10. DI lifetimes and typed clients.
11. Gateway routes/transforms and internal-endpoint isolation.
12. The hard failure scenarios (payment/confirm/restore).

**P2 — nice to know (tomorrow morning, 20 minutes)**
13. OOP/C# keyword mapping and async explanation.
14. Fibonacci practice.
15. Full API table and negative checklist.
16. Limitations and future enhancements.

### P2. Top 30 questions with one-line answers

1. Four services? Passenger, TrainManagement, Reservation, Payment.
2. Ports? 5001–5004; gateway 5000.
3. Databases? PassengerDB, TrainDB, ReservationDB, PaymentDB.
4. Gateway library? YARP 2.3.0, config-driven.
5. Does the gateway authorize? No; services do.
6. Who issues JWT? PassengerService only.
7. Algorithm/expiry? HS256; 120 minutes by default.
8. Claims? UserId, Email, Role.
9. 401 vs 403? No/invalid credentials vs wrong role.
10. Why 404 for others' bookings? Privacy; hide existence.
11. Password storage? PBKDF2-SHA256, 100k iterations, 16-byte salt, 32-byte hash.
12. Why constant-time compare? Avoid timing leaks.
13. Booking order? Validate → quote → reduce seats → save → initiate payment → email.
14. Last-seat race? Conditional SQL UPDATE; one request gets 409.
15. Cross-instance safety? Not guaranteed; process semaphore only.
16. Save failure after reduce? Seats restored, 500.
17. Payment initiation failure? Booking PaymentFailed, seats restored, 500.
18. Payment success but callback fails? Payment Success saved, 500, booking Pending.
19. Repeated success callback? 200, no side effects.
20. Repeated failure callback? 200, no second restore.
21. Cancel Confirmed? Refund (409 tolerated) + restore + Cancelled.
22. Cancel Pending? Restore + Cancelled.
23. Cancel Failed? Cancelled only.
24. Cancel twice? 409.
25. Refund rules? Only Success, not already Refunded.
26. Delete train with bookings? 409, checked via Reservation internal API.
27. Payment ownership source? Reservation `/internal/bookings/{id}/owner`.
28. Why service key? Prove the callback comes from a service, not a user.
29. Tests? 46 (43 unit, 1 config, 2 in-process gateway); all pass in ~2s.
30. What tests don't prove? Real DB/JWT/SMTP/multi-process behaviour.

### P3. One-page summaries

**Architecture**
Five processes; four own data, one routes. Client → gateway → service. Service → service over typed
HTTP with forwarded JWT. No shared DB, no distributed transaction; ordering + compensation.

**JWT/security**
Passenger issues HS256 with UserId/Email/Role. All services validate issuer, audience, signature,
lifetime; roles come from the `Role` claim. Admin endpoints require Admin; booking requires Passenger.
Ownership checks return 404. Callback also needs constant-time `X-Service-Key`. Passwords are salted
PBKDF2.

**Exceptions/middleware**
`ExceptionMiddleware` first in the pipeline. `ApiException` → its status + `{message}`. Anything else
→ logged 500 + generic `{message}`. Model binding → ProblemDetails; JWT → empty 401. Not one shape.

**DI/EF Core**
Constructor injection, interfaces, scoped services/repos, scoped DbContext, typed HttpClient via
factory, `IHttpContextAccessor`. Fluent API configures tables/keys/indexes/checks; migrations run at
startup; `AsNoTracking` for fresh seat reads; `ExecuteUpdateAsync` for atomic seat changes.

**Testing/Swagger**
46 fast mocked/config/in-process tests; no live DB. Swagger is on each service only; bearer token via
Authorize. Gateway paths are `/gateway/{capability}/...`.

### P4. Files to open if asked to show code

- `ReservationService/Services/TicketService.cs` — booking, cancel, callback.
- `TrainManagementService/Services/TrainService.cs` — validation, search, quote, seats.
- `TrainManagementService/Repositories/TrainRepo.cs` — atomic seat UPDATEs.
- `PassengerService/Services/AccountService.cs` and `Helpers/SecurityHelper.cs` — auth.
- `ReservationService/Controllers/TicketsController.cs` — roles + service key.
- `PaymentService/Services/PaymentService.cs` — ownership, confirm, refund.
- `ReservationService/Data/ReservationDbContext.cs` and `PaymentService/Data/PaymentDbContext.cs`.
- `ApiGateway/Program.cs` + `ApiGateway/appsettings.json`.
- `Railway.Tests/ReservationBookingTests.cs` and `Railway.Tests/ReservationCallbackAuthTests.cs`.

### P5. Important numbers

| Item | Value |
|---|---|
| Services / gateway | 4 + 1 |
| Ports | 5000–5004 |
| Databases / tables | 4 / 9 |
| Gateway routes / clusters | 6 / 4 |
| Class codes | 1A, 2A, 3A, SL, CC, 2S, GEN |
| Passengers per booking | 1–6 |
| PNR format | `PNR` + 15 digits |
| JWT expiry | 120 min default |
| PBKDF2 | 100,000 iterations, SHA256, 16-byte salt, 32-byte hash |
| Typed client timeout | 10 s |
| Tests | 46 (43 unit, 1 config, 2 gateway integration) |
| Booking statuses | PendingPayment, Confirmed, PaymentFailed, Cancelled |
| Payment statuses | Pending, Success, Failed, Refunded |

### P6. The full flow in ten lines

1. Admin logs in and creates train, stations, classes and fares.
2. Passenger registers and logs in.
3. Passenger searches; TrainManagement filters by run day and returns seat counts.
4. Passenger requests a quote; fare = distance × base × multiplier, rounded.
5. Passenger books; Reservation validates and calls TrainManagement to reduce seats.
6. Reservation assigns seats, saves the booking (PendingPayment), calls Payment to initiate.
7. Passenger confirms in Payment; Payment saves Success/Failed and calls the Reservation callback.
8. Reservation becomes Confirmed or PaymentFailed (restoring seats on failure).
9. Cancellation refunds when needed, restores seats strictly, marks Cancelled.
10. Every service validates the same JWT; the callback also verifies the service key.

### P7. Two-minute final explanation (spoken)

> "This is an online railway reservation system built as four ASP.NET Core Web APIs — Passenger,
> TrainManagement, Reservation and Payment — behind a YARP gateway, with one SQL Server database per
> service. PassengerService is the identity authority: it registers passengers, seeds one Admin,
> hashes passwords with PBKDF2 and issues HS256 JWTs carrying UserId, Email and Role. Every service
> validates the same token and enforces roles, and ownership checks return 404 so other users' data is
> not revealed.
>
> The booking workflow is the core. Reservation validates the request, fetches the train and quote from
> TrainManagement, reduces seats with a conditional SQL update, assigns seat numbers under a lock,
> saves the booking as PendingPayment and initiates a payment. If payment cannot start, the booking is
> marked PaymentFailed and the seats are restored. Payment confirmation is stored first and then sent
> to Reservation through a callback that requires both the passenger's token and a shared service key;
> the callback is idempotent, so retries cannot restore seats twice. Cancellation behaves differently
> per status: confirmed bookings are refunded and restored, pending bookings only restore, failed
> bookings only cancel.
>
> There is no distributed transaction; consistency comes from explicit ordering and compensation, and
> the known gaps — per-process seat locking, unverified payment amount, no refresh tokens — are
> documented rather than hidden. The system has Swagger on each service, 46 automated tests that all
> pass, and a manual end-to-end workflow verified through Swagger."

### P8. Tonight / tomorrow schedule

- **Tonight 0:00–1:30 (P0)**: architecture, booking sequence, JWT/security, cancellation rules.
- **Tonight 1:30–2:30 (P1)**: EF Core, middleware, DI, gateway, failure scenarios.
- **Tomorrow 20 minutes (P2)**: skim API table, negative checklist, limitations.
- **Tomorrow 10 minutes**: rehearse the two-minute explanation aloud once.
- **Before the demo**: confirm secrets are set, SQL Express is running, ports are free, build passes,
  tests pass.

---

# VERIFICATION SUMMARY

### Files inspected (read-only)

- **Solution and docs**: `OnlineRailwayReservationSystem.sln`, `README.md`,
  `IMPLEMENTATION_PROGRESS.md`, `DEMO_GUIDE.md`, `ReservationService/ReservationService.http`.
- **PassengerService**: `Program.cs`, `Controllers/AccountController.cs`,
  `Services/AccountService.cs`, `Repositories/PassengerRepo.cs`, `Helpers/SecurityHelper.cs`,
  `Helpers/AdminSeeder.cs`, `Helpers/ApiException.cs`, `Helpers/ExceptionMiddleware.cs`,
  `Models/Passenger.cs`, `Data/PassengerDbContext.cs`, `Data/PassengerDbContextFactory.cs`, DTOs,
  `appsettings.json`, `appsettings.Development.json`, `launchSettings.json`, csproj.
- **TrainManagementService**: `Program.cs`, `Services/TrainService.cs`, `Repositories/TrainRepo.cs`,
  `Controllers/TrainsController.cs`, `Controllers/FareController.cs`, `Controllers/SeatsController.cs`,
  `Clients/ReservationClient.cs`, models, `Data/TrainDbContext.cs`, DTOs, config, csproj.
- **ReservationService**: `Program.cs`, `Services/TicketService.cs`,
  `Controllers/TicketsController.cs`, `Controllers/InternalController.cs`, `Clients/PaymentClient.cs`,
  `Clients/TrainClient.cs`, `Clients/HttpClientHelpers.cs`, `Clients/DownstreamServiceException.cs`,
  `Repositories/BookingRepo.cs`, `Helpers/EmailSender.cs`, `Helpers/UserClaims.cs`,
  `Helpers/ApiException.cs`, `Helpers/ExceptionMiddleware.cs`, models, `Data/ReservationDbContext.cs`,
  DTOs, config, csproj.
- **PaymentService**: `Program.cs`, `Services/PaymentService.cs`,
  `Controllers/PaymentsController.cs`, `Repositories/PaymentRepo.cs`, `Clients/ReservationClient.cs`,
  models, `Data/PaymentDbContext.cs`, DTOs, config, csproj.
- **ApiGateway**: `Program.cs`, `appsettings.json`, `launchSettings.json`,
  `ApiGatewayTestEntryPoint.cs`, csproj.
- **Railway.Tests**: all 14 `.cs` files and the csproj.

### LLD and diagrams

- No original `.docx`/`.pdf` LLD exists in the repository. The available LLD is
  `_lld_extract.txt` (21 extracted pages, v1.0, dated 20/11/2026, author Atharv Kadam), with rendered
  figures under `.lld_work/figs/`.
- Diagrams present and explained in Section B2: overall/system architecture, use case, ER, database
  schema, class diagram, and three sequence diagrams (booking, payment confirmation, cancellation).
- Diagrams **not present** and therefore not invented: data-flow diagram (DFD), component diagram,
  activity diagram.

### Test count and result

- Command run: `dotnet test Railway.Tests/Railway.Tests.csproj`.
- Result on 2026-11-27: **46 passed, 0 failed, 0 skipped, 46 total, ~2 s**.
- Kind: 43 unit, 1 gateway configuration, 2 in-process gateway integration. These are **not** live
  database or live multi-service end-to-end tests.

### Information that could not be verified

- Live state of the four SQL databases (not queried during this documentation pass).
- SMTP delivery (no mail server; email is best-effort).
- Multi-instance concurrency behaviour (no multi-instance deployment).
- Actual ports being free or services running during inspection.
- Secret values (deliberately not read beyond confirming they are empty/placeholders).

### Documentation-vs-code differences found

- `IMPLEMENTATION_PROGRESS.md` claims **338 automated tests**; the current repository contains **46**
  test cases. This guide uses the verified current count.
- Earlier project notes suggested the payment callback was accept-any-authenticated-user; the current
  code requires `X-Service-Key` (`TicketsController.cs:60-61`).
- `ReservationService.http` does not send `X-Service-Key`, so its callback request would now receive
  401 unless the header is added.
- The LLD specified test cases TC-01..TC-18; the repository has 46 NUnit cases covering more paths
  (and some LLD behaviours were refined, e.g. per-status cancellation).
- Internal endpoints and the service-key requirement are implementation additions not described in
  the LLD.
- `Payment.Amount` is caller-supplied and is not compared with the booking amount.
- The tracked JWT key is a placeholder; startup checks presence only.
- Table names are singular (`Passenger`, `Train`, `Payment`) while DbSet names are plural.

### Requirement coverage check

- **A**: self-intro, 30-s/2-min intros, problem, objectives, actors, features, stack, microservices,
  SOLID, diagram, YARP. ✔
- **B**: HLD/LLD, diagrams (and absent ones), FR/NFR mapping, all DBs/tables/keys/constraints,
  normalization, EF Core, conceptual DELETE/TRUNCATE/DROP. ✔
- **C**: startup, all five `Program.cs`, full request paths, registration/login/admin/passenger
  workflows, sync/async, typed clients, every inter-service path with sequences. ✔
- **D**: DI concepts, lifetimes, resolution chain, repository rationale. ✔
- **E**: JWT/security in depth, password security, limitations, latest fixes. ✔
- **F**: exceptions/middleware and three full flows. ✔
- **G**: Swagger/OpenAPI, full API table, 18-step demo, negative checks. ✔
- **H**: every implemented validation, validation types, negative checklist. ✔
- **I**: testing concepts, tools, 46-test inventory, line-by-line tests, actual result, limits. ✔
- **J**: OOP, keywords, async, Fibonacci. ✔
- **K**: API/REST/HTTP/JSON/controllers/verbs/idempotency/status codes/CORS. ✔
- **L**: 43 snippets with the 10 required explanation points. ✔
- **M**: design decisions, genuine challenges, limitations, future enhancements. ✔
- **N**: 142 cross-questions including all requested hard scenarios, with actual vs ideal behaviour. ✔
- **O**: Windows evaluation checklist, secrets without values, commands, errors. ✔
- **P**: priority plan, top 30, five summaries, files, numbers, short flow, two-minute script. ✔

No application code, tests, configuration, schema or architecture was modified to produce this
document. No secret values are included. The only files created by this effort are this guide, the
`Project_Study_Guide/` folder and `.lld_work/` (LLD extraction artifacts).
