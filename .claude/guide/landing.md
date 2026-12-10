# Landing system, intent tree, agent board

## Landing system (src/landing/, contest work, 2026-10-07)

How changes get onto main when many agents work at once (docs/contest/PLAN.md, brief
docs/contest/landing.md; owner tab qb6). UI: src/landingui/ (qb7), view "Agents at work".
- **Landing DO** per project (idFromName(slug)), separate from Project on purpose (the 2 s
  poll and the queue alarm never touch the Project DO): change records (intent, agent,
  fork, base, claims, events in plain words), claims + `overlap` warnings, the merge
  queue (alarm-driven trains of up to 8, stacked changes only after their base), tier-3
  escalation, `view()` = the qb6/qb7 contract. Infra failures back off 5 s doubling to 5 min.
- **MergeBox** container (`<slug>--merge`, forq-box image by digest, 1 vCPU / 3 GiB,
  idle stop 5 min) runs src/landing/mergejob.mjs (Text module): each change's reviewed
  diff (base..commit) applied to the LATEST main with `git apply --3way`; conflicts in
  shared files go to tier-1 handlers (package.json key merge, list files = routes/index/
  CHANGELOG/`.qodebase/landing.json` "list", lockfile regenerate); checks once per train
  (`.qodebase/landing.json` "check"), on failure one by one so a bad change bounces alone;
  records as git notes `refs/notes/qodebase`; one plain (non-force) push.
  **Custom container sizes need ≥ 3 GiB per vCPU**: 1 vCPU / 2 GiB was refused with no
  error, and exec() said "container not running" for 90 s (2026-10-07).
- **Demo mode**: DemoAgent DOs (`<slug>#<n>`) are SCRIPTED agents (no model, no container):
  they take tasks from src/landing/demoproject.ts (the Corner Café site, 14 tasks ordered
  so the story happens: handler replays, a bounce + fix, a lead redo, a stack), fork in
  Artifacts and push real commits with sim/cloud/src/gitpush.js. Caps in code: 12 agents,
  20 minutes. Demo project: eyal/corner-cafe (`info.landing = true` → the view is its tab).
- API: `GET /api/p/<o>/<n>/landing`, `POST …/landing/{approve,demo,flags}` (owner),
  `GET …/landing/state` (admin: merger box + each scripted agent's state and last error).
  Demo: `{"action":"seed"}` once on an empty project, then `reset` / `start {agents, speed}` / `stop`.
- Tests (real git, no Cloudflare): `node --experimental-strip-types --test src/landing/*.test.mjs`.
- **After a deploy, a Durable Object that never goes idle keeps running the OLD code**
  (scripted agents ticking every 1.5 s ran pre-deploy code for 3+ minutes, 2026-10-07;
  idle ones switch within a minute). Deploying a demo change: `stop`, wait until
  `landing/state` shows no agent alarms, then `start`.
- **Real agents** (projects with `info.landing`): src/landing/hooks.ts records at spawn
  (`qb-agent spawn --files a,b` = claims, `--on <agent>` = stacked), push/verdict hooks, the merge tap
  and `qb-agent merge` queue the change; landed agents are marked merged; bounced agents and the
  router are told through Landing's outbox (delivered from its alarm). `qb-agent sync-main` rebases
  an agent on main. Flags (`POST …/landing/flags`): `agentModel` (the boxes' model on the
  subscription, e.g. claude-haiku-5-5), `llmReplay` + `replayModel` (tier 2 in the merger box,
  default claude-haiku-5-5; `landing.reviewedDiff` vs `landing.diff` = diff-of-diffs),
  `publicWatch` (Watch a run: anonymous `POST …/landing/watch`, caps in Landing.watchClaim).
- After a deploy: `GET …/landing/restart` (admin) puts a project's Landing and MergeBox on the
  deployed code; the view's `code` and the merger's `version` say which code answers. Don't poll
  an object you want to go idle.
- Restart arms the alarm before aborting (an alarm cut by the abort is never retried: a run's
  queue stood still). Reviewer pool: a reviewer whose dispatch fails, or whose review is resent
  after 4 min, rests 2 min so the next try goes to another box (one box that could not start,
  'container connection temporarily unavailable', held a run for 17 min, 2026-10-08).
- Stacked changes: base = the parent's pushed commit until the parent lands, then where the fork
  meets main (hooks.onPushed).
- Projects: eyal/corner-cafe (public demo + Watch a run), eyal/cafe-real (real Haiku agents),
  eyal/cafe-lab (private test bench).
- Cost: cloudcost gap `qodebase-landing` (local cloudcost settings).
- **Run timeline** (T1, src/landing/timeline.ts): `GET …/landing/timeline` (owner, or anyone on a publicWatch project) =
  lanes + spans + marks + critical path + totals, built from change events and trains; the merge job and MergeBox time
  their phases (box queue, cold/warm wake, fetch, apply/replay, checks, notes, push) and keep them on each train, with each
  fetch's own ms. What it showed first (2026-10-12): fetching was most of a train. Fixes: a warm box remembers main's branch
  and fetches main + notes + forks at once (forks after main only on a shallow clone); each fork is **prefetched** into
  `refs/qb/p/<id>` at the agent's push and again at approve (only when the box is awake with a clone; read token per fork;
  never into a working tree), and the train skips forks it already has. Watch run: median train 5.5 s -> 2.9 s, fetch per
  train 3.8 s -> 1.6 s, merger busy 54 s -> 33 s; warm trains fetch in ~0.6 s.

