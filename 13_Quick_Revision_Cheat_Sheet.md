# 13 - Quick Revision Cheat Sheet

Use this the night before the viva and ten minutes before the demo.

## 1. One-minute pitch

Online Railway Reservation System POC. Five ASP.NET Core apps:
API Gateway + four microservices, each with its own SQL Server database.
PassengerService issues JWTs. Admin creates trains, schedules, classes and fares.
A passenger searches, gets a server-side quote, books seats, pays, and cancels.
ReservationService owns bookings and seats; PaymentService owns money state.
The internal payment callback is protected by a service key, and payment
ownership is verified against ReservationService. 46 NUnit tests pass.
```

Passenger 5001 ─┐
Train     5002 ─┼─ YARP Gateway 5000
Reservation5003 ─┤
Payment   5004 ─┘

DBs: PassengerDB, TrainDB, ReservationDB, PaymentDB
```

## 2. Ports and responsibilities

| App | Port | Owns | Key interfaces |
|---|---|---|---|
| ApiGateway | 5000 | Routing only | YARP config |
| PassengerService | 5001 | `Passenger`, JWT, Admin seed | `IAccountService`, `IPassengerRepo` |
| TrainManagementService | 5002 | `Train`, `Station`, `TrainClass`, `Fare`, `Availability` | `ITrainService`, `ITrainRepo` |
| ReservationService | 5003 | `Booking`, `BookingPassenger`, PNR, cancel, callback | `ITicketService`, `IBookingRepo` |
| PaymentService | 5004 | `Payment` | `IPaymentService`, `IPaymentRepo` |

Gateway direct dependencies: none. It forwards `Authorization` unchanged.

## 3. Database tables (9)

| DB | Table | Key rules |
|---|---|---|
| PassengerDB | `Passenger` | unique Email; role set to `Passenger`; hash + salt |
| TrainDB | `Train` | unique TrainNo; distance > 0; source ≠ destination |
| TrainDB | `Station` | unique `(TrainId, StopNumber)`; stop > 0; distance ≥ 0; cascade |
| TrainDB | `TrainClass` | unique `(TrainId, ClassCode)`; capacity > 0; cascade |
| TrainDB | `Fare` | unique `(TrainId, Class)`; base/multiplier > 0; cascade |
| TrainDB | `Availability` | unique `(TrainId, JourneyDate, Class)`; 0 ≤ available ≤ total; cascade |
| ReservationDB | `Booking` | unique PNR; amount > 0; status check; decimal(10,2) |
| ReservationDB | `BookingPassenger` | age 1-120; unique `(BookingId, SeatNo)`; cascade |
| PaymentDB | `Payment` | unique BookingId; amount > 0; status check; ref ≤ 40 |

Note: no foreign keys across databases. Ids are references, and each service is
the authority for its own data.

## 4. API quick reference

### PassengerService
| Method | Path | Access |
|---|---|---|
| POST | `/api/account/register` | public |
| POST | `/api/account/login` | public |

### TrainManagementService
| Method | Path | Access |
|---|---|---|
| GET | `/api/trains` | public |
| GET | `/api/trains/{id:int}` | public |
| GET | `/api/trains/search?from=&to=&date=` | public |
| POST | `/api/trains` | Admin |
| PUT | `/api/trains/{id:int}` | Admin |
| DELETE | `/api/trains/{id:int}` | Admin |
| POST | `/api/trains/{id:int}/stations` | Admin |
| PUT | `/api/trains/{id:int}/stations/{stationId:int}` | Admin |
| POST | `/api/trains/{id:int}/classes` | Admin |
| POST | `/api/fares` | Admin |
| PUT | `/api/fares/{id:int}` | Admin |
| POST | `/api/fares/quote` | JWT |
| POST | `/api/seats/check` | public |
| POST | `/api/seats/reduce` | JWT |
| POST | `/api/seats/restore` | JWT |

