# reusable-workflows — PLAN

Org-level reusable GitHub Actions workflows for the Lailara fleet
(`pages-deploy.yml`, consumed at the `v1` tag; `live-375.yml`, consumed by
full commit SHA). A change to a workflow file here changes how every calling
repo deploys, so workflow edits and tag moves are owner decisions.

## Current arc: Improvement pass 2026-12-16 (pages-deploy hardening)

**Goal:** Improvement pass: close the four pages-deploy findings that need no
owner call (shell interpolation, substring match, secret-passing guidance,
input validation), add the missing workflow files, and queue the rest for
the owner.

**Why this arc, why now:** Project improvement review on 2026-12-16 (batch
run, no interview; the 2026-12-15 audit's open findings stand in for owner
concerns). Never improved before. pages-deploy holds the Cloudflare deploy
token for nine caller repos.

**Tasks:**
- [x] Move `inputs.*` out of `${{ }}` in the create and deploy steps into `env:`.
- [x] Match the Pages project name exactly; accept wrangler's own "already exists" as a fallback.
- [x] README and error text: pass the two secrets by name, not `secrets: inherit`.
- [x] Validate `project_name` (`^[a-z0-9][a-z0-9-]*$`) and `wrangler_major` (digits) first.
- [x] Add CLAUDE.md, HANDOFF.md, DECISIONS.md, FAILURES.md.
- [ ] Owner: push branch `claude/improve-2026-12-16`, merge, then decide on `v1` (see HANDOFF Needs you).

**Out of scope (and why):**
- ~~Exact wrangler pin~~ done 2026-12-20 on the owner's list (OPEN-ITEMS #54): `wrangler_version` replaces `wrangler_major`. No caller passed `wrangler_major`.
- Moving `v1` or SHA-pinning callers: tag moves and caller edits are owner-class fleet events.
- live-375 title/meta check: header and README promise it, code does not enforce it, and the header also says keep logic identical to livecheck.js. Doctrine conflicts with itself; owner call.
- Self-CI for this repo (actionlint, committed create-step harness): new workflow plus a downloaded linter binary; next pass.
- README "Reference conversions" list is stale (nine callers now, two listed); cosmetic.

**Definition of done:**
- No `${{ inputs.` appears inside any `run:` block of pages-deploy.yml (check: scratchpad check_workflows.py prints no NOTE lines).
- A fake-npx harness shows: exact name present skips create; only `slotmath-old` present creates `slotmath`; create's "already exists" passes; auth failure fails (5/5).
- Validation rejects empty, uppercase, leading-dash, shell-metachar and newline-smuggled names and non-digit majors; accepts all nine caller names (11/11).

## Improvement history

### 2026-12-15 — Audit (health check only)
- **Trigger:** scheduled review (batch run, no owner interview)
- **Findings:** 0 critical, 5 important, 7 nice-to-have
- **Top concerns:** (1) `pages-deploy.yml:97-101,109-111` put `${{ inputs.* }}`
  straight into shell in steps that hold the Cloudflare token; move them to
  `env:`. (2) Eight of nine callers use the movable `@v1` tag with
  `secrets: inherit`, so whoever can move `v1` reaches every secret those
  repos can see; pin callers by SHA, pass the two secrets by name, protect the
  tag. (3) `wrangler` runs unpinned inside its major (`npx wrangler@4`) with
  the token in env. (4) `pages-deploy.yml:97` matches the project name as a
  substring/regex, so a new project whose name is contained in an existing
  one is never created. (5) `live-375.yml:264` does not enforce the
  "title or meta description" check its header and the README promise.
- **Action taken:** Audit only — no fixes this session. Reviews done by hand; installed /security-review, /ce-code-review and data-science-reviewer did not run. Workflow files and tags are owner-class here, so every finding is report-only; this PLAN.md is the only change.
- **Next review:** 2027-01-12

### 2026-12-16 — Improvement pass
- **Trigger:** scheduled review (batch run, no owner interview)
- **What was reviewed:** both workflows, README, git history (gitleaks), caller pins across local checkouts; ce-code-review (correctness, security, maintainability+testing).
- **What was fixed:** inputs to env in secret-holding steps; exact project-name match with "already exists" fallback; by-name secret passing documented; input validation for project_name and wrangler_major; workflow files added.
- **Deferred:** exact wrangler pin, v1 tag move / caller SHA pins, live-375 title/meta enforcement, self-CI, stale caller list in README (see Current arc, Out of scope).
- **Next review:** 2027-01-13
