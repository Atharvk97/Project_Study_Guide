# 09 - Technical Concepts With Project Code

Every concept below appears in the current source. If a common concept is not
used, it is listed at the end so you do not claim it in the viva.

## 1. C# language concepts

### 1.1 Top-level statements and `partial class Program`

All five `Program.cs` files use top-level statements: there is no visible
`Main` method.

```csharp
var builder = WebApplication.CreateBuilder(args);
// ...
app.Run();

public partial class Program { }
```

`PassengerService/Program.cs:1-79`

Why: modern .NET templates use top-level statements to remove boilerplate. The
empty `partial class Program` gives a public type that an integration host can
reference. This project's gateway tests use the separate
`ApiGatewayTestEntryPoint` marker for that purpose.

### 1.2 File-scoped namespaces

```csharp
namespace ReservationService.Services;

public class TicketService : ITicketService
```

`ReservationService/Services/TicketService.cs:9-22`

Why: one less indentation level. The namespace applies to the whole file.

### 1.3 Classes, properties and object initializers

```csharp
var booking = new Booking
{
    UserId = userId,
    TrainId = train.TrainId,
    PNR = GeneratePnr(),
    Status = BookingStatuses.PendingPayment
};
```

`TicketService.cs:90-101`

A class is a blueprint; an object is an instance. Auto-properties such as
`public int BookingId { get; set; }` generate hidden backing fields. Object
initializers assign properties after construction without a large constructor.

Entities use property defaults to avoid null strings:

```csharp
public string PNR { get; set; } = string.Empty;
```

`ReservationService/Models/Booking.cs:8`

### 1.4 Constructors and encapsulation

```csharp
private readonly IBookingRepo _repo;

public TicketService(IBookingRepo repo, ...)
{
    _repo = repo;
}
```

`TicketService.cs:31-52`

- `private` hides the dependency from other classes.
- `readonly` prevents reassignment after construction.
- The constructor receives abstractions, not concrete database classes.

Encapsulation is also visible in `TicketService.AuthorizationHeader`, a private
property that reads the current request header (`TicketService.cs:547-554`).

### 1.5 Interfaces and abstraction

```csharp
public interface ITicketService
{
    Task<BookResult> BookTicket(BookRequest request, int userId);
    Task<TicketDto> GetTicket(string pnr);
    // ...
}
```

`TicketService.cs:11-20`

The controller depends on `ITicketService`; it never names `TicketService`. The
test substitutes a Moq object. The same pattern exists for repositories
(`IBookingRepo`, `ITrainRepo`, `IPaymentRepo`, `IPassengerRepo`) and HTTP clients
(`ITrainClient`, `IPaymentClient`, `IReservationClient`).

### 1.6 Inheritance

Real inheritance is limited and framework-driven:

- Controllers inherit `ControllerBase`.
- DbContexts inherit `DbContext`.
- `ApiException` inherits `Exception`.
- `DownstreamServiceException` and `ReservationServiceUnavailableException`
  inherit `Exception`.
- The test `CapturingHandler` inherits `HttpMessageHandler` and overrides
  `SendAsync`.

Why this matters: the project prefers composition (a service *has* a repository
and clients) over building its own inheritance trees.

### 1.7 Polymorphism and dependency injection

`Program.cs` registers an interface with a concrete class:

```csharp
builder.Services.AddScoped<IPaymentRepo, PaymentRepo>();
builder.Services.AddScoped<IPaymentService, PaymentServiceImpl>();
```

`PaymentService/Program.cs:61-62`

At runtime the container supplies `PaymentRepo` wherever `IPaymentRepo` is
requested. In tests, Moq supplies a substitute instead. That is polymorphism
through an interface without a class hierarchy.

### 1.8 Generics and constraints

```csharp
Task Add<T>(T entity) where T : class;
```

`TrainManagementService/Repositories/TrainRepo.cs:9`

