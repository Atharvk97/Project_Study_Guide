# Online Railway Reservation System — Internal Evaluation Revision

Simple English viva answers • Practical demo • PassengerService file guide

Based on the previous evaluation answers and the existing project study guides. Code examples are illustrative unless identified as actual snippets. Test counts and configuration are last verified values, not a fresh repository audit.

## Part 1 — Evaluation questions and answers

### 1. Project and architecture

**Q1. Introduce yourself.**

Good morning. I have a background in Computer Engineering, and currently, I am undergoing training in C# and .NET full-stack development. During my training, I have learned C#, ASP.NET Core Web API, SQL Server, Entity Framework Core and microservices architecture. My sprint project is an Online Railway Reservation System, where I have implemented passenger management, train management, ticket reservation and payment functionality using microservices architecture.

**Q2. Explain your project.**

My project allows passengers to search trains, check seat availability, calculate fares, book tickets, make payments and cancel reservations. The Admin manages trains, stations, train classes and fares. The project follows microservices architecture with four independent services and a YARP API Gateway. Each business service has its own SQL Server database.

**Q3. Explain your architecture.**

| Service | Port | Responsibility |
|---|---:|---|
| PassengerService | 5001 | Registration, login, JWT |
| TrainManagementService | 5002 | Trains, stations, fares, seats |
| ReservationService | 5003 | Booking and cancellation |
| PaymentService | 5004 | Payment and refund |
| ApiGateway | 5000 | Request routing |

Client → YARP → destination microservice → its own database. Internal calls use HTTP REST directly.

**Q4. Why microservices instead of monolithic architecture?**

Microservices provide separation of responsibilities, independent deployment and better maintainability. Individual services can be scaled independently. However, communication and data consistency become more complex.

**Q5. What is YARP? Where is it implemented?**

Yet Another Reverse Proxy. It receives client requests and forwards them to the appropriate microservice. Files: ApiGateway/Program.cs and appsettings.json.

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
app.MapReverseProxy();
```
AddReverseProxy registers services; LoadFromConfig loads routes and clusters; MapReverseProxy enables forwarding. Routes match requests; clusters contain destinations.

**Q6. How does inter-service communication happen?**

Synchronous REST-based HTTP request-response communication through HttpClient. ReservationService calls TrainManagementService for fares and seats and PaymentService for payments. C# async/await avoids blocking threads while waiting for responses.

### 2. LLD and requirements

**Q7. What is LLD?** Low Level Design describes classes, methods, database tables, APIs, validations, relationships and business logic. It is a blueprint for implementation.

**Q8. HLD vs LLD?** HLD describes overall architecture and what to build; LLD describes detailed technical design and how to build it.

**Q9. How will you walk through your LLD?** First explain objectives and requirements, then architecture, microservices, database design, class relationships, APIs, workflows, validations and test cases.

**Q10. Explain LLD diagrams.**

| Diagram | Purpose |
|---|---|
| Architecture | Services and communication |
| Use case | Actor interactions |
| Class | Classes, methods and relationships |
| ER | Database entities and relationships |
| Sequence | Interactions in chronological order |
| Activity | Workflow and decisions |

**Q11. Explain the class diagram.** It represents static structure: classes, attributes, methods and relationships. For example AccountController depends on IAccountService, implemented by AccountService, which depends on IPassengerRepo, implemented by PassengerRepo. PassengerRepo uses DbContext. This is an illustrative dependency chain, not the original LLD diagram.

**Q12. Functional vs non-functional requirements?** Functional requirements describe what the system does: registration, login, search, booking, payment and cancellation. Non-functional requirements describe how well it operates: security, performance, scalability, reliability and maintainability. JWT supports security; layering and DI improve maintainability and testability.

### 3. Execution flow

**Q13. What happens when a user makes a request?**

Client → YARP → middleware → controller → service → repository → DbContext → SQL Server → response. Middleware handles exceptions, authentication and authorization. Controller receives input; service performs validations and business logic; repository performs data access. Direct Swagger requests can bypass YARP.

**Q14. Registration flow through all files.**

AccountController receives SignUpRequest. IAccountService defines the contract; AccountService validates name, email and password and checks duplicates. SecurityHelper generates salt and hashes the password. A Passenger entity is created with Role = Passenger. IPassengerRepo defines the data-access contract; PassengerRepo saves through PassengerDbContext into PassengerDB. The controller returns 201.

**Q15. Login flow.** AccountController receives email and password. AccountService retrieves the passenger through the repository. SecurityHelper verifies the password against stored hash and salt. Valid credentials produce a JWT with UserId, Email and Role. Invalid credentials return 401.

**Q16. Complete booking flow.** Register/login → search train → fare and availability → ReservationService validates → TrainManagementService reduces seats → ReservationService generates PNR and assigns seats, saves PendingPayment booking → PaymentService initiates payment → passenger confirms payment → callback updates booking to Confirmed.

**Q17. Cancellation flow.** ReservationService verifies ownership and status, coordinates applicable refund with PaymentService, restores seats through TrainManagementService and updates booking to Cancelled on success.

**Q18. Explain Program.cs.** Entry point that configures dependencies, database, authentication and middleware.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
// Database, DI and JWT configuration
var app = builder.Build();
app.UseMiddleware<ExceptionMiddleware>();
app.UseSwagger();
app.UseSwaggerUI();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```
CreateBuilder creates builder; Services registers dependencies; Build creates app; UseMiddleware adds middleware; authentication verifies identity; authorization checks permissions; MapControllers maps endpoints; Run starts server. Actual services also configure migrations and service-specific dependencies.

