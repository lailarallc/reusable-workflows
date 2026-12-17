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
