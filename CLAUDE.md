# qodebase (internal name: forq)

A Git platform for the age of agents, built entirely on Cloudflare, phone-first.
Every project runs, and every fork comes with its own agents.

**PAUSED since 2026-11-03 (Eyal: "cancel the forq worker account").** The forq
Cloudflare account is empty and its paid plans are cancelled. Only the front Worker
is live: qodebase.app shows a paused page. **Most guides describe the system as it ran
before the pause**; hosts, Workers, buckets and repos named there are gone. Do not revive,
resubscribe, or deploy forq to another account unless Eyal asks. What was deleted and
where the backups are: `.claude/guide/overview.md`. Never delete the backups.

**This file loads into every tab, so keep it under 12 KB.** Details live in
`.claude/guide/`. Write new notes there; add a line here only for a rule every change
must know. No `@` imports (they load the content anyway).

Local paths behind the `<…>` names: `CLAUDE.local.md` (not in git; loaded with this file).

## How it fits together

- **forq Worker** (`src/`, `wrangler.jsonc`): the site and API. Projects, the Registry, Landing, installs and builds are Durable Objects.
- **Agents**: one container box plus one Artifacts fork each. A router splits a request into agents, a reviewer checks pushes, Landing merges onto main.
- **Live apps**: each project on its own host (`src/run.ts`), away from the site's origin.
- **Talk** (`src/talk*.ts`, `talk/`): its own Worker, `qodebase-talk`, behind forq.
- **Front** (`front/`): Worker `qodebase-front`, personal account. The live one.
- **Other**: `cli/qb.mjs` (the CLI), `selfhost/` and `forq-release-selfhost/` (copies for other people), `sim/`, `scripts/lab/`, `video/`.

Visible text says qodebase; code, cookies, headers and the Worker keep "forq".

## Run, test, deploy

- Unit tests: `node --experimental-strip-types --test src/*.test.mjs src/landing/*.test.mjs`. Phone check (`scripts/check-mobile.mjs`) and Talk eval (`scripts/talk-eval.mjs`) need the live system, so not while paused.
- **Front (the only deploy while paused):** `cd front && CLOUDFLARE_API_TOKEN=$(cat ~/.config/cloudflare/deploy-token) CLOUDFLARE_ACCOUNT_ID=<personal account id> npx wrangler deploy --tag "$(git rev-parse --short HEAD)"`. `PAUSED=1` stays in its config.
- **forq (not while paused):** forq account token, always with `--tag`, from a clean worktree, when no install is running: a deploy loses any command a Durable Object is running in a box (installs, builds). Talk-only changes deploy with `-c talk/wrangler.jsonc`. See `running-and-hosts.md`.
- `git push` goes to a **public** GitHub repo. It deploys nothing.

## Read before you edit

Open the guide for the area you touch **before changing code**. To find something,
`rg -n "<word>" .claude/guide`. A comment or doc that says "see X in CLAUDE.md" means a
section now in the guide. Where two guides disagree, trust the later date.

- `.claude/guide/overview.md`: The pause and backups, the idea, architecture table, roadmap, reference code, Cloudflare announcements.
- `.claude/guide/running-and-hosts.md`: Name, accounts, domains (qodebase.app, projectsbase.dev, ttyview.dev), front Worker, sign-in, admin API and secrets, seeds, what a deploy breaks.
- `.claude/guide/projects-and-code.md`: Private projects and run passes, GitHub import, code browser, diffs, search, run host and `SERVE_V`, GitHub mirrors.
- `.claude/guide/boxes.md`: Agent boxes: durable delivery, `send()`, router/agent/reviewer roles, mobile-agent, folder trust, tokens.
- `.claude/guide/worker-projects.md`: BuildBox, deploying Worker projects, previews, `CF_DEPLOY_TOKEN`, Issues webhook.
- `.claude/guide/claude-and-cost.md`: Whose Claude runs what, pasted keys, plan tokens, AI Gateway billing, container and Artifacts cost.
- `.claude/guide/install.md`: Install into your own Cloudflare (OAuth, Installs DO, templates: T3 Code, OpenClaw, Hermes, Mobile Agent, Pi), self-hosted copies, release.
- `.claude/guide/qb-cli.md`: The qb CLI, device sign-in, bearer tokens, git credentials.
- `.claude/guide/baseline.md`: About/privacy, feedback, kstats, share cards, health, alerts, crawler gate, paused pages, hello@qodebase.app mail.
- `.claude/guide/landing.md`: Merge queue, MergeBox, demo mode, flags, Watch a run, run timeline, intent tree, agent board.
- `.claude/guide/lab.md`: Variants lab: runner, flags, budget guards, scoring, prices.
- `.claude/guide/talk.md`: Voice and typing: decide/chat lanes, dictation, spoken replies, voice bar, latency, recordings, caps, page tools, ask box.