### 4. Dependency injection

**Q19. What is DI?** Providing required dependencies externally rather than creating them inside an object. Reduces coupling and improves testability.

**Q20. Which DI type?** Constructor injection.

```csharp
public class AccountController : ControllerBase
{
    private readonly IAccountService _service;
    public AccountController(IAccountService service)
    {
        _service = service;
    }
}
// Program.cs
builder.Services.AddScoped<IAccountService, AccountService>();
```
ASP.NET Core resolves AccountService when IAccountService is requested.

**Q21. DI lifecycles?** Transient: new instance on every resolution. Scoped: one instance per request scope. Singleton: one instance for application lifetime.

**Q22. Which lifecycle and why?** Mainly scoped for services, repositories and DbContext because operations relate to a request. Typed HttpClient instances are normally transient; IHttpContextAccessor is singleton.

**Q23. Why repository layer?** Separates data access from business logic. Repository interfaces allow database operations to be mocked in tests.

**Q24. Why interfaces?** Define contracts independently of implementation, reduce coupling and allow alternative or mock implementations.

### 5. JWT and authentication

**Q25. What is JWT?** JSON Web Token is a compact token used to transfer claims. My project uses signed JWTs for stateless authentication and role-based authorization.

**Q26. Parts of JWT?** Header (algorithm and type), payload (claims), signature (integrity and authenticity). Format: header.payload.signature.

**Q27. What are claims?** Information about the authenticated user. My custom claims are UserId, Email and Role.

**Q28. JWT workflow?** PassengerService verifies credentials and issues signed JWT. Client sends Authorization: Bearer token. Each protected microservice validates signature, issuer, audience and lifetime, then checks authorization.

**Q29. Where is JWT implemented?** SecurityHelper.cs generates token; Program.cs configures validation; appsettings.json holds configuration; controllers enforce roles; UserClaims.cs extracts identity in ReservationService.

**Q30. Where is expiry configured?** Jwt:ExpiryMinutes in appsettings.json. Previously verified default: 120 minutes. SecurityHelper reads it.

**Q31. JWT validation?**

```csharp
ValidateIssuer = true,
ValidateAudience = true,
ValidateIssuerSigningKey = true,
ValidateLifetime = true
```
Issuer checks token issuer; audience checks intended recipient; signing key supports signature validation; lifetime checks validity period.

**Q32. JWT packages?** Microsoft.AspNetCore.Authentication.JwtBearer. Token classes use System.IdentityModel.Tokens.Jwt and Microsoft.IdentityModel.Tokens namespaces.