`T` is a type parameter; `where T : class` restricts it to reference types, which
lets `_db.Add(entity)` accept a `Train`, `Station`, `TrainClass` or `Fare`. The
project also uses generic collections everywhere (`List<T>`, `Task<T>`,
`HashSet<string>`).

This is not a full generic repository: the interface still has entity-specific
read methods. Only add/update/delete are generic.

### 1.9 Tuples and deconstruction

```csharp
public async Task<(int UserId, string Role)> Register(SignUpRequest request)
```

`PassengerService/Services/AccountService.cs:11`

The controller deconstructs it:

```csharp
var (userId, role) = await _accounts.Register(request);
```

`AccountController.cs:21`

Named tuple elements are lightweight return values. They are used instead of
creating a tiny DTO for two closely related values. The same pattern appears in
`ValidateSeatRequest`, which returns `(Train Train, string ClassCode)`
(`TrainService.cs:514-529`).

### 1.10 `record` types

```csharp
private sealed record Caller(int UserId, string Role, string? Authorization);
```

`PaymentService/Services/PaymentService.cs:212`

A record gives value equality and a concise positional constructor. The caller
data is a short-lived value passed between private methods. `sealed` prevents
further inheritance; `private` keeps it inside the service.

### 1.11 Nullable reference types and null operators

The projects enable `<Nullable>enable</Nullable>`.

```csharp
private string? AuthorizationHeader
{
    get
    {
        var value = _httpContextAccessor.HttpContext?.Request.Headers.Authorization.ToString();
        return string.IsNullOrWhiteSpace(value) ? null : value;
    }
}
```

`TicketService.cs:547-554`

- `string?` means "may be null".
- `?.` avoids a null dereference.
- `??` supplies a fallback.
- `?? throw` is a throw expression used for guard clauses:

```csharp
var booking = await _repo.GetByPnr(trimmed)
    ?? throw new ApiException(404, "Booking not found.");
```

`TicketService.cs:181-182`

Nullable annotations are compile-time documentation. They do not prevent a null
at runtime, which is why boundary validation still exists.

### 1.12 Pattern matching

```csharp
if (dto.Stations is { Count: > 0 })
```

`TrainService.cs:76`

This tests a non-null object with a property constraint in one expression.

```csharp
catch (DownstreamServiceException ex) when (ex.StatusCode is 400 or 404)
```

`TicketService.cs:430`

This is an exception filter combined with an `or` pattern. It keeps the catch
block focused on the statuses it can handle.

```csharp
catch (Exception ex) when (ex is HttpRequestException or TaskCanceledException
    or JsonException or NotSupportedException)
```

`ReservationService/Clients/TrainClient.cs:159-162`

Only known transport/serialization failures are wrapped; programming errors are
not hidden.

### 1.13 `switch` statements

`CancelTicket` (`TicketService.cs:215-233`) switches on the booking status and
runs a different compensation path per state. Each case has a deliberate order:
Confirmed refunds and restores, PendingPayment restores, PaymentFailed does
nothing, and the default rejects an unknown state.

### 1.14 Static members, constants and `static readonly`

```csharp
public static class BookingStatuses
{
    public const string PendingPayment = "PendingPayment";
    // ...
}
```

`ReservationService/Models/BookingStatuses.cs`

- `const` is a compile-time literal.
- `static readonly` is used for `ValidDays`, `ValidClasses` and the
  `SeatAssignmentLock` because arrays and objects are not `const`.
- `GeneratePnr` and `AssignSeats` are `public static` because they depend only on
  their arguments (`TicketService.cs:337-357`).

Why: central status strings prevent typos. The database check constraints use
the same literals, so a typo would still be caught.

### 1.15 Anonymous types

```csharp
return StatusCode(StatusCodes.Status201Created, new { message = "Train added", trainId });
```

`TrainsController.cs:43`

The controller does not need a named DTO for a two-field message. Anonymous types
are compiler-generated and local to the method.

### 1.16 `var`, interpolated strings and collection initialization

- `var` is used when the type is obvious from the right-hand side.
- `$"..."` builds messages such as
  `$"Booking cannot be confirmed from status {booking.Status}."`
  (`TicketService.cs:275`).
