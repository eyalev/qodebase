# Claude sign-in, gateway billing, cost

## Claude sign-in: whose Claude runs what (audit 2026-10-12)

Rules: the owner's Claude subscription policy notes (`<subscription policy doc>`; Anthropic, Oct 2026). Allowed: a platform runs the real,
unmodified `claude` binary and the person signs in with their OWN plan. Not allowed: our own agent loop calling the API
with a plan token; anyone's work on someone else's subscription. Audited (file:line evidence in the qb6 session,
2026-10-12):
- **One decision point:** `bootSpec()` (index.ts) picks every box's credential from the project slug's owner, never
  the requester. Instance owner (`onSubscription` = OWNER_HANDLE or the reserved `forq` handle, auth.ts) -> the env
  `CLAUDE_CODE_OAUTH_TOKEN`; anyone else -> their own stored key (setup-token -> `CLAUDE_CODE_OAUTH_TOKEN`, API key ->
  `ANTHROPIC_API_KEY`). No key -> refused. Agents, routers, reviewers (all pool reviewers), the ask box and `forq
  dedupe` (reads the box's own tmux env) all get it from there.
- **Nobody else's work on the owner's subscription:** the merger's model replay (tier 2, `QB_CLAUDE_TOKEN`) runs only
  for OWNER_HANDLE / `forq` projects and never for a public Watch run; Watch-a-run agents are scripted (no model, no
  container); Talk uses Workers AI only; installs get their own OWNER_HANDLE and no Claude secrets; ask/landing/flags
  routes are owner-only.
- **Plan tokens only through the binary:** every use is `claude` (interactive in tmux) or `claude -p` (ask box, merger
  replay, dedupe, the paste check). The binary is installed unmodified (box/Dockerfile: claude.ai/install.sh; managed
  image: `npm i -g @anthropic-ai/claude-code`); nothing patches it. The only direct Messages API call is
  buildsuggest.ts with qodebase's own API KEY (Workers AI when unset), never a plan token.
- **No auth method removed:** nothing unsets `ANTHROPIC_API_KEY` or other auth vars, no flag disables a method. Fixed
  2026-10-12: the merger replay set `ANTHROPIC_API_KEY=''` when none was given; it now passes only what it has.
- **Subscription only (2026-10-12):** no fallback anywhere (a person's work never moves to another key or anyone's
  plan). A box that sees Claude Code's auth error (`OAuth token has expired`, `Invalid API key`, `/login`, …) reports
  once (box.ts `#authCheck`): the person's key is marked `keyFailed`, all their boxes stop (`stopUserBoxes`), none
  start until they connect again (bootSpec refuses), Build answers `{need:'key'}`, pages carry `data-needs-key`.
  The owner's own subscription only logs (`auth_failed`).
- **The paste:** `POST /api/me/key {key}` -> `{ok, tail, kind: plan|api}`. API keys: one `/v1/models` call. Plan tokens:
  one tiny `claude -p` in BuildBox `keycheck` (throwaway HOME, the token only in that process's env, never logged).
  Stored AES-GCM (`KEY_ENC_SECRET`); `DELETE /api/me/key` removes it. Saving or deleting stops the person's awake
  boxes, so none keeps running on the old key.
- **Grey, as for Amp:** we store a pasted setup-token (encrypted). `qb-agent dedupe` reads the credential from the box's
  tmux env because Claude Code keeps it out of its Bash tool's env (same person's credential, same box).
- **Closed 2026-10-12:** the ask box keeps its boot spec (credential + tokens) AES-GCM-encrypted at rest
  (`askSpecEnc`, same key store as pasted keys; an older clear spec is sealed on first read). `boot.env` lives on
  tmpfs (verified on a live box: /run, /run/opendev, /run/forq are tmpfs; `/tmp/boot.env` is a link into it) and
  holds no CC_ENV after start (boot.sh deletes the line; checked: 0 lines).

## Cost (read `<cost-hygiene doc>` before adding anything metered)

- Artifacts (billing from 2026-10-14): 10k ops/month free, then $0.15 per 1k;
  1 GB free, then $0.50/GB-month. Risk: an agent `git fetch`-ing in a loop.
- Containers: a box bills its full memory while running (1 vCPU / 3 GiB custom
  size). Idle stop at 5 min, hard cap on agents per project and in total, in code.
- The subscription's 5-hour window is shared by every agent: parallel agents
  drain it faster. Measure it in v0.
- Every metered thing gets a `cloudcost` line or `gaps` entry the day it is created.

## Gateway billing (Claude on forq's AI Gateway credits, opt-in, 2026-10-14)

Landing flag `billing: 'plan' | 'gateway'` (default plan; `POST …/landing/flags`, or admin
`POST /api/admin/landing-flags {slug, flags:{billing}}` for a project that doesn't exist yet). With `gateway`, the
project's boxes (router, coders, reviewers) get `ANTHROPIC_BASE_URL=<API_BASE>/api/aig/anthropic` and their own agent
token as `ANTHROPIC_API_KEY`; forq (`aigAnthropic` in index.ts) checks the token, drops it, adds `cf-aig-authorization`
(REPLAY_GATEWAY_TOKEN, never in a box or a log) and streams from AI Gateway's native Anthropic route on gateway
`qodebase-replay` (authenticated, 600/min). Billed from unified-billing credits; the budget guard prices it at API rates +5%.
- **Haiku 5.5 is NOT billable this way (measured 2026-10-14):** the gateway forwards it to Anthropic without a key
  ('x-api-key header is required'). Opus 5.5, Sonnet 5.5 and the 4.x models work. Haiku 4.5 refuses Claude Code's 5.5
  requests; Cloudflare's REST `/ai/v1/messages` refuses Claude Code's requests (system blocks, roles). So the proxy sends
  Haiku 5.5 calls as Sonnet 5.5 (logged, `aig` module): use gateway billing only for Sonnet/Opus builds (Eyal's call).
- The credit balance API (`/ai-gateway/billing/credit-balance`) reports CENTS (100.00 = $1.00).
- Logs: Workers Logs module `aig` (call, status, ms, model swap); costs per gateway in `aiGatewayRequestsAdaptiveGroups`.
