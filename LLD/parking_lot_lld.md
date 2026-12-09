# Parking Lot System — Low-Level Design (LLD)


> **Design objective:** Build a parking-lot domain model that is easy to extend (new vehicle/spot types, pricing rules, payment providers, and allocation policies) without turning the core workflow into a large set of `if/else` statements.

---

## 1. Problem Statement

Design a parking lot management system that supports:

1. Multiple parking floors.
2. Multiple parking spot types.
3. Multiple vehicle types.
4. Multiple entry and exit gates.
5. Assigning a compatible spot when a vehicle enters.
6. Generating a parking ticket with entry time and spot details.
7. Calculating parking fees at exit.
8. Accepting payment and closing the ticket.
9. Displaying spot availability by floor and spot type.
10. Handling concurrent vehicle entry requests safely.
11. Supporting different pricing policies and spot-allocation strategies.
12. Preventing duplicate active tickets for the same vehicle.

### 1.1 Functional requirements

| ID | Requirement | Expected behaviour |
|---|---|---|
| FR-01 | Vehicle entry | Identify vehicle, find a compatible available spot, reserve it, and issue a ticket. |
| FR-02 | Spot compatibility | A vehicle can occupy only a spot that supports its vehicle type. |
| FR-03 | Ticket generation | Ticket contains a unique ID, vehicle, spot, entry gate, and entry timestamp. |
| FR-04 | Fee calculation | Calculate fee using elapsed time and the configured pricing policy. |
| FR-05 | Payment | Accept payment and record the payment result. |
| FR-06 | Vehicle exit | Release the spot only after successful payment (or an explicitly configured exit policy). |
| FR-07 | Availability | Expose available spots by floor and spot type. |
| FR-08 | Multiple gates | Allow entry and exit through different gates. |
| FR-09 | Duplicate-entry prevention | Do not create a second active ticket for a vehicle that is already parked. |
| FR-10 | Lost ticket | Support a configurable lost-ticket fee/policy. |

### 1.2 Non-functional requirements

- **Concurrency:** Two entry requests must never receive the same spot.
- **Consistency:** Ticket state and spot occupancy must not contradict one another.
- **Extensibility:** New vehicle types, pricing policies, and allocation strategies should require minimal changes to existing code.
- **Maintainability:** Domain rules should be independent of terminal, UI, database, and payment-provider details.
- **Reliability:** Payment failure must not release the spot.
- **Observability:** Important operations should be traceable by ticket ID, vehicle registration, gate ID, and payment reference.
- **Performance:** Spot allocation should avoid scanning every spot when the facility is large.

### 1.3 Out of scope for the first version

- Advance reservations and subscriptions.
- Valet parking.
- EV charging orchestration.
- License-plate recognition and camera integration.
- Dynamic pricing based on demand.
- Multi-city fleet management.
- Distributed allocation across multiple independent parking-lot sites.

These can be added later without changing the fundamental domain model.

---

## 2. Assumptions and Domain Rules

Make assumptions explicit in an interview. They prevent ambiguity in the design.

1. A vehicle has a unique registration number within the parking facility.
2. A vehicle can have at most one active parking ticket.
3. Each parking spot can contain at most one vehicle.
4. A spot has a configured set of vehicle types it can accommodate.
5. A larger spot may accommodate a smaller vehicle only if its compatibility rule permits it.
6. A ticket follows the lifecycle `ACTIVE -> PAYMENT_PENDING -> PAID -> CLOSED`; payment failure returns it to `ACTIVE`.
7. A spot remains occupied until payment succeeds and the exit workflow commits.
8. The system uses an injected `Clock`, so time-dependent logic is testable.
9. Monetary values use `BigDecimal`, never `double`.
10. The initial implementation assumes one application/database transaction boundary for a parking facility. Multi-instance deployment requires database-level locking or atomic conditional updates, not only Java locks.

### 2.1 Vehicle and spot compatibility matrix

This is a business rule, not an assumption that should be scattered through service methods.

| Vehicle type | Motorcycle spot | Compact spot | Large spot |
|---|---:|---:|---:|
| MOTORCYCLE | Yes | Yes | Yes |
| CAR | No | Yes | Yes |
| TRUCK | No | No | Yes |

The matrix is illustrative. A real facility can configure it differently.

---

## 3. Core Use Cases

### 3.1 Vehicle entry

1. Entry gate receives vehicle registration and vehicle type.
2. Application checks whether an active ticket already exists for the registration.
3. Allocation policy searches for a compatible available spot.
4. The spot is atomically reserved.
5. A ticket is created and persisted.
6. The entry gate prints/displays the ticket.

**Important:** Spot reservation and ticket creation must be one atomic business operation. If ticket creation fails, the reservation must be rolled back.

### 3.2 Vehicle exit

1. Exit gate receives ticket ID.
2. System loads the active ticket.
3. Fee calculator computes the amount using the ticket's entry time and current time.
4. Payment service attempts payment.
5. If payment fails, ticket remains active and spot remains occupied.
6. If payment succeeds, ticket is marked paid/closed and the spot is released.
7. Exit gate opens.

### 3.3 Availability query

1. Query a floor or the whole parking lot.
2. Read availability counters/indexes.
3. Return counts grouped by spot type.
4. Do not calculate availability by loading every ticket.

---

## 4. High-Level Object Model

The design separates the following responsibilities:

- **Entities:** `ParkingLot`, `ParkingFloor`, `ParkingSpot`, `Vehicle`, `ParkingTicket`, `Payment`.
- **Application services:** `ParkingService`, `ExitService`, `AvailabilityService`.
- **Strategies:** `SpotAllocationStrategy`, `PricingStrategy`.
- **Ports/adapters:** `PaymentGateway`, repositories, gate devices.
- **Factories:** `VehicleFactory` or a vehicle creation boundary where construction rules justify it.

