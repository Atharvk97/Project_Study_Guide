# 04 - TrainManagementService

**Port:** 5002  
**Database:** `TrainDB`  
**Project:** `TrainManagementService/TrainManagementService.csproj`  
**Responsibility:** trains, routes, classes, fares, per-date seat inventory and
search.

This service owns all "supply" data. It does not know which passenger booked
which seat; it only knows how many seats remain for a train/date/class.

## 1. Folder structure

```text
TrainManagementService/
├── Controllers/
│   ├── TrainsController.cs
│   ├── FareController.cs
│   └── SeatsController.cs
├── Services/TrainService.cs
├── Repositories/TrainRepo.cs
├── Models/Train.cs, Station.cs, TrainClass.cs, Fare.cs, Availability.cs
├── DTOs/TrainDto.cs, StationDto.cs, ClassDto.cs, FareDto.cs,
│        QuoteRequest.cs, SeatRequest.cs, SeatAvailabilityResult.cs,
│        TrainSearchItem.cs
├── Clients/ReservationClient.cs
├── Data/TrainDbContext.cs, TrainDbContextFactory.cs
├── Helpers/ApiException.cs, ExceptionMiddleware.cs
├── Migrations/
├── appsettings.json, appsettings.Development.json
├── Properties/launchSettings.json
└── Program.cs
```

## 2. Startup and dependency injection

- `AddDbContext<TrainDbContext>` with `TrainDB`.
- JWT configuration is identical to PassengerService
  (`Program.cs:36-54`).
- `ITrainRepo` and `ITrainService` are scoped.
- `AddHttpContextAccessor()` is needed by `DeleteTrain` to forward the caller's
  JWT to ReservationService.
- `IReservationClient` is a typed `HttpClient` with
  `ServiceUrls:ReservationService`, a trailing slash and a 10-second timeout
  (`Program.cs:60-66`).
- `ExceptionMiddleware` is registered before authentication.
- Migrations run at startup outside `Testing`.

The typed client is registered with
`AddHttpClient<IReservationClient, ReservationClient>`. This creates a
transient client with a pooled handler, so sockets are reused without sharing a
per-request `HttpClient` instance.

## 3. Endpoints

### 3.1 `TrainsController` (`/api/trains`)

| Method | Path | Auth | Result |
|---|---|---|---|
| GET | `/api/trains` | public | 200 list of train headers |
| GET | `/api/trains/search?from=&to=&date=` | public | 200 `{ trains: [...] }` |
| GET | `/api/trains/{id:int}` | public | 200 train with stations and classes; 404 |
| POST | `/api/trains` | Admin | 201 `{ message, trainId }` |
| PUT | `/api/trains/{id:int}` | Admin | 200 `{ message: "Train updated" }` |
| DELETE | `/api/trains/{id:int}` | Admin | 204; 404; 409 if bookings; 500 if ReservationService is down |
| POST | `/api/trains/{id:int}/stations` | Admin | 201 `{ message, stationId }` |
| PUT | `/api/trains/{id:int}/stations/{stationId:int}` | Admin | 200 `{ message }` |
| POST | `/api/trains/{id:int}/classes` | Admin | 201 `{ message, classId }` |

Gateway paths: `/gateway/train` maps to `/api/trains`; `/gateway/train/search`
maps to `/api/trains/search`.

### 3.2 `FareController` (`/api/fares`)

| Method | Path | Auth | Result |
|---|---|---|---|
| POST | `/api/fares` | Admin | 201 `{ message: "Fare added", fareId }` |
| PUT | `/api/fares/{id:int}` | Admin | 200 `{ message: "Fare updated" }` |
| POST | `/api/fares/quote` | Authenticated | 200 quote |

### 3.3 `SeatsController` (`/api/seats`)

| Method | Path | Auth | Result |
|---|---|---|---|
| POST | `/api/seats/check` | public | 200 availability |
| POST | `/api/seats/reduce` | Authenticated | 200 updated availability; 409 not enough |
| POST | `/api/seats/restore` | Authenticated | 200 updated availability; 409 over total |

Important: reduce and restore require a valid JWT, but **not** an Admin or
Passenger role. They exist for service-to-service use, and ReservationService
forwards the passenger's token. A malicious authenticated passenger could call
them directly and corrupt counts. This is a known authorization limitation of the
PoC; a service-only identity would be the production fix.

## 4. Train creation, step by step

`TrainService.AddTrain` (`TrainService.cs:57-91`):