### ReservationService
| Method | Path | Access |
|---|---|---|
| POST | `/api/tickets/book` | Passenger |
| GET | `/api/tickets/{pnr}` | public |
| GET | `/api/tickets/mine` | Passenger |
| POST | `/api/tickets/cancel` | Passenger, owner |
| POST | `/api/tickets/payment-update` | JWT + `X-Service-Key` |
| GET | `/internal/trains/{trainId:int}/bookings/exists` | JWT |
| GET | `/internal/bookings/{bookingId:int}/owner` | JWT |

### PaymentService
| Method | Path | Access |
|---|---|---|
| POST | `/api/payments/initiate` | JWT + ownership |
| POST | `/api/payments/confirm` | Passenger + ownership |
| GET | `/api/payments/{id:int}` | JWT + ownership |
| POST | `/api/payments/refund` | JWT + ownership |

### Gateway (port 5000)
`/gateway/passenger/*` → `/api/account/*`  
`/gateway/train/*` → `/api/trains/*`  
`/gateway/fare/*` → `/api/fares/*`  
`/gateway/seats/*` → `/api/seats/*`  
`/gateway/reservation/*` → `/api/tickets/*`  
`/gateway/payment/*` → `/api/payments/*`  
No route for `/internal/*` or the payment callback.

## 5. End-to-end flow

1. Admin logs in → JWT with `Role=Admin`.
2. Admin adds train + stations + classes, then a fare.
3. Passenger registers and logs in → JWT with `Role=Passenger`.
4. Search → TrainService filters RunDays and returns seat availability.
5. Quote → server computes `distance × baseFare × multiplier`.
6. Book → validate → get train → check class/stations/date → quote → **reduce
   seats** → lock → assign seats → save booking → initiate payment.
7. Booking is `PendingPayment`; response has PNR, seats, payment id.
8. Confirm success → Payment saves `Success` → callback to Reservation →
   `Confirmed` + email.
9. Confirm failure → Payment saves `Failed` → callback → `PaymentFailed` +
   seat restore + email.
10. Cancel Confirmed → refund → restore seats → `Cancelled` + email.
11. Cancel PendingPayment → restore seats → `Cancelled`, no refund.
12. Cancel PaymentFailed → `Cancelled` only.

## 6. Status machines

**Booking**
```
PendingPayment → Confirmed        (success callback)
PendingPayment → PaymentFailed    (failure callback / payment init failure)
PendingPayment → Cancelled        (cancel, seats restored)
PaymentFailed  → Cancelled        (cancel, no restore)
Confirmed      → Cancelled        (cancel: refund + restore)
Cancelled      → 409
```

**Payment**
```
Pending → Success → Refunded
Pending → Failed
Refunded → 409
Failed → cannot refund
```

**Seats**
```
available ↓ on book (conditional SQL update)
available ↑ on payment failure, payment-init failure, booking save failure,
            pending cancel, confirmed cancel, payment failure callback
```

## 7. Core business rules

- Register: name/email/password required; name ≤ 100; valid email ≤ 100;
  password ≥ 8 with upper, lower, digit, special; email unique.
- Roles: registration always `Passenger`; Admin only from seeding.
- Booking: 1-6 passengers; name required ≤ 100; age 1-120; date not past;
  stations different and in schedule order; class exists; train runs that day.
- Quote: fare per class must exist; distance from the two stops > 0.
- Seats: 1-6 per request; cannot fall below 0; cannot restore above capacity.
- Payment: booking id > 0; amount > 0; one payment per booking; only Pending can
  be confirmed; only Success can be refunded; ref trimmed ≤ 40.
- Cancel: owner only; not already cancelled.
- Train delete: refused if bookings exist.
- Train write/station/class/fare endpoints: Admin only.

## 8. Security facts

| Control | Implementation |
|---|---|
| Password hash | PBKDF2 HMAC-SHA256, 100k iterations, 16-byte salt, 32-byte hash |
| Password compare | `CryptographicOperations.FixedTimeEquals` |
| JWT | HS256, claims `UserId`, `Email`, `Role`, 120 min |
| Validation | issuer, audience, lifetime, key; `MapInboundClaims=false`; `RoleClaimType="Role"` |
| Gateway | forwards Authorization; does not validate |
| Booking ownership | 404 to other passengers; Admin bypass only in Payment |
| Payment ownership | `GET /internal/bookings/{id}/owner` |
| Callback | JWT + `X-Service-Key`, constant-time compare |
| Service key config | `InternalAuth:ServiceKey`, fail-fast at startup |
| Internal endpoints | JWT only, no service key; not gateway-routed |
| Public data | ticket by PNR; search; seat check |