**Q33. Authentication vs authorization?** Authentication verifies who the user is; authorization checks what they may do. `[Authorize(Roles = "Admin")]` restricts access to Admins.

**Q34. Types of tokens?** Access token accesses protected resources; refresh token obtains new access token; ID token provides identity information in OpenID Connect.

**Q35. Refresh token?** A credential used to obtain a new access token without logging in again. Not implemented in my project; future enhancement.

**Q36. Modified JWT?** Signature validation fails and the request is normally rejected with 401.

**Q37. Is JWT encrypted?** Not in my project. It is signed using HS256. Payload can be decoded; modifying it invalidates the signature. Never put passwords or secrets in it.

**Q38. Password security?** PBKDF2 with HMAC-SHA256, random salt, 100,000 iterations, 32-byte derived hash. Store hash and salt, not plaintext.

```csharp
var salt = RandomNumberGenerator.GetBytes(16);
var hash = Rfc2898DeriveBytes.Pbkdf2(
    password, salt, 100_000, HashAlgorithmName.SHA256, 32);
```
Actual previously documented snippet. Login recomputes the hash using stored salt and compares with FixedTimeEquals.

**Q39. What is salt?** Random value used in password hashing so identical passwords normally produce different stored hashes.

**Q40. Payment callback security?** PaymentService sends X-Service-Key alongside JWT. ReservationService validates the key before updating booking status, preventing ordinary authenticated passengers from directly changing payment status without the key.

### 6. Exception handling and middleware

**Q41. Exception handling?** Mechanism for handling runtime errors in a controlled manner.

**Q42. Try-catch-finally?**

```csharp
try { int number = int.Parse("abc"); }
catch (FormatException ex) { Console.WriteLine(ex.Message); }
finally { Console.WriteLine("Execution completed"); }
```
Try contains potentially failing code; catch handles exceptions; finally normally executes regardless; throw raises an exception.

**Q43. Middleware?** Component in the ASP.NET Core request pipeline that processes requests and responses. Examples: authentication, authorization and exception handling.

**Q44. Global exception handling?** Centralized mechanism catches unhandled exceptions and converts them to appropriate HTTP errors, avoiding repeated try-catch in controllers.

**Q45. Where implemented?** All four microservices: Helpers/ApiException.cs carries status; Helpers/ExceptionMiddleware.cs catches errors; Program.cs registers middleware; service classes throw business exceptions.

**Q46. Flow?** Request → ExceptionMiddleware → controller → service throws ApiException → middleware catches → HTTP status and JSON error. Duplicate email example: 400, `{"message":"Email is already registered."}`.

**Q47. Explain middleware code.** Simplified example:

```csharp
public async Task InvokeAsync(HttpContext context)
{
    try { await _next(context); }
    catch (ApiException ex)
    {
        context.Response.StatusCode = ex.StatusCode;
        await context.Response.WriteAsJsonAsync(new { message = ex.Message });
    }
    catch (Exception)
    {
        context.Response.StatusCode = 500;
        await context.Response.WriteAsJsonAsync(
            new { message = "An unexpected error occurred." });
    }
}
```
HttpContext contains request/response; _next executes remaining pipeline; downstream exceptions propagate back. Actual middleware also logs unexpected errors.

**Q48. Why register middleware first?** `app.UseMiddleware<ExceptionMiddleware>();` is registered early to catch downstream exceptions.

**Q49. Local vs global exception handling?** Local try-catch handles a specific operation. Global middleware handles unhandled exceptions centrally. Both can coexist.

### 7. Swagger and validations

**Q50. Swagger?** Tools for documenting and interactively testing REST APIs without a separate frontend.

**Q51. Implementation?** Swashbuckle.AspNetCore package. AddEndpointsApiExplorer discovers endpoint metadata; AddSwaggerGen registers OpenAPI generation; UseSwagger exposes document; UseSwaggerUI displays interface.

**Q52. JWT in Swagger?** Register/login, copy token, click Authorize, provide token. Swagger sends Bearer authorization header to protected APIs.

