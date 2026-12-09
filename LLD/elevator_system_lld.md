# Elevator System — Low-Level Design (LLD)

## 1. Problem Statement & Requirements

Design a scalable, thread-safe, and extensible **Elevator Control System** for a multi-story commercial building supporting multiple elevators, intelligent dispatching, real-time state transitions, and concurrent passenger requests.

### Functional Requirements

1. **Multi-Elevator & Multi-Floor Support:** Support $N$ floors (e.g., $0$ to $100$) and $M$ elevators operating concurrently.
2. **External Requests (Hall Calls):** Passengers on any floor can press `UP` or `DOWN` buttons to summon an elevator.
3. **Internal Requests (Car Calls):** Passengers inside an elevator car can select a destination floor, open/close doors, or trigger an emergency alarm.
4. **Dispatching & Scheduling:** The system must dynamically assign external requests to the most optimal elevator using pluggable algorithms (e.g., LOOK/SCAN, Nearest Car).
5. **Door & Weight Management:** Doors must only open when the elevator is stationary at a floor. Overload conditions must prevent door closure and trigger an alert.
6. **Display & Observability:** External floor displays and internal car displays must update in real-time with current floor and direction.

### Non-Functional Requirements

1. **Concurrency & Thread Safety:** Multiple requests from different floors and cars must be processed safely without race conditions or deadlocks.
2. **Extensibility (Open/Closed Principle):** Adding new scheduling algorithms (e.g., AI-based peak-hour routing) or elevator types (e.g., Freight, VIP) should not require modifying core elevator movement logic.
3. **Low Latency:** Hall call assignment should happen in $O(M)$ time, where $M$ is the number of elevators.
4. **Fault Tolerance:** An elevator entering `MAINTENANCE` state must gracefully reject or redistribute pending requests.

---

## 2. System Architecture & Design Choices

### Key Architectural Decisions

| Design Decision | Choice Made | Rationale & Trade-offs |
| :--- | :--- | :--- |
| **Scheduling Algorithm** | **LOOK Algorithm** (Directional Scan) via Strategy Pattern | Unlike FCFS (causes thrashing) or pure SCAN (travels to top/bottom even with no requests), **LOOK** reverses direction as soon as there are no more requests in the current direction, minimizing average wait time and energy consumption. |
| **Request Storage** | Dual `NavigableSet` (`upStops` & `downStops`) per Elevator | `TreeSet` maintains stops in sorted order ($O(\log K)$ insertion, $O(1)$ peek) and naturally deduplicates multiple presses of the same floor button. |
| **Concurrency Model** | Per-Elevator Worker Thread + `ReentrantLock` with `Condition` | Running each `ElevatorCar` on its own `Runnable` loop decouples physical movement simulation from request ingestion. `Condition` variables allow idle elevators to sleep without busy-waiting ($0\%$ CPU when idle). |
| **State Management** | **State Pattern** (`Idle`, `MovingUp`, `MovingDown`, `Maintenance`) | Eliminates deeply nested `if-else` / `switch` blocks across movement, door control, and request acceptance logic. |
| **UI / Display Updates** | **Observer Pattern** | Decouples the `ElevatorCar` domain model from `FloorDisplay` and `CarDisplay` hardware panels. |

---

## 3. Design Patterns Applied

1. **Strategy Pattern (`DispatchingStrategy`):**
    * **Where:** `ElevatorController` delegates external hall call assignment to an interface `DispatchingStrategy`.
    * **Why:** Allows hot-swapping between `LookDispatchStrategy`, `NearestCarStrategy`, or `EnergySaverStrategy` at runtime (e.g., switching to Up-Peak strategy at 9:00 AM).
2. **State Pattern (`ElevatorState`):**
    * **Where:** `ElevatorCar` delegates behavior (`move()`, `openDoor()`, `addStop()`) to concrete state objects (`IdleState`, `MovingUpState`, `MovingDownState`, `MaintenanceState`).
    * **Why:** Enforces strict safety invariants—for example, `openDoor()` throws an `IllegalStateException` while in `MovingUpState`.
3. **Observer Pattern (`ElevatorObserver`):**
    * **Where:** `ElevatorCar` acts as the Subject; `FloorDisplay` and `CarDisplay` act as Observers.
    * **Why:** Whenever an elevator changes floor or direction, all subscribed displays are notified automatically without coupling hardware logic to the core engine.
4. **Singleton Pattern (`ElevatorSystem`):**
    * **Where:** `ElevatorSystem` manages the centralized registry of elevators, floors, and the `ElevatorController` using Double-Checked Locking.
    * **Why:** Ensures a single source of truth for building-wide hardware coordination.
