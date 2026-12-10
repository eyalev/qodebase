# Baseline: public pages, feedback, analytics, mail, alerts

## Baseline

forq is public to read since 2026-10-02 (sign-in by emailed code, BYO API key),
and its repo is public (Apache-2.0). Done, in `src/baseline.ts` unless noted:
- `/about`, `/privacy` (contact hello@kapps.dev; privacy text says what
  kstats and the feedback form keep: change it with the code).
- **Feedback:** `/feedback?from=<path>`, server-rendered, honeypot, posts to
  remote-manage's central inbox (`FEEDBACK_KEY`, project `forq`); not stored →
  the visitor keeps their text and a push carries the message. Links in the
  UI tab's footers / More menu.
- **Analytics:** kstats site `forq` (origin https://projectsbase.dev), tag
  injected into every HTML page by `withBaseline` (HTMLRewriter on the way
  out), same-origin `/e` forwarder (`KSTATS_KEY`). Mark a browser as ours:
  open `/e?self=1` once per host (projectsbase.dev and each `X.projectsbase.dev`
  variant: localStorage is per origin).
- **Share cards:** og-cards theme `forq` (key `OG_KEY`, laptop copy
  `<og-key file>`), signed per page by `withBaseline`.
- **`/health.json`** `{sha, version, built, checks:[builds]}` (sha = the deploy
  `--tag`: always deploy with `--tag "$(git rev-parse --short HEAD)"`).
- **Alerts** (`src/alert.ts`, Pushover `PUSHOVER_TOKEN`/`PUSHOVER_USER`): a live
  app deploy that failed, a new sign-up, feedback that could not be stored.
  (notify-hub was the default, but its admin has no Access app yet, so no app
  token could be made.)
- **390 px check:** `node scripts/check-mobile.mjs` (proven to fail with `--break`).
- `/version.json`, robots.txt, crawler gate, admin behind the admin secret on
  workers.dev, observability on (forq and the variants).

**While paused (since 2026-11-21):** the `front/` Worker (`qodebase-front`, personal account)
serves the baseline itself: `/health.json` and `/version.json` (sha = deploy `--tag`, no
checks beyond "paused"), `/about`, `/privacy` (static pages, no cookies/analytics; contact
hello@kapps.dev), robots.txt (Allow + Sitemap) + `/sitemap.xml`, og:image `front/public/og.png`.
Deploy: `cd front && CLOUDFLARE_API_TOKEN=$(cat ~/.config/cloudflare/deploy-token)
CLOUDFLARE_ACCOUNT_ID=<personal account id> npx wrangler deploy --tag "$(git rev-parse --short HEAD)"`.
It is a separate Worker, so deploying it touches no forq containers. Feedback stays a skip.
**Mail (2026-11-25):** the published address is **hello@qodebase.app** (front pages, and forq's dormant
src/baseline.ts + src/ui.ts). Email Routing on the qodebase.app zone (personal account), rule `hello`
(literal to hello@qodebase.app -> Worker `qodebase-front`); the catch-all stays drop/disabled.
Handler `front/email.js` (copied from qonttent: forward to eyalev@gmail.com first, header triage, a
notify-hub push topic `email` level `decide` via `front/alert.js`, app `forq`, secret NOTIFY_TOKEN;
ratelimit EMAIL_PUSH_LIMIT namespace 2611). Log: JSONL `module: 'email-in'` in the qodebase-front
Workers Logs. SPF includes _spf.google.com; `_dmarc` TXT `v=DMARC1; p=none`.

Not yet, and why:
- `noindex` stays on every page and verified bots get only the front page:
  pre-launch. At launch, remove `noindex` and revisit the gate (the baseline
  now says welcome verified bots and make them cheap; forq's project/code
  pages read Artifacts per view, so measure first).
- Deploy by push (Workers Builds): forq deploys from the laptop with the
  forq-account token, because a forq deploy kills running agent containers and
  is timed by hand (see "Durable delivery"). Revisit when boxes survive deploys.
- The run host (ttyview.dev) serves only static demo apps, refuses verified
  bots and sends `noindex`; it has no baseline pages of its own.
