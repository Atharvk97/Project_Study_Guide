# 02 - Database Design

The system uses four SQL Server Express databases, one per service. The goal is
clear ownership: a service may only read and write its own database. There are
**no foreign keys across databases**, because SQL Server foreign keys cannot
span databases on separate logical boundaries in a way that keeps services
independent.

The schema is created by EF Core migrations. Table names are singular
(`Passenger`, `Train`, `Booking`, ...), and primary keys are identity integers.
All string lengths, decimal precisions and constraints below come from the
`DbContext` files and migrations.

## 1. Overview

| Database | Service | Tables | Relationship summary |
|---|---|---|---|
| `PassengerDB` | PassengerService | `Passenger` | No foreign keys |
| `TrainDB` | TrainManagementService | `Train`, `Station`, `TrainClass`, `Fare`, `Availability` | Every child table has `TrainId -> Train` with cascade delete |
| `ReservationDB` | ReservationService | `Booking`, `BookingPassenger` | `BookingPassenger.BookingId -> Booking` with cascade delete |
| `PaymentDB` | PaymentService | `Payment` | No foreign key; `BookingId` is an external reference |

Nine tables in total.

## 2. PassengerDB

### 2.1 `Passenger`

| Column | Type | Null | Key / rule | Why |
|---|---|---|---|---|
| `UserId` | `int` identity | no | PK | Surrogate key used in JWT and bookings |
| `FullName` | `nvarchar(100)` | no | max 100 | Display name; application validates non-empty and trims |
| `Email` | `nvarchar(100)` | no | unique index `IX_Passenger_Email` | Login identifier |
| `PasswordHash` | `varbinary(max)` | no | — | PBKDF2 hash, never the password |
| `PasswordSalt` | `varbinary(max)` | no | — | Random 16-byte salt per user |
| `Role` | `nvarchar(20)` | no | — | `"Passenger"` or `"Admin"` |

Why one table for both roles: the login endpoint, JWT claims and repository are
identical. A separate Admin table would duplicate all of them.

Why the unique email index: the application checks duplicates first, but two
concurrent registrations could pass that check. The index is the final guard and
`AccountService.Register` converts the resulting `DbUpdateException` to 400.

No check constraint restricts `Role`, because the only writer is the application
(`Register` hard-codes Passenger, `AdminSeeder` hard-codes Admin). A check
constraint would be reasonable but is not present.

### 2.2 ER diagram

```mermaid
erDiagram
    PASSENGER {
        int UserId PK
        nvarchar FullName
        nvarchar Email UK
        varbinary PasswordHash
        varbinary PasswordSalt
        nvarchar Role
    }
```

## 3. TrainDB

### 3.1 `Train`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `TrainId` | `int` identity | no | PK | Surrogate key |
| `TrainNo` | `nvarchar(10)` | no | unique index | Human-readable train number |
| `Name` | `nvarchar(100)` | no | — | Train name |
| `Source` | `nvarchar(50)` | no | CK `Source <> Destination` | Origin |
| `Destination` | `nvarchar(50)` | no | same CK | Terminus |
| `DepartureTime` | `datetime2` | no | — | Scheduled departure from source |
| `ArrivalTime` | `datetime2` | no | — | Scheduled arrival at destination |
| `Distance` | `int` | no | CK `Distance > 0` | Total distance in km |
| `RunDays` | `nvarchar(30)` | no | — | Comma-separated day names, e.g. `Mon,Tue` |

Check constraints: `CK_Train_Distance`, `CK_Train_SourceDestination`.

`RunDays` is a comma-separated list. This is a deliberate denormalization: a
normalized `TrainRunDay` table would be cleaner, but the LLD represents run days
as one field and the search code only needs token membership.

Source and destination are also repeated in `Station`. The application keeps
them consistent: station with `StopNumber = 1` must equal `Source`
(`TrainService.ValidateStation`). This is an application-level rule.

