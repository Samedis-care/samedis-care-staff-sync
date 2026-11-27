# Log messages — samedis-care-staff-sync

This page lists every `ERROR` and `WARN` message the staff sync writes, plus the `INFO`
messages that mean a source record was skipped. For each one it says what happened, what
to check and where to fix it. In most cases the fix belongs in the **source data** (HR
export, Excel/CSV file, SQL view, Active Directory), not in Samedis.care: the next run
picks the corrected record up again.

German version: [log-messages-de.md](log-messages-de.md)

## Reading the log

- File: `log/Logfile_<yyyy-MM-dd>.log` next to the executable (when `logging.mode` is `2` or `3`).
- Line format: `<yyyy-MM-dd HH:mm:ss> <LEVEL> <message>`, `LEVEL` is `INFO`, `WARN`, `ERROR` or `DEBUG`.
- `logging.level: 1` shows `INFO`, `WARN` and `ERROR`. `logging.level: 2` adds `DEBUG`
  (full payloads and HTTP status of every staff create/update). `0` writes nothing — never
  run in production with `0`.
- Search the log for `ERROR`, `WARN` and `SKIP:` first. In the tables below, values in
  angle brackets (`<last name>`) are placeholders for what the log prints.
- A run that ends regularly writes `Sync finished. Created: …, Updated: …, Unchanged: …`.
  If that line is missing, the run stopped early — look for the last `ERROR`.

**Where to fix** column:

| Value | Meaning |
| --- | --- |
| Source | Correct the record in the source system (HR/SAP, Excel/CSV, SQL, Active Directory). |
| config.yml | Correct the configuration of this installation. |
| Samedis | Correct data or permissions in Samedis.care (tenant, sync account). |
| Operations | Server, network, file system, scheduler. |

## 1. Start and configuration

These messages stop the run. Nothing is imported and `lastrun.txt` is not advanced, so the
next run repeats the same time window.

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `The file config.yml does not exists. Stopping Import.` | No `config.yml` in the working directory. Run aborted. | Check the working directory of the scheduled task/cron job; copy `config.yml.example` to `config.yml` and fill it in. | Operations, config.yml |
| ERROR | `Authentication configuration invalid, please check config.yml.` | `auth.uri`, `auth.client_id` or `auth.client_secret` is empty. Run aborted. | Fill in all three `auth` values. | config.yml |
| ERROR | `Authenticate threw an exception: <reason>` (from the library) | The login request could not be sent (DNS, proxy, TLS, timeout). Followed by the next message. | Check `auth.uri`, network/proxy settings (`http.proxy*`), firewall, certificate (`http.valid_certificate`). | Operations, config.yml |
| ERROR | `Authentication failed: Bearer token is null or empty. Stopping Import.` | Login answered without a token: wrong credentials, locked/deleted sync account, or the login request failed (see previous line). The `INFO` line `Credential checkup Status: …` above shows the HTTP status. | Check `client_id`/`client_secret`; check in Samedis.care/identity management that the sync account exists, is active and its password is current. | config.yml, Samedis |
| ERROR | `Samedis.Uri is not configured. Stopping Import.` | `samedis.uri` is empty. | Set `samedis.uri` (API base URL). | config.yml |
| ERROR | `Tenant settings could not be read. Stopping. Lookup on '<resource>' failed with status <code> …` | The tenant in `samedis.tenant_id` cannot be read with this account (wrong id, account not a member of the tenant, API unreachable). | Check `samedis.tenant_id`; check that the sync account is a member of that tenant. A `5xx` status: retry later, if it persists contact Samedis support. | config.yml, Samedis |
| ERROR | `Sync stopped. <status> <message>` | The sync account has no permission to read/write staff in this tenant (`staffs`). | Give the sync account a role with staff permissions in the tenant. `401`: token invalid, see authentication. | Samedis |
| ERROR | `The file <import_file> does not exist. Stopping Import.` / `… does not exists. Stopping Import.` | Modes `csv`, `excel`, `sap`: the import file is missing. | Check `import_file` and whether the export from the source system was delivered (path, file name, permissions of the service account). | Operations, config.yml |
| ERROR | `Invalid Column mapping, stopping import.` | The source lacks at least one mandatory column: `Vorname`, `Nachname`, `Mitarbeiternr.`, `Beitritt am`, `Austritt am`. | CSV/Excel: check the header row (exact spelling, delimiter `csv_delimiter`). SQL: column aliases of the query. LDAP: all five keys present in `import_ldap.mapping`. SAP: see the column aliases in the README. | Source, config.yml |

