# 07 - ApiGateway

**Port:** 5000  
**Project:** `ApiGateway/ApiGateway.csproj`  
**Technology:** YARP 2.3.0 (`Yarp.ReverseProxy`)  
**Responsibility:** one public HTTP entry point that forwards requests to the four
services.

The gateway contains no business logic, no database, no authentication and no
controllers. It is a configuration-driven reverse proxy.

## 1. Files

| File | Purpose |
|---|---|
| `Program.cs` | Registers YARP, maps `/` and the proxy, starts the app |
| `appsettings.json` | Routes, clusters, destinations, logging |
| `appsettings.Development.json` | Logging overrides only |
| `ApiGateway.csproj` | `net10.0`, YARP 2.3.0, Swashbuckle 6.6.2 |
| `Properties/launchSettings.json` | Port 5000, Development, no browser launch |
| `ApiGatewayTestEntryPoint.cs` | Marker class used by the test project to find the assembly |

There are no `bin`/`obj` contents in this inventory.

## 2. Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.MapGet("/", () => "Railway Reservation API Gateway");
app.MapReverseProxy();

app.Run();
```

Three things happen:

1. `AddReverseProxy` registers YARP services.
2. `LoadFromConfig` binds the `ReverseProxy` section to routes and clusters.
3. `MapReverseProxy` adds the proxy endpoint.

Why configuration instead of code: routes and ports can change without changing
logic. The file is the single place to review the public surface.

`ApiGatewayTestEntryPoint` is a public empty class. It gives the test project a
stable type from the gateway assembly, so integration tests can start the app
with `WebApplicationFactory` without exposing internals.

`Swashbuckle` is referenced in the project but no Swagger middleware is
registered. The gateway has no API description; each service exposes its own
Swagger UI on its direct port. This is an unused package, not a feature.

## 3. Routes

`appsettings.json:3-58`:

| Route | Public path | Rewritten path | Cluster | Target |
|---|---|---|---|---|
| passenger | `/gateway/passenger/{**catch-all}` | `/api/account/{**catch-all}` | passenger | `http://localhost:5001/` |
| train | `/gateway/train/{**catch-all}` | `/api/trains/{**catch-all}` | train | `http://localhost:5002/` |
| fare | `/gateway/fare/{**catch-all}` | `/api/fares/{**catch-all}` | train | `http://localhost:5002/` |
| seats | `/gateway/seats/{**catch-all}` | `/api/seats/{**catch-all}` | train | `http://localhost:5002/` |
| reservation | `/gateway/reservation/{**catch-all}` | `/api/tickets/{**catch-all}` | reservation | `http://localhost:5003/` |
| payment | `/gateway/payment/{**catch-all}` | `/api/payments/{**catch-all}` | payment | `http://localhost:5004/` |

Six routes, four clusters. The train service is reached by three routes because
its controllers are split by resource (`trains`, `fares`, `seats`).

### 3.1 Path rewrite examples

| Client calls | Service receives |
|---|---|
| `POST /gateway/passenger/login` | `POST http://localhost:5001/api/account/login` |
| `GET /gateway/train/1` | `GET http://localhost:5002/api/trains/1` |
| `POST /gateway/fare/quote` | `POST http://localhost:5002/api/fares/quote` |
| `POST /gateway/seats/reduce` | `POST http://localhost:5002/api/seats/reduce` |
| `POST /gateway/reservation/book` | `POST http://localhost:5003/api/tickets/book` |
| `POST /gateway/payment/initiate` | `POST http://localhost:5004/api/payments/initiate` |

The `{**catch-all}` segment captures the rest of the path, including slashes.
`PathPattern` replaces the matched prefix with the service's real path. Without
the transform, the service would receive `/gateway/...` and return 404.

Why `PathPattern` instead of a simple prefix strip: it is one declarative line,
it keeps the route and target naming aligned, and it documents the mapping in
the same place as the match rule.

### 3.2 Why `/gateway/<service>/...`

The prefix prevents collisions between services and makes the external surface
self-describing. It also makes it obvious that service ports are an internal
detail. A production API might instead own the routes at the edge
(`/api/account`, `/api/trains`) and use host-based routing.

## 4. Clusters

`appsettings.json:59-80`:

| Cluster | Destination | Address |
|---|---|---|
| passenger | passenger | `http://localhost:5001/` |
| train | train | `http://localhost:5002/` |
| reservation | reservation | `http://localhost:5003/` |
| payment | payment | `http://localhost:5004/` |

