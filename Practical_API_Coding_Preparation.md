# Practical API Coding Preparation

**For:** writing a simple microservice or API from scratch in Notepad  
**Based on:** the actual Online Railway Reservation System source code  
**Rule:** no project source is changed. All names below match the real project unless marked as a generic example.

---

## Say this in the first 20 seconds

> “I start with the entity because it defines the data. Then I create the DTO, the DbContext, the repository, the service and the controller. I finish with `appsettings.json` and `Program.cs`. At runtime the request goes Controller → Service → Repository → DbContext → SQL Server. `Program.cs` is written last because it needs all class names, but it runs first.”

```text
HTTP request → Controller → Service → Repository → DbContext → SQL Server
```

In this project, each interface and its class are in the **same file**. For example, `ITrainRepo` and `TrainRepo` are both in `TrainRepo.cs`.

---

## 1. Common template for any microservice

Use this order for a Train, Car, Flight, Product, Doctor or any other entity:

| Step | File | Job |
|---|---|---|
| 1 | `Models/Entity.cs` | Database row |
| 2 | `DTOs/EntityDto.cs` | JSON input/output shape |
| 3 | `Data/AppDbContext.cs` | `DbSet` and table rules |
| 4 | `Repositories/EntityRepo.cs` | Interface + EF Core queries |
| 5 | `Services/EntityService.cs` | Interface + validation and mapping |
| 6 | `Controllers/EntitiesController.cs` | Routes and status codes |
| 7 | `appsettings.json` | Connection string |
| 8 | `Program.cs` | DI, middleware, Swagger, migration |

Optional in the actual project:

| File | When needed |
|---|---|
| `Data/<Service>DbContextFactory.cs` | So `dotnet ef` can create migrations |
| `Helpers/ApiException.cs` | To throw 400/404/409 from the service |
| `Helpers/ExceptionMiddleware.cs` | To convert `ApiException` to JSON |
| `Clients/*.cs` | Only when calling another microservice |

### Actual project conventions to copy

| Topic | Actual convention |
|---|---|
| Table name | Singular: `Train`, `Booking`, `Payment` |
| `DbSet` name | Plural: `Trains`, `Bookings`, `Payments` |
| Key name | `<Entity>Id`: `TrainId`, `BookingId`, `PaymentId` |
| Repository | Interface and class in one file |
| Service | Interface and class in one file |
| DTO mapping | Manual `Map...` method; no AutoMapper |
| Validation | Manual checks in the service; no FluentValidation |
| Unit of Work | None; the repository calls `SaveChangesAsync` |
| Controller | Thin; no EF Core code |
| Startup | `Database.Migrate()` in every service |

---

## 2. File creation order and why

| Order | File | Why here |
|---|---|---|
| 1 | Entity | Everything needs the data shape |
| 2 | DTO | The API contract is decided before actions |
| 3 | DbContext | The entity must exist before mapping |
| 4 | Repository | Data access is the next dependency |
| 5 | Service | Business rules sit above data access |
| 6 | Controller | It only calls the service |
| 7 | `appsettings.json` | Startup needs the connection string |
| 8 | `Program.cs` | It needs every class name for DI |

**If asked “which file first?”:** “The entity first. Physically `dotnet new webapi` creates `Program.cs` first, but I write the feature from the entity outward and edit `Program.cs` last.”

**If asked about separate interface files:** “The project keeps each interface in the same file as its class. I follow that.”

---

## 3. What to write in each file

Complete generic CRUD example:

- Root project: `CatalogService`
- Entity: `Product`
- Database: `CatalogDB`
- Route: `api/products`

The root is `CatalogService` only to avoid a namespace/class name clash with `ProductService`. The railway project uses the same idea: `TrainManagementService` contains `TrainService`.

### 3.1 `Models/Product.cs`

```csharp
namespace CatalogService.Models;

public class Product
{
    public int ProductId { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

**Why:** This is one table row. The key follows the project style `<Entity>Id`.

**Connects to:** DbContext maps it; repository saves it; service creates it from a DTO.

### 3.2 `DTOs/ProductDto.cs`

```csharp
namespace CatalogService.DTOs;

