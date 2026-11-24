# 01 - Complete Folder and File Structure

This inventory covers the tracked source files. Build output (`bin/`, `obj/`) is
excluded because it is generated. Migration `*.Designer.cs` and model snapshot
files are listed as generated migration metadata, not hand-written business
code.

## 1. Repository root

| File | Purpose | If removed |
|---|---|---|
| `OnlineRailwayReservationSystem.sln` | Groups the five applications and the test project so `dotnet build` and `dotnet test` can run at the root. | Each project must be built separately; IDE/CLI solution commands stop working. |
| `README.md` | Setup, secrets, migrations, gateway routes and demo sequence. Some security statements are stale; see section 10. | Onboarding and setup instructions are lost. The code still runs. |
| `DEMO_GUIDE.md` | Detailed demo with expected results, guard checks and negative cases. | The demo becomes harder to repeat. No runtime effect. |
| `IMPLEMENTATION_PROGRESS.md` | Phase history, live verification notes, limitations. Its test count (338) and two security statements are stale; see section 10. | Historical evidence is lost. No runtime effect. |
| `.config/dotnet-tools.json` | Pins local `dotnet-ef` 10.0.15 with `rollForward: false`. | `dotnet tool restore` cannot reproduce the same EF CLI; migrations may fail if a different tool is used. |
| `.gitignore` | Keeps build output and local files out of Git. | Generated files can be committed accidentally. |
| `Project_Study_Guide/` | This documentation set. | No runtime effect. |

## 2. PassengerService (port 5001, PassengerDB)

| File | Contents | Why it exists | Used by / workflow | If removed |
|---|---|---|---|---|
| `Program.cs` | Builder, controllers, Swagger with Bearer scheme, `PassengerDbContext`, JWT validation, DI registrations, middleware order, `Database.Migrate()`, `AdminSeeder.SeedAdmin()`. | Composition root. | Startup only. | Application cannot start. |
| `Controllers/AccountController.cs` | `[Route("api/account")]`; `Register` returns 201 `{message,userId,role}`; `Login` returns 200 `SignInResponse`. | HTTP boundary for identity. | Gateway `/gateway/passenger/register` and `/login`. | No registration or login endpoint. |
| `Services/AccountService.cs` | `IAccountService`; `Register` validation + hashing + duplicate handling; `Login` credential check + token. | Business rules for identity, independent of HTTP. | Controller. | Controllers would need business logic; tests lose the service seam. |
| `Repositories/PassengerRepo.cs` | `IPassengerRepo`; `GetByEmail` (case-insensitive), `Add`, `AdminExists`. | Isolates EF Core queries. | `AccountService`, `AdminSeeder`. | Account logic must talk to `DbContext` directly. |
| `Models/Passenger.cs` | Entity: `UserId`, `FullName`, `Email`, `PasswordHash`, `PasswordSalt`, `Role`. | One table for Admins and Passengers. | DbContext, repo, services. | No persistence model. |
| `Helpers/SecurityHelper.cs` | `HashPassword`, `VerifyPassword`, `CreateToken`, `IsValidEmail`, `IsStrongPassword`. | Centralizes cryptography and token creation. | AccountService, AdminSeeder, Program. | Security rules would be duplicated or missing. |
| `Helpers/AdminSeeder.cs` | Seeds one Admin when no Admin exists and configuration is present. | Initial privileged account without a public Admin registration API. | Startup, `AdminSeederTests`. | No Admin can exist after a fresh database (unless inserted manually). |
| `Helpers/ApiException.cs` | Custom exception with `StatusCode`. | Business errors carry their HTTP status. | All services (each has a copy), middleware. | Middleware cannot distinguish expected errors from unexpected ones. |
| `Helpers/ExceptionMiddleware.cs` | Catches `ApiException` and unknown exceptions; writes `{message}` JSON. | Consistent error contract and no stack traces to clients. | Registered first in `Program.cs`. | Unhandled 500s and inconsistent bodies. |
| `Data/PassengerDbContext.cs` | `DbSet<Passenger>`, table name, key, max lengths, unique email index. | EF Core mapping. | Repo, migrations. | No database access. |
| `Data/PassengerDbContextFactory.cs` | `IDesignTimeDbContextFactory` reading configuration. | Lets `dotnet ef` create a context at design time. | EF CLI only. | `dotnet ef` commands need a startup project workaround. |
| `DTOs/SignUpRequest.cs` | `FullName`, `Email`, `Password`. | Request contract, separate from entity. | Register endpoint. | API contract disappears. |
| `DTOs/SignInRequest.cs` | `Email`, `Password`. | Login request contract. | Login endpoint. | Same. |
| `DTOs/SignInResponse.cs` | `Message`, `Token`, `UserId`, `Role`. | Login response contract. | Login endpoint. | Same. |
| `Migrations/20261121200419_InitialCreate.cs` | Creates `Passenger` with unique email index. | Reproducible schema. | `dotnet ef database update`, startup migrate. | Fresh DB cannot be created. |
| `Migrations/20261121200419_InitialCreate.Designer.cs`, `PassengerDbContextModelSnapshot.cs` | Generated metadata for the migration. | EF tracking of the model. | EF tooling. | Migrations become inconsistent; do not edit by hand. |
| `appsettings.json` | Connection string placeholder alias, JWT placeholder key, issuer/audience/expiry, Admin name/email, empty password. | Non-secret defaults. | Configuration. | Service cannot read required settings. |
| `appsettings.Development.json` | Logging levels only. | Development verbosity. | Development run. | Only logging changes. |
| `Properties/launchSettings.json` | Port 5001, `ASPNETCORE_ENVIRONMENT=Development`, Swagger launch. | Local run profile; Development enables user-secrets. | `dotnet run`. | Wrong port and user-secrets not loaded. |
| `PassengerService.csproj` | `net10.0`, nullable, implicit usings, user-secrets id, JWT/EF/Swagger packages. | Project definition. | Build. | Project cannot build. |
| `PassengerService.http` | Sample register/login requests. | Manual testing. | VS Code REST client. | Convenience only. |

