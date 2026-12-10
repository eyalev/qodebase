# Agent boxes: delivery, roles, mobile-agent, gotchas

## Durable delivery (never type into a box from waitUntil)

waitUntil work is cut ~30 s after the response. Waking a box can take longer
(a request sat at "waking" for 38 min with nothing delivered). So:
- Router requests: `askRouter` stores the request and `Project.scheduleDelivery()`
  arms the project DO's alarm, which calls `POST /api/p/<o>/<n>/deliver`
  (admin) and waits; 3 tries with backoff, then "failed" with the reason.
- Review dispatch (`startReview`) is awaited by its callers (the review verb,
  agent pushes, verdicts), not left to waitUntil.
- Agent boots are safe: the box DO sends its own first task inside #boot.
- `AgentBox.send()` confirms the text was submitted: the input box must be
  empty within a few seconds (INPUT_EMPTY_SH: the last non-blank line above
  the pane's last horizontal rule is a bare "❯"), else it presses Enter, at
  most twice, and reports "unsent". A tall input scrolls its top rule off
  screen, so never look for two rules.
- `clearContext()`: one Ctrl-C if the input holds leftover text (never on an
  empty input: that starts "press again to exit"), Escape, type /clear, Enter
  (the first Enter only picks the menu entry; repeat while "❯ /clear" shows),
  then wait for the empty prompt before anyone types.
- Next review after a verdict: deferred through the project DO alarm
  (`scheduleReviewDispatch` → `/review-dispatch`, 409 while the reviewer is
  still busy, retried every 20 s): the verdict arrives from inside the
  reviewer's own turn.

## Roles (one box each, `src/box.ts` taskPrompt)

- agent `<slug>--<id>`: its fork, writable; reports with `qb-agent status`.
- router agent `<slug>--router`: main, writable; `qb-agent spawn|send|list|merge`.
- reviewer agent `<slug>--review`: main, read-only token; on every push forq
  queues a review (Project.queueReview → startReview in index.ts), it runs
  `qb-agent fetch-agent` + `qb-agent verdict`. One review at a time; reviews stuck in
  "reviewing" for 20 min requeue on the next page poll.

## mobile-agent in the boxes

The image's mobile-agent is a 2026-09-06 copy. Each box unpacks forq's newer
copy over `/opt/mobile-agent` at boot (once per version, `.forq-rev`), keeping
the image's `node_modules`. After changing mobile-agent
(`<mobile-agent repo>`, commit first):
`MA_SRC=<mobile-agent repo> ./scripts/pack-mobile-agent.sh && npx wrangler deploy`. The script refuses a
dependency change, which needs an image rebuild instead. The sheet's Terminal
tab loads `/a/<id>/agent/?ui=minimal` (terminal, six keys, input).

## Gotchas found building step 1

- Claude Code's folder-trust prompt: boot.sh only trusts `/workspace/project`;
  the agent works in `/workspace/repo`, so `box.ts` pre-writes the trust before
  boot. Without it the task's Enter picked "No, exit".
- `send()` refuses unless a `claude` process exists (`pgrep -x claude`): once
  Claude had exited, the task text ran in bash. tmux's `pane_current_command`
  reads `bash` even while Claude runs (it is in a subshell).
- Artifacts tokens are now `art_v2_…?expires=…` (docs say v1); git auth uses
  the part before `?expires=` as the Basic password via a credential helper
  reading `/run/forq/git-token` (tmpfs).
- Cloudflare answers Python's default `Python-urllib` user agent with error
  1010 (403) before the Worker runs; the CLI sends `forq-cli/1`.
- Right after `wrangler deploy`, requests can still hit the previous version
  for ~30 s (the first seed was created by old code as repo `forq`). Wait
  before scripting against a fresh deploy.
- `ps` inside a box shows the Claude token in boot.sh's tmux command line;
  don't print process lists into logs.
