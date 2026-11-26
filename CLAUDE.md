# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

openGym is a self-hosted gym & body-weight tracker PWA. Two containers (`api` + `web`) plus a
`./data` folder the user owns — no third-party account, no telemetry. Passkey (WebAuthn) login,
installable as a home-screen app, optional Capacitor shells for standalone Android/iOS builds.
License: AGPL-3.0-or-later.

## Project layout

```
frontend/  React 19 + Vite app (src/views, src/components, src/store, src/lib). Builds to static files.
           android/ + ios/ are the Capacitor shells for the standalone mobile app (docs/MOBILE.md).
           android/wear/ is the Wear OS watch app (native Java, follows the phone's running workout).
api/       backend — server.js (Node, no framework), deps: @simplewebauthn/server, web-push.
           coach/ is the optional AI coach; openapi.yaml documents every route.
web/       multi-stage Dockerfile (builds frontend → nginx) + nginx.conf.template (serves app, proxies /api).
mcp/       optional MCP server — read-only stdio bridge exposing a user's workouts/1RM/muscle
           balance to LLM clients (Claude Desktop, Cursor…). Not part of the Docker build; only
           runs when an LLM client spawns it.
media/     exercise img/gif, gitignored, fetched at runtime by the `media` compose service.
website/   static project site (plain HTML/CSS/JS), deployed separately.
kubernetes/ example manifests (docs/SELF_HOSTING_KUBERNETES.md).
docs/      guides indexed in docs/README.md (FAQ, SELF_HOSTING*, MOBILE, AI_COACH, DATA_IMPORTS, API);
           docs/dev/ holds feature design notes (SET_TYPES: drop sets/rest-pause, LIST_VIEW, COMBINE_ROUTINES).
```

## Commands

```bash
# Local stack (api + web + media, prebuilt or built from source)
cp .env.example .env
docker compose up -d --build

# Frontend dev server (hot reload), proxies /api to :3000
cd frontend && npm install && npm run dev

# Frontend tests (training logic: progression, 1RM, session read-back)
cd frontend && npm test            # vitest run
cd frontend && npm run test:watch
npx vitest run src/lib/progression.test.js   # single file
npx vitest run -t "some test name"           # single test by name

# API and MCP server tests
cd api && npm test
cd mcp && npm test

# Production build
cd frontend && npm run build
cd frontend && npm run build:mobile   # + cap sync, points media at the CDN dataset
```

There is no linter/formatter configured (no ESLint/Prettier config in the repo) and no
TypeScript — match the existing style by hand.

GitHub (`github.com/DuarteSantos8/openGym`) is the home of the project; `.github/workflows/mirror.yml`
pushes `main` and `v*` tags to the GitLab mirror. Pull requests are gated by
`.github/workflows/test.yml` on Node 22 — the same version as `web/Dockerfile` / `api/Dockerfile`
(`node:22-alpine`): the frontend, api and MCP suites, the locale checks, and building and booting
both api image targets. GitLab CI on the mirror (`.gitlab-ci.yml`) builds the release artifacts:
the signed Android APK, the multi-arch images and the SBOMs. Never push or merge on GitLab
directly; the mirror is fast-forward only.

## Verification

Checked 2026-11-26 on macOS. Run each line from the repo root; each `cd`s in a subshell. **Use Node 22**
(what CI and both Dockerfiles run). The default `node` here may be 26 (trap 1). If each command runs in
a fresh shell, prefix every line with `nvm use 22 >/dev/null && `, and check that `node -v` says `v22`.

```bash
(cd frontend && npm ci) && (cd api && npm ci --omit=optional) && (cd mcp && npm ci)   # install
(cd frontend && npm run build)                                      # build
(cd frontend && TZ=UTC npm test && node scripts/check-locales.mjs)  # frontend tests + locales
(cd mcp && TZ=UTC npm test 2>&1 | grep -E "Tests +[0-9]" && npm run check:node-loadable)  # MCP
(cd api && TZ=UTC npm test 2>&1 | grep -E "^\s+location: '.*/test/" | sed -E "s#.*/test/([^:]+):.*#\1#" | sort | uniq -c)  # api failures by file
(cd api && D=$(mktemp -d) && { DATA_DIR=$D PORT=3999 INVITE_ONLY=1 node server.js >$D/log 2>&1 & P=$!; } && sleep 2 && curl -sS localhost:3999/api/config; echo; curl -sS localhost:3999/api/health; echo; kill $P; cat $D/log)   # behaviour
```

