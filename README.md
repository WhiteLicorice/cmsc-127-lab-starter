# CMSC 127 Lab Starter

This folder holds your group's database work for the semester.

## Quick Start

The steps below run the Lab 1 checks. They run in this folder, in one shell
window. On Windows, that window is Git Bash, the shell that comes with Git for
Windows. Keep the same window for every step. The environment and the URL
belong to the window that holds them.

### Before You Start

Each line gives one requirement, why the checks need it, and how to check it.
Skip a line when the check passes. A failed check states its repair on the same
line.

- Git, which fetches the runner on the first run. Check it with
  `git --version`. If the command is missing, install Git from
  <https://git-scm.com/downloads>.
- PostgreSQL 18, the database server that holds your tables. The runner creates
  a scratch database on it. Start the server before you run the checks. Check it
  with `pg_isready -h 127.0.0.1`. If your server uses another port, add `-p` and
  that number. The reply is `accepting connections`. If the command is missing,
  add the PostgreSQL `bin` folder to `PATH`. The database doctor reads the server
  version and fails when the server isn't version 18.
- Python 3.15.x, which runs the runner and your code. The doctors and the Block 1
  checker accept the 3.15 series and reject a later series, such as 3.16. On
  Windows, check it with `py -3.15 --version`. On macOS and Linux, check it with
  `python3.15 --version`. The reply starts with `Python 3.15`. If the command is
  missing or the reply shows another version, install Python 3.15 the way
  Block 1, Part 3 shows. On Windows, run `pymanager install 3.15`. On macOS,
  take the installer from
  <https://www.python.org/downloads/release/python-3152/>. The file is named
  `python-3.15.2-macos11.pkg`. When it finishes, open
  `/Applications/Python 3.15/` and double-click **Install Certificates.command**.
  On Linux, run `uv python install 3.15.2`. Step 1 uses `py -3.15` on Windows and
  `python3.15` on macOS and Linux to create the environment. After step 2
  activates it, `python -c "import sys; print(sys.executable)"`
  prints the path of the interpreter `python` runs. The path sits inside
  `.venv`. If the path sits elsewhere, the environment isn't active. Rerun the
  activation command from step 2.
- Pyright 1.1.414, which type-checks your Python. It installs with the Python
  packages from `requirements.txt`. After step 3, check it with
  `pyright --version`. The reply starts with `pyright 1.1.414`. If the check
  fails, activate the environment and run
  `python -m pip install -r requirements.txt` again.

### Steps

1. Create the Python environment. On Windows, run `py -3.15 -m venv .venv`. On
   macOS and Linux, run `python3.15 -m venv .venv`. Skip this step when the
   folder already holds `.venv`.
2. Activate it. Run `source .venv/Scripts/activate`. On macOS and Linux, run
   `source .venv/bin/activate`.
3. Install the Python packages into the environment. Run
   `python -m pip install -r requirements.txt`. The file holds the PostgreSQL
   driver, Pyright, and the Node.js that Pyright runs on.
4. Set the database URL. Run
   `export CMSC127_DATABASE_URL='postgresql://your_user:your_password@127.0.0.1:5432/your_database'`.
   Replace `your_user`, `your_password`, and `your_database` with your
   PostgreSQL role, its password, and your database. The password is the one
   you set for the role when you installed PostgreSQL. If the password
   contains URL punctuation, percent-encode it before putting it in the URL.
   For example, write `@` as `%40`. On macOS, the URL uses your account name
   and no password. Platform Differences gives that form. On Linux, a cluster
   can listen on another port, such as 5433. Run `sudo pg_lsclusters` to read
   the port. Put that port in the URL instead of `5432`.
5. Generate the data file. Write `answers/load.py` to read
   `registration_export.csv` and write `load.sql` in this folder. Run
   `python answers/load.py` whenever you change the loader. The checks load
   `load.sql`, so a placeholder file makes them fail on the missing tables.
6. Run the checks. Run `bash check.sh 1`. The last line reports the count when
   the run ends. The first run fails until you add your schema and data.

## The Details

The SQL that creates your schema goes in `migrations/`. A migration is a SQL
file that creates or changes the schema. `load.sql` fills those tables with rows.

Edit only `README.md`, `DESIGN.md`, `.stage`, `load.sql`, and the folders
`migrations/`, `cases/pair/`, `reports/`, `answers/`, `operations/`, `race/`,
and `variants/`. The runner compares every other file that came with this
folder with its original.

### Platform Differences

