# Coursework: technical write-up

*2026-12-11 write-up (scheduled run of 2026-12-12). Synthetic data only; nothing here is a credential. Not deployed. Every number is oracle agreement on the generator's own data, by the same author (D-31).*

## Architecture

| Layer | Where | Rule |
|---|---|---|
| Catalog engine | `src/graph/` (`expr.ts`, `dag.ts`, `publish.ts`, `eligibility.ts`, `path.ts`, `retro.ts`, `drip.ts`, `days.ts`, `canonical.ts`) | Pure: no database, clock, randomness, network, model client or `@/core` (D-7, `npm run engine:lint`) |
| Grade engine | `src/grades/` (`rational.ts`, `scheme.ts`, `grade.ts`) | Pure, and no float on a score path: `engine:lint` greps for `parseFloat`, `toFixed`, `Math.round`, `/ 100` |
| Write layer | `src/course/` (publish, completions, items, scores, cohorts, learners, drafts, archive, today, verify, seed) | Every writer takes an `Actor` and writes its audit row in the same transaction (D-48) |
| Screens | `src/app/o/[org]/…` (catalog, versions, learners, me, cohorts, grades, drip, archive) | Not-yours is `notFound()` (D-63) |
| Oracle | `tools/*.py` (stdlib Python) | Generates `fixtures/` from seed 20261025 and writes the seven `expected_*.csv`; test oracle, not product code |

Stack: clone of saas-foundation (cloned at v1.3.0, now v1.7.0 per `FOUNDATION_VERSION`), Next.js 16, Prisma 7, PostgreSQL 17, vitest, Playwright; port 7400 (D-66). Billing removed by the template's module path (D-54).

## The hard problems

### 1. A loop must never reach a published catalog
Every prerequisite leaf is an edge, under ALL or ANY, so a cycle through an OR branch is still a cycle (D-12, O-1). Cycles are found as strongly connected components; the reported path is the lexically-smallest-start BFS cycle, so TypeScript and Python can be compared byte for byte (D-12). Publish checks run in stage order (expression → unpublished prerequisite → cycle) and report every error (D-14). Only one code path inserts a `CatalogVersion`, and a grep test proves it (D-48, D-52). Versions are immutable, content-hashed with canonical JSON + SHA-256 (D-15, D-36); `versions.ts` re-derives the hash on every read and throws on a mismatch (D-43). `cat-v1` hashes to `32978f4b…`.

### 2. "What do I need next" must be one answer
The minimal missing set is the fewest codes under the expression, with a stated tie rule (D-17). The shortest path to a certificate is exact over every ANY-branch combination in the upstream cone, because a greedy per-group choice is wrong on the `CERT-DATA-ADV` 9-vs-9 tie (D-18). The oracle caps a query at 4,096 combinations; `cat-v1`'s maximum is 16.

### 3. Changing the rules mid-course
An edit that would block in-progress learners is published and reported as `GRANDFATHERED`, never blocked; enrollments keep the version they were evaluated under (D-19, V2). The demo edit reports 17 learners (`docs/DEMO.md` step 2). Re-evaluation against another version is shown side by side and writes nothing (D-60, O-7).

### 4. Progress that cannot drift
No `progress`, `percent` or `eligible` column exists, and a schema test asserts it (D-21). `progress:verify` recomputes 341 enrollment and 300 certificate values from events. Tamper proof: deleting one `ItemCompletion` with its trigger disabled produced exactly one diff (4 → 3 of 9) (`NEXT.md` Phase 2).

### 5. A day is a string
Drip release compares day numbers from `daysFromCivil`/`civilFromDays` (D-8, D-20). `new Date(string)`, `Date.parse`, `toISOString().slice(0,10)`, `getTimezoneOffset` and `@db.Date` are banned by an ESLint rule ported from Bookable (D-35) and by `engine:lint`. Exactly one module turns an instant into a day, `src/course/today.ts`, using the school zone `America/Chicago` (D-57). CI runs the whole job under `TZ=America/Chicago` so a Date-based day path would shift there (D-39, `.github/workflows/ci.yml`).

### 6. A grade that hinges on half a hundredth
Scores are integer hundredths of a percent, weights are basis points, intermediates are an owned BigInt `Rational`, and the final grade rounds half-up once (D-23, D-37). Golden cases GS-13/GS-14: 6999.5 passes and 6999.2 fails. Policy choices are explicit: subtractive late penalty floored at 0 (D-24), drop-lowest ties by lexical code (D-26; GS-03 shows 9233 vs 9250), empty-category weight redistributed (D-27), extra credit capped on the final (D-28). L-0076 lands at 69.60, D, fail, exact `6960/1` (`docs/CLOSEOUT.md`).