1. Build the entity. `Required` trims and validates max length:
   `TrainNo` ≤ 10, `Name` ≤ 100, `Source` ≤ 50, `Destination` ≤ 50
   (`TrainService.cs:394-402`).
2. `NormalizeRunDays` splits on commas, trims, validates against
   `Mon`...`Sun`, removes duplicates, and rejoins
   (`TrainService.cs:404-420`). `"mon, WED ,Fri"` becomes `"Mon,Wed,Fri"`.
3. `ValidateTrainDetails`: source and destination must differ
   (case-insensitive); distance must be > 0
   (`TrainService.cs:386-392`).
4. `TrainNoExists` → 409 `"A train with this TrainNo already exists."`.
5. If nested stations are supplied, `ValidateStationSchedule` checks each
   station, duplicate stop numbers, the existence of stop 1, stop 1 equals the
   source, and strictly increasing distance.
6. If nested classes are supplied, `ValidateClasses` normalizes codes, checks
   capacity, and rejects duplicate codes.
7. `_repo.Add(train)` saves once. EF inserts the train and children and fills
   identity values.

Why validate before insert: the service wants a friendly 400/409 instead of a
raw database error. The check constraints and unique indexes remain the final
guard.

What is **not** supported at creation: fares and availability rows. Fares are
added through `/api/fares`; availability is created lazily per journey date.

## 5. Train update and delete

### 5.1 Update

`UpdateTrain` (`TrainService.cs:93-122`):

1. Load the train or 404.
2. Validate and normalize the header fields.
3. Check train number uniqueness excluding the current id.
4. If a station with `StopNumber == 1` already exists, its name must equal the
   new `Source`; otherwise 400.
5. Assign fields, validate, update.

The nested station/class lists in the DTO are **ignored** during update. The LLD
manages them through separate endpoints. This is documented as a limitation in
`IMPLEMENTATION_PROGRESS.md`.

### 5.2 Delete

`DeleteTrain` (`TrainService.cs:124-144`):

1. Load train or 404.
2. Read the caller's `Authorization` header.
3. Call `GET internal/trains/{id}/bookings/exists` on ReservationService.
4. If ReservationService is unavailable → 500
   `"Train deletion could not be verified because ReservationService is unavailable."`
   This is a fail-safe: never delete when history cannot be checked.
5. If any booking exists → 409
   `"Train has bookings and cannot be deleted."`
6. Otherwise delete. EF cascades to stations, classes, fares and availability.

The check counts **all** bookings, including cancelled and failed ones. That is
why the demo says to use a fresh train to show a successful deletion.

Why not query ReservationDB directly: it belongs to another service. The internal
endpoint is the only allowed path.

## 6. Station rules

`ValidateStation` (`TrainService.cs:491-512`) and
`BasicValidateStation` (`TrainService.cs:479-489`):

- Station name is required and ≤ 50 characters.
- Stop number > 0.
- Distance from source ≥ 0.
- If this is the first station for the train, its stop number must be 1.
- Stop number must be unique per train (409).
- If stop number is 1, the name must equal the train source.
- For every other station, lower stop numbers must have strictly smaller
  distances and higher stop numbers must have strictly greater distances.

`AddStation` calls the same validation with the existing stations.
`UpdateStation` passes `exceptStationId` so the row being edited does not
conflict with itself.

Not enforced: duplicate station **names** with different stop numbers. The
booking flow looks up a station by name and takes the first match, so duplicate
names would be ambiguous. Do not add them.

## 7. Class and fare rules

### 7.1 Add class

`AddClass` (`TrainService.cs:182-196`):

- Train must exist (404).
- Code is trimmed and upper-cased.
- `ValidateClass` calls `NormalizeClassCode`, which accepts only
  `1A`, `2A`, `3A`, `SL`, `CC`, `2S`, `GEN`, else 400
  `"Invalid class code: ..."`.
- Capacity must be > 0.
- Duplicate code on the train → 409
  `"This class already exists for the train."`.

### 7.2 Add fare

`AddFare` (`TrainService.cs:269-294`):

- Train must exist (404).
- Class normalized; must exist on the train (404 "Train class not found.").
- `BaseFare > 0` and `ClassMultiplier > 0` (400).
- Duplicate `(TrainId, Class)` → 409
  `"A fare for this train and class already exists."`.

### 7.3 Update fare

`UpdateFare` (`TrainService.cs:296-319`) repeats the validations and excludes the
current fare id from the duplicate check.