public class ProductDto
{
    public int ProductId { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

**Why:** The API exchanges the DTO, not the entity. The actual project often uses one DTO for simple input and output, like `TrainDto`.

**Connects to:** Controller receives it from JSON; service maps it to `Product`.

### 3.3 `Data/ProductDbContext.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using CatalogService.Models;

namespace CatalogService.Data;

public class ProductDbContext : DbContext
{
    public ProductDbContext(DbContextOptions<ProductDbContext> options)
        : base(options) { }

    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>(entity =>
        {
            entity.ToTable("Product");
            entity.HasKey(p => p.ProductId);
            entity.Property(p => p.Name).HasMaxLength(100).IsRequired();
            entity.Property(p => p.Price).HasColumnType("decimal(10,2)");
        });
    }
}
```

**Why:** The `DbSet` is the table. `OnModelCreating` sets the real table name, key, size and type.

**Connects to:** `Program.cs` registers it with `AddDbContext`; the repository receives it by constructor injection.

### 3.4 `Repositories/ProductRepo.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using CatalogService.Data;
using CatalogService.Models;

namespace CatalogService.Repositories;

public interface IProductRepo
{
    Task<List<Product>> GetAll();
    Task<Product?> GetById(int id);
    Task Add(Product product);
    Task Update(Product product);
    Task Delete(Product product);
}

public class ProductRepo : IProductRepo
{
    private readonly ProductDbContext _db;

    public ProductRepo(ProductDbContext db)
    {
        _db = db;
    }

    public Task<List<Product>> GetAll()
        => _db.Products.OrderBy(p => p.ProductId).ToListAsync();

    public Task<Product?> GetById(int id)
        => _db.Products.FirstOrDefaultAsync(p => p.ProductId == id);

    public async Task Add(Product product)
    {
        _db.Products.Add(product);
        await _db.SaveChangesAsync();
    }

    public async Task Update(Product product)
    {
        _db.Products.Update(product);
        await _db.SaveChangesAsync();
    }

    public async Task Delete(Product product)
    {
        _db.Products.Remove(product);
        await _db.SaveChangesAsync();
    }
}
```

**Why:** All EF Core code stays in one place. The service does not know about `DbSet` or `SaveChanges`.

**Connects to:** Uses the DbContext; is injected into the service.

### 3.5 `Services/ProductService.cs`

```csharp
using CatalogService.DTOs;
using CatalogService.Helpers;
using CatalogService.Models;
using CatalogService.Repositories;

namespace CatalogService.Services;

public interface IProductService
{
    Task<List<ProductDto>> GetAll();
    Task<ProductDto> Get(int id);
    Task<int> Create(ProductDto dto);
    Task Update(int id, ProductDto dto);
    Task Delete(int id);
}

public class ProductService : IProductService
{
    private readonly IProductRepo _repo;

    public ProductService(IProductRepo repo)
    {
        _repo = repo;
    }

    public async Task<List<ProductDto>> GetAll()
        => (await _repo.GetAll()).Select(Map).ToList();

    public async Task<ProductDto> Get(int id)
    {
        var product = await _repo.GetById(id)
            ?? throw new ApiException(404, "Product not found.");
        return Map(product);
    }

    public async Task<int> Create(ProductDto dto)
    {
        if (string.IsNullOrWhiteSpace(dto.Name))
            throw new ApiException(400, "Name is required.");

        var product = new Product
        {
            Name = dto.Name.Trim(),
            Price = dto.Price
        };

        await _repo.Add(product);
        return product.ProductId;
    }

    public async Task Update(int id, ProductDto dto)
    {
        var product = await _repo.GetById(id)
            ?? throw new ApiException(404, "Product not found.");

        if (string.IsNullOrWhiteSpace(dto.Name))
            throw new ApiException(400, "Name is required.");

        product.Name = dto.Name.Trim();
        product.Price = dto.Price;
        await _repo.Update(product);
    }

    public async Task Delete(int id)
    {
        var product = await _repo.GetById(id)
            ?? throw new ApiException(404, "Product not found.");
        await _repo.Delete(product);
    }