## 3. TrainManagementService (port 5002, TrainDB)

| File | Contents | Why it exists | Used by / workflow | If removed |
|---|---|---|---|---|
| `Program.cs` | DI for `ITrainRepo`, `ITrainService`, `IHttpContextAccessor`; typed `IReservationClient` with base URL and 10 s timeout; JWT; migration. | Composition root. | Startup. | Service cannot start. |
| `Controllers/TrainsController.cs` | Public GET list/search/by-id; Admin POST/PUT/DELETE; Admin POST stations, PUT station, POST classes. | HTTP boundary for train master data. | Gateway train routes, booking lookup. | No train APIs. |
| `Controllers/FareController.cs` | Admin POST/PUT fare; authenticated POST quote. | Fare management and quotation. | Gateway fare routes, ReservationService quote. | No fare or quote API. |
| `Controllers/SeatsController.cs` | Public POST check; authenticated POST reduce/restore. | Seat inventory API. | Search, ReservationService seat calls. | No availability or seat mutation. |
| `Services/TrainService.cs` | All train rules: normalization, validation, duplicate checks, search, run days, quote formula, seat validation and lazy availability creation. | Core domain logic. | Controllers, `TrainServiceTests`. | Controllers become empty or logic moves into them. |
| `Repositories/TrainRepo.cs` | Generic add/update/delete; includes; fare/seat queries; conditional `ExecuteUpdateAsync` seat updates; train number existence. | Data access and concurrency guard. | TrainService. | EF queries leak into the service. |
| `Models/Train.cs` | Train header + navigation collections. | Persistent train. | DbContext, mapper. | No train entity. |
| `Models/Station.cs` | Stop number, distance, arrival/departure. | Route definition. | Search, quote, booking checks. | No route. |
| `Models/TrainClass.cs` | Class code and seat capacity. | Defines which classes exist and their capacity. | Search, availability creation, booking checks. | No classes. |
| `Models/Fare.cs` | Base fare and class multiplier. | Pricing. | Quote. | No pricing. |
| `Models/Availability.cs` | Per train/date/class total and available seats. | Mutable daily inventory. | Search, reduce/restore. | No seat counts. |
| `Data/TrainDbContext.cs` | Five `DbSet`s, cascade relationships, unique indexes, 13 check constraints. | EF mapping and defense in depth. | Repo, migrations. | No DB access or constraints. |
| `Data/TrainDbContextFactory.cs` | Design-time factory. | EF CLI support. | EF tooling. | Migrations harder to run. |
| `DTOs/TrainDto.cs` | Train request/response; optional nested stations/classes for creation. | API contract. | TrainsController, mapper. | Contract missing. |
| `DTOs/StationDto.cs` | Station contract. | Same. | Station actions. | Same. |
| `DTOs/ClassDto.cs` | Class contract. | Same. | Class action. | Same. |
| `DTOs/FareDto.cs` | Fare contract. | Same. | Fare actions. | Same. |
| `DTOs/QuoteRequest.cs` | `QuoteRequest` and `QuoteResult`. | Quote contract. | Quote endpoint/client. | Quote impossible. |
| `DTOs/SeatRequest.cs` | Train, class, date, count. | Seat mutation contract. | SeatsController/client. | Seat API missing. |
| `DTOs/SeatAvailabilityResult.cs` | Result with total and available. | Seat response contract. | Seats endpoints. | Same. |
| `DTOs/TrainSearchItem.cs` | Search result plus per-class seat list. | Search contract. | Search endpoint. | Same. |
| `Clients/ReservationClient.cs` | `IReservationClient.HasBookingsForTrain`; calls `GET /internal/trains/{id}/bookings/exists`; wraps failures in `ReservationServiceUnavailableException`. | Train deletion must respect reservation history without reading ReservationDB. | `DeleteTrain`. | Deletion cannot safely check bookings. |
| `Helpers/ApiException.cs`, `Helpers/ExceptionMiddleware.cs` | Same pattern as PassengerService. | Consistent errors. | Service. | Inconsistent errors. |
| `Migrations/20261121200424_InitialCreate.cs` | Initial five-table schema. | Schema baseline. | EF migration. | Fresh DB not reproducible. |
| `Migrations/20261122092242_AddTrainCheckConstraints.cs` | Adds the 13 check constraints. | Database-level validation. | EF migration. | Constraints absent. |
| Designer/snapshot files | Generated migration metadata. | EF tracking. | EF tooling. | Do not edit. |
| `appsettings.json` | Connection alias, JWT placeholder, `ServiceUrls:ReservationService`, logging. | Non-secret config. | Startup. | Service cannot resolve dependencies. |
| `appsettings.Development.json` | Logging only. | Local verbosity. | Development. | Logging only. |
| `Properties/launchSettings.json` | Port 5002, Development. | Local run profile. | `dotnet run`. | Wrong port/secrets. |
| `TrainManagementService.csproj` | Packages and project settings. | Build definition. | Build. | No build. |
| `TrainManagementService.http` | Sample admin train requests. | Manual testing. | REST client. | Convenience. |

