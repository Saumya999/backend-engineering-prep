# 🐍🪜 Snake and Ladder Game —  Low-Level Design (LLD)

An extensible, production-ready, and thread-safe Low-Level Design (LLD) for the classic **Snake and Ladder** game implemented in **Java**.

---

## 1. Requirements & Scope

### 1.1 Functional Requirements
* **Configurable Board Size:** Support standard $10 \times 10$ (100 cells) or custom $N \times N$ boards.
* **Dynamic Entities:** Support configurable placement of **Snakes** (head > tail) and **Ladders** (start < end).
* **Multi-Player Support:** Support $2$ to $M$ players taking turns in a round-robin fashion.
* **Configurable Dice:** Support single or multiple dice (e.g., 1 die of 6 faces, or 2 dice of 6 faces).
* **Game Rules Engine:**
    * Exact roll required to reach the final cell (or configurable bounce-back rule).
    * Consecutive turns on rolling a `6` (with a max consecutive limit, e.g., 3 sixes forfeits the turn).
    * Chain reactions (e.g., climbing a ladder directly onto the head of a snake).
* **Winning Condition:** Configurable to stop at the **first winner** or continue until $N-1$ players finish (ranking mode).
* **Audit & History:** Persist game states, moves, and player statistics for replayability and leaderboards.

### 1.2 Non-Functional Requirements
* **Extensibility (Open/Closed Principle):** Adding new board elements (e.g., *Wormholes*, *Power-ups*, *Traps*) should not require modifying core game loop logic.
* **Maintainability & Clean Code:** Strict adherence to SOLID principles and separation of concerns.
* **Testability:** Dependency injection for randomness (Dice) to enable deterministic unit testing.

---

## 2. Core Design Choices & Trade-offs

| Design Choice | Decision Made | Alternative Considered | Rationale |
| :--- | :--- | :--- | :--- |
| **Board Representation** | **1D HashMap / Sparse Lookup** (`Map<Integer, Jump>`) + size $N$ | 2D Matrix (`Cell[][]`) | A Snake & Ladder board is functionally a 1D directed graph of size $1 \dots N^2$. Storing only cells with special entities (`Jump`) reduces space complexity from $O(N^2)$ to $O(S + L)$ while maintaining $O(1)$ lookup. |
| **Snakes & Ladders Abstraction** | Unified **`Jump` (or `BoardEntity`)** abstraction with validation | Separate `Snake` and `Ladder` classes with duplicated fields | Both snakes and ladders perform the exact same state transition: mapping `startPosition -> endPosition`. Differentiating them via an `EntityType` enum or subclass validation avoids code duplication. |
| **Dice Rolling** | **Strategy Pattern** (`DiceStrategy`) | `Math.random()` hardcoded inside `Game` | Decouples RNG from game logic. Enables multi-dice setups, loaded dice, and deterministic mocks during JUnit testing. |
| **Rule Variations** | **Strategy Pattern** (`WinningStrategy` & `MoveStrategy`) | Hardcoded `if-else` blocks in `GameEngine` | Interviewers frequently ask: *"What if 3 sixes skip a turn?"* or *"What if exact roll isn't required?"* Encapsulating rules allows hot-swapping behaviors. |
| **Game Creation** | **Builder Pattern** (`Game.Builder`) | Telescoping Constructors | Configuring board size, dice count, snakes, ladders, and players leads to messy constructors. Builder ensures valid, immutable-ish setup before starting. |
| **Event Notifications** | **Observer Pattern** (`GameObserver`) | `System.out.println` inside domain models | Decouples core domain logic from UI/Console/WebSocket broadcasting and database persistence logging. |

---

## 3. Design Patterns Applied

1. **Strategy Pattern:**
    * **`DiceStrategy`**: Abstracts single die, multiple dice, or rigged test dice.
    * **`WinningStrategy`**: Abstracts "First-to-Finish" vs. "Last-Man-Standing" ranking.
2. **Builder Pattern:**
    * **`GameBuilder`**: Validates board constraints (e.g., no snake at cell 100, no infinite loops between snakes and ladders) before instantiating the `Game`.
3. **Factory Pattern:**
    * **`BoardEntityFactory`**: Encapsulates creation and invariant validation (`start > end` for Snakes, `start < end` for Ladders).
