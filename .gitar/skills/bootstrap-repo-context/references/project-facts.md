# Template: project facts

## How to use this template

- **Destination:** `.gitar/instructions/project-facts.md`. Files in `.gitar/instructions/` load for every Gitar agent, including the one that fixes CI failures, so these facts help fixes as well as reviews.
- **What belongs here:** the facts an agent needs to build, test, and change this repository correctly. Most come from build files; confirm the rest with the team.
- Keep the final file under about 20 lines. Delete a line that does not apply.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which language and framework versions does the repository target, including upgrades still in progress?
2. Which commands build the code, run the tests, and run the linters? Which of them does CI run?
3. Which paths are generated, vendored, or build output, and how is generated code regenerated?
4. Which dependency licences are not allowed?

## Final file

# Project facts

- **Versions:** <language and framework versions> (source: `<build file>`)
- **Build:** `<command>`
- **Tests:** `<unit test command>`; `<integration test command>` (requires <Docker, a database, or other services>)
- **Lint and format:** `<command>`
- **Generated paths:** `<paths>`. Regenerate with `<command>` and never edit them by hand.
- **Disallowed licences:** <licences>

## Example (delete before committing)

- **Versions:** Java 21, Spring Boot 3.3, Kotlin 2.0 (source: `build.gradle.kts`)
- **Build:** `./gradlew build -x test`
- **Tests:** `./gradlew test`; `./gradlew integrationTest` (requires Docker)
- **Lint and format:** `./gradlew detekt ktlintCheck`
- **Generated paths:** `build/generated/` and `src/main/java/**/api/model/`. Regenerate with `./gradlew openApiGenerate` and never edit them by hand.
- **Disallowed licences:** GPL-3.0, AGPL-3.0
