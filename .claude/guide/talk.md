# Talk and the ask box

## Ask box (2026-10-07, Jarvis mode phase 3)

`POST /api/p/<o>/<n>/ask {question, model}` → AgentBox `<slug>--ask` (role 'ask':
read-only token, no task at boot) runs `claude -p` in plan mode from its alarm
(startAsk → askQueue → #runAsks) on the owner's Claude (credentials from the box's
tmux env), `--model opus|sonnet|haiku`; `GET …/ask-result?id=` polls. Talk (qb2's
src/talk*.ts) routes explain/plan/why questions here. A forq deploy mid-answer kills
it (state stays running/failed): retry. Verified: eyal/todo, haiku, 9.5 s.

## Talk: speak or type to the app (src/talk*.ts, since 2026-10-06)

A talk button on every signed-in UI page (`/talk.js`, injected by
`withBaseline`) opens a sheet: speak or type a sentence and the app acts,
answers, or both.
- **Fast lane** `POST /api/talk/decide`: clef-flash, one call, picks from the
  page's own links/buttons/fields/headings (`talkScan`, src/talkscan.ts, ids in
  `data-talk`) and ~24 of the person's projects (word match + theirs + the one
  the page shows). Mode act | ask | both | none, action, target, risky. Acts at
  p ≥ 0.45, offers "Maybe … ? Go" between 0.2 and 0.45, never acts when
  risky ≥ 0.5 (offers to take you to the page). Hedged at 1.2/2.5 s.
  "Go home" is a word rule (vocabulary in code).
- **Chat lane** `POST /api/talk/chat`: glm-4.7-flash, thinking OFF (7 s → ~1 s),
  tools go/press/type_into/show (show = point at elements in turn); a tool call
  comes back without words, so a second round asks for them. Fact sheet about
  qodebase in the system prompt (it invented plans without it). After a "both"
  sentence the action is done first and the new page answers, tool-free.
- **Dictation** (Talk settings, per device): phone's own (Web Speech, live
  words + a dashed preview of the target while you talk) or Whisper on
  Cloudflare (`/api/talk/transcribe`, whisper-large-v3-turbo, WebM/Opus,
  stops on 1.3 s of silence). Language en/he/auto; spoken replies
  when-I-talked/always/never.
- **Change requests** (2026-10-07): action `change` (+ a `wants_change` yes/no
  that overrides "open the app" at ≥ 0.75, or ≥ 0.55 with change ≥ 0.15) →
  the named project (word match, todo/to-do, one-letter slips) or the page's
  → one-line confirm → `POST /api/p/<o>/<n>/router {text}` from the page (the
  API checks ownership) → its `/changes`. Not theirs: Fork offer, then send to
  the copy. Never sent without the tap.
- **"What's going on"**: action `status` → `POST /api/talk/status`, no model:
  `listFor` + `Project.info()` for their 20 newest own projects (no boxes):
  working, ready to merge (with review state), blocked, undelivered requests,
  changed today/this week, link chips to each project's Changes. Cap 200/day.
- **Spoken replies** (phase 1, 2026-10-07): `GET /api/talk/tts` = Aura-1
  (default, $0.015/1k chars) or Aura-2 ($0.03), MP3 streamed
  (`returnRawResponse`), cached per colo by voice+text, TalkLog `tts_chars`
  cap. Off by default; speaker toggle in the sheet header, voice/speaker/when
  in settings. Every tap unlocks audio; blocked play() falls back to the phone
  voice. Measured: ~$0.017 per minute of speech (Aura-1), $0.027 (Aura-2),
  first sound ~1.4 s.
- **Code questions** (phase 3 hook): action `code` + depth → qb1's ask box
  (`POST /api/p/<o>/<n>/ask {question, model}`, poll `ask-result?id=`):
  fact→haiku, explain→sonnet, plan/why→opus ("plan…/why…/how would we…" is a
  word rule). Owner only; others get the chat lane over the page. A deploy
  kills a running ask: one retry.