### 3.2 `Station`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `StationId` | `int` identity | no | PK | — |
| `TrainId` | `int` | no | FK -> `Train`, cascade | Route owner |
| `StationName` | `nvarchar(50)` | no | — | Stop name |
| `StopNumber` | `int` | no | CK `> 0`; unique with `TrainId` | Ordering |
| `DistanceFromSource` | `int` | no | CK `>= 0` | Used for distance and fare |
| `ArrivalTime` | `time` | no | — | Local stop time |
| `DepartureTime` | `time` | no | — | Local stop time |

Unique index: `(TrainId, StopNumber)`. Check constraints:
`CK_Station_StopNumber`, `CK_Station_Distance`.

The service enforces a stronger rule than the database: distances must strictly
increase with stop number. SQL Server cannot express that across rows with a
simple check constraint.

### 3.3 `TrainClass`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `ClassId` | `int` identity | no | PK | — |
| `TrainId` | `int` | no | FK -> `Train`, cascade | Train owner |
| `ClassCode` | `nvarchar(10)` | no | CK in the seven codes; unique with `TrainId` | Coach class |
| `SeatCapacity` | `int` | no | CK `> 0` | Starting inventory for each date |

Valid codes: `1A`, `2A`, `3A`, `SL`, `CC`, `2S`, `GEN`.

Unique index: `(TrainId, ClassCode)`. Check constraints:
`CK_TrainClass_SeatCapacity`, `CK_TrainClass_ClassCode`.

### 3.4 `Fare`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `FareId` | `int` identity | no | PK | — |
| `TrainId` | `int` | no | FK -> `Train`, cascade | Train owner |
| `Class` | `nvarchar(20)` | no | CK in the seven codes; unique with `TrainId` | Priced class |
| `BaseFare` | `decimal(10,2)` | no | CK `> 0` | Per-km base rate |
| `ClassMultiplier` | `decimal(5,2)` | no | CK `> 0` | Class factor |

Unique index: `(TrainId, Class)`. Checks: `CK_Fare_BaseFare`,
`CK_Fare_ClassMultiplier`, `CK_Fare_Class`.

Why `Fare.Class` has no foreign key to `TrainClass`: there is no cross-table
composite key on `(TrainId, ClassCode)`. The service checks that the fare's
class exists on the train before saving.

### 3.5 `Availability`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `InventoryId` | `int` identity | no | PK | Surrogate key used by conditional updates |
| `TrainId` | `int` | no | FK -> `Train`, cascade | Train owner |
| `JourneyDate` | `date` | no | unique with train and class | Per-day inventory |
| `Class` | `nvarchar(20)` | no | CK in codes; unique with train and date | Per-class inventory |
| `TotalSeats` | `int` | no | CK `> 0` | Capacity copied from `TrainClass` |
| `SeatsAvailable` | `int` | no | CKs `>= 0` and `<= TotalSeats` | Mutable count |

Unique index: `(TrainId, JourneyDate, Class)`. Checks:
`CK_Availability_TotalSeats`, `CK_Availability_SeatsAvailable`,
`CK_Availability_SeatsWithinTotal`, `CK_Availability_Class`.

Why the row is created lazily: the admin defines capacity once in `TrainClass`,
but the inventory is per journey date. `TrainService.GetOrCreateAvailability`
creates the row on the first search/check/reduce for that date. If two requests
race, the unique index lets one win; the loser catches `DbUpdateException` and
re-reads the row.

Why `InventoryId` exists: the conditional update uses the primary key, which is
smaller and faster than filtering on three columns. It also avoids ambiguity.

### 3.6 ER diagram

