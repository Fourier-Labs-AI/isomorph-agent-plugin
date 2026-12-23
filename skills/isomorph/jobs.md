# Scheduled and arrival jobs

Jobs run as the app. User-mode Gmail and Slack require the current owner's connected account (`mode` omitted), approved by company rules unless IT requires approval, and the owner allows "run while I'm away" once per environment (below). Which to use: integrations.md, Who a call runs as; who approves an app-mode call: integrations.md, Request. Jobs and trusted actions see every row unless the table's rules limit them; to limit them, add `CREATE POLICY <table>_server ON <table> AS RESTRICTIVE TO isomorph_server USING (…)`. A job has `ctx.sql` and `ctx.transaction` (server.md). A job writing each person's results sets their `owner_subject` (their action saved `ctx.user.id`), so the owner rule (core.md) shows them their own rows.

Write `jobs/<name>.ts` with one literal UTC cron as `schedule` and a default async handler. A time the builder asks for is in their time zone (this computer's, or the one given with their message) unless they name another: convert it, say the zone, do not ask. Never use `setInterval`, an effect or a browser timer: the deployed app server owns the clock. Serverless refuses a cron with both day fields set, or a weekday range ending on Sunday (`kit.schedule-unsupported`). Jobs can call approved company operations, other Isomorph apps (server.md) and AI, tool loop included (ai.md); without a schedule they run only when enqueued (server.md, Queued runs). The preview runs the same schedule; a literal `previewSchedule` (another UTC cron, or `"off"`: run only when started) changes the preview's only. Give one when the preview need not keep production's pace, and always when both call the same connected account: they share its per-minute limit, and a refusal saying so names each copy's calls.

A schedule is for work the clock decides (a digest). Work an action creates (parse this upload, send this notice) is enqueued by that action, never polled for. On Kubernetes (SDK 2.15.26 or later), jobs that can fire twice within 15 minutes share one always-on `kit-ticker` process, which skips ticks while stopped (a deploy); jobs 10 to 15 minutes apart no longer keep that process running (more frequent ones still do): the app wakes for each run, after `isomorph init --app-root . --upgrade`. Serverless runs jobs in its event function. Serverless (`isomorph init` and `login` name the company's hosting) stops a job after 30 minutes and starts it again from the beginning (until its next run is due), so long work saves its place and continues, or is split; the job's log says when it was stopped. Inside a job, a call refused by a per-minute limit waits and is made again by itself, and so is a read the connected service did not answer; a write is not. Read a sheet in a few large ranges that take every column needed together, never column by column. A button for the same work enqueues the job when it can outlast an action's 5 minutes (server.md, Queued runs). A handler may reuse a process: keep per-run mutable state inside the handler.

`isomorph jobs run <name> --app-root . --scheduled-at <UTC> [--input '<json>'] --json` runs a job here (start `isomorph dev` first) with `input`, `scheduledAt`, the database calls, a synthetic `runId` and logged progress; no `owner`, cancellation or run record (what is real: core.md). Add `--real` only for an explicitly requested immediate test with development approval and the owner's account connected. Run it once here and see one deployed run deliver before calling the schedule active.

## Repeat-safe effects

A run can repeat (a retry, redelivery or manual run), even with overlapping ticks skipped; a read-only or naturally repeat-safe job needs nothing. A row effect: a unique key scoped by source, account and event id (or the schedule's period), with `ON CONFLICT DO NOTHING`. A send or other outside effect: an `idempotencyKey` UUID kept across retries, saved with the work or derived from the scoped event, effect and destination. Keep per-step state only to resume multi-effect work.

```ts
import { createHash } from 'node:crypto';
// UUIDv5 (URL namespace): the same text, the same key
export const stableUuid = (text: string) => {
  const h = createHash('sha1').update(Buffer.from('6ba7b8119dad11d180b400c04fd430c8', 'hex')).update(text).digest('hex');
  return `${h.slice(0, 8)}-${h.slice(8, 12)}-5${h.slice(13, 16)}-${(8 | (parseInt(h[16]!, 16) & 3)).toString(16)}${h.slice(17, 20)}-${h.slice(20, 32)}`;
};
// idempotencyKey: stableUuid(`gmail/${account}/${messageId}/slack.message.post/${channel}`)
```

## Email arrivals

For new Gmail/Outlook inbox messages, export one literal trigger instead of a schedule; `ctx.input` is `{ provider, sourceId, messageId, threadId, receivedAt }`, read through the declared integration:

```ts
export const trigger = { type: 'email.arrived', connection: 'company-gmail', resource: 'inbox', mode: 'app', filter: { subjectContains: 'Invoice' } };
```

That is the company mailbox: read it with `mode: "app"` (IT's approval, no owner consent). For the owner's own inbox omit `mode` in both and deploy after they connect their account for that environment. Declare the connection's message-read and attachment operations. Filters support exact `from` and case-insensitive `subjectContains`.

One shared watch serves the mailbox; never add polling. Delivery retries are deduplicated; a run can still repeat (Repeat-safe effects). Removing the trigger or revoking consent or IT's approval stops delivery (file triggers too). Gmail requires its OAuth project’s Pub/Sub bridge. Check activation in integration status; verify a test email starts the deployed workflow without Run.

## New files in a folder

Export one literal trigger instead of a schedule; `ctx.input` is `{ provider, sourceId, fileId, folderId, name, mimeType, size, createdAt }`, read through the declared `drive.file.read` or `sharepoint.file.read`:

```ts
export const trigger = { type: 'file.created', connection: 'company-drive', resource: 'my-drive', folderId: 'provider-folder-id', mimeTypes: ['application/pdf'] };
```

Use the catalog's connection and resource (SharePoint: also its library `driveId`). Only PDF/XLSX/PNG/JPEG direct children newly created after activation qualify (up to four declared MIME types). Existing-file moves, edits, subfolders and native Google documents do not. New files moved into the selected folder can qualify once. A file larger than a read answers (integrations.md, File sizes) goes to review; never promise its extraction.

For owner-selected folders, declare `configurableFolder: true` without `folderId`. The deployed app uses `isomorph.jobs.configureTrigger(name, { folderId })` and `jobs.getTrigger(name)`. Configured/unconfigured reports folder selection, not watch activation. Connection, resource, SharePoint drive and MIME restrictions stay fixed.

The owner consents for the deployed environment. Shared watches reuse one provider feed; never add polling. Notifications can coalesce; metadata resynchronization after an expired cursor cannot reconstruct deleted/transient files. Check activation and verify a real upload without Run.

## Computer use

`createComputerUseTool` is a tool for the job's `generateText` call (ai.md) that works a website and can press Submit or Save. Use it in `jobs/*.ts`: a task can outlast an action's 5 minutes (the check warns: `computer-use.jobs-only`):

```ts
import { createComputerUseTool } from '@isomorph.ai/app-sdk/dist/computer-use.js';
const computer = createComputerUseTool({ runKey: ctx.runId ?? `<name>/${ctx.scheduledAt}`, progress: ctx.progress, cancelled: ctx.cancelled });
```

A deploy where the app's cell has no computer use is refused (`kit.computer-use-unavailable`). A retry with the same `runKey` resumes the task. A task answers `{ status, summary, finalUrl, downloads }`. A task waits for a free computer, at most `maxQueueMs` (default 20 min), then fails cleanly.

Behind a sign-in, the task signs in itself (no separate sign-in page), with `secrets` and `allowedHosts` (below) or a saved sign-in. The job passes `session: 'portal'`: the task starts signed in and saves the refreshed sign-in under that name (a `runtimeSecrets` entry). Give `allowedHosts` and `secrets` with it: the first run, with none saved yet, signs in there and saves it; `session` alone answers `No saved sign-in named portal.`. When the website needs a person, the task pauses (`requiredInput` `login`, `otp` or `human`) and a person continues it (next paragraph); from the app's own pages a password or one-time code goes through `completeLogin(pauseId, { allowedHosts, username, password })` or `completeLogin(pauseId, { otp })` from server code, never the model.

Never put a password or key in task text; pass it in `secrets` (`{ password: process.env.PORTAL_PASSWORD! }`): the model sees only the name, and the browser types the value into a password field. `allowedHosts` keeps the browser on those websites and may be given on its own; `secrets` without a `session` needs `allowedHosts`, the websites the browser may type them into; a saved `session` carries its own websites (the SDK's types and `check` refuse a wrong combination). A user ID, customer ID or email is not a secret: put it in the task text; `typeSecret` fills only a password field, so a secret in an ID field fails the step. Write the `secrets` object inline in the call: every name in it is asked for before the first deploy, whatever it is called.

`runtimeSecrets` from `@isomorph.ai/app-sdk/dist/secrets.js` keeps values the app writes while it runs, in actions and jobs: `put(name, value)`, `get(name)` (null when missing), `delete(name)`. A saved sign-in is one. Under `isomorph dev` they live in local files that `dev --reset` deletes; computer use itself still needs a preview.

**A paused task waits for a person.** `waiting_for_input` is a pause, not a failure: the browser stays open, on a computer from a pool every Isomorph app shares, for at most 30 minutes. Pass `onPause: 'wait'` and the job waits with it: the run's log and progress say **Needs input** and name a page on the app's own address (`/_harbour/computer/…`) where a builder of the app sees the live browser, finishes the step and presses **Continue**, or cancels. With `onBlock: 'pause'` a captcha or blocked page pauses the task for a person instead of being solved. `aiModel: 'company'` runs it on the app's AI (`gpt-6.1-sol` set up) and budget; data retention follows the company's OpenAI agreement. The job then carries on to the end, and with a saved `session` later runs need nobody. A scheduled job that waits longer than one run may last is tried again and rejoins the same task, as long as its `runKey` is built from the job's name and `scheduledAt`. Give the person that address; never retry a pause or start another task for the same work, which only takes another computer. Without `onPause: 'wait'` the tool returns `{ status: 'waiting_for_input', taskId, pauseId, reason, requiredInput }`. Handle that yourself only when people who are not builders must continue the task from the app's own pages: save the result and original `runKey` in the authorized task row and end the job, showing **Needs input** for that run, and call the handoff's `cancel()` on one nobody will continue. Actions use `createComputerUseHandoff({ runKey, authorize })` from `@isomorph.ai/app-sdk/dist/computer-use-handoff.js` (`authorize` checks the signed-in person owns the task): `view(pauseId)` gives `{ screenshot, url }` to show, `input(pauseId, { op: 'click', x, y })` lets the person act, `check()` follows progress. For a live picture instead of screenshots, the page opens `isomorph.computerView.url('<action>', taskId, { mode: 'watch' })` (or `'control'`) in an iframe; the gateway calls that action with `ctx.computerView` true and `{ op: 'live', id, mode }` (`id`: that taskId) on every screen request, key presses too. After the same ownership check it answers `live()` (watch-only) for `watch`, and `requestTakeover(reason, 'human', pauseId).connection` for `control` on a paused task; keep that answer a minute per person, task, mode and pause, or typing lags minutes. For a website sign-in, a job the page enqueues (never an action: it takes minutes; the page watches the task row) calls `signInWithOtp(handoff, pauseId, { allowedHosts, username, password }, { execute: app.integrations.execute, email: { connection, provider: 'gmail', from } })` from `@isomorph.ai/app-sdk/dist/computer-use-otp.js` (or `sms: { connection, from }`): it signs in, reads the one-time code from the company mailbox or phone and answers `success`, `human_help_needed` or `ended`; pass its `password` from `process.env`, as in `secrets` above. After the person presses Continue, `resume(pauseId)` then a job with `createComputerUseTool({ ..., runKey, attach: true })` follows the same browser to the end.

A job that acts as the app owner (a user-mode call, `mode` omitted) uses the account the owner connected for this app in that environment; no separate permission or IT approval, and sends stay within recipient limits:
1. Run `isomorph integrations status --app-root . --json`; inspect `consents` for the connected account in each environment the job runs in.
2. If it is missing or needs reconnecting, run `isomorph dev`, then `isomorph integrations connect <connection> --app-root . --json` (`--return-url` only to return elsewhere than the running app). Follow `nextStep`. In preview and production the owner connects in the app itself. Do not send the person to the Admin console.

## Logs

A deployed scheduled run keeps its outcome, not its return value: `isomorph health --app-root . --environment preview --json` shows each job's last run and last success, the latest run only; `isomorph logs --app-root . --environment preview --query "jobs/<name>.ts" --json` shows its one line, `ran for <time>` or `failed for <time>: <message>` (no `--errors`: it hides the success line). For a run over an hour old add `--from <its start>` (`--to <time>`). What the code prints is under `isomorph logs --app-root . --environment preview --program <program> --json`, by hosting (`--query` finds only the outcome line):

- Kubernetes, SDK app: `kit-runtime` (actions, queued and preview runs, and on an upgraded app jobs 10 to 15 minutes apart), `kit-ticker` (jobs under 10 minutes apart) or the job's name
- Kubernetes, as-is app: `web` or the job's name
- serverless: `web` (actions) or `events` (jobs)

On Kubernetes each request to the app leaves one line under the program `requests` (method, path, status, time taken, request id): `isomorph logs --app-root . --environment preview --program requests --query <path> --json`. A hung request shows its time or a 504. To find it in the app's own output, print the `X-Request-Id` request header and search for the id with `--query`. When someone cannot sign in with their email or phone code: `isomorph logs --app-root . --environment production --program sign-in --query <their address> --json` lists each code sent, each code refused and why, and each sign-in.

When a deploy result carries `costFindings`, or the person asks about cost or a failing job, run `isomorph health --app-root . --environment <preview|production> --json` (`cost`, `findings`). For each finding, run its `look`, find the code behind it, tell the person what you found in one line and change it on their yes. A fixed schedule clears its finding within a few minutes of the deploy.

When a finding or `isomorph health`'s `Database` line points at the database, run `isomorph health --database --app-root . --environment <preview|production> --json`: `app.dbLoad.statements` lists the app's statements, busiest first, with `msPerCall` and `callsPerSec`. Find the slowest or most called in the code and read its plan with `--explain` (data.md, Read and change rows). One that reads a whole large table needs an index or a narrower filter; a cheap one called too often, a cache or fewer calls. Deploy, then check again.

## Running a deployed job

`isomorph jobs run <name> --app-root . --preview --json` starts one declared job where the app is deployed, for either kind of app; `--production --yes`, once the person agrees, does so in production for an as-is app only (an SDK app's job runs there on its schedule or when queued). It waits up to `--max-wait` seconds (default 600), then prints the outcome: an SDK job's return value, or an as-is job's exit code and last 20 log lines. A failed run answers `JOB_RUN_FAILED` with the reason. A run still going when the wait ends is not a failure: `isomorph jobs run <name> --app-root . --preview --run <id> --json` (`--production` for an as-is production run) reads it again, as its `nextStep` says. An SDK run takes `--input '<json>'` and `--as member`. An as-is run's outcome arrives seconds after the job ends in its first 3 minutes, else up to about 2 minutes after, and the CLI says so; `isomorph logs --app-root . --environment <preview|production> --run <id> --limit 500 --json` has up to 500 of the lines it printed in the last hour. An SDK run's id is refused there (`SDK_RUN_LOGS_NOT_SEPARATE`): what it printed is under `--program kit-runtime` (above).