- **Conversation** (phase 2): Cloudflare's voice kit (`agents/voice`,
  `withVoice(Agent)`), DO `TalkVoice` per handle (migration v7), route
  `/agents/talk-voice/<handle>` (only your own), client bundle `/talk-voice.js`
  (`scripts/build-talk-voice.mjs` → `src/talkvoicejs.gen.ts`; rerun after
  upgrading `agents`). Flux (@cf/deepgram/flux, end of turn built in) + Aura;
  `onTurn` runs the shared cores (`decideCore`/`chatCore`/`statusCore` in
  src/talk.ts); page actions go to the page as custom messages (`talk-cmd`,
  `talk-chat`, `talk-status`, `talk-confirm`), a spoken yes/no answers the
  pending offer, code answers come back as `say`. Navigation waits for the
  reply, the call resumes on the next page (one tap if the browser blocks
  sound); opening the page you are on does not reload. Hangs up after 30 s of
  quiet. Caps: TalkLog `voice_sec` 60 min/day each. Costs per turn/minute go to
  the Ledger (`recordCost`, kind voice).
  **Flux does not go through the AI Gateway** (its websocket call ignores the
  gateway option; Aura and the brain do), and did not show in
  aiInferenceAdaptiveGroups the same hour: its guard is the minute cap + quiet
  hang-up. Measured turn: end of speech → reply done 3.6 s; connect 0.6-1.2 s.
- **Push-to-talk dictation = tmux-web's recipe** (default "live", 2026-10-07): live
  words from Nova-3 over the voice kit (TalkVoice `createTranscriber`: dictate
  connections get `WorkersAINova3STT` with keyterms = the person's project names;
  conversations keep Flux), plus the whole clip recorded on the phone from the tap
  (MediaRecorder, independent of the call, which starts ~0.8 s later), re-read by
  Whisper (`/api/talk/transcribe?names=1`, project names as `initial_prompt`, an
  echoed prompt is dropped); Whisper's text replaces the live words (6 s timeout →
  live words). Trace: `rec_start`, `srv_stt`, `dc_whisper {live, final}`. Verified:
  live "List projects." → final "List some of my projects.".
  Nova-3 goes to the AI binding directly: through the gateway the first live words
  came ~7 s late. The client re-sends `mode` before every call (the agent forgets it
  when it sleeps). Settings: **How the mic works** (`mic`: send = tap, speak, tap
  Send, default, like tmux-web | pause | hold | conv), Whisper check on/off,
  **Microphone** ready while Talk is open (`keepmic`: the stream opens with the
  sheet when the mic is already allowed, so the recording starts at 0 ms) or only
  while speaking. Live words grow in the input (textarea, up to 35dvh, then scrolls).