## 4. ReservationService (port 5003, ReservationDB)

| File | Contents | Why it exists | Used by / workflow | If removed |
|---|---|---|---|---|
| `Program.cs` | DI, JWT, internal service key fail-fast check, typed Train and Payment clients, SMTP options, migration. | Composition root. | Startup. | Cannot start. |
| `Controllers/TicketsController.cs` | Passenger book/mine/cancel; public get by PNR; callback with JWT + `X-Service-Key`. | Booking HTTP boundary. | Gateway reservation routes; PaymentService callback. | No booking API. |
| `Controllers/InternalController.cs` | `[Authorize]` `GET internal/trains/{id}/bookings/exists` and `GET internal/bookings/{id}/owner`. | Service-to-service queries outside the gateway. | Train deletion check; Payment ownership check. | Those two features break. |
| `Services/TicketService.cs` | Booking orchestration, validation, seat number assignment, PNR, cancellation state machine, payment callback idempotency, internal queries, email orchestration. | The most important business workflow in the system. | Controllers, clients, tests. | No reservation logic. |
| `Repositories/BookingRepo.cs` | Add/update, by id/PNR/user with passengers, taken seats for active statuses, any-booking check. | Data access. | TicketService. | EF leaks into service. |
| `Models/Booking.cs` | Booking header: user, train, PNR, class, date, stations, amount, status, passengers. | Persistent booking. | DbContext, service. | No booking entity. |
| `Models/BookingPassenger.cs` | Name, age, seat number, booking FK. | Passenger detail and seat assignment. | Booking, repo, mapper. | No passenger rows. |
| `Models/BookingStatuses.cs` | Constants and `All` array. | Avoids string typos and documents the state machine. | TicketService, tests, check constraint wording. | Magic strings spread. |
| `Data/ReservationDbContext.cs` | Two `DbSet`s, cascade delete, unique PNR, unique `(BookingId, SeatNo)`, 9 check constraints. | EF mapping and DB guards. | Repo, migrations. | No DB access. |
| `Data/ReservationDbContextFactory.cs` | Design-time factory. | EF CLI. | EF tooling. | Migrations harder. |
| `Clients/TrainClient.cs` | `ITrainClient`: get train, quote, reduce/restore seats. Contract classes included. | Calls TrainManagementService with the caller's JWT. | BookTicket, cancellation, callback. | Cannot validate train or seats. |
| `Clients/PaymentClient.cs` | `IPaymentClient`: initiate and refund. Contract classes included. | Calls PaymentService. | BookTicket, cancellation. | Cannot start payment or refund. |
| `Clients/DownstreamServiceException.cs` | Carries service name, optional status code, message. | Distinguishes downstream failures from local errors. | Clients and TicketService catches. | Error mapping becomes generic. |
| `Clients/HttpClientHelpers.cs` | Adds Authorization; reads `{message}` from error bodies. | Avoids duplicated HTTP plumbing. | Both clients. | Duplication. |
| `Helpers/EmailSender.cs` | `SmtpOptions`, `IEmailSender`, `SmtpClient` implementation. | Booking/payment/cancel notifications. | TicketService. | No email attempt. |
| `Helpers/UserClaims.cs` | Extracts positive `UserId` from claims or throws 401. | One place for identity parsing. | TicketsController. | Repeated parsing or missing check. |
| `Helpers/ApiException.cs`, `Helpers/ExceptionMiddleware.cs` | Consistent error handling. | Same pattern. | Service. | Inconsistent errors. |
| `DTOs/BookRequest.cs` | Booking request and passenger request. | API contract. | Book endpoint. | No booking contract. |
| `DTOs/BookResult.cs` | PNR, amount, status, payment id, seats. | Booking response. | Book endpoint/tests. | Same. |
| `DTOs/CancelRequest.cs`, `CancelResult.cs` | PNR request; message/status response. | Cancel contract. | Cancel endpoint. | Same. |
| `DTOs/TicketDto.cs` | Ticket and passenger response. | Read contract. | Get/mine. | Same. |
| `DTOs/PaymentUpdate.cs` | Callback request/response. | Payment callback contract. | PaymentService and internal callback. | Callback cannot bind. |
| `DTOs/InternalContracts.cs` | `BookingOwnerResponse`, `BookingExistenceResponse`. | Internal contracts shared with Payment and Train. | Internal endpoints/clients. | Internal calls break. |
| `Migrations/20261122094407_InitialCreate.cs` | Booking and BookingPassenger schema. | Schema baseline. | EF migration. | Fresh DB not reproducible. |
| Designer/snapshot | Generated metadata. | EF tracking. | EF tooling. | Do not edit. |
| `appsettings.json` | DB alias, JWT placeholder, service URLs, empty `InternalAuth:ServiceKey`, SMTP placeholder. | Non-secret config. | Startup. | Cannot start (missing URLs/key). |
| `appsettings.Development.json` | Logging only. | Local verbosity. | Development. | Logging only. |
| `Properties/launchSettings.json` | Port 5003, Development. | Local run profile. | `dotnet run`. | Wrong port/secrets. |
| `ReservationService.csproj` | Packages and project settings. | Build definition. | Build. | No build. |
| `ReservationService.http` | Sample booking/cancel requests. Its callback sample is stale: it omits `X-Service-Key`. | Manual testing. | REST client. | Convenience; do not trust for callback auth. |

