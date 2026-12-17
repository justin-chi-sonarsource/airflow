# Template: invariant test coverage check rule

## How to use this template

- **Destination:** `.gitar/rules/<invariant>-test-coverage.md`, for example `.gitar/rules/account-isolation-test-coverage.md`.
- **When to use it:** a confirmed invariant in `critical-invariants.md` has a specific test that proves it, and every affected component must have one.
- The rule only records evidence in the Gitar PR comment. It does not generate tests or block merges by itself.
- Before committing, delete this section and the example. Never commit a line that still contains `<...>`.

## Final file

```markdown
---
title: <Invariant> test coverage
description: Check that components covered by <invariant> have their <test type>.
type: check
when: The PR adds or changes <components covered by the invariant, described precisely>.
actions: Record test coverage evidence for each affected component in the rule result.
---

# <Invariant> test coverage

For each affected <component>, find the existing or added test that <extends or uses> `<test base class or pattern>`. Cite the component and the test as `file:line`, and check that the test covers <the paths that matter>.

An unchanged test that still covers the component counts. Mark the check unmet when an affected component has no such test. Report evidence you could not read as not verified.

Only record check evidence. Do not generate tests, edit files, request changes, or change merge settings.
```

## Example (delete before committing)

```markdown
---
title: Account isolation test coverage
description: Check that account-scoped repositories have an isolation test.
type: check
when: The PR adds or changes a repository or service that loads entities with an account_id column.
actions: Record test coverage evidence for each affected repository or service in the rule result.
---

# Account isolation test coverage

For each affected repository or service, find the existing or added test that extends `AccountIsolationTest`. Cite the component and the test as `file:line`, and check that the test covers list reads and lookups by id.

An unchanged test that still covers the component counts. Mark the check unmet when an affected component has no such test. Report evidence you could not read as not verified.

Only record check evidence. Do not generate tests, edit files, request changes, or change merge settings.
```
