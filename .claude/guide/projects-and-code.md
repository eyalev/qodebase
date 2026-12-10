# Private projects, import, code browser, run host, mirrors

## Private projects (2026-10-06)

`private` on ProjectInfo and the Registry Entry (Project.setPrivate; forks of a
private project stay private). Owner (and admin) only, everywhere:
- one gate in index.ts for `/p/<o>/<n>/*` and `/api/p/<o>/<n>/*` (others get 404,
  same as a missing project); every list on a page goes through `listFor()`
  (registry.ts `canSee`); Explore (world.ts) never lists private projects.
- live apps: run.ts refuses a private project's hosts (main and `ag-` forks)
  without a signed 12 h pass (`mintRunPass`, HMAC of slug + expiry). The pass
  arrives once as `?__qb=` and becomes a `SameSite=None; Partitioned` cookie on
  that host (so the project page's preview iframe works too). `withRunPasses()`
  adds passes to every app link in the project's pages and agents-html JSON,
  only for viewers who may see it. Visibility is memoised per isolate for 60 s.
- Not covered: a private **Worker** project's deployed app (its own custom
  domain) is still public.
- Set it: Public/Private on Build, More → Make private/public (also in the phone
  More sheet), `POST /api/p/<o>/<n>/visibility`, `qb visibility`, `--private`
  on `qb new`/`qb import`.
- Verified 2026-10-06 on a private import: anonymous 404 on page, code, app view,
  API, files, the app host; absent from /api/projects and Explore; the owner's
  app view loads in the iframe with the pass; toggled both ways.

## Import from GitHub

- `/import` page; `/api/github/search?q=` (search or exact `owner/repo`/URL);
  `POST /api/import {repo, as?}` (`as` = admin importing for another handle,
  e.g. `forq` for the showcase). Unauthenticated GitHub API, cached per colo
  (repo 10 min, search 1 h): fine for one person, needs a token when public.
- Imports are shallow (`depth: 1`) and keep GitHub's default branch name, so
  never assume `main`: the run host and overview read `HEAD`, agents push
  `HEAD`, `qb-agent merge` reads `origin/HEAD`.
- The previewed page (`entry`) is detected once from main's tree and can be
  overridden: `POST /api/p/<o>/<n>/entry {"entry":"demo.html"}`.

## Code browser (src/code.ts, src/codeui.ts)

- Reads go through Artifacts `readTree`/`readBlob` and are memoised per colo
  by git object hash (immutable, 1 day), so main and its forks share every
  unchanged folder and file; only "HEAD of repo X" is short-lived (15 s).
- `diffTrees` skips equal subtree hashes, so a diff costs what changed.
- An agent's Changes compare its fork with `agent.base` (main at fork time,
  recorded by `addAgent`), never main's current HEAD — after merges that would
  show other agents' work as removals.
- Content search: `Project.searchCode()` keeps an FTS5 `trigram` table
  (`code_fts`, substring = grep-like, needs ≥ 3 characters) per version (root
  tree hash), built on first search, four newest kept (`code_idx`). Writes
  count as DO rows written; a version is indexed once.
- Reading code is open to anyone who can see the project; the ownership
  check in the project API comes after the read verbs.

## Run host details

- Since 2026-10-02 each repo has its own origin (see "Running it"), so apps
  never share storage, cookies or IndexedDB. The storage shim (`storageShim()`
  in `src/run.ts`, keys prefixed `<repo>::`) is only injected on the old shared
  path form, which is still served for names too long for one DNS label.
- Worker apps' hosts are taken out of the `*.ttyview.dev/*` route by no-Worker
  routes (`<host>/*`, `*.<host>/*`, added after each live deploy by
  `excludeFromRunRoute`); route Workers run before custom domains.
- Files are cached per colo per commit for a day. **Bump `SERVE_V`** whenever
  what is served for the same commit changes (the shim did), or old bytes keep
  being served.

## Mirrors (qodebase's own code on qodebase, 2026-10-14)

https://qodebase.app/p/eyal/qodebase is a read-only mirror of github.com/eyalev/qodebase with its whole history.
- Admin `POST /api/p/<o>/<n>/mirror {github, branch}` marks a project a mirror (kind static, app off: never deployed,
  though the repo has a wrangler config) and syncs it; the answer carries the webhook URL and secret.
- Sync: BuildBox `mirror` fetches the GitHub branch (full history) and force-pushes it to the project's repo (~30 s).
- On each GitHub push: webhook `POST /api/hooks/mirror/<o>/<n>` (GitHub hook id 698091321 on eyalev/qodebase, push
  events), checked with X-Hub-Signature-256 against a secret derived per project from ADMIN_SECRET (nothing stored).
  Workers Logs: module `mirror`, events synced / sync_error / hook_refused. Info shows `mirror.{syncedAt, head, ms}`.