A role is a PostgreSQL user account. Set `CMSC127_DATABASE_URL` in your shell,
the window where you type commands. Use a local role that can create and drop
databases. The runner creates a separate database for each run, so your working
data stays unchanged.

The Quick Start steps are the same on every platform, except for the differences
below.

- **The environment command.** Step 1 gives the command for your platform.
- **The activation path.** Step 2 gives the command for your platform.
- **The URL form.** Windows and Linux use the `postgres` role and the password
  you set for it:

  ```bash
  export CMSC127_DATABASE_URL='postgresql://postgres:your_password@127.0.0.1:5432/your_database'
  ```

  If the password contains URL punctuation, percent-encode it before putting
  it in the URL. For example, write `@` as `%40`.

  Homebrew's PostgreSQL on macOS runs `initdb` as your own account and creates
  no `postgres` role. The URL uses your account name and no password. Run
  `whoami` to get the name:

  ```bash
  export CMSC127_DATABASE_URL='postgresql://your_user@127.0.0.1:5432/your_database'
  ```

  On Linux, a cluster can listen on another port, such as 5433. Run
  `sudo pg_lsclusters` to read the port. Put that port in the URL instead of
  `5432`.
- **The shell.** Windows uses Git Bash. macOS and Linux use the terminal your
  system provides.

Add a password to the URL only in your local shell when your server needs one.
Don't save a password in this folder.

### Run the Checks

A stage is one lab's checks plus every earlier lab's checks. The runner is the
program that runs them. Run stage 1 with `bash check.sh 1`. Run stage 2 with
`bash check.sh 2`. Stage 2 includes stage 1, so a failure in Lab 1 still fails
during Lab 2. GitHub Actions reads `.stage` at the repository root and runs the
checks through that stage. The workflow prints the stage. The starter ships
`.stage` at `1`. Change it to `2` when you start Lab 2 and `3` when you start
Lab 3, and commit the change.

The first run downloads the runner at a fixed version. Later runs use the
local copy and need no network.

A case is one check with one expected result. The runner prints one line for
each case and each invariant check. An invariant is a rule that must hold for
every correct database. The runner exits with a nonzero status when a check
fails. The runner ends with a count line.

#### Run One Case

`bash check.sh --case lab1/health` runs one case. Use it while you debug one
query. The command still creates a scratch database, a temporary database for
one run, and applies your migrations. It exits 0 when the case passes, 1 when
it fails, and 2 for a form fault or a usage error.

#### Check the Form Without a Database

`./lint` checks the form of your files. The form covers a file's name, its
headings, and the fields the checks read. The command reads the case
manifests, `.stage`, the protected files, the `DESIGN.md` headings, the
migration names, and the files each stage requires. It needs no database and
prints no expected answer.

`./lint` exits 0 when the form is clean and 1 when it finds a fault. Each fault
gives the file, the line where one exists, and the change to make. `bash
check.sh` runs the same checks first and prints them under a `== form ==`
heading. Read that heading first when it appears. Each line under it gives the
file and the change. The fault can be a typing mistake, a missing file, or a
changed protected file.

#### Test the Runner

`bash check.sh --self-test` tests the runner itself. It uses a separate scratch
database and doesn't check your schema. It prints the test output and exits
with the test result.

### Migrations and Data

Put schema changes in `migrations/`. Use the filename form
`NNNN_lowercase_description.sql`, such as `0001_create_observer.sql`. Start at
`0001` and don't skip a number. The runner applies the files in filename order
to a new database. A missing number stops the run. The runner can't tell
whether the missing file changes the schema.

Put the data in `load.sql`. The runner calls `./run prepare` after it applies
the migrations. The command runs this SQL file without changing your source
files.

`./run` is the command script in this folder. The runner calls `./run prepare`,
`./run dump`, `./run restore`, or `./run path/to/query.sql`. A report name runs
`reports/<name>.sql`, so `./run room_assignments` runs
`reports/room_assignments.sql`. The connection helper runs one SQL file and
prints its columns and rows as JSON.

### Lab 3 Operations

Set `CMSC127_REGISTRAR_DATABASE_URL` for enrollment. Set
`CMSC127_CASHIER_DATABASE_URL` for payments. Each login role must belong to the
matching `registrar` or `cashier` group role.

Run `./run enroll STUDENT_ID SECTION_ID YYYY-MM-DD` to enroll a student. Run
`./run payment STUDENT_ID TERM NUMBER AMOUNT YYYY-MM-DD RECEIPT_CODE` to record
a payment. Both operations use parameterized SQL and a transaction.

