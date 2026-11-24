# 03 - PassengerService

**Port:** 5001  
**Database:** `PassengerDB`  
**Project:** `PassengerService/PassengerService.csproj`  
**Responsibility:** manage credentials, issue JWTs, seed the Admin account.

PassengerService is the identity service. It is the only service that knows a
password, the only service that creates a JWT, and the only service that writes
PassengerDB. It has no train, booking or payment data.

## 1. Folder structure

```text
PassengerService/
├── Controllers/AccountController.cs
├── Services/AccountService.cs
├── Repositories/PassengerRepo.cs
├── Models/Passenger.cs
├── DTOs/SignUpRequest.cs, SignInRequest.cs, SignInResponse.cs
├── Data/PassengerDbContext.cs, PassengerDbContextFactory.cs
├── Helpers/SecurityHelper.cs, AdminSeeder.cs,
│           ApiException.cs, ExceptionMiddleware.cs
├── Migrations/
├── appsettings.json, appsettings.Development.json
├── Properties/launchSettings.json
└── Program.cs
```

Layering: `AccountController` → `IAccountService` → `IPassengerRepo` →
`PassengerDbContext` → SQL Server. `SecurityHelper` is a supporting service used
by the account service and the seeder.

## 2. Startup and dependency injection

`Program.cs` performs these steps:

1. `AddControllers`, `AddEndpointsApiExplorer`, `AddSwaggerGen` with a Bearer
   scheme (`Program.cs:13-30`).
2. Register `PassengerDbContext` with
   `UseSqlServer(GetConnectionString("PassengerDB"))` (`Program.cs:32-33`).
3. Read `Jwt:Key`; throw at startup if missing (`Program.cs:35`).
4. Configure JWT bearer validation (`Program.cs:36-52`).
5. Register scoped `IPassengerRepo`, `SecurityHelper`, `IAccountService` and
   `AdminSeeder` (`Program.cs:55-58`).
6. Register `ExceptionMiddleware` first, then Swagger, authentication,
   authorization and controllers (`Program.cs:62-67`).
7. Outside `Testing`, run `Database.Migrate()` and `SeedAdmin()`
   (`Program.cs:69-75`).

Key JWT settings:

```csharp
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
```

Why `MapInboundClaims = false`: by default the JWT handler can rename claims
such as `role` to long WS-Federation URIs. Turning it off preserves the exact
claim names `UserId`, `Email` and `Role` that the code reads. `RoleClaimType =
"Role"` tells `IsInRole` and `[Authorize(Roles = ...)]` which claim to use.

Why `RequireHttpsMetadata = false`: local HTTP development. In a deployed system
this should be `true` and TLS should terminate at the gateway.

Interesting nuance: PassengerService configures authentication, but no endpoint
in this service has `[Authorize]`. It **issues** tokens; the other services
**validate** them. This is intentional. The configuration is still useful for a
future protected profile endpoint and proves the shared settings compile.

## 3. API endpoints

| Method | Path | Auth | Success | Main failure |
|---|---|---|---|---|
| POST | `/api/account/register` | anonymous | 201 `{ message, userId, role }` | 400 validation or duplicate |
| POST | `/api/account/login` | anonymous | 200 `{ message, token, userId, role }` | 400 missing fields, 401 bad credentials |

Through the gateway: `/gateway/passenger/register` and
`/gateway/passenger/login`.

### 3.1 Register

`AccountController.Register` (`AccountController.cs:18-28`) delegates to
`AccountService.Register` and wraps the tuple in a 201 response:

```json
{ "message": "Registration successful", "userId": 2, "role": "Passenger" }
```

It does not return a token. The client must log in.

### 3.2 Login

`AccountController.Login` (`AccountController.cs:30-35`) returns the
`SignInResponse` produced by the service:

```json
{
  "message": "Login successful",
  "token": "<JWT>",
  "userId": 2,
  "role": "Passenger"
}
```

The token is a real signed JWT. It is shown in the demo but must never be copied
into documentation or source control.

## 4. Entities and database

`Models/Passenger.cs`:

```csharp
public class Passenger
{
    public int UserId { get; set; }
    public string FullName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public byte[] PasswordHash { get; set; } = Array.Empty<byte>();
    public byte[] PasswordSalt { get; set; } = Array.Empty<byte>();
    public string Role { get; set; } = "Passenger";
}
```

`PassengerDbContext` maps it to table `Passenger`, key `UserId`, max lengths 100
for name/email, 20 for role, and a unique index on `Email`
(`PassengerDbContext.cs:16-26`).

There is no plaintext password column. `PasswordHash` and `PasswordSalt` are
byte arrays, stored as `varbinary(max)`.

## 5. Classes, interfaces and their purpose

