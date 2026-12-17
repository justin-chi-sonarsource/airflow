# Template: database migrations

## How to use this template

- **Destination:** `.gitar/review/migrations.md`. Skip it when the repository has no database.
- **What belongs here:** how this repository names, orders, owns, and deploys migrations, and which tables are large in production. Gitar already reviews migrations for generic deploy safety. Leave that out.
- Keep the final file under about 30 lines.
- Before committing, delete this section, the questions, and the example. Never commit a line that still contains `<...>`.

## Questions for the team

1. Which tool runs migrations, from which service, and when: at startup, in a deploy job, or manually?
2. What is the file naming and versioning pattern? How do you handle two branches that add migrations at the same time?
3. Which service owns which database or schema? Which identifiers point to another database on purpose, without a foreign key?
4. Do migrations run once, or once per tenant or schema? Can schemas have different histories?
5. In which order must code and migrations be deployed?
6. Which tables are large in production, and which operations on them need special care?
7. Can a migration that is already on the default branch be edited, or must every change go in a new migration?

## Final file

# Database migrations

- **Tool and location:** <tool> in `<path>`, run by <service or job> at <startup or deploy step>.
- **Naming:** `<pattern>`. <how versions are chosen, and what to check for duplicates or ordering>.
- **Ownership:** <service> owns <database or schema>. <identifiers that refer to another database and intentionally have no foreign key>.
- **Replay:** <once, or once per tenant or schema>. <guarded DDL requirements when schemas can differ>.
- **Deploy order:** <what runs first, and what the code must tolerate during the rollout>.
- **Large tables:** <tables that are large in production>. <operations that need special care>.
- **Applied migrations:** <whether a migration already on the default branch can be edited, renamed, or deleted>.

## Example (delete before committing)

- **Tool and location:** Flyway in `src/main/resources/db/migration`, run by `orders-service` at startup.
- **Naming:** `V<yyyyMMddHHmm>__<snake_case_summary>.sql`. Flag a version older than the newest migration on the base branch, because Flyway rejects or skips it unless out-of-order runs are enabled.
- **Ownership:** `orders-service` owns the `orders` schema. `customer_id` refers to the customers service database and intentionally has no foreign key.
- **Replay:** once per tenant schema. Use `IF NOT EXISTS` and `IF EXISTS`, because tenant schemas created at different times can have different histories.
- **Deploy order:** migrations run before the new code starts, so the previous release must keep working against the new schema.
- **Large tables:** `order_items` and `events` hold billions of rows in production. Build indexes concurrently and backfill in batches.
- **Applied migrations:** never edit, rename, or delete a migration that is already on the default branch. Put every change in a new migration.
