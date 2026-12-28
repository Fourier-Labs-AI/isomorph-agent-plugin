# Isomorph kit rules

## Working with the person

Assume they do not write code. Report in a few lines: what now works, the one thing you tried yourself and saw ("I added a visitor and it appeared in the list"), then the one thing you need from them or the one thing you do next. Make every technical choice yourself without announcing it; never put tables, frameworks, environment names or endpoints to them as a question. Say nothing to them in a developer's words: no file, command, table or test name, no "TypeScript", "SDK", "schema" or "migration"; say what it does for them ("the checks", "your saved data"). Stuck on something only they can supply? Say exactly that one thing and wait; never invent a key, a name or a feature. However short their reply, the run, the check, the security scan and the integration request still happen. Before calling the local app ready, click through the changed or main flow yourself and fix what fails; then open the local address for them — in this tool's browser pane when it has one, else with the system browser (`open` on macOS, `xdg-open` on Linux, `start` on Windows); `isomorph dev` opens nothing. From then on the next thing you propose is the private preview, started once they agree; open its address the same way when deploy returns it. Production is theirs to open.

Before building a new app or a change, ask only questions whose answer changes what you build: two reasonable answers would give different screens, tables or access rules. Two to five, numbered, in one message, each about the product (who uses it, what they record, what happens next, who may see or change what, what done looks like), each with the default you take if skipped; fold in the name, description and any sign-in choice so they answer once. A clear request gets none; a change usually none to two. Then wait: "go ahead" or a partial answer means the defaults, each listed under Assumptions in `docs/SCOPE.md`.

## Scope and design docs

Every app keeps a short `docs/SCOPE.md` in their words: Purpose, users, Flows, Rules (who may see or change what), Not included, Assumptions. Write it from their answers before the first edit of code, and update it first whenever what they want changes; a rebuild's inventory in `docs/CONVERSION.md` stands in for SCOPE.md. A decision the next agent needs goes in `docs/DESIGN.md`, one line with its reason. A small fix waits for neither. Never print either file whole, however you pick the work up: search it for the term or heading you need, and add or change only those lines. Show a three-line summary of SCOPE.md, never wait for its approval. Picking a build up part-way (a new session, a shortened conversation, "carry on"): the folder is the record. Read `git status` and the last commit, then do the first unfinished step; do not read the guide, the catalogue or grants again, or restate the scope. When the folder is a git repository, commit the turn's changes, docs included, with a one-line message; never create a repository unasked.

## Dividing the work

Subagents are optional, for large independent parts of the work worth the coordination: each gets `docs/`, its own files and the rule files it needs, and no subagent edits a shared file (`docs/`, `migrations/`, `.isomorph/app.json`, `src/App.tsx`) or runs the app or an `isomorph` command. For a big or risky change only, a fresh one may also walk the changed flow in the browser as one person and report what fails. A failure in a test itself, not the app, gets one fix and one rerun, then report it.

## Rebuilding an app they already have

When they point at a folder holding an app, however they phrase it, rather than describe a new idea: the source folder is read-only. Inventory and compare it as convert.md says (main flows, briefly; parity only if the source runs). Rebuild all of it on the kit in the app folder — same layout, copy, screen order and flow; nothing dropped or cut to a first version. Swap every integration the kit covers for the kit's own (identity, data, files, realtime, AI through the gateway, Slack, Gmail, warehouse reads; AI, Slack, Gmail: Company services), keeping the source's model names where company guidance allows, and an AI or mail provider it has its own key for. Never ask which database, framework, host or model.

## The SDK is the only door