| Type | File | Responsibility |
|---|---|---|
| `AccountController` | `Controllers/AccountController.cs` | HTTP binding and status codes |
| `IAccountService` / `AccountService` | `Services/AccountService.cs` | Registration and login rules |
| `IPassengerRepo` / `PassengerRepo` | `Repositories/PassengerRepo.cs` | EF queries: by email, add, Admin exists |
| `SecurityHelper` | `Helpers/SecurityHelper.cs` | PBKDF2, JWT, email/password validation |
| `AdminSeeder` | `Helpers/AdminSeeder.cs` | One-time Admin creation |
| `ApiException` | `Helpers/ApiException.cs` | Error with HTTP status |
| `ExceptionMiddleware` | `Helpers/ExceptionMiddleware.cs` | Converts exceptions to `{message}` |
| `PassengerDbContext` | `Data/PassengerDbContext.cs` | EF mapping |
| `PassengerDbContextFactory` | `Data/PassengerDbContextFactory.cs` | Design-time factory for `dotnet ef` |

Why the interfaces: they allow mocks in `AccountServiceTests` and
`AdminSeederTests`, and they keep the controller independent of EF. There is
exactly one implementation each, but the seam is still valuable for testing and
for explaining dependency inversion.

## 6. Registration workflow, step by step

`AccountService.Register` (`AccountService.cs:26-70`):

1. **Null and required check.** If the request is null, or name/email/password
   is whitespace, throw 400 `"Name, email and password are required."`.
2. **Trim** the name and email. Passwords are **not** trimmed, because spaces can
   be intentional characters.
3. **Name length** greater than 100 → 400.
4. **Email length** greater than 100 or invalid → 400 `"Email is not valid."`.
   `SecurityHelper.IsValidEmail` uses `System.Net.Mail.MailAddress` and also
   requires that the parsed address equals the input, which rejects display-name
   forms such as `"Name <a@b.com>"`.
5. **Password strength** → 400 with the exact rule:
   at least 8 characters, one uppercase, one lowercase, one digit and one
   non-alphanumeric, non-whitespace character
   (`SecurityHelper.IsStrongPassword`, lines 72-81).
6. **Duplicate check** with `GetByEmail(email)` → 400
   `"Email is already registered."`.
7. **Hash** the password (`SecurityHelper.HashPassword`, lines 20-25).
8. **Create entity** with `Role = "Passenger"`. Registration cannot create an
   Admin.
9. **Save**, catching `DbUpdateException` → 400 duplicate. This covers the race
   between two simultaneous registrations and the unique index.
10. Return `(UserId, Role)`.

`PassengerRepo.GetByEmail` compares `Email.ToLower()` with the trimmed,
lower-cased input (`PassengerRepo.cs:23-27`). SQL Server's default collation is
usually case-insensitive, but the explicit comparison makes the intent clear.

## 7. Password hashing details

```csharp
var salt = RandomNumberGenerator.GetBytes(16);
var hash = Rfc2898DeriveBytes.Pbkdf2(
    password, salt, 100_000, HashAlgorithmName.SHA256, 32);
```

- 16-byte cryptographically random salt per user.
- 100,000 PBKDF2 iterations with HMAC-SHA256.
- 32-byte derived key.
- Verification recomputes the hash with the stored salt and compares using
  `CryptographicOperations.FixedTimeEquals` to avoid timing leaks
  (`SecurityHelper.cs:27-31`).

Why PBKDF2: it is built into .NET, deliberately slow, and industry-accepted.
BCrypt or Argon2 would also be acceptable, but they add a package. MD5/SHA-1 are
not acceptable for passwords.

What is not implemented: password pepper, iteration re-hashing on login,
password reset, password history, account lockout.

## 8. Login workflow, step by step

`AccountService.Login` (`AccountService.cs:72-88`):

1. If request is null or email/password is whitespace → 400
   `"Email and password are required."`.
2. `GetByEmail(request.Email)`.
3. If the user is null **or** `VerifyPassword` fails → 401
   `"Invalid email or password."`. Using the same message for both cases avoids
   revealing which emails exist at login time.
4. Build `SignInResponse` with `"Login successful"`, a new token, `UserId` and
   `Role`.

Note: the email is not trimmed in `Login` before the repository call.
`GetByEmail` itself trims and lower-cases, so this is safe.

`CreateToken` (`SecurityHelper.cs:33-57`):

- Reads `Jwt:Key`; missing key throws `InvalidOperationException`.
- `Jwt:ExpiryMinutes` defaults to 120 if missing or unparseable.
- HS256 signing with a symmetric key.
- Claims: `UserId` (string), `Email`, `Role`.
- Issuer and audience come from configuration.

There is no `jti`, no refresh token and no revocation list. A stolen token is
valid until it expires.

## 9. Admin seeding

`AdminSeeder.SeedAdmin` (`AdminSeeder.cs:21-53`):

