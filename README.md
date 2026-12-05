# Track8

A mobile-first web app for tracking an 8-hour work day: clock in, log meetings, breaks and lunch, and see how much of the day's target you have actually worked. Break and lunch reminders are built to reach you even when the phone's screen is off.

It installs to the home screen as a progressive web app, works offline, and can optionally sync across devices through a small Node server and Postgres.

A live instance runs on Render's free tier at https://track8-drra.onrender.com. After a quiet spell the first request can take several seconds while the service wakes up.

## Screenshots

<p align="center">
  <img src="docs/screenshots/timer.png" width="300" alt="Timer view: progress ring, live status, meeting/break/lunch/pause/end buttons">
  &nbsp;&nbsp;
  <img src="docs/screenshots/week.png" width="300" alt="Week view: stacked bars per day with the goal line, logged vs expected, running balance">
</p>

<p align="center"><sub>Timer and Week. There is also a month calendar, a per-day breakdown with the full timeline, and a settings screen whose collapsed headers quote their own values.</sub></p>

## Features

- **Timer** with a progress ring against your daily target (8 hours by default), and buttons for meeting, short break, lunch, pause and end day. Meetings count towards the target; breaks, lunch and paused time do not.
- **When you can go home**: a live projected finish time and the time left, worked out from what has actually happened, not from your start time plus eight hours. If you banked extra hours earlier in the week (15 minutes or more), it also tells you when you could leave.
- **Break and lunch reminders**: by default after 15 minutes of break and 30 of lunch, then every 5 minutes. With the server running they are sent as Web Push, so nothing has to stay alive on the phone. Without it the app falls back to a pinned notification, live nudges while the page survives in the background, and a catch-up message when you reopen it.
- **Breaks from the notification**: on Android the pinned notification can start a break and end a break or lunch without opening the app. The tap is filed into your day with the time it happened.
- **Other nudges**, all adjustable or switchable off in Settings: sitting at the desk too long (2 hours by default), paused too long (20 minutes), a meeting running long (1 hour), and a nudge when you reach the day's target.
- **Forgotten shifts**: a day left running stops counting at 10 pm and is flagged until you correct it or confirm it.
- **Corrections**: fix any day, including today, with start and finish times and minutes of meetings, breaks, lunch and pauses. Desk work is worked out from those.
- **Week view** with stacked bars against a goal line, logged vs expected hours and a running balance, and a colour-coded **month calendar**.
- **Several profiles** on one device, each with its own history.
- **Export** to Excel (`.xlsx` with Daily log, Timeline and Monthly summary sheets) and **backup / restore** as JSON.
- **Optional accounts**: sign in with an email and a 6-digit code, no password. Days, profiles and settings then sync between devices. Each account only ever sees its own rows, enforced by query scoping and by Postgres row-level security.
- **Offline first**: every tap is saved on the device straight away and sync runs in the background. The client makes no requests to other sites.
- **Light and dark themes**, or follow the phone. A first-run setup asks for your hours and reminder times, and a short walkthrough can be replayed from Settings.

The full user guide (installing on Android and iPhone, how the reminder layers work, how the finish time is worked out, correcting a day, exports, sync and where your data lives) is in [docs/guide.md](docs/guide.md).

## Stack

- **Client**: plain HTML, CSS and JavaScript (ES5 style). No framework, no bundler, no build step and no runtime dependencies. A service worker handles offline caching, notifications, push, and break/lunch taps from the notification. The `.xlsx` export is written by a small in-house writer (`js/xlsx.js`).
- **Server** (optional): Node.js 18+ with Express, `pg`, `web-push`, `cookie-parser` and `dotenv`. It serves the app and the API from the same origin.
- **Database**: PostgreSQL. The schema is created when the server starts (`create table if not exists` in `server/db.js`); there is no separate migration tool. The setup notes assume Neon.
- **Email**: the Brevo HTTP API, used only to send sign-in codes.
- **Hosting**: a Render blueprint is included (`render.yaml`, Node 20, free plan).

## Running it locally

There are two ways, depending on what you need.

**Tracker only** (offline support and on-device reminders; no accounts, sync or server push):

```
python -m http.server 8123
```

Then open http://127.0.0.1:8123/. The app has to be served over http(s); `127.0.0.1` counts as a secure origin, so this is enough. Opened straight from disk (`file://`), the service worker and notifications are disabled.

**Everything, including sync and sign-in** (needs Node.js 18 or newer):

```
cd server
npm install
cp .env.example .env
npm start
```

The app is then at http://localhost:3000. Every variable in `.env` is optional for local work. With none set, the server still serves the app and switches off the parts that need them. `GET /healthz` shows what is on, for example `{"ok":true,"push":false,"pending":0,"sync":false,"mail":false}`.

| Variable | What it is for | If left empty |
|---|---|---|
| `DATABASE_URL` | Postgres connection string for accounts, sessions and synced days | Sign-in and sync are off; the app runs local-only |
| `BREVO_API_KEY` | Sending sign-in codes by email | Together with `MAIL_FROM_EMAIL`: if either is empty, the code is printed in the server console instead |
| `MAIL_FROM_EMAIL` | Sender address, verified in Brevo | As above |
| `MAIL_FROM_NAME` | Sender name | `Track8` |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Web Push key pair. Generate once with `npm run keys` | Server-sent reminders are off; on-device reminders still work |
| `VAPID_SUBJECT` | `mailto:` contact address for push services | `mailto:track8@example.com` |
| `PUSH_QUIPS` | Set to `1` to start server-sent reminders with a light-hearted Tanglish line | Plain English reminders |
| `NVIDIA_NIM_API_KEY` | Lets the server fetch fresh reminder lines from NVIDIA's API every 6 hours, mixed into the built-in set (they are only used when `PUSH_QUIPS=1`) | Only the built-in lines |
| `NVIDIA_NIM_MODEL`, `NVIDIA_NIM_URL` | Which model and endpoint that uses | `meta/llama-3.1-8b-instruct` on NVIDIA's chat completions endpoint |
| `PORT` | HTTP port | `3000` |
| `DATA_FILE` | Where pending reminders are saved between restarts | `server/data/reminders.json` |