## 5. PaymentService (port 5004, PaymentDB)

| File | Contents | Why it exists | Used by / workflow | If removed |
|---|---|---|---|---|
| `Program.cs` | DI, JWT, internal service key fail-fast check, typed Reservation client, migration. Alias `PaymentServiceImpl` avoids a namespace/class name clash. | Composition root. | Startup. | Cannot start. |
| `Controllers/PaymentsController.cs` | Initiate (authenticated, 201), confirm (Passenger), get (authenticated), refund (authenticated). | Payment HTTP boundary. | Gateway payment routes; ReservationService clients. | No payment API. |
| `Services/PaymentService.cs` | `IPaymentService`; initiate, confirm, get, refund; caller extraction; ownership enforcement; transaction-ref normalization; callback forwarding. | Payment domain logic and authorization. | Controller, tests. | No payment logic. |
| `Repositories/PaymentRepo.cs` | Add, by id, by booking id, update. | Data access. | Service. | EF leaks. |
| `Models/Payment.cs` | Payment id, booking id, amount, status, transaction ref. | Persistent payment. | DbContext, service. | No payment entity. |
| `Models/PaymentStatuses.cs` | Pending, Success, Failed, Refunded. | Constants. | Service, tests, constraint. | Magic strings. |
| `Data/PaymentDbContext.cs` | Table, unique `BookingId`, 3 check constraints, decimal precision. | EF mapping and DB guards. | Repo, migrations. | No DB access. |
| `Data/PaymentDbContextFactory.cs` | Design-time factory. | EF CLI. | EF tooling. | Migrations harder. |
| `Clients/ReservationClient.cs` | `IReservationClient`: get owner, send payment update with JWT + service key. | Calls ReservationService for ownership and booking status. | PaymentService. | Ownership and booking updates impossible. |
| `DTOs/BookingOwnerResult.cs` | Booking id and owner user id. | Internal response contract. | ReservationClient. | Ownership check cannot deserialize. |
| `DTOs/InitiateRequest.cs`, `InitiateResult.cs` | Initiate contract. | API contract. | Initiate endpoint. | Missing. |
| `DTOs/ConfirmRequest.cs`, `ConfirmResult.cs` | Confirm contract. | API contract. | Confirm endpoint. | Missing. |
| `DTOs/PaymentDto.cs` | Read contract. | API contract. | Get endpoint. | Missing. |
| `DTOs/RefundRequest.cs`, `RefundResult.cs` | Refund contract. | API contract. | Refund endpoint and Reservation client. | Missing. |
| `DTOs/PaymentUpdateContracts.cs` | Callback request/response mirrored across services. | Contract with ReservationService. | ReservationClient. | Callback serialization breaks. |
| `Helpers/ApiException.cs`, `Helpers/ExceptionMiddleware.cs` | Consistent errors. | Same pattern. | Service. | Inconsistent errors. |
| `Migrations/20261122093337_InitialCreate.cs` | Payment schema. | Baseline. | EF migration. | Fresh DB not reproducible. |
| Designer/snapshot | Generated metadata. | EF tracking. | EF tooling. | Do not edit. |
| `appsettings.json` | DB alias, JWT placeholder, Reservation URL, empty service key, logging. | Non-secret config. | Startup. | Cannot start. |
| `appsettings.Development.json` | Logging only. | Local verbosity. | Development. | Logging only. |
| `Properties/launchSettings.json` | Port 5004, Development. | Local run profile. | `dotnet run`. | Wrong port/secrets. |
| `PaymentService.csproj` | Project definition. | Build. | Build. | No build. |
| `PaymentService.http` | Sample payment requests. | Manual testing. | REST client. | Convenience. |