### 4.1 Class relationship diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#DCFCE7","tertiaryColor":"#FCE7F3","fontFamily":"Arial"}}}%%
classDiagram
    direction TB

    class ParkingLot {
      -String id
      -String name
      -List~ParkingFloor~ floors
      +getFloors() List~ParkingFloor~
    }
    class ParkingFloor {
      -String id
      -int floorNumber
      -Map~SpotType,List~ParkingSpot~~ spots
      +getAvailableSpots(SpotType) List~ParkingSpot~
    }
    class ParkingSpot {
      -String id
      -SpotType type
      -SpotStatus status
      -Vehicle parkedVehicle
      +supports(VehicleType) boolean
      +reserve(Vehicle) void
      +release() void
    }
    class Vehicle {
      <<abstract>>
      -String registrationNumber
      -VehicleType type
      +getType() VehicleType
    }
    class Motorcycle
    class Car
    class Truck
    class ParkingTicket {
      -String id
      -Vehicle vehicle
      -ParkingSpot spot
      -Instant entryTime
      -Instant exitTime
      -TicketStatus status
      -BigDecimal amount
      +markPaymentPending() void
      +markPaid(BigDecimal) void
      +close(Instant) void
    }
    class Payment {
      -String id
      -String ticketId
      -BigDecimal amount
      -PaymentStatus status
      -Instant createdAt
    }
    class ParkingService
    class ExitService
    class SpotAllocationStrategy {
      <<interface>>
      +allocate(Vehicle, List~ParkingFloor~) ParkingSpot
    }
    class PricingStrategy {
      <<interface>>
      +calculate(ParkingTicket, Instant) BigDecimal
    }
    class PaymentGateway {
      <<interface>>
      +charge(String, BigDecimal) PaymentResult
    }

    ParkingLot "1" *-- "1..*" ParkingFloor
    ParkingFloor "1" *-- "0..*" ParkingSpot
    Vehicle <|-- Motorcycle
    Vehicle <|-- Car
    Vehicle <|-- Truck
    ParkingTicket "1" --> "1" Vehicle
    ParkingTicket "1" --> "1" ParkingSpot
    Payment "0..*" --> "1" ParkingTicket
    ParkingService --> SpotAllocationStrategy
    ParkingService --> ParkingTicket
    ExitService --> PricingStrategy
    ExitService --> PaymentGateway
    ExitService --> ParkingTicket
```

### 4.2 Why composition is used

- A `ParkingLot` owns its floors.
- A `ParkingFloor` owns its spots.
- A spot should not outlive the floor in the domain model.
- A ticket references a vehicle and a spot, but does not own them.
- Payment records refer to tickets; payment history should remain available after a ticket closes.

---

## 5. Design Patterns and Why They Fit

Do not use patterns merely to increase class count. Each pattern below solves a concrete variation point.

### 5.1 Strategy Pattern — spot allocation

**Problem:** Different facilities may prefer nearest-to-entry, lowest-floor-first, EV-priority, or balanced allocation.

**Solution:** Define `SpotAllocationStrategy` and provide interchangeable implementations.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#DCFCE7","tertiaryColor":"#FCE7F3"}}}%%
classDiagram
    class SpotAllocationStrategy {
      <<interface>>
      +allocate(Vehicle, List~ParkingFloor~) ParkingSpot
    }
    class LowestFloorFirstStrategy {
      +allocate(Vehicle, List~ParkingFloor~) ParkingSpot
    }
    class NearestEntryGateStrategy {
      +allocate(Vehicle, List~ParkingFloor~) ParkingSpot
    }
    class ParkingService {
      -SpotAllocationStrategy strategy
    }
    SpotAllocationStrategy <|.. LowestFloorFirstStrategy
    SpotAllocationStrategy <|.. NearestEntryGateStrategy
    ParkingService --> SpotAllocationStrategy
```

**Benefits:** Open for new strategies, closed for modifications to the entry workflow.

### 5.2 Strategy Pattern — pricing

**Problem:** Hourly pricing, flat pricing, weekend pricing, and lost-ticket pricing vary independently from ticket lifecycle.

**Solution:** `PricingStrategy` calculates a fee; `ExitService` does not contain pricing branches.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DCFCE7","primaryTextColor":"#14532D","primaryBorderColor":"#16A34A","lineColor":"#64748B","secondaryColor":"#DBEAFE","tertiaryColor":"#FCE7F3"}}}%%
classDiagram
    class PricingStrategy {
      <<interface>>
      +calculate(ParkingTicket, Instant) BigDecimal
    }
    class HourlyPricingStrategy
    class FlatRatePricingStrategy
    class WeekendPricingStrategy
    class ExitService
    PricingStrategy <|.. HourlyPricingStrategy
    PricingStrategy <|.. FlatRatePricingStrategy
    PricingStrategy <|.. WeekendPricingStrategy
    ExitService --> PricingStrategy
```

### 5.3 Factory Pattern — vehicle creation

**Problem:** External input contains a vehicle type string. Construction and validation should not be duplicated in controllers or gate adapters.

**Solution:** A factory maps validated type input to a concrete vehicle object.

Use a factory when concrete vehicle subclasses carry meaningful behaviour or validation. If `Vehicle` is only a data record, an enum-based model may be simpler.

### 5.4 Repository Pattern — persistence boundary

**Problem:** Domain/application logic should not depend directly on SQL, JPA, or an in-memory map.

**Solution:** Define repository interfaces and implement them using JPA, JDBC, or in-memory adapters.

### 5.5 Dependency Injection / Dependency Inversion

**Problem:** Services should not instantiate strategies, repositories, or payment providers directly.

**Solution:** Constructor-inject interfaces. This supports testing and configuration.

### 5.6 State Pattern — ticket lifecycle (optional)

**Problem:** A ticket has valid and invalid transitions. A collection of boolean flags becomes difficult to reason about.

**Initial solution:** Use a `TicketStatus` enum and enforce transitions in `ParkingTicket`.

**When to use full State pattern:** When each state develops substantial, different behaviour. For a small lifecycle, enum + transition methods is simpler and more maintainable.

### 5.7 Facade / Application Service

`ParkingService` and `ExitService` expose use-case-level operations and coordinate repositories, strategies, and domain objects. They act as a simple application facade; do not create a separate Facade class unless multiple subsystems need a stable simplified API.

---

## 6. Detailed Domain Design

### 6.1 Enums

```java
public enum VehicleType {
    MOTORCYCLE,
    CAR,
    TRUCK
}

public enum SpotType {
    MOTORCYCLE,
    COMPACT,
    LARGE
}

public enum SpotStatus {
    AVAILABLE,
    OCCUPIED,
    OUT_OF_SERVICE
}

public enum TicketStatus {
    ACTIVE,
    PAYMENT_PENDING,
    PAID,
    CLOSED,
    LOST
}

public enum PaymentStatus {
    INITIATED,
    SUCCESS,
    FAILED
}
```

### 6.2 Vehicle hierarchy

```java
public abstract class Vehicle {
    private final String registrationNumber;
    private final VehicleType type;

    protected Vehicle(String registrationNumber, VehicleType type) {
        if (registrationNumber == null || registrationNumber.isBlank()) {
            throw new IllegalArgumentException("Registration number is required");
        }
        this.registrationNumber = registrationNumber.trim().toUpperCase();
        this.type = type;
    }

    public String getRegistrationNumber() {
        return registrationNumber;
    }