```mermaid
erDiagram
    TRAIN ||--o{ STATION : "has stops"
    TRAIN ||--o{ TRAINCLASS : "offers"
    TRAIN ||--o{ FARE : "prices"
    TRAIN ||--o{ AVAILABILITY : "has daily inventory"

    TRAIN {
        int TrainId PK
        nvarchar TrainNo UK
        nvarchar Name
        nvarchar Source
        nvarchar Destination
        datetime2 DepartureTime
        datetime2 ArrivalTime
        int Distance
        nvarchar RunDays
    }
    STATION {
        int StationId PK
        int TrainId FK
        nvarchar StationName
        int StopNumber
        int DistanceFromSource
        time ArrivalTime
        time DepartureTime
    }
    TRAINCLASS {
        int ClassId PK
        int TrainId FK
        nvarchar ClassCode
        int SeatCapacity
    }
    FARE {
        int FareId PK
        int TrainId FK
        nvarchar Class
        decimal BaseFare
        decimal ClassMultiplier
    }
    AVAILABILITY {
        int InventoryId PK
        int TrainId FK
        date JourneyDate
        nvarchar Class
        int TotalSeats
        int SeatsAvailable
    }
```

Cardinality: one Train has zero or more Stations, Classes, Fares and
Availabilities. Each child row belongs to exactly one Train. Delete is
cascading, so deleting a train removes its route and inventory.

## 4. ReservationDB

### 4.1 `Booking`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `BookingId` | `int` identity | no | PK | Returned in ticket details |
| `UserId` | `int` | no | CK `> 0` | External reference to PassengerDB |
| `TrainId` | `int` | no | CK `> 0` | External reference to TrainDB |
| `PNR` | `nvarchar(20)` | no | unique index; CK length > 0 | Public ticket reference |
| `Class` | `nvarchar(20)` | no | CK in seven codes | Snapshot of booked class |
| `JourneyDate` | `date` | no | — | Travel date |
| `FromStation` | `nvarchar(50)` | no | CK different from `ToStation` | Snapshot of station name |
| `ToStation` | `nvarchar(50)` | no | same CK | Snapshot |
| `Amount` | `decimal(10,2)` | no | CK `> 0` | Total paid amount |
| `Status` | `nvarchar(20)` | no | CK in four statuses | Booking state |

Check constraints: `CK_Booking_UserId`, `CK_Booking_TrainId`,
`CK_Booking_PNR`, `CK_Booking_Class`, `CK_Booking_Stations`,
`CK_Booking_Amount`, `CK_Booking_Status`.

Why `UserId`, `TrainId` and station names are copied rather than joined: the
other databases are not reachable by SQL. A booking must remain readable even if
the train is later changed or deleted, so it stores a snapshot.

Why the amount is stored: the fare can change after booking. The ticket must keep
the price that was quoted and charged.

### 4.2 `BookingPassenger`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `BookingPassengerId` | `int` identity | no | PK | Stable ordering in ticket output |
| `BookingId` | `int` | no | FK -> `Booking`, cascade | Parent booking |
| `PassengerName` | `nvarchar(100)` | no | — | Name as provided |
| `Age` | `int` | no | CK `BETWEEN 1 AND 120` | Passenger age |
| `SeatNo` | `nvarchar(10)` | no | CK length > 0; unique with `BookingId` | Assigned seat |

Unique index: `(BookingId, SeatNo)`. Checks:
`CK_BookingPassenger_Age`, `CK_BookingPassenger_SeatNo`.

Important limitation: uniqueness is **inside one booking**, not across bookings.
Two bookings for the same train/date/class could theoretically receive the same
seat number if the in-process lock is bypassed (for example, two service
instances). The service's `GetTakenSeats` query is the practical guard.

### 4.3 ER diagram

```mermaid
erDiagram
    BOOKING ||--|{ BOOKINGPASSENGER : "contains"
    BOOKING {
        int BookingId PK
        int UserId
        int TrainId
        nvarchar PNR UK
        nvarchar Class
        date JourneyDate
        nvarchar FromStation
        nvarchar ToStation
        decimal Amount
        nvarchar Status
    }
    BOOKINGPASSENGER {
        int BookingPassengerId PK
        int BookingId FK
        nvarchar PassengerName
        int Age
        nvarchar SeatNo
    }
```

