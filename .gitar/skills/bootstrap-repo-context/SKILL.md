---
name: bootstrap-repo-context
description: Draft a repository's business context for Gitar (project facts, architecture and decisions, business rules, critical invariants, stack conventions, migrations, deployment configuration, test conventions, cross-repository relationships, risk guidance, and check rules) from its code and docs, using the templates in references/. Use when a team asks to bootstrap, seed, or onboard Gitar context for a repository.
---

# Bootstrap repository context

Goal: give Gitar, from the first review, the knowledge it cannot get from the code: why the system is built the way it is, the business rules and invariants it must respect, how changes reach production, and how the team works. Produce drafts and questions; the team decides what gets committed.

Work read-only unless the request explicitly asks you to commit.

## Templates

Each file in `references/` explains what belongs in one output file, lists the questions to ask, and shows the final format with an example.

| Template | Output |
|---|---|
| `references/project-facts.md` | `.gitar/instructions/project-facts.md` |
| `references/architecture-and-decisions.md` | `.gitar/review/architecture-and-decisions.md` |
| `references/business-rules.md` | `.gitar/review/business-rules.md` |
| `references/critical-invariants.md` | `.gitar/review/critical-invariants.md` |
| `references/stack-conventions.md` | `.gitar/review/stack-conventions.md` |
| `references/migrations.md` | `.gitar/review/migrations.md` |
| `references/deployment-config.md` | `.gitar/review/deployment-config.md` |
| `references/test-conventions.md` | `.gitar/review/test-conventions.md` |
| `references/risk.md` | `.gitar/config/risk.md` (only when needed) |
| `references/rule-paired-changes.md` | `.gitar/rules/<short-name>.md` |
| `references/rule-invariant-test-coverage.md` | `.gitar/rules/<invariant>-test-coverage.md` |
| `references/rule-tests-required.md` | `.gitar/rules/tests-required.md` (only when needed) |
| `references/rule-pr-description.md` | `.gitar/rules/pr-description.md` (only when needed) |
| `references/cross-repo.md` | `.gitar/cross-repo.md` (Enterprise, only when needed) |
| Final open question (no template) | `.gitar/review/team-notes.md` |

## 1. Collect evidence

Read these when present:

- Instruction files: `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.claude/rules/`, `.github/copilot-instructions.md`, and any existing `.gitar/` files.
- Documentation: `README.md`, `CONTRIBUTING.md`, `docs/adr/`, `docs/decisions/`, architecture documents, and `CODEOWNERS`.
- Build and dependency files: `package.json`, `tsconfig.json`, `pom.xml`, `build.gradle` or `build.gradle.kts`, `settings.gradle*`, `libs.versions.toml`, `pyproject.toml`, `requirements*.txt`, `go.mod`, `Cargo.toml`, `*.csproj`, `Gemfile`, `Makefile`.
- Lint and format configuration, so you can leave out what it already enforces.
- Migration folders, CI workflows, deployment manifests, Helm charts, and environment example files.
- The directory layout two levels deep, plus representative files from the main modules: a request handler, a service, a data-access class, an entity, and a test.

## 2. Draft from evidence first

For each template:

1. Read it. Skip it when it does not apply, for example a repository without a database needs no migrations file, and say why.
2. Fill the "Final file" format with everything the evidence shows: versions and commands, where authorization lives, how ownership is checked, how sensitive data is redacted, the concurrency model, naming patterns. Cite a path for every item, and mark items backed by a single example as "inferred".
3. Ask only what the code cannot show. Skip any template question the evidence already answers. Focus the remaining questions on:
   - intent: why a design was chosen, which alternatives were rejected, which trade-offs are deliberate;
   - policy: which APIs are public, internal, or beta, the deprecation policy, disallowed licences, required tests, the PR description format and issue keys;
   - production reality: which tables are large, which fields are sensitive, what broke before.
4. Propose invariants only from evidence, such as a filter applied on every query or a base class every entity extends. Present them as candidates for the team to confirm.
5. Draft a rule only when the evidence or the team's answers show the need:
   - a paired-changes rule, when several files always change together;
   - an invariant test coverage rule, when a confirmed invariant has a dedicated test pattern;
   - a tests-required rule, when the team requires a test for every behavior change;
   - a PR description rule, when the team requires a description format or an issue key in PR titles.
   Draft `.gitar/cross-repo.md` only when the team names a dependency the code does not show or a repository to ignore, and `.gitar/config/risk.md` only for risks beyond Gitar's defaults.
6. Leave out generic good practice, anything Gitar already reviews for, and anything a linter in the repository enforces.

## 3. Keep the output short

- Keep each file within the length its template gives, and all generated files together under about 6 KB. When a repository needs more, keep the most specific facts and list the rest as open items in the report.
- The generated files load next to the repository's own `AGENTS.md`, `CLAUDE.md`, and Cursor or Claude rules. If those files are long, overlap with the drafts, or contradict each other, say so in the report and suggest consolidating them.

## 4. Report

Post one PR comment that contains:

- each draft in a fenced block, headed by its destination path;
- the questions the evidence could not answer, grouped by file;
- a final open question: "What else should a reviewer of this repository know that these questions did not cover? For example design history, recurring mistakes, or areas to treat with care.";
- the items marked "inferred";
- the files you read;
- conventions that look the same across repositories, noting that they belong in the configuration repository instead.

## 5. Update and commit

When the team answers the questions and asks you to update or commit:

- apply their answers to the drafts;
- write the answers to the open question to `.gitar/review/team-notes.md` as short, specific statements, at most about 20 lines; skip the file when there are none;
- commit only files that contain no `<...>` placeholders, no "Example" section, and no template instructions;
- list anything still open in the PR comment, not in the committed files.

Never include secret values, internal hostnames copied from configuration files, or personal data.