    private static ProductDto Map(Product product)
    {
        return new ProductDto
        {
            ProductId = product.ProductId,
            Name = product.Name,
            Price = product.Price
        };
    }
}
```

**Why:** Validation, 404 rules and mapping belong here. The controller stays thin.

**Connects to:** Uses the repository and DTOs; is injected into the controller.

### 3.6 `Controllers/ProductsController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using CatalogService.DTOs;
using CatalogService.Services;

namespace CatalogService.Controllers;

[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;

    public ProductsController(IProductService service)
    {
        _service = service;
    }

    [HttpGet]
    public async Task<IActionResult> GetAll()
        => Ok(await _service.GetAll());

    [HttpGet("{id:int}")]
    public async Task<IActionResult> Get(int id)
        => Ok(await _service.Get(id));

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] ProductDto dto)
    {
        var id = await _service.Create(dto);
        return StatusCode(StatusCodes.Status201Created,
            new { message = "Product added", productId = id });
    }

    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(
        int id, [FromBody] ProductDto dto)
    {
        await _service.Update(id, dto);
        return Ok(new { message = "Product updated" });
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _service.Delete(id);
        return NoContent();
    }
}
```

**Why:** The controller handles only HTTP: route, verb, body and status.

**Connects to:** MVC creates it per request and injects `IProductService`.

| Verb | Route | Service method | Result |
|---|---|---|---|
| GET | `api/products` | `GetAll()` | 200 |
| GET | `api/products/{id:int}` | `Get(id)` | 200 |
| POST | `api/products` | `Create(dto)` | 201 |
| PUT | `api/products/{id:int}` | `Update(id, dto)` | 200 |
| DELETE | `api/products/{id:int}` | `Delete(id)` | 204 |

If only one operation is asked, keep all layers and write only the needed methods.

### 3.7 `appsettings.json`

```json
{
  "ConnectionStrings": {
    "CatalogDB": "Server=.\\SQLEXPRESS;Database=CatalogDB;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

**Why:** `Program.cs` reads `ConnectionStrings:CatalogDB`.

**Actual names:** `PassengerDB`, `TrainDB`, `ReservationDB`, `PaymentDB`.

### 3.8 `Program.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using CatalogService.Data;
using CatalogService.Helpers;
using CatalogService.Repositories;
using CatalogService.Services;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddDbContext<ProductDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("CatalogDB")));

builder.Services.AddScoped<IProductRepo, ProductRepo>();
builder.Services.AddScoped<IProductService, ProductService>();

var app = builder.Build();

app.UseMiddleware<ExceptionMiddleware>();
app.UseSwagger();
app.UseSwaggerUI();
app.MapControllers();

if (!app.Environment.IsEnvironment("Testing"))
{
    using var scope = app.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<ProductDbContext>();
    db.Database.Migrate();
}

app.Run();

public partial class Program { }
```

**Why each block exists:**

| Line | Purpose |
|---|---|
| `AddControllers()` | Finds controllers |
| `AddSwaggerGen()` / `UseSwagger()` | Test page |
| `AddDbContext` | Registers SQL Server and the DbContext |
| `AddScoped<IProductRepo, ProductRepo>()` | Tells DI which repo to create |
| `AddScoped<IProductService, ProductService>()` | Tells DI which service to create |
| `UseMiddleware<ExceptionMiddleware>()` | Converts `ApiException` to JSON |
| `MapControllers()` | Connects routes to actions |
| `Database.Migrate()` | Creates/updates tables at startup |
| `public partial class Program` | Lets the test project create the app |

The actual `Program.cs` also has JWT, Swagger bearer setup and typed `HttpClient` registrations. Add those only when the API needs authentication or calls another service.

### 3.9 `Helpers/ApiException.cs` and `Helpers/ExceptionMiddleware.cs`

```csharp
namespace CatalogService.Helpers;

public class ApiException : Exception
{
    public int StatusCode { get; }

    public ApiException(int statusCode, string message) : base(message)
    {
        StatusCode = statusCode;
    }
}
```

```csharp
namespace CatalogService.Helpers;

public class ExceptionMiddleware
{
    private readonly RequestDelegate _next;

