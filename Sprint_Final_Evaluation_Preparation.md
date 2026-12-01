# Sprint Final Evaluation Preparation

**Project:** Online Railway Reservation System  
**Prepared from:** the actual source code, configuration, database model and tests in this repository  
**Purpose:** a practical viva guide for an external-architect evaluation

> This guide describes the code as it exists today. It does not change any source code, database, configuration or feature. Where a concept is not implemented, it is marked clearly. Where the LLD and the code differ, the difference is listed in **Final Section D**.

---

## Quick Facts

| Item | Actual implementation |
|---|---|
| Architecture | Four microservices plus one YARP API Gateway |
| Services and ports | PassengerService `5001`, TrainManagementService `5002`, ReservationService `5003`, PaymentService `5004`, ApiGateway `5000` |
| Databases | `PassengerDB`, `TrainDB`, `ReservationDB`, `PaymentDB` — one per service |
| Tables | 9 tables in total: `Passenger`; `Train`, `Station`, `TrainClass`, `Fare`, `Availability`; `Booking`, `BookingPassenger`; `Payment` |
| Gateway routes | 6 public routes: passenger, train, fare, seats, reservation, payment |
| Technology | .NET 10, ASP.NET Core Web API, EF Core 10.0.15, SQL Server Express, JWT Bearer, YARP 2.3.0, Swagger/Swashbuckle 6.6.2 |
| Testing | NUnit 3.14, Moq 4.20.72; **46 test cases in 12 test fixtures; 46 passed, 0 failed** (verified by `dotnet test`) |
| Email | SMTP through `System.Net.Mail.SmtpClient`; best-effort, not a guaranteed delivery system |
| API style | REST over HTTP with JSON; synchronous service-to-service calls |
| Authentication | JWT HS256; claims `UserId`, `Email`, `Role`; default expiry 120 minutes |
| Frontend | No Angular or other frontend source is included in this repository; Swagger UI is used for demonstration |

**How to use this guide:** Read the short answer first, then the “In my project” line. If the external architect asks you to open the code, use **Final Section B** to find the file immediately.

## Contents