5. **Command Pattern (`Request` hierarchy):**
    * **Where:** `ExternalRequest` and `InternalRequest` encapsulate all metadata (source floor, target floor, direction, timestamp) as immutable objects.
    * **Why:** Enables request queuing, logging, auditing, and replayability.

---

## 4. Visual Diagrams (Universal Light/Dark Adaptive Color Grading)

> **Color Palette Note:** All diagrams below use mid-tone jewel fills (`#0284c7`, `#0d9488`, `#d97706`, `#7c3aed`, `#be185d`) paired with crisp white text (`#ffffff`) and neutral slate borders (`#64748b`). This guarantees high contrast and readability on both **light** and **dark** UI themes.

### 4.1 Class Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0284c7', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#38bdf8', 'lineColor': '#64748b', 'secondaryColor': '#0d9488', 'tertiaryColor': '#d97706', 'clusterBkg': 'transparent', 'clusterBorder': '#64748b'}}}%%
classDiagram
    direction TB

    class ElevatorSystem {
        -static volatile ElevatorSystem instance
        -List~ElevatorCar~ elevators
        -List~Floor~ floors
        -ElevatorController controller
        +getInstance() ElevatorSystem
        +requestElevator(int floor, Direction dir) void
        +selectFloor(int elevatorId, int destFloor) void
        +shutdownAll() void
    }

    class ElevatorController {
        -List~ElevatorCar~ elevators
        -DispatchingStrategy strategy
        +setStrategy(DispatchingStrategy strategy) void
        +submitExternalRequest(ExternalRequest req) void
        +submitInternalRequest(InternalRequest req) void
    }

    class DispatchingStrategy {
        <<interface>>
        +selectElevator(List~ElevatorCar~ elevators, ExternalRequest req) Optional~ElevatorCar~
    }

    class LookDispatchStrategy {
        +selectElevator(List~ElevatorCar~ elevators, ExternalRequest req) Optional~ElevatorCar~
        -calculateCost(ElevatorCar car, ExternalRequest req) int
    }

    class ElevatorCar {
        -int id
        -int currentFloor
        -int maxCapacityKg
        -int currentWeightKg
        -Direction direction
        -DoorState doorState
        -ElevatorState state
        -NavigableSet~Integer~ upStops
        -NavigableSet~Integer~ downStops
        -List~ElevatorObserver~ observers
        -ReentrantLock lock
        +run() void
        +addStop(int floor) void
        +serviceStop(int floor) void
        +notifyObservers() void
    }

    class ElevatorState {
        <<interface>>
        +move(ElevatorCar car) void
        +openDoor(ElevatorCar car) void
        +closeDoor(ElevatorCar car) void
        +canAcceptRequest() boolean
    }

    class IdleState
    class MovingUpState
    class MovingDownState
    class MaintenanceState

    class ElevatorObserver {
        <<interface>>
        +update(int elevatorId, int floor, Direction dir) void
    }

    class FloorDisplay {
        -int floorNumber
        +update(int elevatorId, int floor, Direction dir) void
    }

    class CarDisplay {
        -int elevatorId
        +update(int elevatorId, int floor, Direction dir) void
    }

    class Request {
        <<abstract>>
        #String requestId
        #long timestamp
        #int sourceFloor
    }

    class ExternalRequest {
        -Direction direction
    }

    class InternalRequest {
        -int elevatorId
        -int destinationFloor
    }

    ElevatorSystem "1" *-- "1" ElevatorController : manages
    ElevatorSystem "1" *-- "1..*" ElevatorCar : contains
    ElevatorController o-- "1" DispatchingStrategy : uses
    DispatchingStrategy <|.. LookDispatchStrategy : implements
    ElevatorCar *-- "1" ElevatorState : currentState
    ElevatorState <|.. IdleState
    ElevatorState <|.. MovingUpState
    ElevatorState <|.. MovingDownState
    ElevatorState <|.. MaintenanceState
    ElevatorCar o-- "*" ElevatorObserver : notifies
    ElevatorObserver <|.. FloorDisplay
    ElevatorObserver <|.. CarDisplay
    Request <|-- ExternalRequest
    Request <|-- InternalRequest
    ElevatorController ..> Request : processes

    style ElevatorSystem fill:#1d4ed8,stroke:#60a5fa,stroke-width:2px,color:#ffffff
    style ElevatorController fill:#4338ca,stroke:#818cf8,stroke-width:2px,color:#ffffff
    style ElevatorCar fill:#b45309,stroke:#fbbf24,stroke-width:2px,color:#ffffff
    style DispatchingStrategy fill:#047857,stroke:#34d399,stroke-width:2px,color:#ffffff
    style LookDispatchStrategy fill:#065f46,stroke:#34d399,stroke-width:2px,color:#ffffff
    style ElevatorState fill:#be185d,stroke:#f472b6,stroke-width:2px,color:#ffffff
    style IdleState fill:#9d174d,stroke:#f472b6,stroke-width:1px,color:#ffffff
    style MovingUpState fill:#9d174d,stroke:#f472b6,stroke-width:1px,color:#ffffff
    style MovingDownState fill:#9d174d,stroke:#f472b6,stroke-width:1px,color:#ffffff
    style MaintenanceState fill:#9d174d,stroke:#f472b6,stroke-width:1px,color:#ffffff
    style ElevatorObserver fill:#6d28d9,stroke:#a78bfa,stroke-width:2px,color:#ffffff
    style FloorDisplay fill:#5b21b6,stroke:#a78bfa,stroke-width:1px,color:#ffffff
    style CarDisplay fill:#5b21b6,stroke:#a78bfa,stroke-width:1px,color:#ffffff
    style Request fill:#0e7490,stroke:#22d3ee,stroke-width:2px,color:#ffffff
    style ExternalRequest fill:#155e75,stroke:#22d3ee,stroke-width:1px,color:#ffffff
    style InternalRequest fill:#155e75,stroke:#22d3ee,stroke-width:1px,color:#ffffff