**Q53. Demonstrate validations.**

| Service | Invalid input | Expected status |
|---|---|---|
| Passenger | Empty name/email, invalid email, weak password, duplicate email | 400 |
| Passenger | Incorrect login password | 401 |
| Train | Duplicate train number | 400/409 (verify endpoint) |
| Train | Same source/destination, invalid distance, station order, class, capacity, fare | 400 |
| Reservation | Past date, invalid passenger count, age outside 1–120 | 400 |
| Reservation | Insufficient seats | 409 |
| Reservation | Unknown PNR | 404 |
| Reservation | Repeated cancellation | Rejected |
| Payment | Invalid amount | 400 |
| Payment | Duplicate initiation | 409 |
| Payment | Another passenger's payment | 404 |
| Security | Missing/invalid JWT | 401 |
| Security | Passenger accessing Admin API | 403 |
| Security | Callback without service key | 401 |

Verify exact messages and endpoint-specific codes in current Swagger.

**Q54. Where are validations applied?** Primarily business rules in service layer, request model binding at API boundary, database constraints for data integrity.

**Q55. Validation attributes?** Data annotations such as [Required], [EmailAddress], [Range(1,120)]. These are general examples; project primarily uses explicit business conditions. Verify actual DTOs before claiming attributes are used.

**Q56. Application vs database validation?** Application checks business rules before saving; database enforces keys, unique indexes, foreign keys and check constraints. Duplicate email is checked by AccountService and unique index.

### 8. NUnit and Moq

**Q57. Unit testing?** Testing individual methods/components independently against expected behavior.

**Q58. NUnit?** .NET testing framework used for business logic, validation and security tests.

**Q59. AAA?** Arrange prepares inputs/dependencies, Act executes method, Assert verifies result.

```csharp
[Test]
public void AdditionTest()
{
    // Arrange
    int a = 10, b = 20;
    // Act
    int result = a + b;
    // Assert
    Assert.That(result, Is.EqualTo(30));
}
```

**Q60. Moq and why?** Mocking framework creates substitute dependencies so business logic can be tested without live SQL or external services. `var mockRepo = new Mock<IPassengerRepo>();`

**Q61. Important methods?** [TestFixture] identifies test class; [Test] identifies test; [SetUp] runs before each test; Assert.That verifies result; Assert.ThrowsAsync verifies exception; Mock creates dependency; Setup configures behavior; ReturnsAsync configures asynchronous result; Verify checks calls; It.IsAny matches any argument of specified type.

**Q62. Test count?** Last verified 46 passed: Passenger 8, Train 12, Reservation 11, Payment 12, Gateway 3. Run again to confirm.

**Q63. Run tests?**

```powershell
dotnet test
dotnet test .\Railway.Tests
dotnet test --logger "console;verbosity=detailed"
dotnet test --filter "FullyQualifiedName~AccountServiceTests"
```

**Q64. Unit vs integration testing?** Unit tests isolate components, often using mocks. Integration tests verify components working together, e.g. gateway forwarding. End-to-end tests verify entire business workflows.

### 9. Database concepts

**Q65. Database design?** Four databases, nine business tables: PassengerDB (Passenger); TrainDB (Train, Station, TrainClass, Fare, Availability); ReservationDB (Booking, BookingPassenger); PaymentDB (Payment).

**Q66. One-to-many?** One parent record relates to many child records. Booking.BookingId → many BookingPassenger rows through BookingId foreign key. Other examples: Train → Station, Train → TrainClass.

**Q67. Navigation property?** EF Core property representing related entities, e.g. `public ICollection<BookingPassenger> Passengers { get; set; }` in Booking (illustrative).

**Q68. Logical reference?** Identifier linking records without physical FK. ReservationDB.UserId refers to PassengerDB.UserId; separate databases maintain relationships through application logic.

**Q69. DbContext?** EF Core class managing queries, entity tracking, relationships and saving changes.

**Q70. DbSet?** Collection of entities that can be queried or modified.