Run `bash check.sh 3 --case lab3/race-driver` to compare the unsafe and safe
enrollment schedules. The check creates the scratch database the race needs. To
run the driver directly, create a scratch database whose name starts with
`cmsc127_race_`. Apply your migrations and `load.sql`. Point
`CMSC127_DATABASE_URL` at it. Run `./run race`.

Set `CMSC127_BACKUP_FILE` to a file path. Run `./run dump` to save a custom
format database dump. Run `./run restore` to refresh the database
`CMSC127_DATABASE_URL` points at. `--clean` drops and recreates the objects the
dump holds. A table you added after the dump stays. A dump holds database
objects, rows, and grant statements. It doesn't hold role definitions,
memberships, tablespace definitions, or cluster settings. The archive holds
database-level settings, but `./run restore` refreshes the database you already
have, so it doesn't apply them. `pg_restore --create` recreates the database
from the archive and applies them. For archive formats `pg_dump` ignores
`--create`. PostgreSQL supports `pg_dump --create` for plain SQL. The plain
SQL route in `RESTORE.md` omits it. A plain SQL restore keeps the target
database's settings.

When `./run restore` fails because a newer object depends on an archived one,
the database stays unchanged. Restore the archive into an empty database
instead. This route reads the dump you already made at `CMSC127_BACKUP_FILE`.
The block below is the Windows (Git Bash) form.

```bash
set -euo pipefail
export PATH="/c/Program Files/PostgreSQL/18/bin:$PATH"
export PGPASSWORD='your-password'
DB=your_database
ARCHIVE="$CMSC127_BACKUP_FILE"
CONN=(-h 127.0.0.1 -p 5432 -U postgres -w)

dropdb "${CONN[@]}" --if-exists --force "$DB"
createdb "${CONN[@]}" "$DB"
pg_restore "${CONN[@]}" --no-owner --dbname "$DB" "$ARCHIVE"
```

On macOS, change the block in three steps:

1. Replace the `PATH` line with
   `export PATH="$(brew --prefix postgresql@18)/bin:$PATH"`.
2. Delete the `PGPASSWORD` line. Homebrew's PostgreSQL creates no `postgres`
   role. It uses your account name and no password.
3. Change `CONN` to `CONN=(-h 127.0.0.1 -p 5432 -U "$(whoami)" -w)`.

On Linux, change the block in two steps:

1. Replace the `PATH` line with
   `export PATH="/usr/lib/postgresql/18/bin:$PATH"`.
2. Read the port from the port column of `sudo pg_lsclusters`. The cluster
   listens on 5432, or on a later port such as 5433 when another cluster
   already holds 5432. Replace `5432` in `CONN` with that port.

Run the count query in `answers/rows.sql` after the restore. A dependent table
doesn't block this route. The new database starts empty.

Write the two No-SQL responses in `answers/nosql.md` under its headings. The
check confirms that both sections contain text. It doesn't grade the answers.

### Cases and Results

The runner reads `cases/manifest.json`, each
`cases/published/<lab>/manifest.json`, and `cases/pair/manifest.json`. Each
manifest lists its cases, stages, groups, and kinds. Each case needs an
`.expected` JSON file. A case may specify its expected file with `expected_file`
when the file sits elsewhere. An optional `.exit` file holds its expected exit
status. Every case file must appear in a manifest.

Add your own cases in `cases/pair/manifest.json`. Use the same fields. A case
body and its expected file stay inside `cases/pair/`. A report case points to
its query in `reports/`. The starter holds each lab's published files under
`cases/published/<lab>/`. Keep those files unchanged. Your group manifest stays
yours.

A minimal group manifest:

```json
{
  "version": 1,
  "cases": [
    {
      "id": "pair/observers",
      "stage": 1,
      "group": "Query Correctness",
      "kind": "query",
      "file": "cases/pair/observers.sql"
    }
  ]
}
```

The case file holds one SQL statement or one command. The expected file holds a
`columns` list and a `rows` list:

```json
{"columns": ["observer_id", "observer_name"], "rows": [[1, "Ada"], [2, null]]}
```

The runner compares the result with that object. Use JSON `null` for SQL
`NULL`. Numbers compare by value, so `1`, `1.0`, and `1.00` match. Column names
and their order must match. Row order must match unless the manifest sets
`ordered` to `false`. Set `ordered` to `false` when the result has no required
row order. The runner compares duplicate rows too.

The runner supports ten case kinds:

| Kind | What it checks |
|:--|:--|
| `output` | The JSON from `./run`. |
| `schema` | The ERD against the live schema. |
| `reject` | That SQL fails. |
| `allow` | That SQL succeeds under a named role, then rolls it back. |
| `state` | The rows after an operation. |
| `race` | Ordered steps on two sessions, each one an open connection to the database. |
| `query` | A SQL file, run directly. |
| `document` | The structure of a Markdown file. |
| `report` | Runs the report SQL file the JSON body specifies and compares its rows. |
| `view` | That a report reads a required view, proven from the catalog. |

A `report` case executes its report file as SQL, so PostgreSQL produces the
rows. For example, `reports/room_assignments.sql` runs as SQL. The published
`lab3/restore-state` case uses the `state` kind for the backup round trip. The
runner records every table row. It calls `./run dump` (or `./run backup`),
empties the tables, calls `./run restore`, and compares the rows with the
recorded rows.

A skipped check prints `SKIP` with a reason. A skip enters the total but never
counts as a pass. A form fault stops the run before it creates a database. The
runner reports the file and, when the fault sits inside a JSON value, the line
and column. It exits with status 2. The form check covers the manifest and each
expected result. It also covers each state or race body and each invariant's
required fields.

The result file `.cmsc127/last-run.json` holds every case result, with its
status, expected value, actual value, and differences.

### Invariant Checks

After the cases, the runner checks each invariant. The checks are:

- **Normal form.** A rule says that one column determines another, such as a
  supplier determining its city. The runner reads the catalog, PostgreSQL's own
  description of the tables, and confirms that a key enforces each rule.
- **Required features.** For a report file, the runner removes comments and
  quoted strings from the file and searches the remaining text for a named
  feature. For `NULL` handling only, it also searches the views the report
  reads. A missing feature prints a warning and doesn't fail the check. For a
  required view, the runner checks that the view exists in the catalog and
  that a migration created it.
- **Index.** An index lets PostgreSQL find rows without reading every row. A
  migration must create the required one.
- **Protected files.** Every file outside the writable paths matches its
  original. A new tracked file, or a new untracked file that Git doesn't
  ignore, fails when it sits outside those paths. An ignored generated file,
  such as `.venv/` or `.cmsc127/last-run.json`, doesn't.
- **Written sections.** Each required section must hold text.
- **Type checking.** Your Python must pass strict Pyright.
- **Contribution.** The runner prints a table of commits and changed lines by
  member and week.

The runner prints each result, a count for each group, and one final count.
The block below is captured from one `bash check.sh` run on this starter at
runner tag `v1.40`. Cut from the block: the contribution table at the top, the
`Result file:` line, the other `FAIL` lines, and the other group lines:

```
PASS lab1/health
FAIL lab1/reject-duplicate
  SQLSTATE differs: expected '23505', actual '42P01'. Change the statement so it fails with the expected SQLSTATE.
  the statement failed before it reached a constraint: a table or column does not exist. Check the names in the case file and the migration that creates them.
  expected: {"sqlstate": "23505"}
  actual:   {"sqlstate": "42P01"}
PASS protected-files
PASS pyright
INFO contribution-record
Group Lab 1: 1 passed, 0 failed
== result ==
3/19 checks passed, 16 failed, 0 skipped, 0 warnings; Pyright: 0 errors
Stage 1: 3/19 passed
```

A `PASS` line means the result matched. A `FAIL` line shows the difference and
the expected and actual values. A `SKIP` line gives a reason. A skip enters the
total but never counts as a pass. The `Pyright` part of the count line reports
the type-check result.

### Write the ERD

An entity-relationship diagram (ERD) shows tables and their relationships.
Write the ERD block in `cases/pair/erd.md`. The runner compares that block with
your schema. It checks table names, column names, primary keys, foreign keys,
and the tables at each end of a relationship. A primary key identifies a row. A
foreign key refers to a row in another table. Copy the finished block into the
ERD block in this README so this page and your defense show the same diagram.

The block below shows how one diagram is laid out.

```mermaid
erDiagram
    observer ||--o{ session : fk_session_observer_id
    session ||--o{ sighting : fk_sighting_session_id
    target ||--o{ sighting : fk_sighting_target_id

    observer {
        int observer_id PK
        string observer_name
    }
    session {
        int session_id PK
        int observer_id FK
        date observed_on
    }
    target {
        int target_id PK
        string target_name
    }
    sighting {
        int session_id PK, FK
        int target_id PK, FK
    }
```