A booking has one to six passengers (enforced by `TicketService`, not by SQL).
Each passenger belongs to exactly one booking.

## 5. PaymentDB

### 5.1 `Payment`

| Column | Type | Null | Rule | Why |
|---|---|---|---|---|
| `PaymentId` | `int` identity | no | PK | Returned to the booking flow |
| `BookingId` | `int` | no | CK `> 0`; unique index | One payment per booking; external reference |
| `Amount` | `decimal(10,2)` | no | CK `> 0` | Amount from the booking |
| `Status` | `nvarchar(20)` | no | CK in four statuses | Payment state |
| `TransactionRef` | `nvarchar(40)` | yes | max 40 | Gateway/reference string; null before confirmation |

Unique index: `IX_Payment_BookingId`. Checks: `CK_Payment_BookingId`,
`CK_Payment_Amount`, `CK_Payment_Status`.

Why `BookingId` is unique but not a foreign key: PaymentDB cannot reference
ReservationDB. The unique index enforces one payment per booking. The application
also checks for an existing payment before inserting, and converts a
`DbUpdateException` to 409 if two initiations race.

Why there is no `UserId` column: ownership is looked up from ReservationService.
This avoids duplicating identity data in PaymentDB. The cost is an extra network
call on initiate/confirm/read/refund.

### 5.2 ER diagram

```mermaid
erDiagram
    PAYMENT {
        int PaymentId PK
        int BookingId UK
        decimal Amount
        nvarchar Status
        nvarchar TransactionRef
    }
```

There is exactly one Payment for each Booking by design. The relationship is
logical, not physical.

## 6. Cross-database relationships and their consequences

```mermaid
flowchart LR
    subgraph PassengerDB
      P[Passenger.UserId]
    end
    subgraph TrainDB
      T[Train.TrainId]
    end
    subgraph ReservationDB
      B[Booking.UserId]
      BT[Booking.TrainId]
      BP[BookingPassenger]
    end
    subgraph PaymentDB
      PAY[Payment.BookingId]
    end
    P -. "logical owner" .-> B
    T -. "logical train" .-> BT
    B -. "logical parent" .-> PAY
```

Dotted lines are application references, not database foreign keys. Practical
consequences:

- Deleting a train is blocked by a service call to ReservationService, not by a
  foreign key. If ReservationService is down, deletion fails with 500.
- A booking can survive deletion of the train only if the deletion was allowed
  (no bookings). The booking stores its own station and class snapshots.
- A payment row can become orphaned if a booking is deleted manually. The
  services never delete bookings except through cancellation, which keeps the
  row, so this does not happen through the API.
- Reporting across databases needs application joins or a data warehouse. No
  cross-database SQL is used.

## 7. Database-level vs application-level rules

| Rule | Database | Application | Why |
|---|---|---|---|
| Email unique | Unique index | Pre-check + `DbUpdateException` mapping | Friendly 400, race-safe |
| TrainNo unique | Unique index | Pre-check `TrainNoExists` | Friendly 409 |
| Stop number unique per train | Unique index | Pre-check in `ValidateStation` | Friendly 409 |
| Distance increases with stop | Not expressible simply | `ValidateStation`, `ValidateStationSchedule` | Cross-row rule |
| Stop 1 equals train source | Not present | `ValidateStation`, `UpdateTrain` | Cross-table rule |
| Class code valid | Check constraint | `NormalizeClassCode` | Early 400 and DB guard |
| Class unique per train | Unique index | `AddClass` pre-check | 409 |
| Fare positive | Check constraint | `AddFare`/`UpdateFare` pre-check | 400 |
| Fare unique per train/class | Unique index | Pre-check | 409 |
| Seats available non-negative | Check constraint | Conditional update | DB guard |
| Seats never exceed total | Check constraint | Conditional restore | DB guard |
| Booking status valid | Check constraint | State machine in `TicketService` | Contract |
| Passenger age 1-120 | Check constraint | `ValidateBookRequest` | 400 + DB guard |
| PNR unique | Unique index | Timestamp PNR, no retry | Collision becomes 500 |
| One payment per booking | Unique index | Pre-check + `DbUpdateException` | 409 |
| Passenger count 1-6 | Not in DB | `TicketService` constants | Fits the LLD |