## 6. ApiGateway (port 5000)

| File | Contents | Why it exists | If removed |
|---|---|---|---|
| `Program.cs` | `AddReverseProxy().LoadFromConfig("ReverseProxy")`, root text endpoint, `MapReverseProxy()`, `public partial class Program`. | Runtime routing. The gateway tests actually host the app through `ApiGatewayTestEntryPoint`, not this partial class. | No external entry point; the app cannot run. |
| `appsettings.json` | Six routes with path transforms and four clusters to 5001-5004. | Routing configuration. | Gateway starts but no routes match. |
| `appsettings.Development.json` | Logging only. | Local verbosity. | Logging only. |
| `ApiGatewayTestEntryPoint.cs` | Marker type for `WebApplicationFactory`. | Integration test entry point. | Gateway forwarding test cannot host the app. |
| `Properties/launchSettings.json` | Port 5000, Development, `launchBrowser: false`. | Local profile. | Wrong port. |
| `ApiGateway.csproj` | YARP 2.3.0 and Swashbuckle reference. Swagger is not wired in `Program.cs`. | Build definition. | No build. |

## 7. Railway.Tests

| File | Purpose |
|---|---|
| `Railway.Tests.csproj` | NUnit 3.14, Moq 4.20.72, test adapter, `Mvc.Testing`, project references to all five apps, global `NUnit.Framework` using. |
| `TestConfig.cs` | In-memory configuration with a test-only JWT key and Admin password; token validation parameters with zero clock skew. Never use these values outside tests. |
| `ReservationTestBase.cs` | Shared mocks for `IBookingRepo`, `ITrainClient`, `IPaymentClient`, `IEmailSender`; `DefaultHttpContext`; `TicketService`; helpers `MakeBooking`, `MakeTrain`, `MakeBookRequest`, `SetupSuccessfulBookingClients`, `ExpectError`. |
| `AccountServiceTests.cs` | 6 cases: register success, duplicate, invalid data, login success, wrong password, Admin JWT role claim. |
| `AdminSeederTests.cs` | 2 cases: creates hashed Admin; does nothing when config is missing. Uses `MockBehavior.Strict`. |
| `TrainServiceTests.cs` | 11 cases: add/duplicate train, delete guard, station, class, fare, quote, search running/not running, insufficient seats, past date. |
| `TrainControllerTests.cs` | 1 reflection-based case: `AddTrain` has `[Authorize(Roles = "Admin")]`. |
| `ReservationBookingTests.cs` | 4 cases: successful booking, past date, not enough seats, payment initiation failure with compensation. |
| `ReservationCancelAndReadTests.cs` | 3 cases: confirmed cancel with refund/restore, failed-payment cancel without restore, another passenger's cancel returns 404. |
| `ReservationPaymentCallbackTests.cs` | 2 cases: success confirms, failure marks `PaymentFailed` and restores seats once. |
| `ReservationCallbackAuthTests.cs` | 2 cases: passenger JWT without service key gets 401; valid key delegates. |
| `ReservationPaymentClientTests.cs` | 1 case: PaymentService's callback client sends both `X-Service-Key` and the passenger's Authorization header. |
| `PaymentServiceTests.cs` | 11 cases: initiate success/validation/duplicate/ownership; confirm success/failure/not-pending/ownership; refund success/ownership/already refunded. |
| `GatewayRouteConfigTests.cs` | 1 case: exactly six configured routes. Also contains `RepoLayout` for locating the repository root and reading config. |
| `GatewayForwardingTests.cs` | 2 cases: Authorization header forwarded unchanged; `/internal/*` returns 404 and never reaches the stub destination. |