1. If any Passenger has `Role == "Admin"`, return. This makes startup
   idempotent.
2. Read `Admin:Email`, `Admin:Password`, `Admin:FullName`.
3. If email or password is missing/whitespace, log a warning and return. This is
   why a fresh database with an empty tracked password has no Admin.
4. If the email already belongs to another row (for example a passenger),
   log a warning and return. It does **not** promote the existing row.
5. Hash the password, insert a `Passenger` with `Role = "Admin"`, and log the
   email (never the password).

The seeder runs at startup only, after migrations, outside `Testing`. Changing
`Admin:Password` later does **not** update the existing Admin. To rotate it, the
row must be changed manually or the database recreated.

Why seed instead of an Admin registration endpoint: a public or even
authenticated endpoint that can create Admins is a privilege-escalation risk.
Seeding uses server-side configuration.

## 10. Exception handling and status codes

`ExceptionMiddleware` (`ExceptionMiddleware.cs:14-33`):

- `ApiException` → its status and `{ "message": "..." }`.
- Any other exception → log and 500 `"An unexpected error occurred."`.
- No stack trace is returned to the client.

Status codes from this service:

| Code | Cause |
|---|---|
| 200 | Successful login |
| 201 | Successful registration |
| 400 | Missing fields, invalid name/email/password, duplicate email |
| 401 | Wrong email or password |
| 500 | Unexpected database or configuration failure |

Model-binding errors (for example malformed JSON) are handled by
`[ApiController]` and return a ValidationProblemDetails 400, which has a
different shape from `{message}`. This is a small inconsistency worth knowing.

## 11. Inter-service interaction and security

PassengerService calls no other service. It only issues tokens that the other
services validate.

Security controls implemented:

- PBKDF2 hashing with salt and fixed-time comparison.
- Unique email index.
- Strong-password rule.
- Role assigned by the server, never by the request.
- JWT signing; the tracked key is a development placeholder that must be
  overridden outside Git for real use.
- Admin seeding from configuration.
- Uniform 401 message at login.

Security limitations:

- No rate limiting or brute-force lockout on login.
- No refresh, revocation or logout.
- Registration reveals whether an email is already registered (400 vs 201).
- Swagger is enabled unconditionally.
- HTTP only in development; no HTTPS redirection.
- Any valid JWT can authenticate to the other services; PassengerService has no
  additional device or session binding.

## 12. Theory: async, EF Core and configuration

- `async`/`await` on database calls frees the request thread while SQL Server
  works. The methods return `Task`/`Task<T>`.
- EF Core translates LINQ (`FirstOrDefaultAsync`, `AnyAsync`) into SQL.
- `SaveChangesAsync` wraps the insert in a transaction.
- Configuration comes from `appsettings.json`, environment-specific JSON,
  environment variables and user-secrets. Later providers override earlier ones.
- User-secrets load only in Development, which is why `dotnet run` uses
  `launchSettings.json` with `ASPNETCORE_ENVIRONMENT=Development`.

## 13. Why this design versus alternatives

| Alternative | Trade-off |
|---|---|
| Issue tokens in the gateway | Gateway would need password storage and hashing, making it a security-critical monolith |
| Server-side sessions | Four services would need a shared session store or sticky sessions |
| Separate Admin table | Duplicate login and password logic |
| AspNetCore.Identity | Much more complete, but heavy for a PoC and hides the learning details |
| BCrypt package | Strong, but adds a dependency; PBKDF2 is built in |

## 14. Edge cases to demonstrate

| Input | Result |
|---|---|
| `"  Rohan  "` | Saved as `"Rohan"` |
| Email with uppercase | Lookup is case-insensitive |
| Password `"Rohan@1234"` | Accepted |
| Password `"password"` | 400 (no uppercase/digit/special) |
| Password of 7 characters | 400 |
| `"not-an-email"` | 400 |
| Duplicate email with different case | 400 through the repository lookup |
| Two identical registrations at the same time | One succeeds; the other hits the unique index and is mapped to 400 |
| Login with an unknown email | 401, same message as a wrong password |
| Admin login before seeding | 401 until the Admin row exists |
| Restart with an existing Admin | Seeder returns immediately |

## 15. Viva questions (25+)

**Q1. Why does PassengerService exist separately from ReservationService?**
Identity changes for different reasons than bookings. Keeping passwords and
token issuing in one small service limits the blast radius and lets other
services validate tokens without owning credentials.

Follow-up: *Then why not put it in the gateway?* The gateway would become a
business service and a single point of credential compromise.

**Q2. Why store a salt separately?**
The salt must be available to recompute the hash during login. It is not secret,
but it must be unique per user to prevent rainbow-table reuse.

Follow-up: *Why 16 bytes?* It is a standard random salt size, large enough that
collisions are negligible.

