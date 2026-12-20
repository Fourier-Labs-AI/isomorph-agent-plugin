# Hosting an app as it is

These rules govern an app marked `"kind": "as-is"` in `.isomorph/app.json`: it keeps its own code and language, and only sign-in, database (Postgres only; other SQL must be ported), file storage and keys change. Read this file first; then `security.md` for the scan, `data.md` before loading, reading or changing rows or files, `jobs.md` (Running a deployed job, Logs) for job runs and logs, `integrations.md` (Request, Who a call runs as, Sends, Shared company accounts, and each operation's input) for a company system, and `core.md` (Company services, Error codes, Keys, Limits, Not available today) for a direct service, a refusal, a key's value, a number or a missing feature. Nothing else applies: not the rest of `core.md`, `design.md`, `convert.md`, `server.md`, the SDK, the starter, `isomorph dev` or `isomorph actions call` (`AS_IS_NOT_SUPPORTED`).

## Inventory first

Before any edit, read the code and fill the Inventory in `docs/HOSTING.md`, one row per edge, counting workers, scripts, in-app timers, queues and outside services; n/a for any the app lacks. Name routes only where sign-in, routing or a webhook changes. Stop and tell the person when the main store is not a relational database (a document store, files on disk): this path does not carry it.

## What you never change

The app's logic, screens and wording stay as they are; change only its edges. A thing Isomorph cannot host goes under Open gaps and is said to the person; never rewrite a feature to fit.

## What Isomorph gives this app

- Same as an SDK app, by the calls and settings this file names: Company sign-in and the verified identity headers; Public pages; Outside (partner) sign-in; Keys and settings; Scheduled jobs, run a job now, logs; Company systems (integrations); AI; Builder's data import, view and change (not on a company domain); Webhooks on a hook URL; Email and file arrivals; Outside API with a platform key, MCP; Calls from other apps; Calls to other apps.
- The app's own way: Database (`DATABASE_URL`, the app's own tables and access rules); Files (the app's bucket with the normal S3 library); Webhooks on the app's own path (the app's own route under `public.paths`); Realtime (the app's own WebSocket or server-sent events); Telemetry events (the app's logs).
- Not available: Queued job runs (way round: the app's own table plus a scheduled job); Computer use, handoff, live view (way round: an SDK app does that part, called from this one).

## The edge checklist

1. Sign-in. Isomorph signs every person in first; read who they are from the request headers `X-Harbour-Verified-User-Email` and `X-Harbour-Verified-User-Groups`; of the verified headers trust only the user id, email, groups, tenant and app. That person is the user on every request: map the email to the app's own user rows, and turn off every other way in (login and reset routes, remember-me, a session's stored user, impersonation); unused password columns may stay. Keep CSRF protection and sessions' other uses. Who may see or change what stays the app's own code.
2. Database. Connect with the `DATABASE_URL` environment variable (Postgres, TLS required). Run the app's own migration command when the web program starts, under its migration lock or else a database lock; it skips what is applied, and each change stays backward compatible: the old version serves while the new one starts. From MySQL, port every MySQL-only statement, and check key columns: Postgres compares text exactly where MySQL ignored case. A poll or check overwrites its own row, never inserts one per run; a job deletes old log and event rows; index what polls and jobs filter on, or full-table reads keep the database expensive.
3. Files. Store them in the bucket named by `S3_BUCKET` (region `AWS_REGION`) with the normal S3 library and no access key: the app's role is allowed. Give the S3 client a connection timeout, a request timeout and a retry cap (`maxAttempts`): without them a call can hang and log nothing. The disk is scratch, lost on every restart.
4. Keys. Read every key from the environment by name (Keys and settings). Keep keys out of the folder: a root `.env` never ships, and no other credential file may.
5. Scheduled work. A timer inside the web program is lost on a restart and stops while it sleeps: make each one a job under `programs.jobs`. A job can be rerun by hand or stop partway: make its duplicate-sensitive writes and outside effects safe to repeat, in the app's own language (jobs.md, Repeat-safe effects). Schedules are cron in UTC and fire in production only: a preview's schedule is held off, so a job runs there only when started (jobs.md, Running a deployed job), unless the job names a `previewSchedule` (a UTC cron for the preview).

## Declare the programs

In `.isomorph/app.json`:

```json
"programs": {
  "web": { "command": "uvicorn main:app --host 0.0.0.0 --port $PORT", "memory": "1Gi", "cpu": "250m" },
  "jobs": [{ "name": "daily-report", "command": "python run.py", "schedule": "30 1 * * *", "timeoutMinutes": 60, "memory": "1Gi", "cpu": "250m", "scratchGb": 2 }]
}
```

The web program listens on `0.0.0.0:$PORT`; a request to it is cut off after 300 s with a 504. Limits: memory up to 12Gi, cpu up to 3, 20 jobs, `timeoutMinutes` 1 to 360, `scratchGb` 0 to 20. A wrong value or a missing `command` is refused `as_is_settings_invalid`, naming it; an unknown key in `programs` is ignored, one inside `compose` refused. `kind` is fixed at the first deployment (`app_kind_fixed`).

Set `"sleepWhenIdle": true` in `web` once every timer is a job: it stops the web program after 5 quiet minutes, so a quiet app costs nothing, and the next visit or webhook starts it, waiting up to 90 s. A request then gets 120 s, not 300 s, and what the app holds in memory is lost at each stop; jobs keep running. Leave it off only for an app that works while nobody uses it or that another system calls with a short timeout. Isomorph keeps the program on, and the deploy says why, for a compose app or code that uses a scheduler library; `isomorph check` names each timer left in the code.

A packaged product with its own compose file runs it unchanged: in place of `command`, `"web": { "compose": { "file": "deploy/compose.yaml", "service": "server", "port": 4310, "setup": "sh setup.sh" }, "diskGb": 40 }` (`profiles` optional). `service` and `port` name the container that serves the web, behind Isomorph's sign-in. The stack is always on, with one disk (10 to 200 GB, default 20) kept across deploys; each deploy restarts it, and a first start takes minutes. `isomorph logs` shows its output, each line starting with its compose service name. Kubernetes hosting only; no jobs, no `systemPackages`. `setup` runs in the compose file's folder before every start, so it must be safe to repeat. It sees the app's keys and settings and `ISOMORPH_APP_URL`, the app's own address, which differs between preview and production; the compose file sees none, so `setup` writes whatever the product reads, such as its `.env`, which never ships.

An always-on app (hosted as it is, on Kubernetes hosting) can run only in set hours, set from the console or `isomorph hours set --timezone Asia/Kolkata --days mon,tue,wed,thu,fri --start 09:00 --end 20:00` (`isomorph hours` shows them, `isomorph hours clear` removes them, `isomorph hours start` starts it now). `isomorph hours sleep` stops it until `isomorph hours wake`, whatever its hours say: only its disk is charged. While stopped or asleep, the product's own schedules do not fire, incoming messages are not received and the address shows a stopped page. A change takes up to 5 minutes; set hours or sleep only on the person's word.

On a company with no Kubernetes hosting (serverless), an as-is app must be Node or Python. The web command is `node <file>`, a program the app installs (`next start`, `remix-serve build`), or `npm start` or `npm run <script>` running one of those; in Python, `uvicorn module:callable` or `gunicorn module:callable`. The app keeps nothing in memory or on local disk between requests and writes only under `/tmp`; no work continues after a response is sent, so no in-process timers or background threads; start-up, its own migrations included, takes well under 10 seconds. No `systemPackages`, no WebSockets. Limits there: web memory 2Gi; a job 10Gi and 30 minutes; the app with its installed dependencies 512 MB, or 250 MB when it has jobs, which Next.js with jobs exceeds. A deploy outside these is refused, naming the fix. The app's code reaches outside hosts over IPv6 only: a call to a host with no IPv6 address (`dig +short AAAA <host>` prints nothing) times out, until the company's admin turns on its fixed outbound address for that environment (console, Network access) and the app is deployed again.

## Keys and settings

List the name of every key the hosted app needs in `"keys": ["NAME", ...]` in `.isomorph/app.json`. The deploy asks the person for exactly those; where their values come from and when they take effect: core.md, Keys. Settings that are not secret go with their values in `"env": { "NAME": "value" }`. Isomorph sets `DATABASE_URL`, `S3_BUCKET`, `AWS_REGION`, `PORT` (the web program only), `ISOMORPH_ENVIRONMENT` (`preview` or `production`), `ISOMORPH_APPS_API_SUFFIX`, `HARBOUR_GATEWAY_URL`, `HARBOUR_WORKLOAD_TOKEN_FILE`, `ISOMORPH_AI_VERSION_ID` (when `ai` is declared), `ISOMORPH_VERSION_ID` and `ISOMORPH_APP_URL` (the web program, on Kubernetes hosting): none can be listed in either. `isomorph check` warns about an unlisted name the code reads, but it cannot see a settings class (pydantic `BaseSettings`, Django settings), which reads keys by field name, so list each secret field in `keys`.

## Company systems and AI

Server code calls both through `$HARBOUR_GATEWAY_URL` with `Authorization: Bearer <contents of $HARBOUR_WORKLOAD_TOKEN_FILE>`, read on every call (it rotates), forwarding the request's `X-Harbour-Identity-Context` when acting as the signed-in person. A company system: `POST /_harbour/integrations/execute` `{ connection, operation, resource, input, idempotencyKey, mode }`: `idempotencyKey` (a fresh UUID per Send press, required on a send) and `mode` (`"app"` or `"user"`, on the operations that take one; which: integrations.md, Who a call runs as) sit beside `input`, never inside it, each declared by hand in `.isomorph/integrations.json`: `{"schema":"isomorph.app-integrations/2.0","connections":{"<connection>":{"kind":"saas","operations":{"<operation>":{"identity":"user","resources":["<resource>"]}}}}}` (`"app"` with no person). `kind` is the operation's own (`saas`, `database` or `service`), and a warehouse operation's `resources` maps each view to `{ "columns": [...] }`. Find connection, operation and resource names with `isomorph integrations catalog --json` (each one's input: integrations.md). Then `isomorph integrations request <connection> --app-root . --reason "<why>" --json` and `isomorph integrations status --app-root . --json`: READY works, PENDING waits for IT, and who approves what (integrations.md, Request). AI: app.json `"ai"` lists the kinds used (`["chat","embed","image","ocr"]`); `POST /_harbour/internal/ai/connection` `{"versionId":"<$ISOMORPH_AI_VERSION_ID>"}` answers `data.gatewayBaseUrl`, `data.key` and `data.modelAliases` (`generation`, `embeddings`, `image`, `document`: the model names to send) for any OpenAI-compatible client (no `modelAliases` on a company's own AI gateway: use the names its guidance gives).

Another of the company's apps: `POST $HARBOUR_GATEWAY_URL/_harbour/api/<action>` with the same bearer, the header `X-Harbour-Call-Host: <its address name>.$ISOMORPH_APPS_API_SUFFIX` and the action's input as the JSON body; it answers `{"data": <result>}`. With the person's `X-Harbour-Identity-Context` forwarded the call is that person's; with none it is this app's own. The app called must list this app's address name in its app.json `callers` (401 or 403 until it does; 404 when no app of the company has that address). A call stays in its own environment: a preview reaches previews.

## Public pages, webhooks and partners

In `.isomorph/app.json`, `"public": { "paths": ["/webhooks"] }` opens each path prefix (never `/`) with no sign-in, only while External access is on: the app's owner or a builder runs `isomorph external-access on --app-root . --json`, then deploys again. A webhook route the app already handles goes under one, and the app verifies the sender's signature itself. With no session every verified header is blank: a blank user id is anonymous. A public page lists its asset prefix too (Next.js: `/_next/static`). A partner area is `"externalPaths": { "paths": ["/partner"], "methods": ["email"] }` (or `["phone"]`) on a company sign-in app: outsiders sign in there with a one-time code, Isomorph keeps them out of every other page, and the app also trusts `X-Harbour-Verified-Directory` (`external` for a partner). On a company with an office-network rule, outside callers cannot reach the app's own routes yet.

## What Isomorph delivers to the app

Beside `programs` in `.isomorph/app.json`, name what the app receives (`isomorph check` names a wrong field):

```json
"entrances": {
  "webhooks": [{ "name": "courier-status" }],
  "arrivals": [{ "name": "invoices", "trigger": { "type": "email.arrived", "connection": "billing-mailbox", "resource": "inbox", "mode": "app" } }],
  "actions": [{ "name": "recompute-eta", "expose": { "description": "Recompute the arrival time of one delivery", "input": { "type": "object" } } }]
},
"callers": ["ops-console"]
```

A webhook is its `name`: the hook URL's token is Isomorph's only check, and the app answers the sender's check and verifies its signature itself, with a key listed in `keys`. An arrival's `trigger` is jobs.md's (Email arrivals, New files in a folder), its connection a declared company system. An action with `expose` (a sentence an agent chooses it by, and a JSON Schema object enforced on outside calls) is open to the outside API and MCP. `callers` lists the company's apps that may call the actions, by address name; `{ "app": "<name>", "actions": ["<action>"] }` admits only a signed-in person's calls to those. At most 20 webhooks and arrivals, and 64 actions. Isomorph posts each delivery to the web program under `/_isomorph/`, which answers anyone else 404:

| Delivery | The app receives | The app answers | Limits |
|---|---|---|---|
| A webhook, sent by its sender to the hook URL | `POST /_isomorph/isomorph-mail-arrival` with `X-Harbour-Verified-Hook: <name>`, `X-Harbour-Verified-Provider`, `X-Harbour-Hook-Method` (`GET` or `POST`), `X-Harbour-Hook-Query` (the raw query string, absent when empty), and the sender's own headers and raw body; a sender's GET check arrives the same way | Anything: it goes back to the sender | Body 1 MiB. 25 s; then the sender gets 503 and may retry while the first call runs on |
| An email or file arrival | `POST /_isomorph/isomorph-mail-arrival` with `X-Harbour-Verified-Mail-Arrival: true` and the JSON body `{ deliveryId, job, owner, input }`: `job` is the arrival's name, `input` what jobs.md gives `ctx.input` | `{"data":{"accepted":true}}`; anything else is not delivered | 30 s |
| An action, called through the outside API, MCP or by another app | `POST /_isomorph/<name>` with the input as the body and the verified headers of the caller: a person, `service:<credential id>` or `app:<caller>` as the user id. Another app adds `X-Harbour-Verified-Caller-App`, `-Caller-Address` and `-Caller-Environment` | `{"data": <result>}`, or a failing status with `{"error":{"category":"…","message":"…"}}` | 295 s. Input 1 MiB, 16 MiB from another app; answer 4 MiB |

Trust these headers only on `/_isomorph/` requests, and treat a repeated `deliveryId` or sender event id as already done. The outside entrances answer only after `isomorph external-access on --app-root . --json` and a deploy; `isomorph external-access status --app-root . --json` prints each hook URL and the MCP URL, and `isomorph external-access credentials create <name> --operations <action> --app-root . --json` gives one outside service a credential for exposed actions, its secret kept in the file that command names, out of chat. A new webhook uses a hook URL: it also works when the company restricts the app to its office network, and Isomorph switches it off with External access (renaming the webhook replaces it). A route the app already handles stays on its own path listed in `public.paths`.

## How it is built

Isomorph builds the whole folder with Railpack. Pin the language version in its own file (Python: `.python-version`; default 3.13). The app's own `railpack.json` is kept, but `deploy.startCommand` becomes `programs.web.command`. A compose app skips Railpack: its folder ships whole and the stack builds or pulls its own images at each start. `"systemPackages"` in `.isomorph/app.json` may list `libreoffice`, `imagemagick`, `ffmpeg`. Other system libraries go in that `railpack.json`, keeping `"..."`: top-level `buildAptPackages` for the build, `deploy.aptPackages` at run time, as in `{"buildAptPackages":["...","pkg-config","libxmlsec1-dev"],"deploy":{"aptPackages":["...","libxmlsec1-openssl"]}}`.

Railpack's default install step copies only the root `requirements.txt` first, so one that includes another (`-r backend/requirements.txt`) fails with "Could not open requirements file". Copy it in; `"..."` keeps Railpack's own commands:

```json
{"$schema":"https://schema.railpack.com","steps":{"install":{"commands":[{"src":"backend/requirements.txt","dest":"backend/requirements.txt"},"..."]}}}
```

A headless browser (Playwright Chromium):

```json
{"$schema":"https://schema.railpack.com","steps":{"install":{"commands":["...","playwright install --only-shell chromium"]}},"deploy":{"inputs":["...",{"step":"install","include":["/root/.cache/ms-playwright"]}],"aptPackages":["libasound2","libatk-bridge2.0-0","libatk1.0-0","libatspi2.0-0","libcairo2","libcups2","libdbus-1-3","libdrm2","libgbm1","libglib2.0-0","libnspr4","libnss3","libpango-1.0-0","libx11-6","libxcb1","libxcomposite1","libxdamage1","libxext6","libxfixes3","libxkbcommon0","libxrandr2"]}}
```

The app runs as root, so launch Chromium with `--no-sandbox`, and give the web program at least `2Gi`.

## Loading existing data

Rows, files, queries and changes to rows: data.md.

## Prove it, then ship

Isomorph runs no database or bucket on this machine for an as-is app; install none just to prove an edge. Run the app as always and prove locally what needs neither, and the database only on a Postgres already here (such as data.md's From another database one); then `isomorph check` and `isomorph deploy`, and prove each changed edge on the preview address as a signed-in person, files only there, in one walk through the main flow where it covers them; an app moved off its disk or in-process state also restarts the preview and checks data and files outlast it (core.md, Error codes). Write each proof, or n/a, in the Inventory. Refused `as_is_not_enabled`: tell the person what it says and stop. A company admin approves the first production release, told that Isomorph does not check what the app does inside.