- **Dictation path (since 2026-10-13 evening, tmux-web's way):** ONE MediaRecorder from the tap (WebM/Opus, 250 ms)
  feeds both the Whisper clip and our own WebSocket `/api/talk/stt-live` (Talk Worker → Workers AI nova-3 over the
  binding with `{websocket:true}`, no gateway, keyterms ≤ 40, binary frames normalised to bytes); chunks recorded before
  the socket opens are queued and flushed in order; no server turns. At the stop Whisper always reads the whole clip
  (a turn without it is traced `whisper_missing`). The agents voice kit (TalkVoice) is now only for conversation mode.
  Answering model (settings, per device): Claude Haiku 5.5 default for everyone (unified billing through the account's
  authenticated `default` gateway; $1/person/day, $5/day for all non-owner use, then Gemini, then GLM), Sonnet 5.5,
  Gemini 3.1 Flash-Lite (`GEMINI_API_KEY` secret, through qodebase-talk), DeepSeek V4 Flash, GLM-4.7-flash. Prompt,
  tools, model list: src/talkchat.ts; bench: `node scripts/talk-chat-bench.mjs --models haiku,gemini,…`.
- **Dictation from the bar (2026-10-13, Eyal):** tap the mic → 'Starting the mic…' until the recording is really on,
  then red 'listening' + a buzz; live words grow in the bar; tap again → the words stay (Whisper-checked; up to 15 s,
  replaced only if not edited) → Send. Never sent by silence unless 'sends when I stop talking' is chosen. The mic stays
  warm after use like tmux-web (5 min idle; released when the page is hidden): cold, it opened 0.8 s after the tap and
  the first words were lost. Keyterms ≤ 40 (65 made Workers AI refuse the nova-3 socket). Workers AI nova-3 has no
  Hebrew: Hebrew live words come from the phone's recogniser. Bench: `node scripts/talk-stt-bench.mjs` (Eyal's tmux-web
  dictations; EN whisper 7% / nova-3 10% WER vs tmux-web's final). Examples in the bar are hints, never sent.
- **Keep my recordings** (owner only; on by default for the owner since 2026-10-13, 14 days): Talk setting →
  each dictation clip goes to R2 `qodebase-talk-clips` (talk Worker binding
  `CLIPS`, lifecycle rule deletes after 7 days) with the live and final words;
  `/api/talk/clip` (POST save, `?key=` play, `?day=` list) answers 403 to anyone
  but the owner. `node scripts/talk-trace.mjs --clips` / `--clip <key> -o f.webm`.
- **Talk is its own Worker, `qodebase-talk`** (since 2026-10-07, Eyal's call):
  src/talkworker.ts + talk/wrangler.jsonc (no route; own TalkLog/TalkVoice;
  forq's Registry/Project/Ledger by script_name). forq hands /talk.js,
  /talk-voice.js, /api/talk/*, /agents/talk-voice/* to it over the `TALK`
  service binding with `x-talk-who` (signed-in person; stripped from incoming
  requests) and `x-talk-site` (forq's version). Self-host has no binding and
  runs Talk in-process (talkRoute). **Deploy Talk changes with**
  `CLOUDFLARE_API_TOKEN=$(cat <forq api-token file>) npx wrangler deploy -c talk/wrangler.jsonc --tag $(git rev-parse --short HEAD)`
  (from a clean worktree): it never touches forq or its boxes, so no batching.
  Changes to the hand-off in index.ts still need a forq deploy. The owner's
  label reads `<forq sha> HH:MM talk <talk sha>`.
- Owner experience trace: `node scripts/talk-trace.mjs --min 30` (page views,
  taps, Talk steps, spoken replies, conversation events, errors; Eyal only).
- Eval: `node --experimental-strip-types scripts/talk-eval.mjs` (real page
  snapshots in scripts/talk-fixtures, real model through the gateway): 48/48,
  median ~0.6–1 s. Refresh fixtures when pages change.
- Cost: AI Gateway `qodebase-talk` (forq account, 120/min) + TalkLog DO daily
  caps (per person decide 600 / chat 150 / stt 300; total 5000/1500/3000);
  signed-in only. NOT under remote-manage's AI breaker (personal account only);
  cloudcost gap `qodebase-talk`. Self-host copies have the binding but no gateway.
- **Voice bar** (2026-10-13, manager's brief "everything by voice"): replaces the floating button on every
  signed-in page. A mini-player above the page's own bottom bars (placeBar probes under it): mic | what you are
  saying (3 lines) or the last answer | open the conversation; the sheet folds back into it; offers (Send? Stop
  this run?) show in it with chips. `slim` (no mic) above a project's composer (its mic stays, WhatsApp-style;
  composer dictation that sounds like a site command is offered in the bar); `data-talk-bar="mic"` on <body> =
  mic only (the deck), `"off"`, `?clean`, `?rec=1` = none. Signed out on `/`: a sign-in bar. Its height is kept
  free (a spacer on scrolling pages, padding on an app-like page's scroller).
- **Voice coverage:** the scan reads `#/` routes, summary, role=tab/switch/button, aria-labelledby, sliders and
  selects (label + value + choices), hidden panels a visible button controls, card names on duplicate labels
  (`data-talk-ctx`). Pages add actions an element cannot express with
  `window.__talkActions = [{id, text, run(sentence)}]` (runs.js moments, the deck's slides). Re-renders: elements
  are re-found by their words. **Gate** (`gate()` in talkdecide.ts, mirrored in the client): delete / sign out /
  revoke never by voice; stop / pause / resume / merge / build / start / watch after a yes (said or tapped; the
  page's own second "Stop this run" is pressed after a yes). Eval fixtures for runs, run_detail, home_build,
  settings, work, asks, deck.
- **What's going on** also names builds running/finished (Landing binding on the talk Worker), questions agents
  asked you (X5 ask-person), live fleet runs (needs `FLEET_KEY` as a secret on qodebase-talk).
- **Quick replies (latency, 2026-10-13, setting `fast`, on by default; off = the old path):** stop -> first sound was
  ~18 s on Eyal's 'What's going on?' (pause 1.5, Whisper 5.9, decide 1.5, status 2.9, summary 1.7, TTS 4.2). Now: a
  conversation turn ends on nova-3's endpointing (`end` = speech_final, forwarded by stt-live) + 0.2 s, 1.5 s quiet is
  the maximum; the turn acts on the live words at once and Whisper double-checks in the background (`whisperCheck`:
  word diff after normalising case, plurals, doubled words; any difference is traced `dc_whisper_check` and offered
  as "Did you say …?"); fixed phrases need no model (`quickCmd`/STATUS_RX, mirrored in the page); a decide is guessed
  on the live words while they talk (`guess`, at most 3 per turn, used only when its words are the final words);
  "what's going on" is kept warm (POST /api/talk/status {warm:1}, cap `status_warm`, every 30 s while Talk is in use
  and the page shows) and speaks its own short line (`spoken`), no summary model; replies are spoken sentence by
  sentence (first TTS at once, next prefetched as a blob); "One moment." when a slow lane starts (chat, code);
  the next turn's live socket opens while the answer plays. Aura goes straight to Workers AI, NOT through the gateway
  (the gateway buffered the whole clip: first byte 2-3 s; direct 0.3 s), and the first sentence streams into a
  MediaSource from our own fetch (the audio element's own request got an intermittent 500 on 'Hi.'). A turn ends
  early only when the words sound finished (`soundsDone`: '…update for' is a breath); a turn the live words did not
  make sense of waits ≤ 4 s for Whisper's words. Live-word sockets count against the day (`stt`, 1000/person) on
  their first audio, so unused prewarmed ones cost nothing. Result (2026-10-13, 31 recordings): speech end -> first
  sound p50 16.8 -> 3.8 s, p90 20.2 -> 5.2 s; in-page last word -> first sound p50 2.0 s.
  Every spoken turn writes a `latency` trace row (end,
  final, decide, data, ack, audio, total in ms from the stop); /admin/talk -> "Latency of spoken turns" = p50/p90.
  Bench: `<talk latency bench> <label>` (fixtures.json: Eyal's kept clips + Aura
  voices at 0.9/1.0/1.15 speed, fed as the mic in conversation mode on / at 390 px, real Chrome for MP3, every write
  intercepted; results.jsonl).
- **Conversations** (qb5, 2026-10-14, hidden: per device, `?conv=1` turns it on, `?conv=0` off; settings row only when
  on): several Talk threads, each with its log + chat memory, project chips (context), an automatic title and a status
  dot. Page side src/talkconv.ts (concatenated into TALK_JS; every hook in talkclient.ts is a no-op when off, and the
  harness proves the off DOM is HEAD's with no extra request), server src/talkthreads.ts: `GET|POST /api/talk/conv`,
  `/conv/delete`, `/conv/wipe`, `/conv/title` (glm-4.7-flash, budget 'chat'). Stored in the TalkLog instance
  `conv:<handle>` (never traces or counts; 30 days after the last write, swept on writes, 200 max) only for the owner
  and people with "Help improve Talk" on; everyone else's stay in localStorage. Chips: names said in a sentence
  (own + clearly a name -> on; short/near/public -> faded), and change/code commands' project; chat lane gets
  `context` (slugs, re-checked: own or public) -> chatSystem's context block + tool `send_change`, which only ever
  reaches changeRequest()'s confirm. Tests `src/talkthreads.test.mjs`; harness + shots `claude5/conv/`.
- **Page tools for Jarvis hands** (contract:
  `<jarvis webmcp contract>`): signed-in pages
  publish `window.__webmcp` {version 1, app qodebase, tools, call} and register
  the same tools with WebMCP (`document.modelContext`, else
  `navigator.modelContext`). Tools: `talk({sentence})` (submits to the sheet,
  resolves with Talk's answer / what it did, before any navigation),
  `open_project({name, part})` (fuzzy over `/api/projects`, spoken names),
  `go({page})`. Nothing destructive. One row per call: console + `/api/talk/log`
  (Workers Logs, `event: webmcp`). `/talk.js` revalidates on every load (ETag,
  `no-cache`), but a tab opened before a deploy keeps the old tools until it reloads.