- Collections use initializers: `new List<Station> { ... }` in tests,
  `new() { ... }` in models.

### 1.17 `DateOnly`, `TimeOnly`, `DateTime`, `decimal`

- `DateOnly JourneyDate` stores a date without a time (`Booking.cs:10`).
- `TimeOnly ArrivalTime/DepartureTime` stores a station time
  (`Station.cs`).
- `DateTime` is used for the train's overall departure/arrival.
- `decimal` is used for money (`Amount`, `BaseFare`, `ClassMultiplier`) because
  binary floating point cannot represent all decimal fractions exactly.

Why this matters in EF Core: SQL Server maps `DateOnly` to `date`, `TimeOnly` to
`time`, and decimal to `decimal(10,2)` or the configured precision.

### 1.18 `StringComparison` and `CultureInfo`

Case-insensitive comparisons explicitly use
`StringComparison.OrdinalIgnoreCase` instead of `ToLower()`. Examples:
class lookup, station lookup, run-day tokens, role checks.

PNR generation uses `CultureInfo.InvariantCulture`
(`TicketService.cs:339`) so digits do not change under a different culture.

### 1.19 Exception types and custom exceptions

- `ApiException(int StatusCode, string Message)` is the project's controlled
  business error.
- `DownstreamServiceException` represents a failed HTTP dependency, with an
  optional status code.
- `ReservationServiceUnavailableException` is a narrower marker used by the
  Payment client.

Catching a specific exception lets the service preserve a downstream 404 or 409
instead of turning everything into 500.

### 1.20 Attributes

Attributes add metadata that the framework reads:

- `[ApiController]`, `[Route]`, `[HttpGet]`, `[HttpPost]`, `[HttpPut]`,
  `[HttpDelete]`.
- `[Authorize]`, `[Authorize(Roles = "Admin")]`.
- `[FromBody]`, `[FromQuery]`.
- `[TestFixture]`, `[SetUp]`, `[Test]`, `[TestCase]`.

Example: `[Authorize(Roles = "Passenger")]` on `BookTicket` is enforced by the
authorization middleware, not by the method body.

### 1.21 `IDisposable` and `using`

```csharp
using var request = new HttpRequestMessage(...);
using var response = await _http.SendAsync(request);
```

`TrainClient.cs:35-38`

Both types hold unmanaged resources. `using var` disposes them at the end of the
method scope, even if an exception is thrown.

### 1.22 `HashSet<T>` for membership

`AssignSeats` builds a `HashSet<string>` from taken seats and calls `used.Add`.
`Add` returns false if the seat is already present, so the loop can skip it.
Lookup is O(1) on average instead of scanning a list.

## 2. Object-oriented principles

### 2.1 Encapsulation in layers

- Controllers expose HTTP routes but no business rules.
- Services own business rules and orchestration.
- Repositories hide EF Core queries.
- Clients hide HTTP details.
- Helpers own security, email and exception formatting.

A controller cannot accidentally write SQL because it has no DbContext. A
repository cannot set a booking status because it has no business logic.

### 2.2 Composition

`TicketService` is composed of a repository, two HTTP clients, an email sender,
an HTTP context accessor and a logger (`TicketService.cs:31-52`). None of these
is created with `new` inside the service. The container supplies them.

Why: each dependency can be replaced (tests) or reconfigured (HTTP base address)
without editing the service.

### 2.3 DTO vs entity

- **Entity**: mapped to a table, e.g. `Booking`, `Passenger`, `Payment`.
- **DTO**: the API contract, e.g. `BookRequest`, `BookResult`, `TicketDto`.

Example: `Booking` has `UserId` and internal status, while `TicketDto` exposes
passenger names and seats but not `UserId`. Separating them prevents accidental
mass assignment and lets the API shape change without a migration.

### 2.4 Cohesion and coupling

High cohesion: all fare and seat logic lives in TrainManagementService; all
booking state lives in ReservationService.

