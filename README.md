# reusable-workflows

Org-level reusable GitHub Actions workflows for the Lailara fleet.

## `pages-deploy.yml` — Cloudflare Pages deploy

Owns the shared deploy tail only: credential check → create-project-if-missing
→ `wrangler pages deploy`. The org-level `CLOUDFLARE_API_TOKEN` and
`CLOUDFLARE_ACCOUNT_ID` secrets are passed in by name. Callers keep
their own build / data-pipeline / gate steps.

### How to convert a repo

1. In the caller, build the site in its own job and upload the output dir:

   ```yaml
   - name: Upload built site
     uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a # v7.0.1
     with:
       name: site
       path: build          # the dir wrangler would have deployed (e.g. build, web/build, dist)
   ```

2. Replace the deploy steps with a job that calls this workflow:

   ```yaml
   deploy:
     needs: [build]
     uses: lailarallc/reusable-workflows/.github/workflows/pages-deploy.yml@v1
     with:
       project_name: slotmath      # the Cloudflare Pages project name, explicit
       artifact_name: site
     secrets:
       CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
       CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
   ```

   Pass the two secrets by name rather than `secrets: inherit`: `inherit`
   hands this workflow every secret the caller can see, and it needs only
   these two. Both are org-level secrets on `lailarallc`; never add them as
   repo secrets. Existing `secrets: inherit` callers still work.

Always pin `@v1` — never `@main`. The `v1` tag is the versioned contract:
editing this workflow and moving the tag is a deliberate, logged fleet event
(like the frame's releases), so a shared-workflow change can never silently
alter every fleet deploy at once. Breaking changes cut a new major (`v2`).

The artifact's *contents* become the site root, so `path: web/build` in step 1
deploys `web/build/*` at the root — no `deploy_subdir` needed.

### Reference conversions
- `slotmath-fair-share` (Slot Math) — SvelteKit, `build/`
- `cinderhaven-promo-incrementality` (Lift Math) — Python pipeline + SvelteKit, `web/build/`

Remaining Cloudflare Pages deployers in the fleet are next-touch conversions
(convert opportunistically when a repo is otherwise being edited).

## `live-375.yml`: fleet layout check (pilot, not required)

Runs the livecheck assertions (HTTP 200, `scrollWidth <= innerWidth`, no em or
en dash in visible text, title or meta description, visible text longer than
`min_text_len`) at 1440, 1280 and 375 px. Any FAIL fails the job and uploads
screenshots as the `live375-shots` artifact. Infrastructure steps get one
retry; an assertion FAIL never does.

- `serve_kind: static` runs `build_cmd`, serves `serve_dir` on localhost.
- `serve_kind: docker` builds the repo's Dockerfile and runs it on `port`.
- `serve_kind: url` checks `base_url` (the live site). With
  `wait_for_workflow: <deploy file>` it waits for that workflow's run on the
  same commit first.

Caller shape (the job id/name `live-375` makes the context `live-375 / check`):

```yaml
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
  actions: read
jobs:
  live-375:
    name: live-375
    uses: lailarallc/reusable-workflows/.github/workflows/live-375.yml@<full commit SHA>
    with:
      serve_kind: ${{ github.event_name == 'push' && 'url' || 'static' }}
      build_cmd: npm ci && npm run build
      serve_dir: build
      base_url: https://example.lailarallc.com
      wait_for_workflow: deploy.yml
```

Pin by full commit SHA. The check script is inline in the workflow, so the
pin covers it. `v1` stays on the `pages-deploy.yml` contract and is not moved.

---
Built by [Lailara LLC](https://lailarallc.com): data and process hygiene for data operations, AI auditing and training, and business intelligence.