There are no delete endpoints for stations, classes or fares. Removing them is a
database operation, which is outside the exposed API.

## 8. Search, step by step

`Search` (`TrainService.cs:198-267`):

1. `from` and `to` are required and must differ (400).
2. Date must be today or later (`DateTime.Today`), else 400.
3. Load all trains with stations and classes.
4. If no train contains the `from` station anywhere → 404
   `"Station not found: X."`; same for `to`.
5. Keep trains that contain both stations.
6. If such trains exist but none has `from.StopNumber < to.StopNumber` → 400
   `"From station must come before To station."`.
7. Iterate trains that run on the date, ordered by train number.
8. For each train/class, read the availability row. If the row does not exist,
   fall back to `TrainClass.SeatCapacity`. This is why search shows capacity
   before anyone has booked.
9. Return train header plus a `Seats` list of `{ class, seatsAvailable }`.

Important behavior: a valid date on which the train does not run produces an
**empty list**, not an error. Only booking and seat operations return 400
`"Train does not run on the selected date."`.

Timezone nuance: search compares against local `DateTime.Today`, while booking
compares against `DateTime.UtcNow` converted to a date. Around midnight in a
non-UTC timezone, the two can disagree by one day. The PoC does not model time
zones; this is a limitation.

Not included in search: fares, departure/arrival times and intermediate stops.
The demo gets fares from the quote endpoint.

## 9. Fare quotation

`GetQuote` (`TrainService.cs:321-348`):

1. Load train or 404.
2. Normalize class code (invalid code → 400, even if the class is not on the
   train).
3. Load fare or 404 `"Fare not found for this train and class."`.
4. Find both stations by name; missing station → 404
   `"From station not found on this train."` / `"To station ..."`.
5. Require `from.StopNumber < to.StopNumber`, else 400.
6. `distance = to.DistanceFromSource - from.DistanceFromSource`.
7. `farePerPassenger = Math.Round(distance * BaseFare * ClassMultiplier, 2,
   MidpointRounding.AwayFromZero)`.

The formula uses station distances, not `Train.Distance`. This lets a passenger
travel a partial route, for example Kalyan to Lonavala on a Kalyan-Pune train.

`MidpointRounding.AwayFromZero` is a deliberate business choice: 2.345 becomes
2.35 instead of banker's rounding to 2.34.

## 10. Seat availability and concurrency

### 10.1 Validation

`ValidateSeatRequest` (`TrainService.cs:514-529`):

- Train exists (404).
- Class code valid (400) and present on the train (404).
- Journey date is not in the past (400).
- Train runs on that date (400).
- `SeatCount` between 1 and 6 (400). This aligns with the booking limit.

### 10.2 Lazy creation

`GetOrCreateAvailability` (`TrainService.cs:531-558`):

- Read the row. If present, return it.
- Otherwise read the class capacity, create
  `TotalSeats = SeatsAvailable = capacity`, and insert.
- If insertion fails with `DbUpdateException` (another request inserted first),
  re-read. The unique index on `(TrainId, JourneyDate, Class)` makes this safe.

### 10.3 Reduce and restore

`TrainRepo.TryReduceSeats` (`TrainRepo.cs:100-113`):

```csharp
var affected = await _db.Availabilities
    .Where(a => a.InventoryId == inventoryId && a.SeatsAvailable >= count)
    .ExecuteUpdateAsync(setters => setters.SetProperty(
        a => a.SeatsAvailable, a => a.SeatsAvailable - count));
return affected == 1;
```

`TryRestoreSeats` (`TrainRepo.cs:115-128`) uses
`SeatsAvailable <= TotalSeats - count` before adding, so a restore cannot exceed
capacity.

Why this is concurrency-safe in one database: the check and the update are a
single SQL `UPDATE ... WHERE`. Two concurrent reduces for the last seat cannot
both see "available" and both decrement, because the second waits and then
re-evaluates the predicate. The loser gets zero affected rows and the service
returns 409 `"Not enough seats available."`.

Why `GetSeats` uses `AsNoTracking`: after `ExecuteUpdateAsync`, which bypasses the
change tracker, a tracked stale row would return old values. No-tracking reads
fresh data.

Limitation: reduce and restore are protected by JWT but not by a role or service
key. Direct misuse is possible. The POC relies on the gateway and normal client
behavior.

## 11. Repository design

`ITrainRepo` (`TrainRepo.cs:7-23`) has generic `Add<T>`, `Update<T>`, `Delete<T>`
plus specific queries:

- `GetTrain` includes stations and classes.
- `GetAllTrains` returns headers only.
- `GetTrainsWithSchedule` includes stations and classes for search.
- `GetStations`, `GetClasses`, `GetFare`, `GetFareById`.
- `GetSeats` (no tracking).
- `TryReduceSeats`, `TryRestoreSeats`.
- `TrainNoExists(trainNo, exceptTrainId)`.

Why generic add/update/delete: the service saves five entity types and does not
benefit from five near-identical methods. The generic constraint `where T : class`
is enough for EF.

Why `GetTrain` does not include fares or availability: no read path needs them
together. `GetQuote` queries the fare separately; seat operations query
availability separately. This avoids loading large graphs.

## 12. Exception handling and status codes

`ExceptionMiddleware` is identical to the other services. `ApiException` carries
the status.

| Code | Examples |
|---|---|
| 200 | Successful read/update/quote/seat operation |
| 201 | Train/station/class/fare created |
| 204 | Train deleted |
| 400 | Invalid field, invalid run day, same source/destination, past date, wrong station order, invalid class code, invalid seat count |
| 401 | Missing/expired JWT on a protected endpoint |
| 403 | Passenger token on an Admin-only endpoint |
| 404 | Train/fare/class/station not found |
| 409 | Duplicate train number/station/class/fare, not enough seats, restore beyond total, train has bookings |
| 500 | ReservationService unavailable during deletion, unexpected failure |

## 13. Inter-service interaction

The only outbound call is
`IReservationClient.HasBookingsForTrain` (`Clients/ReservationClient.cs:29-63`),
used by `DeleteTrain`.

- Path: `GET {ReservationService}/internal/trains/{trainId}/bookings/exists`.
- It forwards the incoming `Authorization` header.
- 404 or 500 from ReservationService is treated as "unavailable" and becomes a
  500 for the caller, not "no bookings". This fail-safe is important.
- The internal endpoint is not routed by YARP.

Inbound service-to-service calls from ReservationService use the public
`GET /api/trains/{id}`, `POST /api/fares/quote`, `POST /api/seats/reduce` and
`POST /api/seats/restore`.

## 14. Theory behind the implementation

- **LINQ and EF Core**: `Include` expresses eager loading; `OrderBy` becomes
  SQL `ORDER BY`; `AnyAsync` becomes `EXISTS`.
- **`ExecuteUpdateAsync`**: EF Core 7+ executes a set-based update without
  loading entities. It bypasses the change tracker, which is why reads after it
  are no-tracking.
- **Check constraints**: database-level invariants independent of the
  application. They protect against bugs and direct SQL.
- **Cascade delete**: owned child rows are removed with the parent.
- **Decimal precision**: `HasPrecision(10,2)` and `(5,2)` prevent floating-point
  money errors.
- **DateOnly/TimeOnly**: map to SQL `date` and `time` and avoid timezone noise.
- **Typed HttpClient**: injects a configured client instead of constructing one
  per call, avoiding socket exhaustion.

## 15. Why this design versus alternatives

| Alternative | Trade-off |
|---|---|
| Read ReservationDB directly for deletion | Fast but breaks database ownership |
| Let the database cascade-delete bookings | Would silently destroy financial history |
| Compute availability from bookings on every search | Cross-database work; slow and fragile |
| Lock rows with `SELECT ... FOR UPDATE` | SQL Server uses different hints; conditional update is simpler and portable with EF |
| Store a fixed availability row per date at train creation | Requires knowing all future dates; lazy creation is simpler |
| Return 400 when the train does not run during search | Search is a discovery operation; an empty result is friendlier |

## 16. Viva questions (25+)

**Q1. What does TrainManagementService own?**
Trains, stations, classes, fares and per-date availability. It does not own
bookings or payments.

**Q2. Why are fares in TrainDB and not ReservationDB?**
Pricing is supply configuration. ReservationService only consumes a quote, so
the price rule lives with the train.

Follow-up: *Who calculates the final amount?* ReservationService multiplies the
quoted per-passenger fare by the passenger count and rounds again.

**Q3. Why is `Availability` created lazily?**
The admin defines capacity once; the system cannot know every future journey
date. Lazy creation avoids pre-generating thousands of rows.

Follow-up: *What if two requests create it at once?* The unique index allows one;
the loser catches `DbUpdateException` and re-reads.