Low coupling: services communicate over HTTP contracts, not by referencing each
other's assemblies or databases. The cost is network failure modes and duplicate
contract classes.

## 3. SOLID, with an honest assessment

### S - Single Responsibility Principle

Most classes have one reason to change:

| Class | Responsibility |
|---|---|
| `AccountController` | HTTP mapping for account endpoints |
| `AccountService` | Registration/login rules |
| `SecurityHelper` | Hashing and token creation |
| `TrainRepo` | Train data access |
| `ExceptionMiddleware` | Error response formatting |
| `ReservationClient` (Payment) | Reservation HTTP calls |

Counter-example to acknowledge: `TicketService` handles booking, reads,
cancellation and the payment callback. All are ticket-related, but it has several
reasons to change and is 600+ lines. A production refactor could split booking,
cancellation and callback handlers. The PoC keeps them together because they
share the same repository and workflow context.

`TrainService` similarly covers trains, fares and seats. These are one bounded
context, but the class is broad.

### O - Open/Closed Principle

New gateway routes are added in configuration, not code. New services can
implement the existing interfaces. However, adding a new booking rule requires
editing `TicketService`; the code is not fully open for extension.

### L - Liskov Substitution Principle

There is little custom inheritance to violate it. Framework subclasses
(`ControllerBase`, `DbContext`) are used as intended. The test handler overrides
`SendAsync` and still behaves like an `HttpMessageHandler` from the caller's
point of view.

### I - Interface Segregation Principle

Interfaces are scoped to their consumer:

- `IReservationClient` has only the two calls Payment needs.
- `IEmailSender` has one method.
- `ITrainClient` has four calls.

`ITrainRepo` has 15 methods, but they all serve one service's data needs. It is
broad rather than segregated, which is a reasonable trade-off for one consumer.

### D - Dependency Inversion Principle

High-level services depend on abstractions:

```csharp
public TicketService(
    IBookingRepo repo,
    ITrainClient trainClient,
    IPaymentClient paymentClient,
    IEmailSender emailSender, ...)
```

Concrete classes are chosen only in `Program.cs`. Tests replace them with mocks.
The direction of dependency points inward to interfaces, not outward to SQL or
HTTP.

## 4. Patterns that are actually used

| Pattern | Where | What it solves |
|---|---|---|
| Dependency Injection | every `Program.cs` | Supplies dependencies; enables testing |
| Repository | `BookingRepo`, `TrainRepo`, `PaymentRepo`, `PassengerRepo` | Keeps EF queries out of services |
| DTO / contract | all `DTOs` folders | Decouples API shape from entities |
| Typed HTTP client | `AddHttpClient<ITrainClient, TrainClient>` | Central base address, timeout, testability |
| Middleware | `ExceptionMiddleware` | One error format for all controllers |
| Options | `Configure<SmtpOptions>` | Binds configuration to a class |
| Factory | `IDesignTimeDbContextFactory` | Lets `dotnet ef` create a DbContext without the app |
| State machine | booking/payment status branches | Rejects invalid transitions |
| Compensation | booking undo on payment failure; cancel refund/restore | Works without distributed transactions |
| Lazy initialization | `GetOrCreateAvailability` | Creates seat inventory on first use |
| Fail-fast configuration | missing JWT key/service key throws at startup | Avoids a half-working security setup |

Not present: formal saga framework, outbox, CQRS, MediatR, event sourcing,
generic repository, unit-of-work wrapper, specification pattern. Do not claim
them.

## 5. ASP.NET Core concepts

### 5.1 Request pipeline order