> An invalid `config.yml` (YAML syntax error, unknown key) ends the program with an
> exception on the console *before* the log is configured. If the log shows no new lines at
> all, run the tool by hand and read the console output.

## 2. Reading the source

### LDAP / Active Directory

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `LDAP Exception: <reason>` | Connection, bind or search against the directory failed (server unreachable, wrong user/password, SSL mismatch, invalid search base or filter). Run aborted. | Check `import_ldap.server`, `ssl`, `username`, `password`, `path`, `filter`; test the bind with an LDAP tool from the same server. | config.yml, Operations |
| ERROR | `General Exception: <reason>` | Any other error while reading the directory, often an invalid `import_ldap.mapping` (not valid JSON). Run aborted. | Validate `mapping` as JSON (escaped quotes!); check the reason text. | config.yml |
| WARN | `LDAP server referred the search for '<path>' to <url>; referrals are not followed. Point 'server' at a DC of that domain.` | The search base belongs to another domain than the server in `server`. The search returns **no** users. | Set `import_ldap.server` to a domain controller of the domain that holds `path`, or correct `path`. | config.yml |
| WARN | `LDAP page <n> was full (<count> entries) but carried no paging control. The result may be incomplete; check the search base '<path>'.` | The server stopped paging; users beyond this page may be missing. | Check the search base and the server's paging limits (MaxPageSize); narrow `path`/`filter` or ask the AD admins. | config.yml, Operations |
| INFO | `Failed to parse whenChanged value: <value>` | The AD entry has an unreadable `whenChanged`; the user is **skipped**. | Check the account in AD; usually a damaged/foreign object that the `filter` should exclude. | Source |
| INFO | `Failed to parse userAccountControl value: <value>` | Active/disabled state cannot be read; the user is imported as **active**. | Check the account in AD. | Source |

> LDAP is incremental: only accounts with `whenChanged` after the last run (`lastrun.txt`)
> are read. A correction in AD therefore changes `whenChanged` and is picked up
> automatically on the next run.

### Last run marker

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| WARN | `Could not parse lastrun.txt ('<content>'), treating this as a full run from <timestamp>.` | `lastrun.txt` is empty or damaged. The run continues with the **current time** as start of the window — for LDAP this means accounts changed before now are not read in this run. | Write a valid ISO timestamp into `lastrun.txt` (e.g. `2000-01-01T00:00:00` for a full LDAP run) and start again. Check why the file was damaged (disk full, concurrent runs). | Operations |
| WARN | `TEST MODE - lastrun.txt not updated (stays at <timestamp>).` | `testing.active: true`: nothing was written to Samedis.care, results are in `test_output.csv`. | Expected in test mode. Set `testing.active: false` for productive runs. | config.yml |

## 3. Positions and departments