```csharp
public DbSet<Passenger> Passengers { get; set; }
// Example usage
_context.Passengers.Add(passenger);
await _context.SaveChangesAsync();
```

**Q71. Migrations?** Create/update schema according to model changes. Database.Migrate() applies pending migrations at normal startup.

**Q72. DELETE vs TRUNCATE vs DROP?** DELETE removes selected rows and supports WHERE; normally retains identity counter. TRUNCATE removes all rows, retains table structure and resets identity. DROP removes entire table structure and data.

```sql
DELETE FROM Passenger WHERE UserId = 10;
TRUNCATE TABLE Passenger;
DROP TABLE Passenger;
```
Examples only: do not execute on project database.

### 10. C# concepts

**Q73. Encapsulation?** Combining data and methods while controlling direct access.

```csharp
class BankAccount
{
    private double balance;
    public void Deposit(double amount)
    {
        if (amount > 0) balance += amount;
    }
    public double GetBalance() { return balance; }
}
```

**Q74. Polymorphism?** One interface or method name can have different forms or implementations. Compile-time: overloading. Runtime: overriding.

```csharp
class Calculator
{
    public int Add(int a, int b) { return a + b; }
    public double Add(double a, double b) { return a + b; }
}
class Animal
{
    public virtual void Sound() { Console.WriteLine("Animal sound"); }
}
class Dog : Animal
{
    public override void Sound() { Console.WriteLine("Bark"); }
}
// Inside Main: Animal animal = new Dog(); animal.Sound();
// Output: Bark
```
Project example: interface dependencies allow real or mock implementations.

**Q75. readonly?** Field can be assigned at declaration or in constructor, not reassigned afterward. Example: `private readonly IPassengerRepo _repo;` prevents accidental dependency reassignment.

**Q76. Synchronous programming?** Operations execute sequentially; next operation waits for current operation to complete.

**Q77. Asynchronous programming?** Avoids blocking current thread while waiting for database or HTTP I/O; improves thread utilization.

**Q78. async/await?** async allows await; await asynchronously waits for completion; Task<T> represents an operation returning a value.

```csharp
public async Task<Passenger?> GetPassenger(int id)
{
    return await _context.Passengers.FindAsync(id);
}
```
Illustrative EF example. Project uses async/await for database and HTTP operations.

**Q79. Fibonacci code?**

```csharp
using System;
class Program
{
    static void Main()
    {
        int n = int.Parse(Console.ReadLine());
        int a = 0, b = 1;
        for (int i = 0; i < n; i++)
        {
            Console.Write(a + " ");
            int next = a + b;
            a = b;
            b = next;
        }
    }
}
```
Input 7 → 0 1 1 2 3 5 8. Each iteration prints a, calculates next, shifts a and b. O(n) time, O(1) space.

### 11. API and web concepts

**Q80. REST API?** Architectural approach for communication using resource-based endpoints and standard HTTP methods. Project exchanges JSON.

**Q81. HTTP methods?** GET retrieves; POST creates or performs operation; PUT replaces/updates; PATCH partially updates; DELETE removes.

**Q82. PUT vs PATCH?** PUT generally replaces complete resource; PATCH modifies selected properties. Example: complete train details vs only train name.

**Q83. JSON response?** HTTP response containing JSON data. Example: `{"message":"Registration successful","userId":10,"role":"Passenger"}`. Ok() and BadRequest() can return objects serialized into JSON.

**Q84. IActionResult?** Interface allowing controllers to return different HTTP responses.

```csharp
public IActionResult CheckAge(int age)
{
    if (age < 18) return BadRequest("Invalid age");
    return Ok("Valid age");
}
```

**Q85. HTTP status codes?**

| Code | Meaning | Example |
|---|---|---|
| 200 | OK | Login |
| 201 | Created | Registration or booking |
| 204 | No Content | Success without body |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Invalid credentials/token |
| 403 | Forbidden | Passenger accessing Admin API |
| 404 | Not Found | Unknown train/booking |
| 409 | Conflict | Insufficient seats |
| 500 | Internal Server Error | Unexpected failure |