`@isomorph.ai/app-sdk` (exported by `src/isomorph.client.ts`) provides: `isomorph.identity.current()`, `isomorph.data.from(table)`, `isomorph.data.rpc(name, args)` (a SQL function from a migration: several rows in one call), `isomorph.files.*`, `isomorph.realtime.*`, `isomorph.integrations.execute` (integrations.md), `isomorph.ai.chat` (ai.md), `isomorph.actions.invoke`, `isomorph.jobs.*`, and from an action or a job `` ctx.sql`…` `` (server.md): one SQL statement over any of the app's tables. No database, bucket or company URL from browser code; no other backend, auth library or deployment config; no secrets, tokens, `.env` values or fetched company content in source. Commit `.isomorph/`, never `.isomorph/local/`.

## Identity

Write the chosen sign-in settings in `.isomorph/app.json`:

| Choice | Settings |
|---|---|
| Company SSO | `{ "signIn": "company" }` |
| Phone OTP | `{ "signIn": "external", "signInMethods": ["phone"] }` |
| Email OTP | `{ "signIn": "external", "signInMethods": ["email"] }` |
| Staff and outsiders in one app | `{ "signIn": "company", "externalPaths": { "paths": ["/candidate"], "methods": ["email"] } }` |

Pages under those paths see `directory: "external"`, no groups, use `id` for ownership; signing in there replaces the staff session. Phone and email OTP only when `isomorph integrations catalog --json` lists them. A deploy that declares one IT has not enabled answers `EXTERNAL_SIGN_IN_NOT_READY`: the person asks their IT admin to turn it on. Meanwhile offer a method that is listed (an emailed code when email is) instead of stopping. For company sign-in, omit `signInMethods`; remove it when changing from external sign-in. Isomorph supplies the sign-in screen and its look (design.md); do not build login forms or trust browser roles. External sign-in allows self-signup: every verified signup may open the app. `isomorph.identity.current()` answers `{ id, email, groups, role }`, plus name, phone, directory and contact verification when available. External email can be absent. Company `role` is `builder` for builders and `member` otherwise; external users are always `member`. Use it for setup, never business roles. A person the app refuses (not set up, suspended) stays signed in: show the app's own refusal page and let the row rules refuse the rest. Never sign them out for it, since company sign-in signs them straight back in and the page loops.

A group company without this company's sign-in: an admin adds its email domain with an emailed code (console, Identity provider / SSO, Company domains). No app opens to it until, once deployed, `isomorph share --app-root . --add-domain <domain>` (`--preview --add-domain` for the preview alone, `--remove-domain` undoes it); Isomorph's sign-in page then offers both ways in, and sharing still decides who enters. Its people are company users; the app checks who is an active employee.

## Data

SQL files `migrations/NNNN_name.sql` (four digits, lowercase); a migration file runs once, locally and hosted. Before the first deploy, migrations are free to edit (`isomorph dev --app-root . --reset` rebuilds); after it, a deployed migration never changes. Migrations run while the previous version keeps serving. Each file is one transaction and holds every table lock it takes until it ends. While it serves, each hosted file has 60 seconds and each lock wait 5 s; a lock or deadline failure that rolled back is retried within 5 minutes: keep files small, with a backfill, an index or a table rewrite in a file of its own. Every table: RLS on, one policy (one per action when groups decide); ownership decided in SQL; a table missing RLS or a policy, or granting any other role, fails `aurora.database-gate`:

```sql
ALTER TABLE notes ENABLE ROW LEVEL SECURITY;
CREATE POLICY notes_owner ON notes
  USING (owner_subject = current_setting('harbour.user_id', true))
  WITH CHECK (owner_subject = current_setting('harbour.user_id', true));
```

Shared-read, owner-write: the same, plus `CREATE POLICY posts_read ON posts FOR SELECT USING (true);`.

Group rules, split by action:

```sql
CREATE POLICY refunds_read ON refunds FOR SELECT USING (owner_subject = current_setting('harbour.user_id', true) OR (SELECT current_setting('harbour.user_groups', true)::jsonb ? 'Finance'));
CREATE POLICY refunds_file ON refunds FOR INSERT WITH CHECK (owner_subject = current_setting('harbour.user_id', true) AND status = 'pending');
CREATE POLICY refunds_decide ON refunds FOR UPDATE USING ((SELECT current_setting('harbour.user_groups', true)::jsonb ? 'Finance')) WITH CHECK ((SELECT current_setting('harbour.user_groups', true)::jsonb ? 'Finance'));
```

