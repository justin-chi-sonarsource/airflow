# Template: business rules

## How to use this template

- **Destination:** `.gitar/review/business-rules.md`.
- **What belongs here:** the domain knowledge a reviewer needs to judge whether a change is correct for the business: what terms mean, how calculations work, which states key records can be in and how they change, regulatory or contractual constraints, and which fields are sensitive.
- Rules that must never break, with checks on every code path, belong in `critical-invariants.md` instead.
- Keep the final file under about 40 lines.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which business terms does the code use, and what do they mean here?
2. Which calculations must follow a specific rule: rounding, currency, tax, time zones?
3. Which records have states, and which transitions are allowed?
4. Which regulatory or contractual constraints affect the code: retention, consent, audit, data residency?
5. Which fields are sensitive, and how must they be handled?

## Final file

# Business rules

## Glossary

- **<term>:** <meaning in this codebase> (code: `<class or table>`)

## Calculations

- <calculation>: <rule> (source: `<file>` or team answer)

## States and transitions

- <record>: <state> → <state> when <condition>. <transitions that are not allowed>

## Constraints

- <constraint>: <what the code must do>.

## Sensitive fields

- `<field>`: <how to handle it, for example masked in logs, encrypted at rest, never returned by public endpoints>.

## Example (delete before committing)

## Glossary

- **Merchant:** a business that sells through the platform (code: `Merchant`, table `merchants`). Different from a **Shopper**.

## Calculations

- Money: store amounts as integer minor units, and round half-even only when converting currencies (source: `money/Money.kt`).

## States and transitions

- Order: `DRAFT` → `PLACED` → `PAID` → `SHIPPED`, and `PLACED` or `PAID` → `CANCELLED`. A shipped order is refunded, never cancelled.

## Constraints

- Invoices are kept for ten years and never deleted, even when a merchant closes the account.

## Sensitive fields

- `iban` and `taxId`: masked in logs and never returned by public endpoints.
