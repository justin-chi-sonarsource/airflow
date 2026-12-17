# Template: architecture and decisions

## How to use this template

- **Destination:** `.gitar/review/architecture-and-decisions.md`.
- **What belongs here:** how the system is put together and why, as far as it affects code changes: components and their owners, how data flows between them, decisions every change must respect, alternatives the team rejected, and trade-offs that look like mistakes but are deliberate.
- Gitar reads the code, so describe intent and reasons rather than what the code already shows.
- Keep the final file under about 40 lines.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. What are the main components of this repository, and which team owns each?
2. How does data flow between them and to other systems: synchronous calls, queues, batch jobs?
3. Which design decisions must every change respect, and why were they made?
4. Which alternatives were considered and rejected, so a reviewer should not suggest them again?
5. Which parts look wrong but are deliberate trade-offs?
6. Which APIs are public, and which are internal or beta? What is the deprecation policy?

## Final file

# Architecture and decisions

## Components

- `<path or module>`: <responsibility>. Owner: <team>.

## Data flow

- <source> → <destination> through <mechanism>. <what must stay consistent>

## Decisions to respect

- <decision>. Why: <reason> (source: <ADR, document, or team answer>)

## Rejected alternatives

- <alternative>: rejected because <reason>.

## Deliberate trade-offs

- <what looks wrong>: kept because <reason>.

## Public and internal APIs

- Public: `<paths or endpoints>`. Breaking changes need <deprecation policy>.
- Internal or beta: `<paths>`. May change without notice.

## Example (delete before committing)

## Components

- `orders/`: order lifecycle and pricing. Owner: Checkout team.
- `notifications/`: emails and push messages. Owner: Engagement team.

## Data flow

- `orders` → `notifications` through the `order-events` topic. Event fields are a contract: add fields, never rename them.

## Decisions to respect

- Orders are cancelled, never deleted, so the audit trail stays complete (source: `docs/adr/0007-soft-delete.md`).

## Rejected alternatives

- Calling `notifications` over HTTP from `orders`: rejected because a slow email provider blocked checkout.

## Deliberate trade-offs

- `PriceCalculator` duplicates rounding logic from `billing`: kept so the two services can release independently.

## Public and internal APIs

- Public: `/api/v1/**`. Breaking changes need a new version and six months of support for the old one.
- Internal or beta: `/internal/**` and `/api/beta/**`.