Each cluster has exactly one destination. There is no load balancing decision,
no health check and no service discovery. Localhost and fixed ports are
PoC-appropriate and match `launchSettings.json`.

The trailing slash on `Address` and the leading slash in `PathPattern` combine
into a valid absolute URL.

## 5. Request forwarding behavior

YARP forwards the method, path after the transform, query string, body and
headers. The tests prove the most important security-related behavior:

`Gateway_ForwardsAuthorizationHeaderUnchanged` (`GatewayForwardingTests`)
sends a request through the gateway and verifies the downstream service receives
the same `Authorization` header.

This is why every service validates the JWT itself. The gateway does not decode
it, does not reject a missing token, and does not add a role. It is a transport,
not a security boundary.

What the gateway does not do:

- No JWT validation or `[Authorize]`.
- No CORS policy.
- No rate limiting or throttling.
- No retries or circuit breaker.
- No request/response body transformation.
- No custom error body or exception middleware.
- No health checks.
- No HTTPS in `launchSettings.json` (HTTP only).
- No telemetry beyond ASP.NET Core logging.

Some of these are deliberate PoC omissions; some would be required for
production. None of them is implemented and none should be claimed as working.

## 6. Internal endpoints are not exposed

`InternalController` in ReservationService is under `/internal/...`
(`ReservationService/Controllers/InternalController.cs:11`). No route in
`appsettings.json` starts with `/internal`. Therefore:

- `GET http://localhost:5000/internal/bookings/10/owner` → no route → 404.
- `GET http://localhost:5000/gateway/reservation/../internal/...` is not one of
  the paths asserted by the suite; path-normalization edge cases were not tested,
  so this guide does not claim a specific result for it.
- `GET http://localhost:5003/internal/bookings/10/owner` still works directly on
  the service port, with a valid JWT.

The test `InternalEndpoints_AreNotExposedThroughTheGateway` checks the public
paths that were tried in the suite. The gateway is not the only security
control: the service ports must not be reachable from untrusted networks.

PaymentService's ownership client also calls this internal path directly on
port 5003, not through the gateway (`PaymentService/Clients/ReservationClient.cs:41-43`).

## 7. Direct ports vs gateway

| Access | Result |
|---|---|
| `http://localhost:5000/gateway/...` | Works for the six mapped routes |
| `http://localhost:5001/api/account/...` | Works directly; bypasses the gateway |
| `http://localhost:5002/api/...` | Works directly |
| `http://localhost:5003/api/...` | Works directly |
| `http://localhost:5004/api/...` | Works directly |
| `http://localhost:5000/swagger` | 404; the gateway has no Swagger UI |
| `http://localhost:5002/swagger` | TrainManagementService Swagger UI |

Direct access is necessary for local development and Swagger demos, but it means
the gateway is not an enforced choke point. In production the service ports
should be private.

## 8. Failure behavior

- If a downstream service is not running, YARP cannot connect and returns a
  proxy error response. The gateway has no custom handling; the exact status
  and body are not asserted in the test suite.
- There is no timeout configured at the gateway. The individual services set
  10-second timeouts on their own outgoing HTTP clients; that is separate.
- A slow downstream can hold the proxied request open. There is no circuit
  breaker.
- The gateway is a single process on a single port: it is a single point of
  failure.
- Configuration is loaded at startup. The YARP configuration provider supports
  reload, but the PoC does not test or rely on live route changes.

## 9. Why YARP

| Option | Trade-off |
|---|---|
| YARP | Native .NET library, configuration-driven, no extra runtime, easy to test |
| Ocelot | Older .NET gateway, more configuration ceremony, extra dependency |
| Nginx / Envoy | Mature edge features, but a separate runtime and config language |
| No gateway | Fewer hops, but clients must know four ports and internal paths |

YARP keeps the project on one runtime and one build, which matters for a student
PoC. It is also a library, so it can be tested with `WebApplicationFactory`.

## 10. Security model

- Authentication is decentralized: each service validates the shared JWT.
- Authorization is decentralized: roles are checked in the service controllers.
- The gateway forwards the `Authorization` header unchanged, proven by a test.
- Internal paths are excluded from routing, but direct service ports are open
  locally.
- The gateway does not hide service topology beyond the path names; the ports
  are visible in the repository.
- No TLS termination, CORS, rate limiting or WAF.

## 11. Viva questions (25)

**Q1. What is the gateway's single responsibility?**
Route external HTTP requests to the correct service and rewrite the path. It has
no business logic, database, or auth.