**Q86. CORS?** Cross-Origin Resource Sharing controls whether browsers allow a web application from one origin to access another. Example: frontend port 3000 calling API port 5001.

**Q87. CORS challenges?** If no CORS configured: My project primarily uses backend Swagger testing. Server-side HttpClient is not restricted by browser CORS. For a separate frontend, I would configure trusted origins. Verify AddCors/UseCors before claiming implementation; do not invent challenges.

### 12. Challenges and future scope

**Q88. Development challenges?** Coordinating independent services and maintaining data consistency during booking, seat reduction and payment; consistent JWT authentication; securing callbacks and payment ownership; centralized errors.

**Q89. Future scope?** Frontend, real payment gateway, refresh tokens, password reset, monitoring, distributed transaction handling, independent deployment and scaling.

**Q90. Why separate databases?** Each service owns its data, reduces direct dependencies and permits independent schema changes. Cross-database consistency requires coordination.

**Q91. Why DTOs?** Data Transfer Objects carry only required request/response data, avoid exposing database entities directly and control API contracts.

**Q92. Why simulated payment?** Demonstrates reservation workflows, payment statuses and inter-service communication without real financial transactions.

## Important cross-questions

| Question | Short answer |
|---|---|
| Same email for two users? | Application check and unique index prevent duplicates. |
| Can registration create Admin? | No, role is hardcoded Passenger. |
| How is Admin created? | AdminSeeder at startup. |
| Restart creates another Admin? | No, existing Admin check. |
| Passenger access Admin APIs? | No, role authorization. |
| YARP generates JWT? | No, PassengerService. |
| Every service validates JWT? | Four business services configure validation. |
| JWT stored in DB? | No. |
| PassengerDB needed on every request? | No, token validated independently. |
| Same password different hashes? | Yes, random salt. |
| Two users book last seat? | Conditional database updates protect seat count. |
| Payment initiation fails? | Mark PaymentFailed and attempt seat restoration. |
| Service unavailable? | Handle downstream failure and return error. |
| Delete train with bookings? | ReservationService check prevents deletion. |
| Why decimal for fare? | Suitable monetary precision. |
| Why private readonly? | Restrict access and prevent reassignment. |
| Remove DI registration? | Dependency resolution fails. |
| SaveChangesAsync? | Persist tracked changes asynchronously. |
| Unit tests need SQL? | Mocked business tests do not. |
| Refresh token? | Not implemented. |
| Production-ready? | Functional training project; security, resilience and deployment improvements remain. |

## Which file to open?

| Topic | File |
|---|---|
| JWT generation/password hashing | SecurityHelper.cs |
| JWT validation/DI/Swagger | Program.cs |
| JWT expiry/connection string | appsettings.json |
| Admin creation | AdminSeeder.cs |
| Registration/login | AccountService.cs |
| Passenger queries | PassengerRepo.cs |
| Relationships | TrainDbContext.cs / ReservationDbContext.cs |
| Navigation properties | Train.cs / Booking.cs |
| Fare and train validation | TrainService.cs |
| Seat reduction | TrainRepo.cs |
| Booking/PNR/cancellation | TicketService.cs |
| Payment/refund | PaymentService.cs |
| Inter-service communication | TrainClient.cs / PaymentClient.cs / ReservationClient.cs |
| Callback security | TicketsController.cs / ReservationClient.cs |
| Global exceptions | ExceptionMiddleware.cs |
| Custom exception | ApiException.cs |
| YARP | ApiGateway/appsettings.json |
| NUnit/Moq | Railway.Tests folder |

## Practical demo

Run in five separate terminals from project root:

```powershell
dotnet run --project ApiGateway
dotnet run --project PassengerService
dotnet run --project TrainManagementService
dotnet run --project ReservationService
dotnet run --project PaymentService
```

Swagger: http://localhost:5001/swagger, http://localhost:5002/swagger, http://localhost:5003/swagger, http://localhost:5004/swagger.

