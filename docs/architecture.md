# Architecture

## Desktop application boundary

UnDistracted was implemented as a single-process Java 21 desktop application. JavaFX controllers managed user interactions and FXML views, while SQLite provided durable local persistence. This approach kept deployment straightforward for the assignment while still supporting a multi-user data model on the same device.

The application context owned the live database connection and current authenticated user. On login it created user-scoped settings, session and distraction services, while logout cleared those references. This centralised lifecycle management and reduced repeated wiring across controllers, although it also made correct login/logout sequencing important.

## Persistence model

The final schema included:

- **accounts:** unique usernames and password material;
- **study sessions:** user-owned start/end records;
- **distractions:** timestamped categories and optional notes belonging to a session;
- **settings:** per-user configuration and presets;
- **session timers:** persistent remaining-time and running state.

Foreign-key cascades maintained ownership relationships. Indexes supported session and distraction queries. A unique active-session index encoded the default rule that a user should not have conflicting active sessions.

## Service responsibilities

- **AccountService:** registration and authentication.
- **SessionService:** start, end, resume, switch, delete, list, and timer persistence.
- **DistractionService:** log, list, edit, delete, and undo distraction events.
- **SettingsService:** typed settings, category presets, ordering, and timer defaults.
- **AppContext:** database and authenticated-user lifecycle.
- **Controllers:** JavaFX state, navigation, input handling, tables, charts, and dialogs.
- **CsvExporter:** export of selected session data.

## Core session flow

```mermaid
sequenceDiagram
    actor User
    participant UI as JavaFX controller
    participant Context as AppContext
    participant Sessions as SessionService
    participant Distractions as DistractionService
    participant DB as SQLite

    User->>UI: Log in
    UI->>Context: Bind authenticated account
    Context->>Sessions: Create user-scoped service
    Context->>Distractions: Create session-aware service
    User->>UI: Start study session
    UI->>Sessions: Start session and initialise timer
    Sessions->>DB: Persist session/timer
    User->>UI: Log distraction
    UI->>Distractions: Save category and note
    Distractions->>DB: Persist event for active session
    User->>UI: End session
    UI->>Sessions: Store completion state
    User->>UI: Review analytics/export
```

## Architectural trade-offs

SQLite kept deployment simple and suited the local desktop scope of UnDistracted, but placed lifecycle, concurrency, migration and test-isolation responsibilities inside the application. It was thus a proportionate choice for the project rather than necessarily the ideal persistence layer for a broader multi-device product.

JavaFX allowed a native desktop workflow but made automated controller testing harder in headless CI. Separating stateful logic into services reduced the amount of behaviour that required a graphical environment.

The application evolved through several persistence models and compatibility layers. The broad database refactor demonstrates responsiveness to changing requirements, although earlier consolidation would have reduced duplicate APIs and the amount of late integration work required.