    public ExceptionMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task Invoke(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (ApiException ex)
        {
            context.Response.StatusCode = ex.StatusCode;
            await context.Response.WriteAsJsonAsync(
                new { message = ex.Message });
        }
        catch
        {
            context.Response.StatusCode = 500;
            await context.Response.WriteAsJsonAsync(
                new { message = "An unexpected error occurred." });
        }
    }
}
```

The real middleware also logs unexpected errors with `ILogger`.

### 3.10 Optional: `Data/ProductDbContextFactory.cs`

Create this so `dotnet ef migrations add InitialCreate` can run without starting the web server. It builds a `ProductDbContext` from `appsettings.json`. The actual project has one factory in every service, for example `PassengerService/Data/PassengerDbContextFactory.cs`.

---

## 4. One simple API from each actual service

| Service | API | Pattern |
|---|---|---|
| PassengerService | `POST /api/account/register` | Create + validation + hashing |
| TrainManagementService | `GET /api/trains/{id}` | Read by ID + `Include` |
| ReservationService | `GET /api/tickets/{pnr}` | Read by business key |
| PaymentService | `GET /api/payments/{id}` | Protected read + ownership |

### 4.1 PassengerService — `POST /api/account/register`

Files: `Controllers/AccountController.cs`, `Services/AccountService.cs`, `Repositories/PassengerRepo.cs`, `Data/PassengerDbContext.cs`, `Models/Passenger.cs`, `DTOs/SignUpRequest.cs`, `Helpers/SecurityHelper.cs`.

```csharp
// Entity
public class Passenger
{
    public int UserId { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public byte[] PasswordHash { get; set; } = Array.Empty<byte>();
    public byte[] PasswordSalt { get; set; } = Array.Empty<byte>();
    public string Role { get; set; } = "Passenger";
}

// DTO
public class SignUpRequest
{
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}

// Controller: api/account
[HttpPost("register")]
public async Task<IActionResult> Register(SignUpRequest request)
{
    var (userId, role) = await _accounts.Register(request);
    return StatusCode(StatusCodes.Status201Created,
        new { message = "Registration successful", userId, role });
}
```

Core service and repository code:

```csharp
// AccountService.Register (shortened)
var email = request.Email.Trim();

if (await _repo.GetByEmail(email) != null)
    throw new ApiException(400, "Email is already registered.");

var (hash, salt) = _security.HashPassword(request.Password);
var passenger = new Passenger
{
    FullName = request.FullName.Trim(),
    Email = email,
    PasswordHash = hash,
    PasswordSalt = salt,
    Role = "Passenger"
};

await _repo.Add(passenger);
return (passenger.UserId, passenger.Role);

// PassengerRepo
public Task<Passenger?> GetByEmail(string email)
{
    var normalised = email.Trim().ToLower();
    return _db.Passengers
        .FirstOrDefaultAsync(p => p.Email.ToLower() == normalised);
}

public async Task Add(Passenger passenger)
{
    _db.Passengers.Add(passenger);
    await _db.SaveChangesAsync();
}
```

Flow: JSON → controller → `AccountService` → duplicate check → `SecurityHelper.HashPassword` → `Passenger` entity → `PassengerRepo.Add` → `SaveChangesAsync` → 201 with `userId` and `role`.

The actual `Register` also checks required fields, name length, email format and password strength at `PassengerService/Services/AccountService.cs:26`. The role is always forced to `"Passenger"`.

### 4.2 TrainManagementService — `GET /api/trains/{id}`

Files: `Controllers/TrainsController.cs`, `Services/TrainService.cs`, `Repositories/TrainRepo.cs`, `Models/Train.cs`, `DTOs/TrainDto.cs`.

```csharp
// Controller: api/trains
[HttpGet("{id:int}")]
public async Task<IActionResult> GetTrain(int id)
    => Ok(await _service.GetTrain(id));

// TrainService
public async Task<TrainDto> GetTrain(int id)
{
    var train = await _repo.GetTrain(id)
        ?? throw new ApiException(404, "Train not found.");
    return MapTrain(train);
}

// TrainRepo
public Task<Train?> GetTrain(int id)
{
    return _db.Trains
        .Include(t => t.Stations)
        .Include(t => t.Classes)
        .FirstOrDefaultAsync(t => t.TrainId == id);
}
```

`MapTrain` copies `TrainNo`, `Name`, `Source`, `Destination`, `Distance` and maps the station/class lists to DTOs.

Flow: URL `id` → controller → service → repository → SQL with `Include` for stations and classes → entity → DTO → 200 JSON. Without `Include`, the lists would be empty because this project does not use lazy loading.

### 4.3 ReservationService — `GET /api/tickets/{pnr}`

Files: `Controllers/TicketsController.cs`, `Services/TicketService.cs`, `Repositories/BookingRepo.cs`, `Models/Booking.cs`, `Models/BookingPassenger.cs`, `DTOs/TicketDto.cs`.

```csharp
// Controller: api/tickets; public in this POC
[HttpGet("{pnr}")]
public async Task<IActionResult> GetTicket(string pnr)
    => Ok(await _service.GetTicket(pnr));

// TicketService
public async Task<TicketDto> GetTicket(string pnr)
{
    var trimmed = (pnr ?? string.Empty).Trim();
    if (trimmed.Length == 0)
        throw new ApiException(400, "PNR is required.");

    var booking = await _repo.GetByPnr(trimmed)
        ?? throw new ApiException(404, "Booking not found.");

    return MapTicket(booking);
}

// BookingRepo
public Task<Booking?> GetByPnr(string pnr)
{
    return _db.Bookings
        .Include(b => b.BookingPassengers)
        .FirstOrDefaultAsync(b => b.PNR == pnr);
}
```

`MapTicket` copies the booking fields and maps `BookingPassengers` to `TicketPassengerDto` objects (`Name`, `Age`, `SeatNo`).

Flow: PNR → trim/validate → repo by `PNR` → include passengers → map to one `TicketDto` → 200 JSON or 400/404.

This example shows a read by a business key instead of a numeric ID.

### 4.4 PaymentService — `GET /api/payments/{id}`

Files: `Controllers/PaymentsController.cs`, `Services/PaymentService.cs`, `Repositories/PaymentRepo.cs`, `Models/Payment.cs`, `DTOs/PaymentDto.cs`.

```csharp
// Controller: api/payments
[HttpGet("{id:int}")]
[Authorize]
public async Task<IActionResult> GetPayment(int id)
    => Ok(await _service.GetPayment(id));

// PaymentService
public async Task<PaymentDto> GetPayment(int id)
{
    var payment = await _repo.GetById(id)
        ?? throw new ApiException(404, "Payment not found.");

    var caller = GetCaller();
    await EnsureOwnership(payment.BookingId, caller);

    return new PaymentDto
    {
        PaymentId = payment.PaymentId,
        BookingId = payment.BookingId,
        Amount = payment.Amount,
        Status = payment.Status,
        TransactionRef = payment.TransactionRef
    };
}

// PaymentRepo
public Task<Payment?> GetById(int paymentId)
    => _db.Payments.FirstOrDefaultAsync(
        p => p.PaymentId == paymentId);
```

Flow: token checked by `[Authorize]` → controller → service → repo → `GetCaller` reads `UserId`/`Role` claims → `EnsureOwnership` calls ReservationService for the booking owner (Admin bypasses) → `PaymentDto` → 200.

The controller stays thin; the ownership rule stays in the service.

---

## 5. Change the template for a random entity

For a `Car`:

| Generic | Car |
|---|---|
| `Product` | `Car` |
| `ProductId` | `CarId` |
| `Name` | `Model` |
| `Price` | `DailyRate` |
| `Products` | `Cars` |
| `Product` table | `Car` |
| `api/products` | `api/cars` |
| `CatalogDB` | `CarDB` |
| `IProductRepo` / `ProductRepo` | `ICarRepo` / `CarRepo` |
| `IProductService` / `ProductService` | `ICarService` / `CarService` |
| `ProductDto` | `CarDto` |
| `ProductsController` | `CarsController` |

```csharp
namespace CarService.Models;

public class Car
{
    public int CarId { get; set; }
    public string Model { get; set; } = string.Empty;
    public decimal DailyRate { get; set; }
}
```

Keep the same five actions:

```text
GET all, GET by id, POST, PUT, DELETE
```

Keep the same layers even if only one action is requested. Use the same folders and namespaces: `Models`, `DTOs`, `Data`, `Repositories`, `Services`, `Controllers`.

---

## 6. DI, database and layer connection

```text
ProductsController
    ↓ constructor gets IProductService
ProductService
    ↓ constructor gets IProductRepo
ProductRepo
    ↓ constructor gets ProductDbContext
ProductDbContext
    ↓ connection string from appsettings.json
SQL Server table Product
```

`Program.cs` registers the recipes:

```csharp
builder.Services.AddDbContext<ProductDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("CatalogDB")));

