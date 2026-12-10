# qb, the CLI

## qb, the CLI (src/cliauth.ts, cli/qb.mjs)

One Node file, no deps, served at `/cli/qb.mjs`, installed by `/cli/install.sh`
into `~/.local/bin/qb`; `/cli` explains it and `/llms.txt` lists every command
for agents. Works against any instance (`--host`, `QB_HOST`).
- Sign-in is a device flow: `POST /api/cli/start` → code; the person approves at
  `/cli/login?code=…` (signed in; SameSite=Lax cookie, so no cross-site POST);
  the CLI polls `POST /api/cli/token` (428 pending, 410 expired) and gets
  `qb_…`. Requests send `authorization: Bearer qb_…`; `who()` maps it to the user
  (a bad bearer is a 401, never anonymous). The Registry stores SHA-256 hashes
  only (`cd:`, `cu:`, `ct:` keys). Settings → Command line lists and revokes.
- API it uses: `/api/projects`, `/api/build`, `/api/import`, `/api/p/<o>/<n>`
  (+ `fork`, `router`, `agents`, `merge`, `files`, `search`, `git-token`),
  `/api/agents/<id>/{state,conversation,send}`.
- `qb clone` gets a 1-hour Artifacts token (write for the owner, read for
  others) and sets `credential.helper` to `qb git-credential <o/n>`, so later
  fetches/pushes mint a fresh one.
- Verified 2026-10-06: login approved from the phone page, whoami, tokens, info,
  open, files, search, clone + fetch, bad token refused, revoke.