    public VehicleType getType() {
        return type;
    }
}

public final class Motorcycle extends Vehicle {
    public Motorcycle(String registrationNumber) {
        super(registrationNumber, VehicleType.MOTORCYCLE);
    }
}

public final class Car extends Vehicle {
    public Car(String registrationNumber) {
        super(registrationNumber, VehicleType.CAR);
    }
}

public final class Truck extends Vehicle {
    public Truck(String registrationNumber) {
        super(registrationNumber, VehicleType.TRUCK);
    }
}
```

**Design choice:** The base class holds common identity and type. Concrete subclasses make the model explicit. If vehicle-specific behaviour never appears, replace the hierarchy with a `Vehicle` record containing `VehicleType`; avoid inheritance without a behavioural need.

### 6.3 Vehicle factory

```java
public final class VehicleFactory {
    private VehicleFactory() {}

    public static Vehicle create(String registrationNumber, VehicleType type) {
        return switch (type) {
            case MOTORCYCLE -> new Motorcycle(registrationNumber);
            case CAR -> new Car(registrationNumber);
            case TRUCK -> new Truck(registrationNumber);
        };
    }
}
```

### 6.4 Spot compatibility

```java
public final class SpotCompatibility {
    private static final Map<VehicleType, Set<SpotType>> COMPATIBILITY = Map.of(
        VehicleType.MOTORCYCLE,
        Set.of(SpotType.MOTORCYCLE, SpotType.COMPACT, SpotType.LARGE),

        VehicleType.CAR,
        Set.of(SpotType.COMPACT, SpotType.LARGE),

        VehicleType.TRUCK,
        Set.of(SpotType.LARGE)
    );

    private SpotCompatibility() {}

    public static boolean supports(SpotType spotType, VehicleType vehicleType) {
        return COMPATIBILITY.getOrDefault(vehicleType, Set.of()).contains(spotType);
    }
}
```

**Why centralize this rule?** Without a single compatibility policy, entry logic, availability logic, and reporting can disagree about which spot types support a vehicle.

### 6.5 ParkingSpot entity

```java
public class ParkingSpot {
    private final String id;
    private final SpotType type;
    private SpotStatus status;
    private String parkedVehicleRegistration;

    public ParkingSpot(String id, SpotType type) {
        this.id = Objects.requireNonNull(id);
        this.type = Objects.requireNonNull(type);
        this.status = SpotStatus.AVAILABLE;
    }

    public synchronized boolean reserve(Vehicle vehicle) {
        Objects.requireNonNull(vehicle);

        if (status != SpotStatus.AVAILABLE) {
            return false;
        }
        if (!SpotCompatibility.supports(type, vehicle.getType())) {
            return false;
        }

        // Update the spot as one synchronized state transition.
        this.parkedVehicleRegistration = vehicle.getRegistrationNumber();
        this.status = SpotStatus.OCCUPIED;
        return true;
    }

    public synchronized void release(String registrationNumber) {
        if (status != SpotStatus.OCCUPIED) {
            throw new IllegalStateException("Spot is not occupied");
        }
        if (!Objects.equals(parkedVehicleRegistration, registrationNumber)) {
            throw new IllegalStateException("Vehicle does not own this spot");
        }

        this.parkedVehicleRegistration = null;
        this.status = SpotStatus.AVAILABLE;
    }

    public String getId() { return id; }
    public SpotType getType() { return type; }
    public synchronized SpotStatus getStatus() { return status; }
}
```

**Concurrency note:** `synchronized` protects this in-memory object only inside one JVM. It does not protect two application instances. In production, use a database atomic update/row lock (see Section 13).

### 6.6 ParkingFloor and ParkingLot

```java
public class ParkingFloor {
    private final String id;
    private final int floorNumber;
    private final List<ParkingSpot> spots;

    public ParkingFloor(String id, int floorNumber, List<ParkingSpot> spots) {
        this.id = Objects.requireNonNull(id);
        this.floorNumber = floorNumber;
        this.spots = new ArrayList<>(spots);
    }

    public String getId() { return id; }
    public int getFloorNumber() { return floorNumber; }
    public List<ParkingSpot> getSpots() { return Collections.unmodifiableList(spots); }
}

public class ParkingLot {
    private final String id;
    private final String name;
    private final List<ParkingFloor> floors;

    public ParkingLot(String id, String name, List<ParkingFloor> floors) {
        this.id = Objects.requireNonNull(id);
        this.name = Objects.requireNonNull(name);
        this.floors = List.copyOf(floors);
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public List<ParkingFloor> getFloors() { return floors; }
}
```

**Design choice:** The collections are defensively copied so callers cannot mutate the lot's structure after construction. Spot state is changed through spot methods, not by replacing the floor's collection.

### 6.7 ParkingTicket entity

```java
public class ParkingTicket {
    private final String id;
    private final String vehicleRegistration;
    private final VehicleType vehicleType;
    private final String spotId;
    private final String floorId;
    private final String entryGateId;
    private final Instant entryTime;

    private Instant exitTime;
    private BigDecimal amount;
    private TicketStatus status;

    public ParkingTicket(
        String id,
        Vehicle vehicle,
        ParkingSpot spot,
        String floorId,
        String entryGateId,
        Instant entryTime
    ) {
        this.id = Objects.requireNonNull(id);
        this.vehicleRegistration = vehicle.getRegistrationNumber();
        this.vehicleType = vehicle.getType();
        this.spotId = spot.getId();
        this.floorId = Objects.requireNonNull(floorId);
        this.entryGateId = Objects.requireNonNull(entryGateId);
        this.entryTime = Objects.requireNonNull(entryTime);
        this.status = TicketStatus.ACTIVE;
    }

    public void markPaymentPending() {
        requireStatus(TicketStatus.ACTIVE);
        status = TicketStatus.PAYMENT_PENDING;
    }

    public void paymentFailed() {
        requireStatus(TicketStatus.PAYMENT_PENDING);
        status = TicketStatus.ACTIVE;
    }

    public void markPaid(BigDecimal amount) {
        requireStatus(TicketStatus.PAYMENT_PENDING);
        if (amount == null || amount.signum() < 0) {
            throw new IllegalArgumentException("Invalid payment amount");
        }
        this.amount = amount;
        this.status = TicketStatus.PAID;
    }

    public void close(Instant exitTime) {
        requireStatus(TicketStatus.PAID);
        if (exitTime.isBefore(entryTime)) {
            throw new IllegalArgumentException("Exit time cannot be before entry time");
        }
        this.exitTime = exitTime;
        this.status = TicketStatus.CLOSED;
    }

