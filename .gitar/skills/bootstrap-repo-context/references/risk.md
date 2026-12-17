# Template: risk guidance

## How to use this template

- **Destination:** `.gitar/config/risk.md`. It can raise the risk level Gitar gives a PR, never lower it.
- **What belongs here:** paths and behaviors in this repository that deserve closer human review beyond Gitar's defaults. Authorization changes, payment calculations, and schema migrations are already High by default, so leave them out.
- Keep the final file under about 10 lines. Skip it when the team names nothing beyond the defaults.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which systems or paths in this repository need closer human review on every change, beyond authorization, payments, and schema migrations?
2. Which changes look small but have broad impact, for example shared configuration, CI/CD pipelines, or data rewrites?

## Final file

# Risk levels

Use the highest level that applies to the whole PR.

Use High when the change:

- <path or behavior>.

Use at least Medium when the change:

- <path or behavior>.

Keep the organization's level for a wording-only edit inside a sensitive file.

## Example (delete before committing)

# Risk levels

Use the highest level that applies to the whole PR.

Use High when the change:

- changes `deploy/` or `.github/workflows/` in a way that can skip a required check or reach production;
- changes posting logic in `ledger/`;
- deletes or rewrites stored data in `jobs/backfill/`.

Use at least Medium when the change:

- alters responses under `/api/v1/` or the `order-events` payload.

Keep the organization's level for a wording-only edit inside a sensitive file.