```csharp
app.UseMiddleware<ExceptionMiddleware>();
app.UseSwagger();
app.UseSwaggerUI();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

`ReservationService/Program.cs:85-90`

Order matters:

- The exception middleware is outermost, so it wraps controller exceptions.
- Swagger is before auth so the UI is reachable without a token.
- Authentication must run before authorization, because authorization needs
  `HttpContext.User`.
- Controllers are last.

### 5.2 Routing and model binding

- `[Route("api/tickets")]` + `[HttpPost("book")]` → `POST /api/tickets/book`.
- `[FromBody]` reads JSON into a DTO.
- `[FromQuery]` reads `?from=...&to=...&date=...`.
- Route constraints `{id:int}` and `{bookingId:int}` reject non-numeric values
  with 404 instead of binding a bad value.
- Literal routes (`mine`) take precedence over parameter routes (`{pnr}`).

`[ApiController]` enables automatic 400 responses for malformed JSON or missing
required binding. That is separate from the explicit service validations.

### 5.3 Authentication vs authorization

- Authentication answers "who are you?" and validates the JWT.
- Authorization answers "are you allowed?" via `[Authorize]` and roles.
- Both are configured once per service; controllers only declare requirements.

### 5.4 Dependency injection lifetimes

| Lifetime | Used for | Why |
|---|---|---|
| Scoped | DbContext, repositories, services, clients, accessor | One instance per HTTP request; DbContext is not thread-safe |
| Singleton (framework) | JWT configuration, YARP | Shared immutable configuration |

A `static SemaphoreSlim` is not a DI lifetime; it is shared process-wide by
design.

### 5.5 Configuration

- `appsettings.json` holds non-secret settings and connection strings.
- User-secrets or environment variables can override the tracked development
  `Jwt:Key` placeholder and must supply `InternalAuth:ServiceKey`.
- Environment variables such as `InternalAuth__ServiceKey` are an alternative.
- `IConfiguration` is injected; missing required values throw at startup.

### 5.6 Swagger

Each service registers a Bearer security scheme so a token can be pasted into
the UI. The gateway does not expose Swagger. The scheme is documentation only;
it does not add authentication.

### 5.7 Logging

`ILogger<T>` is injected where a failure must be recorded: email failures,
downstream failures, unexpected update failures. Logs do not replace the HTTP
response; the caller still gets a status and message.

## 6. EF Core concepts

### 6.1 DbContext and DbSet

`TrainDbContext` has `DbSet<Train>`, `DbSet<Station>`, etc. `OnModelCreating`
configures tables, keys, indexes and constraints. The DbContext is both a query
entry point and a unit of work for `SaveChanges`.

### 6.2 LINQ translation

```csharp
return _db.Bookings
    .Include(b => b.BookingPassengers)
    .Where(b => b.UserId == userId)
    .OrderByDescending(b => b.BookingId)
    .ToListAsync();
```

`BookingRepo.cs:53-60`

EF translates this into SQL joined to passengers. `Include` avoids a second query
per booking for the passenger list.

### 6.3 Tracking and `AsNoTracking`

By default, queried entities are tracked. `GetSeats` uses
`AsNoTracking()` because it only reads and must see the fresh row after a
conditional update (`TrainRepo.cs:93-98`). Tracking would also hold unnecessary
state.

### 6.4 `ExecuteUpdateAsync`

```csharp
var affected = await _db.Availabilities
    .Where(a => a.InventoryId == inventoryId && a.SeatsAvailable >= count)
    .ExecuteUpdateAsync(setters => setters.SetProperty(
        a => a.SeatsAvailable, a => a.SeatsAvailable - count));
