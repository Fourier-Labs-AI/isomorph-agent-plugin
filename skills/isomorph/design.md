# Screens that look designed

Every screen is built on `src/styles.css`: its tokens (colour, type, spacing, radius, shadow), the shell (`.topbar` with the app's name, its sections as nav links and the signed-in person; `.page` with a `.page-header`: title, one line of purpose, the primary action on the right) and its components (`.card`, `.stat`, `.table-wrap` + `table`, `.badge`, `.row`, `.list`, `.empty`, `.alert`, `button.primary`). Adapt and extend its tokens and components for the app; no inline colours or sizes, no second design system, no UI library unless company guidance names one. The starter's brand and nav (`src/App.tsx`) and title (`index.html`) become the app's.

Layout: numbers that matter in a `.stat` row first, detail below; related controls in one `.card` with a heading; the `.grid` for cards side by side. Records go in a `table` (right-aligned numbers via `.num`, a `.badge` for status), not stacked cards; a few short items may be a `.list`. Dates, money and counts through `Intl`.

States the screen can reach: loading (a short muted line, never a blank page), empty (`.empty` with one sentence and the action that fills it), failure (`.alert` saying what failed and what to do). A change also shows progress (button disabled, label "Sending…") and completion (one confirming line that replaces the form or goes away).

Hierarchy: one accent, for the primary action and links; status tones only for status; one primary button per view; gaps equal inside a group and larger between groups. Works at 360px (the shell wraps, tables scroll) and by keyboard (labels on every control, visible focus).

The phone or email code screen is Isomorph's; app.json `"signInPage": { "logo": "<png, jpeg, webp or svg in the app, 64 KB max>", "title": "<60 characters max>", "subtitle": "<120 max>", "buttonText": "<24 max>", "brandColor": "#RRGGBB", "background": "#RRGGBB" or [one to three colours], "keepSignedInDays": <1 to 15> }` gives it the app's look (all optional; the next deploy applies it). `"keepSignedInDays": <1 to 15>` is how many days a person stays signed in after their code (15 without it).

Before calling a screen done: open it empty, with data, and narrow; the starter's words are gone.