The database checks are defense in depth. They are not a replacement for the
application checks, because the application messages are user-friendly and the
checks run before any cross-service call.

## 8. Normalization and intentional denormalization

- `Passenger`, `Train`, `Station`, `TrainClass`, `Fare`, `Booking`,
  `BookingPassenger` and `Payment` are in third normal form for their own data.
- `Availability` is a materialized aggregate. `SeatsAvailable` is derived from
  bookings over time but is stored because it is updated atomically and read on
  every search. Recomputing it from bookings would require cross-database work.
- `Booking` stores station names, class and amount as a historical snapshot.
  This is intentional denormalization.
- `Train.RunDays` is a comma-separated list, a deliberate 1NF compromise.
- `Payment.Amount` is stored independently from the booking. In this POC the
  value comes from the initiate request and is **not** compared with the booking
  amount, which is a documented limitation. Production should fetch or sign the
  booking amount instead of trusting the caller.

## 9. Migrations

| Database | Migration(s) |
|---|---|
| PassengerDB | `20261121200419_InitialCreate` |
| TrainDB | `20261121200424_InitialCreate`, `20261122092242_AddTrainCheckConstraints` |
| ReservationDB | `20261122094407_InitialCreate` |
| PaymentDB | `20261122093337_InitialCreate` |

Why check constraints are a second migration in TrainDB: the initial schema was
created first, then constraints were added deliberately as a hardening step.
This is visible in the migration name and is a good viva talking point.

Each service also runs `Database.Migrate()` at startup outside the `Testing`
environment. The explicit `dotnet ef database update` commands are useful for a
first setup or troubleshooting.

## 10. Index review

| Index | Type | Purpose |
|---|---|---|
| `Passenger.Email` | Unique | Login lookup and duplicate prevention |
| `Train.TrainNo` | Unique | Duplicate prevention and human lookup |
| `Station (TrainId, StopNumber)` | Unique | One stop per number per train |
| `TrainClass (TrainId, ClassCode)` | Unique | One class per code per train |
| `Fare (TrainId, Class)` | Unique | One fare per class per train |
| `Availability (TrainId, JourneyDate, Class)` | Unique | One inventory row per day/class; lookup |
| `Booking.PNR` | Unique | Ticket lookup and duplicate prevention |
| `BookingPassenger (BookingId, SeatNo)` | Unique | Seat unique inside a booking |
| `Payment.BookingId` | Unique | One payment per booking |

Missing indexes that a production review would consider: `Booking.UserId` (for
`/mine`), `Booking.TrainId` (for the deletion check), and
`Booking (TrainId, Class, JourneyDate)` (for taken-seat queries). The PoC data
volume is small, so they are not added.

## 11. Nullability decisions

- `Payment.TransactionRef` is nullable because a payment has no reference before
  confirmation, and a failure may have no reference.
- Every other business column is non-null with a default empty string or zero in
  the entity, but the database requires a value.
- Navigation properties are nullable (`Train?`, `Booking?`) because EF may not
  load them; they are not part of the table shape.

## 12. Viva questions and cross-questions

**Q1. Why four databases instead of one?**
Each service owns its data. One database would allow hidden coupling through
joins and would make independent deployment meaningless.

Follow-up: *What did you lose?* Cross-database foreign keys, one transaction
across services, and easy reporting joins.

