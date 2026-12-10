# Running it, accounts, hosts and domains

## Name: qodebase (since 2026-10-06)

The product is **qodebase** at **https://qodebase.app**; "forq" stays as the
internal name (directory, Worker `forq`, DO classes, Artifacts namespace,
cookies, `x-forq-*` headers, the showcase handle
`forq`). Visible text says qodebase. The public GitHub repo is `eyalev/qodebase`.
- **qodebase.app was registered in the PERSONAL account**.
  Cloudflare lets a Registrar domain move between accounts only 10+ days after
  registration, so until then **`front/`** (Worker `qodebase-front`, personal
  account, deploy with the OAuth wrangler login) forwards every request to
  projectsbase.dev with `x-qb-front: <FRONT_SECRET>` + `x-qb-host`; forq's
  `fromFront()` (index.ts) checks the secret and rewrites the URL to
  qodebase.app, so all code sees the real host (`FRONT_HOSTS`, `isUiHost()` in
  env.ts). Visitor IP and cf facts ride along in `x-qb-ip` / `x-qb-cf`.
  Secret: `<front-secret file>` (set on both Workers).
- Sign-in on qodebase.app: Access sits only on projectsbase.dev/login, so the
  front sends `/login` to `projectsbase.dev/login?to=qodebase.app` and forq hands
  the session back through `/session` (the variant-host handoff).
- Cloudflare OAuth ("Sign in with Cloudflare"): the callback follows the host
  (`callbackUrl()` in install.ts); `https://qodebase.app/connect/cf/callback`
  is registered on the client.
- **After ~2026-10-16 (needs Eyal's approval in both accounts):** move the
  qodebase.app registration to the forq account (Manage Domain → Configuration;
  DNSSEC off), make it a custom domain of forq, add the Access app for
  qodebase.app/login, set `UI_HOST=qodebase.app` and clear `FRONT_HOSTS`, 301
  projectsbase.dev → qodebase.app, re-verify the OAuth client's domain (TXT) for
  qodebase.app, delete `qodebase-front`.

## Running it (v0)

- **Account:** forq runs in its own Cloudflare account `forq` (Workers Paid) since 2026-10-02, not the personal one.
  Deploy with `CLOUDFLARE_API_TOKEN=$(cat <forq api-token file>) npx
  wrangler deploy` (account token, write all, forq account only, expires
  2027-10-02); the OAuth login cannot see this account. Zones projectsbase.dev
  and ttyview.dev live there. The old instance (personal account) is frozen;
  `forq.kapps.dev`, `forq-run.kapps.dev` and `forq-{a..d}.kapps.dev` 301 to the
  new hosts (redirect rules in the kapps.dev zone). Repo mirrors of the old
  instance and the migration script: `<old-account backups dir>`.
- Phone: https://projectsbase.dev/ (Access team `forqdev`, app `forq sign-in`
  on `/login`, One-time PIN; the owner's email → handle `eyal` via `HANDLES`).
  Design variants: `a.`…`d.projectsbase.dev` (`variants/`).
  Explore → project `/p/<owner>/<name>` → Fork / Send to router / agent cards.
  Agent and router UIs: `/a/<agent-id>/agent/` (router id `<owner>.<name>--router`).
- Live apps: every static project on its own host
  `https://<name>--<owner>.ttyview.dev/` and every agent fork on
  `https://ag-<id>--<name>--<owner>.ttyview.dev/` (`runHost()` in env.ts),
  public, served from Artifacts by `src/run.ts` through the `*.ttyview.dev/*`
  route. Old `ttyview.dev/<owner>.<name>/…` links 301 there. Project names and
  handles cannot contain `--`.
- Seeds: `seeds/` (owner `forq`): calculator, todo, timer, tipsplit. To add
  one: `POST /api/p/forq/<name>/create {description}` → push with the returned
  token → `POST /api/p/forq/<name>/touch`.
- Laptop/admin: `https://forq.forqdev.workers.dev` with header
  `x-forq-secret: $(cat <admin-secret file>)` (acts as `eyal`, or
  `x-forq-as: <handle>`). Verbs: `/api/p/<owner>/<name>` (GET info,
  `create`, `fork`, `agents`, `router`, `merge`, `main-token`, `touch`,
  `agents-html`), `/api/agents/<id>/{state,wake,stop,send,exec,reset}`,
  `/api/admin/delete {repo?, box?, project?}`.
- Boxes call `/api/agent/*` on workers.dev with `x-forq-agent: <id>.<hmac>`
  (HMAC of the id with ADMIN_SECRET), through the in-box CLI `qb-agent` (`src/cli.ts`; `forq` is its old name and still works as an alias).
- Secrets: `CLAUDE_CODE_OAUTH_TOKEN` (the owner's Claude subscription token), `ADMIN_SECRET`.
- **Deploys do NOT kill awake boxes** (measured 2026-10-07: AgentBox/BuildBox use the
  `durable_object` scheduling policy, so a deploy restarts only the Durable Object; the
  container and every process in it kept running). What a deploy breaks is a command
  the DO is running in the box at that moment (an `exec` stream): its result is lost.
  BuildBox jobs resume and ask-box questions retry for that reason.