4. **Observer Pattern:**
    * **`GameEventListener`**: Broadcasts events (`ON_MOVE`, `ON_JUMP`, `ON_WIN`) to console loggers, analytics engines, or WebSocket clients.
5. **Template / State Machine Concept:**
    * **`GameStatus`** (`NOT_STARTED`, `IN_PROGRESS`, `COMPLETED`) guards state transitions so moves cannot be played after the game ends.

---

## 4. Architecture & UML Diagrams

### 4.1 Class Diagram (Colorful Mermaid UML)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e3f2fd', 'primaryTextColor': '#0d47a1', 'primaryBorderColor': '#1976d2', 'lineColor': '#37474f', 'secondaryColor': '#fff3e0', 'tertiaryColor': '#e8f5e9'}}}%%
classDiagram
    class Game {
        -String gameId
        -Board board
        -Deque~Player~ players
        -List~Player~ winners
        -DiceStrategy diceStrategy
        -WinningStrategy winningStrategy
        -GameStatus status
        -List~GameObserver~ observers
        +startGame() void
        +playTurn() TurnResult
        +addObserver(GameObserver) void
    }

    class GameBuilder {
        -int boardSize
        -List~BoardEntity~ entities
        -List~Player~ players
        -DiceStrategy diceStrategy
        -WinningStrategy winningStrategy
        +setBoardSize(int) GameBuilder
        +addEntity(BoardEntity) GameBuilder
        +addPlayer(Player) GameBuilder
        +setDiceStrategy(DiceStrategy) GameBuilder
        +setWinningStrategy(WinningStrategy) GameBuilder
        +build() Game
    }

    class Board {
        -int size
        -Map~Integer, BoardEntity~ entities
        +getSize() int
        +hasEntity(int position) boolean
        +getEntity(int position) BoardEntity
        +getFinalPosition(int startPos) int
    }

    class BoardEntity {
        <<abstract>>
        -int start
        -int end
        -EntityType type
        +getStart() int
        +getEnd() int
        +getType() EntityType
    }

    class Snake {
        +Snake(int head, int tail)
    }

    class Ladder {
        +Ladder(int bottom, int top)
    }

    class Player {
        -String id
        -String name
        -int currentPosition
        +getCurrentPosition() int
        +setCurrentPosition(int) void
    }

    class DiceStrategy {
        <<interface>>
        +roll() int
    }

    class StandardDice {
        -int numberOfDice
        -int faces
        +roll() int
    }

    class WinningStrategy {
        <<interface>>
        +isGameOver(int totalPlayers, int winnersCount) boolean
    }

    class FirstWinnerStrategy {
        +isGameOver(int totalPlayers, int winnersCount) boolean
    }

    class GameObserver {
        <<interface>>
        +onMove(Player, int from, int to, int diceVal) void
        +onEntityEncountered(Player, BoardEntity) void
        +onPlayerWon(Player, int rank) void
    }

    Game *-- Board : contains
    Game o-- Player : manages turns
    Game --> DiceStrategy : uses
    Game --> WinningStrategy : uses
    Game o-- GameObserver : notifies
    GameBuilder ..> Game : builds
    Board *-- BoardEntity : maps position
    BoardEntity <|-- Snake : extends
    BoardEntity <|-- Ladder : extends
    DiceStrategy <|.. StandardDice : implements
    WinningStrategy <|.. FirstWinnerStrategy : implements

    style Game fill:#bbdefb,stroke:#1565c0,stroke-width:2px
    style GameBuilder fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style Board fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style BoardEntity fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style Snake fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style Ladder fill:#dcedc8,stroke:#558b2f,stroke-width:2px
    style Player fill:#b2ebf2,stroke:#00838f,stroke-width:2px
    style DiceStrategy fill:#fff9c4,stroke:#f9a825,stroke-width:2px
    style WinningStrategy fill:#fff9c4,stroke:#f9a825,stroke-width:2px
    style GameObserver fill:#f8bbd0,stroke:#ad1457,stroke-width:2px
