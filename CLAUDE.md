# reusable-workflows — Project Context for Claude

## What this project is

Org-level reusable GitHub Actions workflows (`workflow_call`) for the
lailarallc fleet. Two today:

- `pages-deploy.yml`: Cloudflare Pages deploy tail. Callers pin the `v1` tag
  (one pins the v1 SHA). Holds `CLOUDFLARE_API_TOKEN`.
- `live-375.yml`: layout check at 1440/1280/375 px. Callers pin a full commit
  SHA. Holds no secrets.

## Stack

- GitHub Actions YAML, inline bash, one inline Node/Playwright script.
- `npx wrangler@<major>` at run time. No package manifest, no lockfile.
- No tests and no CI of its own.

## Rules

- A change on `main` reaches no caller until a caller re-pins or the `v1` tag
  moves. Moving `v1`, cutting `v2`, or editing a caller's pin is an owner
  decision. Never move a tag.
- Inputs reach shell only through `env:`. Never write `${{ inputs.* }}` or
  `${{ github.event.* }}` inside a `run:` block.
- Pin every `uses:` action to a full commit SHA with the tag as a trailing
  comment.
- Secrets are org-level on github.com/lailarallc. Never add repo-level secrets;
  never echo a secret value.
- Files are CRLF in the working tree (`core.autocrlf=true`); keep them that way.
- Before committing a workflow edit: parse the YAML and `bash -n` every
  `run:` block (the scratchpad harness from the 2026-12-16 pass does both).

## Project files

- CLAUDE.md (this file), PLAN.md, HANDOFF.md, DECISIONS.md, FAILURES.md
- README.md: caller-facing usage for both workflows.