| Section | Topic |
|---|---|
| [A](#section-a--project-overview-architecture-and-lld) | Project overview, architecture and LLD |
| [B](#section-b--microservices-communication-and-api-gateway) | Microservices communication and API Gateway |
| [C](#section-c--middleware-and-exception-handling) | Middleware and exception handling |
| [D](#section-d--dependency-injection) | Dependency Injection |
| [E](#section-e--jwt-authentication-and-authorization) | JWT, authentication and authorization |
| [F](#section-f--rest-api-controllers-and-dtos) | REST API, controllers and DTOs |
| [G](#section-g--validations-and-business-logic) | Validations and business logic |
| [H](#section-h--database-ef-core-and-adonet) | Database, EF Core and ADO.NET |
| [I](#section-i--linq-asyncawait-and-c-fundamentals) | LINQ, async/await and C# fundamentals |
| [J](#section-j--unit-testing-and-swagger) | Unit testing and Swagger |
| [K](#section-k--sql-questions-microsoft-sql-server) | SQL questions (Microsoft SQL Server) |
| [L](#section-l--practical-coding-questions) | Practical coding questions |
| [Final A](#final-section-a--most-important-questions-top-25) | Top 25 most important questions |
| [Final B](#final-section-b--project-code-navigation-cheat-sheet) | Code navigation cheat sheet |
| [Final C](#final-section-c--project-demonstration-flow) | Project demonstration flow |
| [Final D](#final-section-d--implementation-verification) | Implementation verification and LLD differences |

---

# Section A — Project Overview, Architecture and LLD

## A1. Brief introduction to the project

**Answer:** My project is an Online Railway Reservation System built with ASP.NET Core microservices. A passenger can register, log in, search trains, check seats, calculate fare, book a ticket, pay, view the ticket and cancel it. An admin can manage trains, stations, classes and fares. The system is split into four services, each with its own SQL Server database, and a YARP API Gateway in front.

**In my project:** The four services are PassengerService, TrainManagementService, ReservationService and PaymentService. ReservationService coordinates booking and cancellation. PaymentService handles payment records. The gateway is the single public entry point.

**Code location:** `PassengerService/`, `TrainManagementService/`, `ReservationService/`, `PaymentService/`, `ApiGateway/`.

## A2. Complete project architecture

**Answer:** The client calls the YARP gateway on port 5000. The gateway forwards the request to the correct service using path-based routes. Each service has its own controller, service, repository, DbContext and database. Services also call each other directly over HTTP for business operations. ReservationService calls TrainManagementService for train data, fare and seats, and calls PaymentService to start a payment or refund. PaymentService calls ReservationService back to update the booking after payment. TrainManagementService calls ReservationService before deleting a train, to check whether bookings exist. Only ReservationService sends email through SMTP.

**In my project:** External traffic goes through `http://localhost:5000`. Internal traffic goes directly to `http://localhost:5001` to `5004`; internal paths such as `/internal/...` are not exposed by the gateway.

**Code location:** `ApiGateway/Program.cs`, `ApiGateway/appsettings.json`, and the four service `Program.cs` files.

## A3. Architecture diagram in the LLD

**Answer:** The LLD architecture diagram shows a client at the top, the YARP gateway below it, and four services below the gateway. Each service is drawn with its own database. Solid arrows show HTTP calls. The diagram also shows an SMTP server connected only to ReservationService. The diagram is a high-level picture; it does not show every class or method.

**In my project:** The actual ports are 5000 for the gateway, 5001 to 5004 for the services. The databases are separate. The implementation adds two internal endpoints and a service-key check that are not in the original diagram; these are security additions.

**Code location:** LLD architecture diagram (Figure 3 in the LLD material); actual routing in `ApiGateway/appsettings.json`.

## A4. Complete end-to-end project flow

**Answer:** The normal flow is:

1. A passenger registers or logs in at PassengerService. Login returns a JWT.
2. An admin logs in and creates a train, its stations, its classes and a fare.
3. A passenger searches trains by source, destination and date.
4. The passenger asks for a fare quote for a segment and class.
5. The passenger checks seat availability.
6. The passenger books one to six travellers.
7. ReservationService validates the request, gets the train and quote from TrainManagementService, reduces seats, assigns seat numbers, saves the booking as `PendingPayment`, and asks PaymentService to create a pending payment.
8. The passenger confirms payment. PaymentService saves the payment and calls ReservationService back. ReservationService marks the booking `Confirmed` and sends a best-effort email.
9. The passenger can view the ticket by PNR, view their own tickets, or cancel. Cancellation refunds a confirmed payment and restores seats.

**In my project:** Each step is a real HTTP request. There is no message queue and no distributed transaction. When a later step fails, the code uses compensation, such as restoring seats.

**Code location:** `ReservationService/Services/TicketService.cs`, `PaymentService/Services/PaymentService.cs`, `TrainManagementService/Services/TrainService.cs`, `PassengerService/Services/AccountService.cs`.

## A5. Flow of each microservice

### PassengerService

**Answer:** PassengerService handles registration and login. `AccountController` receives the request, `AccountService` validates the input, and `PassengerRepo` reads or writes the `Passenger` table through `PassengerDbContext`. Registration trims the name and email, validates the email and password, checks for a duplicate email, hashes the password, forces the role to `Passenger`, and saves the row. Login finds the user by email, verifies the PBKDF2 password hash, and creates a JWT. The Admin row is created at startup by `AdminSeeder`, not by a registration API.

**Code location:** `PassengerService/Controllers/AccountController.cs`, `Services/AccountService.cs`, `Repositories/PassengerRepo.cs`, `Helpers/SecurityHelper.cs`, `Helpers/AdminSeeder.cs`.

### TrainManagementService

**Answer:** TrainManagementService manages trains, stations, classes, fares and seat availability. Admin-only endpoints create or update trains, stations, classes and fares. Public endpoints list trains and search by source, destination and date. The fare quote endpoint calculates the segment distance and multiplies it by the base fare and class multiplier. The seat endpoints check, reduce and restore availability. The service uses `TrainRepo` and `TrainDbContext`. Before deleting a train, it calls ReservationService to check whether any booking exists.

**Code location:** `TrainManagementService/Controllers/TrainsController.cs`, `FareController.cs`, `SeatsController.cs`; `Services/TrainService.cs`; `Repositories/TrainRepo.cs`; `Clients/ReservationClient.cs`.

### ReservationService

**Answer:** ReservationService owns bookings and passengers on a booking. `TicketsController` receives book, read and cancel requests. `TicketService` checks the JWT user, validates the request, calls TrainManagementService for the train and fare, reduces seats, generates a PNR, assigns seat numbers, saves the booking, and calls PaymentService to initiate payment. For cancellation, it checks ownership, refunds when needed, restores seats, and changes the status. It also exposes protected internal endpoints for the train-deletion check and the payment ownership check. Email is sent best-effort after booking, payment and cancellation.

**Code location:** `ReservationService/Controllers/TicketsController.cs`, `InternalController.cs`; `Services/TicketService.cs`; `Repositories/BookingRepo.cs`; `Clients/TrainClient.cs`, `PaymentClient.cs`; `Helpers/EmailSender.cs`.

### PaymentService

**Answer:** PaymentService creates one payment per booking, confirms a pending payment, reads a payment, and refunds a successful payment. `PaymentsController` calls `PaymentService`, which uses `PaymentRepo` and `PaymentDbContext`. Before showing or changing a payment, it asks ReservationService who owns the booking; an Admin may read payments, but a passenger must own the booking. On confirmation, it saves the payment status and calls the ReservationService payment-update endpoint with the caller’s JWT and the internal service key.

**Code location:** `PaymentService/Controllers/PaymentsController.cs`; `Services/PaymentService.cs`; `Repositories/PaymentRepo.cs`; `Clients/ReservationClient.cs`.

## A6. What is Low Level Design (LLD)?

**Answer:** Low Level Design is the detailed design of how the system will be built. It describes classes, methods, database tables and columns, API endpoints, validations, status codes, error cases and sequence flows. It is more detailed than a High Level Design, which only shows the main components and their relationships. The LLD is a plan; the source code is the final truth.

**In my project:** The LLD contains the architecture diagram, gateway routes, ER diagram, nine tables, class diagram, three sequence diagrams, validations, API catalogue, HTTP status codes and 18 planned test cases.

**Code location:** LLD material; transcribed text is in `_lld_extract.txt`.

## A7. Important diagrams in the LLD

**Answer:** The important diagrams are:

- **Architecture diagram:** client, gateway, four services and four databases, plus SMTP.
- **ER diagram:** entities, primary keys, columns, solid foreign keys inside one database, and dashed logical references between databases.
- **Class diagram:** controllers, services, repositories and DbContexts, with the main methods.
- **Sequence diagrams:** booking and payment confirmation, cancellation, and admin train update.
- **Use case diagram:** passenger and admin actions.

**In my project:** The ER diagram correctly shows that `Booking.UserId`, `Booking.TrainId` and `Payment.BookingId` are logical references, not SQL foreign keys across databases. The class diagram is slightly behind the code in a few method names; see Final Section D.

## A8. Monolithic vs Microservices Architecture

| Point | Monolithic | Microservices |
|---|---|---|
| Deployment | One application, one deployment | Each service can be deployed separately |
| Database | Usually one shared database | Each service owns its database |
| Scaling | Scale the whole application | Scale only the busy service |
| Change impact | One change can affect the whole application | Changes are limited to one service |
| Communication | In-process method calls | Network calls such as HTTP |
| Complexity | Simpler to develop and debug | More configuration, monitoring and failure handling |
| Failure | One failure can stop everything | A failure can be isolated, but network failures must be handled |

**Answer:** A monolith keeps all features in one application and one database. Microservices split the system into small services with clear responsibilities and separate databases. Microservices give independent deployment and scaling, but add network calls, configuration and consistency problems. In this project, the split is mainly for learning and separation of responsibilities, not because the current load requires microservices.

## A9. Why did we choose Microservices Architecture?

**Answer:** We chose microservices to separate the main business areas: passengers, trains, bookings and payments. Each service has its own database, so each team or service controls its own data. Services can be changed or deployed independently, and one service can be scaled separately. The cost is more complex communication, configuration and error handling. In this POC, the main reason is learning and demonstrating a clean service boundary.

**In my project:** Database-per-service is real: four databases and four DbContexts. Service calls are synchronous HTTP, with compensation instead of distributed transactions.

## A10. What is the Database-per-Service pattern?

**Answer:** Database-per-Service means each microservice owns its own database and accesses it directly. Other services must not read or write that database directly; they ask the owning service through an API. This keeps services loosely coupled and allows each service to change its schema without breaking others. The trade-off is that cross-service joins and transactions are not available, so you need API calls, reporting databases or eventual consistency.

**In my project:** Each of the four services has its own connection string, DbContext and database. There are no SQL foreign keys across databases.

## A11. How is Database-per-Service implemented in this project?

**Answer:** Each service has a separate connection string: `PassengerDB`, `TrainDB`, `ReservationDB` and `PaymentDB`. Each has its own `DbContext`, its own migrations folder and its own repository layer. Cross-service IDs such as `Booking.UserId`, `Booking.TrainId` and `Payment.BookingId` are stored as normal integer columns but are not foreign keys. Data is fetched by calling the owning service.

**Code location:** Service `appsettings.json` files; `PassengerService/Data/PassengerDbContext.cs`, `TrainManagementService/Data/TrainDbContext.cs`, `ReservationService/Data/ReservationDbContext.cs`, `PaymentService/Data/PaymentDbContext.cs`; cross-service clients in `ReservationService/Clients`, `PaymentService/Clients`, `TrainManagementService/Clients`.

## A12. Layered architecture used in this project

**Answer:** Each service follows the same layers:

- **Controller:** receives HTTP, applies attributes, model binding and status codes.
- **Service:** contains business rules, validation, orchestration and calls to other services.
- **Repository:** contains EF Core queries and save operations.
- **DbContext:** maps entities to tables and manages the database session.
- **Database:** SQL Server.

DTOs are used between the API and the service. Helpers and clients are cross-cutting support. The API Gateway has no business layer; it only routes.

**In my project:** For example, a train read goes `TrainsController.GetTrain` → `TrainService.GetTrain` → `TrainRepo.GetTrain` → `TrainDbContext` → `TrainDB`.

## A13. Design patterns actually used in this project

**Answer:** The project uses the following patterns; these are the ones you can point to in code:

| Pattern | Where it is used |
|---|---|
| Microservices / Database-per-Service | Four services, four databases |
| API Gateway | `ApiGateway` with YARP |
| Layered architecture | Controller → Service → Repository → DbContext |
| Repository pattern | `IPassengerRepo`, `ITrainRepo`, `IBookingRepo`, `IPaymentRepo` |
| Dependency Injection / IoC | `Program.cs` registrations and constructor injection |
| DTO pattern | `DTOs` folders for request and response models |
| Typed HttpClient | `ITrainClient`, `IPaymentClient`, `IReservationClient` |
| Middleware pipeline | `ExceptionMiddleware`, authentication, authorization |
| Options pattern | `SmtpOptions` configured from the `Smtp` section |
| Compensating actions | Restore seats or mark `PaymentFailed` when a later step fails |
| Design-time factory | `*DbContextFactory` classes used by EF Core tooling for migrations |

**Not used:** There is no MediatR, CQRS, event bus, Kafka/RabbitMQ, Saga framework, AutoMapper, FluentValidation, or explicit Unit of Work class. EF Core itself tracks changes and `SaveChangesAsync` acts as the unit of work for one DbContext.

**Important:** Do not call the design-time factory a runtime Factory pattern. It exists only so `dotnet ef` can create a DbContext during migration commands.

## A14. Which .NET version is used?

**Answer:** The project targets **.NET 10** (`net10.0`). It uses ASP.NET Core 10 and Entity Framework Core 10.0.15. JWT Bearer is 10.0.15, Swashbuckle is 6.6.2, and YARP is 2.3.0. The test project also targets .NET 10 and uses NUnit 3.14 with Moq 4.20.72.

**Code location:** The `.csproj` files in each service and in `Railway.Tests/Railway.Tests.csproj`.

## A15. Future scope of the project

**Answer:** The future scope is to make the POC production-ready:

- Add refresh tokens, token revocation and a proper secret store.
- Add a real payment gateway and verify the amount on the server.
- Add HTTPS, CORS, rate limiting and API versioning.
- Add a distributed lock or a database constraint for multi-instance seat assignment.
- Add an outbox/Saga or message broker for reliable cross-service consistency.
- Add health checks, centralized logging, metrics and tracing.
- Add pagination for train and ticket lists.
- Add a frontend, admin dashboard, waitlist/RAC, partial cancellation and seat-map selection.
- Add integration tests with real SQL Server and a real SMTP test server.
- Add scheduled cleanup of expired pending bookings.

**In my project:** These are future items, not current features. The current limitations are listed in Final Section D.

---

# Section B — Microservices Communication and API Gateway

## B1. What is microservice communication?

**Answer:** Microservice communication is how separate services exchange data or trigger work in each other. A service can call another service over the network using HTTP, messaging or events. The caller must handle network delay, timeouts, unavailable services and partial failures. Communication can be synchronous or asynchronous.

**In my project:** All business communication is HTTP with JSON. Services call each other directly on their local ports; the gateway is used only for external client traffic.

## B2. How do microservices communicate in this project?

**Answer:** They use synchronous HTTP requests with JSON bodies and JSON responses. The calls are made through typed `HttpClient` classes registered in DI. Each client has a base address, a 10-second timeout, and code to forward the caller’s `Authorization` header. Errors are converted into a `DownstreamServiceException` or a service-specific exception, and the calling service maps them to an `ApiException` with an HTTP status.

**Code location:** `ReservationService/Clients/TrainClient.cs`, `ReservationService/Clients/PaymentClient.cs`, `PaymentService/Clients/ReservationClient.cs`, `TrainManagementService/Clients/ReservationClient.cs`, and the `AddHttpClient` registrations in each `Program.cs`.

## B3. What is synchronous communication?

**Answer:** In synchronous communication, the caller sends a request and waits for the response before continuing. The caller knows immediately whether the operation succeeded, failed, or returned a business error. This is simple to understand and debug. The disadvantage is that the caller is blocked (although the thread is released while awaiting I/O) and may fail if the other service is slow or down.

**In my project:** Booking calls the train service and waits for the train, fare and seat result before it can save the booking.

## B4. What is asynchronous communication?

**Answer:** In asynchronous communication, the sender does not wait for the receiver to finish. It usually publishes a message or event to a broker such as RabbitMQ, Kafka, Azure Service Bus or an outbox table. The receiver processes the message later. This improves decoupling and resilience, but introduces eventual consistency, retries, duplicate messages and monitoring complexity.

**In my project:** Asynchronous messaging is **not implemented**. There is no message broker, event bus, background worker or outbox.

## B5. Difference between synchronous and asynchronous communication

| Point | Synchronous | Asynchronous |
|---|---|---|
| Waiting | Caller waits for a response | Sender continues without waiting |
| Typical transport | HTTP/REST, gRPC | Message queue, event bus, outbox |
| Result | Immediate success or failure | Later processing; eventual result |
| Coupling | Caller must know the other service address and contract | Sender and receiver are more decoupled |
| Failure handling | Timeout and retry at the caller | Retry, dead-letter queue, idempotency |
| Consistency | Easier to reason about | Eventual consistency |
| Project status | Used | Not used |

## B6. Which approach is used and why?

**Answer:** The project uses synchronous HTTP because the user needs an immediate answer. For example, a booking cannot be confirmed until the fare is known and seats are reserved. Synchronous calls make the happy path and the error path easy to demonstrate. The trade-off is that a slow or unavailable downstream service can delay or fail the request, so the code uses timeouts and compensation.

**In my project:** When seat reduction succeeds but booking saving fails, the service restores the seats. When payment initiation fails, it marks the booking `PaymentFailed` and restores seats. This is compensation, not a distributed transaction.

## B7. What is inter-service communication?

**Answer:** Inter-service communication is communication between two microservices, as opposed to communication between a client and the gateway. It is an internal call and should not normally be exposed to public clients. It still needs authentication, authorization, timeouts and error handling.

**In my project:** Reservation → Train, Reservation → Payment, Payment → Reservation, and Train → Reservation are the four inter-service directions.

## B8. Which classes and methods handle inter-service communication?

**Answer:** The main classes and methods are:

| Direction | Class and method | Purpose |
|---|---|---|
| Reservation → Train | `TrainClient.GetTrain`, `GetQuote`, `ReduceSeats`, `RestoreSeats` | Read train, calculate fare, change seats |
| Reservation → Payment | `PaymentClient.Initiate`, `Refund` | Create a pending payment, refund |
| Payment → Reservation | `ReservationClient.GetBookingOwner`, `SendPaymentUpdate` | Ownership check, payment callback |
| Train → Reservation | `ReservationClient.HasBookingsForTrain` | Prevent deleting a train with bookings |

**In my project:** Each client forwards the `Authorization` header. The payment callback also sends `X-Service-Key`. Internal paths are not in the gateway configuration.

**Code location:** The `Clients` folders, and `ReservationService/Helpers/HttpClientHelpers.cs` for the shared authorization-header helper.

## B9. What is an API Gateway?

**Answer:** An API Gateway is a single entry point that sits in front of multiple services. It receives client requests, decides which service should handle each request, forwards the request, and returns the response. It can also handle authentication, rate limiting, logging and response transformation, but only if those features are configured.

**In my project:** The gateway is a small YARP application on port 5000. It routes requests but does not validate JWT itself, does not rate-limit and does not transform responses. Authentication happens again in each downstream service.

## B10. Why do we use an API Gateway?

**Answer:** A gateway gives clients one address instead of four service addresses. It hides internal ports and gives a central place for routing rules. It also makes it easier to add cross-cutting features later, such as rate limiting or centralized authentication. The cost is one more network hop and one more component to configure and monitor.

**In my project:** The client can call `/gateway/train/...`, and YARP forwards it to TrainManagementService. The actual service ports still exist for Swagger demonstrations and internal calls.

## B11. Which API Gateway provider is used?

**Answer:** The project uses **YARP** (Yet Another Reverse Proxy), a Microsoft .NET reverse-proxy library. It is configured through `AddReverseProxy().LoadFromConfig(...)` and `app.MapReverseProxy()`. The routes and clusters are in `ApiGateway/appsettings.json`.

**Code location:** `ApiGateway/Program.cs`, `ApiGateway/appsettings.json`.

## B12. What is YARP?

**Answer:** YARP is a reverse-proxy library for .NET. It reads route and cluster configuration, matches incoming requests, forwards them to destination addresses, and returns the downstream response. It supports header forwarding, path transforms, load balancing and other proxy features. It is not a full API management product by itself.

**In my project:** YARP uses six routes and four clusters. Each cluster points to one local service address. No custom proxy middleware is written.

## B13. What is a Reverse Proxy?

**Answer:** A reverse proxy receives requests from clients and forwards them to backend servers. The client sees only the proxy address, not the backend addresses. It can provide routing, TLS termination, caching, compression and security. It is different from a forward proxy, which usually sits in front of clients.

**In my project:** YARP is the reverse proxy. The client sees `localhost:5000`; the actual services run on 5001 to 5004.

## B14. How does YARP route requests to different microservices?

**Answer:** YARP checks the incoming path against the configured `Match.Path` of each route. When a route matches, YARP applies its transforms, selects the route’s cluster, and forwards to a destination in that cluster. The query string, body and most headers are forwarded. The downstream response is returned to the client.

**Example:** `/gateway/train/5` matches the `train` route. The transform changes the path to `/api/trains/5`, and the `train` cluster sends it to `http://localhost:5002/`.

**Code location:** `ApiGateway/appsettings.json` → `ReverseProxy.Routes` and `ReverseProxy.Clusters`.

## B15. Explain the gateway configuration

**Answer:** The configuration has two main parts. `Routes` define the public path, the cluster and the path transform. `Clusters` define the destination addresses. The six routes are passenger, train, fare, seats, reservation and payment. There is deliberately no route for `/internal/...`, so internal endpoints cannot be reached through the gateway.

**In my project:** The exact route table is:

| Public gateway path | Downstream path | Service |
|---|---|---|
| `/gateway/passenger/{**catch-all}` | `/api/account/{**catch-all}` | PassengerService |
| `/gateway/train/{**catch-all}` | `/api/trains/{**catch-all}` | TrainManagementService |
| `/gateway/fare/{**catch-all}` | `/api/fares/{**catch-all}` | TrainManagementService |
| `/gateway/seats/{**catch-all}` | `/api/seats/{**catch-all}` | TrainManagementService |
| `/gateway/reservation/{**catch-all}` | `/api/tickets/{**catch-all}` | ReservationService |
| `/gateway/payment/{**catch-all}` | `/api/payments/{**catch-all}` | PaymentService |

## B16. What happens when one microservice calls another?

**Answer:** The caller creates an `HttpRequestMessage`, adds the JSON body and headers, and calls `SendAsync`. The receiver authenticates and authorizes the request, executes its controller, service and repository, and returns a status code and JSON. The caller checks the status code, deserializes the response, validates the shape, and returns the result or throws a mapped exception. If the network fails or times out, the caller converts the failure into a business error such as HTTP 500 or 409.

**In my project:** A booking calls TrainManagementService to get the train, get the quote, and reduce seats. If seat reduction returns 409, ReservationService returns 409 “Not enough seats available.” If the train service is unreachable, it returns 500 and does not create the booking.

## B17. Async/await in C# vs asynchronous communication between microservices

**Answer:** These are different ideas:

- **`async`/`await` in C#** is a language feature. It lets a method wait for I/O without blocking a thread. The caller still waits for the result; the method is asynchronous in execution, not in business meaning.
- **Asynchronous communication between microservices** means the sender does not wait for the receiver. It uses a broker, queue, event or outbox, and the work happens later.

**In my project:** The code uses `async`/`await` everywhere, but every service-to-service call is a synchronous HTTP request/response. The payment callback is also a synchronous HTTP call. There is no broker or background queue. This distinction is important: `await httpClient.SendAsync(...)` is non-blocking C#, but it is still synchronous communication at the architecture level.

---

# Section C — Middleware and Exception Handling

## C1. What is an exception?

**Answer:** An exception is a C# object that represents an error that stops the normal flow of a method. It is created with `throw` and handled with `try`/`catch`. It carries a type, a message and sometimes inner details. Examples are `InvalidOperationException`, `DbUpdateException` and this project’s custom `ApiException`.

**In my project:** Business failures such as “Train not found” are thrown as `ApiException` with an HTTP status code, such as 404. Unexpected failures are allowed to reach the global middleware and become HTTP 500.

## C2. What is exception handling?

**Answer:** Exception handling is the process of catching an error, deciding what the user should see, and keeping the application stable. It can happen locally around one operation, or globally around the whole request. Good handling returns a consistent status and message and logs enough detail for developers.

**In my project:** The project uses both. Local `try`/`catch` handles expected cross-service failures and database races; the global middleware handles the final response.

## C3. What is middleware?

**Answer:** Middleware is a component that runs on every HTTP request in an ASP.NET Core application. It can inspect the request, modify it, call the next component, inspect the response, or stop the pipeline. Middleware components are registered in a chain in `Program.cs`. The order of registration is the order of execution for the request.

**In my project:** The custom `ExceptionMiddleware`, Swagger middleware, authentication and authorization are all middleware. Controllers are executed at the end of the pipeline.

## C4. How does middleware work in ASP.NET Core?

**Answer:** Each middleware receives a `RequestDelegate` named `next`. It does work before calling `await next(context)`, then the next middleware runs. When the next middleware returns, the first middleware can do work on the response. If a middleware does not call `next`, it is terminal and the request stops there. The response travels back through the stack in reverse order.

**In my project:** `ExceptionMiddleware` calls `await _next(context)` inside a `try`. If any later layer throws, the exception bubbles back to this middleware, which writes the error response.

## C5. What middleware components are used in my project?

**Answer:** The services use:

- `ExceptionMiddleware` — custom global exception handling.
- Swagger middleware (`UseSwagger`, `UseSwaggerUI`) — API documentation.
- Authentication middleware (`UseAuthentication`) — reads and validates the JWT.
- Authorization middleware (`UseAuthorization`) — checks roles and policies.
- Endpoint execution (`MapControllers`) — runs the selected controller action.

**In my project:** There is no CORS middleware, no HTTPS redirection middleware, no static-file middleware and no rate-limiting middleware.

**Code location:** The four service `Program.cs` files.

## C6. Explain the middleware pipeline and its execution order

**Answer:** The actual order in each service is:

1. `app.UseMiddleware<ExceptionMiddleware>();`
2. `app.UseSwagger();`
3. `app.UseSwaggerUI();`
4. `app.UseAuthentication();`
5. `app.UseAuthorization();`
6. `app.MapControllers();`

A request enters from the top. Authentication runs before authorization because authorization needs the user identity. The exception middleware is first so it can catch failures from everything below it. On the way back, the response passes through the same stack in reverse.

**In my project:** `MapControllers()` is terminal endpoint mapping; it does not call another middleware. The exception middleware wraps the whole downstream pipeline.

## C7. What is Global Exception Handling?

**Answer:** Global exception handling is one central place that catches unhandled exceptions for all requests. It converts the exception into a consistent HTTP response instead of repeating `try`/`catch` in every controller. It also logs unexpected errors in one place.

**In my project:** `ExceptionMiddleware` is registered once in each service and handles all controllers in that service.

## C8. Why do we use Global Exception Handling?

**Answer:** It gives every endpoint the same error shape, avoids duplicated `try`/`catch` code, and prevents internal details from leaking to users. It also makes logging and status-code mapping consistent. Without it, each action must remember to handle every exception.

**In my project:** A business error becomes `{ "message": "..." }` with the correct status. An unexpected error becomes HTTP 500 with a generic message, while the full exception is logged on the server.

## C9. Where and how is Global Exception Handling implemented?

**Answer:** It is implemented as a custom middleware class in each service’s `Helpers` folder. It is registered with `app.UseMiddleware<ExceptionMiddleware>()` as the first middleware. It catches `ApiException` separately from other exceptions.

**Code location:** `PassengerService/Helpers/ExceptionMiddleware.cs`, `TrainManagementService/Helpers/ExceptionMiddleware.cs`, `ReservationService/Helpers/ExceptionMiddleware.cs`, `PaymentService/Helpers/ExceptionMiddleware.cs`; registration in each `Program.cs`.

## C10. Explain the actual Global Exception Handling code using PassengerService

**Answer:** The middleware stores the next delegate and a logger. On every request it calls the next delegate inside a `try`. If an `ApiException` arrives, it sets the status code from the exception, sets the content type to JSON, and writes `{ message }`. If any other exception arrives, it logs the error and returns HTTP 500 with a generic message. It does not expose the stack trace to the client.

**Important code:**

```csharp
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
        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(
            new { message = "An unexpected error occurred." });
    }
}
```

**Code location:** `PassengerService/Helpers/ExceptionMiddleware.cs` → `Invoke`.

## C11. How does an exception travel from the service layer to the global handler?

**Answer:** The service throws an exception, such as `throw new ApiException(404, "Train not found.")`. The controller does not catch it, so it leaves the action. ASP.NET Core unwinds the middleware pipeline and the exception reaches `ExceptionMiddleware`. The middleware writes the response, so the client receives the mapped status and JSON message. If a local `catch` already handled it, the global handler never sees it.

**In my project:** `TicketService` throws `ApiException` for validation failures; `TicketsController` simply awaits the service; the middleware converts it to 400, 404 or 409.

## C12. Difference between local and global exception handling

**Answer:** Local handling is a `try`/`catch` around a specific operation. It is used when the code can recover, compensate, or translate a specific exception. Global handling is one middleware for the whole request; it is the final safety net and produces the standard response. Local handling is for expected, recoverable failures; global handling is for everything else.

**In my project:** A local catch marks a booking `PaymentFailed` and restores seats. The global middleware handles the final `ApiException` returned to the caller. Both are used together.

## C13. What would we use if Global Exception Handling was not implemented?

**Answer:** We would have to put `try`/`catch` in every controller action or use an exception filter. Each action would need the same status mapping and logging, which is repetitive and easy to get wrong. Without any handling, an unhandled exception would produce a generic server error, and in development it might expose developer exception details. The client would see inconsistent responses.

**In my project:** The middleware is the single place for the final response. Removing it would not make the business exceptions disappear; they would become unhandled 500 responses or inconsistent controller-level handling.

## C14. Explain try, catch and finally blocks

**Answer:** `try` contains code that may fail. `catch` handles a specific exception type and can recover, translate or log it. `finally` always runs, whether the `try` succeeded, failed or returned. `finally` is used for cleanup such as releasing a lock, closing a connection or restoring state.

**In my project:** `TicketService.BookTicket` uses `try`/`catch`/`finally` around the seat-assignment lock. The `finally` always releases the semaphore, so a later booking cannot be blocked forever.

## C15. Where are try, catch and finally used in my project?

**Answer:** Important places are:

- `TicketService.BookTicket` — `try`/`catch`/`finally` around seat assignment; restore seats if saving fails.
- `TicketService` payment failure and cancellation paths — catch downstream errors, compensate, and avoid double restore.
- `AccountService.Register` — catches `DbUpdateException` from the unique email index and returns 400.
- `TrainService.DeleteTrain` — catches `ReservationServiceUnavailableException` and fails safe.
- `TrainService.AddTrain`/`UpdateTrain` — catches `DbUpdateException` for duplicate train numbers.
- `PaymentService.Initiate` — catches `DbUpdateException` for the unique booking payment.
- Typed clients — catch `HttpRequestException`, `TaskCanceledException` and JSON errors and wrap them.
- `SecurityHelper.IsValidEmail` — catches mailbox parsing errors.

**In my project:** `finally` is rare and is used for the semaphore release. Most other cleanup is handled by `using` statements or by compensation. `SendEmailSafeAsync` catches every email error so email cannot break booking.

**Code location:** `ReservationService/Services/TicketService.cs`, `PassengerService/Services/AccountService.cs`, `TrainManagementService/Services/TrainService.cs`, `PaymentService/Services/PaymentService.cs`, and the `Clients` classes.

## C16. How are different exceptions converted into HTTP status codes?

**Answer:** The project has three main mappings:

- `ApiException` carries a status code chosen by the service, such as 400, 401, 403, 404 or 409.
- A downstream HTTP failure is wrapped in `DownstreamServiceException` and then translated by the calling service; for example, a downstream 409 becomes 409, and an unreachable service becomes 500.
- Any unhandled exception becomes 500 and is logged.

Model-binding errors are handled by `[ApiController]` and return 400 before the action runs.

**In my project:** The status codes and examples are:

| Status | Meaning in this project | Example |
|---|---|---|
| 200 OK | Successful read or update | Login, search, quote, confirm, cancel |
| 201 Created | New resource created | Registration, train, fare, booking |
| 204 No Content | Deleted, no body | Delete train |
| 400 Bad Request | Invalid input or business validation | Invalid email, past date, bad station order |
| 401 Unauthorized | Missing, invalid or expired JWT; missing service key | No token on a protected endpoint |
| 403 Forbidden | Valid token, wrong role | Passenger calls an Admin endpoint |
| 404 Not Found | Resource missing; also hides another user’s booking | Unknown train or PNR |
| 409 Conflict | Duplicate or state conflict | Duplicate train number, no seats, already cancelled |
| 500 Internal Server Error | Downstream unavailable or unexpected failure | Train service down during booking |

## C17. Difference between app.Run(), app.Use() and app.Map()

**Answer:** These are different pipeline tools:

- `app.Use(...)` or `app.UseMiddleware<T>()` adds a middleware that can call `next`.
- `app.Run(requestDelegate)` adds a **terminal** middleware that does not call `next`. The parameterless `app.Run()` at the end of `Program.cs` is different: it starts the web host and blocks.
- `app.Map("/path", branch)` creates a branch in the pipeline for a matching path. Separately, `app.MapControllers()` and `app.MapReverseProxy()` register endpoints; this is endpoint mapping, not pipeline branching.

**In my project:** The services use `UseMiddleware`, `UseSwagger`, `UseAuthentication`, `UseAuthorization` and `MapControllers`. The gateway uses `MapReverseProxy` and one `MapGet`. Every service ends with parameterless `app.Run()`. No custom terminal `app.Run(delegate)` and no custom `app.Map("/path", ...)` branch is used.

## C18. What happens if middleware is registered in the wrong order?

**Answer:** The request may skip required work. If `UseAuthorization` runs before `UseAuthentication`, the user identity is not ready and role checks can fail incorrectly. If authentication is registered after `MapControllers`, it may never run for the endpoint, so protected actions can behave incorrectly. If `ExceptionMiddleware` is placed after the failing component, it cannot catch that component’s exception. If Swagger is placed after a terminal endpoint, its UI may not be reachable.

**In my project:** The order is deliberately exception → Swagger → authentication → authorization → controllers. Do not move `ExceptionMiddleware` below authentication or controllers, and do not move `UseAuthentication` below `UseAuthorization`.

---

# Section D — Dependency Injection

## D1. What is Dependency Injection?

**Answer:** Dependency Injection is a way to give a class the objects it needs instead of letting the class create them with `new`. The class declares its dependencies, usually in the constructor, and a container creates and supplies them. This makes the code easier to test and replace. It also centralizes object lifetime management.

**In my project:** `TicketService` asks for `IBookingRepo`, `ITrainClient`, `IPaymentClient`, `IEmailSender`, `IHttpContextAccessor` and `ILogger<TicketService>`. It never creates them with `new`.

## D2. Why do we use Dependency Injection?

**Answer:** DI reduces tight coupling, makes unit testing easy with mocks, and lets the framework manage scoped resources such as `DbContext`. It also keeps configuration and construction in one place. A class can depend on an interface instead of a concrete database class.

**In my project:** Tests replace the repository and clients with Moq objects. Production uses the real implementations registered in `Program.cs`.

## D3. What are the different types of Dependency Injection?

**Answer:** There are three injection styles:

- **Constructor injection:** dependencies are passed through the constructor. This is the standard and recommended style.
- **Property injection:** the container sets a public property after construction. It is not used here.
- **Method injection:** a dependency is passed as a method parameter. It is not used here for services.

**In my project:** Every service, repository and controller uses constructor injection. There is no property or method injection for application services.

## D4. How is Dependency Injection implemented in my project?

**Answer:** The project uses the built-in ASP.NET Core DI container. Each `Program.cs` registers interfaces and implementations with `AddScoped`, `AddDbContext`, `AddHttpClient` or `AddHttpContextAccessor`. The container builds controllers and resolves their constructor parameters. There is no third-party DI container.

**Important code:**

```csharp
builder.Services.AddScoped<IBookingRepo, BookingRepo>();
builder.Services.AddScoped<ITicketService, TicketService>();
builder.Services.AddHttpContextAccessor();
builder.Services.AddHttpClient<ITrainClient, TrainClient>(client =>
{
    client.BaseAddress = new Uri(trainServiceUrl.TrimEnd('/') + "/");
    client.Timeout = TimeSpan.FromSeconds(10);
});
```

**Code location:** `ReservationService/Program.cs`; similar registration blocks exist in the other services.

## D5. What is Constructor Injection?

**Answer:** Constructor injection passes required dependencies as constructor parameters. The class stores them in `readonly` fields and uses them in its methods. The object cannot be created without its dependencies, which makes missing dependencies obvious at startup or test time.

**In my project:** `TicketService` has one constructor with all six dependencies. `AccountService` receives `IPassengerRepo` and `SecurityHelper`. Controllers receive their service interface.

## D6. Why do we use constructors in Dependency Injection?

**Answer:** A constructor makes dependencies explicit and required. It supports `readonly` fields, so the dependency cannot be replaced accidentally after construction. It also makes unit tests simple: create the object with mocks. Property injection hides requirements and allows partially constructed objects, which is why it is not preferred.

**In my project:** Tests create `new TicketService(Repo.Object, Train.Object, ...)` with mocks. The production container creates the same shape with real implementations.

## D7. What are DI lifetimes?

**Answer:** A lifetime controls how often the container creates an instance and how long it keeps it. The three lifetimes are Transient, Scoped and Singleton. The correct choice depends on whether the object holds state, a database connection, or expensive shared resources.

## D8. Explain Transient, Scoped and Singleton

**Answer:** 

- **Transient:** a new instance every time it is requested.
- **Scoped:** one instance per HTTP request (per DI scope).
- **Singleton:** one instance for the whole application lifetime.

**In my project:** Repositories, services and `DbContext` are scoped. Typed `HttpClient` services are transient. `IHttpContextAccessor` is singleton. Configuration, logging and options are framework singletons.

## D9. Difference between these three lifetimes

| Lifetime | Instance count | Typical use | Project example |
|---|---|---|---|
| Transient | New every resolution | Lightweight, stateless helpers; typed clients | `ITrainClient`, `IPaymentClient`, `IReservationClient` |
| Scoped | One per request | DbContext, repositories, request-specific services | `PassengerDbContext`, `IBookingRepo`, `ITicketService` |
| Singleton | One for the application | Shared stateless infrastructure | `IHttpContextAccessor`, `IConfiguration`, `ILogger<T>`, `IOptions<SmtpOptions>` |

**Answer:** The main risk is a “captive dependency”: a singleton must not hold a scoped service such as a `DbContext`. The project avoids that; `DbContext` is resolved inside request scopes or inside an explicit startup scope.

## D10. Which DI lifetimes are actually used in my project?

**Answer:** The project uses all three:

- **Scoped:** `AddDbContext`, repositories, application services, `SecurityHelper`, `AdminSeeder`, `IEmailSender`.
- **Transient:** typed HTTP clients registered with `AddHttpClient`.
- **Singleton:** `IHttpContextAccessor` through `AddHttpContextAccessor`, plus framework services such as configuration and logging.

**In my project:** `AdminSeeder` is scoped, and startup creates a scope to resolve it. The typed clients are transient because `HttpClient` should not be shared as a mutable scoped object; the handler pipeline is managed by `IHttpClientFactory`.

## D11. Why is DbContext generally registered as Scoped?

**Answer:** A `DbContext` tracks changes and is not thread-safe. One instance per HTTP request keeps all database work in that request consistent and then disposes it. A singleton would share tracked entities and a connection across requests, which is unsafe. A transient context would lose change tracking between repository calls in the same request.

**In my project:** `AddDbContext<T>` registers the context as scoped. Each request gets its own context; repositories in that request share it.

## D12. Show the actual DI registration and constructor injection code

**Answer:** PassengerService registers its repository, security helper, account service and admin seeder. ReservationService registers its repository, ticket service, HTTP context accessor and typed clients. The controller then receives the service interface.

**Important code:**

```csharp
// Program.cs
builder.Services.AddScoped<IPassengerRepo, PassengerRepo>();
builder.Services.AddScoped<SecurityHelper>();
builder.Services.AddScoped<IAccountService, AccountService>();
builder.Services.AddScoped<AdminSeeder>();

// AccountController.cs
public AccountController(IAccountService accounts)
{
    _accounts = accounts;
}
```

**Code location:** `PassengerService/Program.cs`, `PassengerService/Controllers/AccountController.cs`; `ReservationService/Program.cs`, `ReservationService/Services/TicketService.cs`.

## D13. How does a controller receive its service dependency?

**Answer:** The controller is not created with `new` in production. ASP.NET Core’s controller activator creates it and resolves each constructor parameter from DI. The service was registered in `Program.cs`, so the container finds the implementation and injects it. If a dependency is missing, the request fails at activation time rather than silently using `null`.

**In my project:** `TicketsController` receives `ITicketService` and `IConfiguration`; `PaymentsController` receives `IPaymentService`; `TrainsController` receives `ITrainService`. Tests may construct controllers directly when they need to test an attribute or action, but production uses DI.

---
---

# Section E — JWT, Authentication and Authorization

## E1. What is Authentication?

**Answer:** Authentication is the process of proving who the caller is. In this project, a user sends an email and password, and the system checks the password hash. If the credentials are correct, the system issues a signed token that identifies the user on later requests. Authentication answers the question “Who are you?”

**In my project:** `AccountService.Login` authenticates the email and password and returns a JWT.

## E2. What is Authorization?

**Answer:** Authorization decides what an authenticated user is allowed to do. It answers “What may you access?” It can be based on roles, ownership or policies. A user can be authenticated but still not authorized for an Admin-only endpoint.

**In my project:** `[Authorize(Roles = "Admin")]` protects train and fare management. `[Authorize(Roles = "Passenger")]` protects booking, “my tickets” and cancellation. Ownership checks protect a passenger’s own booking and payment.

## E3. Difference between Authentication and Authorization

| Point | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you do? |
| Input | Credentials, token | User identity and role/ownership |
| Failure status | 401 Unauthorized | 403 Forbidden |
| Project example | Login with email and password | Passenger tries to add a train |

**Answer:** Authentication happens first; authorization uses the identity produced by authentication. In the pipeline, `UseAuthentication` must run before `UseAuthorization`.

## E4. What is JWT?

**Answer:** JWT means JSON Web Token. It is a compact, signed token with three parts separated by dots: header, payload and signature. The payload contains claims such as the user ID and role. The signature lets another service verify that the token was not changed. A normal signed JWT is readable by anyone who has it, so it must not contain secrets.

**In my project:** The token is signed with HMAC-SHA256 using a shared symmetric key. It is not encrypted.

## E5. Why do we use JWT?

**Answer:** JWT lets each microservice verify the user without calling PassengerService on every request. The token carries the user ID, email and role, so services can authorize locally. It is stateless and works well across multiple services. The trade-off is that a stolen token remains valid until it expires, and revocation is not implemented.

**In my project:** The same token works on PassengerService, TrainManagementService, ReservationService and PaymentService because they share the issuer, audience and signing key.

## E6. What are the three parts of a JWT token?

**Answer:** 

1. **Header:** the signing algorithm and token type, for example `HS256` and `JWT`.
2. **Payload:** the claims, such as `UserId`, `Email`, `Role`, `iss`, `aud` and `exp`.
3. **Signature:** the cryptographic value created from the header and payload using the signing key.

The three parts are Base64Url-encoded and joined with dots. The signature is verified, not decrypted, because the token is signed rather than encrypted.

## E7. What information is stored in the JWT payload?

**Answer:** In this project, the token stores `UserId`, `Email` and `Role`. The framework also adds standard claims such as issuer (`iss`), audience (`aud`), expiration (`exp`), issued-at time (`iat`) and not-before time (`nbf`). It does not store the password, password hash, seat data or booking data.

**In my project:** The custom claims are created in `SecurityHelper.CreateToken`. The role claim is named exactly `Role`, and the validation configuration uses `RoleClaimType = "Role"`.

## E8. What are claims?

**Answer:** Claims are name-value statements about the user or token, such as `UserId = 2`, `Email = user@example.com`, or `Role = Passenger`. A claim is not automatically trusted; it is trusted only after the token signature and lifetime are validated. Authorization rules read these claims.

**In my project:** `UserClaims.GetUserId(User)` reads the `UserId` claim. Controllers read the `Email` claim for email sending. `[Authorize(Roles = "...")]` reads the `Role` claim.

## E9. What are Issuer and Audience?

**Answer:** The **issuer** is the authority that created the token. The **audience** is the intended receiver of the token. Validation checks that the token came from the expected issuer and is meant for the expected audience. This prevents a token from another application being accepted.

**In my project:** Both values are `RailwayReservation` in the configuration. All four services validate the same issuer and audience.

## E10. What is the signing key?

**Answer:** The signing key is the secret used to create and verify the token signature. With HMAC, the same key signs and verifies. If an attacker does not have the key, they cannot create a valid token for a modified payload. The key must be strong, stored securely and rotated carefully.

**In my project:** `Jwt:Key` is read from configuration and converted to a `SymmetricSecurityKey`. The tracked value is a development placeholder; production should use a strong secret from a secret store. The actual key is not shown in this guide.

## E11. Explain the JWT service in my project

**Answer:** There is no separate “JWT microservice.” JWT logic is in PassengerService’s `SecurityHelper`. It hashes and verifies passwords, creates the signed token, and validates email and password format. The other services only validate tokens; they do not create them. Token creation happens only during login in PassengerService.

**Code location:** `PassengerService/Helpers/SecurityHelper.cs` → `HashPassword`, `VerifyPassword`, `CreateToken`; `PassengerService/Services/AccountService.cs` → `Login`.

## E12. Explain the complete JWT flow from login to a protected endpoint

**Answer:** 

1. The client sends `POST /api/account/login` with email and password.
2. `AccountService` loads the user by email.
3. `SecurityHelper.VerifyPassword` recomputes the PBKDF2 hash and compares it in constant time.
4. If valid, `CreateToken` builds claims and signs the token with HMAC-SHA256.
5. The client copies the token and sends it as `Authorization: Bearer <token>`.
6. The downstream service’s JWT middleware validates the signature, issuer, audience and lifetime.
7. The middleware creates a `ClaimsPrincipal`, and authorization checks the role.
8. The controller reads `UserId` and `Email` from the principal and performs the work.

**In my project:** A missing or invalid token returns 401 before the action. A valid token with the wrong role returns 403.

## E13. Where is the JWT token generated?

**Answer:** It is generated in `SecurityHelper.CreateToken`, which is called by `AccountService.Login` after a successful password check. The method creates `SigningCredentials` with the configured key and HMAC-SHA256, adds the custom claims, sets issuer, audience and expiry, and writes the token string. No other service generates tokens.

**Code location:** `PassengerService/Helpers/SecurityHelper.cs` → `CreateToken`; called from `PassengerService/Services/AccountService.cs` → `Login`.

## E14. Where and how is the JWT token validated?

**Answer:** Validation is done by the built-in JWT Bearer authentication handler in each service. It is registered with `AddAuthentication(...).AddJwtBearer(...)` and activated by `app.UseAuthentication()`. It checks the signature, issuer, audience and expiration, and maps the `Role` claim for role checks. Invalid tokens produce 401.

**Code location:** The `AddJwtBearer` block in each service `Program.cs`; for example `PassengerService/Program.cs`, `TrainManagementService/Program.cs`, `ReservationService/Program.cs`, `PaymentService/Program.cs`.

## E15. Explain JWT Authentication Middleware

**Answer:** The JWT authentication middleware reads the `Authorization` header, extracts the Bearer token, validates it with the configured parameters, and sets `HttpContext.User` if valid. It does not by itself block anonymous access; `[Authorize]` and the authorization middleware do that. If the token is missing and the endpoint is protected, the result is 401.

**In my project:** `UseAuthentication()` runs before `UseAuthorization()`. Controllers then use `User.FindFirst("UserId")` or `[Authorize(Roles = "...")]`.

## E16. How is JWT configured in Program.cs?

**Answer:** The configuration sets the default scheme to JWT Bearer, disables HTTPS metadata for local HTTP, keeps the original claim names with `MapInboundClaims = false`, and enables issuer, audience, signing-key and lifetime validation. It also sets `RoleClaimType = "Role"` so `IsInRole` and `[Authorize(Roles=...)]` work. The key, issuer and audience come from configuration.

**Important code (key value intentionally omitted):**

```csharp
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
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(jwtKey)),
            RoleClaimType = "Role"
        };
    });
```

**Code location:** All four service `Program.cs` files.

## E17. How does JWT work across multiple microservices?

**Answer:** Every service has the same JWT settings: same issuer, audience and signing key. PassengerService creates the token; the other services validate it locally. Because the claims are copied into the token, a service does not need a database call to PassengerService to know the user ID or role. If one service had a different key or audience, the token would be rejected with 401.

**In my project:** The configuration is duplicated in each `appsettings.json`. In production, these values should come from a shared secret store so they cannot drift.

## E18. How does the API Gateway forward JWT tokens?

**Answer:** The gateway does not validate the token and does not create a new one. YARP forwards the incoming `Authorization` header to the selected downstream service by default. The downstream service performs the real validation. The gateway test `Gateway_ForwardsAuthorizationHeaderUnchanged` confirms that the header is preserved.

**In my project:** The gateway has no `AddAuthentication` or `UseAuthentication`. All security decisions happen in the services.

## E19. How is Admin access implemented?

**Answer:** There is one Admin row in the `Passenger` table, created at startup by `AdminSeeder` when `Admin:Email` and `Admin:Password` are configured. Admin login produces a JWT with `Role = "Admin"`. Admin-only controller actions use `[Authorize(Roles = "Admin")]`. There is no Admin registration API and no separate Admin table.

**In my project:** The seed checks that no Admin exists, checks that the email is not already used, hashes the configured password, and saves the row. If configuration is missing, it logs a warning and does not insert anything.

**Code location:** `PassengerService/Helpers/AdminSeeder.cs`; role checks in `TrainManagementService/Controllers/TrainsController.cs` and `FareController.cs`.

## E20. How are protected endpoints implemented?

**Answer:** An endpoint is protected by adding `[Authorize]` to the controller or action. A role-specific endpoint adds `[Authorize(Roles = "...")]`. The JWT middleware must be registered in the pipeline. Public endpoints have no `[Authorize]`, for example registration, login, train search, seat check and ticket lookup by PNR.

**In my project:** Booking, “my tickets” and cancellation require `Passenger`. Train, station, class and fare write operations require `Admin`. Payment read/confirm/refund require an authenticated user plus ownership or the Admin rule. Internal payment callback requires authentication and a valid service key.

## E21. What is the purpose of the Authorize attribute?

**Answer:** `[Authorize]` tells ASP.NET Core that the action requires an authenticated user. `[Authorize(Roles = "Admin")]` additionally requires the user’s role claim to match. If the requirement is not met, the authorization middleware returns 401 or 403 before the action runs. It is a declarative way to protect endpoints without writing checks in every method.

**In my project:** It is used on controllers and actions as shown above. Ownership is a separate check inside the service, because a role alone cannot prove that a booking belongs to the caller.

## E22. Where are roles stored — Enum, Database or another approach?

**Answer:** Roles are stored as a string in the `Passenger.Role` database column. The values used are `"Passenger"` and `"Admin"`. There is no C# role enum and no ASP.NET Identity role table. The role string is copied into the JWT claim named `Role`. Authorization compares that claim value.

**In my project:** Registration always writes `"Passenger"`. `AdminSeeder` writes `"Admin"`. The database column has a maximum length of 20 and is required.

## E23. How are Passenger and Admin roles validated?

**Answer:** The JWT middleware sets `RoleClaimType = "Role"` and creates a principal. `[Authorize(Roles = "Passenger")]` or `[Authorize(Roles = "Admin")]` then checks the role. For passenger-owned data, the service also compares the `UserId` claim with the booking or payment owner. Admin may read payment information, but Admin cannot book or cancel because those endpoints are Passenger-only by design.

**In my project:** Train and fare writes are Admin-only. Booking and cancellation are Passenger-only. A passenger trying an Admin endpoint gets 403. A passenger trying another passenger’s booking gets 404, not 403, to avoid revealing that the booking exists.

## E24. What is a Refresh Token?

**Answer:** A refresh token is a long-lived credential used to obtain a new short-lived access token without asking the user to log in again. It is usually stored securely and can be revoked. Refresh tokens are common in production authentication systems.

**In my project:** Refresh tokens are **not implemented**. There is no refresh endpoint, refresh-token table, rotation or revocation.

## E25. What is an Access Token?

**Answer:** An access token is the token sent with API requests to prove the caller’s identity and permissions. It is usually short-lived and contains claims. In this project, the JWT returned by login is the access token.

**In my project:** It is valid for 120 minutes by default and is sent as `Authorization: Bearer <token>`.

## E26. Difference between Access Token and Refresh Token

| Point | Access Token | Refresh Token |
|---|---|---|
| Purpose | Call APIs | Get a new access token |
| Lifetime | Short | Long |
| Sent to APIs | Yes | No, usually only to the auth server |
| Contains claims | Yes | Usually minimal |
| Revocation | Hard after issue | Can be stored and revoked |
| Project status | Implemented | Not implemented |

## E27. Is Refresh Token functionality implemented?

**Answer:** No. The project issues one access token from login and does not issue or store refresh tokens. When the access token expires, the user must log in again. There is also no token blacklist, so a token cannot be revoked before its expiry.

**In my project:** This is a documented limitation, not an accidental behavior.

## E28. What happens when a JWT token expires?

**Answer:** The JWT middleware checks the `exp` claim. After expiry, the token fails validation and the request receives 401 Unauthorized. The client must log in again to get a new token. Because refresh tokens are not implemented, there is no automatic renewal.

**In my project:** The default expiry is 120 minutes. The validation uses the framework’s normal lifetime check; the test configuration uses zero clock skew for deterministic tests.

## E29. Difference between HTTP 401 and 403

| Status | Meaning | Project example |
|---|---|---|
| 401 Unauthorized | You are not authenticated: no token, invalid token, expired token, or missing service key | No `Authorization` header on booking |
| 403 Forbidden | You are authenticated, but your role is not allowed | A Passenger calls `POST /api/trains` |

**Answer:** 401 means “prove who you are”; 403 means “I know who you are, but you cannot do this.” Ownership failures in this project deliberately return 404 instead of 403, so another user’s booking is not disclosed.

## E30. What are the types of JWT tokens?

**Answer:** Two different classifications are often mixed together:

- **By purpose:** access tokens and refresh tokens. This project uses an access token only.
- **By protection:** signed JWTs (JWS) and encrypted JWTs (JWE). A signed token is readable but tamper-evident; an encrypted token hides its payload. This project uses signed JWTs only, with HMAC-SHA256.

So the accurate statement is: “My project uses a signed access JWT. It does not use refresh tokens or encrypted JWTs.”

---
---

# Section F — REST API, Controllers and DTOs

## F1. What is a REST API?

**Answer:** A REST API exposes resources through URLs and uses standard HTTP methods. The client sends a request with a method, path, headers and optional body; the server returns a status code and usually JSON. REST is stateless: each request carries its own authentication and data. This project follows REST style for its CRUD and action endpoints.

**In my project:** Examples are `GET /api/trains`, `POST /api/tickets/book`, `PUT /api/trains/{id}`, `DELETE /api/trains/{id}`. JSON is used for request and response bodies.

## F2. What are GET, POST, PUT, PATCH and DELETE?

**Answer:** 

- **GET:** read data; should not change state.
- **POST:** create a resource or trigger an action.
- **PUT:** replace or fully update a resource.
- **PATCH:** partially update a resource.
- **DELETE:** remove a resource.

**In my project:** GET is used for trains, tickets and payments. POST is used for register, login, add train, add fare, quote, seat actions, book, cancel, initiate, confirm and refund. PUT is used for train, station and fare updates. DELETE is used for train deletion. PATCH is **not used**.

## F3. Difference between PUT and PATCH

**Answer:** PUT sends the full representation of the resource and expects the server to replace it. PATCH sends only the fields to change and expects a partial update. PUT is idempotent; repeating the same PUT should produce the same result. PATCH can also be idempotent, but it depends on the patch format and logic.

**In my project:** Updates use PUT with a full DTO. For example, `UpdateTrain` sends the train fields again. There is no PATCH endpoint.

## F4. How does the HTTP DELETE method work?

**Answer:** The client sends `DELETE` to the resource URL. The server checks authentication and authorization, checks that the resource exists, applies business rules, deletes it, and returns a status such as 204 No Content. A delete can be blocked by related data or business rules. The method should be idempotent from the client’s point of view.

**In my project:** `DELETE /api/trains/{id}` is Admin-only. `TrainService.DeleteTrain` first calls ReservationService to check whether bookings exist. If bookings exist, it returns 409 and keeps the train. If ReservationService is unavailable, it returns 500 and fails safe. If allowed, EF Core deletes the train and cascade deletes its stations, classes, fares and availability rows.

**Code location:** `TrainManagementService/Controllers/TrainsController.cs` → `DeleteTrain`; `TrainService.DeleteTrain`; `TrainDbContext` cascade configuration.

## F5. What is IActionResult?

**Answer:** `IActionResult` is an interface that represents the result of a controller action. It can be `OkObjectResult`, `CreatedAtActionResult`, `NotFoundResult`, `NoContentResult`, `StatusCodeResult` and others. The framework executes the result and writes the HTTP response. It lets one action return different status codes without changing its return type.

**In my project:** Controller actions return `Task<IActionResult>`. For example, registration returns `StatusCode(201, ...)`, a read returns `Ok(...)`, and train deletion returns `NoContent()`.

## F6. Why do we use IActionResult?

**Answer:** It gives flexibility to return the correct status for each situation. It also makes the controller’s intent clear in code, such as `Ok`, `NotFound` or `StatusCode`. It separates the result object from the HTTP response creation. `ActionResult<T>` is another option, but this project uses `IActionResult`.

**In my project:** `TicketsController.BookTicket` returns `StatusCode(201, result)`, because a new booking is created. `TrainsController.DeleteTrain` returns `NoContent()`.

## F7. What is a Controller?

**Answer:** A controller is the HTTP entry point of a service. It reads route, query and body data, applies authorization attributes, calls the service layer, and converts the result into an HTTP response. It should not contain database queries or long business rules. In this project, controllers are thin and delegate to services.

**In my project:** `AccountController`, `TrainsController`, `FareController`, `SeatsController`, `TicketsController`, `InternalController` and `PaymentsController`.

## F8. What is the responsibility of the Service layer?

**Answer:** The service layer contains business rules and orchestration. It validates domain rules, decides status codes for business failures, calls repositories, calls other services, and coordinates compensation. It should not know HTTP details such as `HttpContext` responses, although some services read the current user or authorization header through an accessor.

**In my project:** `AccountService` handles registration/login rules; `TrainService` handles train, station, class, fare and seat rules; `TicketService` handles booking and cancellation; `PaymentService` handles payment state and ownership.

## F9. What is the responsibility of the Repository layer?

**Answer:** The repository layer contains data-access code. It builds EF Core queries, adds, updates and deletes entities, and saves changes. It should not contain business decisions such as “a cancelled booking may not be refunded.” Keeping queries here makes the service easier to read and test.

**In my project:** `PassengerRepo`, `TrainRepo`, `BookingRepo` and `PaymentRepo`. Tests mock these interfaces, so service tests do not need a real database.

## F10. What is Model Binding?

**Answer:** Model binding is how ASP.NET Core turns HTTP data into C# action parameters. It reads the JSON body, route values, query string and form data, converts them to the parameter types, and reports errors. `[ApiController]` automatically returns 400 for invalid binding. The model binder does not apply business rules; those belong in the service.

**In my project:** `[FromBody] SignUpRequest`, `[FromBody] BookRequest`, `[FromQuery] string from`, `[FromQuery] DateOnly date`, and route values such as `{id:int}` are bound automatically.

## F11. How does Model Binding work in my project?

**Answer:** For `POST /api/account/register`, the JSON body is bound to `SignUpRequest`. For `GET /api/trains/search?from=...&to=...&date=...`, the query values are bound to `string` and `DateOnly`. For `GET /api/trains/5`, the route value is bound to `int id`. A malformed body or an invalid type returns 400 before the action. Missing business fields are checked later in the service and return a 400 `ApiException`.

**In my project:** DTOs have no DataAnnotations validation attributes; the service performs the business validation. `[ApiController]` still handles binding and type errors.

## F12. What is a DTO?

**Answer:** A DTO (Data Transfer Object) is a simple class used to carry data between the API and the service or client. It contains only the fields needed for that operation. It is not mapped to a database table. DTOs keep the API contract separate from the database entity.

**In my project:** Request DTOs include `SignUpRequest`, `SignInRequest`, `BookRequest`, `CancelRequest`, `TrainDto`, `QuoteRequest`, `SeatRequest`, `InitiateRequest` and `ConfirmRequest`. Response DTOs include `SignInResponse`, `BookResult`, `TicketDto`, `TrainDto`, `QuoteResult` and `PaymentDto`.

## F13. Why do we use DTOs?

**Answer:** DTOs control exactly what the client sends and receives. They stop the API from exposing database columns that should remain private, such as password hashes. They also prevent clients from setting fields they should not set, such as `Role` or `BookingId`. They make the API contract stable even if the entity changes.

**In my project:** Registration accepts only full name, email and password. The server forces the role. The `Passenger` entity contains `PasswordHash` and `PasswordSalt`, but those fields are never returned in a DTO.

## F14. What are the advantages of DTOs?

**Answer:** DTOs improve security, reduce over-posting, avoid exposing navigation properties and internal fields, make responses smaller, and decouple the API from the database schema. They also make validation and documentation clearer. The cost is mapping code between entities and DTOs.

**In my project:** Mapping is done manually, for example `MapTrain`, `MapTicket`, `MapFare` and `MapAvailability`. There is no AutoMapper.

## F15. Difference between Entity and DTO

| Point | Entity | DTO |
|---|---|---|
| Purpose | Database row | API request/response shape |
| Mapped by EF Core | Yes | No |
| Contains navigation properties | Usually yes | Usually no |
| May contain secrets | Yes, e.g. password hash | No |
| Changes with database schema | Yes | Changes only when the API contract changes |
| Project example | `Passenger`, `Booking`, `Train` | `SignUpRequest`, `BookResult`, `TrainDto` |

## F16. Give actual examples of Request and Response DTOs

**Request DTO:**

```csharp
public class BookRequest
{
    public int TrainId { get; set; }
    public string Class { get; set; } = string.Empty;
    public string FromStation { get; set; } = string.Empty;
    public string ToStation { get; set; } = string.Empty;
    public DateOnly JourneyDate { get; set; }
    public List<PassengerRequest> Passengers { get; set; } = new();
}
```

**Response DTO:**

```csharp
public class BookResult
{
    public string Message { get; set; } = string.Empty;
    public string Pnr { get; set; } = string.Empty;
    public decimal Amount { get; set; }
    public string Status { get; set; } = string.Empty;
    public int PaymentId { get; set; }
    public List<string> Seats { get; set; } = new();
}
```

**In my project:** `BookRequest` is in `ReservationService/DTOs/BookRequest.cs`; `BookResult` is in `ReservationService/DTOs/BookResult.cs`. `TrainDto` is a combined request/response DTO in TrainManagementService.

## F17. Why should we avoid directly exposing database entities?

**Answer:** Entities can contain sensitive fields, navigation properties and database-specific details. Exposing them can allow over-posting, where a client sets a field it should not control. It can also cause large or circular JSON, leak password hashes, and break clients whenever the database schema changes. DTOs prevent these problems.

**In my project:** `Passenger` has `PasswordHash` and `PasswordSalt`; these are never returned. `Booking` has `BookingPassengers`; the API returns a controlled `TicketDto` with only the needed passenger fields.

## F18. What happens if we rename a Controller?

**Answer:** In this project, routes are defined by `[Route("api/...")]` and HTTP method attributes, not by the controller class name. Renaming the class alone does not change the URL. It does change C# type references, DI resolution, test references, logs, Swagger tags and documentation. If the `[Route]` attribute is also changed, the public URL changes.

**In my project:** `TrainsController` has `[Route("api/trains")]`. Renaming the class to `TrainController` without changing the route would still expose `/api/trains`. Renaming the route would break clients, tests and gateway transforms.

## F19. How does Controller renaming affect API routes?

**Answer:** With attribute routing, the route comes from the attributes. The class name is not part of the URL. So a class rename is mostly a code-level refactor. A route attribute change is a breaking API change. Swagger operation grouping may change because the controller name is often used as the tag. The gateway routes and frontend calls must be updated only if the path changes.

**In my project:** All controllers use explicit `[Route]` attributes. Do not confuse a class rename with a route rename.

## F20. Explain important HTTP status codes used in my project

**Answer:** The main codes are:

| Code | Used for |
|---|---|
| 200 | Successful read, update, login, quote, payment, cancellation |
| 201 | New registration, train, fare or booking |
| 204 | Successful train deletion with no response body |
| 400 | Invalid input, invalid email/password format, past date, bad station order |
| 401 | Missing/invalid/expired JWT, or missing internal service key |
| 403 | Valid JWT but wrong role |
| 404 | Train/booking/payment not found; also hides another user’s booking/payment |
| 409 | Duplicate train/fare/email, no seats, already cancelled/refunded, invalid state transition |
| 500 | Downstream service unavailable or unexpected server error |

**In my project:** The exact status is chosen in the service with `ApiException`, or by the global middleware for unexpected errors. A successful booking returns 201 because it creates a new resource.

## F21. What is CORS?

**Answer:** CORS means Cross-Origin Resource Sharing. Browsers block JavaScript from reading responses from a different origin unless the server sends the correct CORS headers. The server must allow the client’s origin, methods and headers, and must handle the browser’s preflight `OPTIONS` request. CORS is a browser security feature, not a server authentication feature.

**In my project:** The API and Swagger UI are served by the same service origin, so Swagger does not need CORS. A separate Angular application on another port would need CORS configuration.

## F22. Why is CORS used in ASP.NET Core Web API?

**Answer:** It allows a browser-based frontend on a different origin to call the API safely. Without it, the browser blocks the response even if the API is running. CORS should allow only trusted origins, not every origin in production. It must be configured before the endpoints and with the correct policy.

**In my project:** CORS is not required for the current Swagger-based demonstration. It would be required if an Angular frontend were added on a different port.

## F23. Is CORS configured in my project?

**Answer:** No. There is no `AddCors`, `UseCors`, `AllowAnyOrigin` or CORS policy in any service or in the gateway. Swagger works because it is served from the same origin as the API. A cross-origin frontend would fail unless CORS is added later. This is a documented limitation, not a hidden configuration.

---
---

# Section G — Validations and Business Logic

## G1. What is validation?

**Answer:** Validation is checking that data is present, correctly formatted and allowed by business rules before it is used or saved. Input validation checks the shape of the request; business validation checks domain rules and current state. Good validation returns a clear 400 or 409 and does not save invalid data.

**In my project:** Validation is done manually in the service layer and is backed by database constraints for important rules.

## G2. What types of validations are used in my project?

**Answer:** The project uses:

- **Required-field validation:** names, emails, classes, stations, dates, IDs.
- **Format validation:** email with `MailAddress`; class codes from a fixed list; run days from a fixed list.
- **Range validation:** age 1–120; 1–6 passengers; positive amount; positive seat capacity.
- **Business validation:** source and destination must differ, station order must be valid, train must run on the date, duplicate train/fare/email, ownership, status transitions.
- **Database validation:** check constraints, unique indexes, foreign keys and cascade rules.

**In my project:** Manual service checks run first for friendly messages; database constraints are the final guard.

## G3. What is FluentValidation?

**Answer:** FluentValidation is a third-party .NET library for writing validation rules in fluent C# code, separate from the DTO. Rules are usually written in a validator class with `RuleFor`. It integrates with ASP.NET Core model validation and can return structured errors. It is popular because rules are readable and testable.

**In my project:** FluentValidation is **not installed and not used**. Validation is manual inside the services.

## G4. Is FluentValidation implemented in my project?

**Answer:** No. There is no FluentValidation package reference, no `AbstractValidator<T>` class, and no `AddFluentValidation` registration. If the external architect asks, say clearly that the project uses manual validation and explain FluentValidation as a separate concept.

## G5. Explain common FluentValidation methods

**Answer:** These are concepts, not code from this project:

- `RuleFor(x => x.Email)` selects the property to validate.
- `.NotEmpty()` rejects null, empty or whitespace.
- `.EmailAddress()` checks email format.
- `.Matches(@"^\d{10}$")` checks a regular-expression pattern.
- `.Must(x => ...)` runs a custom predicate.
- `.WithMessage("...")` sets the error message.

An example, if FluentValidation were used, would be:

```csharp
RuleFor(x => x.Email)
    .NotEmpty().WithMessage("Email is required.")
    .EmailAddress().WithMessage("Email is not valid.");

RuleFor(x => x.Age)
    .Must(age => age is >= 1 and <= 120)
    .WithMessage("Age must be between 1 and 120.");
```

**In my project:** The same ideas are implemented with `if` checks that throw `ApiException(400, "...")`.

## G6. Explain the actual validation code used in my project

**Answer:** The main validation groups are:

| Area | Actual checks | Code location |
|---|---|---|
| Registration | Required fields, trimmed name/email, name max 100, email max 100 and format, strong password, duplicate email, role forced to Passenger | `PassengerService/Services/AccountService.cs` → `Register` |
| Login | Email and password required; verify PBKDF2 hash | `AccountService.Login` |
| Train add/update | Required fields and lengths, source ≠ destination, distance > 0, valid/normalized run days, duplicate TrainNo, station stop 1 = source, increasing distances, unique stop numbers, valid classes, unique class codes | `TrainManagementService/Services/TrainService.cs` → `AddTrain`, `UpdateTrain`, `ValidateTrainDetails`, `ValidateStationSchedule`, `ValidateClasses` |
| Fare | Class exists on train, base fare > 0, multiplier > 0, duplicate train+class | `TrainService.AddFare`, `UpdateFare` |
| Seats | Valid train/class/date, positive seat count, enough seats, restore not above total | `TrainService.CheckSeats`, `ReduceSeats`, `RestoreSeats`; `TrainRepo.TryReduceSeats`, `TryRestoreSeats` |
| Booking | TrainId > 0, class/stations required, stations differ, date not past, 1–6 passengers, each name required and ≤ 100, age 1–120, train runs on date, class/stations exist, from before to | `ReservationService/Services/TicketService.cs` → `ValidateBookRequest`, `BookTicket` |
| Cancellation | PNR required, booking exists, ownership, not already cancelled, allowed status | `TicketService.CancelTicket` |
| Payment | BookingId > 0, amount > 0, duplicate payment, ownership, pending state, transaction-ref length, refund state | `PaymentService/Services/PaymentService.cs` |
| Internal callback | JWT required and `X-Service-Key` must match | `ReservationService/Controllers/TicketsController.cs` → `UpdatePayment` |

**In my project:** Some checks are intentionally duplicated at the database level with unique indexes and check constraints.

## G7. How is email validation performed?

**Answer:** Registration trims the email, checks its length, and uses `System.Net.Mail.MailAddress` to parse it. The parsed address must equal the input (case-insensitive), which rejects display-name forms such as `Name <a@b.com>`. It catches parsing exceptions and returns false. This checks format only; it does not verify that the mailbox exists or that the domain can receive mail.

**Code location:** `PassengerService/Helpers/SecurityHelper.cs` → `IsValidEmail`; called from `AccountService.Register`.

## G8. How is phone number validation performed?

**Answer:** Phone number validation is **not implemented**, because the project has no phone number field in the passenger, booking or registration model. If a phone field were added, a simple approach would be a regex for digits and length, or a library for E.164 format. Do not claim that a phone regex exists in this code.

## G9. How is password validation performed?

**Answer:** Registration requires at least 8 characters, at least one uppercase letter, one lowercase letter, one digit and one special character that is not a letter, digit or whitespace. The password is never stored in plain text. `SecurityHelper.HashPassword` generates a 16-byte random salt and computes PBKDF2-SHA256 with 100,000 iterations and a 32-byte hash. Login recomputes the hash and compares it with `CryptographicOperations.FixedTimeEquals`.

**Code location:** `PassengerService/Helpers/SecurityHelper.cs` → `IsStrongPassword`, `HashPassword`, `VerifyPassword`; `AccountService.Register`, `Login`.

## G10. How is duplicate email registration prevented?

**Answer:** There are two guards. First, `AccountService.Register` calls `PassengerRepo.GetByEmail` and returns 400 if a user already exists. Second, the `Passenger.Email` column has a unique index, and the service catches `DbUpdateException` and returns the same 400. The database guard handles two simultaneous registrations that both pass the first check. Email lookup is case-insensitive by lowercasing in the query.

**Code location:** `PassengerService/Repositories/PassengerRepo.cs` → `GetByEmail`; `PassengerService/Data/PassengerDbContext.cs` → unique index; `AccountService.Register`.

## G11. How is duplicate train creation prevented?

**Answer:** `TrainService.AddTrain` checks `TrainNoExists` before saving and returns 409 if the train number is used. The `Train.TrainNo` column also has a unique index, and the service catches `DbUpdateException` as a final race guard. Duplicate stations per stop and duplicate classes per train are also checked, with unique indexes on `(TrainId, StopNumber)` and `(TrainId, ClassCode)`.

**Code location:** `TrainManagementService/Services/TrainService.cs` → `AddTrain`; `TrainRepo.TrainNoExists`; `TrainDbContext` unique indexes.

## G12. How are duplicate bookings prevented?

**Answer:** Duplicate bookings are **not prevented**. A passenger can create more than one booking for the same train, date, class and journey. There is no idempotency key, no unique constraint on `(UserId, TrainId, JourneyDate, Class)`, and no “already booked” check. What is prevented is a duplicate payment for one booking (unique `Payment.BookingId`), duplicate seat numbers inside one booking (unique `BookingId + SeatNo`), and assigning the same seat number to two active bookings in the same process.

**In my project:** Do not claim “duplicate booking prevention” in the viva. Say “the project prevents duplicate payments and duplicate seats, but it does not prevent a user from making the same journey booking twice.”

## G13. How does the system prevent overbooking?

**Answer:** Seat count is protected by a conditional SQL update. `TryReduceSeats` updates the row only when `SeatsAvailable >= requestedCount`; if zero rows are affected, the service returns 409 “Not enough seats available.” Restore is also conditional, so it cannot push availability above total seats. This protects the seat count even against concurrent updates. Seat-number assignment is protected only by a process-wide semaphore, so it is safe for a single service instance but not for multiple instances.

**In my project:** This is partial concurrency protection. Do not claim a distributed lock or full multi-instance safety. There is no database-level unique constraint for seat numbers across different bookings.

## G14. How are seat availability and seat assignment managed?

**Answer:** Availability is stored per train, class and journey date. The first check or booking creates an `Availability` row lazily from the class’s `SeatCapacity`, with `TotalSeats` and `SeatsAvailable`. Booking reduces availability by the passenger count; cancellation or payment failure restores it. Seat labels are `S1`, `S2`, and so on. `AssignSeats` collects taken seats for active bookings, puts them in a case-insensitive `HashSet`, and chooses the lowest free numbers. The `BookingPassenger` table stores one row per traveller with the seat number.

**In my project:** There is no coach layout, berth type, seat map or user-selected seat. Seat assignment is automatic. `GetTakenSeats` considers only `PendingPayment` and `Confirmed` bookings, because those hold seats.

## G15. How is the fare calculated?

**Answer:** The fare for one passenger is:

`(distance from the To station − distance from the From station) × BaseFare × ClassMultiplier`

The result is rounded to two decimal places with `MidpointRounding.AwayFromZero`. The total amount is the per-passenger fare multiplied by the number of passengers and rounded again. This is a simple distance-based fare; there are no taxes, discounts, dynamic pricing or service charges.

**Example:** 192 km × 1.5 × 2.0 = 576.00 per passenger; two passengers = 1152.00.

**Code location:** `TrainManagementService/Services/TrainService.cs` → `GetQuote`; `ReservationService/Services/TicketService.cs` → `BookTicket` for the total.

## G16. What is HashSet in C#?

**Answer:** `HashSet<T>` is a collection that stores unique values and provides fast average-case lookup, insertion and removal. Adding a duplicate does not create a second copy; `Add` returns false if the value already exists. It is useful for membership tests and de-duplication.

## G17. Why do we use HashSet?

**Answer:** It avoids duplicate values and is faster than scanning a `List` for membership. It expresses the intent “a set of unique items” clearly. In seat assignment, the code needs to know quickly whether a seat is already taken and to keep the chosen seats unique.

## G18. Is HashSet used in my project? If yes, explain its actual purpose.

**Answer:** Yes. `TicketService.AssignSeats` creates a `HashSet<string>` from the taken seat numbers with `StringComparer.OrdinalIgnoreCase`. It then tries `S1`, `S2`, and so on. `used.Add(seat)` returns false when the seat is already present, so the loop skips it. When `Add` returns true, the seat is free and is added to the result. The set prevents duplicate seat labels inside one booking.

**Code location:** `ReservationService/Services/TicketService.cs` → `AssignSeats`.

## G19. Difference between input validation and business validation

**Answer:** Input validation checks the shape and basic rules of the request: required fields, types, lengths, email format, age range. Business validation checks the current domain state and rules: does the train exist, does it run on that date, does the from station come before the to station, are seats available, does this user own the booking, is the payment pending. Input validation can often run without a database; business validation usually needs data and can return 404, 409 or 403.

**In my project:** Required fields and formats are input validation; duplicate train numbers, station order, run day, seat availability, ownership and status transitions are business validation.

---
---

# Section H — Database, EF Core and ADO.NET

## H1. Explain the complete database structure

**Answer:** The system has four SQL Server databases. `PassengerDB` stores users and roles. `TrainDB` stores trains, stations, classes, fares and date-wise availability. `ReservationDB` stores bookings and travellers on each booking. `PaymentDB` stores one payment per booking. There are nine tables in total. Relationships inside one database are real SQL foreign keys; relationships across databases are logical integer references only.

**In my project:** The four databases are separate because of Database-per-Service. `Booking.UserId` is a logical reference to `Passenger.UserId`; `Booking.TrainId` is a logical reference to `Train.TrainId`; `Payment.BookingId` is a logical reference to `Booking.BookingId`. None of these is a cross-database foreign key.

## H2. Explain each database and its tables

**Answer:** 

| Database | Table | Main columns | Keys and important rules |
|---|---|---|---|
| PassengerDB | `Passenger` | UserId, FullName, Email, PasswordHash, PasswordSalt, Role | PK UserId; unique Email; required fields; Role max 20 |
| TrainDB | `Train` | TrainId, TrainNo, Name, Source, Destination, DepartureTime, ArrivalTime, Distance, RunDays | PK TrainId; unique TrainNo; distance > 0; source ≠ destination |
| TrainDB | `Station` | StationId, TrainId, StationName, StopNumber, DistanceFromSource, ArrivalTime, DepartureTime | PK StationId; FK TrainId; unique (TrainId, StopNumber) |
| TrainDB | `TrainClass` | ClassId, TrainId, ClassCode, SeatCapacity | PK ClassId; FK TrainId; unique (TrainId, ClassCode); capacity > 0; class-code check |
| TrainDB | `Fare` | FareId, TrainId, Class, BaseFare, ClassMultiplier | PK FareId; FK TrainId; unique (TrainId, Class); positive values |
| TrainDB | `Availability` | InventoryId, TrainId, JourneyDate, Class, TotalSeats, SeatsAvailable | PK InventoryId; FK TrainId; unique (TrainId, JourneyDate, Class); seats between 0 and total |
| ReservationDB | `Booking` | BookingId, UserId, TrainId, PNR, Class, JourneyDate, FromStation, ToStation, Amount, Status | PK BookingId; unique PNR; status check; amount > 0; logical UserId/TrainId |
| ReservationDB | `BookingPassenger` | BookingPassengerId, BookingId, PassengerName, Age, SeatNo | PK; FK BookingId; age 1–120; unique (BookingId, SeatNo) |
| PaymentDB | `Payment` | PaymentId, BookingId, Amount, Status, TransactionRef | PK PaymentId; unique BookingId; amount > 0; status check; logical BookingId |

**In my project:** Table names are singular (`Passenger`, `Train`, `Payment`), while DbSet names are plural (`Passengers`, `Trains`, `Payments`).

## H3. How is database connectivity implemented?

**Answer:** Each service reads its connection string from configuration, registers a `DbContext` with `UseSqlServer`, and resolves the context through DI. Controllers call services, services call repositories, and repositories use the injected context. EF Core opens and closes the SQL connection as needed and tracks entities until the context is disposed at the end of the request.

**Important code:**

```csharp
builder.Services.AddDbContext<ReservationDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("ReservationDB")));
```

**Code location:** The `AddDbContext` block in each `Program.cs`, the `Data/*DbContext.cs` files, and the `Repositories` classes.

## H4. What is a Connection String?

**Answer:** A connection string is a set of key-value settings that tells a database provider how to reach a database. It normally contains the server, database name, authentication method and options such as encryption and timeout. It is configuration, not code. It should not be committed with real credentials.

**In my project:** The connection strings are under `ConnectionStrings` in each `appsettings.json`. The actual values are environment-specific and may be overridden by environment variables or user secrets. This guide does not print credentials.

## H5. Where are connection strings configured?

**Answer:** They are configured in each service’s `appsettings.json` under `ConnectionStrings`: `PassengerDB`, `TrainDB`, `ReservationDB`, `PaymentDB`. The ASP.NET Core configuration system also reads environment variables and user secrets, which override the JSON values. The service reads the value through `builder.Configuration.GetConnectionString(...)`.

**Code location:** `PassengerService/appsettings.json`, `TrainManagementService/appsettings.json`, `ReservationService/appsettings.json`, `PaymentService/appsettings.json`.

## H6. What is Entity Framework Core?

**Answer:** EF Core is an object-relational mapper for .NET. It maps C# classes to tables, properties to columns, and LINQ queries to SQL. It provides change tracking, migrations, relationships and async database methods. It reduces hand-written ADO.NET code but still uses ADO.NET providers underneath.

**In my project:** EF Core 10.0.15 with the SQL Server provider. Every service uses a `DbContext` and repositories; there is no hand-written SQL for normal operations.

## H7. What is DbContext?

**Answer:** `DbContext` represents one session with the database. It holds `DbSet` properties, tracks entities, builds queries, saves changes and manages transactions for one `SaveChangesAsync` call. It is not thread-safe and should normally be scoped to one request.

**In my project:** `PassengerDbContext`, `TrainDbContext`, `ReservationDbContext` and `PaymentDbContext`. Each overrides `OnModelCreating` to configure tables, keys, indexes, relationships and check constraints.

## H8. What is DbSet?

**Answer:** `DbSet<T>` represents a table or queryable collection of one entity type. It is used to query, add, update and remove entities. For example, `_db.Bookings` represents the `Booking` table. LINQ methods on a `DbSet` are translated to SQL by EF Core.

**In my project:** `PassengerDbContext.Passengers`, `TrainDbContext.Trains`/`Stations`/`TrainClasses`/`Fares`/`Availabilities`, `ReservationDbContext.Bookings`/`BookingPassengers`, and `PaymentDbContext.Payments`.

## H9. What are EF Core migrations?

**Answer:** Migrations are versioned C# files that describe database schema changes. Each migration has an `Up` method to apply the change and a `Down` method to reverse it. EF Core records applied migrations in the `__EFMigrationsHistory` table. Migrations allow the schema to be updated consistently across environments.

**In my project:** Each service has a `Migrations` folder. The services call `db.Database.Migrate()` at startup, except when the environment is `Testing`. The `*DbContextFactory` classes let `dotnet ef` create a context for migration commands.

## H10. How are databases and tables created in this project?

**Answer:** The databases and tables are created by EF Core migrations, not by hand-written `CREATE DATABASE` scripts in application code. On startup, each service creates a scope, resolves its DbContext and calls `Database.Migrate()`. EF creates the database if it does not exist, applies pending migrations, and updates the history table. The `Testing` environment skips this startup migration.

**Code location:** The startup block in each `Program.cs`; `Migrations` folders in each service.

## H11. What is data seeding?

**Answer:** Data seeding means inserting required starting data, such as an initial admin, reference roles or default categories. Seeding can be done with EF Core `HasData` in the model, or with a startup service. It should be idempotent so restarts do not create duplicates.

**In my project:** EF Core `HasData` is **not used**. The only seed is the Admin account, created by `AdminSeeder` at startup. Trains, stations, classes, fares and demo bookings are not seeded; they are created through APIs.

## H12. How is data seeding implemented in my project?

**Answer:** `PassengerService` runs `AdminSeeder.SeedAdmin()` after `Database.Migrate()`, inside a DI scope. The seeder checks whether any Admin already exists. It reads `Admin:Email`, `Admin:Password` and `Admin:FullName`. If credentials are missing, it logs a warning and returns. If the email is already used, it logs a warning and returns. Otherwise it hashes the password and inserts one Passenger row with `Role = "Admin"`.

**Code location:** `PassengerService/Helpers/AdminSeeder.cs`; call in `PassengerService/Program.cs`.

## H13. How is the Admin account created?

**Answer:** It is created only by the startup seeder, not by an API. The email, password and optional full name come from configuration. The password is hashed with PBKDF2 before saving. The role is set to `Admin`. If the configuration is missing or the email is already registered, no Admin is inserted. This design prevents public Admin registration.

**In my project:** If Admin login returns 401, first check that `Admin:Password` was configured before PassengerService started and that an account with that email already exists with a different password.

## H14. What are Navigation Properties in EF Core?

**Answer:** Navigation properties let an entity reference a related entity or collection. A reference navigation is a single object, such as `Booking.Booking` from a passenger row. A collection navigation is a list, such as `Train.Stations`. EF uses them for relationships, `Include`, and loading related data. They do not by themselves create columns; the foreign key does.

**In my project:** `Train.Stations`, `Train.Classes`, `Train.Fares`, `Train.Availabilities`; the reverse `Station.Train`, `TrainClass.Train`, `Fare.Train`, `Availability.Train`; `Booking.BookingPassengers` and `BookingPassenger.Booking`.

## H15. Give actual examples of Navigation Properties

**Answer:** 

```csharp
public class Train
{
    public List<Station> Stations { get; set; } = new();
    public List<TrainClass> Classes { get; set; } = new();
    public List<Fare> Fares { get; set; } = new();
    public List<Availability> Availabilities { get; set; } = new();
}

public class Booking
{
    public List<BookingPassenger> BookingPassengers { get; set; } = new();
}
```

**In my project:** `TrainDbContext` configures the one-to-many relationships and cascade deletes. `ReservationDbContext` configures `Booking` → `BookingPassenger` with cascade delete.

## H16. What is Lazy Loading?

**Answer:** Lazy loading loads a related entity only when the navigation property is first accessed. It usually requires `virtual` navigation properties and EF Core proxies. It can be convenient, but it can cause many hidden queries (the N+1 problem) and can fail after the DbContext is disposed. Many teams avoid it in web APIs.

**In my project:** Lazy loading is **not used**. The navigation properties are not `virtual`, and the proxy package is not installed.

## H17. What is Eager Loading?

**Answer:** Eager loading loads related data in the same query, usually with `Include`. You explicitly choose the relationships you need. It prevents later hidden queries and works well with a short-lived request-scoped context.

**In my project:** `TrainRepo.GetTrain` uses `Include(t => t.Stations)` and `Include(t => t.Classes)`. `BookingRepo.GetByPnr`, `GetById` and `GetByUser` use `Include(b => b.BookingPassengers)`.

## H18. Difference between Lazy Loading and Eager Loading

| Point | Lazy Loading | Eager Loading |
|---|---|---|
| When related data loads | On first access | With the main query |
| Requires proxies/virtual | Usually yes | No |
| Number of queries | Can be many | Usually one or a small number |
| Risk | N+1 queries, disposed context errors | Loads more data than needed |
| Project use | Not used | Used with `Include` |

## H19. Which loading approach is used in my project?

**Answer:** The project uses eager loading with `Include` and explicit queries. It does not use lazy-loading proxies. Some reads also use projection, such as selecting only seat numbers with `SelectMany`/`Select`, and some use `AsNoTracking` for read-only data.

**In my project:** `TrainRepo.GetSeats` uses `AsNoTracking` so a read after a conditional update sees the fresh row. `BookingRepo.GetTakenSeats` projects only seat numbers instead of loading full bookings.

## H20. What is the purpose of Include()?

**Answer:** `Include` tells EF Core to load a related navigation property in the same query. Without it, the navigation may be empty or require a separate query. It is used for eager loading. `ThenInclude` can load a deeper relationship. Too many `Include` calls can produce large joins and slow queries.

**In my project:** `GetTrain` includes stations and classes so the service can validate stops and classes. `GetByPnr` includes booking passengers so the response can list travellers and seats.

## H21. What is ADO.NET?

**Answer:** ADO.NET is the low-level data-access API in .NET. It provides `SqlConnection`, `SqlCommand`, `SqlDataReader`, `SqlDataAdapter`, `DataSet` and `DataTable`. It gives full control over SQL and connections, but you must write queries, map results, handle parameters and manage connections yourself.

**In my project:** ADO.NET is not used directly in application code. EF Core’s SQL Server provider uses ADO.NET internally to talk to SQL Server.

## H22. What is Connected Architecture in ADO.NET?

**Answer:** In connected architecture, the application keeps a connection open while it reads or writes. It uses `SqlConnection`, `SqlCommand` and `SqlDataReader`. It is efficient for streaming large results and immediate updates, but it holds a connection for longer and needs careful `using`/close handling.

## H23. What is Disconnected Architecture in ADO.NET?

**Answer:** In disconnected architecture, the application fills a `DataSet` or `DataTable` through a `SqlDataAdapter`, closes the connection, works with the data in memory, and later reconnects to update. It is useful for offline work and small in-memory datasets. It uses more memory and needs concurrency handling when updating.

## H24. Difference between Connected and Disconnected Architecture

| Point | Connected | Disconnected |
|---|---|---|
| Connection | Open during work | Opened, then closed |
| Main classes | Connection, Command, DataReader | DataAdapter, DataSet, DataTable |
| Memory | Lower | Higher |
| Best for | Streaming, immediate operations | Offline/in-memory data |
| Concurrency | Easier to control per operation | Needs row version/concurrency handling |
| Project | Not used directly | Not used directly |

## H25. Show a small code example of Connected Architecture

**Answer:** This is an illustrative example, not code from the project:

```csharp
using Microsoft.Data.SqlClient;

using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

using var command = new SqlCommand(
    "SELECT TrainNo, Name FROM dbo.Train WHERE Distance > @distance",
    connection);
command.Parameters.AddWithValue("@distance", 100);

using var reader = await command.ExecuteReaderAsync();
while (await reader.ReadAsync())
{
    Console.WriteLine($"{reader["TrainNo"]} - {reader["Name"]}");
}
```

**Explanation:** The connection stays open while the reader reads. `using` disposes the reader, command and connection. Parameters prevent SQL injection.

## H26. Show a small code example of Disconnected Architecture

**Answer:** This is also illustrative, not code from the project:

```csharp
using Microsoft.Data.SqlClient;
using System.Data;

var table = new DataTable();

using (var connection = new SqlConnection(connectionString))
using (var adapter = new SqlDataAdapter(
    "SELECT TrainNo, Name FROM dbo.Train", connection))
{
    adapter.Fill(table);
}

foreach (DataRow row in table.Rows)
{
    Console.WriteLine($"{row["TrainNo"]} - {row["Name"]}");
}
```

**Explanation:** The adapter fills the in-memory table inside the `using` block and closes the connection. The loop runs after the connection is closed.

## H27. Is ADO.NET directly implemented in my project?

**Answer:** No. There are no `SqlConnection`, `SqlCommand`, `SqlDataReader`, `SqlDataAdapter` or `DataTable` usages in the application code. The project uses EF Core repositories. EF Core still relies on the SQL Server ADO.NET provider internally, but that is an implementation detail.

## H28. Difference between ADO.NET and Entity Framework Core

| Point | ADO.NET | EF Core |
|---|---|---|
| Level | Low-level data access | ORM on top of ADO.NET |
| SQL | Written by developer | Generated from LINQ, or raw SQL when needed |
| Mapping | Manual | Automatic entity mapping |
| Change tracking | Manual | Built-in |
| Migrations | Not provided | Built-in migrations |
| Control | Maximum | Less low-level control, but easier for CRUD |
| Project | Not used directly | Used in all services |

**Answer:** ADO.NET is faster to fine-tune for special queries and gives full SQL control. EF Core is more productive for normal CRUD and relationships, but can generate inefficient SQL if queries are written carelessly. This project chooses EF Core for productivity and learning.

---
---

# Section I — LINQ, Async/Await and C# Fundamentals

## I1. What is LINQ?

**Answer:** LINQ means Language Integrated Query. It lets you query collections, arrays and EF Core `DbSet` objects with C# methods or query syntax. Common methods are `Where`, `Select`, `Any`, `FirstOrDefault`, `OrderBy` and `ToList`. With EF Core, the query is translated into SQL and executed by the database.

**In my project:** Repositories use LINQ, for example `_db.Trains.Where(...)`, `_db.Bookings.SelectMany(...)` and `_db.Passengers.AnyAsync(...)`.

## I2. Why do we use LINQ?

**Answer:** LINQ makes queries readable and type-safe. The compiler checks property names and types, and the same style works for in-memory collections and databases. With EF Core, it avoids most hand-written SQL and supports async methods. The risk is that a badly shaped query can generate inefficient SQL.

**In my project:** LINQ is used for filtering, existence checks, projections, ordering and eager loading.

## I3. Explain actual LINQ queries used in my project

**Answer:** Important examples are:

```csharp
// Find one passenger by a normalised email
return _db.Passengers.FirstOrDefaultAsync(p => p.Email.ToLower() == normalised);

// Check whether any Admin exists
return _db.Passengers.AnyAsync(p => p.Role == "Admin");

// Check whether a train number is already used
return _db.Trains.AnyAsync(t => t.TrainNo == trainNo && t.TrainId != exceptTrainId);

// Load a train with its stations and classes
return _db.Trains
    .Include(t => t.Stations)
    .Include(t => t.Classes)
    .FirstOrDefaultAsync(t => t.TrainId == id);

// Collect seat numbers from active bookings
return _db.Bookings
    .Where(b => b.TrainId == trainId
                && b.Class == classCode
                && b.JourneyDate == journeyDate
                && (b.Status == BookingStatuses.PendingPayment
                    || b.Status == BookingStatuses.Confirmed))
    .SelectMany(b => b.BookingPassengers)
    .Select(p => p.SeatNo)
    .ToListAsync();
```

**Code location:** `PassengerRepo.cs`, `TrainRepo.cs`, `BookingRepo.cs`.

## I4. Difference between Where() and Any()

**Answer:** `Where` filters and returns a sequence of all matching items. `Any` returns a single `bool` and stops after the first match. Use `Any` when you only need to know whether something exists; it is clearer and usually cheaper than counting or listing. Use `Where` when you need the matching items.

**In my project:** `TrainNoExists` uses `AnyAsync`; `GetTrainsWithSchedule` uses `Where`/`Include` when it needs the full trains.

## I5. Explain FirstOrDefault(), SingleOrDefault(), Select(), ToList(), Count() and OrderBy()

**Answer:** 

- `FirstOrDefault` returns the first item, or `null`/default if none. It does not throw when none exists.
- `SingleOrDefault` returns the only item, `null`/default if none, but throws if more than one exists.
- `Select` projects each item into a new shape, such as only a name or seat number.
- `ToList` executes the query and materializes all results into a list.
- `Count` returns the number of items.
- `OrderBy`/`OrderByDescending` sort the sequence.

**In my project:** `FirstOrDefaultAsync` is used for a user, train, fare or booking. `SelectMany` + `Select` is used to get seat numbers. `OrderBy` sorts trains by number, stations by stop, classes by code and tickets by booking ID descending.

## I6. What is async/await?

**Answer:** `async` marks a method that can use `await`. `await` waits for an asynchronous operation without blocking the current thread; the method returns to its caller until the operation completes. The compiler turns the method into a state machine. Async is especially useful for I/O such as database and HTTP calls.

**In my project:** Controllers return `Task<IActionResult>`, services return `Task<T>`, and repositories use `ToListAsync`, `FirstOrDefaultAsync`, `AnyAsync`, `SaveChangesAsync` and `ExecuteUpdateAsync`.

## I7. Why do we use async/await?

**Answer:** It frees the request thread while waiting for I/O, which helps the server handle more requests. It avoids blocking threads on database or network calls. It also makes the asynchronous nature of the operation visible in the method signature. It does not make a single operation faster; it improves scalability.

**In my project:** Booking makes several HTTP and database calls, all awaited. The thread is not blocked while waiting.

## I8. How is async/await implemented in my project?

**Answer:** The pattern runs through every layer. `TicketsController.BookTicket` is `async Task<IActionResult>`. `TicketService.BookTicket` is `async Task<BookResult>`. `BookingRepo.Add` is `async Task` and awaits `SaveChangesAsync`. `TrainClient` awaits `HttpClient.SendAsync`. The action awaits the service, and the framework writes the response when the task completes.

**Code location:** All controllers, services, repositories and `Clients` classes.

## I9. What is Task and Task<T>?

**Answer:** `Task` represents an asynchronous operation that does not return a value. `Task<T>` represents an asynchronous operation that returns a value of type `T`. You can await a task, check its status, or combine tasks with `Task.WhenAll`. A task can complete successfully, fail with an exception, or be cancelled.

**In my project:** `Task<IActionResult>` is the controller action result; `Task<BookResult>` is the booking result; `Task` is used for save/update operations; `Task<bool>` is used for existence checks.

## I10. Predict the output of a simple async/await program

**Answer:** Consider:

```csharp
Console.WriteLine("1");
await PrintAsync();
Console.WriteLine("4");

static async Task PrintAsync()
{
    Console.WriteLine("2");
    await Task.Delay(100);
    Console.WriteLine("3");
}
```

**Output:**

```text
1
2
3
4
```

**Explanation:** `1` prints first. `PrintAsync` starts synchronously and prints `2`. It hits `await Task.Delay`, returns an incomplete task to `Main`, and `Main` awaits it. After the delay, `PrintAsync` prints `3` and completes. Then `Main` continues and prints `4`.

## I11. Three async/await output prediction practice questions

### Practice 1

```csharp
Console.WriteLine("A");
await Task.Run(() => Console.WriteLine("B"));
Console.WriteLine("C");
```

**Output:** `A`, `B`, `C`.  
**Reason:** The `Task.Run` work prints `B`; `await` waits for it before printing `C`.

### Practice 2

```csharp
Console.WriteLine("A");
var task = WorkAsync();
Console.WriteLine("B");
await task;
Console.WriteLine("D");

static async Task WorkAsync()
{
    Console.WriteLine("C");
    await Task.Delay(10);
    Console.WriteLine("E");
}
```

**Output:** `A`, `C`, `B`, `E`, `D`.  
**Reason:** `WorkAsync` runs synchronously until the first `await` and prints `C`. It returns an incomplete task. `Main` prints `B`, then awaits. After the delay, `E` prints, the task completes, and `D` prints.

### Practice 3

```csharp
var t1 = PrintAsync("X");
var t2 = PrintAsync("Y");
await Task.WhenAll(t1, t2);

static async Task PrintAsync(string name)
{
    Console.WriteLine(name + "1");
    await Task.Delay(100);
    Console.WriteLine(name + "2");
}
```

**Expected output:** `X1`, `Y1`, `X2`, `Y2`.  
**Reason:** Both calls start synchronously and print their first line in order. The delays run concurrently. The order of `X2` and `Y2` is not guaranteed if the delays finish at different times; with equal delays, this is the usual result.

## I12. Difference between Dispose() and Finalize()

**Answer:** `Dispose()` is a deterministic cleanup method from `IDisposable`, called by code or by a `using` statement at a known point. `Finalize()` is a destructor called by the garbage collector at an unknown time, if at all. `Dispose` is for managed and unmanaged resources; a finalizer is a last-resort cleanup. The project uses `Dispose` through `using`, not custom finalizers.

**In my project:** `using var` is used for `HttpRequestMessage`, `HttpResponseMessage`, `MailMessage`, `SmtpClient` and startup DI scopes. `DbContext` is disposed by the DI container at the end of the request.

## I13. What is the purpose of the using statement?

**Answer:** `using` ensures that `Dispose()` is called when the variable leaves scope, even if an exception occurs. It is a safe, short way to release connections, streams, HTTP messages and mail objects. `using var` disposes at the end of the enclosing block; the older `using (...) { }` form disposes at the end of the block.

**In my project:** `using var request = new HttpRequestMessage(...)`, `using var response = await _http.SendAsync(request)`, `using var message = new MailMessage(...)`, `using var client = new SmtpClient(...)`, and `using var scope = app.Services.CreateScope()`.

## I14. What are Nullable Value Types?

**Answer:** A nullable value type can hold its normal value or `null`. It is written with `?`, for example `int?`, which is `Nullable<int>`. It has `HasValue`, `Value` and `GetValueOrDefault`. Nullable value types are useful for optional numbers, dates or boolean flags.

**In my project:** `DownstreamServiceException.StatusCode` is `int?`, because a transport failure may not have an HTTP status. `ValidateStation` has an optional `int? exceptStationId = null` so the same validation can exclude the row being updated.

## I15. What are Nullable Reference Types?

**Answer:** Nullable reference types are a compiler feature for reference types such as `string`. Writing `string?` says “this may be null”; writing `string` says “this should not be null.” The compiler warns about possible null use. It does not change the runtime type; it improves safety and documentation.

**In my project:** `string? authorizationHeader`, `string? TransactionRef`, `string? innerException` and `string? CurrentEmail` are used where null is allowed. Non-nullable `string` is used for required fields.

## I16. Difference between nullable value types and nullable reference types

| Point | Nullable value type | Nullable reference type |
|---|---|---|
| Example | `int?` | `string?` |
| Runtime representation | `Nullable<T>` struct | Same reference type, annotation only |
| Default when omitted | `null` for `Nullable<T>` | `null` for reference types |
| Compiler checks | `HasValue`/`Value` | Null-flow warnings |
| Project example | `int? StatusCode` | `string? TransactionRef` |

## I17. What is Method Overloading?

**Answer:** Overloading means multiple methods with the same name but different parameter lists. The compiler chooses the method by the number or types of arguments at compile time. The return type alone cannot distinguish overloads. It is useful for similar operations on different input types.

**Illustrative example (not a project method):**

```csharp
public int Add(int a, int b) => a + b;
public double Add(double a, double b) => a + b;
public string Add(string a, string b) => a + b;
```

**In my project:** Business code does not define custom overloaded methods. The concept is still important C# knowledge.

## I18. What is Method Overriding?

**Answer:** Overriding replaces a base-class virtual method with a derived-class implementation that has the same signature. The call is resolved at runtime through the object type, which supports polymorphism. The derived method uses the `override` keyword; the base method must be `virtual`, `abstract` or `override`.

**Actual example:**

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Passenger>(entity =>
    {
        entity.ToTable("Passenger");
        entity.HasKey(p => p.UserId);
        // ...
    });
}
```

**In my project:** Each `DbContext` overrides `OnModelCreating` from `DbContext` to configure its tables, keys, indexes, relationships and constraints.

## I19. Difference between Overloading and Overriding

| Point | Overloading | Overriding |
|---|---|---|
| Where | Same class (usually) | Base and derived class |
| Signature | Same name, different parameters | Same name and same parameters |
| Binding | Compile time | Runtime polymorphism |
| Keywords | No special keyword | `virtual`/`abstract` + `override` |
| Project example | Not used for business methods | `OnModelCreating` in each DbContext |

---
---

# Section J — Unit Testing and Swagger

## J1. What is Unit Testing?

**Answer:** Unit testing checks one small piece of code, usually one method or class, in isolation. Dependencies are replaced with mocks or fakes so the test is fast and deterministic. A unit test follows Arrange, Act, Assert and should test one behavior. It helps catch regressions when code changes.

**In my project:** The service tests use Moq for repositories, clients and email, so they do not need SQL Server, SMTP or the other services.

## J2. Which Unit Testing Framework is used?

**Answer:** The project uses **NUnit 3.14** as the test framework, **Moq 4.20.72** for mocks, and the .NET test SDK with NUnit3TestAdapter. The test project is `Railway.Tests` and targets .NET 10. It contains **46 test cases in 12 fixtures**, and the verified run is **46 passed, 0 failed**.

**Code location:** `Railway.Tests/Railway.Tests.csproj` and the `Railway.Tests/*.cs` files.

## J3. What is NUnit?

**Answer:** NUnit is a popular unit-testing framework for .NET. It discovers test classes and methods through attributes, runs them, and reports pass/fail results. It provides assertions such as `Assert.That`, setup/teardown methods, parameterized tests and async test support. It integrates with Visual Studio Test Explorer and `dotnet test`.

## J4. Why do we use NUnit?

**Answer:** It is mature, simple to read and supports async tests, parameterized tests and multiple assertions. Attributes make the test structure clear. It works well with Moq and the .NET CLI. The project uses NUnit’s `Assert.That` style for readable assertions.

## J5. What is Moq?

**Answer:** Moq is a mocking library for .NET. It creates fake implementations of interfaces or virtual members, lets you set return values, and records calls so you can verify them. It is used to isolate the class under test from databases, HTTP services and email.

**In my project:** `new Mock<ITrainClient>()`, `Mock<IPassengerRepo>`, `Mock<IBookingRepo>`, `Mock<IPaymentRepo>`, `Mock<IEmailSender>` and `Mock<IReservationClient>`.

## J6. What is mocking?

**Answer:** Mocking replaces a real dependency with a controlled fake. You define what the fake returns and then check whether the code called it correctly. Mocking keeps tests fast and removes external failures. It should not be used to mock the class under test itself.

**In my project:** `Train.Setup(c => c.GetQuote(...)).ReturnsAsync(...)` makes the train quote deterministic. `Payment.Verify(c => c.Initiate(...), Times.Once)` checks the booking called payment exactly once.

## J7. What is AAA in Unit Testing?

**Answer:** AAA means Arrange, Act, Assert:

- **Arrange:** create the object, mocks and input data.
- **Act:** call the method being tested.
- **Assert:** check the result, state or interactions.

It keeps a test focused and easy to read. Setup that is common to many tests can move into `[SetUp]`.

## J8. Explain Arrange, Act and Assert

**Answer:** In a booking test, Arrange creates the mock train client, quote, payment client and repository behavior. Act calls `Service.BookTicket(request, userId)`. Assert checks the returned PNR, amount, seats, saved booking status and that no restore happened. Mock verification is also part of Assert.

**In my project:** `ReservationBookingTests.BookTicket_WithValidData_ReturnsPendingBooking` follows exactly this pattern.

## J9. What is a Test Fixture?

**Answer:** A test fixture is a class that groups related tests and shared setup. In NUnit it is marked with `[TestFixture]`. The fixture can create mocks in `[SetUp]` so each test starts fresh. It is not the same as a database fixture; it is a test organization unit.

**In my project:** `AccountServiceTests`, `TrainServiceTests`, `ReservationBookingTests`, `PaymentServiceTests` and others are fixtures.

## J10. What is a Test Method?

**Answer:** A test method is a method marked with `[Test]` or `[TestCase]` that NUnit runs. It should test one behavior and end with assertions. It can be `void`, `Task` or `async Task` for async code. A test that throws an unexpected exception fails.

**In my project:** `Register_WithValidData_CreatesPassengerWithHashedPassword` is an async test method.

## J11. Explain NUnit attributes

**Answer:** 

- `[TestFixture]` marks a class as a test fixture.
- `[Test]` marks a method as a test.
- `[SetUp]` runs before each test in the fixture.
- `[TearDown]` would run after each test; **this project does not use `[TearDown]`**.
- `[TestCase(...)]` supplies parameters and creates one test case per row.
- `[OneTimeSetUp]` runs once before all tests in the fixture.
- `[OneTimeTearDown]` runs once after all tests; used by the gateway test to stop the test server.

**In my project:** `AccountServiceTests` has `[TestFixture]`, `[SetUp]`, `[Test]` and `[TestCase]`. `GatewayForwardingTests` has `[OneTimeSetUp]` and `[OneTimeTearDown]`.

## J12. Explain at least one actual unit test from each microservice

**PassengerService — `AccountServiceTests`:**

```csharp
[Test]
public async Task Register_WithValidData_CreatesPassengerWithHashedPassword()
{
    _repo.Setup(r => r.GetByEmail("rohan@example.com"))
         .ReturnsAsync((Passenger?)null);
    _repo.Setup(r => r.Add(It.IsAny<Passenger>()))
         .Callback<Passenger>(p => { p.UserId = 2; saved = p; })
         .Returns(Task.CompletedTask);

    var result = await _service.Register(new SignUpRequest
    {
        FullName = "  Rohan Mehta  ",
        Email = "  rohan@example.com  ",
        Password = "Rohan@1234"
    });

    Assert.That(result.Role, Is.EqualTo("Passenger"));
    Assert.That(security.VerifyPassword("Rohan@1234",
        saved.PasswordHash, saved.PasswordSalt), Is.True);
}
```

**What it proves:** The name/email are trimmed, the role is forced to Passenger, and a verifiable password hash and salt are saved.

**TrainManagementService — `TrainServiceTests`:**

```csharp
[Test]
public async Task AddTrain_WithDuplicateTrainNo_Returns409()
{
    _repo.Setup(r => r.TrainNoExists("12127", 0)).ReturnsAsync(true);

    ExpectApiError(409, () => _service.AddTrain(MakeTrainDto()));
    _repo.Verify(r => r.Add(It.IsAny<Train>()), Times.Never);
}
```

**What it proves:** A duplicate train number is rejected before saving.

**ReservationService — `ReservationBookingTests`:**

```csharp
[Test]
public async Task BookTicket_WithValidData_ReturnsPendingBooking()
{
    SetupSuccessfulBookingClients();
    var result = await Service.BookTicket(MakeBookRequest(), 2);

    Assert.That(result.Amount, Is.EqualTo(828.00m));
    Assert.That(result.Status, Is.EqualTo(BookingStatuses.PendingPayment));
    Assert.That(result.Seats, Is.EqualTo(new[] { "S1", "S2" }));

    Train.Verify(c => c.ReduceSeats(It.IsAny<SeatRequestModel>(),
        PassengerToken), Times.Once);
    Payment.Verify(c => c.Initiate(10, 828.00m,
        PassengerToken), Times.Once);
}
```

**What it proves:** Booking calculates the fare, reduces seats, assigns S1/S2, starts payment and returns `PendingPayment`.

**PaymentService — `PaymentServiceTests`:**

```csharp
[Test]
public async Task Initiate_ForAnotherPassenger_Returns404BeforeDuplicateCheck()
{
    _repo.Setup(r => r.GetByBookingId(10)).ReturnsAsync(MakePayment());
    _reservation.Setup(c => c.GetBookingOwner(10, It.IsAny<string?>()))
        .ReturnsAsync(new BookingOwnerResult
        {
            BookingId = 10,
            UserId = 3
        });

    ExpectError(404, () => _service.Initiate(
        new InitiateRequest { BookingId = 10, Amount = 828m }));

    _repo.Verify(r => r.GetByBookingId(It.IsAny<int>()), Times.Never);
}
```

**What it proves:** Ownership is checked before the duplicate-payment check, so another user cannot probe payment existence.

**ApiGateway — `GatewayForwardingTests`:**

```csharp
[Test]
public async Task Gateway_ForwardsAuthorizationHeaderUnchanged()
{
    using var request = new HttpRequestMessage(
        HttpMethod.Get, "/gateway/train/5");
    request.Headers.TryAddWithoutValidation(
        "Authorization", "Bearer test-token");

    using var response = await _gateway.SendAsync(request);
    var echo = await response.Content
        .ReadFromJsonAsync<Echo>(WebJson);

    Assert.That(echo!.Authorization,
        Is.EqualTo("Bearer test-token"));
}
```

**What it proves:** YARP forwards the JWT header unchanged. The test uses a real test gateway and a small test destination, not a real train database.

## J13. Explain one positive and one negative test case

**Answer:** A positive test checks the expected successful path. For example, `Register_WithValidData_CreatesPassengerWithHashedPassword` expects a saved Passenger with role `Passenger`. A negative test checks an invalid path. For example, `Register_WithExistingEmail_ReturnsBadRequest` sets the repository to return an existing user and expects an `ApiException` with status 400; it also verifies that `Add` was never called.

**In my project:** Positive and negative cases exist for registration, login, train add/update, booking, payment, cancellation and gateway forwarding.

## J14. How are dependencies mocked in my tests?

**Answer:** Tests create Moq objects for interfaces and inject them into the service constructor. Common patterns are:

```csharp
var repo = new Mock<IPassengerRepo>();
repo.Setup(r => r.GetByEmail("user@example.com"))
    .ReturnsAsync((Passenger?)null);
repo.Setup(r => r.Add(It.IsAny<Passenger>()))
    .Returns(Task.CompletedTask);

var service = new AccountService(repo.Object, securityHelper);
```

**In my project:** `MockBehavior.Strict` is used where unexpected calls should fail; `MockBehavior.Loose` is used where only some methods matter. `Verify` checks calls and call counts.

## J15. Difference between Unit Testing and Integration Testing

| Point | Unit Testing | Integration Testing |
|---|---|---|
| Scope | One class or method | Multiple layers/components together |
| Dependencies | Mocked or faked | Real database, HTTP, queue or files |
| Speed | Fast | Slower |
| Failure focus | Logic error | Wiring, configuration, SQL, network |
| Project example | Service tests with Moq | Gateway test with WebApplicationFactory and a test destination |

**Answer:** Unit tests prove the business logic in isolation. Integration tests prove that components work together. The gateway test is integration-style, but it still uses a small test destination rather than the full four-service system. The project does not contain a full end-to-end test with all four real databases.

## J16. What is Swagger?

**Answer:** Swagger is a set of tools around the OpenAPI specification. In ASP.NET Core, Swashbuckle generates an OpenAPI JSON document and a Swagger UI page. The UI lists endpoints, request/response models and status codes, and lets you send test requests. It is documentation plus a manual testing tool.

**In my project:** Each of the four services exposes Swagger UI. The gateway does not expose Swagger.

## J17. Why do we use Swagger?

**Answer:** It gives a live, accurate API catalogue without a separate document. Developers can inspect DTOs and send requests directly. It supports JWT authorization for protected endpoints. It also helps the external architect see the actual routes and models during the demonstration.

**In my project:** Swagger is the main demonstration interface. It shows the controller routes, DTO schemas and the Authorize button.

## J18. How is Swagger configured in my project?

**Answer:** Each service calls `AddEndpointsApiExplorer()` and `AddSwaggerGen()`, defines a `Bearer` security scheme, and calls `UseSwagger()` and `UseSwaggerUI()` in the pipeline. The security scheme uses `SecuritySchemeType.Http`, scheme `bearer`, and format `JWT`. The title identifies the service.

**Important code:**

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1",
        new OpenApiInfo { Title = "Reservation Service", Version = "v1" });

    var scheme = new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header
    };

    options.AddSecurityDefinition("Bearer", scheme);
    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        { scheme, Array.Empty<string>() }
    });
});
```

**Code location:** The four service `Program.cs` files.

## J19. How is Swagger configured for multiple microservices?

**Answer:** Each service has its own Swagger document and UI at its own port: `5001/swagger`, `5002/swagger`, `5003/swagger`, `5004/swagger`. There is no combined Swagger in the gateway, so the gateway routes are documented separately in the LLD and in this guide. The services share the same JWT scheme so a token from PassengerService can be pasted into the other Swagger pages.

**In my project:** This separation matches Database-per-Service and service ownership. A combined gateway Swagger could be added later with a separate aggregation tool, but it is not implemented.

## J20. How do we test protected APIs using JWT in Swagger?

**Answer:** 

1. Call `POST /api/account/login` in PassengerService Swagger.
2. Copy only the `token` value from the response.
3. Open the target service’s Swagger page.
4. Click **Authorize**.
5. Paste the token into the Bearer field and authorize.
6. Execute the protected endpoint.

**In my project:** Paste the token without adding `Bearer` manually; the HTTP bearer scheme adds it. Use the Passenger token for booking, “my tickets” and cancellation. Use the Admin token for train and fare write operations.

## J21. Difference between NUnit Testing and Swagger Testing

| Point | NUnit | Swagger |
|---|---|---|
| Type | Automated test code | Manual API UI |
| Dependencies | Usually mocked | Real running service and database |
| Assertions | Code assertions | Human inspection of response |
| Repeatability | High | Depends on data and environment |
| Purpose | Prove logic and prevent regressions | Explore and demonstrate APIs |

**Answer:** NUnit is not a replacement for Swagger, and Swagger is not a replacement for automated tests. NUnit checks behavior; Swagger demonstrates the running system.

## J22. How do we execute NUnit test cases?

**Answer:** From the repository root, run:

```bash
dotnet test
```

or target the test project:

```bash
dotnet test Railway.Tests/Railway.Tests.csproj
```

You can also use Visual Studio Test Explorer, filter by fixture or test name, and run or debug individual tests. The verified result in this workspace is **46 passed, 0 failed**.

## J23. Explain the actual test project structure

**Answer:** There is one test project, `Railway.Tests`, which references the four services and the gateway. It contains:

- `AccountServiceTests` — registration, login, Admin role.
- `AdminSeederTests` — Admin creation and missing configuration.
- `TrainServiceTests` — train, station, class, fare, search and delete rules.
- `TrainControllerTests` — Admin-only controller protection.
- `ReservationBookingTests` — booking success and failure.
- `ReservationCancelAndReadTests` — cancel and read behavior.
- `ReservationCallbackAuthTests` — callback authentication.
- `ReservationPaymentCallbackTests` — success/failure callback state.
- `ReservationPaymentClientTests` — payment client behavior.
- `PaymentServiceTests` — initiate, confirm, read, refund, ownership.
- `GatewayForwardingTests` — header forwarding and internal-path blocking.
- `GatewayRouteConfigTests` — route configuration.
- `ReservationTestBase` and `TestConfig` — shared test helpers, not fixtures.

**In my project:** The tests use mocks for unit tests and `WebApplicationFactory` for the gateway integration-style tests. They do not require the four real databases to be running.

---
---

# Section K — SQL Questions (Microsoft SQL Server)

> **Architecture rule:** Tables in different service databases must not be joined in normal application queries. `PassengerDB`, `TrainDB`, `ReservationDB` and `PaymentDB` are separate. The application gets cross-service data through APIs. A one-off reporting query in SSMS is a separate discussion and is not part of the application.

The railway queries below use the actual table and column names from this project.

## K1. Difference between WHERE and HAVING

**Answer:** `WHERE` filters rows before grouping. `HAVING` filters groups after `GROUP BY`, and it can use aggregate functions such as `COUNT(*)`. If you need to filter individual rows, use `WHERE`; if you need to filter a grouped result, use `HAVING`. Using an aggregate in `WHERE` is not valid.

**Railway example:** `WHERE Status = 'Confirmed'` filters bookings before grouping; `HAVING COUNT(*) > 2` keeps only groups with more than two bookings.

## K2. What is GROUP BY?

**Answer:** `GROUP BY` puts rows with the same key into one group. You can then calculate aggregates for each group, such as `COUNT`, `SUM`, `AVG`, `MIN` and `MAX`. Every selected column that is not an aggregate must normally appear in the `GROUP BY`. It is commonly used for “count per passenger”, “count per train” or “total per status”.

## K3. What is a CTE?

**Answer:** A CTE (Common Table Expression) is a named temporary result set defined with `WITH` before the main query. It makes a complex query easier to read and can be referenced more than once in the same statement. It exists only for that statement. It is not automatically stored as a physical table.

**Railway example:**

```sql
WITH ConfirmedByTrain AS
(
    SELECT TrainId, COUNT(*) AS BookingCount
    FROM dbo.Booking
    WHERE Status = 'Confirmed'
    GROUP BY TrainId
)
SELECT TrainId, BookingCount
FROM ConfirmedByTrain
WHERE BookingCount > 1
ORDER BY BookingCount DESC;
```

## K4. What is a Temporary Table?

**Answer:** A temporary table is a real table in `tempdb` whose name starts with `#` for a session-level table. It can have indexes and can be used across multiple statements in the same session. It is dropped automatically when the session ends, or explicitly with `DROP TABLE`. It is useful for staging intermediate results in a larger procedure.

**Railway example:**

```sql
SELECT TrainId, COUNT(*) AS BookingCount
INTO #ConfirmedByTrain
FROM dbo.Booking
WHERE Status = 'Confirmed'
GROUP BY TrainId;

SELECT TrainId, BookingCount
FROM #ConfirmedByTrain
WHERE BookingCount > 1;

DROP TABLE #ConfirmedByTrain;
```

## K5. Difference between CTE and Temporary Tables

| Point | CTE | Temporary Table |
|---|---|---|
| Scope | One statement | Session/procedure until dropped |
| Storage | Logical result; not a physical table by default | Physical table in `tempdb` |
| Reuse | Can be referenced within that statement | Can be used by later statements |
| Indexes | Cannot add indexes in the usual way | Can add indexes |
| Best for | Readability and one-query structuring | Multi-step processing and reuse |
| Cleanup | Automatic at statement end | Automatic at session end, or `DROP TABLE` |

## K6. Washer name and booking count for the last seven days — original question

**Answer:** The original question uses a car-wash style schema. Assuming `Washer(WasherId, WasherName)` and `Booking(BookingId, WasherId, BookingDate)`, the query is:

```sql
SELECT
    w.WasherName,
    COUNT(b.BookingId) AS BookingCount
FROM dbo.Washer AS w
LEFT JOIN dbo.Booking AS b
    ON b.WasherId = w.WasherId
   AND b.BookingDate >= DATEADD(DAY, -6, CAST(GETDATE() AS DATE))
   AND b.BookingDate <  DATEADD(DAY,  1, CAST(GETDATE() AS DATE))
GROUP BY w.WasherName
ORDER BY BookingCount DESC, w.WasherName;
```

**Explanation:** The date condition is in the `ON` clause so washers with zero bookings still appear with `0`. `COUNT(b.BookingId)` ignores the `NULL` rows produced by `LEFT JOIN`. If you want only washers who had bookings, use `INNER JOIN` and put the date filter in `WHERE`. The last seven days are today plus the previous six days.

## K7. Equivalent query for the Railway Reservation System

**Answer:** The railway project does not have “washers.” The closest equivalent is a booking count per passenger account for the last seven days. The booking date is **not stored as a column**; the only timestamp is inside the PNR (`PNR` + `yyMMddHHmmssfff`). Therefore the date is derived from the PNR:

```sql
SELECT
    b.UserId,
    COUNT(*) AS BookingCount
FROM dbo.Booking AS b
WHERE TRY_CONVERT(date, '20' + SUBSTRING(b.PNR, 4, 6), 112)
      >= DATEADD(DAY, -6, CAST(GETDATE() AS DATE))
  AND TRY_CONVERT(date, '20' + SUBSTRING(b.PNR, 4, 6), 112)
      <  DATEADD(DAY,  1, CAST(GETDATE() AS DATE))
GROUP BY b.UserId
ORDER BY BookingCount DESC, b.UserId;
```

**Explanation:** `SUBSTRING(b.PNR, 4, 6)` takes `yyMMdd` after the `PNR` prefix. Prefixing `20` gives `yyyyMMdd`, and style `112` converts it to a date. This is a workaround, not a proper booking timestamp. In a production design, add a `CreatedAt` column instead of parsing the PNR. The account name is in `PassengerDB`, not in `ReservationDB`, so the application must not join it directly; the service would call PassengerService or use a reporting store.

## K8. Count bookings for each passenger

**Answer:** The reliable identity is `UserId` in `ReservationDB`:

```sql
SELECT
    UserId,
    COUNT(*) AS BookingCount
FROM dbo.Booking
GROUP BY UserId
ORDER BY BookingCount DESC, UserId;
```

If you only need the traveller names stored with bookings, you can group `BookingPassenger` by name, but names are not unique and are a snapshot from the booking:

```sql
SELECT
    PassengerName,
    COUNT(DISTINCT BookingId) AS BookingCount
FROM dbo.BookingPassenger
GROUP BY PassengerName
ORDER BY BookingCount DESC, PassengerName;
```

**Explanation:** `UserId` is the correct account-level key. `PassengerName` can repeat and is not a user identifier. A query that joins `PassengerDB.dbo.Passenger` to `ReservationDB.dbo.Booking` is a cross-database reporting query, not an application query, and it violates the Database-per-Service rule if used in normal service code.

## K9. Display bookings made in the last seven days

**Answer:** Because there is no `CreatedAt` column, use the PNR date:

```sql
SELECT
    BookingId,
    PNR,
    UserId,
    TrainId,
    Class,
    JourneyDate,
    FromStation,
    ToStation,
    Amount,
    Status
FROM dbo.Booking
WHERE TRY_CONVERT(date, '20' + SUBSTRING(PNR, 4, 6), 112)
      >= DATEADD(DAY, -6, CAST(GETDATE() AS DATE))
  AND TRY_CONVERT(date, '20' + SUBSTRING(PNR, 4, 6), 112)
      <  DATEADD(DAY,  1, CAST(GETDATE() AS DATE))
ORDER BY TRY_CONVERT(date, '20' + SUBSTRING(PNR, 4, 6), 112) DESC,
         BookingId DESC;
```

**Explanation:** This lists bookings whose PNR timestamp falls in the last seven calendar days. It is only a proxy for creation time. If the PNR format changes, the query must change. Add a `CreatedAt` column for a real audit trail.

## K10. Find passengers having more than two bookings

**Answer:**

```sql
SELECT
    UserId,
    COUNT(*) AS BookingCount
FROM dbo.Booking
GROUP BY UserId
HAVING COUNT(*) > 2
ORDER BY BookingCount DESC, UserId;
```

**Explanation:** `GROUP BY UserId` creates one group per account. `HAVING COUNT(*) > 2` filters after grouping. This uses only `ReservationDB`; passenger names are not in that database.

## K11. Query using INNER JOIN

**Answer:** A booking and its passengers are in the same database, so this join is valid:

```sql
SELECT
    b.BookingId,
    b.PNR,
    b.Status,
    bp.PassengerName,
    bp.Age,
    bp.SeatNo
FROM dbo.Booking AS b
INNER JOIN dbo.BookingPassenger AS bp
    ON bp.BookingId = b.BookingId
WHERE b.Status = 'Confirmed'
ORDER BY b.BookingId, bp.SeatNo;
```

**Explanation:** `INNER JOIN` returns only bookings that have at least one matching passenger row. The real schema has a foreign key from `BookingPassenger.BookingId` to `Booking.BookingId`, so this is an intra-database join.

## K12. Query using LEFT JOIN

**Answer:**

```sql
SELECT
    b.BookingId,
    b.PNR,
    b.Status,
    bp.PassengerName,
    bp.SeatNo
FROM dbo.Booking AS b
LEFT JOIN dbo.BookingPassenger AS bp
    ON bp.BookingId = b.BookingId
ORDER BY b.BookingId, bp.SeatNo;
```

**Explanation:** `LEFT JOIN` returns every booking, even a booking with no passenger rows. For a booking with no passengers, `PassengerName` and `SeatNo` are `NULL`. To find only those unusual bookings:

```sql
SELECT b.BookingId, b.PNR
FROM dbo.Booking AS b
LEFT JOIN dbo.BookingPassenger AS bp
    ON bp.BookingId = b.BookingId
WHERE bp.BookingPassengerId IS NULL;
```

## K13. Query to find confirmed bookings

**Answer:**

```sql
SELECT
    BookingId,
    PNR,
    UserId,
    TrainId,
    Class,
    JourneyDate,
    FromStation,
    ToStation,
    Amount,
    Status
FROM dbo.Booking
WHERE Status = 'Confirmed'
ORDER BY JourneyDate, BookingId;
```

**Explanation:** The status values are strings defined by `BookingStatuses`: `PendingPayment`, `Confirmed`, `PaymentFailed` and `Cancelled`. `Confirmed` means payment succeeded and the booking is active. Use single quotes in SQL because this is a string, not an identifier.

## K14. How to execute and validate SQL queries in SQL Server Management Studio

**Answer:** 

1. Connect to the SQL Server instance in SSMS.
2. Select the correct database in the database dropdown, or use a three-part name such as `ReservationDB.dbo.Booking`.
3. Open **New Query** and paste one statement.
4. Press **F5** or **Execute**.
5. Check the **Results** grid and the **Messages** tab.
6. For a data-changing query, first run a `SELECT` with the same `WHERE`, then use `BEGIN TRANSACTION`, run the change, check the affected rows, and `ROLLBACK` or `COMMIT`.
7. Use **Include Actual Execution Plan** for performance investigation.
8. Never run `UPDATE` or `DELETE` without a `WHERE` clause unless you truly intend to affect every row.

**In my project:** Use the `ReservationDB` database for booking queries and `PassengerDB` for passenger queries. Do not use a cross-database join in application code. For a one-off report, a DBA can use a reporting query or a separate reporting database, but that is outside the service architecture.

---
---

# Section L — Practical Coding Questions

> These are beginner-friendly answers. The car, washer and flight examples are illustrative, because those domains are not part of this project. The railway examples use the actual project structure. No code in this section was added to the project.

## L1. Frequency count of characters in a string

**Answer:**

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        string text = "railway";
        var counts = new Dictionary<char, int>();

        foreach (char c in text)
        {
            if (counts.TryGetValue(c, out int count))
                counts[c] = count + 1;
            else
                counts[c] = 1;
        }

        foreach (var pair in counts)
            Console.WriteLine($"{pair.Key}: {pair.Value}");
    }
}
```

**Explanation:** The dictionary stores each character and its count. `TryGetValue` avoids an exception when the character is new. The output order is not guaranteed for a `Dictionary`; sort the keys if order matters.

## L2. Frequency count of elements in an array

**Answer:**

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        int[] numbers = { 1, 2, 2, 3, 3, 3 };
        var counts = new Dictionary<int, int>();

        foreach (int number in numbers)
        {
            counts[number] = counts.GetValueOrDefault(number) + 1;
        }

        foreach (var pair in counts)
            Console.WriteLine($"{pair.Key} appears {pair.Value} time(s)");
    }
}
```

**Explanation:** `GetValueOrDefault` returns `0` for a missing key, so the first occurrence becomes `1`. The same approach works for strings or any type that can be a dictionary key.

## L3. Check whether a string is a palindrome

**Answer:**

```csharp
using System;
using System.Linq;

class Program
{
    static void Main()
    {
        Console.Write("Enter a word: ");
        string text = Console.ReadLine() ?? string.Empty;

        string reversed = new string(text.Reverse().ToArray());
        bool isPalindrome = text.Equals(
            reversed, StringComparison.OrdinalIgnoreCase);

        Console.WriteLine(isPalindrome
            ? "Palindrome"
            : "Not a palindrome");
    }
}
```

**Explanation:** `Reverse()` reverses the characters, and `new string(...)` creates the reversed string. The comparison ignores upper/lower case. This simple version does not remove spaces or punctuation; a stricter version would clean the input first.

## L4. Method Overloading

**Answer:**

```csharp
class Calculator
{
    public int Add(int a, int b) => a + b;

    public double Add(double a, double b) => a + b;

    public string Add(string a, string b) => a + b;
}

class Program
{
    static void Main()
    {
        var calculator = new Calculator();
        Console.WriteLine(calculator.Add(2, 3));         // 5
        Console.WriteLine(calculator.Add(2.5, 3.5));     // 6
        Console.WriteLine(calculator.Add("Rail", "way")); // Railway
    }
}
```

**Explanation:** The compiler chooses the overload from the argument types. Return type alone cannot distinguish overloads. In the project, business methods are not overloaded; this is a standalone C# exercise.

## L5. Method Overriding

**Answer:**

```csharp
class Shape
{
    public virtual double Area() => 0;
}

class Circle : Shape
{
    public double Radius { get; set; }

    public Circle(double radius) => Radius = radius;

    public override double Area() =>
        Math.PI * Radius * Radius;
}

class Program
{
    static void Main()
    {
        Shape shape = new Circle(2);
        Console.WriteLine(shape.Area()); // runtime uses Circle.Area
    }
}
```

**Explanation:** `Area` is `virtual` in the base class and `override` in `Circle`. The variable type is `Shape`, but the runtime object is `Circle`, so the derived method runs. The project uses overriding in every DbContext: `protected override void OnModelCreating(...)`.

## L6. Async/await output prediction

**Answer:**

```csharp
Console.WriteLine("Start");
await DoWorkAsync();
Console.WriteLine("End");

static async Task DoWorkAsync()
{
    Console.WriteLine("Work-1");
    await Task.Delay(50);
    Console.WriteLine("Work-2");
}
```

**Output:**

```text
Start
Work-1
Work-2
End
```

**Explanation:** `DoWorkAsync` runs synchronously until the first `await` and prints `Work-1`. It returns an incomplete task, so `Main` awaits. After the delay, `Work-2` prints and the task completes; then `End` prints. See I10 and I11 for more practice.

## L7. Find customers who own a Toyota car

**Answer:** Original question, with simple classes:

```csharp
public class Car
{
    public string Brand { get; set; } = "";
    public string Model { get; set; } = "";
}

public class Customer
{
    public string Name { get; set; } = "";
    public List<Car> Cars { get; set; } = new();
}

var owners = customers
    .Where(customer => customer.Cars.Any(car => car.Brand == "Toyota"))
    .Select(customer => customer.Name)
    .ToList();
```

**Explanation:** `Any` checks whether at least one car has the Toyota brand. `Where` keeps the customer, and `Select` returns only the name. If you need the matching cars too, project both the customer and the matching cars.

## L8. Equivalent LINQ question using railway entities

**Answer:** A good equivalent is “find trains that stop at a given station.” It uses a parent entity with a child collection, just like “customers who own a Toyota.”

```csharp
var trainsViaPune = await _db.Trains
    .Where(t => t.Stations.Any(s => s.StationName == "Pune"))
    .Select(t => new
    {
        t.TrainId,
        t.TrainNo,
        t.Name
    })
    .ToListAsync();
```

**Explanation:** `t.Stations.Any(...)` is the child condition. `Select` projects only the needed fields, so the full entity graph is not returned. This is a read-only query and does not modify the project.

## L9. Find a train using its TrainId

**Answer:** This is implemented in the project. The controller delegates to the service:

```csharp
[HttpGet("{id:int}")]
public async Task<IActionResult> GetTrain(int id)
{
    return Ok(await _service.GetTrain(id));
}
```

The service returns a 404 when the train does not exist:

```csharp
public async Task<TrainDto> GetTrain(int id)
{
    var train = await _repo.GetTrain(id)
        ?? throw new ApiException(404, "Train not found.");

    return MapTrain(train);
}
```

The repository uses eager loading:

```csharp
return await _db.Trains
    .Include(t => t.Stations)
    .Include(t => t.Classes)
    .FirstOrDefaultAsync(t => t.TrainId == id);
```

**Explanation:** `FirstOrDefaultAsync` returns `null` when no row matches. The service turns `null` into a business 404. The response is a DTO, not the EF entity.

**Code location:** `TrainManagementService/Controllers/TrainsController.cs` → `GetTrain`; `Services/TrainService.cs` → `GetTrain`; `Repositories/TrainRepo.cs` → `GetTrain`.

## L10. Filter confirmed bookings using LINQ

**Answer:**

```csharp
var confirmedBookings = await _db.Bookings
    .Where(b => b.Status == BookingStatuses.Confirmed)
    .OrderBy(b => b.JourneyDate)
    .ThenBy(b => b.BookingId)
    .ToListAsync();
```

**Explanation:** `Where` filters by the status constant. `OrderBy`/`ThenBy` sort the result. If the API needs passenger details, add `.Include(b => b.BookingPassengers)` or project a DTO. The project uses status constants from `BookingStatuses`, not raw strings, to avoid typos.

## L11. REST API to delete a car whose model is Toyota

**Answer:** Original question, illustrative code:

```csharp
[HttpDelete("model/{model}")]
public async Task<IActionResult> DeleteByModel(string model)
{
    var car = await _service.GetFirstByModel(model);
    if (car == null)
        return NotFound();

    await _service.Delete(car);
    return NoContent();
}
```

**Explanation:** The route identifies the model. The service finds the first matching car, returns 404 if none exists, deletes it, and returns 204. If several cars can have the same model, “delete one” needs a clearer key such as `carId`; deleting by model is ambiguous and risky.

## L12. REST API to delete all cars whose brand is Toyota

**Answer:** Original question, illustrative code:

```csharp
[HttpDelete("brand/{brand}")]
public async Task<IActionResult> DeleteByBrand(string brand)
{
    var deleted = await _service.DeleteAllByBrand(brand);
    return Ok(new { deleted });
}
```

A possible EF Core repository implementation is:

```csharp
public Task<int> DeleteAllByBrand(string brand)
{
    return _db.Cars
        .Where(c => c.Brand == brand)
        .ExecuteDeleteAsync();
}
```

**Explanation:** `ExecuteDeleteAsync` performs a bulk delete in the database. A bulk delete is destructive: require an Admin role, confirm the filter, and consider returning the count. This is not code from the Railway project.

## L13. Equivalent DELETE API using the railway project

**Answer:** The project already has an Admin-only delete by ID:

```csharp
[HttpDelete("{id:int}")]
[Authorize(Roles = "Admin")]
public async Task<IActionResult> DeleteTrain(int id)
{
    await _service.DeleteTrain(id);
    return NoContent();
}
```

The service checks bookings first:

```csharp
var hasBookings = await _reservationClient
    .HasBookingsForTrain(id, authorization);

if (hasBookings)
    throw new ApiException(409,
        "Train has bookings and cannot be deleted.");

await _repo.Delete(train);
```

**Explanation:** This is the existing safe equivalent of “delete a car by ID.” There is **no** `DELETE /api/trains/number/{trainNo}` and **no** bulk delete by name or number in the project. Do not add them during the evaluation. If asked how to design one, explain that it would need an Admin role, an exact match, a booking check, a confirmation step and a 409 response when bookings exist.

**Code location:** `TrainManagementService/Controllers/TrainsController.cs` → `DeleteTrain`; `Services/TrainService.cs` → `DeleteTrain`.

## L14. Controller, Service and Repository to get a flight using FlightId

**Answer:** Original question, illustrative code:

```csharp
// Controller
[HttpGet("{id:int}")]
public async Task<IActionResult> GetFlight(int id)
{
    var flight = await _service.GetFlight(id);
    return Ok(flight);
}

// Service
public async Task<FlightDto> GetFlight(int id)
{
    var flight = await _repo.GetFlight(id)
        ?? throw new ApiException(404, "Flight not found.");

    return MapFlight(flight);
}

// Repository
public Task<Flight?> GetFlight(int id)
{
    return _db.Flights
        .FirstOrDefaultAsync(f => f.FlightId == id);
}
```

**Explanation:** The controller handles HTTP, the service handles the not-found rule and mapping, and the repository performs the EF query. Returning `Ok(flight)` produces 200 with the DTO. A missing flight becomes a 404 through the project’s exception middleware.

## L15. Equivalent Controller, Service and Repository to get a train using TrainId

**Answer:** This is the actual project structure, already shown in L9:

- Controller: `[HttpGet("{id:int}")]` → `Ok(await _service.GetTrain(id))`.
- Service: `_repo.GetTrain(id)`, throw `ApiException(404)` when null, otherwise `MapTrain`.
- Repository: `Include` stations and classes, then `FirstOrDefaultAsync(t => t.TrainId == id)`.
- Model binding: `{id:int}` binds the route value to `int id`.
- Response: `TrainDto`, not the EF `Train` entity.

**Code location:** `TrainManagementService/Controllers/TrainsController.cs`, `Services/TrainService.cs`, `Repositories/TrainRepo.cs`.

## L16. Explain IActionResult in these controller methods

**Answer:** `IActionResult` lets the action return different HTTP results through one return type. `Ok(dto)` returns 200 with JSON; `NotFound()` returns 404; `NoContent()` returns 204; `StatusCode(201, dto)` returns 201. The action returns a result object, and ASP.NET Core executes it to write the response. This keeps HTTP status decisions in the controller and business decisions in the service.

**In my project:** `GetTrain` returns `Ok(...)`. `BookTicket` returns `StatusCode(201, result)`. `DeleteTrain` returns `NoContent()`. Exceptions thrown by the service are converted by the global middleware instead of being returned as `IActionResult`.

---
---

# Final Section A — Most Important Questions (Top 25)

These are the questions most likely to repeat, based on the evaluation list and the project’s main design decisions.

| # | Question | Short answer to speak | Section |
|---|---|---|---|
| 1 | Introduce your project | A four-service railway reservation system with a YARP gateway, four SQL databases, JWT security, EF Core, NUnit and Swagger. | A1 |
| 2 | Explain the architecture | Client → YARP → four services → four databases; services call each other over HTTP; only Reservation sends email. | A2 |
| 3 | Explain the end-to-end booking flow | Login, search, quote, seat check, book, pending payment, confirm, callback, confirmed ticket, optional cancel. | A4 |
| 4 | Explain each service | Passenger handles identity; Train handles trains/fares/seats; Reservation handles bookings; Payment handles payments. | A5 |
| 5 | What is the LLD, and how does it differ from code? | LLD is the detailed design; code is the final truth. The main differences are extra internal endpoints, service key, 46 tests instead of 18, and evolved method names. | A6, D |
| 6 | Monolith vs microservices, and why microservices? | Separate services and databases give independent change and clear ownership; the cost is network complexity and no distributed transaction. | A8, A9 |
| 7 | What is Database-per-Service and how is it implemented? | Each service owns its DB; four connection strings, four DbContexts, no cross-database foreign keys. | A10, A11 |
| 8 | Explain the layered architecture | Controller → Service → Repository → DbContext → SQL Server; DTOs at the boundary; Gateway only routes. | A12 |
| 9 | Which design patterns are actually used? | API Gateway, Layered, Repository, DI, DTO, Typed Client, Middleware, Options, compensation; no CQRS/MediatR/broker. | A13 |
| 10 | What is Dependency Injection and why use it? | Give dependencies through constructors instead of `new`; easier testing and lifetime management. | D1, D2 |
| 11 | Explain DI lifetimes and actual usage | Transient for typed clients; Scoped for DbContext/repositories/services; Singleton for `IHttpContextAccessor` and framework services. | D7–D10 |
| 12 | Why is DbContext scoped? | One per request, tracks changes, not thread-safe, disposed at request end. | D11 |
| 13 | What are the three parts of JWT and what claims are stored? | Header, payload, signature; claims `UserId`, `Email`, `Role` plus `iss`, `aud`, `exp`. | E6, E7 |
| 14 | Explain JWT generation and validation | PassengerService signs on login; every service validates signature, issuer, audience and lifetime; role claim drives authorization. | E12–E16 |
| 15 | How does the gateway handle JWT? | YARP forwards the `Authorization` header unchanged; it does not validate; the downstream service validates. | E18 |
| 16 | Difference between 401 and 403 | 401 = not authenticated; 403 = authenticated but wrong role. Ownership failures use 404. | E29 |
| 17 | Are refresh tokens implemented? | No. Only a 120-minute access token; no refresh, rotation or revocation. | E24–E28 |
| 18 | Explain middleware and its order | Exception → Swagger → authentication → authorization → controllers; wrong order breaks identity or exception handling. | C3–C6, C18 |
| 19 | Explain global exception handling | `ExceptionMiddleware` catches `ApiException` and unexpected errors, maps status, returns consistent JSON, logs 500s. | C7–C11 |
| 20 | Synchronous vs asynchronous communication | Project uses synchronous HTTP request/response. `async/await` is non-blocking C#, but not asynchronous messaging. No broker. | B3–B6, B17 |
| 21 | How do services communicate? | Typed `HttpClient` classes call direct service URLs, forward JWT, check status, deserialize and map errors; internal paths are not in the gateway. | B2, B8, B16 |
| 22 | What is YARP and how does routing work? | .NET reverse proxy; path match + transform + cluster destination; six routes; `/gateway/train/5` → `/api/trains/5` on 5002. | B11–B15 |
| 23 | Difference between Entity and DTO, and why not expose entities? | Entity is a database row; DTO is the API contract. DTOs prevent over-posting, secret leakage and schema coupling. | F12–F17 |
| 24 | How are seats, fare and overbooking handled? | Fare = segment distance × base fare × multiplier × passengers. Seats use conditional SQL update and 409; seat labels use a process lock. Not a distributed lock. | G13–G15 |
| 25 | How are EF Core, migrations, seeding, tests and Swagger used? | Four DbContexts, migrations at startup, AdminSeeder only, 46 NUnit tests with Moq, Swagger on each service. | H9–H13, J1–J10, J16–J20 |

---

# Final Section B — Project Code Navigation Cheat Sheet

Use this table when the external architect says “open the code and explain it.”

| Concept | Microservice | Folder / file | Important method or configuration | Purpose |
|---|---|---|---|---|
| JWT creation | PassengerService | `Helpers/SecurityHelper.cs` | `CreateToken`, `HashPassword`, `VerifyPassword` | Hash passwords, verify login, sign JWT |
| JWT validation | All four services | `Program.cs` | `AddJwtBearer`, `UseAuthentication`, `UseAuthorization` | Validate token and build user identity |
| JWT-protected endpoints | Train, Reservation, Payment | `Controllers/*.cs` | `[Authorize]`, `[Authorize(Roles = "...")]` | Role-based access |
| Dependency Injection | All services | `Program.cs` | `AddScoped`, `AddDbContext`, `AddHttpClient`, `AddHttpContextAccessor` | Register interfaces and lifetimes |
| Constructor injection | All services | Service and controller constructors | For example `TicketService(...)` | Receive dependencies |
| Global exception handling | All four services | `Helpers/ExceptionMiddleware.cs` | `Invoke`, `UseMiddleware<ExceptionMiddleware>` | Consistent error responses |
| DTOs | All services | `DTOs/*.cs` | `SignUpRequest`, `BookRequest`, `TrainDto`, `InitiateRequest` | Request/response contracts |
| Validation — passenger | PassengerService | `Services/AccountService.cs` | `Register`, `Login`; `SecurityHelper` | Required fields, email, password, duplicate |
| Validation — train/fare/seat | TrainManagementService | `Services/TrainService.cs` | `AddTrain`, `ValidateStationSchedule`, `AddFare`, `ReduceSeats` | Train schedule, fare and seat rules |
| Validation — booking | ReservationService | `Services/TicketService.cs` | `ValidateBookRequest`, `BookTicket`, `CancelTicket` | Journey, passenger, seat and status rules |
| Validation — payment | PaymentService | `Services/PaymentService.cs` | `Initiate`, `Confirm`, `Refund`, `EnsureOwnership` | Amount, state, ownership |
| Database connectivity | All services | `appsettings.json`; `Data/*DbContext.cs` | `ConnectionStrings`, `AddDbContext`, `UseSqlServer` | Connect to each database |
| EF Core model configuration | All services | `Data/*DbContext.cs` | `OnModelCreating`, `DbSet<T>` | Tables, keys, indexes, relationships, constraints |
| Migrations | All services | `Migrations/`; `Program.cs` | `Database.Migrate()`; `*DbContextFactory` | Create/update schema |
| Data seeding | PassengerService | `Helpers/AdminSeeder.cs`; `Program.cs` | `SeedAdmin` | Create one Admin idempotently |
| Inter-service — Reservation → Train | ReservationService | `Clients/TrainClient.cs` | `GetTrain`, `GetQuote`, `ReduceSeats`, `RestoreSeats` | Train data, fare and seats |
| Inter-service — Reservation → Payment | ReservationService | `Clients/PaymentClient.cs` | `Initiate`, `Refund` | Start payment and refund |
| Inter-service — Payment → Reservation | PaymentService | `Clients/ReservationClient.cs` | `GetBookingOwner`, `SendPaymentUpdate` | Ownership and payment callback |
| Inter-service — Train → Reservation | TrainManagementService | `Clients/ReservationClient.cs` | `HasBookingsForTrain` | Prevent deleting a train with bookings |
| Internal endpoint protection | ReservationService | `Controllers/InternalController.cs`; `TicketsController.cs` | `[Authorize]`, `X-Service-Key` check | Hide internal paths and protect callback |
| YARP configuration | ApiGateway | `Program.cs`; `appsettings.json` | `AddReverseProxy().LoadFromConfig`, `MapReverseProxy`, `Routes`, `Clusters` | Single public entry point |
| Swagger | Services (not gateway) | `Program.cs` | `AddSwaggerGen`, `AddSecurityDefinition("Bearer")`, `UseSwagger`, `UseSwaggerUI` | API catalogue and manual testing |
| NUnit / Moq | Railway.Tests | `Railway.Tests/*.cs` | `[TestFixture]`, `[Test]`, `[SetUp]`, `[TestCase]`, `Mock<T>`, `Verify` | Automated tests with mocks |
| Email | ReservationService | `Helpers/EmailSender.cs`; `Services/TicketService.cs` | `SendEmailAsync`, `SendEmailSafeAsync` | Best-effort SMTP email |
| Booking flow | ReservationService | `Services/TicketService.cs`; `Controllers/TicketsController.cs` | `BookTicket`, `GetTicket`, `GetMyTickets`, `CancelTicket` | Booking, reading and cancellation |
| Payment flow | PaymentService | `Services/PaymentService.cs`; `Controllers/PaymentsController.cs` | `Initiate`, `Confirm`, `GetPayment`, `Refund` | Payment lifecycle |
| Train deletion guard | TrainManagementService | `Services/TrainService.cs`; `Clients/ReservationClient.cs` | `DeleteTrain`, `HasBookingsForTrain` | Fail safe when bookings exist |
| Gateway route table | ApiGateway | `appsettings.json` | Six routes and four clusters | Map public paths to services |
| Test-only configuration | Railway.Tests | `TestConfig.cs`; `ReservationTestBase.cs` | `Create`, `CreateTokenValidationParameters` | Build test JWT settings and shared mocks |

**Fast lookup by symptom:**

- Login 401 → `AdminSeeder`, `Admin:Password`, `AccountService.Login`.
- Other services reject a valid token → compare `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience` in all services.
- Booking 409 → `TrainService.ReduceSeats`, `TryReduceSeats`.
- Payment callback 401 → `TicketsController.HasValidServiceKey`, `InternalAuth:ServiceKey` in both Reservation and Payment.
- Train delete 409 → `ReservationClient.HasBookingsForTrain`; any booking row, including a cancelled one, blocks deletion.
- Swagger does not show the lock icon → check `AddSecurityDefinition` and the `[Authorize]` attributes.

---
---

# Final Section C — Project Demonstration Flow

## Before starting

1. Start SQL Server Express.
2. Configure the Admin password locally, for example with user-secrets or an environment variable. Do not print it during the evaluation.
3. Make sure the internal service key is the same in ReservationService and PaymentService.
4. Start the services in this order: PassengerService (5001), TrainManagementService (5002), ReservationService (5003), PaymentService (5004), ApiGateway (5000).
5. Open these Swagger pages:

- `http://localhost:5001/swagger`
- `http://localhost:5002/swagger`
- `http://localhost:5003/swagger`
- `http://localhost:5004/swagger`

**Dataset used:** train `12951`, “Demo Rajdhani”, Mumbai CSMT → Pune, 192 km, runs `Mon,Wed,Fri,Sat`; stations Mumbai CSMT 0 km, Lonavala 128 km, Pune 192 km; classes 2A capacity 10 and 3A capacity 60; 2A fare base 1.5 and multiplier 2.0; journey date `2026-12-05` (Saturday). If your evaluation is after that date, choose the next Saturday and keep `runDays` including `Sat`.

## Step 1 — Admin login (PassengerService, 5001)

**Endpoint:** `POST /api/account/login`

```json
{
  "email": "admin@railway.com",
  "password": "<your configured Admin password>"
}
```

**Expected:** 200 with `message`, `token`, `userId` and `role = "Admin"`. Copy the token. In `5002` Swagger, click **Authorize**, paste the token, and authorize.

**Say:** “The Admin row was seeded at startup; login verifies the stored PBKDF2 hash and returns a JWT with the Admin role.”

## Step 2 — Create a train (TrainManagementService, 5002, Admin token)

**Endpoint:** `POST /api/trains`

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
    {
      "stationName": "Mumbai CSMT",
      "stopNumber": 1,
      "distanceFromSource": 0,
      "arrivalTime": "06:00:00",
      "departureTime": "06:00:00"
    },
    {
      "stationName": "Lonavala",
      "stopNumber": 2,
      "distanceFromSource": 128,
      "arrivalTime": "08:00:00",
      "departureTime": "08:05:00"
    },
    {
      "stationName": "Pune",
      "stopNumber": 3,
      "distanceFromSource": 192,
      "arrivalTime": "10:00:00",
      "departureTime": "10:00:00"
    }
  ],
  "classes": [
    { "classCode": "2A", "seatCapacity": 10 },
    { "classCode": "3A", "seatCapacity": 60 }
  ]
}
```

**Expected:** 201 with `{ "message": "Train added", "trainId": 1 }`. Copy `trainId`; do not assume it is 1 if the database already has data.

**Say:** “The train, three stations and two classes are saved together. Stop 1 must be the source, distances must increase with stop number, and TrainNo is unique.”

## Step 3 — Add the 2A fare (5002, Admin token)

**Endpoint:** `POST /api/fares`

```json
{
  "trainId": 1,
  "class": "2A",
  "baseFare": 1.5,
  "classMultiplier": 2.0
}
```

**Expected:** 201 with `{ "message": "Fare added", "fareId": 1 }`.

**Say:** “Fare is per kilometre times the class multiplier; the quote multiplies by the segment distance.”

## Step 4 — Register a passenger (PassengerService, 5001)

**Endpoint:** `POST /api/account/register`

```json
{
  "fullName": "Demo Passenger",
  "email": "demo.passenger@example.com",
  "password": "Demo@12345"
}
```

**Expected:** 201 with `{ "message": "Registration successful", "userId": 2, "role": "Passenger" }`.

**Say:** “The role is forced to Passenger; the password is hashed with a salt and PBKDF2, never stored as plain text.”

## Step 5 — Passenger login (5001)

**Endpoint:** `POST /api/account/login`

```json
{
  "email": "demo.passenger@example.com",
  "password": "Demo@12345"
}
```

**Expected:** 200 with a JWT and `role = "Passenger"`. Copy the token. Authorize this token on `5002`, `5003` and `5004` Swagger pages.

**Say:** “The same token works in the other services because they share the issuer, audience and signing key.”

## Step 6 — Search trains (5002, no token needed)

**Endpoint:** `GET /api/trains/search?from=Mumbai%20CSMT&to=Pune&date=2026-12-05`

**Expected:** 200 with the train and seat availability, for example:

```json
{
  "trains": [
    {
      "trainId": 1,
      "trainNo": "12951",
      "name": "Demo Rajdhani",
      "source": "Mumbai CSMT",
      "destination": "Pune",
      "seats": [
        { "class": "2A", "seatsAvailable": 10 },
        { "class": "3A", "seatsAvailable": 60 }
      ]
    }
  ]
}
```

**Say:** “Search checks the run day and station order. If no Availability row exists yet, it returns the class capacity; the row is created when seats are first checked or reduced.”

## Step 7 — Fare quote (5002, Passenger token)

**Endpoint:** `POST /api/fares/quote`

```json
{
  "trainId": 1,
  "class": "2A",
  "fromStation": "Mumbai CSMT",
  "toStation": "Pune"
}
```

**Expected:** 200 with `distance = 192` and `farePerPassenger = 576.00`.

**Say:** “192 km × 1.5 × 2.0 = 576.00 per passenger. The calculation uses the distance difference between the two stations.”

## Step 8 — Check seats (5002, no token needed)

**Endpoint:** `POST /api/seats/check`

```json
{
  "trainId": 1,
  "class": "2A",
  "journeyDate": "2026-12-05",
  "seatCount": 2
}
```

**Expected:** 200 with `totalSeats = 10` and `seatsAvailable = 10`. The check creates the Availability row but does not reduce it.

## Step 9 — Book two passengers (ReservationService, 5003, Passenger token)

**Endpoint:** `POST /api/tickets/book`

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

**Expected:** 201 with a PNR, `amount = 1152.00`, `status = "PendingPayment"`, a `paymentId`, and seats such as `["S1","S2"]`.

**Say:** “ReservationService quoted 576, reduced two seats, assigned the lowest free seat numbers, saved the booking as PendingPayment, created a pending payment, and sent email best-effort. If payment initiation fails, it marks the booking PaymentFailed and restores seats.”

Copy the `pnr` and `paymentId` from the response. Do not assume numeric IDs.

## Step 10 — Check and confirm payment (PaymentService, 5004, Passenger token)

**Endpoint:** `GET /api/payments/{paymentId}`

**Expected:** 200 with `status = "Pending"`.

**Endpoint:** `POST /api/payments/confirm`

```json
{
  "paymentId": 1,
  "isSuccess": true,
  "transactionRef": "TXN20261205001"
}
```

Replace `paymentId` with the value returned by the booking. **Expected:** 200 with `status = "Success"` and `bookingStatus = "Confirmed"`.

**Say:** “PaymentService saves the payment, then calls the internal Reservation callback with the passenger JWT and X-Service-Key. ReservationService marks the booking Confirmed and sends a best-effort email.”

## Step 11 — Verify and cancel (5003, Passenger token)

**Verify:**

- `GET /api/tickets/{pnr}` — public PNR read; returns the confirmed ticket.
- `GET /api/tickets/mine` — Passenger token; returns the user’s bookings.
- `GET /api/payments/{paymentId}` — Payment token; returns `Success`.

**Cancel:** `POST /api/tickets/cancel`

```json
{
  "pnr": "<the PNR from the booking>"
}
```

**Expected:** 200 with `{ "message": "Ticket cancelled and payment refunded", "pnr": "...", "status": "Cancelled" }`.

**Verify:** `GET /api/payments/{paymentId}` returns `Refunded`; `POST /api/seats/check` for 2A on `2026-12-05` returns `seatsAvailable = 10`.

**Say:** “For a Confirmed booking, cancellation refunds first, then restores seats, then marks Cancelled. PendingPayment restores seats without refund. PaymentFailed is already restored, so it only changes status.”

## Step 12 — Negative checks (optional, strong demonstration)

| Check | Where | Expected |
|---|---|---|
| Call booking with Authorize cleared | 5003 | 401 Unauthorized |
| Call booking with the Admin token | 5003 | 403 Forbidden |
| Call `POST /api/trains` with the Passenger token | 5002 | 403 Forbidden |
| Register the same email again | 5001 | 400, “Email is already registered.” |
| Delete a train that has any booking | 5002 | 409 Conflict |
| Call a protected endpoint with an expired/invalid token | Any service | 401 Unauthorized |

**Important:** `HasBookingsForTrain` checks any booking row, including a cancelled one. Therefore the demo train remains non-deletable after a cancellation. Use a separate new train with no bookings to demonstrate a successful 204 delete.

## Gateway equivalents (optional)

Swagger uses the service ports directly. Through the gateway on 5000, the paths are:

| Direct service path | Gateway path |
|---|---|
| `POST /api/account/login` | `POST /gateway/passenger/login` |
| `POST /api/account/register` | `POST /gateway/passenger/register` |
| `GET /api/trains/search` | `GET /gateway/train/search` |
| `POST /api/fares/quote` | `POST /gateway/fare/quote` |
| `POST /api/seats/check` | `POST /gateway/seats/check` |
| `POST /api/tickets/book` | `POST /gateway/reservation/book` |
| `POST /api/payments/confirm` | `POST /gateway/payment/confirm` |

The gateway forwards the same JSON body and `Authorization` header. It does not validate the JWT itself.

---

# Final Section D — Implementation Verification

## D1. Concepts from the question list that are not implemented

Be direct about these. Do not claim them as features.

| Area | Not implemented | What to say instead |
|---|---|---|
| Validation library | FluentValidation | “Validation is manual in the services; FluentValidation is a concept I can explain but it is not used.” |
| Phone validation | No phone field or phone rule | “The model has no phone number, so phone validation is not applicable.” |
| Token lifecycle | Refresh tokens, rotation, revocation/blacklist | “Only a 120-minute access token exists; the user logs in again after expiry.” |
| JWT protection | Encrypted JWT (JWE) | “Tokens are signed with HS256, not encrypted.” |
| Roles | Role enum or ASP.NET Identity role tables | “Roles are strings in `Passenger.Role` and JWT claims.” |
| CORS | `AddCors` / `UseCors` | “No CORS policy is configured; Swagger is same-origin. A separate frontend would need it.” |
| HTTP methods | PATCH | “Updates use PUT with a full DTO; there is no PATCH.” |
| Messaging | RabbitMQ/Kafka/event bus/outbox | “All service calls are synchronous HTTP; there is no broker.” |
| Consistency | Distributed transaction/Saga framework | “The code uses compensation: restore seats, mark PaymentFailed.” |
| Concurrency | Distributed lock / multi-instance seat assignment | “Seat count uses a conditional SQL UPDATE; seat labels use a process lock only.” |
| Booking idempotency | Duplicate-booking prevention | “A user can book the same journey twice. Duplicate payment per booking is prevented.” |
| Payments | Real payment gateway; server-side amount verification | “Payment is simulated. The amount is caller-supplied and is not compared with the booking amount.” |
| Email | Guaranteed delivery, retry queue, delivery verification | “Email is best-effort through SMTP; failures are logged and do not fail the booking.” |
| PNR privacy | Authenticated PNR read | “PNR lookup is public in this POC; this is a documented limitation.” |
| Booking timestamp | `CreatedAt`/`BookingDate` column | “No booking timestamp is stored; SQL examples derive the date from the PNR as a workaround.” |
| Train schedule | Arrival/departure time ordering validation | “Distance, stop order and source are validated; full time-order validation is not implemented.” |
| Refund consistency | Direct refund updating booking/seats | “Cancellation orchestrates refund and seat restore. The direct refund endpoint only changes the payment.” |
| UI | Angular frontend | “Only Swagger UI is included; no frontend source is in the repository.” |
| API platform | HTTPS enforcement, rate limiting, API versioning, health checks, pagination | “The POC is HTTP-only, unpaginated and has no gateway rate limiting or health endpoints.” |
| Observability | Centralized logging, metrics, tracing | “There is standard ASP.NET logging, but no OpenTelemetry or centralized stack.” |
| Data access | Direct ADO.NET, lazy loading | “EF Core only; eager `Include`/projection, no lazy-loading proxies.” |
| Tests | Full end-to-end test with four real databases | “Unit tests use Moq; the gateway test is integration-style but not full-system.” |
| Discovery | Service discovery | “Service addresses are fixed in configuration under `ServiceUrls`.” |
| Deployment | Docker/Kubernetes | “The project runs as local .NET processes.” |

## D2. Differences between the LLD and the actual code

| Topic | LLD | Actual code | What to say |
|---|---|---|---|
| Test cases | TC-01 to TC-18 planned | **46 NUnit cases in 12 fixtures**, 46 passing | “The implementation covers more cases than the LLD plan.” |
| Cancellation | One path: refund, restore, cancel | Branches by status: Confirmed refunds + restores; PendingPayment restores; PaymentFailed only cancels | “The implementation is safer than the simplified LLD diagram.” |
| Admin seeding | Add `SeedAdmin()` in Program | `AdminSeeder` service with scope, guards for missing config and existing email | “The code separates seeding into a service with extra safeguards.” |
| Internal endpoints | Not in the API catalogue | `/internal/trains/{id}/bookings/exists` and `/internal/bookings/{id}/owner` | “These were added for the deletion guard and payment ownership.” |
| Payment callback | Authenticated | Requires `[Authorize]` **and** `X-Service-Key` | “This is a security hardening after the LLD.” |
| Payment amount | Greater than zero | Greater than zero but caller-supplied; not compared with booking amount | “This is a known limitation.” |
| Class diagram | `SearchTrains`, `StartPayment`, `SendEmail`, `AssignSeats(count)` | `Search`, `Initiate`, `SendEmailAsync`, `AssignSeats(count, takenSeats)` | “Method names evolved; behaviour is equivalent or safer.” |
| Class diagram calls | Reservation → Train/Payment | Actual also has Payment → Reservation callback and Train → Reservation delete check | “The extra directions support security and safe deletion.” |
| Program seeding | “Call SeedAdmin in Program.cs” | `AdminSeeder` resolved from a scope and invoked after migration | “Better separation and testability.” |
| Table naming | LLD uses table names | Actual tables are singular (`Passenger`, `Train`, `Booking`, `Payment`); DbSets are plural | “This is only a naming difference.” |
| Update train | One admin update flow | `UpdateTrain` updates train fields; stations and classes have separate endpoints | “The LLD sequence simplifies the separate API calls.” |
| Entry point | Gateway is the single public entry point | Gateway is the public entry point, but service Swagger ports remain reachable on localhost for demonstration | “In production, bind services privately; for the POC, Swagger ports are open locally.” |
| Frontend | Angular or Swagger UI | Swagger UI only | “No Angular source is included.” |

### D2b. Supporting documents that do not match the repository

| Document | Claim | Actual repository | What to say |
|---|---|---|---|
| `IMPLEMENTATION_PROGRESS.md` | “All 338 tests pass” | **46 tests in 12 files**, 46 pass | “That is a stale count from an earlier/larger test plan; the current suite is 46 cases.” |
| `IMPLEMENTATION_PROGRESS.md` | Lists old test file names (`ReservationControllerTests`, `EmailSenderTests`, `PaymentDbContextTests`, etc.) | Current files are `ReservationBookingTests`, `ReservationCallbackAuthTests`, `ReservationCancelAndReadTests`, `ReservationPaymentCallbackTests`, `ReservationPaymentClientTests`, `TrainControllerTests`, etc. | “Some planned test files were consolidated or renamed; the current files are the source of truth.” |
| `ReservationService.http` | Calls `POST /api/tickets/payment-update` without `X-Service-Key` | The controller requires `[Authorize]` **and** a matching `X-Service-Key` | “The `.http` sample was written before the service-key hardening and would not pass the current check.” |

## D3. Honest one-line answers for difficult questions

- **“Is overbooking fully prevented?”** “Seat count is protected by a conditional SQL update, but seat-number assignment is only process-local; it is not a distributed concurrency solution.”
- **“Are duplicate bookings prevented?”** “No. Duplicate payment per booking and duplicate seats inside one booking are prevented, but the same user can book the same journey twice.”
- **“Is the payment real?”** “No. It is a simulated payment record; the amount is supplied by the caller and not verified against the booking.”
- **“Can a token be revoked?”** “No. There is no refresh token, blacklist or revocation; a token is valid until it expires.”
- **“Is PNR access secure?”** “No. PNR lookup is public in this POC; ownership checks protect cancellation and payment, not PNR read.”
- **“Is there a distributed transaction?”** “No. The project uses compensation and status transitions, not a distributed transaction or Saga framework.”
- **“Is the gateway doing authentication?”** “No. It forwards the JWT; each downstream service validates it.”
- **“Is CORS configured?”** “No. Swagger is same-origin; a separate browser frontend would require CORS.”

---

**Final note:** The strongest answers in the viva are the ones tied to the files and methods above. If you are unsure, say what the code actually does, and clearly separate “implemented” from “concept” and “future scope.” That is more credible than claiming a feature that is not in the repository.


