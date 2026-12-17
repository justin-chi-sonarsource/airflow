# Template: paired-changes check rule

## How to use this template

- **Destination:** `.gitar/rules/<short-name>.md`, for example `.gitar/rules/config-registration.md`. Write one rule per kind of change.
- **When to use it:** a change in one place must be matched in several others, and a missing match breaks a build, a deploy, or a consumer. Typical cases: a new environment variable, a new API endpoint (specification, client, documentation), a new feature flag, or a new event type (schema registry, consumers).
- The rule only records evidence in the Gitar PR comment. It does not block merges by itself.
- Before committing, delete this section and the example. Never commit a line that still contains `<...>`.

## Final file

```markdown
---
title: <What must be registered>
description: Check that <thing> is registered everywhere it is needed.
type: check
when: The PR <adds or changes the triggering thing, described precisely>.
actions: Record the registration evidence for each location in the rule result.
---

# <What must be registered>

For each <thing> the PR adds or changes, report these locations as a table:

| Location | Evidence required |
|---|---|
| <location> | `<path or pattern>` |
| <location> | `<path or pattern>` |

Mark each location present, missing, deliberately omitted (with the reason), or not verified. A location outside the repository, such as a CI variable or a secret store, cannot be proved from the diff, so mark it not verified.

The check is unmet when a required location is missing without a valid reason.

Only record check evidence. Do not edit files, request changes, or change merge settings.
```

## Example (delete before committing)

```markdown
---
title: Configuration variable registration
description: Check that a new configuration variable is set in every environment.
type: check
when: The PR adds a `${VAR}` placeholder without a default to an `application*.yml` file, or removes an existing default.
actions: Record the registration evidence for each location in the rule result.
---

# Configuration variable registration

For each variable the PR adds or whose default it removes, report these locations as a table:

| Location | Evidence required |
|---|---|
| Application configuration | `src/main/resources/application*.yml` |
| Staging values | `deploy/helm/values-staging.yaml` |
| Production values | `deploy/helm/values-production.yaml` |
| Operator documentation | `docs/configuration.md` |
| CI or secret store | Outside the repository: mark not verified |

Mark each location present, missing, deliberately omitted (with the reason), or not verified.

The check is unmet when a required location is missing without a valid reason.

Only record check evidence. Do not edit files, request changes, or change merge settings.
```
