# Security scan

`isomorph secure --app-root . --json` scans the app's code, with the company's own scanner, else Isomorph's shared one, for committed credentials (`security.secrets`), vulnerable dependencies (`security.dependencies`) and insecure code patterns (`security.code`). Run it when asked whether the app is secure, and once after a batch of fixes, on the final code (again after more edits): `isomorph deploy` scans unscanned code itself. Deploy stops on a blocking finding (it waits for a running scan); `--accept-security-risk` deploys it anyway and Isomorph records who accepted — pass it only when the person says so in their own words, and tell them it was recorded. That acceptance covers this preview only. An IT admin's scan profile decides what blocks; a change makes current scans out of date.

## Reading it

Category lines count every finding, blocking or not. Only blockers are listed: `path:line rule — message — fix` (`name version` for a dependency). `--json` keeps up to 200 findings, blocking first, in `result.findings`.

## Fixing

- Never add `.gitleaksignore`, `.semgrepignore`, `.trivyignore` or `nosemgrep` comments, and never move code to hide it from the scan.
- A secret in source: remove it, read it from an integration or a server key (server.md), and tell the person to rotate it. A name, not a credential: a company admin accepts it for production (Error codes).
- Only this scan decides what is a finding: `npm audit` and `npm install` warnings are not; do not ask the person about them.
- A vulnerable dependency: upgrade to the listed fixed version within the declared major range. A fix that needs a new major version, or a blocking finding with no fix, is reported to the person, who decides to replace or drop it.
- A known-malicious release (a `MAL-` finding): do what the fix line says, then tell the person its install script ran on their computer and in the build: reachable keys and tokens should be rotated.
- A package resolved outside the npm registry: reinstall it from npm as the fix line says and commit the lockfile; never hand-edit a lockfile. The one exception is SheetJS (`xlsx`), which is not published to npm: install it from its vendor address (`npm install https://cdn.sheetjs.com/xlsx-<version>/xlsx-<version>.tgz`); a tarball copy kept in the app does not pass.
- A missing lockfile: run the package manager's install and commit the lockfile it writes beside `package.json`.
- An insecure pattern: rewrite the code the rule names.
- SQL: values go in as query parameters; a table or column name through a validated identifier API, in Python `{quote_ident(name)}` (a function that refuses all but letters, digits and `_`) or psycopg's `sql.Identifier(name)`.

## Error codes

- `SECURITY_BLOCKED`: fix every blocking finding, then scan again.
- `SECURITY_SCAN_FAILED`: run it again; the refusal carries the fix.
- `SECURITY_SCAN_REQUIRED`, `SECURITY_SCAN_STALE`, `SECURITY_SCAN_BLOCKED` (from deploy): scan, fix, deploy again — or `--accept-security-risk` on the person's word. `SECURITY_SCAN_RUNNING`: wait for it.
- `production_security_policy_not_met` (from promote): production needs a current passing scan; scan, fix, then deploy with `--full`, without the flag. Only a company admin grants a production exception, with a reason, at its `consoleUrl`.