Total executed tests: **46** (verified with `dotnet test` on 2026-11-25:
46 passed, 0 failed, 0 skipped).

## 8. Deep dive: the files every evaluator asks about

### 8.1 `Program.cs`

Each service has the same shape:

1. Create the builder.
2. Add controllers and Swagger with a Bearer security scheme.
3. Register the `DbContext` with `UseSqlServer`.
4. Read `Jwt:Key` and configure JWT validation.
5. Register repositories, services and typed `HttpClient`s as scoped.
6. Build the app.
7. Register `ExceptionMiddleware` **first**.
8. Add Swagger, authentication, authorization, controllers.
9. Apply migrations at startup unless the environment is `Testing`.
10. `app.Run()`.
11. `public partial class Program { }` for integration testing.

Why middleware is first: an exception thrown by any later middleware or
controller must be caught. If `ExceptionMiddleware` were registered after
`UseAuthentication`, an authentication failure outside the try block would not
be converted.

Why `Database.Migrate()` is skipped in `Testing`: tests use mocks and an
in-process host; they must not connect to SQL Server or modify a real database.

Why `AddHttpContextAccessor`: services need the incoming JWT to forward it
downstream, and they need the caller's `UserId`/`Email` claims.

### 8.2 `appsettings.json`

- `ConnectionStrings` contains a generic local alias, not a machine-specific
  secret.
