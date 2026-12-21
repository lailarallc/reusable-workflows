# reusable-workflows — Handoff

## 2026-12-16 — /improve batch pass

**Branch:** `claude/improve-2026-12-16` (local only, not pushed)
**Worktree:** `C:\Users\mssha\projects\reference\reusable-workflows-improve-2026-12-16`

### Done
- pages-deploy.yml: inputs to the shell only via `env:`; exact project-name
  match with create's "already exists" fallback; input validation step;
  error text points to by-name secret passing and org membership.
- README: by-name `secrets:` example for callers.
- Workflow files added (CLAUDE, DECISIONS, FAILURES, HANDOFF); PLAN.md carried
  from the 2026-12-15 audit branch and given this arc.

### Callers (read from local checkouts, 2026-12-16)
- pages-deploy `@v1`: campaign-attribution-audit, cinderhaven-promo-incrementality,
  graded-answers-audit, rebate-accrual-audit (branch), rebate-payout-validator,
  rebate-tier-simulator (branch), review-operation-proof, slotmath-fair-share.
- pages-deploy `@28e799e # v1`: utm-tracking-preflight.
- live-375 `@7adaf9b`: cost-of-saying-yes, slotmath-fair-share, plus
  item-setup-form-preflight and short-ship-cost on improve branches.
- None references a branch, so nothing here reaches a caller until `v1` moves
  or a caller re-pins.

### Needs you
1. Push and merge `claude/improve-2026-12-16`. Recommend yes.
2. Then: move `v1` to the merge commit, or cut `v2`? The changes are
   backward-compatible for all nine callers. Recommend: SHA-pin callers to the
   new commit (`@<sha> # v1`, as utm-tracking-preflight does) and add a tag
   ruleset protecting `v1`, rather than moving it.
3. Pin wrangler exactly (input `wrangler_version` or a committed lockfile).
   Recommend yes, in the same release as item 2.
4. live-375: enforce "title or meta description" (as header and README say)
   or drop it from the docs? Recommend enforce; callers are SHA-pinned so
   nobody is hit until they re-pin.
5. Callers still on `secrets: inherit` (eight of nine): switch to by-name on
   next touch. Recommend next-touch, no batch.

### Next
- Add self-CI: actionlint plus a committed fake-npx harness for the create step.
- Refresh the README "Reference conversions" list.
- Next review: 2027-01-13.

## 2026-12-17

**Started from:** PR #4 (pages-deploy create-step fix) open, owner approved merge + re-pin of the 9 callers.

**Did:** Merged #4 as 3efbd38. Re-pinned all 9 pages-deploy callers to
`@3efbd38f22f2b9f9c805786a644b8711502c8779` (one squash PR each):
campaign-attribution-audit #8, utm-tracking-preflight #15, rebate-accrual-audit #6
(+ README fix #7), rebate-tier-simulator #14, rebate-payout-validator #8 (README
regenerated in the same PR), review-operation-proof #4, graded-answers-audit #5,
slotmath-fair-share #10, cinderhaven-promo-incrementality #10. Every Deploy on main green.

**State:** All 9 callers on 3efbd38; `v1` tag not moved. live-375.yml unchanged by #4,
so its 4 callers (cost-of-saying-yes, slotmath-fair-share, item-setup-form-preflight,
short-ship-cost) still pin 7adaf9b — correct, not stale.

**Next:** Owner items 2–5 from the 2026-12-16 entry still open (protect `v1`, pin
wrangler, live-375 title/meta ruling, by-name secrets on next touch). Then self-CI.

## 2026-12-20 19:51

**What changed:** pages-deploy pins wrangler exactly: wrangler_version 4.176.0 replaces wrangler_major (PR #6, 4b552f1)

**Why:** OPEN-ITEMS #54: a major-only pin let any new wrangler 4.x run with the deploy token.

**State:** Merged; YAML parses; the version check accepts 4.176.0 and rejects '4' and package specs. No caller passes the old input. Not exercised by a real deploy yet: callers pin older SHAs.

**Next:** When a caller next bumps its reusable-workflows SHA, watch that deploy.

---
