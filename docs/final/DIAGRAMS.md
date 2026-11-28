# Coin Collector – Pattern Diagrams

These Mermaid diagrams render directly on GitHub. PNG copies are in `docs/final/diagrams`.

## Object Pool – flowchart (Get / Release)

```mermaid
flowchart TD
    A(["Cannon fires / Spawner needs a pickup"]) --> B{"Use Pooling ticked?"}
    B -- "no (before)" --> X["Instantiate a NEW object"]
    X --> X2["...later Destroy it<br/>(garbage collector cleans up = spikes)"]
    B -- "yes (after)" --> C["Pool.Get(position)"]
    C --> D{"Any object in the list<br/>that is turned OFF?"}
    D -- "yes" --> E["Move it into place,<br/>SetActive(true), hand it back"]
    D -- "no" --> F{"List smaller than max size?"}
    F -- "yes" --> G["Instantiate ONE new object,<br/>add it to the list"]
    F -- "no" --> H["Return nothing<br/>(pool is full)"]
    E --> I(["Object is used in the game"])
    G --> I
    I --> J["Ball lands / pickup collected"]
    J --> K["Pool.Release: SetActive(false)<br/>NOT destroyed, waits to be reused"]
    K -.-> D
    classDef bad fill:#F7C6C0,stroke:#A33,color:#3B2A14
    classDef good fill:#CDE7EF,stroke:#0B4A66,color:#3B2A14
    class X,X2 bad
    class E,K good
```

## Object Pool + Factory – UML class diagram

```mermaid
classDiagram
    direction LR
    class SimplePool~T~ {
        -T prefab
        -Transform parent
        -int maxSize
        -List~T~ items
        +int TotalCreated
        +int CountActive
        +Get(position, rotation) T
        +Release(item)
        +Prewarm(count)
    }
    class ObjectSpawner {
        <<Cannon>>
        +SpawnedBall ballPrefab
        +bool usePooling
        +float flightTime
        +float fireInterval
        -FireBall()
        +BallFinished(ball)
    }
    class SpawnedBall {
        +Launch(velocity, owner, target, damage)
        -Finish()
    }
    class PickupFactory {
        <<Factory>>
        +int coinWeight
        +int gemWeight
        +int powerUpWeight
        +CreatePickup(type, position) Pickup
        +CreateRandomPickup(position) Pickup
        +ReturnPickup(pickup)
    }
    class PickupSpawner {
        +int maxActivePickups
        -SpawnOne()
    }
    class Pickup {
        <<abstract>>
        +PickupType Type
        +PickupFactory Owner
    }
    ObjectSpawner "1" *-- "1" SimplePool~T~ : owns (T = SpawnedBall)
    PickupFactory "1" *-- "3" SimplePool~T~ : one per type (T = Pickup)
    SimplePool~T~ o-- SpawnedBall : reuses
    SimplePool~T~ o-- Pickup : reuses
    SpawnedBall --> ObjectSpawner : BallFinished()
    PickupSpawner --> PickupFactory : CreateRandomPickup()
    Pickup --> PickupFactory : ReturnPickup()
    Pickup <|-- Coin
    Pickup <|-- Gem
    Pickup <|-- PowerUp
```

## Observer – who announces, who listens

```mermaid
flowchart LR
    subgraph RAISE["Announcers (call GameEvents.RaiseX)"]
        GM["GameManager<br/>score, treasure, combo,<br/>health, damage, death, win"]
        PK["Pickup<br/>PickupCollected"]
        CN["Cannon (ObjectSpawner)<br/>CannonFired"]
        PSM1["PlayerStateMachine<br/>PlayerStateChanged"]
        ACH1["Achievements<br/>AchievementUnlocked"]
    end
    EV{{"GameEvents<br/>(static event hub - the SUBJECT)"}}
    subgraph LISTEN["Listeners (subscribe in OnEnable, unsubscribe in OnDisable)"]
        HUD["HUD<br/>score, treasure, hearts,<br/>combo, toasts, win/lose"]
        AU["AudioManager<br/>sound effects + music"]
        ACH2["Achievements<br/>progress tracking"]
        TC["TreasureChest<br/>glows on unlock, opens on win"]
        PSM2["PlayerStateMachine<br/>Hurt / Death / Victory"]
    end
    GM --> EV
    PK --> EV
    CN --> EV
    PSM1 --> EV
    ACH1 --> EV
    EV --> HUD
    EV --> AU
    EV --> ACH2
    EV --> TC
    EV --> PSM2
```

## Observer – what happens when a coin is collected

```mermaid
sequenceDiagram
    participant P as Player
    participant C as Coin (Pickup)
    participant GM as GameManager
    participant DLL as C++ DLL
    participant E as GameEvents
    participant H as HUD
    participant A as Achievements
    participant S as AudioManager
    P->>C: walks into trigger
    C->>GM: AddScore(1) / AddTreasure(1)
    GM->>DLL: RegisterCoin(Time.time)
    DLL-->>GM: combo multiplier (x1 to x5)
    GM->>E: RaiseScoreChanged / RaiseComboChanged / RaiseTreasureChanged
    C->>E: RaisePickupCollected(Coin, position)
    E-->>H: update score, treasure, combo text
    E-->>A: count coins, check "First Doubloon"
    E-->>S: play coin sound
    C->>C: Owner.ReturnPickup(this) - back to the pool
    Note over GM,S: GameManager never references the HUD, audio or achievements
```

## State – player state machine

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Normal
    state "Normal play (CanMove = true)" as Normal {
        [*] --> Idle
        Idle --> Run : moving
        Run --> Idle : stopped
        Idle --> Jump : left the ground
        Run --> Jump : left the ground
        Jump --> Idle : landed
    }
    Normal --> Hurt : PlayerDamaged event
    Hurt --> Hurt : hit again (restart stun)
    Hurt --> Normal : stun 0.6 s ends
    Normal --> Death : PlayerDied event
    Hurt --> Death : PlayerDied event
    Normal --> Victory : GameWon event
    Death --> [*] : press R
    Victory --> [*] : press R
    note right of Hurt
        Enter() = CanMove false + knockback
        Every state plays the Animator clip
        with the same name (Idle, Run, Jump,
        Hurt, Death, Victory)
    end note
```

## Profiling – how the before/after test is run

```mermaid
flowchart TD
    A(["Open SampleScene"]) --> B["Select a cannon (Spawner)<br/>Mode = Stress Test, 400 balls / second"]
    B --> C{"Which run?"}
    C -- "Before" --> D["Untick Use Pooling<br/>(Instantiate + Destroy every ball)"]
    C -- "After" --> E["Tick Use Pooling<br/>(reuse up to 500 balls)"]
    D --> F["Open Profiler (Ctrl+7)<br/>Record ~20 s of Play mode"]
    E --> F
    F --> G["Read: CPU frame time (ms),<br/>GC Alloc per frame,<br/>Instantiate calls, spikes"]
    G --> H["Screenshot the graph +<br/>Hierarchy view of the frame"]
    H --> I{"Both runs captured?"}
    I -- "no" --> C
    I -- "yes" --> J(["Compare in a table:<br/>before vs after"])
```