A step passes only when its output says so. Exit codes are not enough: `| tail` returns tail's
exit code, and the api suite currently exits non-zero anyway. Expected output (counts as of 2026-11-26):

- install: each of the three prints `added N packages`. `npm audit` counts, `npm warn deprecated` and
  `install-scripts` warnings are normal.
- build: last line `✓ built in …`. The chunk-size and `[INEFFECTIVE_DYNAMIC_IMPORT]` warnings
  above it are normal.
- frontend: `Tests  5063 passed (5063)`, then `18 locales, 2258 keys each — in sync.` A Node
  `(Use node --trace-warnings ...)` line in the test output is normal.
- mcp: `Tests  95 passed (95)`, then `the whole MCP import graph loads under plain node.`
- api: exactly 12 failures (see trap 3), counted by file as `coach-limits` 2, `jobs` 4, `payload` 2,
  `payload-bounds` 2, `prompt-split` 1, `routes` 1. A plain `npm test` shows `# fail 12` in its closing
  summary. A 13th failure, or any other file in that list, is a real failure, unless it is another
  aged-out date fixture (trap 3): read the failure before calling it either way.
- behaviour: the api runs from a throwaway `DATA_DIR`. Pass means all three of these:
  - `/api/config` returns `"invite_only":true` (the `INVITE_ONLY` env contract; it is `false` without the var).
  - `/api/health` returns `{"ok":true,"users":0,"writable":true}`.
  - The log says `gym-api on :3999`.
  The port must be free (`lsof -iTCP:3999 -sTCP:LISTEN`). A trailing `Terminated` line, if any, is just
  the `kill`; the `mktemp` folder is left behind and is safe to delete. On a slow machine, raise the `sleep 2`.

No Docker is needed for any of this. This machine may already run a long-lived `docker compose`
stack (`opengym-api-1`, `opengym-web-1`) that is the owner's live instance. Never start, stop or
rebuild those containers to verify something. If a check really needs the full stack (nginx, passkeys,
media), say that the stack has to be started first and ask.

Known false passes and false failures ("trap N" above refers to these):

1. **Node ≥ 25 locally breaks the frontend suite**: 565 failures, mostly `Cannot read properties
   of undefined (reading 'clear')` on `localStorage`. Node's own web-storage global stands in for
   jsdom's. This is the environment, not the code. Switch to Node 22.
2. **Time zone.** In a non-UTC zone (e.g. Asia/Taipei), 3 frontend tests fail (`workout-at`,
   `demoSeed`, `sheets.workout-detail` .fit filename), and so do 4 mcp `get_week_plan` tests. Under
   `TZ=UTC` (as CI runs) they pass. It has not been checked whether these are TZ-fragile tests or
   real local-time bugs, so don't "fix" them by editing the test.
3. **api Coach tests are date bombs.** The fixtures in `api/test/helpers.mjs` are dated 2026-07, and
   `reviewWindow` in `api/coach/core/payload.js` cuts off at `new Date()` minus `MAX_WEEKS` (12). As the
   calendar moves, the fixtures fall out of the window. With `Date` pinned to 2026-07-25 those 12 pass.
   Treat the 12 as the baseline until the fixtures are made relative to today.
4. `node scripts/check-source-strings.mjs` (frontend) is report-only. It exits 0 even with findings.

## Architecture

### Frontend (`frontend/src`)

- **`store/useStore.js`** — single Zustand store holding the entire client-side app state (`S`),
  persisted to `localStorage` (`gym_state_v1`) and debounce-pushed to the server when signed in
  (`pushState`, see `lib/api.js`). On the Capacitor mobile build it's also mirrored to a file via
  `lib/mobile.js` (`nativeSave`), since WebView storage can be evicted. `store/useUI.js` holds
  ephemeral UI state (modals, active sheet, etc.) separately from persisted data.
- **`lib/`** — pure, framework-free helpers, each paired with a same-directory `*.test.js`. This
  is where the domain logic lives, most importantly:
  - `progression.js` — the progression-rule engine (linear, Greyskull LP, double progression,
    time-based). Rules implement a shared policy interface; adding a new one plugs in here.
  - `onerm.js` — estimated 1RM from logged sets.
  - `finish-workout.js` — reduces a completed session back into state (weights advance, PRs, etc).
  - `recovery.js` / `recovery-view.js` — fatigue/muscle-recovery model.
  - `workout-model.js`, `supersetFlow.js` — in-session workout state machine, incl. supersets.
  - `exercises.js` / `exercises-data.js` — the exercise library (1,324 built-ins + user-defined).
  - `api.js` — the only place that talks to the backend (`fetch` wrapper, session cookie flows).
  - CONTRIBUTING.md is explicit: **anything that decides what you lift next, or reads a logged
    session back, is a pure helper here with a unit test beside it** — not verifiable by
    clicking, and the progression engine has already had two bugs that only a test caught.