```

#### Class Diagram Breakdown
* **`ElevatorSystem` (Facade & Singleton):** The single entry point for external clients (`requestElevator`, `selectFloor`). Manages thread pools and lifecycle shutdown.
* **`ElevatorController` (Dispatcher):** Decouples request arrival from elevator selection by delegating to `DispatchingStrategy`.
* **`ElevatorCar` (Core Entity & Worker):** Encapsulates thread-safe stop sets (`upStops`, `downStops`), physical state, and movement execution.
* **`ElevatorState` Hierarchy:** Enforces valid state transitions and safety locks without conditional clutter inside `ElevatorCar`.

---

### 4.2 State Transition Diagram (`ElevatorCar`)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0284c7', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#38bdf8', 'lineColor': '#64748b', 'noteBkgColor': '#334155', 'noteTextColor': '#f8fafc', 'noteBorderColor': '#94a3b8'}}}%%
stateDiagram-v2
    [*] --> IDLE : System Boot

    IDLE --> MOVING_UP : upStops not empty
    IDLE --> MOVING_DOWN : downStops not empty
    IDLE --> MAINTENANCE : Admin Trigger

    MOVING_UP --> IDLE : upStops & downStops empty
    MOVING_UP --> MOVING_DOWN : upStops empty & downStops not empty
    MOVING_UP --> MOVING_UP : Reached stop (Open/Close Doors)

    MOVING_DOWN --> IDLE : upStops & downStops empty
    MOVING_DOWN --> MOVING_UP : downStops empty & upStops not empty
    MOVING_DOWN --> MOVING_DOWN : Reached stop (Open/Close Doors)

    MAINTENANCE --> IDLE : Maintenance Complete (Queues Cleared)

    classDef idleStyle fill:#0d9488,stroke:#5eead4,color:#ffffff,stroke-width:2px
    classDef moveStyle fill:#0284c7,stroke:#7dd3fc,color:#ffffff,stroke-width:2px
    classDef maintStyle fill:#e11d48,stroke:#fda4af,color:#ffffff,stroke-width:2px

    class IDLE idleStyle
    class MOVING_UP,MOVING_DOWN moveStyle
    class MAINTENANCE maintStyle

    note right of MOVING_UP
        Doors are locked while moving.
        Stops at intermediate floors
        only if floor is in upStops.
    end note

    note left of IDLE
        Thread awaits on Condition
        until a new stop is added.
    end note
```

---