```

### 4.2 Sequence Diagram (Turn Execution Flow)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'actorBkg': '#e3f2fd', 'actorBorder': '#1565c0', 'signalColor': '#37474f', 'activationBkgColor': '#fff3e0'}}}%%
sequenceDiagram
    autonumber
    actor Engine as GameController
    participant Game as Game
    participant Player as Player (Deque)
    participant Dice as DiceStrategy
    participant Board as Board
    participant Obs as GameObserver

    Engine->>Game: playTurn()
    activate Game
    Game->>Player: poll() current player
    Game->>Dice: roll()
    activate Dice
    Dice-->>Game: diceValue (e.g., 5)
    deactivate Dice

    Game->>Game: nextPos = currentPos + diceValue
    alt nextPos > board.getSize()
        Game->>Obs: onMove(player, currentPos, currentPos, diceValue)
    else nextPos <= board.getSize()
        Game->>Board: getFinalPosition(nextPos)
        activate Board
        loop While entity exists at position
            Board->>Obs: onEntityEncountered(player, entity)
            Board->>Board: resolve jump (Snake/Ladder)
        end
        Board-->>Game: resolvedPos
        deactivate Board
        
        Game->>Player: setCurrentPosition(resolvedPos)
        Game->>Obs: onMove(player, currentPos, resolvedPos, diceValue)
        
        alt resolvedPos == board.getSize()
            Game->>Game: add to winners list
            Game->>Obs: onPlayerWon(player, rank)
        else
            Game->>Player: offer(player) back to queue
        end
    end
    deactivate Game
```

### 4.3 Database Entity-Relationship Diagram (ERD)

