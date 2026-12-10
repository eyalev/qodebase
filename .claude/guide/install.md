# Installs into other Cloudflare accounts and self-hosted copies

## Get your own qodebase (self-hosted copies, 2026-10-06)

`/own` → installer template `qodebase` (src/install.ts) puts this code into the
person's own Cloudflare account. Verified 2026-10-06: `my-qodebase` in Eyal's
personal account built a project end to end (router + 2 agents).
- **Release:** `node scripts/selfhost-release.mjs` builds `forq-release-selfhost/`
  from `selfhost/wrangler.jsonc` (no_bundle; extra modules have hashed names, so the
  release config carries its own text/data rules). Commit it, then push this repo to
  the Artifacts mirror forq/forq (`main-token`, force: it was a shallow import) —
  the installer clones that.
- **Two Workers:** `<name>` (the site, whole Worker behind Access; owner's first
  visit creates the account from HANDLES) and `<name>-run` (selfhost/run-worker.js,
  service binding to the main one): live apps in path form (`<run>/<owner>.<name>/`,
  workers.dev has no deeper subdomains) and the boxes' `/api/…` calls (API_BASE),
  which cannot pass Access. `who()` treats a workers.dev UI host as the site.
- **Installer:** per-install vars (#selfhostVars: hosts, OWNER_HANDLE, HANDLES,
  ADMIN_SECRET/KEY_ENC_SECRET kept per name), second deploy of `run/`, then after
  the lock ACCESS_TEAM_DOMAIN / ACCESS_AUD as Worker secrets. Asks for
  artifacts.read/write only for this template (`extra=artifacts`).
- **Boxes (BOX_IMAGE=managed):** start from cloudflare/debian-trixie; `#setup` in
  box.ts installs apt tools, Claude Code, mobile-agent (pinned), boot.sh and
  box-api.mjs (~50 s), and the first box snapshots the base (Registry `baseSnap`,
  SETUP_V); later boxes boot from it in 6-8 s. No Chromium yet.
- **Build** without the forq/blank starter creates an empty repo and the router
  pushes the first files (buildPayload empty=true). Worker projects cannot deploy
  on a copy (no deploy token): the builder refuses them.
- Claude: Settings takes an API key or a `claude setup-token` subscription token
  (`isClaudeToken`); Eyal's my-qodebase has CLAUDE_CODE_OAUTH_TOKEN as a secret.
- Hosted-only parts are off (`SELF_HOST`): /own, personal agents, try cards,
  analytics, og cards, feedback relay.
- **Builds survive restarts** (2026-10-06): a forq deploy reset the builder mid-
  install twice and the result was lost. BuildBox now keeps `running` (resumed
  twice at most), retries a lost container connection, keeps `result:<id>`
  (last 30); Installs asks `BuildBox.result()` while waiting. Still: deploy forq
  when no install is running.

## Install into your own Cloudflare (src/install.ts)

`/personal-agents` → "Install in my Cloudflare" puts an agent into the user's
OWN account with no GitHub and no pasted tokens (research and options:
`docs/deploy-without-github.md`).
- **Sign in with Cloudflare** = forq's OAuth client (forq account;
  secret `CF_OAUTH_CLIENT_SECRET`, laptop copy `<oauth-client file>`).
  Endpoints `dash.cloudflare.com/oauth2/{auth,token,revoke}`; access tokens live
  1 h, refresh tokens rotate on every refresh. **Public** since 2026-10-04
  (projectsbase.dev verified by TXT `cloudflare_oauth_client_publisher=…` on the
  apex; consent screen logo is `/icon.svg`, required to go public).
- **Installs DO** (one per forq email) keeps the encrypted refresh token and runs
  each install as steps from its alarm: workers.dev subdomain → R2 bucket →
  BuildBox `installs` instance runs `wrangler deploy` on the template's prebuilt
  `forq-release/` with the user's access token (never logged) → Access app on
  the Worker (`destinations: [{type: worker}]`, account members + their email,
  Cloudflare IdP when present) → ready. A failed step keeps the build log
  (Details on the progress page) and, where we know it, a fix link.
