# Quality and testing

## Automated pipeline

The final GitHub Actions workflow ran on pushes and pull requests across branches. Its purpose was to provide a consistent integration check rather than relying only on each team member's local development environment. It performed the following steps:

1. configured Amazon Corretto JDK 21;
2. restored the Maven cache;
3. compiled and ran Maven tests;
4. uploaded Surefire reports;
5. packaged the application;
6. uploaded the application JAR;
7. generated and uploaded JaCoCo coverage;
8. generated JavaDocs;
9. published JavaDocs from the main branch.

The preserved final screenshot records 63 tests passing with zero failures, errors or skips and a successful JaCoCo analysis across 33 classes. This provides evidence of the final pipeline state, although it should not be interpreted as proof that every UI workflow was fully automated.

![Successful CI test execution](images/ci-test-run.png)

## Test scope

The final repository contains test classes for:

- account registration and authentication;
- password hashing;
- username and password validation;
- database-service behaviour;
- distraction creation and mutation;
- login, home, and main-controller behaviour.

The adjacent QA plan also called for manual verification of session start/end behaviour, button state, FXML/controller bindings, and the running JavaFX interface.

## Headless GUI constraints

JavaFX tests can require a display or toolkit initialisation that is unavailable on a standard CI runner. The team history shows explicit work around headless controller tests. A stronger long-term design would keep behavioural rules in UI-independent services and reserve JavaFX tests for a smaller integration layer, reducing the amount of core behaviour dependent on a graphical environment.

## Limitations

- Passing tests do not establish complete behavioural or usability coverage.
- The screenshot represents one final run, not the entire project history.
- User-testing records were reviewed as project context but are not reproduced because they contain participant-specific material.
- Some tests were contributed collaboratively, so this case study does not claim individual authorship of the entire suite.
