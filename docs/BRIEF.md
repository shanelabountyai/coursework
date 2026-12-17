# Coursework in Brief

*Project write-up, 2026-12-11 (written by the scheduled run of 2026-12-12). Sample build on synthetic data, Build Log #15. Not deployed. Lab Intelligence has no clients; nothing here describes a real school, learner or result.*

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | Three invented roles at an invented training school (`prd-coursework.md` Personas): Ruth, the registrar who edits the course catalog; Dev, a learner who wants one answer to "what do I need next"; Marisol, an instructor who runs a cohort and enters scores. As a portfolio piece, it is for anyone who wants to see whether course rules can be made checkable. |
| **What was decided** | A catalog edit that would create a prerequisite loop can never be published, and the loop is named (D-12, D-14). Progress and eligibility are never stored; they are recomputed from completion events every time (D-21). Grades stay exact fractions until one stated rounding at the end (D-23). An edit that would block learners mid-course is reported, not blocked (D-19). Learners sign in only through an audited admin link (D-51). Orgs with history are archived, never deleted (D-56). |
| **What was left out** | Payments, video or SCORM content, sending anything (unlock notices dropped, D-64/D-65), transcripts or credentials, minimum-grade prerequisites (O-3), automatic re-evaluation after a publish (O-7), un-archive, CSV export (`docs/CLOSEOUT.md` "Out of scope"). |
| **The complete journey** | Registrar drafts a catalog change → the editor shows the verdict live and disables Publish on a loop → an accepted publish creates a new, hashed catalog version and reports how many in-progress learners it would have blocked (17 for the demo edit) → a learner opens their page and sees the shortest list of courses to their certificate → content unlocks by calendar day and the learner completes released items → the scorekeeper enters and corrects scores, and the gradebook shows the exact fraction behind each grade (`docs/DEMO.md` steps 2–5). |
| **Why someone comes back in week three** | For a learner: new items release on their calendar days and the "what do I need next" answer changes as completions land (D-20, D-21). For staff: scores and corrections arrive through the term. **Not measured and not verified:** there are no users, so no return behaviour exists to report, and nothing reminds anyone to come back (unlock notices were not built, D-65). |
| **Design** | A cool dashboard look (D-71, replacing the earlier paper-and-serif system of D-69): grey ground, one blue accent, sidebar nav from 64rem, stat tiles, status pills that keep their words, light and dark palettes. CSS only, no markup change. axe reported 0 violations in light and dark on the e2e scans (D-69, D-71). Deferred: plain-word status labels, a pre-publish grandfather count, a registrar glossary (D-69). |

## What it is

A course platform for a small training school whose catalog is a prerequisite graph. The ordinary platform parts (courses, cohorts, enrollments, a gradebook screen) are built to be competent. The point of the build is two rule engines (`prd-coursework.md` "Positioning note"):

- **The catalog engine** refuses any edit that closes a loop ("A requires B requires A"), works out who can take what, names the smallest set of missing courses, and finds the shortest route to a certificate even when prerequisites have AND/OR options.
- **The grade engine** computes weighted grades with drop-lowest, late penalties, empty categories and extra credit, in whole hundredths of a percent and exact fractions, rounding once.

## What was built

| Phase | What shipped | Source |
|---|---|---|
| 1 | Both engines, pure (no database, clock, randomness or network), checked against a Python reference | `src/graph/`, `src/grades/`, `docs/EVAL.md` |
| 2 | Database around the engines: append-only history tables enforced by triggers, one code path that can publish a catalog version | `src/course/`, D-42..D-50 |
| 3 | Screens: catalog editor with a live verdict, version history, learner path, gradebook, drip calendar, archive | D-51..D-64, `docs/CLOSEOUT.md` |
| Closeout | Demo script, exec brief, LinkedIn drafts, cost review | `docs/CLOSEOUT.md`, D-66..D-70 |
| Since | Design swap and template security updates (foundation now v1.7.0) | D-71..D-73, PRs #3–#9 |

## The numbers, and what they mean

Every figure below is agreement between the TypeScript engines and a Python reference written by the same author, on data that same reference generated from seed 20261025. It shows the code follows the written rules; it says nothing about whether the rules suit any real school (D-31, `docs/EVAL.md`).

| Check | Result | Source |
|---|---|---|
| Rows compared against the reference | 15 catalog edits, 10,800 eligibility rows, 300 certificate paths, 2,051 drip verdicts, 341 enrollment progress values, 3 grading schemes, 106 grades: **0 diffs** | `docs/EVAL.md`, `NEXT.md` |
| Progress recomputed from events | 341 + 300 values, 0 diffs, from fixture files and from the database | `docs/CLOSEOUT.md` |
| A deliberately wrong rule is caught | Flipping one drop-lowest tie rule changed one golden grade (9233 → 9250), 15 grade rows diverged, and CI went red (run 40261702476) | `NEXT.md` Phase 1 |
| Screens | 16 of 16 e2e tests, axe 0 violations in light and dark | `docs/CLOSEOUT.md`, D-69 |

The demo catalog has 40 courses, 7 certificates, 300 learners and 16 cohorts, all generated (`prd-coursework.md`; README scope banner).

## Status

- **Not deployed.** Runs on localhost only (`docs/DEMO.md`); Vercel is not linked (D-70).
- **Cost:** $0 by absence at closure: no hosting, no database service, no model calls; CI only, on a public repo (D-70).
- **Main is green:** last CI run on `main` (9f1a341, run 48149059459) succeeded on 2026-12-08.
- **Earlier exec brief:** a private document titled *Coursework in Brief* (2026-10-27) is linked from `docs/CLOSEOUT.md`. This run could not open it, so this file may repeat or differ from it (D-74).

## What's next

Nothing is queued (`NEXT.md`: "Pick a new item only if Shane names one"). Open defaults Shane could revisit: O-1..O-8 in `docs/decisions.md` (for example O-5, whether a drop-lowest tie should favour the learner). Deferred design items from D-69.

## Not verified

- Any use by a real person, school or learner: there is none.
- Test counts on the current `main` after the v1.6.4..v1.7.0 template merges (PRs #7–#9); the last count in `NEXT.md` is 415 unit tests at v1.6.2. CI on `main` is green.
- What the private 2026-10-27 exec brief says.
- Whether LinkedIn drafts #137/#138 were posted.
