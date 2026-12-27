# Component D. Architecture Diagrams & Data Model

Standard: ISO/IEC/IEEE 42010:2022
Source code path: `math_learning_app/lib/`

## Context Diagram (C4 L1)

```mermaid
flowchart LR
    Child["Child (ages 4-5)"] -- "touch & finger strokes" --> App["Math App (Flutter)"]
    Parent["Parent / Educator"] -- "view progress & limits" --> App
    App -- "audio / visual cues" --> Child
    App -- "render / audio API" --> OS["Device OS (Android / iOS)"]
```

## Container Diagram (C4 L2)

```mermaid
flowchart TB
    subgraph Device["Mobile Device (Offline-First)"]
        UI["Flutter UI (QuestMapWidget, ExerciseWidget, TracingCanvas)"]
        BLoC["BLoC / Cubit (QuestBloc, TaskBloc, TraceCubit)"]
        Validator["TracingValidator (Riskiest Component)"]
        Hive["Hive Local Store (ProgressBox, TaskBox)"]
    end
    UI -- "events" --> BLoC
    BLoC -- "states" --> UI
    BLoC -- "stroke points" --> Validator
    Validator -- "ValidationResult" --> BLoC
    BLoC -- "read / write" --> Hive
```

## Component Diagram (C4 L3)

Component names match `math_learning_app/lib/`: `QuestMapWidget`, `ExerciseWidget`, `TracingCanvas`, `QuestBloc`, `TaskBloc`, `TraceCubit`, `TracingValidator`, `TaskRepository`, `ProgressRepository`, `AudioService`.

## Sequence Diagram — Core User Flow

```mermaid
sequenceDiagram
    autonumber
    actor Child
    participant UI as TracingCanvas
    participant Cubit as TraceCubit
    participant Val as TracingValidator
    participant Repo as ProgressRepository
    participant Hive as HiveBox

    Child->>UI: Draw finger stroke (digit 3)
    UI->>Cubit: StrokeSubmitted(points)
    Cubit->>Val: validate(points, template3)
    Val-->>Cubit: ValidationResult(accepted: true)
    Cubit->>Repo: markTaskCompleted(levelId, taskId)
    Repo->>Hive: put(progressKey, updatedState)
    Hive-->>Repo: ok
    Cubit-->>UI: TaskPassedState(nextTask)
```

## Data Model

- **`ChildProfile`:** `id`, `ageTier` (`4_5`), `dailyLimitMinutes`, `soundMuted`
- **`LevelProgress`:** `levelId`, `status` (`locked | active | completed`), `completedTasks` (`0..5`), `updatedAt`
- **`TaskItem`:** `id`, `levelId`, `type` (`count | recognize | match | trace`), `targetValue`, `assetsRef`
- **`StrokeSample`:** `x`, `y`, `timestampMs`