Only relevant when the source carries the columns `Positionen` / `Abteilungen`. These
messages come from the shared library and do not stop the run.

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to create position '<title>': status <code>. <reason>` | `create_positions: true`, but the position could not be created. Staff with this position are imported **without** position. | Read the reason: `403` → sync account lacks the right to manage positions; `422` → invalid title (too long, empty). Correct the title in the source or create the position in Samedis.care by hand. | Source, Samedis |
| ERROR | `Failed to create department '<title>': status <code>. <reason>` | Same for departments (`create_departments: true`). Staff are imported **without** department. | As above; also check code/cost centre in the source for invalid values. | Source, Samedis |
| ERROR | `Failed to create <position/department> '<title>': the request was accepted but the response carried no id.` | Server-side anomaly; the record may exist anyway. | Check in Samedis.care whether the record exists; the next run finds it by title. If it repeats, contact Samedis support. | Samedis |
| WARN | `Failed to update department '<title>' (id='<id>'): status <code>. <reason>` | An existing department could not be updated (active flag, cost centre). It is still assigned. | Check permissions and the cost centre/code value in the source. | Source, Samedis |
| INFO | `Test mode: would create position '<title>'.` / `… department …` | Only in test mode: would be created in a real run. | Check whether the title is spelled correctly. A typo in the source creates a duplicate. | Source |

> With `create_positions` / `create_departments` set to `false`, a title that does not exist
> in Samedis.care is **silently** left out (no log line). If staff lack their position or
> department, compare the spelling in the source with Samedis.care (for departments
> also the department code).

## 4. Skipped staff records (INFO, `SKIP:`)

These are pure source data errors. The record is not created or updated; all other
records are processed normally. Fix the record in the source; the next run imports it.

| Level | Message | Meaning / effect | Check and fix | Where to fix |
| --- | --- | --- | --- | --- |
| INFO | `SKIP: Missing EmployeeNo for "<last name>".` | Column `Mitarbeiternr.` is empty. The personnel number is the key in Samedis.care, so the record is skipped. | Fill in the personnel number. LDAP: check that the mapped attribute (e.g. `employeeID`) is set on the account; or exclude service/test accounts via `filter`. | Source |
| INFO | `SKIP: No or invalid join date for "<last name>": <value>` | `Beitritt am` is empty or not a date. | Enter a valid date, preferably `dd.MM.yyyy` or ISO `yyyy-MM-dd`. Excel: format the cell as date, not text. LDAP: falls back to `whenCreated`; check the mapped attribute. | Source |
| INFO | `SKIP: Invalid left date for "<last name>": <value>` | `Austritt am` is filled but not a date (e.g. `-`, `n/a`, `unbefristet`). | Leave the field **empty** for active staff, otherwise enter a valid date. | Source |
| INFO | `SKIP: Left date <left> is before join date <join> for "<last name>".` | Leaving date earlier than joining date — typical for re-entries where only the join date was updated. | Correct the dates; for a re-entry clear the old leaving date. SAP: check the consolidation (latest entry per personnel number). | Source |
| INFO | `SKIP: Left date <left>, please leave this field blank instead of using dates far in the future for "<last name>".` | Leaving date more than 10 years in the future (placeholder like `31.12.9999`). | Leave the field empty instead of using a placeholder date. | Source |

Related `INFO` lines that are **not** errors but worth knowing:

- `Reactivation detected for EmployeeNo <no>: clearing left, …` — LDAP account enabled again; the leaving date in Samedis.care is cleared.
- `Empty left for EmployeeNo <no>: clearing remote left='<date>'.` — the source no longer has a leaving date; Samedis.care follows. If that is wrong, the leaving date is missing in the source.

## 5. What the log does not show

- **Failed staff create/update.** A rejected `POST`/`PUT` on a staff record is logged only
  at `DEBUG` (`Status Code: 4xx …`) and still counts as created/updated in the summary line.
  If staff are missing in Samedis.care, run once with `logging.level: 2` and search for
  `Status Code: 4` / `Status Code: 5`. The payload sent for that record is logged at
  `DEBUG` just before; check its values (e-mail, mobile number, dates) in the source.
- **Duplicate personnel numbers in the source.** Two source rows with the same
  `Mitarbeiternr.` update the same Samedis.care record one after another; the last row wins.
  Check the source for duplicates.