## 9. HTTP status usage

| Code | Used for |
|---|---|
| 200 | Successful GET/PUT/login/confirm/refund/callback/cancel |
| 201 | Register, book, create train/station/class/fare, initiate payment |
| 400 | Validation, bad state input, bad status string |
| 401 | Missing/invalid JWT, missing service key |
| 403 | Authenticated but wrong role (for example, Admin endpoints, Passenger-only endpoints) |
| 404 | Missing resource, other user's resource (hide existence) |
| 409 | Duplicate, wrong status, no seats, already refunded, train has bookings |
| 500 | Unexpected error, downstream failure, compensation failure |

Error body from services for business errors: `{ "message": "..." }`.
Framework-produced 401/403 and model-binding 400 responses do not use that
middleware shape.

## 10. Key code map

| What | Where |
|---|---|
| Booking workflow | `ReservationService/Services/TicketService.cs:54` |
| Payment compensation | same file, lines 133-157 |
| Cancel logic | same file, lines 194-250 |
| Callback logic | same file, lines 252-315 |
| Seat lock | same file, static field near line 27 |
| Service key check | `ReservationService/Controllers/TicketsController.cs:66` |
| Key startup guard | `ReservationService/Program.cs:37` |
| Payment initiate/confirm/refund | `PaymentService/Services/PaymentService.cs:35,76,140` |
| Ownership check | same file, line 180 |
| Callback client | `PaymentService/Clients/ReservationClient.cs:73` |
| Seat SQL update | `TrainManagementService/Repositories/TrainRepo.cs:100` |
| Fare formula | `TrainManagementService/Services/TrainService.cs:321` |
| Train validation | same file, lines 386-529 |
| JWT + hashing | `PassengerService/Helpers/SecurityHelper.cs` |
| Admin seeding | `PassengerService/Helpers/AdminSeeder.cs` |
| Gateway routes | `ApiGateway/appsettings.json` |
| Global error handler | each service `Helpers/ExceptionMiddleware.cs` |
| DbContexts | each service `Data/*DbContext.cs` |
| Tests | `Railway.Tests/` |

## 11. Numbers to remember

- 5 apps, 4 services, 4 databases, 1 gateway.
- 9 tables.
- 6 gateway routes, 4 clusters.
- 15 train-service endpoints, 7 reservation endpoints, 4 payment endpoints,
  2 passenger endpoints.
- 46 executed tests, 46 passing.
- JWT lifetime 120 minutes.
- PBKDF2 100,000 iterations.
- Booking: 1-6 passengers.
- Age: 1-120.
- HTTP client timeout: 10 seconds.
- LLD fare example: 138 × 1.50 × 2.00 = 414.00.

## 12. Concepts actually used

ASP.NET Core Web API, controllers, DI, middleware pipeline, options/config,
JWT bearer auth, role authorization, EF Core code-first + migrations, check
constraints, unique indexes, cascade delete, `AsNoTracking`,
`ExecuteUpdateAsync`, `IHttpContextAccessor`, typed `HttpClient`, YARP, async/
await, `SemaphoreSlim`, PBKDF2, constant-time compare, DTOs, interfaces,
repository/service layers, global exception middleware, NUnit + Moq.

**Not used:** message broker, Redis, distributed transactions, saga framework,
CQRS, media type versioning, API versioning, GraphQL, gRPC, Kubernetes, Docker,
refresh tokens, OAuth external login, rate limiting, retries/Polly, outbox.

## 13. Common traps

- Don't say the gateway authenticates. It does not.
- Don't say the system uses a distributed transaction. It uses compensation.
- Don't say seats are globally locked. The semaphore is per process.
- Don't say ticket lookup is private. PNR lookup is public.
- Don't say internal endpoints use the service key. Only the callback does.
- Don't say refund updates the booking. Only Reservation cancellation does.
- Don't say there is a real payment gateway. Payment is simulated state.
- Don't say Admin can cancel any ticket. Cancel has no Admin bypass.
- Don't say email is transactional. It is best-effort and failures are logged.
- Don't call the gateway tests live integration with real services. They use an
  in-process echo destination.