- [ ] Start all applications and run tests.
- [ ] Register Passenger; demonstrate duplicate email.
- [ ] Login as Passenger and Admin; copy respective tokens.
- [ ] Create train, stations, class and fare as Admin.
- [ ] Search, check fare and seats as Passenger.
- [ ] Book two passengers, confirm payment, verify PNR/status.
- [ ] Cancel booking; verify refund and restored seats.
- [ ] Demonstrate 401 and 403.

## Last-minute study plan (2 hours 40 minutes)

Architecture and registration 25 min; JWT 25 min; DI and Program.cs 20 min; exceptions 20 min; Swagger and tests 20 min; database and LLD 20 min; C# and HTTP 15 min; cross-questions 15 min.

---

## Part 2 — PassengerService: every folder and file

Port 5001 | PassengerDB | Identity service | Registration, login, JWT and Admin seeding. No direct inter-service HTTP calls.

### Controllers — HTTP entry point

| File | Purpose and important points |
|---|---|
| AccountController.cs | Receives HTTP requests, binds DTOs, delegates to IAccountService. Register returns 201 with message, userId, role; Login returns 200 with SignInResponse. Route api/account. Both endpoints anonymous. Constructor injection. |

### Services — business logic

| File | Purpose and important points |
|---|---|
| AccountService.cs | Contains both IAccountService and AccountService. Register (lines 26–70): required fields, trim name/email, length, email format, password strength, duplicate check, hash, hardcode Passenger role, save, catch DbUpdateException. Login (72–88): required credentials, lookup, verify hash, return JWT or 401. |

### Repositories — data access

| File | Purpose and important points |
|---|---|
| PassengerRepo.cs | Contains IPassengerRepo and PassengerRepo. GetByEmail trims/lowercases email and uses asynchronous EF query; Add saves entity; AdminExists checks role. Important: LINQ, FirstOrDefaultAsync, AnyAsync, SaveChangesAsync, DI. |

The interfaces are in the same files as implementations according to the folder guide; they are not separate .cs files.

### Models — persistent entity

| File | Purpose and important points |
|---|---|
| Passenger.cs | Represents Passenger table. UserId, FullName, Email, PasswordHash, PasswordSalt, Role. Hash/salt byte arrays. Default role Passenger. Admin and Passenger share table. No plaintext password column. |

### DTOs — API contracts

| File | Purpose and important points |
|---|---|
| SignUpRequest.cs | Registration input: FullName, Email, Password. Does not allow caller to choose Role. |
| SignInRequest.cs | Login input: Email, Password. |
| SignInResponse.cs | Login output: Message, Token, UserId, Role. Does not expose hash/salt. |

### Data — EF Core configuration

| File | Purpose and important points |
|---|---|
| PassengerDbContext.cs | DbSet<Passenger>, maps Passenger table, UserId primary key, name/email max 100, role max 20, unique Email index. Fluent API, OnModelCreating. |
| PassengerDbContextFactory.cs | Design-time context creation for dotnet ef commands. Implements IDesignTimeDbContextFactory and reads configuration. Not the normal request-time DI path. |

### Helpers — reusable security and error handling

| File | Purpose and important points |
|---|---|
| SecurityHelper.cs | HashPassword: random 16-byte salt, PBKDF2 HMAC-SHA256, 100,000 iterations, 32-byte hash. VerifyPassword: recompute and FixedTimeEquals. CreateToken: HS256, UserId/Email/Role, issuer/audience, default 120 min. IsValidEmail: MailAddress. IsStrongPassword: minimum 8, uppercase, lowercase, digit, special non-whitespace character. |
| AdminSeeder.cs | SeedAdmin after migration. AdminExists prevents repeated creation. Reads Admin configuration, skips missing credentials or duplicate email, hashes password, saves Role Admin. Does not update existing Admin password on restart. |
| ApiException.cs | Custom exception carrying HTTP StatusCode and message. Services throw it for business errors. |
| ExceptionMiddleware.cs | InvokeAsync wraps next middleware in try/catch. ApiException → its status and JSON message; unexpected exception → log and generic 500. Registered early in Program.cs. |

