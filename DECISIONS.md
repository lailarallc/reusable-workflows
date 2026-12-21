# reusable-workflows — Decisions

## 2026-12-16 — Workflow edits on a local branch are not owner-class; tag moves are
The 2026-12-15 audit (branch `review/2026-12-15-plan-and-audit`) called every
workflow edit owner-class. Callers pin `v1` (=28e799e) or a full SHA, so a
commit on `main`, let alone on a local branch, changes no caller's deploy.
The owner-class step is moving `v1` or re-pinning callers. So this pass edits
pages-deploy.yml on `claude/improve-2026-12-16` and leaves push, merge and any
tag move to the owner. Reversible: drop the branch.

## 2026-12-16 — Carried the 2026-12-15 PLAN.md onto this branch by cherry-pick
That audit's PLAN.md exists only on that unmerged review branch. Cherry-
picked it (`-x`) rather than writing a fresh PLAN.md, so the two branches do
not conflict when both land.

## 2026-12-16 — Exact project-name match, with create's "already exists" as fallback
`grep -q name` matched substrings (slotmath vs slotmath-old). Now
`grep -F " $PROJECT_NAME "` against wrangler's padded table cell. The list
format was not checked against live wrangler, so if the match misses, the
step tries create and accepts wrangler's own "already exists" error. Any other
create error still fails the job.

## 2026-12-16 — Validate project_name and wrangler_major up front
`project_name` must match `^[a-z0-9][a-z0-9-]*$` (Cloudflare's own rule; all
nine known callers pass). `wrangler_major` must be digits only, because it is
handed to npx as a package spec. Bash `[[ =~ ]]`, not `grep`, so a value with
an embedded newline cannot pass on one good line. Error text does not echo the
value.

## 2026-12-16 — Recommend passing the two secrets by name
`secrets: inherit` hands this workflow every secret the caller can see.
README now shows by-name passing; inherit still works, so no caller breaks.

## 2026-12-16 — Safe defaults taken for the owner (not changed)
- `v1` not moved; no caller pin edited.
- wrangler left at `npx wrangler@<major>` (exact pin changes the input contract).
- live-375 title/meta check left unenforced: its header promises it, and also
  says keep logic identical to livecheck.js. Doctrine conflicts; owner rules.
- No self-CI workflow added this pass.

## 2026-12-17 — Caller re-pins regenerate generated docs in the same PR
- **Why:** rebate-accrual-audit's README is built from its workflow and tested; a
  pin-only PR broke main (see FAILURES 2026-12-17).
- **Scope:** every caller re-pin of any workflow in this repo (pages-deploy.yml,
  live-375.yml). Before opening each PR, check the caller for `scripts/build_readme.py`
  (or any test that compares README to workflow); if present, run it and the caller's
  tests in the same PR.
- **Do not:** open a SHA-only re-pin PR in a caller without checking for a doc generator.

## 2026-12-20 — Pin wrangler to an exact version

`wrangler_version` (default 4.176.0, latest on 2026-12-20) replaces `wrangler_major`, and must be an exact x.y.z. npx with a major alone ran whatever wrangler 4.x was newest on the day, inside the step that holds the deploy token. No caller passed `wrangler_major` (org code search, 2026-12-20), and callers pin this workflow by SHA, so nothing changes for them until they bump. OPEN-ITEMS #54.