- **Templates** live in forq's Artifacts: `forq/workers-personal-agent` (import
  of DomWane/workers-personal-agent) with `src/connectors/ai-binding.ts` (Workers
  AI through the `AI` binding, so no `CF_API_TOKEN`) and `forq-release/`
  (`wrangler.base.json`, `no_bundle` index.js, `public/`). Rebuild it with its
  `scripts/forq-release.sh` and push. Add a template in `TEMPLATES`.
- Verified 2026-10-04 at 390 px: consent → Install → ready in ~50 s into the
  personal account, chat + web search + memory working, anonymous → 302.
- **Container agents** (`forq/container-agents`, local `../forq-container-agents`):
  OpenClaw, Hermes, T3 Code. **v2 (2026-10-05):** `durable_object` scheduling
  policy on Cloudflare's managed image `cloudflare/debian-trixie` (no
  Dockerfile, no registry push) with snapshots: first start installs the agent
  (npm / Hermes install.sh) and snapshots once `/opt/forq/installed` exists;
  later starts restore the newest snapshot (install + chats + files + logins
  survive). The DO alarm (1 min) snapshots every 15 min while state dirs
  change and before stopping an idle box (OpenClaw/Hermes 15 min, T3 30 min;
  file changes count as activity because WebSocket traffic never reaches
  fetch()). Measured restarts: T3 Code ~35 s to usable, OpenClaw and Hermes
  ~1.5 min. First installs: T3 ~2 min, OpenClaw ~1.5 min, Hermes ~2.5 min.
  Workers AI via `interceptOutboundHttp('ai.forq', ctx.exports.ForqOutbound)`.
  The Worker refuses anything Access did not sign in, then fills in the agent's
  own login. `/__forq/state`, `/__forq/logs` (install + agent log, processes),
  `/__forq/save`, `/__forq/restart[?fresh=1]`. Container deploys no longer
  restart running boxes (DO policy), so test entrypoint changes with a restart.
  Needs Workers Paid. Snapshot storage price: not documented (cloudcost gap).
  **Idle rule (2026-10-06, after three boxes ran 24/7 for a day):**
  use = requests through fetch(), POST chat completions through ai.forq
  (ForqOutbound → `touch('ai')`), and a kind's `workDirs` (T3: Claude Code
  transcripts). `stateDirs` changes only trigger snapshots and never count as
  use; 4 h with no use stops a box whatever else. `/__forq/state` wakes only
  with `?wake=1` (the waking page); `/__forq/stop` saves and stops. Verified on
  my-hermes: idle_stop 15 min after its last use. An open tab whose UI polls
  over HTTP still counts as use.
  Wakes after the Fable tuning (restore on standard-2, waking page polls
  /__forq/state which also wakes the box, Node compile cache, smaller
  snapshots): T3 Code 18-23 s, OpenClaw 34 s, Hermes ~10 s to its dashboard.
  T3 Code skips its "Connect your computers" wizard: the kind's `headScript` (injected
  into every HTML page) sets `onboardingCompletedAt` in localStorage `t3code:client-settings:v1`.
  T3 Code runs Claude as root with T3's "Full access" (bypassPermissions), which
  Claude Code refuses unless `IS_SANDBOX=1` (set in kinds.ts T3 env since
  2026-10-06; before that every Claude turn failed with "turn/setPermissionMode
  failed" + "Claude runtime stream failed"). A thread whose first Claude turn
  failed stays broken ("No conversation found with session ID"): start a new
  thread. `/__forq/claude-check` runs one tiny `claude -p` with and without the
  flag and prints both (spends a few subscription tokens).
  T3 Code: `/__forq/claude` signs in to Claude Code from a phone (runs
  `claude auth login` in a pty fed from a FIFO; T3's terminal is hidden at phone
  width); linked from the install's ready page.
- **Mobile Agent** (template + kind `mobile-agent` in `forq/container-agents`,
  since 2026-10-06; first named Claude Code / `claudecode`, still an alias in
  KINDS and mapped by `#renamed()` in the Installs DO): the real Claude Code TUI in tmux session `claude` (/workspace,
  `IS_SANDBOX=1`, `--continue`), mobile-agent (public eyalev/mobile-agent,
  pinned `MOBILE_AGENT_REF`) as the phone UI on :8080. The person signs in with
  their OWN Claude subscription at `/__forq/claude`; until then the pane waits.
  mobile-agent only accepts a same-origin browser Origin, so the Worker sends
  `origin: http://container` (Access is the lock). Same container rules as T3.
  `/` opens mobile-agent's `?ui=minimal` (terminal, six keys, input; `?ui=full`
  for everything). Status line from opendev's boot.sh, in Node:
  `[model] ~dir branch* $cost | subscription|API key`. `chown 0:0 /` +
  `XDG_RUNTIME_DIR=/run/user/0` (else Claude warns its messaging socket is off),
  tmux `focus-events on`. Claude starts only after the phone attaches (tmux
  list-clients) + 2 s: with the alternate screen off, lines drawn at the first
  60 columns stay cut off after the phone's resize.
  Codex (`@openai/codex`, pinned in `AGENTS_REF`) in its own tmux tab, started
  when the tab is first opened; from a phone pick "Sign in with Device Code"
  (ChatGPT sign-in waits for a localhost callback). The tab switcher is only in
  `?ui=full`. Grok skipped for now (Eyal, 2026-10-06): no official xAI CLI, and
  Superagent's `grok-dev` 1.1.7 pulls `@coinbase/agentkit` (wallet SDKs, 199 MB).
  After `qb install` updates a box, its Durable Object can run the old code for
  ~1 min: a `/__forq/restart` right away restarts with the OLD entrypoint.