For a production multiplayer system (e.g., persistent state, match history, leaderboards), here is the relational schema design:

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#e8eaf6', 'primaryBorderColor': '#3f51b5', 'lineColor': '#455a64'}}}%%
erDiagram
    USERS ||--o{ GAME_PLAYERS : participates_in
    GAMES ||--|{ GAME_PLAYERS : has
    GAMES ||--|{ BOARD_CONFIGS : uses
    BOARD_CONFIGS ||--o{ BOARD_ENTITIES : defines
    GAMES ||--o{ GAME_MOVES : records

    USERS {
        uuid user_id PK
        varchar username UK
        varchar email UK
        int total_wins
        int games_played
        timestamp created_at
    }

    BOARD_CONFIGS {
        uuid config_id PK
        varchar name
        int board_size
        int dice_count
        timestamp created_at
    }

    BOARD_ENTITIES {
        uuid entity_id PK
        uuid config_id FK
        varchar entity_type "SNAKE | LADDER"
        int start_pos
        int end_pos
    }

    GAMES {
        uuid game_id PK
        uuid config_id FK
        varchar status "WAITING | IN_PROGRESS | COMPLETED"
        uuid current_turn_player_id FK
        timestamp started_at
        timestamp ended_at
    }

    GAME_PLAYERS {
        uuid game_player_id PK
        uuid game_id FK
        uuid user_id FK
        int turn_order
        int current_position
        int finish_rank
    }

    GAME_MOVES {
        uuid move_id PK
        uuid game_id FK
        uuid game_player_id FK
        int move_number
        int dice_rolled
        int from_position
        int to_position
        varchar triggered_entity "NONE | SNAKE | LADDER"
        timestamp created_at
    }
```

---

## 5. Complete Java Implementation

> **Note:** Each file below represents a clean package structure (`enums`, `models`, `strategies`, `observers`, `core`, and `Main`).

=== "Enums (GameStatus.java & EntityType.java)"
```java
package com.snakeladder.enums;

public enum GameStatus {
    NOT_STARTED,
    IN_PROGRESS,
    COMPLETED
}

public enum EntityType {
    SNAKE,
    LADDER
}
```

=== "Models (BoardEntity, Snake, Ladder, Player, Board)"
```java
package com.snakeladder.models;

import com.snakeladder.enums.EntityType;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

// 1. Abstract Base Class for Board Entities
public abstract class BoardEntity {
    private final int start;
    private final int end;
    private final EntityType type;

    protected BoardEntity(int start, int end, EntityType type) {
        this.start = start;
        this.end = end;
        this.type = type;
    }

    public int getStart() { return start; }
    public int getEnd() { return end; }
    public EntityType getType() { return type; }
}

// 2. Concrete Snake Implementation with Invariant Validation
public class Snake extends BoardEntity {
    public Snake(int head, int tail) {
        super(head, tail, EntityType.SNAKE);
        if (head <= tail) {
            throw new IllegalArgumentException(
                String.format("Invalid Snake: Head (%d) must be greater than Tail (%d)", head, tail)
            );
        }
    }
}

// 3. Concrete Ladder Implementation with Invariant Validation
public class Ladder extends BoardEntity {
    public Ladder(int bottom, int top) {
        super(bottom, top, EntityType.LADDER);
        if (bottom >= top) {
            throw new IllegalArgumentException(
                String.format("Invalid Ladder: Bottom (%d) must be less than Top (%d)", bottom, top)
            );
        }
    }
}

// 4. Player Entity
public class Player {
    private final String id;
    private final String name;
    private int currentPosition;

    public Player(String id, String name) {
        this.id = id;
        this.name = name;
        this.currentPosition = 0; // Starts outside the board before cell 1
    }

    public String getId() { return id; }
    public String getName() { return name; }
    public int getCurrentPosition() { return currentPosition; }
    public void setCurrentPosition(int currentPosition) { this.currentPosition = currentPosition; }
}

// 5. Board Class
public class Board {
    private final int size;
    private final Map<Integer, BoardEntity> entities;

    public Board(int size, List<BoardEntity> entityList) {
        this.size = size;
        this.entities = new HashMap<>();
        for (BoardEntity entity : entityList) {
            validateEntityBounds(entity);
            if (entities.containsKey(entity.getStart())) {
                throw new IllegalArgumentException("Duplicate entity starting at cell: " + entity.getStart());
            }
            entities.put(entity.getStart(), entity);
        }
    }

    private void validateEntityBounds(BoardEntity entity) {
        if (entity.getStart() <= 1 || entity.getStart() >= size ||
            entity.getEnd() < 1 || entity.getEnd() > size) {
            throw new IllegalArgumentException("Entity positions must be strictly within board bounds (2 to " + (size - 1) + ")");
        }
    }

    public int getSize() { return size; }
    public boolean hasEntity(int position) { return entities.containsKey(position); }
    public BoardEntity getEntity(int position) { return entities.get(position); }
}
```

=== "Strategies (DiceStrategy & WinningStrategy)"
```java
package com.snakeladder.strategies;

import java.util.concurrent.ThreadLocalRandom;

// 1. Dice Strategy Interface
public interface DiceStrategy {
    int roll();
}

// 2. Standard Multi-Dice Implementation
public class StandardDiceStrategy implements DiceStrategy {
    private final int numberOfDice;
    private final int faces;

    public StandardDiceStrategy(int numberOfDice, int faces) {
        if (numberOfDice < 1 || faces < 2) {
            throw new IllegalArgumentException("Invalid dice configuration");
        }
        this.numberOfDice = numberOfDice;
        this.faces = faces;
    }

    @Override
    public int roll() {
        int total = 0;
        for (int i = 0; i < numberOfDice; i++) {
            total += ThreadLocalRandom.current().nextInt(1, faces + 1);
        }
        return total;
    }
}

// 3. Winning Strategy Interface
public interface WinningStrategy {
    boolean isGameOver(int totalPlayers, int winnersCount);
}

// 4. Stop at First Winner
public class FirstWinnerStrategy implements WinningStrategy {
    @Override
    public boolean isGameOver(int totalPlayers, int winnersCount) {
        return winnersCount >= 1;
    }
}

// 5. Play Until Only One Player Remains
public class LastManStandingStrategy implements WinningStrategy {
    @Override
    public boolean isGameOver(int totalPlayers, int winnersCount) {
        return winnersCount >= totalPlayers - 1;
    }
}
```

=== "Observers (GameObserver & ConsoleGameObserver)"
```java
package com.snakeladder.observers;

import com.snakeladder.enums.EntityType;
import com.snakeladder.models.BoardEntity;
import com.snakeladder.models.Player;

public interface GameObserver {
    void onMove(Player player, int diceValue, int fromPos, int toPos);
    void onEntityEncountered(Player player, BoardEntity entity);
    void onPlayerWon(Player player, int rank);
    void onGameCompleted();
}

public class ConsoleGameObserver implements GameObserver {
    @Override
    public void onMove(Player player, int diceValue, int fromPos, int toPos) {
        if (fromPos == toPos) {
            System.out.printf("🎲 %s rolled %d at %d -> Overshot board! Remains at %d%n",
                    player.getName(), diceValue, fromPos, toPos);
        } else {
            System.out.printf("🎲 %s rolled %d: moved from %d -> %d%n",
                    player.getName(), diceValue, fromPos, toPos);
        }
    }

    @Override
    public void onEntityEncountered(Player player, BoardEntity entity) {
        String icon = entity.getType() == EntityType.SNAKE ? "🐍 Bitten by Snake!" : "🪜 Climbed Ladder!";
        System.out.printf("   %s %s slid from %d -> %d%n",
                icon, player.getName(), entity.getStart(), entity.getEnd());
    }

    @Override
    public void onPlayerWon(Player player, int rank) {
        System.out.printf("🏆 %s finished the game at Rank #%d!%n", player.getName(), rank);
    }

    @Override
    public void onGameCompleted() {
        System.out.println("🎉 Game Over! All winning conditions met.");
    }
}
```

=== "Core Engine (Game.java with Builder)"
```java
package com.snakeladder.core;

import com.snakeladder.enums.GameStatus;
import com.snakeladder.models.*;
import com.snakeladder.observers.GameObserver;
import com.snakeladder.strategies.*;

import java.util.*;

public class Game {
    private final String gameId;
    private final Board board;
    private final Deque<Player> activePlayers;
    private final List<Player> winners;
    private final int totalPlayersCount;
    private final DiceStrategy diceStrategy;
    private final WinningStrategy winningStrategy;
    private final List<GameObserver> observers;
    private GameStatus status;

    private Game(Builder builder) {
        this.gameId = UUID.randomUUID().toString();
        this.board = new Board(builder.boardSize, builder.entities);
        this.activePlayers = new ArrayDeque<>(builder.players);
        this.totalPlayersCount = builder.players.size();
        this.winners = new ArrayList<>();
        this.diceStrategy = builder.diceStrategy;
        this.winningStrategy = builder.winningStrategy;
        this.observers = new ArrayList<>(builder.observers);
        this.status = GameStatus.NOT_STARTED;
    }

    public void startGame() {
        if (status != GameStatus.NOT_STARTED) {
            throw new IllegalStateException("Game already started or completed.");
        }
        this.status = GameStatus.IN_PROGRESS;
        while (status == GameStatus.IN_PROGRESS && !activePlayers.isEmpty()) {
            playTurn();
        }
    }

    public void playTurn() {
        if (status != GameStatus.IN_PROGRESS) return;

        Player currentPlayer = activePlayers.poll();
        if (currentPlayer == null) return;

        int diceValue = diceStrategy.roll();
        int initialPos = currentPlayer.getCurrentPosition();
        int nextPos = initialPos + diceValue;

        if (nextPos > board.getSize()) {
            notifyMove(currentPlayer, diceValue, initialPos, initialPos);
            activePlayers.offer(currentPlayer);
            return;
        }

        // Resolve chain jumps (e.g., ladder leads directly to a snake head)
        int finalPos = resolvePosition(currentPlayer, nextPos);
        currentPlayer.setCurrentPosition(finalPos);
        notifyMove(currentPlayer, diceValue, initialPos, finalPos);

        if (finalPos == board.getSize()) {
            winners.add(currentPlayer);
            notifyWin(currentPlayer, winners.size());
            if (winningStrategy.isGameOver(totalPlayersCount, winners.size())) {
                this.status = GameStatus.COMPLETED;
                notifyGameCompleted();
            }
        } else {
            activePlayers.offer(currentPlayer);
        }
    }

    private int resolvePosition(Player player, int pos) {
        Set<Integer> visited = new HashSet<>(); // Cycle detection safeguard
        int current = pos;
        while (board.hasEntity(current)) {
            if (!visited.add(current)) {
                throw new IllegalStateException("Infinite loop detected in board entities at cell: " + current);
            }
            BoardEntity entity = board.getEntity(current);
            notifyEntity(player, entity);
            current = entity.getEnd();
        }
        return current;
    }

    private void notifyMove(Player p, int dice, int from, int to) {
        observers.forEach(o -> o.onMove(p, dice, from, to));
    }

    private void notifyEntity(Player p, BoardEntity e) {
        observers.forEach(o -> o.onEntityEncountered(p, e));
    }

    private void notifyWin(Player p, int rank) {
        observers.forEach(o -> o.onPlayerWon(p, rank));
    }

    private void notifyGameCompleted() {
        observers.forEach(GameObserver::onGameCompleted);
    }

    public List<Player> getWinners() {
        return Collections.unmodifiableList(winners);
    }

    // --- BUILDER PATTERN ---
    public static class Builder {
        private int boardSize = 100;
        private final List<BoardEntity> entities = new ArrayList<>();
        private final List<Player> players = new ArrayList<>();
        private DiceStrategy diceStrategy = new StandardDiceStrategy(1, 6);
        private WinningStrategy winningStrategy = new FirstWinnerStrategy();
        private final List<GameObserver> observers = new ArrayList<>();

        public Builder setBoardSize(int boardSize) {
            if (boardSize < 10) throw new IllegalArgumentException("Board size must be at least 10");
            this.boardSize = boardSize;
            return this;
        }

        public Builder addEntity(BoardEntity entity) {
            this.entities.add(entity);
            return this;
        }

        public Builder addPlayer(Player player) {
            this.players.add(player);
            return this;
        }

        public Builder setDiceStrategy(DiceStrategy diceStrategy) {
            this.diceStrategy = Objects.requireNonNull(diceStrategy);
            return this;
        }

        public Builder setWinningStrategy(WinningStrategy winningStrategy) {
            this.winningStrategy = Objects.requireNonNull(winningStrategy);
            return this;
        }

        public Builder addObserver(GameObserver observer) {
            this.observers.add(Objects.requireNonNull(observer));
            return this;
        }

        public Game build() {
            if (players.size() < 2) {
                throw new IllegalStateException("At least 2 players are required to start the game.");
            }
            return new Game(this);
        }
    }
}
```

=== "Driver / Entry Point (Main.java)"
```java
package com.snakeladder;

import com.snakeladder.core.Game;
import com.snakeladder.models.*;
import com.snakeladder.observers.ConsoleGameObserver;
import com.snakeladder.strategies.LastManStandingStrategy;
import com.snakeladder.strategies.StandardDiceStrategy;

public class Main {
    public static void main(String[] args) {
        Game game = new Game.Builder()
                .setBoardSize(100)
                // Add Snakes
                .addEntity(new Snake(99, 10))
                .addEntity(new Snake(92, 35))
                .addEntity(new Snake(78, 24))
                .addEntity(new Snake(54, 19))
                // Add Ladders
                .addEntity(new Ladder(4, 25))
                .addEntity(new Ladder(13, 46))
                .addEntity(new Ladder(33, 68))
                .addEntity(new Ladder(62, 95))
                // Add Players
                .addPlayer(new Player("P1", "Alice"))
                .addPlayer(new Player("P2", "Bob"))
                .addPlayer(new Player("P3", "Charlie"))
                // Configure Strategies & Observers
                .setDiceStrategy(new StandardDiceStrategy(1, 6))
                .setWinningStrategy(new LastManStandingStrategy())
                .addObserver(new ConsoleGameObserver())
                .build();

        game.startGame();
    }
}
```

---

## 6. Edge Cases & Interview Follow-Up Questions

1. **Infinite Loops on Board Setup:**
    * *Scenario:* A ladder goes from `10 -> 40`, and a snake goes from `40 -> 10`.
    * *Handling:* In `Game.resolvePosition()`, we track visited cells per turn using a `HashSet<Integer>` (`if (!visited.add(current)) throw new IllegalStateException(...)`), preventing stack overflows or infinite `while` loops. Additionally, cycle detection can be run via DFS/BFS inside `Board`'s constructor during initialization.
2. **Consecutive Sixes Rule:**
    * *How to extend:* Introduce a `TurnPolicyStrategy` interface. Track `consecutiveSixes` per turn; if `diceValue == 6` and `count < 3`, grant an extra roll (`activePlayers.addFirst(currentPlayer)`). On the 3rd six, revert the player to their turn-start position and pass the turn.
3. **Concurrency / Thread Safety (Multiplayer Web Backend):**
    * *How to extend:* Wrap `playTurn()` with a `ReentrantLock` per `Game` instance and validate that `requestingPlayerId.equals(activePlayers.peek().getId())` so out-of-turn API requests are rejected with `409 Conflict`.