- `Jwt:Key` is the literal development placeholder
  `REPLACE_WITH_LOCAL_DEV_JWT_SIGNING_KEY`, not a secret. The same placeholder is
  in all four services. Startup rejects only a missing value, not the
  placeholder, so a developer must override it identically in every service
  through user-secrets or an environment variable before using a shared
  environment.
- `Admin:Password` is empty, so seeding is skipped until it is configured.
- `InternalAuth:ServiceKey` is empty; both PaymentService and ReservationService
  deliberately fail fast if it is missing.
- `ServiceUrls` contains local ports for direct service-to-service calls.
- `Smtp` points to a local placeholder and is not a working mail account.

### 8.3 `.csproj`

- `TargetFramework` is `net10.0`.
- `Nullable` and `ImplicitUsings` are enabled.
- Each service has a `UserSecretsId` so `dotnet user-secrets` can store local
  values outside Git.
- Shared package versions: JWT Bearer 10.0.15, EF Core Design/SqlServer 10.0.15,
  Swashbuckle 6.6.2. Gateway adds YARP 2.3.0.
- Tests use NUnit 3.14.0, Moq 4.20.72, `Mvc.Testing` 10.0.15 and reference every
  application project.

### 8.4 Solution and launch settings

The `.sln` has six projects. `launchSettings.json` sets ports 5000-5004 and
`ASPNETCORE_ENVIRONMENT=Development`. Development is required for user-secrets,
which is the recommended place to supply a real JWT key, an Admin password, the
service key and machine-specific connection strings.

### 8.5 Dependency injection lifetimes

| Registration | Lifetime | Why |
|---|---|---|
| `DbContext` | Scoped | One unit of work per request; not thread-safe |
| Repositories | Scoped | Depend on the scoped `DbContext` |
| Domain services | Scoped | Depend on scoped repositories and the request's `HttpContext` |
| `SecurityHelper` | Scoped | Reads configuration and is cheap |
| Typed `HttpClient` clients | Transient client with pooled handler | Correct socket reuse without sharing per-request state |
| `IHttpContextAccessor` | Singleton | Designed to read the current request context |
| `AdminSeeder` | Scoped | Uses the scoped repository once at startup |

A singleton service must never depend on a scoped `DbContext`; that would cause
a captive dependency and a disposed-context error.

### 8.6 NuGet packages and their role