```

`TrainRepo.cs:100-113`

This runs one SQL `UPDATE` with the condition in the `WHERE` clause. The database
evaluates "enough seats" atomically, so it is safer than read-check-write in C#.
It bypasses the change tracker, which is why the next read uses `AsNoTracking` to
get fresh data.

### 6.5 Migrations

Each service has a `Migrations` folder generated by `dotnet ef`. At startup
(outside the `Testing` environment) the app calls `Database.Migrate()`. The
design-time factories let the CLI build a DbContext from `appsettings.json`.

Why not `EnsureCreated`: migrations preserve schema history and can apply
incremental changes. `EnsureCreated` cannot evolve an existing database.

### 6.6 Constraints and indexes

- Check constraints enforce basic domain rules even if code changes.
- Unique indexes enforce one payment per booking, one fare per train+class, one
  availability row per train+date+class, unique email, unique PNR,
  unique stop number, unique seat per booking.
- Cascade deletes remove child rows when a train or booking is deleted.

### 6.7 No distributed transaction

`SaveChanges` is atomic within one database. It cannot span TrainDB,
ReservationDB and PaymentDB. The workflows therefore use ordering plus
compensation, not a two-phase commit.

### 6.8 Known EF limitations in this project

- Search issues one availability query per class per train (an N+1 pattern).
- No row-version/concurrency token; last write wins for some payment states.
- A broad `DbUpdateException` catch in PaymentService maps any save failure to a
  duplicate-payment 409.
- No explicit transaction around the booking save and payment initiation; they
  are separate databases anyway.

## 7. Asynchronous programming

Every I/O operation is `async` and returns `Task` or `Task<T>`:

```csharp
public async Task<BookResult> BookTicket(BookRequest request, int userId)
```

Why: database and HTTP calls wait on I/O. `await` releases the request thread
instead of blocking it, so the server can serve other requests. There is no
`.Result` or `.Wait()` in the application code, which would risk deadlocks and
thread starvation.

`SaveChangesAsync`, `ToListAsync`, `FirstOrDefaultAsync`,
`ExecuteUpdateAsync`, `SendAsync` and `ReadFromJsonAsync` are all asynchronous.

`CancellationToken` is not passed through the application methods. That is a
production gap: a disconnected client does not cancel its downstream work.

## 8. Concurrency concepts

| Concept | Project use |
|---|---|
| Critical section | `SeatAssignmentLock` around read-assign-save |
| Process-wide lock | `static SemaphoreSlim(1,1)`, not a distributed lock |
| Atomic conditional update | `TryReduceSeats` / `TryRestoreSeats` |
| Unique constraint as a race guard | payment BookingId, availability tuple, email, PNR |
| Idempotent callback | already-confirmed/already-failed returns 200 |
| Race handling | `DbUpdateException` then read the winning row |

The design is "best effort in one process, database invariants for the rest". It
does not guarantee correctness across multiple service instances.

## 9. Security-related language features

- PBKDF2 via `Rfc2898DeriveBytes.Pbkdf2` with a random 16-byte salt
  (`SecurityHelper.cs:20-25`).
- `CryptographicOperations.FixedTimeEquals` for password hashes and the service
  key, to avoid timing leaks.
- `byte[]` for hash and salt; no reversible encoding.
- Claims are read from `HttpContext.User`, not from the request body.
- Role checks use `OrdinalIgnoreCase` where the claim is compared manually.
- Constants such as `ServiceKeyHeader = "X-Service-Key"` avoid string drift.

Details and limitations are in `10_Validations_Security_and_Exception_Handling.md`.

## 10. Concepts that are NOT used

Do not claim any of these in the viva:

- AutoMapper or any object mapper.
- FluentValidation or a validation library.
- MediatR, CQRS, event sourcing, domain events.
- A message broker (RabbitMQ, Kafka, Azure Service Bus).
- Outbox pattern, saga framework, distributed transactions (2PC).
- Redis, distributed cache, distributed lock.
- Docker, Kubernetes, cloud deployment manifests, CI/CD pipelines in the repo.
- Polly, retries, circuit breakers, health checks.
- Serilog or structured logging sinks.
- Refresh tokens, token revocation, OAuth2/OpenID Connect.
- API versioning, rate limiting, CORS configuration.
- Background hosted services or scheduled jobs.
- Integration tests against a live SQL Server in the committed suite (the tests
  use mocks and `WebApplicationFactory` with test configuration; live HTTP checks
  were performed manually during development and are separate from the suite).

## 11. Beginner questions

**Q1. What is the difference between a class and an object?**
A class is the definition; an object is an instance created with `new`. `new
Booking()` creates one booking object.

**Q2. Why use interfaces if there is only one implementation?**
They decouple the caller from the implementation, allow Moq in tests, and make
the dependency explicit. `TicketService` never constructs a repository itself.

**Q3. What does `readonly` do?**
The field can be assigned in the constructor but not reassigned later. It does
not make the object it points to immutable.

**Q4. What is the difference between `const` and `static readonly`?**
`const` must be a compile-time literal and is copied into callers. `static
readonly` can be an array or object created at runtime. The project uses both.

**Q5. Why is `decimal` used for money?**
It represents base-10 fractions exactly for typical currency values, unlike
`double`, which can produce rounding artifacts.

**Q6. Why is `DateOnly` better than `DateTime` for a journey date?**
It states that time and time zone are irrelevant. It also maps to SQL `date`
instead of `datetime2`.

**Q7. What does `async`/`await` actually do?**
`async` marks a method that can suspend; `await` yields the thread while waiting
for I/O and resumes when the task completes. It does not create a new thread by
itself.

**Q8. Why is `Task<T>` returned instead of `T`?**
The result is not available yet. The caller awaits it, and the thread is free in
the meantime.

**Q9. What is a null-coalescing operator?**
`??` returns the left side if it is not null, otherwise the right side.
`?? throw` turns a null into an exception.

**Q10. What is pattern matching used for here?**
To test shape and type compactly: `is { Count: > 0 }`, `is 400 or 404`, and
exception filters.

**Q11. What is the difference between `IEnumerable<T>` and `List<T>`?**
`IEnumerable<T>` is a forward-only sequence; `List<T>` is a concrete indexed
collection. `AssignSeats` accepts `IEnumerable<string>` so any sequence works.

**Q12. Why `HashSet` in seat assignment?**
Fast membership testing and automatic uniqueness. `Add` returns false for a
duplicate.

**Q13. Why use `StringComparison.OrdinalIgnoreCase`?**
It makes the intent explicit and avoids culture-dependent case rules. Station and
class matching should not depend on the server's locale.

**Q14. What is dependency injection?**
A container creates objects and supplies their constructor parameters. The class
declares what it needs; it does not create it.

**Q15. Why are services Scoped?**
Each HTTP request gets one instance, sharing one DbContext. A singleton service
would capture a DbContext and break under concurrent requests.

**Q16. What is middleware?**
A component in the request pipeline that can inspect, modify, short-circuit or
pass the request on. `ExceptionMiddleware` wraps the rest of the pipeline.

**Q17. Why does authentication come before authorization?**
Authorization needs the populated `HttpContext.User`. Authentication fills it.

**Q18. What is an entity vs a DTO?**
An entity is persisted and mapped to a table. A DTO is the API input/output
shape. They are kept separate to avoid exposing or accepting database fields.

**Q19. Why is `AsNoTracking` used?**
For read-only queries, so EF does not keep change-tracking state. Here it also
ensures the query does not return a stale tracked entity after
`ExecuteUpdateAsync`.

**Q20. What is a migration?**
A versioned C# description of a schema change. `Database.Migrate()` applies
pending migrations.

**Q21. Why is `ExecuteUpdateAsync` safer than reading then updating?**
The condition is part of the SQL `WHERE`; the database checks and updates in one
atomic statement. A read-then-write in C# has a race window.

**Q22. What is a static lock and why can it be a problem?**
It is shared by all requests in the process. It works for one instance, but it
does not coordinate across processes, so it is not a distributed lock.

**Q23. Why is the `partial class Program` empty?**
It gives the test project a public entry-point type for
`WebApplicationFactory<Program>`. The application code is in top-level
statements.

**Q24. What is the difference between `throw` inside a catch and `throw ex`?**
`throw;` preserves the original stack trace; `throw ex;` resets it. The project
uses `throw;` when rethrowing.

**Q25. What is the biggest OOP tension in this project?**
The layered separation is clear, but `TicketService` and `TrainService` are large
and handle several related workflows. They are cohesive by bounded context, not
by a single use case. Splitting them would improve SRP at the cost of more
indirection, which the PoC chose not to pay.
