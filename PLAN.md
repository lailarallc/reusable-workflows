# reusable-workflows — PLAN

Org-level reusable GitHub Actions workflows for the Lailara fleet
(`pages-deploy.yml`, consumed at the `v1` tag; `live-375.yml`, consumed by
full commit SHA). A change to a workflow file here changes how every calling
repo deploys, so workflow edits and tag moves are owner decisions.

## Current arc

None open. Open findings from the latest audit are listed below.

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