    private void requireStatus(TicketStatus expected) {
        if (status != expected) {
            throw new IllegalStateException(
                "Expected " + expected + " but ticket is " + status
            );
        }
    }

    public String getId() { return id; }
    public String getVehicleRegistration() { return vehicleRegistration; }
    public String getSpotId() { return spotId; }
    public String getFloorId() { return floorId; }
    public Instant getEntryTime() { return entryTime; }
    public TicketStatus getStatus() { return status; }
}
```

**Design choice:** The ticket stores spot/floor identifiers and vehicle snapshot fields rather than depending on mutable object references. This makes persistence and historical audit easier. A richer domain model can retain references through aggregate loading.

### 6.8 Payment model

```java
public record Payment(
    String id,
    String ticketId,
    BigDecimal amount,
    PaymentStatus status,
    String providerReference,
    Instant createdAt
) {}

public record PaymentResult(
    boolean successful,
    String providerReference,
    String failureReason
) {}
```

**Important:** Payment is a separate entity because a ticket may have multiple attempts. Do not overwrite failed payment attempts; retain them for audit and reconciliation.

---

## 7. Strategy Implementations

### 7.1 Spot allocation strategy

```java
public interface SpotAllocationStrategy {
    Optional<ParkingSpot> findSpot(Vehicle vehicle, List<ParkingFloor> floors);
}
```

```java
public final class LowestFloorFirstStrategy implements SpotAllocationStrategy {
    @Override
    public Optional<ParkingSpot> findSpot(
        Vehicle vehicle,
        List<ParkingFloor> floors
    ) {
        // Sort floors once for deterministic allocation order.
        return floors.stream()
            .sorted(Comparator.comparingInt(ParkingFloor::getFloorNumber))
            .flatMap(floor -> floor.getSpots().stream())
            .filter(spot -> spot.getStatus() == SpotStatus.AVAILABLE)
            .filter(spot -> SpotCompatibility.supports(spot.getType(), vehicle.getType()))
            .findFirst();
    }
}
```

**Complexity:** This implementation scans up to `S` spots and sorts `F` floors: `O(F log F + S)`. If floors are already stored in sorted order, remove the sort for `O(S)`. For a large facility, maintain indexes/queues by spot type and floor.

### 7.2 Pricing strategy

```java
public interface PricingStrategy {
    BigDecimal calculate(ParkingTicket ticket, Instant exitTime);
}
```

```java
public final class HourlyPricingStrategy implements PricingStrategy {
    private final Map<VehicleType, BigDecimal> hourlyRates;

    public HourlyPricingStrategy(Map<VehicleType, BigDecimal> hourlyRates) {
        this.hourlyRates = Map.copyOf(hourlyRates);
    }

    @Override
    public BigDecimal calculate(ParkingTicket ticket, Instant exitTime) {
        long elapsedSeconds = Duration.between(ticket.getEntryTime(), exitTime).getSeconds();

        if (elapsedSeconds < 0) {
            throw new IllegalArgumentException("Exit time is before entry time");
        }

        // Any partial hour is charged as a complete hour.
        long billableHours = Math.max(1, (elapsedSeconds + 3599) / 3600);

        BigDecimal rate = Objects.requireNonNull(hourlyRates.get(ticketVehicleType(ticket)));
        return rate.multiply(BigDecimal.valueOf(billableHours))
                   .setScale(2, RoundingMode.HALF_UP);
    }

    // In a production model expose vehicle type on the ticket or load it from the ticket snapshot.
    private VehicleType ticketVehicleType(ParkingTicket ticket) {
        return ticket.getVehicleType();
    }
}
```

> The code above assumes `ParkingTicket#getVehicleType()` is exposed; include that getter in the implementation. A production pricing engine should also define minimum fee, grace period, daily cap, taxes, currency, and rounding rules explicitly.

---

## 8. Repository Interfaces

Repositories isolate persistence technology from application services.

```java
public interface ParkingLotRepository {
    Optional<ParkingLot> findById(String lotId);
}

public interface ParkingSpotRepository {
    Optional<ParkingSpot> findAvailableCompatibleSpot(
        String lotId,
        VehicleType vehicleType
    );

    boolean reserveIfAvailable(String spotId, String vehicleRegistration);

    void release(String spotId, String vehicleRegistration);

    Map<SpotType, Long> countAvailableByFloor(String floorId);
}

public interface ParkingTicketRepository {
    Optional<ParkingTicket> findById(String ticketId);

    Optional<ParkingTicket> findActiveByVehicleRegistration(String registration);

    void save(ParkingTicket ticket);

    void saveAndFlush(ParkingTicket ticket);
}

public interface PaymentRepository {
    void save(Payment payment);

    Optional<Payment> findByProviderReference(String providerReference);
}
```

**Why `reserveIfAvailable` returns a boolean:** The database decides the winner in a concurrent race. The application must not assume that a spot found moments earlier is still available.

---

## 9. Entry Workflow

### 9.1 Sequence diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","actorBkg":"#DCFCE7","actorBorder":"#16A34A","actorTextColor":"#14532D","signalColor":"#7C3AED","signalTextColor":"#312E81","noteBkgColor":"#FCE7F3","noteTextColor":"#831843"}}}%%
sequenceDiagram
    autonumber
    actor Driver
    participant Gate as Entry Gate
    participant Service as ParkingService
    participant TicketRepo as Ticket Repository
    participant Allocator as Allocation Strategy
    participant SpotRepo as Spot Repository

    Driver->>Gate: Present vehicle details
    Gate->>Service: park(lotId, vehicle, gateId)
    Service->>TicketRepo: findActiveByVehicle(registration)
    alt Active ticket exists
        TicketRepo-->>Service: Existing ticket
        Service-->>Gate: Reject duplicate entry
    else No active ticket
        Service->>Allocator: findSpot(vehicle, floors)
        Allocator-->>Service: Candidate spot
        Service->>SpotRepo: reserveIfAvailable(spotId, registration)
        alt Reservation succeeds
            Service->>TicketRepo: save(ticket)
            TicketRepo-->>Service: persisted ticket
            Service-->>Gate: EntryResult(ticket)
            Gate-->>Driver: Display/print ticket
        else Reservation lost race
            Service-->>Gate: Retry or no spot available
        end
    end
```

### 9.2 Entry result

```java
public record EntryResult(
    String ticketId,
    String spotId,
    String floorId,
    Instant entryTime
) {}
```

### 9.3 ParkingService

```java
public class ParkingService {
    private final ParkingLotRepository lotRepository;
    private final ParkingTicketRepository ticketRepository;
    private final ParkingSpotRepository spotRepository;
    private final SpotAllocationStrategy allocationStrategy;
    private final Clock clock;
    private final IdGenerator idGenerator;