- **Pi** (`forq/pi-durable`, local `../forq-pi-durable`, since 2026-10-06):
  Cloudflare's official example `cloudflare/agents` `examples/next/harnesses/pi`
  (5.8k ★ repo; Earendil's `@earendil-works/pi-durable` 1.0, 113k ★ pi repo):
  pi-durable on a Durable Object via `agents/harness/pi`, Workers AI
  (`@cf/moonshotai/kimi-k2.7-code`) over the AI binding, Workspace on the DO's
  SQLite, `exec` in Dynamic Workers (`LOADER`). Beta upstream. Release worker
  sits in `forq-release/worker/` so `no_bundle` rules skip the UI's JS
  (1.2 MB gzip instead of 3.2). Needs Workers Paid. Replaced the 23-star
  `harshil1712/pi-on-cf` port (`forq/pi-on-cf`, kept in Artifacts, unused) after
  Eyal's social-proof rule for third-party code.
- **Cloudflare Agent** (`forq/agents-starter`, local `../forq-agents-starter`):
  Push with `git push forq HEAD:main` (`origin` is Cloudflare's GitHub repo). Its
  release keeps the Worker in `forq-release/worker/` (no_bundle would upload `client/` too).
  Cloudflare's official cloudflare/agents-starter, the only option that fits the
  free plan. forq changes: model glm-4.7-flash (upstream kimi-k2.7-code needs
  Workers Paid) and real weather from Open-Meteo (upstream returns random demo
  values). No secrets; AI binding + one DO.
- **qb install / installs / uninstall** (`/api/installs` GET|POST|DELETE, bearer
  or session): install = update in place for the same name + agent (a name used
  by another agent is refused); the list is one row per name + account, without
  build logs, and marks `removed` when the Worker is gone (one scripts list per
  account per call); uninstall deletes the Worker (`force`, data included), its
  Access app and the records.
- Personal Agent (DomWane/workers-personal-agent, 11 stars, one author) was
  dropped from the page and installer on 2026-10-05: too small and unreviewed to
  vouch for. Its forq copy (forq/workers-personal-agent) is still in Artifacts.