## 14. Likely viva questions -> one-line answers

1. Why microservices? Independent ownership and the HLD.
2. Why four DBs? No shared schema, per-service migrations.
3. Why JWT? Stateless auth across services.
4. Who issues JWT? PassengerService only.
5. Why PBKDF2? Slow, salted password hashing with no extra dependency.
6. Why not store plain passwords? Security; breached DB would expose them.
7. Why gateway? Single entry point and path abstraction.
8. Does gateway secure APIs? No, downstream does.
9. Why service key? The callback changes payment state.
10. Why 404 for other users? Do not reveal existence.
11. Why 409? State conflict: duplicate, wrong status, sold out.
12. Why reduce seats first? Never sell unheld inventory.
13. What if payment init fails? PaymentFailed + seats restored.
14. What if callback fails? Payment recorded; 500; reconcile.
15. Why is cancel refund-first? Keep failure on the safer side.
16. Why semaphore? Seat assignment is read-then-write.
17. Is semaphore enough? Only one process; production needs more.
18. How prevent overselling? Conditional SQL update.
19. How prevent duplicate payment? Unique BookingId.
20. How prevent double restore? Status idempotency + status checks.
21. Why async? I/O-bound DB and HTTP calls.
22. Why interfaces? DI, layering, testability.
23. Why scoped? DbContext and request context are per request.
24. Why check constraints? Last data-integrity guard.
25. Why `AsNoTracking`? Read-only query performance.
26. Why decimal? Exact money.
27. Why DateOnly? Journey is a calendar day.
28. Why public search? Passenger browsing does not need identity.
29. Why is PNR public? Simplification; documented limitation.
30. Biggest risk? Cross-service consistency and in-process seat locking.
31. Production-ready? No, POC with documented limits.
32. What next? Outbox, real gateway, seat table, service keys everywhere,
    rate limiting, secret management.

## 15. Top limitations and fixes

| Limitation | Production fix |
|---|---|
| Shared development placeholder JWT key is not rejected at startup | Override everywhere; reject the placeholder; rotate |
| SMTP SSL disabled in local config | Enable TLS in production |
| Callback key is static and shared | Secret store + rotation + mTLS |
| Internal endpoints lack service key | Add service auth |
| PNR lookup public | Owner-only or signed link |
| Direct refund leaves booking Confirmed | Refund only via cancel flow |
| Payment amount is caller-supplied and never compared with the booking amount | Verify or sign the booking amount before charging |
| No distributed transaction | Outbox/saga, retries |
| In-process seat lock | Seat-level rows or distributed lock |
| No payment timeout/cleanup | Scheduled expiry job |
| No rate limiting/lockout | Gateway rate limit + account lockout |
| No refresh/revocation | Refresh tokens + token version |
| No pagination | Add paging to `mine` |
| Booking UserId/TrainId unindexed | Add indexes |
| Search creates availability rows | Pre-create rows or use read-only fallback |

## 16. Demo checklist

- [ ] SQL Express running; four DBs migrated.
- [ ] All apps started in Development.
- [ ] `InternalAuth:ServiceKey` identical in Reservation + Payment.
- [ ] Admin credentials configured; passenger account ready.
- [ ] Swagger open: 5001-5004.
- [ ] Admin: login → add train → add fare → search → quote.
- [ ] Passenger: login → book → PNR read → confirm success → confirmed ticket.
- [ ] Cancel → refunded + cancelled.
- [ ] Second booking → confirm failure → PaymentFailed → cancel.
- [ ] Negative: past date 400; 7 passengers 400; no key 401; gateway internal 404;
      wrong role 403; duplicate confirm 409.
- [ ] Close with 46 tests and the limitations list.

## 17. Final honest sentence

"The project implements the approved HLD and the main end-to-end flows, with a
tested security hardening pass. The remaining gaps are known, documented, and
have clear production fixes."
