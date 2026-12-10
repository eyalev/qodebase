# Worker projects: builds, previews, Issues

## Worker projects (src/build.ts)

- A project with a wrangler config at its root is `kind: 'worker'`. forq's
  BuildBox (`<slug>--build`, same image, no Claude) deploys main as Worker
  `forq-app-<owner>-<name>` on its own host **`<name>--<owner>.ttyview.dev`**
  (custom domain, `APPS_DOMAIN`), and each pushed agent fork as a Preview at
  **`ag-<id>.<name>--<owner>.ttyview.dev`** (`previews_enabled` on that custom
  domain: Cloudflare adds the wildcard record and certificate; own Durable
  Object storage). workers.dev (`*.forqdev.workers.dev`) stays as a fallback.
  Handles cannot contain `--`, so the owner is what follows the last one. A
  proxy Worker on `*.ttyview.dev` is not possible: fetching another Worker's
  workers.dev URL on the same account is error 1042.
- `CF_DEPLOY_TOKEN` (forq-builder): Workers Scripts write on the account plus
  Workers Routes write on the ttyview.dev zone only (custom domains need it).
- Builds run from BuildBox.alarm() (outlive the request), one at a time.
- `CF_DEPLOY_TOKEN` (Workers Scripts write only) goes to one wrangler command
  per build and never into agent boxes. It cannot delete Workers: use the
  account token (`CLOUDFLARE_API_TOKEN=$(cat <forq api-token file>) npx wrangler delete --name forq-app-…`).
- The sanitized config drops routes/env/account_id, refuses bindings that
  need account resources (KV, D1, R2, queues, services…), turns on
  observability + Issues, and adds a `previews` block.
- Agent push on a Worker project: preview build → buildDone → the Project DO
  calls `/api/p/<o>/<n>/review` on workers.dev to start the reviewer.
- **A forq deploy interrupts a build in flight** (the DO restarts and loses its exec
  stream; the container itself keeps running, measured 2026-10-07). BuildBox resumes an
  interrupted job (twice at most) and keeps its result for Installs to fetch.
- Issues: `scripts/issues-automation.sh <forq-app-worker>` (cf CLI) wires one
  app Worker to `POST /api/hooks/issues` (secret header `cf-webhook-auth`),
  which hands the error to that project's router agent.