- `Microsoft.EntityFrameworkCore.SqlServer`: provider and SQL translation.
- `Microsoft.EntityFrameworkCore.Design`: design-time migration support.
- `Microsoft.AspNetCore.Authentication.JwtBearer`: token validation middleware.
- `Swashbuckle.AspNetCore`: OpenAPI generation and UI.
- `Yarp.ReverseProxy`: gateway.
- `NUnit`, `NUnit3TestAdapter`, `NUnit.Analyzers`: test framework and runner.
- `Moq`: interface mocks.
- `Microsoft.NET.Test.Sdk`: test host.
- `Microsoft.AspNetCore.Mvc.Testing`: in-memory hosting for gateway tests.
- `coverlet.collector`: coverage collector (not enforced in CI).

## 9. Design principles visible in the structure

1. **Separation of concerns**: controller → service → repository → DbContext.
2. **Dependency inversion**: controllers depend on `ITicketService`, not
   `TicketService`; services depend on `ITrainClient`, not `HttpClient`.
3. **Single responsibility**: `SecurityHelper` hashes and issues tokens;
   `TicketService` orchestrates bookings; `EmailSender` only sends mail.
4. **Database per service**: each `DbContext` contains only its own tables.
5. **DTO/entity separation**: API contracts do not expose EF navigation
   properties or password fields.
6. **Defense in depth**: service validation plus database check constraints plus
   unique indexes.
7. **Fail fast**: missing JWT key, service key or service URL stops startup
   instead of failing later on the first request.

## 10. Documentation drift you must know about

The code is the source of truth. Two tracked documents are stale:

1. `README.md` section 8 says the internal endpoints have no service-to-service
   authentication and that refund/initiation have no ownership checks.
2. `IMPLEMENTATION_PROGRESS.md` section 8 (around line 724) repeats the same
   stale statements.
3. `ReservationService/ReservationService.http` shows the payment callback with
   only an Authorization header, but the current controller also requires
   `X-Service-Key`.
4. `IMPLEMENTATION_PROGRESS.md` reports 338 tests, which was an earlier suite.
   The current suite is 46 tests.

In a viva, say: "The implementation was hardened after those documents were
written. The current code requires a service key on the callback and checks
booking ownership on payment initiation, confirmation, read and refund. The
guide reflects the code."

## 11. Evaluator questions about files

**Q: Why does every service have its own `ApiException` and middleware?**
Because the services are independent projects with no shared library in this
PoC. Copying a 30-line helper preserves deployability. A shared NuGet package
would reduce duplication but add versioning and coupling.

**Q: Why is there no shared DTO project?**
It would couple the four services at compile time and make independent
deployment harder. Contracts are mirrored as small DTO classes. The risk is
drift, which is why the HTTP client tests assert paths and headers.

**Q: Why do DTOs have setters and no records?**
Model binding and JSON deserialization work with simple mutable classes, which
are beginner-friendly. `record` types are used only for the small internal
`Caller` value in PaymentService.

**Q: Why does `TicketService` depend on `IHttpContextAccessor`?**
It forwards the caller's `Authorization` header to Train and Payment, and it
reads the caller's email for notifications. The service does not trust a
`UserId` from the request body.

**Q: What happens if `ApiGateway/appsettings.json` is renamed?**
YARP loads an empty `ReverseProxy` section, so no routes match and the root
health text may still work. Every `/gateway/...` call returns 404.

**Q: Which files would you open to prove role-based security?**
`TrainsController.cs` lines 38-84, `FareController.cs` lines 19-40,
`TicketsController.cs` lines 26-64, `PaymentsController.cs` lines 19-46, and
`Program.cs` JWT configuration in each service.

**Q: Why is `ApiGatewayTestEntryPoint.cs` separate from `Program.cs`?**
`Program.cs` is top-level statements; the marker class gives `WebApplicationFactory`
a stable public type to reference. `public partial class Program` also exists in
the services for the same reason.
