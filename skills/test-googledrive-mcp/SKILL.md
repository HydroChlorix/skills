---
name: test-googledrive-mcp
description: Execute unified verification and testing for Core MCP Drive APIs, Audit Dashboard UI, Operation Logger, REST/SSE APIs, CLI Token Generator, or the Full Suite on a selected NPM package version or GitHub release/tag of @hydrochlorix/googledrive-mcp-server.
---

Goal:
Execute comprehensive automated verification and health testing on `@hydrochlorix/googledrive-mcp-server`. Supports targeting Core Drive APIs, Audit & Governance Dashboard, Operation Logger & Crash Reporter, or the Full Verification Suite (`npm run test:all`).

## Source Repository

Canonical repository:
https://github.com/HydroChlorix/googledrive-mcp-server

Default branch: `main`

When the user asks to update this skill:

1. Load the relevant source files from the canonical repository.
2. Check the requested branch, tag, or release; use `main` when none is specified.
3. Compare the repository's current commands, test scopes, and configuration with this skill.
4. Update this skill while preserving its version-selection and verification requirements.
5. Report the source ref and the changes applied.

Workflow:

0. Data Source and Version Selection (Required Before Testing):
   - Ask exactly: `Please select the Data Source for testing: [NPM / Github]`.
   - Wait for `NPM` or `Github`. Continue only after receiving a valid selection.
   - For **NPM**:
     * Run `npm view @hydrochlorix/googledrive-mcp-server versions --json`.
     * Show the returned versions and wait for the user to select one or enter a version explicitly.
     * Verify the exact selection with `npm view @hydrochlorix/googledrive-mcp-server@<version> version`.
     * Install the exact version with `npm install @hydrochlorix/googledrive-mcp-server@<version>`.
     * Use only the installed package. Skip steps 1 and 2, then continue at step 3.
   - For **Github**:
     * Verify GitHub CLI authentication with `gh auth status`.
     * Run `gh release list --repo HydroChlorix/googledrive-mcp-server --limit 100` and `gh api repos/HydroChlorix/googledrive-mcp-server/tags --paginate --jq '.[].name'`.
     * Show the combined release/tag names and wait for the user to select one or enter a version explicitly. Preserve any `v` prefix.
     * Verify a release with `gh release view <version> --repo HydroChlorix/googledrive-mcp-server`; for a tag-only version, verify with `gh api repos/HydroChlorix/googledrive-mcp-server/git/ref/tags/<version>`.
     * Clone into a dedicated temporary workspace with `gh repo clone HydroChlorix/googledrive-mcp-server <temporary-workdir>` and run `git -C <temporary-workdir> checkout <version>`.
     * Run `npm install` and `npm run build` in the checked-out workspace before starting the server.
     * Ask the user to select the test scope (`all`, `core`, `dashboard`, or `logger`), then continue at step 1.
   - If any CLI lookup, authentication, version verification, clone, checkout, install, or build fails, report the failure and wait for a corrected selection or environment. Do not start testing.

   MCP server configuration (required before step 3):
   - Ask the user for `GOOGLE_DRIVE_SHARED_DRIVE_ID`. Accept `GOOGLE_DRIVE_ROOT_FOLDER_ID` as optional; omit that key when no root folder is requested.
   - For NPM, prepare:
     ```json
     {
       "mcpServers": {
         "googledrive": {
           "command": "npx",
           "args": ["-y", "@hydrochlorix/googledrive-mcp-server@<verified-version>"],
           "env": {
             "GOOGLE_DRIVE_SHARED_DRIVE_ID": "<YOUR_SHARED_DRIVE_ID>",
             "GOOGLE_DRIVE_ROOT_FOLDER_ID": "<OPTIONAL_ROOT_FOLDER_ID>"
           }
         }
       }
     }
     ```
   - For GitHub, prepare:
     ```json
     {
       "mcpServers": {
         "googledrive": {
           "command": "node",
           "args": ["dist/server.mjs"],
           "cwd": "<CHECKED_OUT_WORKSPACE>",
           "env": {
             "GOOGLE_DRIVE_SHARED_DRIVE_ID": "<YOUR_SHARED_DRIVE_ID>",
             "GOOGLE_DRIVE_ROOT_FOLDER_ID": "<OPTIONAL_ROOT_FOLDER_ID>"
           }
         }
       }
     }
     ```
   - Confirm the selected source/version, required shared-drive ID, optional root-folder ID, launch command, and workspace. Start E2E only after the MCP server starts successfully with this configuration.