### Migrations — database schema history

| File | Purpose and important points |
|---|---|
| 20261121200419_InitialCreate.cs | Creates Passenger table and unique Email index. Up applies schema; Down reverses it. |
| 20261121200419_InitialCreate.Designer.cs | Generated migration model metadata. |
| PassengerDbContextModelSnapshot.cs | EF Core's latest model snapshot, used to calculate future migration differences. Do not edit generated files casually. |

### Properties — local startup profile

| File | Purpose and important points |
|---|---|
| launchSettings.json | Local port 5001, Development environment, Swagger launch profile. Development enables user-secrets loading. |

### Root files — configuration and startup

| File | Purpose and important points |
|---|---|
| Program.cs | Entry point. Registers controllers, Swagger Bearer, SQL Server DbContext, JWT validation, scoped repository/service/helper/seeder. Builds app, exception middleware first, Swagger, authentication, authorization, controllers. Migrates and seeds Admin outside Testing. |
| appsettings.json | ConnectionStrings:PassengerDB; Jwt key/issuer/audience/expiry; Admin configuration. Never expose real secrets. |
| appsettings.Development.json | Development logging settings. |
| PassengerService.csproj | Project definition: net10.0, nullable, implicit usings, user-secrets ID, EF/JWT/Swagger packages. |
| PassengerService.http | Sample registration/login HTTP requests for manual testing. |

Generated bin/ contains compiled output; obj/ contains intermediate build files. Neither is business logic.

### Important code to recognize quickly

| Code / concept | Meaning |
|---|---|
| AddScoped<IPassengerRepo, PassengerRepo>() | Register repository implementation per request scope. |
| AddScoped<IAccountService, AccountService>() | Resolve account service through interface. |
| private readonly | Injected dependency cannot be reassigned after construction. |
| UseSqlServer(GetConnectionString("PassengerDB")) | Configure EF Core SQL Server connection. |
| MapInboundClaims = false | Preserve original JWT claim names. |
| RoleClaimType = "Role" | Tell authorization which claim contains role. |
| Database.Migrate() | Apply pending migrations. |
| Role = "Passenger" | Prevent public registration from choosing Admin. |
| FixedTimeEquals | Compare password hashes without content-dependent timing. |
| FirstOrDefaultAsync | Retrieve first matching entity or default. |
| AnyAsync | Check whether matching row exists. |
| SaveChangesAsync | Persist changes to SQL Server. |
| throw new ApiException(...) | Raise business error for middleware. |

### PassengerService quick flow and viva

Registration: AccountController → SignUpRequest → AccountService → PassengerRepo duplicate check → SecurityHelper hashing → Passenger entity → PassengerRepo → PassengerDbContext → PassengerDB → 201.

Login: AccountController → SignInRequest → AccountService → PassengerRepo lookup → SecurityHelper verification → CreateToken → SignInResponse → 200.

Admin: Program.cs → migration → AdminSeeder → AdminExists → configuration → hash → repository save.

Errors: service throws ApiException → ExceptionMiddleware → JSON error response.

Key facts: registration does not return JWT; login does. Wrong password or unknown email returns same 401 message. Name/email trimmed, password not trimmed. JWT validation configured even though current identity endpoints are anonymous. No refresh token, password reset or lockout. Eight previously verified PassengerService tests (six AccountService, two AdminSeeder).

**30-second answer:** PassengerService is the identity service of my project. It handles registration, login, password hashing, JWT generation and Admin seeding. The controller receives requests, AccountService performs validations, SecurityHelper handles cryptography, and PassengerRepo interacts with PassengerDB through Entity Framework Core. I use constructor dependency injection and centralized exception handling to maintain separation of responsibilities and testability.

Source basis for Part 2: 03_PassengerService.md and 01_Complete_Folder_and_File_Structure.md. Line references reflect those guides, not a new source-code inspection. The latest Qoder master document and live repository were not inspected. Part 1 retains all 92 questions and answer substance in a compact text format; interactive diagrams and checklists are converted to text/tables.
