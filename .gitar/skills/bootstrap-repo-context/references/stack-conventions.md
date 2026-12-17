# Template: stack conventions

## How to use this template

- **Destination:** `.gitar/review/stack-conventions.md`.
- **What belongs here:** the one correct way this codebase does common things, banned patterns, and module boundaries. These are conventions Gitar cannot infer from a single file. Versions and build commands go in `project-facts.md`.
- **What does not belong here:** formatting, naming, and size limits a linter enforces (point to the linter configuration instead), and generic language advice.
- Keep the final file under about 30 lines. Cite a source file for each convention.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. What is the one correct way to get the current user or tenant, return an error, access the database, call another service, and log?
2. Which patterns are banned, and what replaces them?
3. Which modules must not depend on which?

## Final file

# Stack conventions

## Required patterns

- <task>: use `<helper or pattern>`. <one-sentence reason> (source: `<file>`)

## Banned patterns

- <pattern>: use `<alternative>` instead, because <reason>.

## Module boundaries

- `<module A>` must not import `<module B>`. They communicate through <HTTP, a queue, or a shared contract>.

## Example (delete before committing)

## Required patterns

- Errors: throw an `ApiException` subclass. `GlobalErrorHandler` maps it to the shared error body, so controllers never build error responses themselves (source: `common/web/GlobalErrorHandler.kt`).
- Transactions: put `@Transactional` on service methods only (source: `orders/OrderService.kt`).

## Banned patterns

- Reading another service's database: use its HTTP client in `clients/` instead, because each service owns its schema.

## Module boundaries

- `services/billing` must not import `services/orders`. They communicate through the `order-events` topic.