builder.Services.AddScoped<IProductRepo, ProductRepo>();
builder.Services.AddScoped<IProductService, ProductService>();
```

When a request arrives, ASP.NET Core creates the controller, sees `IProductService`, creates `ProductService`, sees `IProductRepo`, creates `ProductRepo`, sees `ProductDbContext`, creates it with SQL Server options, then calls the action. Never call `new ProductRepo()` or `new ProductDbContext()` yourself.

| Component | Lifetime |
|---|---|
| DbContext | Scoped (one per request) |
| Repository | Scoped |
| Service | Scoped |
| Controller | Per request |
| Typed `HttpClient` | Transient |
| `IHttpContextAccessor` | Singleton |

**Database flow:** connection string → `UseSqlServer` → `DbContext` → `DbSet` → LINQ → EF Core SQL → SQL Server.

**Migrations:** each real service has a `DbContextFactory` and a `Migrations` folder; startup calls `db.Database.Migrate()`. For a new project, run `dotnet ef migrations add InitialCreate` and `dotnet ef database update`.

**Authentication:** if the copied API needs JWT, add `[Authorize]` or `[Authorize(Roles = "Admin")]`, copy the JWT block from `TrainManagementService/Program.cs`, and put `UseAuthentication()` before `UseAuthorization()`.

---

## 7. File creation order versus execution flow

### Creation order

```text
Model → DTO → DbContext → Repository → Service → Controller
→ appsettings.json → Program.cs
```

This is for writing and dependencies. Each file refers only to files already written.

### Startup order

```text
Program.cs starts
→ reads appsettings.json
→ registers DbContext, repo and service
→ builds the app
→ creates the middleware pipeline
→ runs Database.Migrate()
→ starts listening
```

No controller or repository exists until a request arrives.

### Request order

```text
HTTP request
→ ExceptionMiddleware
→ Authentication (if [Authorize])
→ Authorization (role check)
→ routing selects the action
→ JSON/query/route binding
→ Controller
→ Service
→ Repository
→ DbContext
→ EF Core generates SQL
→ SQL Server
→ entity returns
→ service maps entity to DTO
→ controller returns 200/201/204
→ JSON response
```

If `ApiException` is thrown, it goes back to `ExceptionMiddleware`, which writes the status code and `{ "message": "..." }`.

**One sentence:** “Creation order is for me; startup order is `Program.cs` first; request order is Controller → Service → Repository → DbContext → SQL Server.”

**Gateway:** `Browser → YARP gateway → service controller → service → repo → db`. The gateway only forwards HTTP and the `Authorization` header. Each service has its own `Program.cs`, DI container and database.

---

## 8. Final memory sheet

| File | One-line purpose |
|---|---|
| Entity | Database row |
| DTO | JSON contract |
| DbContext | DbSet + table rules |
| Repo | EF Core + `SaveChangesAsync` |
| Service | Validation, 404, mapping |
| Controller | Route, verb, status code |
| `appsettings.json` | Connection string |
| `Program.cs` | DI, middleware, Swagger, migration |

| Situation | Code |
|---|---|
| GET success | 200 |
| POST success | 201 |
| PUT success | 200 |
| DELETE success | 204 |
| Bad input | 400 |
| Missing token | 401 |
| Wrong role | 403 |
| Missing row | 404 |
| Conflict | 409 |
| Unexpected error | 500 |

**Ten mistakes:** SQL in controller; `new` for repo/DbContext; missing `SaveChangesAsync`; returning entity instead of DTO; missing DI registration; missing `[FromBody]`; `void` instead of `Task`; missing `Include`; wrong auth middleware order; creating separate interface files against project convention.

**Final answer:** “I write the entity first, then DTO, DbContext, repository, service and controller. `appsettings.json` holds the connection string, and `Program.cs` registers everything and starts the app. At request time the flow is Controller → Service → Repository → DbContext → SQL Server, and the DTO is returned as JSON.”
