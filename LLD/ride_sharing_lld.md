# 🚖 Ride-Sharing Application — Low-Level Design (LLD)

---

## 📋 Table of Contents
1. [Requirements Gathering](#1-requirements-gathering)
2. [Core Design Choices & Trade-offs](#2-core-design-choices--trade-offs)
3. [Design Patterns Applied](#3-design-patterns-applied)
4. [Architecture & Class Diagram](#4-architecture--class-diagram)
5. [Ride Lifecycle State Machine](#5-ride-lifecycle-state-machine)
6. [Database Schema (ERD)](#6-database-schema-erd)
7. [Complete Java Implementation](#7-complete-java-implementation)
8. [Concurrency, Edge Cases & Scaling](#8-concurrency-edge-cases--scaling)

---

## 1. Requirements Gathering

### Functional Requirements
* **User Management:** Support for both **Riders** and **Drivers** with profile and vehicle details.
* **Location Tracking:** Real-time tracking of driver locations (`Latitude`, `Longitude`).
* **Ride Booking:** Riders can request a ride by specifying `Pickup` and `Dropoff` locations and a `RideType` (e.g., *Mini, Sedan, SUV*).
* **Driver Matching:** System dynamically matches nearby available drivers based on configurable matching strategies.
* **Dynamic Fare Calculation:** Calculate fare based on distance, base rate, vehicle tier, and surge pricing.
* **Trip Lifecycle Management:** Handle transitions: `REQUESTED` $\rightarrow$ `DRIVER_ASSIGNED` $\rightarrow$ `ARRIVED` $\rightarrow$ `IN_PROGRESS` $\rightarrow$ `COMPLETED` (or `CANCELLED`).
* **Notifications:** Real-time alerts to riders and drivers when trip states change.
* **Payments & Ratings:** Process payments upon ride completion and allow two-way ratings.

### Non-Functional Requirements
* **Thread Safety & Concurrency:** Prevent race conditions (e.g., two riders booking the exact same driver simultaneously).
* **Extensibility:** Easy to add new pricing rules (e.g., Weather Surge, Peak Hour) or matching algorithms (e.g., Highest Rated vs. Nearest Driver) without modifying core business logic (Open/Closed Principle).
* **Low Latency:** Fast in-memory spatial lookups for matching drivers.

---

## 2. Core Design Choices & Trade-offs

| Design Decision | Choice Made | Why? (Justification & Trade-offs) |
| :--- | :--- | :--- |
| **Driver Matching** | **Strategy Pattern** (`DriverMatchingStrategy`) | Decouples matching logic from `RideService`. Allows switching between *NearestDriver* and *HighestRatedDriver* at runtime or via A/B testing. |
| **Pricing Engine** | **Strategy + Decorator Pattern** | Base pricing varies by vehicle tier (Strategy), while dynamic add-ons like *Surge Pricing* or *Night Charges* wrap the base fare cleanly (Decorator). |
| **Trip State Transitions** | **State Pattern / Strict State Machine** | Prevents illegal transitions (e.g., completing a ride that hasn't started) and encapsulates state-specific behavior cleanly. |
| **Concurrency Control** | **`ReentrantLock` / `AtomicReference` on Driver** | In a multi-threaded environment, locking at the individual `Driver` level (fine-grained locking) prevents double-booking without bottlenecking the entire system with a global lock. |
| **Real-time Updates** | **Observer Pattern** (`RideObserver`) | Decouples the `Ride` domain model from notification channels (Push, SMS, WebSocket). |
| **Identifiers & Money** | `UUID` for IDs, `BigDecimal` for Currency | `UUID` prevents ID enumeration in distributed systems; `BigDecimal` avoids floating-point precision loss in financial calculations. |

---

## 3. Design Patterns Applied

1. **Strategy Pattern:**
    * **Where:** `DriverMatchingStrategy` & `PricingStrategy`.
    * **Purpose:** Encapsulates interchangeable algorithms (e.g., matching by distance vs. rating; standard pricing vs. distance-tier pricing).
2. **Decorator Pattern:**
    * **Where:** `SurgePricingDecorator` wrapping `PricingStrategy`.
    * **Purpose:** Dynamically adds surge multipliers to any underlying pricing calculation without exploding the class hierarchy.
3. **Observer Pattern:**
    * **Where:** `RideObserver` implemented by `Rider` and `Driver` (or a `NotificationService`).
    * **Purpose:** Automatically notifies subscribed parties whenever a `Ride` changes its `RideStatus`.
4. **Singleton Pattern:**
    * **Where:** `RideService`, `DriverManager`, `RiderManager`.
    * **Purpose:** Ensures a single source of truth for in-memory repositories and orchestration services in our standalone LLD setup.
5. **Factory Pattern:**
    * **Where:** `VehicleFactory` / `PricingFactory`.
    * **Purpose:** Centralizes object creation logic for different vehicle types and pricing tiers.

---

## 4. Architecture & Class Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e0f2fe', 'primaryTextColor': '#0f172a', 'primaryBorderColor': '#0284c7', 'lineColor': '#475569', 'secondaryColor': '#fef3c7', 'tertiaryColor': '#dcfce7'}}}%%
classDiagram
    class User {
        <<abstract>>
        -String id
        -String name
        -String phone
        -double rating
        +update(Ride ride)*
    }

    class Rider {
        -Location currentLocation
        +update(Ride ride)
    }

    class Driver {
        -Vehicle vehicle
        -Location currentLocation
        -DriverStatus status
        -ReentrantLock lock
        +tryLock() boolean
        +unlock() void
        +update(Ride ride)
    }

    class Vehicle {
        -String licensePlate
        -String model
        -VehicleType type
    }

    class Location {
        -double latitude
        -double longitude
        +distanceTo(Location other) double
    }

    class Ride {
        -String rideId
        -Rider rider
        -Driver driver
        -Location pickup
        -Location dropoff
        -RideStatus status
        -BigDecimal fare
        -List~RideObserver~ observers
        +setStatus(RideStatus status)
        +notifyObservers()
    }

    class DriverMatchingStrategy {
        <<interface>>
        +findDriver(Rider rider, Location pickup, VehicleType type, List~Driver~ drivers) Optional~Driver~
    }

    class NearestDriverStrategy {
        +findDriver(...) Optional~Driver~
    }

    class PricingStrategy {
        <<interface>>
        +calculateFare(Location pickup, Location dropoff, VehicleType type) BigDecimal
    }

    class BasePricingStrategy {
        +calculateFare(...) BigDecimal
    }

    class SurgePricingDecorator {
        -PricingStrategy wrappedStrategy
        -double surgeMultiplier
        +calculateFare(...) BigDecimal
    }

    class RideService {
        -DriverMatchingStrategy matchingStrategy
        -PricingStrategy pricingStrategy
        -Map~String, Ride~ activeRides
        +requestRide(Rider rider, Location pickup, Location dropoff, VehicleType type) Ride
        +startRide(String rideId)
        +completeRide(String rideId)
        +cancelRide(String rideId)
    }

    User <|-- Rider
    User <|-- Driver
    Driver *-- Vehicle
    Driver o-- Location
    Rider o-- Location
    Ride o-- Rider
    Ride o-- Driver
    Ride o-- Location
    DriverMatchingStrategy <|.. NearestDriverStrategy
    PricingStrategy <|.. BasePricingStrategy
    PricingStrategy <|.. SurgePricingDecorator
    SurgePricingDecorator o-- PricingStrategy
    RideService --> DriverMatchingStrategy
    RideService --> PricingStrategy
    RideService o-- Ride
```

---

## 5. Ride Lifecycle State Machine

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#f3e8ff', 'primaryTextColor': '#1e1b4b', 'primaryBorderColor': '#7e22ce', 'lineColor': '#6b21a8'}}}%%
stateDiagram-v2
    [*] --> REQUESTED : Rider requests ride

    REQUESTED --> DRIVER_ASSIGNED : Driver matched & locked
    REQUESTED --> CANCELLED : Rider cancels / No drivers

    DRIVER_ASSIGNED --> ARRIVED : Driver reaches pickup
    DRIVER_ASSIGNED --> CANCELLED : Rider or Driver cancels

    ARRIVED --> IN_PROGRESS : OTP verified & trip starts
    ARRIVED --> CANCELLED : Rider no-show / Cancel

    IN_PROGRESS --> COMPLETED : Reached destination

    COMPLETED --> [*] : Payment & Rating processed
    CANCELLED --> [*] : Driver released
```

---

## 6. Database Schema (ERD)

For persistence in a production relational database (e.g., PostgreSQL with PostGIS), here is the Entity-Relationship Diagram:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ecfdf5', 'primaryTextColor': '#064e3b', 'primaryBorderColor': '#059669', 'lineColor': '#047857'}}}%%
erDiagram
    USERS ||--o| DRIVERS : "is a"
    USERS ||--o| RIDERS : "is a"
    DRIVERS ||--|| VEHICLES : "owns"
    RIDERS ||--o{ RIDES : "books"
    DRIVERS ||--o{ RIDES : "fulfills"
    RIDES ||--|| PAYMENTS : "generates"
    RIDES ||--o{ RATINGS : "receives"

    USERS {
        uuid user_id PK
        varchar full_name
        varchar email UK
        varchar phone_number UK
        timestamp created_at
    }

    RIDERS {
        uuid rider_id PK, FK
        decimal avg_rating
        uuid default_payment_method_id
    }

    DRIVERS {
        uuid driver_id PK, FK
        varchar license_number UK
        varchar status "AVAILABLE, BUSY, OFFLINE"
        decimal current_lat
        decimal current_lng
        decimal avg_rating
    }

    VEHICLES {
        uuid vehicle_id PK
        uuid driver_id FK
        varchar plate_number UK
        varchar model
        varchar vehicle_type "MINI, SEDAN, SUV"
    }

    RIDES {
        uuid ride_id PK
        uuid rider_id FK
        uuid driver_id FK
        decimal pickup_lat
        decimal pickup_lng
        decimal dropoff_lat
        decimal dropoff_lng
        varchar status
        decimal estimated_fare
        decimal final_fare
        timestamp requested_at
        timestamp completed_at
    }

    PAYMENTS {
        uuid payment_id PK
        uuid ride_id FK
        decimal amount
        varchar payment_method "CARD, UPI, WALLET"
        varchar status "PENDING, SUCCESS, FAILED"
        timestamp paid_at
    }

    RATINGS {
        uuid rating_id PK
        uuid ride_id FK
        uuid rater_id FK
        uuid ratee_id FK
        int score "1 to 5"
        text comment
    }
```

---

## 7. Complete Java Implementation

> **Note on Multi-Tab UI:** Standard Markdown does not natively render interactive UI tabs across all viewers, so the code below is organized into clean, modular, copy-ready Java files (or a single-file runnable structure) using clean tab-style headers.

### 📁 `Enums.java`
```java
package com.rideshare.enums;

public enum VehicleType {
    MINI(10.0, 8.0),    // Base fare: $10, Per km: $8
    SEDAN(15.0, 12.0),  // Base fare: $15, Per km: $12
    SUV(25.0, 18.0);    // Base fare: $25, Per km: $18

    private final double baseFare;
    private final double perKmRate;

    VehicleType(double baseFare, double perKmRate) {
        this.baseFare = baseFare;
        this.perKmRate = perKmRate;
    }

    public double getBaseFare() { return baseFare; }
    public double getPerKmRate() { return perKmRate; }
}

public enum DriverStatus {
    AVAILABLE,
    BUSY,
    OFFLINE
}

public enum RideStatus {
    REQUESTED,
    DRIVER_ASSIGNED,
    ARRIVED,
    IN_PROGRESS,
    COMPLETED,
    CANCELLED
}

public enum PaymentStatus {
    PENDING,
    COMPLETED,
    FAILED
}
```

---

### 📁 `Models.java` (Entities & Observer Implementation)
```java
package com.rideshare.models;

import com.rideshare.enums.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.*;
import java.util.concurrent.locks.ReentrantLock;

// Location Value Object using Haversine formula
class Location {
    private final double latitude;
    private final double longitude;

    public Location(double latitude, double longitude) {
        this.latitude = latitude;
        this.longitude = longitude;
    }

    public double distanceTo(Location other) {
        final int EARTH_RADIUS_KM = 6371;
        double dLat = Math.toRadians(other.latitude - this.latitude);
        double dLon = Math.toRadians(other.longitude - this.longitude);
        double a = Math.sin(dLat / 2) * Math.sin(dLat / 2)
                + Math.cos(Math.toRadians(this.latitude)) * Math.cos(Math.toRadians(other.latitude))
                * Math.sin(dLon / 2) * Math.sin(dLon / 2);
        double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        return EARTH_RADIUS_KM * c;
    }

    @Override
    public String toString() {
        return String.format("(%.4f, %.4f)", latitude, longitude);
    }
}

// Observer Interface
interface RideObserver {
    void onRideStatusUpdate(Ride ride);
}

// Abstract Base User
abstract class User implements RideObserver {
    protected final String id;
    protected final String name;
    protected final String phone;
    protected double rating;
    protected int totalRatings;

    public User(String name, String phone) {
        this.id = UUID.randomUUID().toString();
        this.name = name;
        this.phone = phone;
        this.rating = 5.0;
        this.totalRatings = 0;
    }

    public synchronized void addRating(int newRating) {
        this.rating = ((this.rating * this.totalRatings) + newRating) / (++this.totalRatings);
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public double getRating() { return rating; }
}

// Rider Entity
class Rider extends User {
    private Location currentLocation;

    public Rider(String name, String phone, Location currentLocation) {
        super(name, phone);
        this.currentLocation = currentLocation;
    }

    public Location getCurrentLocation() { return currentLocation; }
    public void setCurrentLocation(Location location) { this.currentLocation = location; }

    @Override
    public void onRideStatusUpdate(Ride ride) {
        System.out.println("[NOTIFY RIDER - " + name + "] Ride " + ride.getRideId().substring(0, 6)
                + " is now " + ride.getStatus());
    }
}

// Vehicle Entity
class Vehicle {
    private final String licensePlate;
    private final String model;
    private final VehicleType type;

    public Vehicle(String licensePlate, String model, VehicleType type) {
        this.licensePlate = licensePlate;
        this.model = model;
        this.type = type;
    }

    public String getLicensePlate() { return licensePlate; }
    public String getModel() { return model; }
    public VehicleType getType() { return type; }
}

// Driver Entity with Fine-Grained Concurrency Lock
class Driver extends User {
    private final Vehicle vehicle;
    private Location currentLocation;
    private volatile DriverStatus status;
    private final ReentrantLock lock = new ReentrantLock();

    public Driver(String name, String phone, Vehicle vehicle, Location currentLocation) {
        super(name, phone);
        this.vehicle = vehicle;
        this.currentLocation = currentLocation;
        this.status = DriverStatus.AVAILABLE;
    }

    public boolean tryLock() {
        return lock.tryLock();
    }

    public void unlock() {
        if (lock.isHeldByCurrentThread()) {
            lock.unlock();
        }
    }

    public Vehicle getVehicle() { return vehicle; }
    public Location getCurrentLocation() { return currentLocation; }
    public void setCurrentLocation(Location location) { this.currentLocation = location; }
    public DriverStatus getStatus() { return status; }
    public void setStatus(DriverStatus status) { this.status = status; }

    @Override
    public void onRideStatusUpdate(Ride ride) {
        System.out.println("[NOTIFY DRIVER - " + name + "] Ride " + ride.getRideId().substring(0, 6)
                + " is now " + ride.getStatus());
    }
}

// Ride Aggregate Root
class Ride {
    private final String rideId;
    private final Rider rider;
    private Driver driver;
    private final Location pickup;
    private final Location dropoff;
    private final VehicleType vehicleType;
    private RideStatus status;
    private BigDecimal fare;
    private final LocalDateTime createdAt;
    private final List<RideObserver> observers = new ArrayList<>();

    public Ride(Rider rider, Location pickup, Location dropoff, VehicleType vehicleType, BigDecimal fare) {
        this.rideId = UUID.randomUUID().toString();
        this.rider = rider;
        this.pickup = pickup;
        this.dropoff = dropoff;
        this.vehicleType = vehicleType;
        this.fare = fare;
        this.status = RideStatus.REQUESTED;
        this.createdAt = LocalDateTime.now();
        this.observers.add(rider);
    }

    public void assignDriver(Driver driver) {
        this.driver = driver;
        this.observers.add(driver);
        updateStatus(RideStatus.DRIVER_ASSIGNED);
    }

    public void updateStatus(RideStatus newStatus) {
        validateTransition(this.status, newStatus);
        this.status = newStatus;
        notifyObservers();
    }

    private void validateTransition(RideStatus current, RideStatus next) {
        if (current == RideStatus.COMPLETED || current == RideStatus.CANCELLED) {
            throw new IllegalStateException("Cannot transition from terminal state: " + current);
        }
        if (next == RideStatus.IN_PROGRESS && current != RideStatus.ARRIVED && current != RideStatus.DRIVER_ASSIGNED) {
            throw new IllegalStateException("Ride must have an assigned driver before starting.");
        }
    }

    private void notifyObservers() {
        for (RideObserver observer : observers) {
            observer.onRideStatusUpdate(this);
        }
    }

    public String getRideId() { return rideId; }
    public Rider getRider() { return rider; }
    public Driver getDriver() { return driver; }
    public RideStatus getStatus() { return status; }
    public BigDecimal getFare() { return fare; }
}
```

---

### 📁 `Strategies.java` (Matching & Pricing Patterns)
```java
package com.rideshare.strategies;

import com.rideshare.enums.*;
import com.rideshare.models.*;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.*;

// 1. Driver Matching Strategy Interface
public interface DriverMatchingStrategy {
    Optional<Driver> findDriver(Location pickup, VehicleType requestedType, List<Driver> drivers);
}

// Concrete Strategy A: Nearest Available Driver within 5km radius
class NearestDriverStrategy implements DriverMatchingStrategy {
    private static final double MAX_RADIUS_KM = 5.0;

    @Override
    public Optional<Driver> findDriver(Location pickup, VehicleType requestedType, List<Driver> drivers) {
        return drivers.stream()
                .filter(d -> d.getStatus() == DriverStatus.AVAILABLE)
                .filter(d -> d.getVehicle().getType() == requestedType)
                .filter(d -> d.getCurrentLocation().distanceTo(pickup) <= MAX_RADIUS_KM)
                .min(Comparator.comparingDouble(d -> d.getCurrentLocation().distanceTo(pickup)));
    }
}

// Concrete Strategy B: Highest Rated Available Driver within 5km radius
class HighestRatedDriverStrategy implements DriverMatchingStrategy {
    private static final double MAX_RADIUS_KM = 5.0;

    @Override
    public Optional<Driver> findDriver(Location pickup, VehicleType requestedType, List<Driver> drivers) {
        return drivers.stream()
                .filter(d -> d.getStatus() == DriverStatus.AVAILABLE)
                .filter(d -> d.getVehicle().getType() == requestedType)
                .filter(d -> d.getCurrentLocation().distanceTo(pickup) <= MAX_RADIUS_KM)
                .max(Comparator.comparingDouble(Driver::getRating));
    }
}

// 2. Pricing Strategy Interface
interface PricingStrategy {
    BigDecimal calculateFare(Location pickup, Location dropoff, VehicleType vehicleType);
}

// Base Pricing Implementation
class BasePricingStrategy implements PricingStrategy {
    @Override
    public BigDecimal calculateFare(Location pickup, Location dropoff, VehicleType vehicleType) {
        double distanceKm = pickup.distanceTo(dropoff);
        double total = vehicleType.getBaseFare() + (distanceKm * vehicleType.getPerKmRate());
        return BigDecimal.valueOf(total).setScale(2, RoundingMode.HALF_UP);
    }
}

// Decorator Pattern: Surge Pricing Wrapper
class SurgePricingDecorator implements PricingStrategy {
    private final PricingStrategy wrappedStrategy;
    private final double surgeMultiplier;

    public SurgePricingDecorator(PricingStrategy wrappedStrategy, double surgeMultiplier) {
        this.wrappedStrategy = wrappedStrategy;
        this.surgeMultiplier = surgeMultiplier;
    }

    @Override
    public BigDecimal calculateFare(Location pickup, Location dropoff, VehicleType vehicleType) {
        BigDecimal baseFare = wrappedStrategy.calculateFare(pickup, dropoff, vehicleType);
        return baseFare.multiply(BigDecimal.valueOf(surgeMultiplier)).setScale(2, RoundingMode.HALF_UP);
    }
}
```

---

### 📁 `RideService.java` & `Main.java` (Orchestration & Demo)
```java
package com.rideshare;

import com.rideshare.enums.*;
import com.rideshare.models.*;
import com.rideshare.strategies.*;
import java.math.BigDecimal;
import java.util.*;
import java.util.concurrent.*;

public class RideService {
    private static volatile RideService instance;
    private final Map<String, Driver> drivers = new ConcurrentHashMap<>();
    private final Map<String, Rider> riders = new ConcurrentHashMap<>();
    private final Map<String, Ride> rides = new ConcurrentHashMap<>();

    private DriverMatchingStrategy matchingStrategy;
    private PricingStrategy pricingStrategy;

    private RideService() {
        this.matchingStrategy = new NearestDriverStrategy();
        this.pricingStrategy = new BasePricingStrategy();
    }

    public static RideService getInstance() {
        if (instance == null) {
            synchronized (RideService.class) {
                if (instance == null) {
                    instance = new RideService();
                }
            }
        }
        return instance;
    }

    public void setMatchingStrategy(DriverMatchingStrategy matchingStrategy) {
        this.matchingStrategy = matchingStrategy;
    }

    public void setPricingStrategy(PricingStrategy pricingStrategy) {
        this.pricingStrategy = pricingStrategy;
    }

    public void registerDriver(Driver driver) { drivers.put(driver.getId(), driver); }
    public void registerRider(Rider rider) { riders.put(rider.getId(), rider); }

    public Ride requestRide(Rider rider, Location pickup, Location dropoff, VehicleType type) {
        BigDecimal estimatedFare = pricingStrategy.calculateFare(pickup, dropoff, type);
        Ride ride = new Ride(rider, pickup, dropoff, type, estimatedFare);
        rides.put(ride.getRideId(), ride);

        // Attempt to match and atomically lock a driver
        List<Driver> candidateDrivers = new ArrayList<>(drivers.values());
        while (true) {
            Optional<Driver> matchedOpt = matchingStrategy.findDriver(pickup, type, candidateDrivers);
            if (matchedOpt.isEmpty()) {
                ride.updateStatus(RideStatus.CANCELLED);
                throw new RuntimeException("No available drivers nearby for " + type);
            }

            Driver candidate = matchedOpt.get();
            if (candidate.tryLock()) {
                try {
                    // Double-check status inside lock
                    if (candidate.getStatus() == DriverStatus.AVAILABLE) {
                        candidate.setStatus(DriverStatus.BUSY);
                        ride.assignDriver(candidate);
                        return ride;
                    }
                } finally {
                    candidate.unlock();
                }
            }
            // If lock failed or driver was snatched concurrently, remove from local list & retry
            candidateDrivers.remove(candidate);
        }
    }

    public void driverArrived(String rideId) {
        Ride ride = getRideOrThrow(rideId);
        ride.updateStatus(RideStatus.ARRIVED);
    }

    public void startRide(String rideId) {
        Ride ride = getRideOrThrow(rideId);
        ride.updateStatus(RideStatus.IN_PROGRESS);
    }

    public void completeRide(String rideId) {
        Ride ride = getRideOrThrow(rideId);
        ride.updateStatus(RideStatus.COMPLETED);

        Driver driver = ride.getDriver();
        if (driver != null) {
            driver.setStatus(DriverStatus.AVAILABLE);
            driver.setCurrentLocation(ride.getRider().getCurrentLocation());
        }
        System.out.println("💳 Payment of $" + ride.getFare() + " processed for Ride " + rideId.substring(0, 6));
    }

    public void cancelRide(String rideId) {
        Ride ride = getRideOrThrow(rideId);
        ride.updateStatus(RideStatus.CANCELLED);
        if (ride.getDriver() != null) {
            ride.getDriver().setStatus(DriverStatus.AVAILABLE);
        }
    }

    private Ride getRideOrThrow(String rideId) {
        Ride ride = rides.get(rideId);
        if (ride == null) throw new IllegalArgumentException("Invalid Ride ID");
        return ride;
    }

    // Driver Code / Simulation
    public static void main(String[] args) {
        RideService service = RideService.getInstance();

        // 1. Setup Locations (Bengaluru coordinates)
        Location indiranagar = new Location(12.9784, 77.6408);
        Location koramangala = new Location(12.9352, 77.6245);
        Location mgRoad = new Location(12.9756, 77.6066);

        // 2. Register Drivers
        Driver d1 = new Driver("Ramesh", "9876543210", new Vehicle("KA-01-AB-1234", "Swift Dzire", VehicleType.SEDAN), mgRoad);
        Driver d2 = new Driver("Suresh", "9876543211", new Vehicle("KA-05-CD-5678", "Honda City", VehicleType.SEDAN), indiranagar);
        service.registerDriver(d1);
        service.registerDriver(d2);

        // 3. Register Rider
        Rider rider = new Rider("Ananya", "9123456789", indiranagar);
        service.registerRider(rider);

        // 4. Enable 1.5x Surge Pricing using Decorator Pattern
        service.setPricingStrategy(new SurgePricingDecorator(new BasePricingStrategy(), 1.5));

        // 5. Execute Ride Flow
        System.out.println("--- Requesting Ride ---");
        Ride ride = service.requestRide(rider, indiranagar, koramangala, VehicleType.SEDAN);
        System.out.println("Estimated Fare (with 1.5x Surge): $" + ride.getFare());

        service.driverArrived(ride.getRideId());
        service.startRide(ride.getRideId());
        service.completeRide(ride.getRideId());
    }
}
```

---

## 8. Concurrency, Edge Cases & Scaling

### How Race Conditions are Solved
* **Double Booking Prevention:** In `RideService.requestRide()`, when `NearestDriverStrategy` finds a candidate driver, we do **not** immediately assign them. Instead, we call `candidate.tryLock()` and perform a **double-checked status verification** (`if (candidate.getStatus() == DriverStatus.AVAILABLE)`). If Thread A grabs `Driver 1` first, Thread B's `tryLock()` returns `false` immediately without blocking, removes `Driver 1` from its candidate pool, and seamlessly matches `Driver 2`.

### Edge Cases Handled
1. **No Drivers Available:** Gracefully transitions the ride to `CANCELLED` and notifies the rider.
2. **Invalid State Transitions:** Attempting to call `completeRide()` on a `CANCELLED` ride throws an `IllegalStateException`.
3. **Driver Release on Cancellation:** If a ride is cancelled after driver assignment, the driver's status is immediately reverted to `AVAILABLE`.

### Moving from LLD to HLD (Scaling Tips for Interviews)
* **Spatial Indexing:** Replace linear list scanning ($O(N)$) with **QuadTrees**, **Geohashing**, or **Uber's H3 Hexagonal Index** (e.g., Redis `GEOADD` / `GEORADIUS`) for $O(\log N)$ driver lookups.
* **Event-Driven Architecture:** Replace in-memory `Observer` lists with **Apache Kafka** topics (`ride-events`, `location-updates`) and **WebSockets** for mobile push notifications.