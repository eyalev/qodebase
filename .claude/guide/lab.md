# Variants lab

## Variants lab (qodebase.app/lab, docs/lab/PLAN.md, since 2026-10-08)

Which way of running many agents wins, on real work. Schema: docs/lab/runs-schema.md
(public/lab/runs.jsonl, one line per run; stages.jsonl `event:'summary'` per stage).
Owners: qb6 runner + flags + baselines, qb4 sim/predict.js/plan, qb5 scenarios + scorer, qb7 page.
- Runner (laptop): `node --experimental-strip-types scripts/lab/run.mjs --plan public/lab/stage1-plan.json --order N`
  (or `--scenario <id> --variant '<json>' | --baseline opus-alone|github`). Fresh UNLISTED project
  per run (eyal/lab-…), starter from qb5's scripts/lab/scenario.mjs (stable sha), the variant as
  landing flags (verified before the request), router prompt with the policy's instructions
  (opus-alone: one agent, no router), waits until settled, stops every box, scores on the laptop
  with scripts/lab/score.mjs --judge (hidden tests live in a PRIVATE repo
  `<lab-hidden repo>`, never in this public repo or a box), appends the line.
  Log: `<lab runner log>`. `--out public/lab/runs.smoke.jsonl` for tests.
- Variant flags (`POST …/landing/flags`): plannerModel/coderModel/reviewerModel (haiku|sonnet|opus,
  mapped to the 5.5 ids at box boot), reviewers 0-6 (0 = no review, approved automatically),
  reviewStyle read|adversarial, policy intent|ffa|phases|stacking|leads|github (github/ffa: no
  handlers, no replay, a conflict goes back to the agent to rebase; ffa also skips checks),
  trainMax, claims, dedupe, unlisted, landing.
- Guards: the plan's (API-equivalent total, weekly-meter rise; checked before every run, also
  against the run's prediction; `stopAtWeeklyMeterPct` = absolute meter stop, also polled during a
  run); per run the Landing budget guard (lab ledger rows are per model, `project:model`).
- After each run the runner commits runs.jsonl by explicit path: never `git checkout` it (a run line
  was lost that way). `--collect` rebuilds a line from a finished project; `scripts/lab/recost.mjs`
  re-prices per model when the box cost lines cover >= 90% of the ledger's output tokens.
- Prices (checked 2026-10-08, platform.claude.com pricing): Haiku 5.5 $0.10/$0.50 (x5 above 100k-token
  prompts), Sonnet 5.5 $2/$10 (cache hit $0.10), Opus 5.5 $4/$20 (cache hit $0.20); no long-context tier
  for Sonnet/Opus 5.5. Claude Code's own cost estimate lags new models: don't use it.