**Q3. Why 100,000 PBKDF2 iterations?**
It makes each guess expensive for an attacker while keeping one legitimate login
fast enough. The value is a tunable cost parameter.

**Q4. Why compare hashes with `FixedTimeEquals`?**
A normal byte comparison can return early on the first difference, leaking
timing information. Fixed-time comparison does not.

**Q5. Why is the password not trimmed?**
Leading or trailing spaces can be intentional password characters. Trimming
would silently change the credential.

**Q6. Why is email trimmed and compared case-insensitively?**
Email addresses are practically case-insensitive for login, and users often type
extra spaces. The unique index plus the lookup prevent duplicate accounts that
differ only by case (assuming the database collation is case-insensitive).

**Q7. What exactly is inside your JWT?**
`UserId`, `Email`, `Role`, plus issuer, audience, expiry and signature. No
password or sensitive personal data.

**Q8. Why `MapInboundClaims = false`?**
It preserves the claim names the code uses. Without it, the handler may remap
`Role` to a long URI and `[Authorize(Roles = "Admin")]` would not match.

**Q9. Why `RoleClaimType = "Role"`?**
It tells the authorization system which claim represents the role.

**Q10. Where is the signing key stored?**
The tracked `appsettings.json` contains the development placeholder
`REPLACE_WITH_LOCAL_DEV_JWT_SIGNING_KEY` in all four services. Startup rejects
only a missing key, not the placeholder, so the developer must override
`Jwt:Key` with the same non-public value in every service through .NET
user-secrets or an environment variable. Leaving the placeholder in place is a
documented limitation.

**Q11. What happens if the key is missing?**
PassengerService throws `InvalidOperationException` at startup
(`Program.cs:35`). It does not start with an unusable configuration.

**Q12. Why does registration always assign Passenger?**
To prevent privilege escalation. The request has no role field, and the service
hard-codes `"Passenger"` (`AccountService.cs:57`).

**Q13. How is the Admin created?**
`AdminSeeder` inserts one if no Admin exists and configuration provides an email
and password. It runs at startup after migrations.

**Q14. Can the Admin seeder overwrite an existing passenger?**
No. If the email is already used, it logs a warning and skips.

**Q15. Why does the seeder check `AdminExists` instead of `GetByEmail`?**
`AdminExists` answers "is there any Admin?" regardless of email. This prevents a
second Admin from being seeded if the configured email changes.

**Q16. Why not return a token from registration?**
It forces an explicit login and keeps one token-issuing path. It also matches
the demo contract.

**Q17. Why does login return `userId` and `role` as well as the token?**
The client can display the identity without decoding the JWT, and the demo can
show the role.

**Q18. What HTTP status do you return for a duplicate email and why?**
400. The LLD treats it as an invalid registration request. 409 would also be
defensible, but it would change the documented contract.

**Q19. Why do you return the same 401 for unknown email and wrong password?**
To avoid confirming which emails exist. The duplicate-registration check still
reveals this, which is a known limitation.

**Q20. Why is Swagger enabled in every environment?**
For the PoC demo. Production should enable it only in development or protect it.

**Q21. Why is there no `[Authorize]` endpoint here?**
This service's job is to issue tokens. Protected resources live in the other
services. The JWT configuration is still needed for consistency and future
endpoints.

**Q22. Why is the `PassengerDbContextFactory` needed?**
`dotnet ef` runs design-time code and can fail to construct the app's DI
container. The factory gives EF a direct way to build the context from
configuration.

**Q23. Why is `Database.Migrate()` skipped in Testing?**
Tests should not touch SQL Server. They mock the repository. Migrating would
make tests slow and environment-dependent.

**Q24. What happens if two users register the same email concurrently?**
Both may pass the lookup, but the unique index allows one insert. The other gets
`DbUpdateException`, which is converted to 400.

**Q25. Why does the repository use `ToLower()` in the query?**
To make the comparison explicitly case-insensitive. It can prevent index seeks
on very large tables; a computed normalized-email column or a case-insensitive
collation would be better at scale.

**Q26. Where would you add refresh tokens?**
A new table for refresh tokens with hashes and expiry, a refresh endpoint, and
rotation. The current JWT has only an access-token lifetime.

**Q27. How do you prove password hashing in the viva?**
Open `SecurityHelper.HashPassword`, show that only hash and salt are stored in
`Passenger`, and show `AccountServiceTests.Register_WithValidData...` verifying
the password against the saved hash.

**Q28. What is the biggest security gap in this service?**
No login rate limiting or lockout. An attacker can try passwords as fast as the
server accepts them.

**Q29. Is the service stateless?**
For authentication, yes: it issues a signed token and does not keep a session.
The only server state is the database.

**Q30. Why use `DateTime.UtcNow` for token expiry?**
JWT `exp` is defined in UTC seconds. Using local time would make tokens valid for
the wrong duration across time zones.