### 7. History is append-only
Five tables (`CatalogVersion`, `PublishAttempt`, `CompletionEvent`, `ItemCompletion`, `Submission`) refuse UPDATE and DELETE by trigger; FKs into them are `Restrict` (D-45). A refused item completion is an audit row, not a table row (D-46, D-55): 1,885 accepted rows and 166 `item.refused` audit rows from 2,051 events. Score corrections are superseding rows. Because an org with history cannot be deleted, orgs are archived instead, with an archived-write guard in all 18 clone writers and a trigger on 13 tables (D-56).

## Testing and gates

| Gate | What it proves | Source |
|---|---|---|
| `course:eval` | 7/7 `expected_*.csv`, 0 diffs (15 + 10,800 + 300 + 2,051 + 341 + 3 + 106 rows) | `docs/EVAL.md` |
| `progress:verify` / `--db` | 341 + 300 values, 0 diffs, from files and from seeded rows | `docs/CLOSEOUT.md` |
| `fixtures:check` | fixture sha256s OK, golden answers OK, `fixtures/` untouched | CLAUDE.md |
| `engine:lint`, `foundation:drift`, lint, typecheck | purity, date bans, no float, no edit to template-owned paths | `ci.yml` |
| Golden cases | GG-01..GG-20, GS-01..GS-15 as vitest cases | D-30 |
| e2e | 16 of 16, axe in both colour schemes | D-59, D-69 |
| Migrations | hand-written SQL; CI's `prisma migrate diff` (empty) proves it equals the schema | D-47 |

CI runs all of the above on every push to `main` and every PR (`ci.yml`). The last recorded local counts: 299 tests at the Phase 3 gate (D-69), 415 unit pass / 32 skipped after foundation v1.6.2 (`NEXT.md`); counts after v1.7.0 were not re-read for this write-up.

## What broke, and what it taught

| What happened | Lesson | Source |
|---|---|---|
| Three red CI runs at `migrate diff` in Phase 2: the step used Prisma 6 flags removed in Prisma 7; CI logs were unreadable from the cloud, so failing steps were changed to print into annotations | Make failures readable where the builder can read them | `NEXT.md` Phase 2 CI table |
| Two red runs at `foundation:drift`: the clone repo had no tags; drift was pinned to the v1.3.0 commit until the tag was pushed from the Mac | A cloud session cannot push tags here; pin, record, then unpin | D-41, D-67 |
| The first deliberate-failure proof went red at `engine:lint`, not `course:eval`, because its comment contained `1.12`, which the decimal-literal grep caught | The lint is a grep and reads comments, by design | `NEXT.md` Phase 1 |
| The oracle's per-learner offset used Python's randomized string hash, so two runs differed | Replaced with an integer function; two runs identical | Review log in `docs/decisions.md` |
| GG-13 was first written expecting the depth-aware answer | The rule as stated (D-17) won; O-4 opened | Review log |
| A `23xxx` error code from the append-only trigger made Prisma report "Foreign key constraint violated" | Raise with `P0001` so the message survives | D-45 |

## Limits

- Oracle and fixtures share an author: agreement proves the code matches the spec, not that the spec fits a real school (D-31).
- Not generated by the fixtures, so not measured: incompletes, withdrawals, regrades, re-takes, co-requisites, minimum-grade prerequisites, cohort transfers, concurrent catalog versions, instructor overrides (`docs/EVAL.md`).
- Not deployed; no password gate or hosted URL (`docs/DEMO.md`).
- RLS from the template is left off (no `RLS_ENFORCE` repo variable) (D-73).

## Not verified

- Test counts on current `main` (9f1a341); CI there is green (run 48149059459).
- The contents of the private exec brief linked from `docs/CLOSEOUT.md`.

## Sources

`prd-coursework.md`, `docs/decisions.md` (D-1..D-74), `docs/domain-brief.md`, `docs/EVAL.md`, `docs/CLOSEOUT.md`, `docs/DEMO.md`, `docs/design-system-plan.md`, `docs/portfolio-overlap.md`, `NEXT.md`, `.github/workflows/ci.yml`, PRs #1–#10.
