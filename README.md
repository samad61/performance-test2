# performance-test2: BlazeMeter CSV file rotation

Each performance test run uses a **different CSV test data file** stored in BlazeMeter.
A file that a test used successfully is **deleted from BlazeMeter**. A file from a failed run is **kept for troubleshooting**.
All of this runs in GitHub Actions with Python. There is no Groovy or JSR223 code.

## How one run works

```
 Run workflow ──► select ──► test ──► finish ──► log + email
```

1. **select**: `scripts/blazemeter_pool.py select` lists the CSV files in the BlazeMeter shared folder (the "pool").
   - It takes the first **unused** file in name order (`users_001.csv`, `users_002.csv`, … `users_010.csv`).
   - It downloads that file and writes it as `data/selected_users.csv`.
   - The file is checked before use. It must have a header line and at least as many data lines as `concurrency` in the config. It may use comma or semicolon separators, with or without a UTF-8 BOM.
2. **test**: Taurus (bzt) runs `jmeter/performance-test.jmx`.
   - In cloud runs, `data/selected_users.csv` is uploaded to every BlazeMeter engine.
   - Every thread reads that one file through the CSV Data Set Config (sharing mode "All threads").
   - The BlazeMeter report is named `performance-test2_<csv file name>`, so each report shows which data it used.
3. **finish**:
   | Test result | What happens to the CSV file |
   |---|---|
   | success | deleted from BlazeMeter (`POST /folders/{id}/delete-file`) |
   | failure (errors, pass/fail criteria, setup failure) | **kept** in BlazeMeter and set aside: later runs skip it |
   | cancelled / timed out | **kept** and set aside |
   | success, but the delete call fails | kept, marked "consumed, not deleted", never used again (delete it by hand) |
4. **log + email**:
   - One line is added to `logs/csv-rotation-log.csv` and committed together with `data/csv-state.json`.
   - The result email shows the file, the test status, the file action, the files left and the BlazeMeter report link.

**No unused file left:** no test runs and the job fails with *"Rotation stopped: no unused CSV file left…"*. A log line is written and a "Rotation stopped" email is sent.

**Running low:** when `PTEST_POOL_LOW` or fewer unused files remain (default 2), the result email warns you to upload more.

**No double use:** `concurrency: performance-test2-csv-pool` lets only one run at a time select and use a file. A second run waits for the first to finish. GitHub keeps only one waiting run per group, so a third run started while one is already waiting replaces it.

## Repository layout

```
.github/workflows/orchestrator.yml   the workflow (Run workflow, or called by your existing workflow)
config/test-config.yml               Taurus config: load profile, BlazeMeter test/project, pass/fail
jmeter/performance-test.jmx          JMeter script (CSV Data Set Config reads users_file)
scripts/blazemeter_pool.py           list / select / finish / upload / release
scripts/notify.py                    emails (result, rotation stopped, unusable file)
data/csv-state.json                  files set aside or not deleted   (committed by the workflow)
logs/csv-rotation-log.csv            execution log                    (committed by the workflow)
data/selected_users.csv              written each run, never committed (.gitignore)
```

## One-time setup

### 1. BlazeMeter
1. In the workspace that runs the performance-test2 test, create a **shared folder**, for example `PT2-CSV-POOL`.
   - Its files must be deletable.
2. Upload the CSV files.
   - Give them names that sort in the order you want them used: `users_001.csv`, `users_002.csv`, …
   - Each file needs the same header line, for example `USERNAME,PASSWORD`.
   - Each file needs at least `concurrency` data lines.
3. Note the folder ID, which you can get from the API:
   ```
   curl --user "$KEY_ID:$KEY_SECRET" "https://a.blazemeter.com/api/v4/folders?workspaceId=<workspace id>"
   ```
   Instead of the folder ID, you can set the workspace ID and the folder name (see below).

You can also upload from your computer with the script (it uses the same API key):
```
export BZM_API_KEY_ID=... BZM_API_KEY_SECRET=... BZM_POOL_FOLDER_ID=...
python3 scripts/blazemeter_pool.py upload users_011.csv users_012.csv
python3 scripts/blazemeter_pool.py list
```

### 2. GitHub: Settings → Secrets and variables → Actions
| Kind | Name | Value |
|---|---|---|
| secret | `BLAZEMETER_API_KEY_ID` | BlazeMeter API key ID |
| secret | `BLAZEMETER_API_KEY_SECRET` | BlazeMeter API key secret |
| variable | `BZM_POOL_FOLDER_ID` | shared folder ID, **or** set both: |
| variable | `BZM_WORKSPACE_ID` + `BZM_POOL_FOLDER_NAME` | workspace ID and folder name |
| variable | `BZM_POOL_PATTERN` | optional, default `*.csv` (e.g. `users_*.csv`) |
| variable | `PTEST_POOL_LOW` | optional, default `2` |
| variable | `PTEST_SMTP_HOST` / `PTEST_SMTP_PORT` | `smtp.gmail.com` / `587` |
| variable | `PTEST_MAIL_FROM` / `PTEST_MAIL_TO` | your Gmail address / recipients, comma separated |
| secret | `PTEST_SMTP_USERNAME` / `PTEST_SMTP_PASSWORD` | Gmail address / Google **app password** |

Never put the API key in `config/test-config.yml`. The workflow writes it into a temporary file that is deleted after the test.

### 3. Config and JMX
- `config/test-config.yml`: set `modules.cloud.project` and `modules.blazemeter.project` to your BlazeMeter project ID, plus `host`, `concurrency`, `locations` and the pass/fail criteria.
- If you use your own `.jmx`, the CSV Data Set Config needs these settings:

| Field | Value |
|---|---|
| Filename | `${__P(users_file,selected_users.csv)}` |
| Variable Names | empty (names come from the header line) |
| Ignore first line | False |
| Recycle on EOF | True |
| Stop thread on EOF | False |
| Sharing mode | All threads |

## Running

- **By hand:** Actions → *Performance Test Orchestrator (CSV pool)* → Run workflow. The workflow file must be on the default branch for the button to appear.
- **From the existing PERFORMANCE-TEST2 workflow:** add a job that calls this one.
  ```yaml
  jobs:
    performance-test:
      uses: ./.github/workflows/orchestrator.yml
      with:
        provisioning: cloud
        build_no: "${{ github.run_number }}"
      secrets: inherit
  ```
  The calling workflow needs `permissions: contents: write` so the log can be committed.

Inputs:
- `provisioning`: `cloud` (BlazeMeter engines) or `local` (the GitHub runner, reports to BlazeMeter).
- `build_no`: shown in the log.
- `release_file`: put a set-aside file back into the rotation before this run.

## After a failed run
- The file stays in BlazeMeter, and `data/csv-state.json` lists it under `set_aside` with the run ID.
- Open the BlazeMeter report from the email or the log to investigate.
- To reuse the file, run the workflow with `release_file: users_002.csv`.
- If the file is no longer needed, delete it in BlazeMeter. The next run removes it from the state by itself.

## Execution log
`logs/csv-rotation-log.csv` has these columns:

```
timestamp_utc, application, run_id, build, csv_file, rows, test_status, file_action,
remaining_unused, report_url, run_url, note
```

Example:

```
1  users_001.csv  success    deleted from BlazeMeter              left 3
2  users_002.csv  failure    retained in BlazeMeter (set aside)   left 2
3  users_003.csv  success    deleted from BlazeMeter              left 1
5  -              not run    none (rotation stopped)              left 0
```