    public ParkingService(
        ParkingLotRepository lotRepository,
        ParkingTicketRepository ticketRepository,
        ParkingSpotRepository spotRepository,
        SpotAllocationStrategy allocationStrategy,
        Clock clock,
        IdGenerator idGenerator
    ) {
        this.lotRepository = lotRepository;
        this.ticketRepository = ticketRepository;
        this.spotRepository = spotRepository;
        this.allocationStrategy = allocationStrategy;
        this.clock = clock;
        this.idGenerator = idGenerator;
    }

    public EntryResult park(
        String lotId,
        Vehicle vehicle,
        String entryGateId
    ) {
        // Prevent the same vehicle from obtaining multiple active tickets.
        ticketRepository.findActiveByVehicleRegistration(vehicle.getRegistrationNumber())
            .ifPresent(ticket -> {
                throw new IllegalStateException("Vehicle is already parked: " + ticket.getId());
            });

        ParkingLot lot = lotRepository.findById(lotId)
            .orElseThrow(() -> new NoSuchElementException("Parking lot not found"));

        ParkingSpot candidate = allocationStrategy.findSpot(vehicle, lot.getFloors())
            .orElseThrow(() -> new IllegalStateException("No compatible spot available"));

        // This is an atomic conditional DB operation in a multi-instance deployment.
        boolean reserved = spotRepository.reserveIfAvailable(
            candidate.getId(),
            vehicle.getRegistrationNumber()
        );

        if (!reserved) {
            throw new IllegalStateException("Spot was taken concurrently; retry allocation");
        }

        Instant now = clock.instant();
        ParkingFloor floor = lot.getFloors().stream()
            .filter(f -> f.getSpots().stream().anyMatch(s -> s.getId().equals(candidate.getId())))
            .findFirst()
            .orElseThrow();

        ParkingTicket ticket = new ParkingTicket(
            idGenerator.nextId(), vehicle, candidate, floor.getId(), entryGateId, now
        );

        try {
            ticketRepository.saveAndFlush(ticket);
        } catch (RuntimeException exception) {
            // In the real implementation, reservation and ticket insert belong
            // in the same DB transaction so rollback releases the reservation.
            throw exception;
        }

        return new EntryResult(ticket.getId(), candidate.getId(), floor.getId(), now);
    }
}
```

**Production transaction boundary:** Annotate the application method with `@Transactional` when using Spring and ensure spot reservation and ticket insertion use the same database transaction. Do not call a remote service inside this transaction.

**Duplicate-ticket race:** A pre-check alone is not enough. Add a database constraint that allows only one active ticket per vehicle (for example, a partial unique index in PostgreSQL) or use a dedicated active-parking table with a unique registration key.

---

## 10. Exit, Pricing, and Payment Workflow

### 10.1 Exit sequence diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DCFCE7","primaryTextColor":"#14532D","primaryBorderColor":"#16A34A","lineColor":"#64748B","actorBkg":"#DBEAFE","actorBorder":"#2563EB","actorTextColor":"#172554","signalColor":"#7C3AED","signalTextColor":"#312E81","noteBkgColor":"#FCE7F3","noteTextColor":"#831843"}}}%%
sequenceDiagram
    autonumber
    actor Driver
    participant Gate as Exit Gate
    participant Exit as ExitService
    participant TicketRepo as Ticket Repository
    participant Pricing as Pricing Strategy
    participant Gateway as Payment Gateway
    participant PaymentRepo as Payment Repository
    participant SpotRepo as Spot Repository

    Driver->>Gate: Present ticket
    Gate->>Exit: checkout(ticketId)
    Exit->>TicketRepo: findById(ticketId)
    TicketRepo-->>Exit: Active ticket
    Exit->>Pricing: calculate(ticket, now)
    Pricing-->>Exit: Amount
    Exit->>TicketRepo: mark payment pending
    Exit->>Gateway: charge(ticketId, amount)
    alt Payment succeeds
        Gateway-->>Exit: Success + provider reference
        Exit->>PaymentRepo: save successful payment
        Exit->>TicketRepo: mark paid and close
        Exit->>SpotRepo: release(spotId, registration)
        Exit-->>Gate: Exit approved
        Gate-->>Driver: Open barrier
    else Payment fails
        Gateway-->>Exit: Failure
        Exit->>PaymentRepo: save failed attempt
        Exit->>TicketRepo: return ticket to ACTIVE
        Exit-->>Gate: Payment failed
        Gate-->>Driver: Retry payment
    end
```

### 10.2 Payment gateway abstraction

```java
public interface PaymentGateway {
    PaymentResult charge(String idempotencyKey, BigDecimal amount);
}
```

The idempotency key prevents duplicate charges when the client retries after a timeout.

### 10.3 ExitService (application-level pseudocode)

```java
public class ExitService {
    private final ParkingTicketRepository ticketRepository;
    private final ParkingSpotRepository spotRepository;
    private final PaymentRepository paymentRepository;
    private final PricingStrategy pricingStrategy;
    private final PaymentGateway paymentGateway;
    private final Clock clock;
    private final IdGenerator idGenerator;

    public ExitService(
        ParkingTicketRepository ticketRepository,
        ParkingSpotRepository spotRepository,
        PaymentRepository paymentRepository,
        PricingStrategy pricingStrategy,
        PaymentGateway paymentGateway,
        Clock clock,
        IdGenerator idGenerator
    ) {
        this.ticketRepository = ticketRepository;
        this.spotRepository = spotRepository;
        this.paymentRepository = paymentRepository;
        this.pricingStrategy = pricingStrategy;
        this.paymentGateway = paymentGateway;
        this.clock = clock;
        this.idGenerator = idGenerator;
    }

    public BigDecimal checkout(String ticketId) {
        ParkingTicket ticket = ticketRepository.findById(ticketId)
            .orElseThrow(() -> new NoSuchElementException("Ticket not found"));

        if (ticket.getStatus() != TicketStatus.ACTIVE) {
            throw new IllegalStateException("Ticket is not active");
        }

        Instant now = clock.instant();
        BigDecimal amount = pricingStrategy.calculate(ticket, now);

        ticket.markPaymentPending();
        ticketRepository.saveAndFlush(ticket);

        // Do not hold a DB transaction open while calling the external provider.
        PaymentResult result = paymentGateway.charge(ticketId, amount);

        Payment payment = new Payment(
            idGenerator.nextId(),
            ticketId,
            amount,
            result.successful() ? PaymentStatus.SUCCESS : PaymentStatus.FAILED,
            result.providerReference(),
            now
        );
        paymentRepository.save(payment);

        if (!result.successful()) {
            ticket.paymentFailed();
            ticketRepository.saveAndFlush(ticket);
            throw new IllegalStateException("Payment failed: " + result.failureReason());
        }

        ticket.markPaid(amount);
        ticket.close(clock.instant());
        ticketRepository.saveAndFlush(ticket);

        // Release only after confirmed successful payment.
        spotRepository.release(ticket.getSpotId(), ticket.getVehicleRegistration());
        return amount;
    }
}
```

> **Important production caveat:** This simplified method illustrates the flow, not a complete distributed transaction. If the payment provider succeeds but the application crashes before recording success, the next request must reconcile using the provider's idempotency key/reference. Use a durable payment-attempt record, provider webhooks/reconciliation, and transactional state transitions. Ensure ticket close and spot release happen in one database transaction.

---

## 11. Database Design (ERD)

Use normalized tables for core entities and preserve payment attempts independently.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#DCFCE7","tertiaryColor":"#FCE7F3","fontFamily":"Arial"}}}%%
erDiagram
    PARKING_LOT {
        varchar id PK
        varchar name
        varchar address
        varchar status
        timestamp created_at
    }