**Q4. How do you prevent overselling?**
A conditional `UPDATE` that only decrements when enough seats remain. If zero
rows are affected, return 409.

Follow-up: *Is that a distributed lock?* No, it is an atomic row update inside
one database.

**Q5. Why `AsNoTracking` in `GetSeats`?**
The row may have just been changed by `ExecuteUpdateAsync`, which does not update
the change tracker. A no-tracking query reads the database truth.

**Q6. Why use `InventoryId` in the update instead of train/date/class?**
It is the primary key: a single indexed lookup and unambiguous target.

**Q7. Why does search fall back to `SeatCapacity`?**
Before the first booking/check for a date, there is no availability row. The
class capacity is the correct initial availability.

**Q8. Why does search return an empty list for a non-running date?**
Search is exploratory. An error would be noisy. Booking and seat operations do
return 400 because the user is trying to transact.

**Q9. Why is the date check different in search (`DateTime.Today`) and booking
(`DateTime.UtcNow`)?**
They were written in different services at different times. It is a real
inconsistency and a timezone limitation, not a deliberate design.

**Q10. Why must stop 1 equal the train source?**
It keeps the route header consistent with the first stop. `UpdateTrain` also
checks it.

**Q11. Why must distances increase?**
Fare is based on distance difference. A decreasing distance would produce a
negative or nonsensical quote.

**Q12. Why is the station uniqueness only on stop number, not name?**
The LLD uses stop number as the route key. Duplicate names are not prevented,
which is a known ambiguity.

**Q13. Why can a train with bookings never be deleted, even cancelled ones?**
The check is `AnyAsync(b => b.TrainId == trainId)` with no status filter. It
preserves history. This is why the demo uses a fresh train for deletion.

**Q14. What happens if ReservationService is down during deletion?**
The operation fails with 500. The code does not assume "no bookings" when the
check cannot run.

**Q15. Why does the internal client forward the caller's JWT?**
The internal endpoint is `[Authorize]`. Without a token it returns 401. The PoC
has no separate service identity for this call.

**Q16. Why is the gateway not used for service-to-service calls?**
The gateway is for external clients. Internal calls go directly to the service
port to avoid an extra hop and to keep `/internal` outside the public surface.

**Q17. Why is `AddTrain` allowed to include stations and classes?**
It supports convenient setup in one request. The validation path is the same as
the separate endpoints.

**Q18. Why are nested stations/classes ignored in `UpdateTrain`?**
The LLD defines separate station and class endpoints. Silently applying nested
updates would create two sources of truth.

**Q19. How is the fare rounded?**
`Math.Round(..., 2, MidpointRounding.AwayFromZero)`. This avoids banker's
rounding surprises in money calculations.

**Q20. Why is distance taken from stations rather than `Train.Distance`?**
Passengers can board and alight at intermediate stops. The route segment
distance is the correct billable distance.

**Q21. Why is there no `GET` endpoint for fares?**
The client uses the quote endpoint. A fare read API would be easy to add but is
not required by the LLD.

**Q22. How does the service prevent a duplicate train number?**
Application pre-check plus a unique index. The application returns 409; the index
is the race-safe final guard.

**Q23. Why is `RunDays` normalized?**
So `"mon, WED"` and `"Mon,Wed"` produce the same stored value and search works
regardless of case or spacing.

**Q24. What does `RunsOn` do?**
It formats the date's day of week as a three-letter English name and checks
membership in the comma-separated `RunDays` list.

**Q25. Why does `SeatCount` have a maximum of 6?**
It matches the booking rule of 1-6 passengers. A larger direct seat request would
be inconsistent with the domain.

**Q26. Why are seat reduce/restore only `[Authorize]` and not role-restricted?**
They are designed for service calls, and ReservationService forwards the
passenger token. In a production design they would require a service identity.
This is a documented limitation.

**Q27. How would you add a seat map?**
Add a `Seat` table (train, class, date, coach, berth, status) and allocate under
a database transaction or row locks. The current design only tracks counts.

**Q28. What happens if `SeatsAvailable` is manually set above `TotalSeats`?**
The check constraint rejects the update. `TryRestoreSeats` also refuses.

**Q29. Why does deletion return 204 instead of 200?**
The request succeeds and there is no response body to return. 204 is the
standard REST choice.

**Q30. Where would you add caching for search?**
At this service or the gateway, with a short TTL keyed by from/to/date. Seat
counts change frequently, so the cache would need invalidation on reduce/restore.
It is not implemented.