**Q2. Where is the foreign key between Booking and Train?**
There is none. `Booking.TrainId` is a logical reference. The train is validated
through TrainManagementService at booking time.

Follow-up: *What if the train is deleted later?* Deletion is blocked while any
booking exists, so this should not happen through the API.

**Q3. Why does Payment not store UserId?**
Ownership is owned by ReservationService. Storing it again would require
synchronization. Payment asks ReservationService for the owner on every protected
operation.

Follow-up: *What is the cost?* An extra HTTP call and a dependency on
ReservationService availability.

**Q4. Why is there no seat table?**
Seat numbers are generated as `S1`, `S2`, ... and stored on
`BookingPassenger`. The inventory is a count, not a seat map. A seat table would
be needed for coach layouts, berth preferences and seat-level locking.

Follow-up: *Can two bookings get the same seat?* Not in one service process,
because of the static semaphore and the taken-seat query. Across processes, it is
possible; that is a documented limitation.

**Q5. Why is `Availability` not computed from bookings?**
Bookings live in another database. A count row can be updated atomically with a
conditional SQL statement, which is simpler and faster.

Follow-up: *How do you prevent overselling?* `TryReduceSeats` updates only when
`SeatsAvailable >= count`; zero rows affected means 409.

**Q6. Why does `Availability` have both `TotalSeats` and `SeatsAvailable`?**
`TotalSeats` is the capacity copied from the class and never changes for that
inventory row. `SeatsAvailable` decreases and increases. The check constraint
keeps the second within the first.

**Q7. Why is `PNR` not the primary key?**
The primary key should be stable, narrow and internal. PNR is a public
identifier with a time-based format. Using it as a PK would make a format change
a schema change.

Follow-up: *Is PNR guaranteed unique?* The unique index enforces it. The
generator uses local time to the millisecond and has no retry, so a collision
surfaces as a 500.

**Q8. Why is `Amount` stored in both Booking and Payment?**
They serve different purposes: Booking stores what was quoted to the passenger;
Payment stores what was charged. Payment should not re-read a mutable booking to
learn the amount.

**Q9. Why is `Booking.Status` a string instead of an enum?**
The LLD and JSON contract use readable strings, and SQL check constraints can
validate them. An enum would require a converter and would still need a stored
string or int mapping.

**Q10. Why is there no rowversion column?**
The seat count uses an atomic conditional update, so lost updates on
`SeatsAvailable` are prevented without optimistic concurrency tokens. Booking
status transitions are serialized by business checks, but two simultaneous
callbacks could still race; the service handles the common repeated-callback
case, not every possible interleaving.

**Q11. What happens if someone inserts a booking with `TrainId = 9999` directly
in SQL?**
The database accepts it because there is no cross-database foreign key. The API
prevents it by fetching the train first. This is why direct database writes are
not supported.

**Q12. Why does `BookingPassenger` cascade delete?**
Passengers have no meaning without their booking. The relationship is a
composition. Deleting a booking is not exposed through the API, but the cascade
keeps the data model correct.

**Q13. Why does deleting a train cascade to stations, classes, fares and
availability?**
They are owned by the train. If the train is deleted, its route and inventory
must not remain. Reservations block deletion before this happens.

**Q14. Why is `DistanceFromSource` an integer?**
The LLD uses kilometre distances. Fractions are not needed, and integer
arithmetic keeps the quote deterministic.

**Q15. Which columns would you add for a production system?**
A seat inventory table with row-level locking, a `UserId` or owner reference in
Payment (or a proper service identity), a `CreatedAt`/`UpdatedAt` audit pair, and
indexes for the `Booking` lookup paths.

**Q16. How do you prove the database rules exist?**
Open `TrainDbContext.cs` lines 18-92, `ReservationDbContext.cs` lines 15-69 and
`PaymentDbContext.cs` lines 14-35, then compare with the migration files. The
live verification notes also list the constraints after `dotnet ef database
update`.