- **`views/`** — one file per screen (Home, Workout, Plan, Library, Stats, History, Settings,
  Admin, Login, RoutineEdit), routed by `react-router-dom` from `App.jsx`.
- **`components/`** — shared UI (charts, modals, timers); `instr/` holds per-language exercise
  instruction text; `locales/` is the i18n string catalogue (`lib/i18n.js` / `i18n-core.js`).
- Mobile: `@capacitor/*` wraps the same web build into native shells under `frontend/android` and
  `frontend/ios` (see `docs/MOBILE.md`); `mobile.js` in `lib/` gates native-only behavior (file
  persistence, local notifications, wake lock) behind a `MOBILE` flag.

### API (`api/server.js`)

Single file, no framework, plain `node:http`. Requests are dispatched through a `routes` object
keyed by `'METHOD /path'` (e.g. `routes['GET /api/health']`) matched against `req.method + ' ' +
url.pathname` — add a new endpoint by adding a key here. State is two flat JSON files under
`DATA_DIR` (`db.json`: users/credentials/subscriptions/invites; `state-<uid>.json`: per-user
workout data), written with a write-temp-then-rename atomic pattern (`atomicWrite`). Auth is
WebAuthn passkeys (`@simplewebauthn/server`) plus a signed session cookie (HMAC'd with a
`DATA_DIR/secret` generated on first boot) — no JWT/session-store dependency. Optional pieces
gated by env vars: `ADMIN_UIDS` (admin dashboard), `INVITE_ONLY` (signup needs a code),
`ALLOW_GUEST` (client-only guest mode never hits the server at all), plus a rotating
`data/audit.log` (JSONL) for sign-in/admin events. Web Push (`web-push`, VAPID keys
auto-generated into `data/vapid.json`) drives rest-timer-over and day-reminder notifications.

### MCP server (`mcp/src`)

Read-only stdio MCP bridge (`@modelcontextprotocol/sdk`) that lets an LLM client read a single
user's routines/workouts/body-weight/1RM/muscle-balance directly from the same `DATA_DIR` the API
writes to — no network call, no extra container. `state.js` loads/derives the data, `tools.js`
defines the exposed MCP tools (zod-validated schemas), `labels.js` maps internal keys to
human-readable labels, `index.js` wires it together. See `mcp/README.md` for the client-config
side (Claude Desktop / Cursor).

### Passkeys and self-hosting constraints

WebAuthn passkeys are bound to an exact hostname (`RP_ID`) and require HTTPS (localhost excepted)
— this shapes a lot of the API and Settings code (`RP_ID`/`ORIGIN` env vars, guest-mode fallback
when neither is available). Read `docs/SELF_HOSTING.md` before touching auth, session, or
notification code; it documents the exact env-var contract (`RP_ID`, `ORIGIN`, `PORT`,
`WEB_PORT`, `NGINX_PORT`, `BACKEND`, `SESSION_DAYS`, `ADMIN_UIDS`, `INVITE_ONLY`, `ALLOW_GUEST`,
`AUDIT_*`, `VAPID_SUBJECT`) that real deployments depend on.

### Docker / deploy

`docker-compose.yml` has three services: `media` (one-shot exercise-asset downloader, gitignored
output), `api`, `web` (multi-stage build of `frontend/` served by nginx, which also proxies
`/api` → `api` and serves the shared media volume — single origin, required for passkeys).
`web/nginx.conf.template` is rendered from env vars at container start (`NGINX_PORT`, `BACKEND`,
`PORT`), so host/port remapping works against prebuilt images without a rebuild.

## Guidelines from CONTRIBUTING.md worth knowing before changing code

- **Dependency-light is a hard constraint, not a preference.** Frontend: React + Router + Zustand
  and nothing else. `api/`: two dependencies total. New dependencies are a hard sell either side.
- Don't commit `media/` or `data/` (gitignored).
- Training-logic changes (progression, 1RM, session read-back) need a unit test in `src/lib`
  beside the code, not just manual clicking-through.