1. Target Scope Selection:
   - Determine target scope from prompt parameters (`all` [default], `core`, `dashboard`, or `logger`):
     * **Full Suite (`all`)**: Runs `npm run test:all` (Lint, Build, Unit/Integration tests, Audit Dashboard, Operation Logger, & CLI tests).
     * **Core MCP (`core`)**: Runs `npm test` and native tool calls (`drive_list_files`, `drive_upload_text_file`, `drive_download_file`).
     * **Audit Dashboard (`dashboard`)**: Runs `npm run test:dashboard` (REST/SSE APIs, Web UI HTML, Bearer Auth, `--gen-token` CLI).
     * **Operation Logger (`logger`)**: Runs `tests/operationLogger.test.ts` (NDJSON logging, dual output to `stderr`, crash reporting, and secret sanitization).

2. Automated Test Suite Execution:
   - Run `npm run test:all` (or specific sub-suite).
   - Verify CLI Token Generator via `node dist/server.mjs --gen-token` (assert exit 0 and 64-char hex token).
   - Assert all tests in Vitest pass (0 failures).

3. Direct Tool & E2E Verification (When Testing Core MCP Direct Calls):
   - Perform sequential native tool verification:
     * `drive_create_folder`: Create folder `<target>-<timestamp>`.
     * `drive_list_files`: Assert created folder is listed.
     * `drive_upload_text_file`: Upload `hello-<timestamp>.txt` and capture `fileId`.
     * `drive_download_file`: Download file using captured `fileId`.
     * `drive_download_file_from_url`: Verify external URL downloading.
   - Readonly Mode: Test `GOOGLE_DRIVE_MODE=readonly` (write tools forbidden, read tools allowed).

4. Operation Logger & Sanitization Verification:
   - File Existence: Assert `~/.mcp/logs/operation.log` is created.
   - Format Validation: Assert file entries are valid NDJSON (one JSON object per line with `timestamp`, `level`, `message`, `pid`, `hostname`).
   - Secret Redaction: Verify raw OAuth error payloads (`invalid_grant`, `invalid_rapt`, tokens) are sanitized into clean summaries and safe `hint` remediation steps.

5. Audit Dashboard & Security Verification:
   - SPA Web UI (`GET /`): HTTP 200 OK.
   - Security Enforcement: HTTP 401 Unauthorized on unauthenticated or invalid token requests.
   - Authorized REST APIs: HTTP 200 OK for `GET /api/audit/logs` and `GET /api/audit/metrics`.
   - Real-Time SSE Stream: HTTP 200 OK for `GET /api/audit/stream?token=<TOKEN>`.

6. Final Summary Matrix & Readiness Verdict:
   - Output test results matrix:

| Sub-System / Component | Test Suite / Target Route | Status | Details |
| --- | --- | --- | --- |
| Code Quality & Lint | `npm run lint` | PASS / FAIL | Biome & Markdownlint passed |
| Production Build | `npm run build` | PASS / FAIL | Vite bundle dist/server.mjs built |
| Core Unit/Integration | `npm test` | PASS / FAIL | Vitest test suite passed |
| Operation Logger | `tests/operationLogger.test.ts` | PASS / FAIL | NDJSON logging & secret sanitization verified |
| Audit Dashboard APIs | `npm run test:dashboard` | PASS / FAIL | REST endpoints & SSE stream verified |
| CLI Token Generator | `--gen-token` | PASS / FAIL | 64-char hex token generated |
| Direct Tool E2E Flow | `drive_*` tools | PASS / FAIL | End-to-end folder/file lifecycle |

   - State **Ready for Release: READY** only when every applicable check passes; otherwise state **Ready for Release: NOT READY** and identify each failed or skipped check.