    PARKING_FLOOR {
        varchar id PK
        varchar parking_lot_id FK
        int floor_number
        varchar status
    }

    PARKING_SPOT {
        varchar id PK
        varchar floor_id FK
        varchar spot_number
        varchar spot_type
        varchar status
        varchar occupied_vehicle_registration
        bigint version
    }

    VEHICLE {
        varchar registration_number PK
        varchar vehicle_type
        timestamp created_at
    }

    PARKING_TICKET {
        varchar id PK
        varchar vehicle_registration FK
        varchar spot_id FK
        varchar entry_gate_id
        timestamp entry_time
        timestamp exit_time
        numeric amount
        varchar status
        bigint version
    }

    PAYMENT {
        varchar id PK
        varchar ticket_id FK
        numeric amount
        varchar status
        varchar provider_reference
        varchar idempotency_key
        timestamp created_at
    }

    PARKING_LOT ||--|{ PARKING_FLOOR : contains
    PARKING_FLOOR ||--o{ PARKING_SPOT : contains
    VEHICLE ||--o{ PARKING_TICKET : receives
    PARKING_SPOT ||--o{ PARKING_TICKET : assigned_to
    PARKING_TICKET ||--o{ PAYMENT : has_attempts
```

### 11.1 Table design considerations

- `PARKING_SPOT.status` is the current operational state.
- `PARKING_TICKET` is the historical parking session.
- `PAYMENT` stores every attempt, including failures.
- `version` supports optimistic locking where appropriate.
- `occupied_vehicle_registration` is a denormalized current-occupancy reference; it can be omitted if current occupancy is derived from active tickets, but retaining it can make atomic reservation/release simpler.
- Keep ticket snapshots such as vehicle type, rate plan, and currency if historical billing must remain explainable after configuration changes.

### 11.2 PostgreSQL DDL sketch

```sql
CREATE TABLE parking_lot (
    id          VARCHAR(64) PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    address     TEXT,
    status      VARCHAR(30) NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE parking_floor (
    id              VARCHAR(64) PRIMARY KEY,
    parking_lot_id  VARCHAR(64) NOT NULL REFERENCES parking_lot(id),
    floor_number    INT NOT NULL,
    status          VARCHAR(30) NOT NULL,
    UNIQUE (parking_lot_id, floor_number)
);

CREATE TABLE parking_spot (
    id                              VARCHAR(64) PRIMARY KEY,
    floor_id                        VARCHAR(64) NOT NULL REFERENCES parking_floor(id),
    spot_number                     VARCHAR(30) NOT NULL,
    spot_type                       VARCHAR(30) NOT NULL,
    status                          VARCHAR(30) NOT NULL,
    occupied_vehicle_registration   VARCHAR(30),
    version                         BIGINT NOT NULL DEFAULT 0,
    UNIQUE (floor_id, spot_number)
);

CREATE TABLE vehicle (
    registration_number VARCHAR(30) PRIMARY KEY,
    vehicle_type         VARCHAR(30) NOT NULL,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE parking_ticket (
    id                  VARCHAR(64) PRIMARY KEY,
    vehicle_registration VARCHAR(30) NOT NULL REFERENCES vehicle(registration_number),
    spot_id             VARCHAR(64) NOT NULL REFERENCES parking_spot(id),
    entry_gate_id       VARCHAR(64) NOT NULL,
    entry_time          TIMESTAMPTZ NOT NULL,
    exit_time           TIMESTAMPTZ,
    amount              NUMERIC(12, 2),
    status              VARCHAR(30) NOT NULL,
    version             BIGINT NOT NULL DEFAULT 0
);

CREATE TABLE payment (
    id                  VARCHAR(64) PRIMARY KEY,
    ticket_id           VARCHAR(64) NOT NULL REFERENCES parking_ticket(id),
    amount              NUMERIC(12, 2) NOT NULL,
    status              VARCHAR(30) NOT NULL,
    provider_reference  VARCHAR(120),
    idempotency_key     VARCHAR(120) NOT NULL UNIQUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- PostgreSQL partial unique index: one active parking session per vehicle.
CREATE UNIQUE INDEX uq_active_ticket_vehicle
    ON parking_ticket(vehicle_registration)
    WHERE status IN ('ACTIVE', 'PAYMENT_PENDING', 'PAID');
```

**Note:** If a ticket is marked `CLOSED`, it no longer participates in the partial unique index. Confirm the state set against the exact exit workflow and any grace/retry states.

---

## 12. Availability and Allocation Optimization

### 12.1 Naive approach

Scan all spots on every entry request.

- Time complexity: `O(S)` per allocation, where `S` is total spots.
- Easy to implement.
- Fine for a small parking lot.
- Becomes expensive for large facilities and high arrival rates.

### 12.2 Indexed approach

Maintain available spot IDs by floor and type:

```text
Map<FloorId, Map<SpotType, OrderedSet<SpotId>>>
```

For a car, search `COMPACT` then `LARGE`, according to business preference. For a motorcycle, search `MOTORCYCLE`, then `COMPACT`, then `LARGE`.

- Typical candidate lookup: close to `O(1)` for a hash-based index plus the cost of selecting a candidate.
- Updates occur on reserve/release.
- The index is a cache/projection, not the source of truth.
- Always confirm reservation atomically in the database.

### 12.3 Availability counters

Maintain counters per floor and spot type, updated in the same transaction as spot state:

```text
(floor_id, spot_type) -> available_count
```

This makes dashboard reads inexpensive. Rebuild counters from `PARKING_SPOT` if a reconciliation job detects drift.

---

## 13. Concurrency and Consistency — Senior-Level Discussion

This is one of the most important parts of the interview.

### 13.1 The race condition

Two gates may read the same spot as available at nearly the same time:

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FCE7F3","primaryTextColor":"#831843","primaryBorderColor":"#DB2777","lineColor":"#64748B","actorBkg":"#DBEAFE","actorBorder":"#2563EB","actorTextColor":"#172554","signalColor":"#7C3AED"}}}%%
sequenceDiagram
    participant A as Entry Gate A
    participant B as Entry Gate B
    participant DB as Database
    A->>DB: Read spot S1 = AVAILABLE
    B->>DB: Read spot S1 = AVAILABLE
    A->>DB: Reserve S1
    B->>DB: Reserve S1
    Note over A,DB: Without an atomic condition, both may believe they won.
```

### 13.2 Correct atomic reservation

Use a conditional update:

```sql
UPDATE parking_spot
SET status = 'OCCUPIED',
    occupied_vehicle_registration = :registration,
    version = version + 1
WHERE id = :spot_id
  AND status = 'AVAILABLE';
```

Then inspect the affected row count:

- `1` row updated: reservation succeeded.
- `0` rows updated: another request won, or the spot is unavailable.

The update itself is the synchronization point. Do not rely only on `synchronized`, `ReentrantLock`, or an in-memory collection in a horizontally scaled service.

### 13.3 Transaction boundary for entry

Within one DB transaction:

1. Validate no active ticket exists (backed by a unique constraint).
2. Reserve a spot using conditional update.
3. Insert the ticket.
4. Commit.

If ticket insertion fails, the reservation update rolls back.

### 13.4 Transaction boundary for exit

External payment cannot participate in a normal database transaction. Use a durable workflow:

1. In a short DB transaction, create a payment attempt and move ticket to `PAYMENT_PENDING`.
2. Call the payment provider using a stable idempotency key.
3. Persist provider outcome.
4. In a new DB transaction, on success mark ticket paid/closed and release spot.
5. On failure, return ticket to `ACTIVE` and retain the failed payment attempt.
6. If provider outcome is unknown (timeout), do not assume failure; query/reconcile the provider using the idempotency key.

### 13.5 State machine

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#DBEAFE","primaryTextColor":"#172554","primaryBorderColor":"#2563EB","lineColor":"#64748B","secondaryColor":"#DCFCE7","tertiaryColor":"#FCE7F3"}}}%%
stateDiagram-v2
    [*] --> ACTIVE: Entry committed
    ACTIVE --> PAYMENT_PENDING: Checkout started
    PAYMENT_PENDING --> ACTIVE: Payment failed
    PAYMENT_PENDING --> PAID: Payment confirmed
    PAID --> CLOSED: Spot released / exit completed
    ACTIVE --> LOST: Lost ticket declared
    LOST --> PAYMENT_PENDING: Lost-ticket checkout
    CLOSED --> [*]
```

---

## 14. Important Edge Cases

| Scenario | Expected handling |
|---|---|
| No compatible spot | Reject entry with a clear no-capacity result. |
| Two vehicles compete for one spot | One atomic reservation succeeds; the other retries allocation. |
| Same vehicle enters twice | Unique active-ticket constraint rejects duplicate. |
| Ticket ID does not exist | Reject checkout; do not release any spot. |
| Ticket already closed | Return already-closed result; do not charge again. |
| Payment declined | Retain spot and active ticket; allow retry. |
| Payment provider timeout | Mark outcome unknown/pending; reconcile using idempotency key. |
| Application crashes after payment success | Reconcile provider transaction and complete ticket closure idempotently. |
| Spot becomes out of service | Do not allocate it; if occupied, follow an operational relocation procedure. |
| Exit timestamp earlier than entry | Reject as invalid clock/data condition. |
| Lost ticket | Apply configured lost-ticket policy and record audit details. |
| Manual spot release | Require privileged operation and audit trail; never silently mutate occupancy. |
| Vehicle registration normalization | Normalize case/whitespace consistently before uniqueness checks. |

---

## 15. API Design

Example REST endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/v1/lots/{lotId}/entries` | Park a vehicle |
| `GET` | `/api/v1/tickets/{ticketId}` | Get ticket details |
| `POST` | `/api/v1/tickets/{ticketId}/checkout` | Start checkout/payment |
| `GET` | `/api/v1/lots/{lotId}/availability` | Get lot availability |
| `GET` | `/api/v1/floors/{floorId}/availability` | Get floor availability |
| `POST` | `/api/v1/payments/{paymentId}/reconcile` | Trigger payment reconciliation |
| `POST` | `/api/v1/spots/{spotId}/maintenance` | Mark spot out of service (admin) |

### 15.1 Example entry request

```json
{
  "registrationNumber": "KA01AB1234",
  "vehicleType": "CAR",
  "entryGateId": "ENTRY-01"
}
```

### 15.2 Example entry response

```json
{
  "ticketId": "TKT-10001",
  "spotId": "F1-C-023",
  "floorId": "FLOOR-1",
  "entryTime": "2026-12-09T10:30:00Z",
  "status": "ACTIVE"
}
```

### 15.3 Example availability response

```json
{
  "lotId": "LOT-01",
  "floors": [
    {
      "floorId": "FLOOR-1",
      "availableByType": {
        "MOTORCYCLE": 12,
        "COMPACT": 24,
        "LARGE": 4
      }
    }
  ]
}
```

---

## 16. Complexity Analysis

Let:

- `F` = number of floors.
- `S` = total number of spots.
- `T` = number of active/historical tickets.
- `A` = number of available spots in the relevant compatibility class.

| Operation | Basic scan implementation | Indexed implementation |
|---|---:|---:|
| Find a compatible spot | `O(F log F + S)` if floors sorted per request | Expected near `O(1)` candidate lookup, plus atomic DB reservation |
| Reserve a spot | `O(1)` in-memory state change | `O(1)` indexed conditional update |
| Release a spot | `O(1)` | `O(1)` update + index insertion |
| Read availability | `O(S)` if counting every spot | `O(1)` counter lookup per group |
| Find active ticket by vehicle | `O(T)` without index | `O(log T)` B-tree lookup |
| Ticket lookup by ID | `O(1)` average in hash map | `O(log T)` B-tree lookup |

**Interview point:** Big-O for the in-memory algorithm is not the full production latency. Database round trips, lock contention, index selectivity, and payment-provider latency usually dominate.

---

## 17. Testing Strategy

### 17.1 Unit tests

- Vehicle factory creates the correct type.
- Compatibility matrix allows/rejects expected combinations.
- Spot cannot be reserved twice.
- Wrong vehicle cannot release a spot.
- Pricing rounds partial hours according to policy.
- Ticket rejects invalid state transitions.
- Payment failure leaves ticket active and spot occupied.

### 17.2 Concurrency tests

Run many parallel attempts against a small number of spots.

Assertions:

- A spot is assigned to no more than one active ticket.
- A vehicle has no more than one active ticket.
- Number of successful entries never exceeds compatible capacity.
- Failed attempts do not leave orphaned reservations.

### 17.3 Integration tests

- Entry reservation + ticket insert roll back together.
- Unique active-ticket constraint rejects concurrent duplicate entry.
- Payment provider timeout is reconciled safely.
- Successful checkout closes ticket and releases spot atomically.

### 17.4 Example JUnit test

```java
class ParkingSpotTest {
    @Test
    void shouldNotAllowTwoVehiclesToReserveSameSpot() {
        ParkingSpot spot = new ParkingSpot("S-1", SpotType.COMPACT);

        Vehicle first = new Car("KA01AA1111");
        Vehicle second = new Car("KA01AA2222");

        assertTrue(spot.reserve(first));
        assertFalse(spot.reserve(second));
        assertEquals(SpotStatus.OCCUPIED, spot.getStatus());
    }
}
```

---

## 18. Suggested Package Structure

```text
com.example.parking
├── domain
│   ├── model
│   │   ├── ParkingLot.java
│   │   ├── ParkingFloor.java
│   │   ├── ParkingSpot.java
│   │   ├── ParkingTicket.java
│   │   ├── Vehicle.java
│   │   └── Payment.java
│   ├── enums
│   ├── policy
│   │   ├── SpotCompatibility.java
│   │   ├── SpotAllocationStrategy.java
│   │   └── PricingStrategy.java
│   └── exception
├── application
│   ├── ParkingService.java
│   ├── ExitService.java
│   └── AvailabilityService.java
├── port
│   ├── repository
│   └── payment
├── infrastructure
│   ├── persistence
│   ├── payment
│   └── gate
└── api
    ├── controller
    ├── request
    └── response
```

**Dependency direction:** `api -> application -> domain`. Infrastructure implements ports used by the application. The domain must not import Spring, JPA, or payment SDK classes.

---

## 19. What to Improve for a Production-Grade Design

1. **Use database-backed allocation indexes:** Query available compatible spots by lot, floor, and spot type.
2. **Use atomic updates or row locks:** Avoid JVM-only locks for multi-instance deployments.
3. **Use idempotency:** Entry requests and payment attempts should accept idempotency keys.
4. **Use payment reconciliation:** Handle unknown outcomes and provider webhooks.
5. **Persist pricing snapshots:** Store rate plan/version, currency, and fee breakdown on the ticket/payment.
6. **Add audit records:** Track manual overrides, spot maintenance, and operator actions.
7. **Use an outbox for events:** Publish `VehicleParked`, `PaymentCompleted`, and `VehicleExited` reliably.
8. **Add observability:** Metrics for occupancy, allocation failures, payment failures, and checkout latency.
9. **Protect PII:** Registration numbers should be access-controlled and retained only as long as required.
10. **Plan multi-site tenancy:** Add `parking_lot_id` to relevant keys/indexes and enforce tenant scoping.

---

## 20. Interview Follow-Up Questions and Strong Answers

### Q1. Why not put all logic in `ParkingLot`?

Because the lot is an aggregate/domain entity, not an application orchestrator. Entry coordinates duplicate-ticket checks, allocation, persistence, and ticket creation. Pricing and payment are separate concerns. Keeping those workflows in application services gives clearer transaction boundaries and testability.

### Q2. Why use Strategy instead of `switch`?

A switch is acceptable for a tiny, stable set of rules. Strategy is valuable when allocation/pricing policies vary independently, are selected by configuration, or are expected to grow. It avoids modifying the orchestration service for every new policy.

### Q3. Is `synchronized` sufficient?

No. It protects one object in one JVM. Multiple service instances do not share that monitor. Use an atomic conditional SQL update, optimistic locking, or row-level locking.

### Q4. What if payment succeeds but the application crashes?

The provider may have charged the customer while the ticket remains pending. Use a stable idempotency key, persist the payment attempt before calling the provider, and reconcile the provider result after restart/webhook. Never create a second charge just because the client retried.

### Q5. How would you support EV charging spots?

Add spot capabilities (for example, connector type and charging power) or a specialized spot subtype if behaviour differs. Compatibility becomes a policy that evaluates vehicle requirements against spot capabilities. Avoid adding EV-specific checks to every service method.

### Q6. How would you support reservations?

Introduce a `Reservation` aggregate with time interval, vehicle, and reserved spot/category. Allocation must account for overlapping reservation windows. A reservation is not the same as an active parking ticket.

### Q7. How do you avoid overbooking?

Use database constraints and atomic spot reservation. Treat in-memory indexes and availability counters as optimization only. The database commit is authoritative.

### Q8. Should `ParkingSpot` contain the full `Vehicle` object?

For a pure in-memory domain model, it can. In a persisted model, a registration reference or occupancy relation often avoids loading an entire vehicle graph. Choose based on aggregate boundaries and query patterns.

### Q9. Why use `Instant`?

`Instant` represents a UTC timeline point and avoids ambiguous local timestamps. Convert to the facility's time zone only for display or local pricing rules.

### Q10. How would you support different pricing by time of day?

Introduce a pricing policy that evaluates time windows and calendar rules. Persist the applied rate/fee breakdown on checkout so historical charges remain explainable if pricing configuration changes later.

---

## 21. Final Design Summary

- **Core entities:** ParkingLot, ParkingFloor, ParkingSpot, Vehicle, ParkingTicket, Payment.
- **Strategy pattern:** Spot allocation and pricing.
- **Factory pattern:** Vehicle creation at the input boundary.
- **Repository pattern:** Persistence abstraction.
- **Dependency inversion:** Application services depend on interfaces.
- **State management:** Ticket enum with guarded transitions; full State pattern only if state behaviour becomes complex.
- **Concurrency:** Atomic database reservation and unique active-ticket constraint.
- **Payment safety:** Idempotency, durable payment attempts, and reconciliation.
- **Performance:** Indexed available spots and cached/counter-based availability.
- **Maintainability:** Keep domain rules out of controllers and infrastructure adapters.

The most important senior-level design decision is not the class hierarchy. It is ensuring that **spot reservation, ticket lifecycle, and payment outcomes remain consistent under concurrency and failure**.