Also: `DESIGN.md` before any UI, `TASKS.md`, `docs/`, `sim/README.md`.

## Rules for every change

**Public repo, shared tree**
- Never commit secrets, emails, account ids, home paths or personal notes. Use a `<…>` name and put the value in `CLAUDE.local.md` or another `*.local.md`. The guides are public too.
- The lab's hidden tests live in a private repo: never in this repo or in a box.
- Several agents share this tree. Commit by explicit path, never `git add -A`. Never `git checkout` `public/lab/runs.jsonl`: a run was lost that way.

**Whose Claude and whose money** (`claude-and-cost.md`)
- `bootSpec()` picks each box's credential from the project's **owner**, never the requester. Nobody else's work ever runs on the owner's subscription; public Watch runs use scripted agents, no model.
- A plan token is used only through the unmodified `claude` binary, never by our own API calls. Remove no auth method. No fallback: a failed key stops that person's boxes, it never moves to another key or plan.
- Gateway billing is opt-in and spends credits. Only Sonnet and Opus builds: Haiku 5.5 calls are sent as Sonnet 5.5.
- Keep every cap: idle stops, agents per project and in total, Talk's daily caps, the lab's budget guards. forq's AI use is **not** under remote-manage's AI breaker. A box bills full memory while awake, and state-file changes or polling must never count as use.
- Every new metered thing gets a `cloudcost` line or `gaps` entry the same day.

**Secrets**
- Never log tokens, or a box's process list (it shows the Claude token). Pasted keys and box specs stay encrypted at rest.
- `CF_DEPLOY_TOKEN` and `REPLAY_GATEWAY_TOKEN` never enter an agent box; an installing user's access token is never logged.
- The Registry stores only hashes of qb tokens; a bad bearer is a 401, never anonymous.
- `x-talk-who` is stripped from incoming requests; front headers count only with `FRONT_SECRET`.

**Private data** (`projects-and-code.md`)
- A private project is owner and admin only, on every path; others get the same 404 as a missing project. Every list goes through `listFor()`; Explore never lists them; live app hosts need a run pass. A private Worker project's deployed app is still public.
- Voice clips (`/api/talk/clip`) are for the owner only. The privacy page states what kstats and feedback keep: change it with the code.

**Losing work**
- `POST …/mirror` makes a project a mirror: each sync force-pushes GitHub over its repo. Never mark a project with its own commits.
- `qb uninstall` deletes the person's Worker **with its data**; `/api/admin/delete` deletes repos and boxes.
- Landing pushes to main without force. Keep it so.
- Never deliver text to a box from `waitUntil` (cut at ~30 s): use the Durable Object alarm. Never type into a box unless a `claude` process runs there, or the text runs in bash.

**Talk's gate**
- Delete, sign out and revoke never happen by voice. Stop, pause, resume, merge, build, start and watch need a yes. A change request is sent only after the person confirms it. Keep `gate()` and its client mirror the same.

**Serving**
- Bump `SERVE_V` when what is served for the same commit changes. Never assume the branch is `main`: read `HEAD`.
- Names and handles cannot contain `--`; each app keeps its own origin.
- `noindex` and the crawler gate stay until launch (`baseline.md`).

**Eyal's decisions**
- Moving the qodebase.app registration needs his approval.
- Third-party agents need social proof: `pi-on-cf` and Personal Agent were dropped, do not bring them back. Grok is skipped for now.
- The published address is hello@qodebase.app. Its mail handler forwards to Gmail first; nothing after that may undo it.