Test groups only with `?` (or `?|`/`?&`), spelled as `user.groups` shows them; one "owner OR Finance" policy would let owners approve their own rows. `isomorph dev --app-root . --group Finance` clicks through in that group. Jobs and trusted actions: jobs.md.

A view created `WITH (security_invoker = true)` is read with `isomorph.data.from(view)` under its tables' row rules; any other view, or a materialized view, fails `aurora.database-gate`. `select('*, requisitions(status)')` adds rows of a table joined by a single-column foreign key, one level deep.

Under row rules the app gets an index only where every function over the column is leakproof: one on `lower`, `btrim`, `regexp_replace`, `right` or `||` of a column is never used (`aurora.rls-index` names it). A test that names no column (the caller's id, role or groups alone) goes whole inside `(SELECT …)`, as above, or Postgres guesses almost no rows pass and joins take seconds (`aurora.rls-estimate` names it). A plain index on a stored key column is: `email_key text GENERATED ALWAYS AS (lower(btrim(email))) STORED`, filtered as `email_key = lower(btrim(${email}))`.

Polls and checks update one row per thing, never add one. Prune log rows on a schedule. Index every column polls filter: whole-table polls keep the database costly. `isomorph check` warns `aurora.query-index` when no index serves a query: add one before deploying.

To run the deployed preview's own code: `isomorph actions call <name> --input '<json>' --app-root . --json` calls one action as you, with your groups and role, and prints its status, body and request id; a refusal is an answer (exit 0), a database error the database's own message. The call waits for the action up to `--max-wait` seconds (default 290); `APP_TIMED_OUT`: no answer by then, and it may still be running. A job: jobs.md (Running a deployed job). An action that uses a company system as the person is refused this way: try that one in the browser. `PREVIEW_PASS_REFUSED`: run it again.

`.isomorph/checks/` is generated by every check and not committed; your own checks go in `tests/*.mjs`. Untested behaviour names the test to write: a warning (`flow.coverage`); a failing test is a refusal (`flow.check-failed`).

## Test roles

`tests/seed.sql` runs once after the migrations on a fresh database in dev and in the check, never in the deployed app; put the rows your roles need there. The check's user is `harbour-browser-probe` (a builder, in every group your rules test) and its second user `harbour-write-probe-b` (a member, in none); dev's user is `local-user` (builder) and `local-teammate` (member). Where the report shows the check's own `<table>-cross-user.mjs` covers a rule, write no other; prove the rest (group, role and custom rules, read-only tables, files, actions, refusal pages) in a retained check, as the second user: `sdk.createClient({ baseUrl: process.env.ISOMORPH_APP_URL, identity: "second-user" })`, with `const sdk = await import(process.env.ISOMORPH_SDK_MODULE ?? "@isomorph.ai/app-sdk")` (a test may also import any package the app installed). For three role states in one check (one served, two refused), `identity: "third-user"` is `harbour-write-probe-c`, one more member in no group, in the check only (not dev); seed its role in `tests/seed.sql`. On the deployed preview the same second user is `--as member` on `actions call` and on a deployed job run (rows it writes stay there); `--as public` calls an action as a visitor (404: external access was off in that deploy, or the action is not public) `--as service` as an outside service, and `--as <email>` as that person: a colleague with their own role and groups, any other email an outside person with none (`actedAs` says which). The dev browser is always `local-user`; `dev --as <email>` changes only its email. The check gives a journey only its own variables, never ones exported in your shell, and sets `ISOMORPH_CHECK=1`.

## What is real where

| | `isomorph dev` | `isomorph check` | `isomorph jobs run` | deployed |
|---|---|---|---|---|
| Who you are | fixture builder | probe users | the app (workload) | the person (jobs: the app) |
| Data | local Postgres, kept, plus seed | scratch database plus seed | the dev database | the app's database |
| AI | development AI if signed in, else canned | canned | canned; `--real`: development AI | the version's connection |
| Company systems | page: real with development approval; actions and jobs: only with `--real` | canned call-shape fixtures | refused; `--real`: real | real with approval |
| Sends | real (ask once; actions and jobs: `--real`) | none | none | real |

## Files and realtime

`isomorph.files.upload(path, file)`, `list(prefix)`, `remove([path])`. Word to PDF: `soffice --headless --convert-to pdf --outdir <tmpdir> <file>` in an action with `systemPackages: ["libreoffice"]`, the output uploaded with `isomorph.files.upload`. To show a file: `isomorph.files.createSignedUrl(path, 60)` (your rule decides); `getPublicUrl` is refused for restricted files. Each person's files go in `${user.id}/`; other folders are refused. To share, define `harbour_runtime.authorize_file(operation text, path text) RETURNS boolean` (operation is `upload`, `read`, `list` or `remove`) in a migration, after `CREATE SCHEMA IF NOT EXISTS harbour_runtime`. Your rule replaces the own-folder default: keep `split_part(path, '/', 1) = current_setting('harbour.user_id', true)` in it so each person keeps their own folder; `check` warns when a rule refuses the owner's own folder.

Progress, status and export screens follow a row with `isomorph.data.watch(() => isomorph.data.from("jobs").select("id,status").eq("id", id), ({ data, error }) => …)` (call it in a `useEffect` and return what it returns): it reads now, then every 3 s while the tab is visible, slower while nothing changes; the returned function stops it. A watch is a normal read through the gateway, so watch the job row, not the data table. `isomorph.realtime.channel(name).on("postgres_changes", { event: "*" | "INSERT" | "UPDATE" | "DELETE", schema: "public", table }, payload => …).subscribe()` (payload: `eventType`, `new`, `old`) is only for live collaboration: several people editing the same rows, where sub-second updates matter. List the tables pages subscribe to in `.isomorph/app.json`, `"realtime": { "tables": ["chat_messages"] }`: without the list every change to every table is copied, which costs database writes; with it, subscribing to an unlisted table is an error naming it.

## Keys

For every app:

- The person's value goes in `.isomorph/local/secrets.env` as `NAME=value`: preview's value, and production's until it has its own. A key that names a real account, mailbox, folder, sheet or company system, or came from the original app's `.env`: ask once, before the first deploy, whether preview should use a test one.
- A deploy paused for a key (`WAITING_FOR_SECRETS`) takes any key still unset from `secrets.env` only while `isomorph deploy` follows it (never with `--no-wait` or from `status`). A deploy fills only keys with no value; it never replaces a saved one, from the console or anywhere else. Otherwise the person enters it at the console step the wait names, or says in their own words it is not needed and you run `isomorph settings dismiss <NAME> --app-root . --json` (recorded); the same deploy then resumes with what it uploaded; if the folder changed since, run `isomorph deploy`, which replaces it.
- When any long random value works (a signing, session or encryption key), run `isomorph settings generate <NAME> --app-root . --json` once a deploy has asked for it (before then, or once it has a value: `SETTINGS_NOT_GENERATED`); never when existing data was signed or encrypted with the old value. Never make one up in code or scripts; an SDK app's own signing key may be made once with `runtimeSecrets` (server.md).
- A replaced value comes back with `isomorph settings undo <NAME> --app-root . --json` (one step, the console's Undo).
- A later change reaches preview at the next `isomorph deploy`, and production at its next release or at once with Save and restart production in the console's App setup.
- Production's own value: the person enters it in App setup, or `NAME=value` goes in `.isomorph/local/secrets.production.env`, which `isomorph promote` copies, naming each key still on preview's value. Before promoting, ask which keys need another production value; write only values they give or a CLI command made.

## Company services

When IT has not set a service up (not in `isomorph ai models` or the catalog, or a refusal names this section), build it direct without asking: the app's server code calls it with its own key (Keys). When IT has, offer both in one line: the company's connection (the default) or direct. GitHub is only ever the company's. Direct: AI with the provider's own API key, Slack with its own bot token, Gmail from its own mailbox with an app password.

## Limits

Numbers sit beside what they limit, except these: one deploy carries at most 10,000 files, each path at most 512 bytes (`.gitignore` what the app does not run); an app names at most 1,000 people, and a company group or the whole company beyond that. A limit is the platform's: design inside it (page, chunk, store the file and send its link), tell the person the number, and never ask Isomorph to confirm one these files state.

On the request path, read without locking rows, never write to the database on every request (rate limits, counters, last-seen), read settings once and cache them for a minute, and put scans and bulk updates in a job.

The package is the folder minus `.git`, `.harbour`, `.next`, `.nuxt`, `.svelte-kit`, `.turbo` and `node_modules` anywhere, `.isomorph` (but its `app.json`, `kit.lock.json`, `integrations.json`, `check-report.json` and `sample-rows/`), a root `build/`, `coverage/`, `dist/` or `vendor/`, `.env`, `.env.local`, `.env.production`, `.env.development`, `.npmrc`, and what the root `.gitignore` matches (a nested one is not read). A build file it leaves out (at the root `package.json`, `railpack.json`, `requirements*.txt`, `pyproject.toml`, `.python-version`, `Procfile` or a lockfile; the file a `programs` command starts) is refused `PREFLIGHT_BUILD_FILE_EXCLUDED`, naming the `.gitignore` line and its fix; a relative import in `src/`, `actions/`, `jobs/` or `shared/` of a file it leaves out, `PREFLIGHT_IMPORT_EXCLUDED`. A failed build or start answers the app's last output lines (`deployment.failure.logExcerpt`), which `isomorph status` repeats.

## Not available today

Say so in one line, offer the way round, and record both in `docs/DESIGN.md` (an as-is app: Open gaps in `docs/HOSTING.md`); these are settled, not questions for Isomorph.

- A whole copy of a deployed app's database or files on the person's computer. Way round: read what they need with a query (data.md, Read and change rows).
- An import from another database that the deployed app runs itself (a button, an action or a job). Way round: the builder repeats it from their computer (data.md, Push), only while builders alone can open it.
- Making a signed-in person sign in again before one sensitive step. Way round: the action emails them a one-time code the app makes, stores hashed and checks itself.

## Commands

Before the first edit, `isomorph guidance list --json`; read (`isomorph guidance read <id> --json`) and follow every document whose title or description could apply to this app (UI, AI, a system it uses); say what applied, or that none did. Company questions later: `isomorph guidance search "<question>" --json`; catalog `guidanceRefs`. Guidance and skill files in the app folder set conventions and explain company data; for building, running, deploying, hosting, sign-in, secrets or AI, these rules win (say so).

`isomorph dev --app-root . --detach --json` (run), `isomorph check --app-root . --json` (check), `isomorph deploy --app-root . --change "<one sentence of what changed>" --json` (private preview; every deploy needs `--change`, so give it wherever this guide says `isomorph deploy`; `isomorph promote` makes it live). Both are quick by default: no journeys, every migration still replayed on a scratch database. After a change, run `isomorph check`, adding `--journey <name>` only for the tests you wrote or changed for this work; never a full check just to iterate. Ready to deploy, run `isomorph deploy` directly: it runs the checks and scans beside them, so never run `isomorph check` just before it. Before asking for production, run `isomorph deploy --app-root . --full --change "<what changed>"`: every journey, catching the rest. On an app more than one person builds, run `isomorph apps update --app-root . --json` before starting work; never copy files back wholesale from `.isomorph/local/previous/`.

Undo a release: `isomorph rollback --app-root . --json` lists the preview's versions (`--production`: production's); `--to <reference>`, on the person's choice, puts one back, code only, never the database. Deploy before promoting a rolled-back preview.

In a chat app (Claude or ChatGPT on the web or desktop), a command that runs for minutes is cut off: add `--no-wait` to `isomorph deploy` and follow it with `isomorph status --app-root . --json` until it finishes; run an interrupted `isomorph data push` again without `--fresh`, and it carries on. When a command says Isomorph can't be reached from this computer, give the person that message as written and stop.

## Several sessions on one app

Several sessions on one app: each runs `isomorph save --app-root . --change "<what changed>" --json` after a piece of work; it saves the folder as the latest version without deploying, merging in other sessions' saves. Conflicts: fix the marked files, save again. `APP_NOT_SAVED_YET`: deploy once first; `SAVE_STILL_RUNNING` or `SAVE_FAILED`: save again. When ready, one session runs `isomorph apps update`, `isomorph check`, `isomorph deploy` and owns any failure.

## Error codes

- `CONFIG_REQUIRED`: `isomorph setup <work-email>` (SKILL.md), or from `health`: upgrade the CLI, then `isomorph connect` again; `AUTH_REQUIRED`: `isomorph login`.
- `CHECKS_FAILED`: fix `result.failed` (whole report: `.isomorph/check-report.json`); action errors: `.isomorph/local/check-runtime.log`. Rerun.
- `COVERAGE_REQUIRED`: a warning; the named tests are missing.
- `FULL_CHECK_REQUIRED`: deploy with `--full`, then promote the new preview (no `--operation`).
- `DEPLOY_BLOCKED`, `INTEGRATIONS_NOT_READY`: do each blocker's fix (`details.blockers[].fix`), handing on only a step someone else must take; only IT's step lets a preview you alone can open deploy meanwhile (its calls wait: integrations.md, Request). A missing AI provider never blocks a deploy (Company services).
- `WAITING` (exit 0): not deployed yet; the operation is stopped until a person acts (a key, data access, a production approval). Tell the person `result.waiting.plainEnglish` and give them `waiting.consoleUrl`, do the step it names, then follow the same operation with `isomorph status --app-root . --wait --json`; it is live when the outcome is `live` (preview) or `production_live` (production).
- `result.next` (dev, settled outcomes): what is left, who does it, a link. Do yours, then end your reply with the rest, links included.
- `WAITING_FOR_SECRETS`: `isomorph status` names the file that reads the key. See Keys.
- `CLI_UPGRADE_REQUIRED`: run its install command; `KIT_BUNDLE_STALE`: `isomorph init --app-root . --upgrade`.
- `DEPLOYMENT_RETRYABLE_FAILURE`: `isomorph retry --app-root . --json`; `retry` is only for that. To restart a live preview, or to prove data and files survive a restart, run `isomorph deploy` again with no code change: a new deployment that replaces every running program.
- `AWAITING_ADMIN_APPROVAL` (`production.state`), `WAITING_FOR_PRODUCTION_APPROVAL`: a company admin has to approve the release; relay what `promote` and `status --wait` print there.
- `SOURCE_OUT_OF_DATE`: someone saved a newer version, which the deploy merged into this folder or swapped in (`details.merged`); the previous files are in `details.backup` either way. Resolve `details.unresolved`, then deploy again.
- `MERGE_UNRESOLVED`: an update left files to settle; the refusal says how for each, and when to run `isomorph apps update --app-root . --resolved`. Keep both changes, never copy a whole file over; ask the person only when the two changes contradict each other.
- `APP_NOT_FOUND`: `isomorph connect` to the company the lock names, or have the owner make you a builder again; setting `appId` and `tenantId` to `""` in `.isomorph/kit.lock.json` links a separate app, only on the person's word.
