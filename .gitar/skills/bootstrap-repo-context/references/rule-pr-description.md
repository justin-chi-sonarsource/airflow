# Template: PR description check rule

## How to use this template

- **Destination:** `.gitar/rules/pr-description.md`.
- **When to use it:** the team requires a description format, such as a PR template with set sections, or an issue key in PR titles. Skip it when the team has no such policy.
- Fill the required items and the issue key line from the team's answers. Delete the issue key paragraph when keys are not required.
- The rule only records evidence in the Gitar PR comment. It does not block merges by itself.
- Before committing, delete this section and the questions. Never commit a line that still contains `<...>`.

## Questions for the team

1. Does the team use a PR template or require specific sections in the description?
2. Must PR titles start with an issue key, and in what format?
3. Which authors are exempt, for example dependency bots?

## Final file

```markdown
---
title: PR description explains the change
description: Check that the PR description follows the team's required format.
type: check
when: A pull request is opened, or its title or description changes. Skip PRs authored by <exempt authors, for example Dependabot or Renovate>.
actions: Record whether the description meets each requirement in the rule result.
---

# PR description explains the change

Judge only the text the author wrote. Ignore the **Summary by Gitar** section that Gitar adds when Enhance PR descriptions is on.

Check the PR description for:

1. <required item, for example: Purpose: why the change is needed, or which issue it addresses>
2. <required item, for example: Verification: how the change was tested, or why it was not>

Mark the check unmet when the author's description is empty (a Summary by Gitar section alone does not count), or when a required item is missing. Name each missing item. Accept any wording and length.

The title starts with the issue key, for example `<KEY-123>`, followed by a summary. Mark the check unmet when the key is missing.

Only record check evidence. Do not edit the PR title or description, request changes, or change merge settings.
```
