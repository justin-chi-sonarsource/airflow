# Template: test conventions

## How to use this template

- **Destination:** `.gitar/review/test-conventions.md`.
- **What belongs here:** how tests are organized and what each tier may touch, so Gitar's test suggestions fit your setup. Gitar already reviews test quality, and test commands go in `project-facts.md`. Leave those out.
- Keep the final file under about 25 lines.
- When a confirmed invariant requires a specific test, also draft a check rule from `rule-invariant-test-coverage.md`. When the team requires a test for every behavior change, draft one from `rule-tests-required.md`.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which test tiers exist, how are they marked, and which run on every PR?
2. What may each tier touch: network, database, containers, clock, filesystem?
3. Which base classes, fixtures, or builders should new tests use?
4. Must every change of a certain kind add or extend a specific test?

## Final file

# Test conventions

- **Tiers:** <tier>: marked with `<tag or folder>`, runs <when>, and may touch <resources>.
- **Base classes and fixtures:** `<class or fixture>` for <purpose> (source: `<file>`).
- **External services:** faked with <tool or pattern>.
- **Required tests:** <kind of change> must add or extend <test type> (model: `<file>`).

## Example (delete before committing)

- **Tiers:** unit tests have no tag, run on every PR, and touch no network or database. Integration tests use `@Tag("integration")` and Testcontainers, and run on every PR. Tests tagged `@Tag("slow")` run nightly.
- **Base classes and fixtures:** `AbstractIntegrationTest` starts the database container, and `TestData.order()` builds a valid order (source: `src/test/kotlin/support/`).
- **External services:** HTTP clients are faked with WireMock stubs in `src/test/resources/stubs/`.
- **Required tests:** a new account-owned repository must extend `AccountIsolationTest` (model: `OrderRepositoryIsolationTest.kt`).