`.env` is gitignored. Never commit real values: the VAPID private key alone lets anyone send notifications to every phone that has installed the app.

There is no automated test suite.

## Deploying

The client is plain HTML, CSS and JavaScript, so it can be deployed two ways.

### Static host, no server

Copy the folder to GitHub Pages or any static host. You get the tracker, offline support and the on-device reminder layers. No accounts, no sync, no server-sent reminders; the app detects their absence and quietly runs local-only.

**HTTPS is required.** Service workers and notifications are disabled on plain HTTP and on `file://`, and without HTTPS Android offers a bookmark shortcut rather than a real install.

### With the server

`server/` is a small Express app that serves the site *and* runs sync and push. Same origin on purpose: a push subscription belongs to the origin that registered the service worker. `render.yaml` describes the deployment.

1. **Neon**: create a Postgres project and copy the *pooled* connection string.
2. **Brevo**: verify a sender address and create an API key. The HTTP API, not SMTP: Render blocks ports 25, 465 and 587.
3. Run `cd server && npm install && npm run keys` once, for the VAPID key pair.
4. Set `DATABASE_URL`, `BREVO_API_KEY`, `MAIL_FROM_EMAIL`, `MAIL_FROM_NAME`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` and `VAPID_SUBJECT` in Render's Environment tab, plus the optional `PUSH_QUIPS` and `NVIDIA_NIM_*` ones if you want them. `render.yaml` only declares the three VAPID ones, so add the others by hand.
5. **Point a cron at `/healthz` every 10 minutes.** Free-tier Render idles after about 15 minutes, and an idle server cannot send a reminder on time.

`/healthz` reports which parts are live, for example `{"sync":true,"mail":true,"push":true}`. See [server/README.md](server/README.md) for every failure mode and what the app does in each.

<details>
<summary><b>After you publish an update</b></summary>

<br>

The app may need one extra refresh to pick it up. On Android, an installed Track8 that is only backgrounded can keep running the **old service worker**, so a notification may still show yesterday's buttons after the app itself has refreshed. Swipe Track8 fully out of recents, reopen it, and start and end one break to redraw the pinned card.

Android's **Clear cache** is safe if it is still stuck. **Clear data / Clear storage** is not — that erases your hours. Take a backup first.

</details>

## Project structure

```
index.html               markup, modals, sign-in screen
styles.css               design system, mobile-first, safe-area aware
manifest.webmanifest     home-screen install metadata
sw.js                    offline cache, notification delivery, push handler,
                         and break/lunch settled without opening the app
icons/                   generated app icons
render.yaml              deployment blueprint
docs/guide.md            the user guide
docs/screenshots/        the images above

js/timeline.js           event log → durations. Pure: no DOM, no storage
js/store.js              the persisted shape, validation, v1 → v2 migration
js/xlsx.js               .xlsx writer: store-only ZIP + CRC32 + SpreadsheetML
js/report.js             the three worksheets, built from the event logs
js/quips.js              picks the one-liner that leads a reminder
js/quips-english.js      reminder lines, English (the default)
js/quips-tanglish.js     reminder lines, Tanglish
js/handoff.js            the IndexedDB box the page and the worker share
js/shift-card.js         what the pinned notification says and offers
js/notify.js             the on-device reminder layers
js/push.js               subscribes this device to server-sent reminders
js/sync.js               account, sign-in, background delta sync
js/ui.js                 all DOM rendering — nothing else writes to the DOM
js/app.js                state machine, tick loop, event handlers

server/index.js          serves the app, routes the API
server/db.js             schema, pool, per-account transactions
server/auth.js           emailed codes, sessions, changing your address
server/sync.js           the one delta-exchange endpoint
server/reminders.js      pending reminders and the send scheduler
server/quips.js          reminder lines for server-sent pushes
server/mail.js           Brevo HTTP API
server/generate-vapid.js prints a new push key pair (npm run keys)
server/.env.example      every environment variable, with placeholder values
```

**Read [`js/timeline.js`](js/timeline.js) first** — everything else depends on it being right. [`server/db.js`](server/db.js) is second, because everything about keeping one person's hours away from another's is decided there.

Working on this with an AI assistant? [`CLAUDE.md`](CLAUDE.md) carries the invariants, the platform limits and the bugs that have already been paid for once.

## Contributing

The rules that are easy to break, in short:

- ❌ **Never accumulate a duration on a tick.** Subtract timestamps. Everything correct about this app follows from that one rule.
- ❌ **No build step in `js/`** — no npm, no TypeScript, no bundler, no runtime library. The folder must stay deployable to a plain static host. `server/` is exempt.
- ❌ **No external requests, ever.** No CDN fonts, no analytics, no icons from a URL.
- ❌ **Never `new Date('2026-08-13')`** — that parses as UTC and shifts the day west of Greenwich. Use `TL.dateFromKey()`.
- ✅ **Bump `VERSION` in `sw.js`** whenever `js/handoff.js` or `js/shift-card.js` changes — the worker pulls them in through version-stamped `importScripts`, and an edit without a bump leaves phones drawing notifications from the old copy.
- ✅ **Verify in a real browser.** There is no test runner; `window.T8Timeline`, `window.T8Store`, `window.T8Report` and `window.T8Sync` are exposed for exactly that.
