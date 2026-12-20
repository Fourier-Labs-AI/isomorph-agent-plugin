# Loading rows and files

Read this before any load or change of rows or files, in either kind of app or environment, at any time.

## Rows into an SDK app

`isomorph data stage` takes a Postgres dump (`pg_dump --format=plain --no-owner --no-privileges`); another SQL database: From another database. Firebase, Mongo and any other store come as JSON: a folder with one `.json` or `.ndjson` file per collection named after it (a list, a map of id to record, or one record per line; a Firestore subcollection stays in its parent), or one whole-export `.json` keyed by collection, staged with `--collections`; each becomes `original.<collection> (id text, doc jsonb)`. `isomorph data stage ../source-data/original.sql --app-root . --json` loads it into schema `original` beside the app's tables (dev running; `PG_TOOLS_REQUIRED`: install psql) and prints each table's counts and columns. `data/import.sql` holds one upsert per app table keyed on its primary key, parents first: `INSERT INTO <table> (id, …) SELECT … FROM original.<table> ON CONFLICT (id) DO UPDATE SET …`. Each source row gets the same key on every run, and child rows reference it: the source's own key when it identifies the same entity in the app, else one derived from it (`md5('<relation>:' || source_pk)::uuid`). No column is added to an app table. A row with no mappable owner gets null and a row in `import_issues`, never dropped. `isomorph data map --app-root . --json` runs the file in one transaction. The check and the seed never see `original`. Then `isomorph data push --app-root . --json`; `isomorph data unstage --app-root . --json` drops `original`.

## Rows into an as-is app

Deploy the app and open it once, so its own migrations create the tables. Then `isomorph data push --from <postgres connection address> --app-root . --json` copies each `public` table of a Postgres database the app already runs on into the hosted table of the same name (`FROM_REQUIRED` without it; `SOURCE_DATABASE_UNREACHABLE`), leaving out Isomorph's own tables (`isomorph_*` and the like) and `import_issues`, which `--table` cannot name. Leave the migration tool's own table (`alembic_version`, `django_migrations`) out by naming the others with `--table`. Isomorph neither prints nor stores the address's password: keep it out of chat and the folder. Isomorph keeps one table in the app's database, `isomorph_job_runs`: exclude it from a migration tool that rejects or drops unknown tables.

## From another database

Rows in MySQL, SQLite or another non-Postgres database: load them into a local Postgres first (`pgloader` from MySQL or SQLite, `psql \copy` for CSV exports), where type problems (zero dates, `\N`) show and are fixed. For an as-is app, run the app's own migrations on that Postgres first and push from it with `--from <its local address>`; load rows only into those tables in `public` (pgloader's default drops and creates tables), checking column types on a disposable copy first. For an SDK app, stage its `pg_dump`.

## Push

Either kind: a push needs a live, builders-only deploy, and the hosted load skips row rules. It copies every row, seed and test rows included: list them, ask the person which are disposable, and delete only those, before mapping or pushing. `--table <names>` pushes only those; `--fresh` dumps again instead of continuing a push that did not finish; a source whose row counts changed is dumped again by itself. When a push names failed tables, fix their rows (in `data/import.sql` then `data map`, or in the source), then push with `--fresh --table <names>`. A table with keys the hosted app already has fails and writes nothing; `--replace <tables>` empties those tables and loads them again (app-only rows go; name the tables that reference them too); to replace one table, `--table customers --replace customers`, or the other tables clash. A repeat import (the source changed) is the same steps again, `--replace` naming every table already loaded. Once it is shared, edit rows with `data change` (below); a full reload, as above, waits for a pause in sharing the person agrees to. A table with no primary key loads only when empty or replaced. A first load or replace locks the table; reload live screens after a replace. ID sequences advance past the pushed keys. The dump waits in the app's file storage under `.isomorph/import/` until a load succeeds, then is deleted; a failed or stopped load keeps it for the rerun, though it may expire seven days after the upload (`dump_missing`: run the printed `--fresh` command; it names only unloaded tables). `DATA_ADDRESS_NOT_READY`: deploy again; an as-is app on a company domain cannot be loaded yet.

Production, after promote (which moves no rows): for an SDK app a fresh capture, `data stage` and `data map` first; then the same push with `--environment production`, and files likewise; its `CONFIRMATION_REQUIRED` names any table `tests/seed.sql` adds rows to: show the person, then add `--yes`. Production jobs and triggers run during the load: switch off anything that sends mail first.

## One table from a file

`isomorph data load <file> --table <name> --app-root . --json` loads one small table from a CSV or JSON file, read whole into memory, under the Push rules (no `--fresh`: a changed file starts a new load; `--replace` empties that table). It cannot replace a table another table references: push them together.

## Files

Files from any source (a storage export, a Drive or disk folder, files the rows only link to, downloaded first with the person's own access) arrive with `isomorph data push --files <folder> --app-root . --json`: each goes into the app's file storage (an as-is app's `S3_BUCKET`) at its path under the folder, so lay the folder out as the rows name the files, or have `data/import.sql` write each row the new path. In an SDK app a file rule must cover them (`FILE_PATH_NOT_COVERED`). A rerun skips files already there.

`isomorph data pull --app-root . --json` downloads the deployed app's data (read only; `--environment production` for production) into `isomorph-data/<environment>/` or `--out <folder>`: `tables/<table>.csv` per table, `files/<path>` per stored file. `--table <names>`, `--files` or `--path <path or folder>` limits it (`DATA_FILE_NOT_FOUND`: none there). To copy preview to production, `data load` each pulled CSV and `data push --files` its `files` folder with `--environment production`. `DATA_PULL_NOT_ON_SERVER`: the app's server gets it with the next platform update.

## Read and change rows

`isomorph data query "select …" --app-root . --json` reads the deployed app's rows: one read-only query, at most 200 rows, every row whatever the row rules say, encrypted columns as stored; `--environment production` for production. `--explain` prints the query's plan instead of its rows (`$1` placeholders may stay): a `Seq Scan` on a large table reads all of it.

`isomorph data change "update … where …" --app-root . --json` (or `--file`) runs one INSERT, UPDATE, DELETE, MERGE or TRUNCATE as the table owner: row rules skipped, triggers fire. Empty tables: `truncate a, b cascade`. A statement stops after 20 s. `--dry-run` only counts. Production stops with CONFIRMATION_REQUIRED naming the rows: show the person; on their yes rerun with `--environment production --yes --rows <n>`; CHANGE_COUNT_DIFFERS: rehearse again. No undo.