## Intent tree (src/intents.ts + src/landingui/intents.js, qb5, since 2026-10-14)

Read-only answer to "what does the developer see when a thousand agents work on one codebase": browse intents, not agents.
- Real builds: request (Project.requests) -> areas (the known area path holding most of a change's claims) -> each agent's
  intent (Landing change; agents numbered like the work page) -> its record, commits, diff. Fleet runs: the job -> folders
  nested by path (one-child chains collapsed) -> each file (last record wins; the diff from /runs' change endpoint).
- Status rolls up (needs you > blocked > working > waiting > done) with counts, $, time; children sorted by it and paged
  (50, max 200). `?why=<id>` = path to the request, `?find=<words>` = nodes by words (Talk's `intent` page action).
- API: `GET /api/p/<o>/<n>/intents` (same readers as /landing, behind the private gate) and
  `GET /api/runs/<repo>/<run>/intents` (fleet /records NDJSON, ~3 MB per 4k files, memoised per isolate: 15 s live, 1 h ended).
- UI: tab "Intents" + `#/intents`, `#/intents/why/<id>` on the work page; `#/intents/run/<repo>/<run>[/why/<id>]` and
  `#/intents/step/<label>` on /runs. The host calls `window.qbIntentsMount(root)` after every innerHTML; state lives in
  intents.js, so host re-renders keep what is open. build.mjs prepends intents.js to WORK_JS and RUNS_JS.
- Tests: `node --experimental-strip-types --test src/intents.test.mjs`; screenshots on real fixtures:
  `node --experimental-strip-types claude5/intents/harness.mjs --src .` then `node claude5/intents/shots.mjs`.

## Agent board (src/landing/board.ts, docs/board/PLAN2.md, since 2026-10-10)

Who works on what, live, inside each project's Landing DO (SQLite table `board`, 24 h). Landing flag
`board` (off by default; the lab A/Bs it), `crossDedupe`, `nextTask` (self-picked backlogs).
- Posts: the platform at spawn/push/review/queue/land/bounce; the box hook (`qb-agent hook`, installed in
  /workspace/.claude/settings.json at boot only while the flag is on) on edits (file, debounced 30 s),
  commits (subject + files), and it puts the board into the agent's context on each prompt.
- Agents: `qb-agent who [--recent [30m]] [--files a,b] [--area X]`, `qb-agent intent "…" --files a,b` (reply
  carries live work on those files + finished work), `qb-agent dedupe <file>|"task"…` (one Haiku `claude -p`
  in the box; credentials come from tmux because Claude Code keeps them out of its Bash tool's env).
- People: `GET /api/p/<o>/<n>/landing/board?recent=30&files=&area=&tail=N`; `view()` has `board {rows, aliases}`.
- A second router per project: `<slug>--router2` (two-teams scenario).
- After the adversarial review (W10, 2026-10-12): task ids count only when a registered list has them
  (`qb-agent tasks <file>` or `qb-agent dedupe <file>`, router only; ES2022/SHA256 are not claims); only the router
  registers lists and alias pairs (agents get 403); the hook posts an `alive` heartbeat on any tool use (at
  most every 2 min), so a slow agent keeps its claim; flag `claimNext` = atomic `qb-agent next` (pickNext in
  board.ts: first task not done, not held by a live agent, not an alias's second name; asking twice returns
  the same task; a landed change marks its claim done). Two-teams: qb-agent next hands out the union of lists.
- Tests: `src/landing/board.test.mjs`, `src/landing/boxhook.test.mjs` (the qb-agent CLI against a stub API).
