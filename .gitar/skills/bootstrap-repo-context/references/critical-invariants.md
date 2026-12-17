# Template: critical invariants

## How to use this template

- **Destination:** `.gitar/review/critical-invariants.md` in the repository. Use the configuration repository instead when the invariant holds for every repository.
- **What belongs here:** rules that must never break, that a code change can break, and that a reviewer can check in a diff. Typical examples: tenant or account isolation, money handling, audit logging, data retention, idempotent message handling.
- **What does not belong here:** general good practice that Gitar already reviews for, and anything a linter enforces.
- Write one section per invariant. Keep the final file under about 40 lines.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which data must never be visible to, or changed by, the wrong user, account, or tenant?
2. Which calculations or records have legal or financial consequences when they are wrong?
3. Which recent incidents came from a broken assumption that a reviewer could have caught?
4. For each invariant, which helper, base class, or annotation is the one correct way to respect it?
5. What is deliberately exempt, and why?

## Final file

# Critical invariants

## <Invariant name>

- **Rule:** <one imperative sentence>
- **Why:** <what happens when it breaks>
- **Applies to:** <paths, modules, entity or table types>
- **How to recognize covered code:** <annotation, base class, column, or naming pattern>
- **Correct pattern:** <helper or base class to use> (source: `<file>`)
- **Exempt:** <what is deliberately outside the rule, and why>
- **Check on every change:**
  - <each read path: list, by id, export, background job>
  - <each write path>
  - <tests that must exist, if any>
- **Impact when broken:** <who is affected and how>. Name each unprotected path in the finding.

## Example (delete before committing)

## Account isolation

- **Rule:** Every read and write of account-owned data filters by the caller's `account_id`.
- **Why:** A missing filter exposes one customer's data to another.
- **Applies to:** `services/*/src/main/**`, and every entity with an `account_id` column.
- **How to recognize covered code:** entities extend `AccountOwnedEntity`; repositories extend `AccountScopedRepository`.
- **Correct pattern:** read the account from `RequestContext.requireAccountId()`, never from a request header or body (source: `platform/context/RequestContext.kt`).
- **Exempt:** the `accounts` table itself, and cross-account billing jobs in `billing/batch/`, which run under a service identity.
- **Check on every change:**
  - list endpoints, lookups by id or external id, exports, and scheduled jobs that load account-owned entities;
  - new entities with an `account_id` column: the column is `NOT NULL`, and unique constraints include it;
  - a record that belongs to another account returns 404, not 403.
- **Impact when broken:** cross-account data exposure. Name each path that skips the filter.
