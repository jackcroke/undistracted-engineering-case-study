# UnDistracted: Desktop Productivity Application Case Study

UnDistracted was a five-person QUT CAB302 team project which aimed to help students understand and reduce distractions during study sessions. The JavaFX desktop application allowed users to create accounts, run and switch timed sessions, record distractions as they occurred, review session history, analyse patterns and export selected data. By encouraging users to record what distracted them and why, the application sought to build self-awareness rather than only measuring time spent studying.

My main contribution covered authentication and SQLite persistence, the application service layer, continuous integration, database refactoring, session management, analytics, CSV export and timer usability. This account is informed by non-merge commits attributed to my `jackcroke` Git identity rather than being based only on recollection; see [docs/contributions.md](docs/contributions.md).

> This is an individual, documentation-only case study. It is not the canonical team repository and does not redistribute the application source, team communications, assessment reports, user-testing records, or local databases.

## Product goal

Many productivity tools focus on measuring time, blocking applications or gamifying focus. The team's concept instead focused on deliberate self-awareness. During a study session a user records what interrupted them, allowing categories, notes, timing and broader trends to be examined afterwards. This presented a more qualitative view of distraction triggers rather than treating every loss of focus as the same event.

The final feature set included:

- registration and login with password validation and hashing;
- persistent, user-scoped study sessions and settings;
- configurable distraction categories and optional notes;
- starting, pausing, switching, resuming, and ending sessions;
- persistent per-session timers;
- distraction editing, deletion, and undo;
- session history and multi-session analytics;
- CSV export;
- a responsive JavaFX/FXML interface.

## Architecture

```mermaid
flowchart LR
    Views[JavaFX FXML views] --> Controllers[JavaFX controllers]
    Controllers --> Context[Application context]
    Context --> Accounts[Account service]
    Context --> Sessions[Session service]
    Context --> Distractions[Distraction service]
    Context --> Settings[Settings service]
    Accounts --> DB[(SQLite)]
    Sessions --> DB
    Distractions --> DB
    Settings --> DB
    Controllers --> Analytics[Analytics and CSV export]
```

The SQLite schema associated accounts with study sessions, distractions, settings and timer state. Foreign keys and indexes supported user isolation and the common session/distraction queries, while a unique active-session constraint encoded an important application invariant at the persistence layer rather than relying on UI state alone.

See [docs/architecture.md](docs/architecture.md) for more detail.

## Quality engineering

The project used Maven, JUnit 5, GitHub Actions, JaCoCo and generated JavaDocs. The team QA plan called for feature branches, pull requests, green CI, review before merge, database-service testing, controller testing and manual JavaFX checks. This was intended to reduce integration problems given several team members were developing connected UI and persistence features at the same time.

The preserved final CI run shows 63 tests passing with no failures, errors, or skipped tests:

![Successful GitHub Actions test run](docs/images/ci-test-run.png)

Testing scope and limitations are discussed in [docs/quality-and-testing.md](docs/quality-and-testing.md).

## Engineering lessons

- A desktop application still benefits from explicit service boundaries and database invariants.
- GUI state, session state, timer state, and persistence can become tightly coupled unless lifecycle ownership is clear.
- Headless CI complicates JavaFX controller testing and should influence how UI logic is separated.
- Analytics work becomes easier when timestamps and user ownership are modelled consistently from the beginning.
- Generated databases and WAL files should be excluded before the first commit, not after they appear in history.
- Large late-stage feature integrations increase regression risk even when the final CI result is green.

## Evidence base

This case study was prepared from:

- 19 non-merge commits authored as `jackcroke`;
- commit-level file changes and statistics;
- the final repository structure, schema, tests, Maven configuration, and CI workflow;
- adjacent project brief, feature, QA, test-case, user-story, user-testing, and analysis documents;
- the preserved successful CI screenshot.

No application database, account information, team username index, communication records, assessment archive, report, presentation, video, or raw user-testing document is included.

## Attribution

UnDistracted was collaborative university assessment work. The product, requirements, interface, codebase, tests, and delivery were team outcomes. See [ATTRIBUTION.md](ATTRIBUTION.md).

No licence is granted for reuse of this case study or the underlying team project.
