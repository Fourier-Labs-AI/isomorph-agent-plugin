# Moving an app into the kit

When `docs/CONVERSION.md` says `Status: in progress`, read this before any edit, in this session and every later one. The folder it names as Source is read-only: never edit it, run an install in it or delete anything in it. core.md's rebuild rules hold.

## Inventory first

Before writing any app file, fill the Inventory headings in `docs/CONVERSION.md` from the source, briefly: the main flows the port keeps, then what changes under each heading, leaving out a heading with nothing under it. In one reply, ask the person to confirm the app's name (suggest the original's) and what is Not supported on Isomorph; write the name and a one-sentence description in `.isomorph/app.json`.

A webhook (a route the outside world calls) is a webhook job (server.md). Not supported: WebSockets the app hosts itself, and a binary dependency: `libreoffice`, `imagemagick` or `ffmpeg` is declared in app.json `systemPackages` and called with `child_process`; any other is unsupported (`sharp` and other npm packages with their own binary are ordinary dependencies). Never emulate one.

## Mapping

Under Mapping:

| Source | Kit |
|---|---|
| React or Vite pages | copied into `src/` as they are |
| Next.js, Remix pages | copied; `next/link`, `next/image`, file routes → a router |
| Any other UI (Vue, Svelte, Angular, templates…) | stylesheet and classes kept, logic rewritten in React |
| Server and API routes, server actions, `getServerSideProps`, server components | `actions/<name>.ts`, called with `isomorph.actions.invoke` (server.md, Trusted actions: What goes where) |
| Cron, queues, background workers | `jobs/<name>.ts` (jobs.md); a server's timers and polls become enqueued runs or one job per cadence, never one schedule per timer |
| Tables (Supabase, Firebase, Prisma, SQL…) | `migrations/NNNN_<name>.sql` + `isomorph.data`; multi-table SQL → `ctx.sql` (server.md); row rules in the migrations (core.md), not `src/access.ts` |
| Its own sign-in | the platform's; its roles kept as app roles (only then do the starter's `migrations/0002_app_roles.sql` and Setup card stay); its page's look → app.json `signInPage` (design.md) |
| OpenAI, Anthropic, other model SDKs | kept in an action or job if the source has its own key, else ai.md (core.md, Company services) |
| Slack, Gmail | integrations.md, or direct (core.md, Company services) |
| Warehouse, HTTP calls | integrations.md |
| nodemailer, SMTP, other email sending | kept in an action or job, its password or key an app key (server.md); company Gmail (integrations.md) only for the company mailbox |
| Keys | `process.env.<NAME>` in server code, named in `.env.example` (server.md) |

Code outside the Mapping rows is unchanged. The starter's notes and files cards go. Server code runs type-stripped: no `enum`, `namespace`, decorators, parameter properties, path aliases, `require` or `__dirname`. `src/` is built by Vite: add any missing `resolve.alias` entries, and replace Node-only `require` and `__dirname` there too. Other languages arrive as TypeScript with the same function names and behaviour. The source's tests for behaviour the port keeps, rewritten code included, become `tests/<name>.mjs` with `node:test`; drop only those for what was removed, under Not carried over. Each action's test (server.md) asserts its result. A library with no JavaScript equivalent is unsupported.

A ported app keeps its look, URLs and copy. Copy its stylesheets, Tailwind or PostCSS config, fonts and images; add their packages to `package.json`; in copied files change only data, sign-in and server calls. Keep its paths with a router (react-router), never hash routes; unknown paths serve `index.html`. Headings, labels, empty and error states and button text stay word for word; add nothing. design.md and `src/styles.css` govern only screens the source lacks (such as a kept Setup card), never ported ones.

## Rows from the original

Rows and files from the original are loaded as data.md says, after the first deploy (Finish).

## Port in slices

One page or route group at a time; a quick `isomorph check --app-root . --json` green after each, and one line per slice under Progress; `--full` and the comparison below run on the finished port. Never copy the source's server framework, framework config, ORM or auth code into the app.

## Prove it against the original

Compare with the source only if it runs or is deployed: walk each main flow once in both in your own browser, sharing steps between flows, and note under Progress what differs and any flow not walked. Otherwise open each ported screen once under `isomorph dev` and say parity was not shown. A green check is not this proof; with no browser, say the flows are untested.

## Finish

Write Not carried over, one line per gap (tables whose rows were not moved included); set `Status: done`. Cutover: builders only (`isomorph share`) → `isomorph deploy` (it scans the code itself) → rows and files to the preview (data.md) → promote → production loaded (data.md) → `isomorph share --app-root . --add …`. Tell the person the source folder still exists and is now a separate app.
