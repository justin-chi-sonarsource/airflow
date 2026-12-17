# Template: cross-repository relationships

## How to use this template

- **Destination:** `.gitar/cross-repo.md`. It guides Cross-Repo Analysis, which is available on Enterprise.
- **What belongs here:** only what automatic discovery can miss. Gitar already finds most links between repositories in the organization, such as shared APIs, events, and tables. Name dependencies the code does not show, what must stay consistent across repositories, and repositories to ignore.
- Skip this file when the team names nothing of the kind.
- Keep the final file under about 10 lines.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which other repositories or external consumers depend on this repository in ways the code does not show?
2. What must stay consistent between this repository and those dependents?
3. Which repositories should cross-repository checks ignore, such as archives or sandboxes?

## Final file

`<repository>` <how it depends on this repository: calls its API, reads its tables, consumes its events>. <what must stay consistent>.
Ignore `<repository or name pattern>`.

## Example (delete before committing)

`acme/partner-sdk` is published to customers and calls the API this repository exposes. Response fields and error codes must stay backward compatible.
`acme/reporting-jobs` reads the `orders` table every night. Column renames need a coordinated change there.
Ignore `acme/orders-archive` and repositories whose name starts with `sandbox-`.