**Q2. Why use a gateway at all?**
One public base URL, stable paths, and clients do not need to know service ports.
It also centralizes cross-cutting edge concerns if they are added later.

**Q3. Why YARP and not Nginx?**
YARP is a .NET library: no extra runtime, configured in the same
`appsettings.json`, testable in-process with the same test stack. Nginx would add
an external dependency and a second configuration language.

**Q4. How does YARP know where to send a request?**
The `Routes` section matches a path, names a `ClusterId`, and optionally applies
a transform. The `Clusters` section maps that id to one or more destination
addresses.

**Q5. What does `{**catch-all}` do?**
It captures the remainder of the path, including slashes, so nested paths such as
`/gateway/train/1/stations` are forwarded.

**Q6. Why rewrite `/gateway/...` to `/api/...`?**
The services own their `/api/...` routes. The gateway prefix is external and
would otherwise reach the service unchanged and return 404.

**Q7. Walk through `POST /gateway/reservation/book`.**
The reservation route matches, the catch-all is `book`, `PathPattern` rewrites
it to `/api/tickets/book`, and YARP forwards the method, body and headers to
`http://localhost:5003/`.

**Q8. Does the gateway check the JWT?**
No. It forwards the `Authorization` header unchanged, and each service validates
the token. The test `Gateway_ForwardsAuthorizationHeaderUnchanged` proves the
forwarding, not validation.

**Q9. Why is decentralized authentication acceptable here?**
Each service has the same issuer, audience, signing key and claim rules, so it
can validate independently. A central check would be an optimization, not a
correctness requirement, and it would not remove the need for service-level
authorization.

**Q10. Where are roles enforced?**
In controllers such as `[Authorize(Roles = "Passenger")]` /
`[Authorize(Roles = "Admin")]`, not at the edge. The gateway does not interpret
claims.

**Q11. How are internal endpoints protected from the public?**
No route matches `/internal/*`, so the gateway cannot forward them. The services
still require a JWT when called directly.

**Q12. Is that enough security?**
No. The service ports are reachable locally, and most internal endpoints only
require a JWT, not a service key. The gateway is a routing boundary, not a
network boundary.

**Q13. What happens if ReservationService is down?**
YARP cannot establish the connection and returns a proxy error. The gateway has
no retry or circuit breaker, so the client sees the failure. Exact status/body
were not asserted in the tests.

**Q14. Why are there six routes but four clusters?**
The train service exposes three resource groups (`trains`, `fares`, `seats`),
so three public prefixes map to the same cluster.

**Q15. Why not one route per service with a wildcard?**
A single route per service would still work, but separate routes make each
public path group explicit and keep the mapping readable. They also allow
different transforms or policies per group later.

**Q16. How would you add a new service?**
Add a route with a unique public prefix and transform, add a cluster with its
address, and extend the route-count test. No gateway code change is needed.

**Q17. Why is there no database in the gateway?**
It stores no state. Routes live in configuration; all persistent data belongs to
the services.

**Q18. Is the gateway stateless?**
Yes. It holds no request state between calls; configuration is read into memory
at startup. A restart loses nothing.

**Q19. What is a single point of failure here?**
The one gateway process and port 5000. If it is down, clients cannot use the
gateway even if all services are healthy.

**Q20. Does the gateway load balance?**
No. Each cluster has one destination. Multiple destinations could be added and
YARP would balance across them, but that is not configured or tested.

**Q21. Is there service discovery?**
No. Addresses are hard-coded localhost URLs. A production setup could use
Consul, Kubernetes DNS, or YARP's service discovery integration.

**Q22. Does the gateway enforce HTTPS?**
No. `launchSettings.json` starts HTTP on port 5000. TLS is not configured.

**Q23. Can I use Swagger through the gateway?**
No. The services expose Swagger on their own ports; the gateway exposes only `/`
and the proxy routes. There is no `/swagger` route at the gateway.

**Q24. How is the gateway tested?**
`GatewayRouteConfigTests` loads `ApiGateway/appsettings.json` and asserts exactly
six routes with the expected names. `GatewayForwardingTests` starts the app and
checks authorization forwarding and that internal endpoints are not exposed.

**Q25. What are the biggest production gaps?**
TLS, CORS, rate limiting, timeouts/retries, health checks, load balancing,
centralized logging/tracing, a real network boundary around service ports, and
removing the unused Swagger package from the gateway.
