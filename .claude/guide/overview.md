# Overview: pause, idea, architecture, roadmap, references

# qodebase (internal name: forq)

A Git platform for the age of agents, built entirely on Cloudflare, phone-first and
used from a desktop too. Every project runs, and every fork comes with its own agents.

> **PAUSED since 2026-11-03 (Eyal: "cancel the forq worker account").** Everything
> on the forq Cloudflare account was deleted: all Workers (forq, qodebase-talk,
> qbfleet, qb-board, qbsim-cloud, moltbot-sandbox, the app/ui demos), the 4
> container apps, R2 buckets, KV, the artifacts-events queue, AI Gateways and
> every Artifacts repo (namespaces forq, qbfleet*, qbsim). Workers Paid, R2 Paid
> and Images Stream Basic were cancelled and expire 2026-12-02. qodebase.app
> (front Worker, personal account) serves a paused page (`PAUSED=1` in
> front/wrangler.jsonc). projectsbase.dev and ttyview.dev moved to the personal account 2026-11-03, no Worker on either.
> Backups: `~/.local/share/forq-backup-2026-11-03` (4 qbsim repos have none, see NOT-BACKED-UP.txt; git bundles of every main
> repo, the qodebase-video and attachments R2 objects, repo lists). Reviving it
> means resubscribing, redeploying every Worker, and restoring repos from bundles.

Local paths and operator notes (the `<…>` names below): `CLAUDE.local.md` (not in git; Claude Code loads it with this file).

## The idea

- **Project page:** the live app first, code one tap away, the project's agents
  as cards.
- **Router:** you talk to it (text now, voice later); it splits the request into
  tasks and opens one agent per task.
- **Agent = one container box + one Artifacts fork.** Agents never share a
  working tree, so they never collide. Chat in front, terminal behind.
- **Merge from the phone:** an agent pushes to its fork, its card says so, you
  tap merge, the router does the git.

## Architecture (v0)

| piece | how |
|---|---|
| Worker | one Worker, `projectsbase.dev` in forq's own Cloudflare account (Access on `/login`) |
| Project | one Durable Object per project: repo name, agent list, status |
| Agent box | container DO on the `durable_object` scheduling policy + snapshots, **`box/Dockerfile` image pinned by digest** (Claude Code + mobile-agent + `box/box-api.mjs`; was computer2's image until 2026-10-02). Copy the slim parts of opendev `computer-next/src/computer2.ts`: boot over `exec`, snapshot on stop, idle stop at 5 min, secrets in tmpfs |
| Repo | Artifacts namespace `forq`: one main repo per project (new or **imported from GitHub**), one **fork per agent**, a write token scoped to that fork |
| Model | Claude Code in each box with Eyal's **subscription** (`CLAUDE_CODE_OAUTH_TOKEN`). Personal use only; a public version needs bring-your-own API key or a capped platform credit |
| Router | Claude Code too, in its own box, with a small `agents` CLI: `spawn "<task>"`, `list`, `status <state>`, `merge <id>` |
| Status | agents report through the CLI (`agents status pushed`), not Artifacts push events, which are per-repo subscriptions |
| Phone UI | project page: router composer on top, agent cards below (task, state, last line), tap → that box's chat view (from computer2), Terminal button behind it |

Not in v0: per-branch previews, voice, Google login, multiple users, contest video.

## Reference code

- `<opendev computer-next>` — computer2 ("Fast
  computer"): read its `CLAUDE.md` and `FINDINGS.md` first. Boot, snapshots,
  chat page, gotchas (deploys kill running boxes, 2.56 GB first pull per host,
  no `max_instances`, `chown 0:0 /`, WS proxy through the DO's `fetch()`).
- Artifacts docs: https://developers.cloudflare.com/artifacts/ (binding,
  repo-scoped tokens, import, event subscriptions via Queues).

## Cloudflare announcements that matter (Birthday Week, 2026-09-28..10-01)

- **Containers rebuilt** (`/faster-agent-sandboxes/`): 648 ms median start,
  image + size per start, snapshots beta. The legacy `Container` class is
  supported until **2026-12-31**; use `this.ctx.container` directly.
  `cloudflare/debian-trixie` system image is pre-loaded on hosts (no first pull).
- **Artifacts** (`/next-git-platform-on-cloudflare/`): binding, events, Workers
  Builds deploy on main + preview per branch, US/EU jurisdiction.
- **Issues → coding agent** (`/real-time-issue-detection/`): Workers error
  monitoring can POST grouped errors to a webhook → the router opens an agent
  card to fix it. v1.
- **Kitesurf** (agent browser on Workers): a reviewer agent can check each
  fork's preview. v1.
- **Cloudflare OS managed**: nearest Cloudflare-made neighbour (company agent
  workspace, git to GitHub, not phone-first, no fork/social model).

## Roadmap

- **v0** — personal engine: one project, router + N agents on N forks, cards, merge.
- **v1** — the "new GitHub" layer: public project pages, Import from GitHub,
  Fork & run, preview per fork, Issues → router, reviewer agent. ≈ contest entry.
- **v2** — profiles, project feed, discovery, outside contributors (BYO key).