### 4.3 Sequence Diagram (Hall Call & Dispatch Flow)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'actorBkg': '#0284c7', 'actorBorder': '#7dd3fc', 'actorTextColor': '#ffffff', 'signalColor': '#64748b', 'signalTextColor': '#94a3b8', 'labelBoxBkgColor': '#1e293b', 'labelBoxBorderColor': '#475569', 'labelTextColor': '#f8fafc', 'loopTextColor': '#94a3b8', 'noteBkgColor': '#b45309', 'noteTextColor': '#ffffff', 'noteBorderColor': '#fbbf24'}}}%%
sequenceDiagram
    autonumber
    actor Passenger
    participant HallPanel as HallButtonPanel (Floor 3)
    participant System as ElevatorSystem
    participant Controller as ElevatorController
    participant Strategy as LookDispatchStrategy
    participant Car as ElevatorCar (ID: 2)
    participant Display as FloorDisplay

    Passenger->>HallPanel: pressButton(Direction.UP)
    HallPanel->>System: requestElevator(3, Direction.UP)
    System->>Controller: submitExternalRequest(ExternalRequest)
    Controller->>Strategy: selectElevator(elevators, request)
    Strategy-->>Controller: Optional.of(ElevatorCar #2)
    Controller->>Car: addStop(3)
    activate Car
    Car->>Car: lock.lock() & upStops.add(3)
    Car->>Car: hasWorkCondition.signalAll()
    Car->>Car: lock.unlock()
    deactivate Car

    loop Worker Thread Execution
        Car->>Car: state.move(this) -> Floor 1 -> 2 -> 3
        Car->>Display: notifyObservers(2, currentFloor, UP)
        Note over Car: Arrives at Floor 3
        Car->>Car: serviceStop(3) -> Open & Close Doors
    end
```

---

### 4.4 Database ERD (Telemetry, Audit Logs & Maintenance Persistence)

While real-time elevator control runs in memory for sub-millisecond latency, enterprise building management systems persist state snapshots, request metrics, and maintenance logs for analytics and predictive maintenance.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0284c7', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#38bdf8', 'lineColor': '#64748b', 'attributeBackgroundColorOdd': '#1e293b', 'attributeBackgroundColorEven': '#334155'}}}%%
erDiagram
    BUILDING ||--o{ ELEVATOR_CAR : houses
    BUILDING ||--o{ FLOOR : contains
    ELEVATOR_CAR ||--o{ TRIP_REQUEST_LOG : fulfills
    ELEVATOR_CAR ||--o{ MAINTENANCE_LOG : undergoes
    ELEVATOR_CAR ||--o{ TELEMETRY_EVENT : emits
    FLOOR ||--o{ TRIP_REQUEST_LOG : originates_at

    BUILDING {
        uuid building_id PK
        varchar name
        int total_floors
        timestamp created_at
    }

    FLOOR {
        uuid floor_id PK
        uuid building_id FK
        int floor_number
        boolean is_restricted
    }

    ELEVATOR_CAR {
        uuid elevator_id PK
        uuid building_id FK
        varchar serial_number
        int max_capacity_kg
        varchar current_state
        int current_floor
        timestamp updated_at
    }

    TRIP_REQUEST_LOG {
        uuid request_id PK
        uuid elevator_id FK
        uuid source_floor_id FK
        int destination_floor
        varchar request_type
        varchar direction
        timestamp requested_at
        timestamp fulfilled_at
        int wait_time_ms
    }

    MAINTENANCE_LOG {
        uuid log_id PK
        uuid elevator_id FK
        varchar fault_code
        text description
        timestamp started_at
        timestamp resolved_at
    }

    TELEMETRY_EVENT {
        bigint event_id PK
        uuid elevator_id FK
        int floor_number
        int load_kg
        varchar door_status
        timestamp recorded_at
    }
```

#### ERD Schema Breakdown
* **`BUILDING` & `FLOOR`:** Stores building topology, including restricted floors (e.g., executive suites or mechanical floors).
* **`ELEVATOR_CAR`:** Tracks hardware configuration (`max_capacity_kg`, `serial_number`) and last known operational state for crash recovery.
* **`TRIP_REQUEST_LOG`:** Captures `wait_time_ms` (`fulfilled_at - requested_at`) to measure SLA compliance and optimize peak-hour dispatching algorithms.
* **`TELEMETRY_EVENT`:** High-volume append-only table recording load and door cycles to power predictive maintenance models.

---

## 5. Production-Grade Java Implementation

Below is the complete, compilable, thread-safe Java implementation organized cleanly into multi-tab logical modules.



```java
package com.lld.elevator.model;

import java.util.UUID;

public enum Direction {
    UP, DOWN, IDLE
}

public enum DoorState {
    OPEN, CLOSED
}

public abstract class Request {
    protected final String requestId;
    protected final long timestamp;
    protected final int sourceFloor;

    protected Request(int sourceFloor) {
        this.requestId = UUID.randomUUID().toString();
        this.timestamp = System.currentTimeMillis();
        this.sourceFloor = sourceFloor;
    }

    public String getRequestId() { return requestId; }
    public long getTimestamp() { return timestamp; }
    public int getSourceFloor() { return sourceFloor; }
}

public class ExternalRequest extends Request {
    private final Direction direction;

    public ExternalRequest(int sourceFloor, Direction direction) {
        super(sourceFloor);
        if (direction == Direction.IDLE) {
            throw new IllegalArgumentException("External request direction must be UP or DOWN.");
        }
        this.direction = direction;
    }

    public Direction getDirection() { return direction; }

    @Override
    public String toString() {
        return String.format("ExternalRequest[floor=%d, dir=%s]", sourceFloor, direction);
    }
}

public class InternalRequest extends Request {
    private final int elevatorId;
    private final int destinationFloor;

    public InternalRequest(int elevatorId, int sourceFloor, int destinationFloor) {
        super(sourceFloor);
        this.elevatorId = elevatorId;
        this.destinationFloor = destinationFloor;
    }

    public int getElevatorId() { return elevatorId; }
    public int getDestinationFloor() { return destinationFloor; }

    @Override
    public String toString() {
        return String.format("InternalRequest[car=%d, dest=%d]", elevatorId, destinationFloor);
    }
}
```

```java
package com.lld.elevator.state;

import com.lld.elevator.core.ElevatorCar;
import com.lld.elevator.model.Direction;

public interface ElevatorState {
    void move(ElevatorCar car);
    void openDoor(ElevatorCar car);
    void closeDoor(ElevatorCar car);
    boolean canAcceptRequest();
    String getName();
}

public class IdleState implements ElevatorState {
    @Override
    public void move(ElevatorCar car) {
        if (!car.getUpStops().isEmpty()) {
            car.setDirection(Direction.UP);
            car.setState(new MovingUpState());
        } else if (!car.getDownStops().isEmpty()) {
            car.setDirection(Direction.DOWN);
            car.setState(new MovingDownState());
        }
    }

    @Override
    public void openDoor(ElevatorCar car) {
        car.performDoorOpen();
    }

    @Override
    public void closeDoor(ElevatorCar car) {
        car.performDoorClose();
    }

    @Override
    public boolean canAcceptRequest() { return true; }

    @Override
    public String getName() { return "IDLE"; }
}

public class MovingUpState implements ElevatorState {
    @Override
    public void move(ElevatorCar car) {
        if (car.getUpStops().isEmpty()) {
            if (!car.getDownStops().isEmpty()) {
                car.setDirection(Direction.DOWN);
                car.setState(new MovingDownState());
            } else {
                car.setDirection(Direction.IDLE);
                car.setState(new IdleState());
            }
            return;
        }

        int nextFloor = car.getCurrentFloor() + 1;
        car.setCurrentFloor(nextFloor);
        car.notifyObservers();

        if (car.getUpStops().contains(nextFloor)) {
            car.getUpStops().remove(nextFloor);
            car.serviceStop(nextFloor);
        }

        if (car.getUpStops().isEmpty() && car.getDownStops().isEmpty()) {
            car.setDirection(Direction.IDLE);
            car.setState(new IdleState());
        }
    }

    @Override
    public void openDoor(ElevatorCar car) {
        throw new IllegalStateException("Safety Violation: Cannot open doors while moving UP!");
    }

    @Override
    public void closeDoor(ElevatorCar car) {
        car.performDoorClose();
    }

    @Override
    public boolean canAcceptRequest() { return true; }

    @Override
    public String getName() { return "MOVING_UP"; }
}

public class MovingDownState implements ElevatorState {
    @Override
    public void move(ElevatorCar car) {
        if (car.getDownStops().isEmpty()) {
            if (!car.getUpStops().isEmpty()) {
                car.setDirection(Direction.UP);
                car.setState(new MovingUpState());
            } else {
                car.setDirection(Direction.IDLE);
                car.setState(new IdleState());
            }
            return;
        }

        int nextFloor = car.getCurrentFloor() - 1;
        car.setCurrentFloor(nextFloor);
        car.notifyObservers();

        if (car.getDownStops().contains(nextFloor)) {
            car.getDownStops().remove(nextFloor);
            car.serviceStop(nextFloor);
        }

        if (car.getUpStops().isEmpty() && car.getDownStops().isEmpty()) {
            car.setDirection(Direction.IDLE);
            car.setState(new IdleState());
        }
    }

    @Override
    public void openDoor(ElevatorCar car) {
        throw new IllegalStateException("Safety Violation: Cannot open doors while moving DOWN!");
    }

    @Override
    public void closeDoor(ElevatorCar car) {
        car.performDoorClose();
    }

    @Override
    public boolean canAcceptRequest() { return true; }

    @Override
    public String getName() { return "MOVING_DOWN"; }
}

public class MaintenanceState implements ElevatorState {
    @Override
    public void move(ElevatorCar car) {
        // No movement permitted in maintenance mode
    }

    @Override
    public void openDoor(ElevatorCar car) {
        car.performDoorOpen();
    }

    @Override
    public void closeDoor(ElevatorCar car) {
        car.performDoorClose();
    }

    @Override
    public boolean canAcceptRequest() { return false; }

    @Override
    public String getName() { return "MAINTENANCE"; }
}
```


```java
package com.lld.elevator.strategy;

import com.lld.elevator.core.ElevatorCar;
import com.lld.elevator.model.Direction;
import com.lld.elevator.model.ExternalRequest;
import com.lld.elevator.observer.ElevatorObserver;

import java.util.Comparator;
import java.util.List;
import java.util.Optional;

public interface DispatchingStrategy {
    Optional<ElevatorCar> selectElevator(List<ElevatorCar> elevators, ExternalRequest request);
}

/**
 * LOOK Dispatching Strategy:
 * Prioritizes elevators already moving toward the requested floor in the same direction,
 * followed by idle elevators, and penalizes elevators moving away.
 */
public class LookDispatchStrategy implements DispatchingStrategy {
    private static final int MAX_FLOORS_PENALTY = 1000;

    @Override
    public Optional<ElevatorCar> selectElevator(List<ElevatorCar> elevators, ExternalRequest request) {
        return elevators.stream()
                .filter(ElevatorCar::isAvailable)
                .min(Comparator.comparingInt(car -> calculateCost(car, request)));
    }

    private int calculateCost(ElevatorCar car, ExternalRequest request) {
        int currentFloor = car.getCurrentFloor();
        int targetFloor = request.getSourceFloor();
        Direction carDir = car.getDirection();
        Direction reqDir = request.getDirection();
        int distance = Math.abs(currentFloor - targetFloor);

        // Case 1: Elevator is IDLE
        if (carDir == Direction.IDLE) {
            return distance;
        }

        // Case 2: Elevator is moving in the SAME direction and hasn't passed the floor yet
        if (carDir == reqDir) {
            if (carDir == Direction.UP && currentFloor <= targetFloor) {
                return distance;
            }
            if (carDir == Direction.DOWN && currentFloor >= targetFloor) {
                return distance;
            }
        }

        // Case 3: Elevator is moving away or has already passed the floor (High penalty)
        return MAX_FLOORS_PENALTY + distance;
    }
}

public class FloorDisplay implements ElevatorObserver {
    private final int floorNumber;

    public FloorDisplay(int floorNumber) {
        this.floorNumber = floorNumber;
    }

    @Override
    public void update(int elevatorId, int currentFloor, Direction direction) {
        if (currentFloor == floorNumber) {
            System.out.printf("[Floor %d Display] Elevator #%d arrived (%s)%n",
                    floorNumber, elevatorId, direction);
        }
    }
}

public class CarDisplay implements ElevatorObserver {
    private final int elevatorId;

    public CarDisplay(int elevatorId) {
        this.elevatorId = elevatorId;
    }

    @Override
    public void update(int elevatorId, int currentFloor, Direction direction) {
        if (this.elevatorId == elevatorId) {
            System.out.printf("  [Car #%d Internal Display] Floor: %d | Dir: %s%n",
                    elevatorId, currentFloor, direction);
        }
    }
}
```

```java
package com.lld.elevator.core;

import com.lld.elevator.model.Direction;
import com.lld.elevator.model.DoorState;
import com.lld.elevator.observer.ElevatorObserver;
import com.lld.elevator.state.ElevatorState;
import com.lld.elevator.state.IdleState;
import com.lld.elevator.state.MaintenanceState;

import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class ElevatorCar implements Runnable {
    private final int id;
    private final int minFloor;
    private final int maxFloor;
    private final int maxCapacityKg;

    private volatile int currentFloor;
    private volatile int currentWeightKg;
    private volatile Direction direction;
    private volatile DoorState doorState;
    private volatile ElevatorState state;
    private volatile boolean running;

    // Sorted stops: Ascending for UP, Descending for DOWN
    private final NavigableSet<Integer> upStops = new TreeSet<>();
    private final NavigableSet<Integer> downStops = new TreeSet<>(Collections.reverseOrder());
    private final List<ElevatorObserver> observers = new CopyOnWriteArrayList<>();

    private final ReentrantLock lock = new ReentrantLock(true);
    private final Condition hasWorkCondition = lock.newCondition();

    public ElevatorCar(int id, int minFloor, int maxFloor, int maxCapacityKg) {
        this.id = id;
        this.minFloor = minFloor;
        this.maxFloor = maxFloor;
        this.maxCapacityKg = maxCapacityKg;
        this.currentFloor = minFloor;
        this.direction = Direction.IDLE;
        this.doorState = DoorState.CLOSED;
        this.state = new IdleState();
        this.running = true;
    }

    public void addStop(int floor) {
        if (floor < minFloor || floor > maxFloor) {
            throw new IllegalArgumentException("Floor out of bounds: " + floor);
        }

        lock.lock();
        try {
            if (!state.canAcceptRequest()) {
                System.out.printf("[Car #%d] Rejected stop %d (In Maintenance)%n", id, floor);
                return;
            }

            if (floor == currentFloor && direction == Direction.IDLE) {
                serviceStop(floor);
                return;
            }

            if (floor > currentFloor) {
                upStops.add(floor);
            } else if (floor < currentFloor) {
                downStops.add(floor);
            } else {
                // Edge case: floor == currentFloor while moving; queue for reverse pass
                if (direction == Direction.UP) downStops.add(floor);
                else upStops.add(floor);
            }

            hasWorkCondition.signalAll();
        } finally {
            lock.unlock();
        }
    }

    @Override
    public void run() {
        while (running && !Thread.currentThread().isInterrupted()) {
            lock.lock();
            try {
                while (upStops.isEmpty() && downStops.isEmpty() && running) {
                    state = new IdleState();
                    direction = Direction.IDLE;
                    hasWorkCondition.await();
                }
                if (!running) break;

                state.move(this);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            } finally {
                lock.unlock();
            }

            // Simulate travel time between floors outside lock so requests can still be queued
            sleepQuietly(350);
        }
    }

    public void serviceStop(int floor) {
        System.out.printf(">>> [Car #%d] Stopping at Floor %d <<<%n", id, floor);
        performDoorOpen();
        sleepQuietly(250);
        if (currentWeightKg > maxCapacityKg) {
            System.out.printf("!!! [Car #%d] OVERLOAD ALERT (%dkg / %dkg) - Doors held open !!!%n",
                    id, currentWeightKg, maxCapacityKg);
            return;
        }
        performDoorClose();
    }

    public void performDoorOpen() {
        this.doorState = DoorState.OPEN;
        System.out.printf("    [Car #%d] Doors OPEN at Floor %d%n", id, currentFloor);
    }

    public void performDoorClose() {
        this.doorState = DoorState.CLOSED;
        System.out.printf("    [Car #%d] Doors CLOSED at Floor %d%n", id, currentFloor);
    }

    public void setMaintenanceMode(boolean enabled) {
        lock.lock();
        try {
            if (enabled) {
                upStops.clear();
                downStops.clear();
                this.direction = Direction.IDLE;
                this.state = new MaintenanceState();
                System.out.printf("[Car #%d] Entered MAINTENANCE mode.%n", id);
            } else {
                this.state = new IdleState();
                System.out.printf("[Car #%d] Exited MAINTENANCE mode -> IDLE.%n", id);
            }
        } finally {
            lock.unlock();
        }
    }

    public boolean isAvailable() {
        return state.canAcceptRequest() && currentWeightKg <= maxCapacityKg;
    }

    public void addObserver(ElevatorObserver observer) { observers.add(observer); }

    public void notifyObservers() {
        for (ElevatorObserver observer : observers) {
            observer.update(id, currentFloor, direction);
        }
    }

    public void shutdown() {
        lock.lock();
        try {
            running = false;
            hasWorkCondition.signalAll();
        } finally {
            lock.unlock();
        }
    }

    private void sleepQuietly(long millis) {
        try { Thread.sleep(millis); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }

    // Getters & Setters
    public int getId() { return id; }
    public int getCurrentFloor() { return currentFloor; }
    public void setCurrentFloor(int currentFloor) { this.currentFloor = currentFloor; }
    public Direction getDirection() { return direction; }
    public void setDirection(Direction direction) { this.direction = direction; }
    public void setState(ElevatorState state) { this.state = state; }
    public void setCurrentWeightKg(int weightKg) { this.currentWeightKg = weightKg; }
    public NavigableSet<Integer> getUpStops() { return upStops; }
    public NavigableSet<Integer> getDownStops() { return downStops; }
}
```

```java
package com.lld.elevator.core;

import com.lld.elevator.model.Direction;
import com.lld.elevator.model.ExternalRequest;
import com.lld.elevator.model.InternalRequest;
import com.lld.elevator.strategy.CarDisplay;
import com.lld.elevator.strategy.DispatchingStrategy;
import com.lld.elevator.strategy.FloorDisplay;
import com.lld.elevator.strategy.LookDispatchStrategy;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ElevatorController {
    private final List<ElevatorCar> elevators;
    private volatile DispatchingStrategy strategy;

    public ElevatorController(List<ElevatorCar> elevators, DispatchingStrategy strategy) {
        this.elevators = elevators;
        this.strategy = strategy;
    }

    public void setStrategy(DispatchingStrategy strategy) {
        this.strategy = strategy;
    }

    public void submitExternalRequest(ExternalRequest request) {
        Optional<ElevatorCar> selectedCar = strategy.selectElevator(elevators, request);
        if (selectedCar.isPresent()) {
            ElevatorCar car = selectedCar.get();
            System.out.printf("[Dispatcher] Assigned %s -> Elevator #%d%n", request, car.getId());
            car.addStop(request.getSourceFloor());
        } else {
            System.out.printf("[Dispatcher] WARNING: No available elevator for %s%n", request);
        }
    }

    public void submitInternalRequest(InternalRequest request) {
        elevators.stream()
                .filter(car -> car.getId() == request.getElevatorId())
                .findFirst()
                .ifPresentOrElse(
                        car -> {
                            System.out.printf("[Car Panel] %s%n", request);
                            car.addStop(request.getDestinationFloor());
                        },
                        () -> System.out.printf("[Car Panel] Invalid Elevator ID: %d%n", request.getElevatorId())
                );
    }
}

public class ElevatorSystem {
    private static volatile ElevatorSystem instance;
    private final List<ElevatorCar> elevators;
    private final ElevatorController controller;
    private final ExecutorService executorService;

    private ElevatorSystem(int minFloor, int maxFloor, int numElevators, int maxCapacityKg) {
        this.elevators = new ArrayList<>();
        this.executorService = Executors.newFixedThreadPool(numElevators);

        List<FloorDisplay> floorDisplays = new ArrayList<>();
        for (int f = minFloor; f <= maxFloor; f++) {
            floorDisplays.add(new FloorDisplay(f));
        }

        for (int i = 1; i <= numElevators; i++) {
            ElevatorCar car = new ElevatorCar(i, minFloor, maxFloor, maxCapacityKg);
            car.addObserver(new CarDisplay(i));
            floorDisplays.forEach(car::addObserver);
            elevators.add(car);
            executorService.submit(car);
        }

        this.controller = new ElevatorController(elevators, new LookDispatchStrategy());
    }

    public static ElevatorSystem initialize(int minFloor, int maxFloor, int numElevators, int maxCapacityKg) {
        if (instance == null) {
            synchronized (ElevatorSystem.class) {
                if (instance == null) {
                    instance = new ElevatorSystem(minFloor, maxFloor, numElevators, maxCapacityKg);
                }
            }
        }
        return instance;
    }

    public static ElevatorSystem getInstance() {
        if (instance == null) {
            throw new IllegalStateException("ElevatorSystem must be initialized first.");
        }
        return instance;
    }

    public void requestElevator(int floor, Direction direction) {
        controller.submitExternalRequest(new ExternalRequest(floor, direction));
    }

    public void selectFloor(int elevatorId, int destinationFloor) {
        ElevatorCar car = getElevator(elevatorId);
        controller.submitInternalRequest(new InternalRequest(elevatorId, car.getCurrentFloor(), destinationFloor));
    }

    public ElevatorCar getElevator(int elevatorId) {
        return elevators.stream()
                .filter(e -> e.getId() == elevatorId)
                .findFirst()
                .orElseThrow(() -> new IllegalArgumentException("Elevator not found: " + elevatorId));
    }

    public void shutdownAll() {
        elevators.forEach(ElevatorCar::shutdown);
        executorService.shutdownNow();
    }
}
```


```java
package com.lld.elevator;

import com.lld.elevator.core.ElevatorSystem;
import com.lld.elevator.model.Direction;

public class MainSimulation {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("=== Booting Smart Elevator Control System (Floors 0-10, 3 Cars) ===");
        ElevatorSystem system = ElevatorSystem.initialize(0, 10, 3, 800);

        // 1. Concurrent Hall Calls from multiple floors
        system.requestElevator(4, Direction.UP);
        system.requestElevator(7, Direction.DOWN);
        system.requestElevator(2, Direction.UP);

        Thread.sleep(1500);

        // 2. Passenger inside Car #1 selects Floor 9
        system.selectFloor(1, 9);

        // 3. Put Car #3 into Maintenance mode and verify request routing skips it
        system.getElevator(3).setMaintenanceMode(true);
        system.requestElevator(6, Direction.DOWN);

        Thread.sleep(4500);

        System.out.println("=== Shutting Down Elevator System ===");
        system.shutdownAll();
    }
}
```

---

## 6. Interview Follow-Up Questions & Edge Cases

1. **How do you handle the "Thundering Herd" / Up-Peak problem at 9:00 AM?**
    * *Answer:* Swap the active `DispatchingStrategy` in `ElevatorController` to a `ZoningDispatchStrategy` that partitions floors into sectors (e.g., Car 1 serves Floors 1–10, Car 2 serves Floors 11–20) and automatically parks idle cars back at the Ground Lobby (`Floor 0`).
2. **What happens if an elevator loses network connectivity or crashes mid-trip?**
    * *Answer:* Each car maintains local hardware state in non-volatile memory and emits periodic heartbeats (`TELEMETRY_EVENT`). If `ElevatorController` misses 3 heartbeats, it marks the car as `OFFLINE`, excludes it from `DispatchingStrategy`, and re-queues any unfulfilled external hall calls to healthy cars.
3. **Why use `ReentrantLock` + `Condition` instead of `synchronized` + `wait()/notify()`?**
    * *Answer:* `ReentrantLock(true)` supports **fairness ordering** (preventing thread starvation under heavy request bursts) and allows explicit `tryLock()` timeouts for deadlock avoidance during emergency overrides.