# Find My Artisan

A website and API for finding skilled tradespeople in Kenya. Clients book artisans and
answer their quotes; artisans manage bookings, availability and their portfolio.
Coursework (IAP labs, Team 1: Edgar, Ian, Cedric). This repository is **public**.
Graded work: plan, explain and review; don't write reflections or lab submissions.

## How it fits together

- `server/`: Express 5, CommonJS, MySQL through `mysql2` (`db.js`). `app.js` mounts every
  route; `index.js` only starts it. `schema.sql` holds the tables and 23 sample artisans.
- `react-app/`: React 19 and Vite. It builds to `react-app/dist` (gitignored).
- One server does both jobs: Express answers the API and sends the built site, on port 5001.
  An unknown GET gets `index.html`, except the prefixes listed in `API_PATHS` in `app.js`.
- Two groups of routes, with different sign-in and error shapes:
  - Partner API: `/artisans`, `/v1/artisans`, `/v2/artisans`, `/stats`. Needs `X-API-Key`.
    Errors are `{ code, message }`.
  - Website: `/profiles`, `/clients`, `/login`, `/bookings`, `/partner`, `/site-stats`.
    Uses the `fma_session` cookie, never an API key. Errors are `{ error }`.
- React calls the server only through `react-app/src/api/` (`request()` in `client.js`).
- Hosted on Render from `render.yaml`. GitHub Pages docs read `openapi.yaml` from `main`.

## Commands

Install in both folders: `npm install` in `server/`, then in `react-app/`. Node 22.12+.
Repeat it after pulling if you see `Cannot find module`.

| Run in | Command | What it does |
|---|---|---|
| `server/` | `npm run dev` | Server plus site rebuild on save: http://localhost:5001 |
| `server/` | `npm run build`, then `npm start` | Build once, then run without watching |
| `server/` | `npm test` | Jest, all suites in order. **Read the database warning below** |
| `server/` | `npm run partner:standin` | Fake Kanairo-Klean on port 5050 |
| `server/` | `npm run traffic` | Read-only traffic; needs `KEY`, optional `API` and `N` |
| `server/` | `npm run key:new` | Prints a random key |
| `react-app/` | `npm run lint` | ESLint. The server has no linter |
| root | `./demo.sh check` | Runs the demo against the **live** site; writes, then cleans up |

Before "done": `npm test`, lint and build. The site has no tests, so open changed pages.

## Database warning

`server/.env` in Edgar's main folder points at the **live hosted database** Render uses.
Tests add and delete rows, so run them against local MySQL, from `server/`:

    DB_HOST=127.0.0.1 DB_PORT=3306 DB_USER=root DB_PASSWORD= DB_SSL=false npm test

Set `DB_SSL=false`; unsetting it lets `.env` turn it back on. Don't stop a run halfway,
because cleanup happens at the end. `schema.sql` is applied by hand and is safe to rerun.

## The API ring: Kanairo-Klean (Team 13) → us → Meditrac (Team 2)

- **We use Kanairo** for material prices, collection yards and scrap drop-offs. Only our
  server calls them (`kanairo.js`), so their token never reaches the browser.
  `kanairoVersions.js` is the one place that knows their v1 and v2 list shapes.
- **Meditrac relies on** `GET /artisans`, `GET /artisans/{id}` (`busy`, `phone`,
  `verified`) and creating, editing and deleting its own reviews. Don't rename or remove
  fields, or change status codes: put breaking changes in a new version and send notice.
- v2 has one difference: a review needs a finished job, or it answers `403 no_job`.
  v1 also answers at the old `/artisans`. Its sunset date (24 Nov 2026) has passed, but it
  stays on until `/stats` shows no Meditrac calls to it.
- A contract change means updating `openapi.yaml`, `openapi-meditrac.yaml` (currently
  behind) and `CONTRACT_DEVIATIONS.md`.

## Gotchas

- `PARTNER_VERSION` falls back to `v1` in code and isn't in `render.yaml`; set it on Render.
- When Kanairo is offline, ngrok sends a 404 HTML page, which is not retried. Materials then
  show the saved list, but quotes need live prices. Never retry the drop-off POST.
- Rate limits, `/stats` and login limits live in memory and reset on every restart.
- Without `SESSION_SECRET`, each restart signs everyone out. `.env` is read only at start.
- The free Render server sleeps after 15 minutes; the first call can take a minute.
- `main` was rewritten in Nov 2026. Old branches look 90+ commits ahead; compare content.

## Notes to read when needed

`README.md` (API use), `TEAM-SETUP.md` (setup; its localStorage and password notes are old),
`VERSIONING_NOTES.md`, `DEPRECATION_NOTICE.md`, `RESILIENCE_NOTES.md`, `INTEGRATION_LOG.md`,
`SECURITY_AUDIT.md`, `MONITORING_NOTES.md`, `CHANGES_FOR_MEDITRAC.md`, `DEMO_RUN_SHEET.md`.
