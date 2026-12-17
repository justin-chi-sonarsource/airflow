# Template: tests-required check rule

## How to use this template

- **Destination:** `.gitar/rules/tests-required.md`.
- **When to use it:** the team requires a test for every runtime behavior change. Gitar's review flags a missing test only when it judges the gap important, so a team with a strict policy needs a rule, which records met or not met on every PR. Skip it when the team has no such policy.
- Fill the exempt changes and the accepted reasons from the team's answers.
- The rule only records evidence in the Gitar PR comment. It does not block merges by itself.
- Before committing, delete this section and the questions. Never commit a line that still contains `<...>`.

## Questions for the team

1. Must every runtime behavior change come with a test? Which kinds of change are exempt?
2. Which reasons for not adding a test are acceptable, for example coverage by an end-to-end suite or an emergency fix with a follow-up ticket?

## Final file

```markdown
---
title: Tests for behavior changes
description: Check that runtime behavior changes come with a test, and that no test is weakened without a reason.
type: check
when: The PR changes non-test source code in a way that alters runtime behavior, or deletes, skips, disables, or loosens a test. Skip PRs that only change <exempt changes, for example documentation, comments, formatting, generated files, or dependency versions>.
actions: Record the test evidence or the missing coverage in the rule result.
---

# Tests for behavior changes

For each runtime behavior change, find a new or updated test in the same PR that reaches the changed path, or an existing test that clearly covers the new behavior. Cite the production change and the test as `file:line`.

Mark the check unmet when:

- a behavior change has no covering test and the PR description gives no accepted reason; or
- a test is deleted, skipped, disabled, or loosened (wider tolerance, removed assertion, lowered coverage threshold) and the PR gives no accepted reason.

Accepted reasons: <reasons from the team>. Record the reason when one is given.

A test's presence is not evidence that it ran or passed. CI on the code host is the source of truth.

Only record check evidence. Do not generate tests, request changes, or change merge settings.
```
