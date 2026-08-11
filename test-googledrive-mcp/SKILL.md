---
name: test-googledrive-mcp
description: Execute end-to-end Verification & Smoke Testing on local repository or published NPM versions of @hydrochlorix/googledrive-mcp-server.
---
Goal:
Execute end-to-end Verification & Smoke Testing on `@hydrochlorix/googledrive-mcp-server`. Prompt the user to select the target scope (Local Repository vs. Published NPM Version). If NPM Version is selected, allow the user to select or specify the version to test (e.g. specific version, latest, or all published versions). The agent MUST directly invoke registered MCP tools (no custom runner scripts) configured against the chosen target. A successful test is strictly determined by the successful creation/verification of timestamped directories and the end-to-end lifecycle of uploading and downloading a specific test file. If tests fail, perform local debugging to pinpoint the root cause, revert temporary changes, and report or create a GitHub Issue if needed.

Workflow:
1. Target Selection Prompt:
   - Ask the user (via `ask_question` or user response) to select the test target:
     * **Local Repository**: Test current workspace codebase (`npx tsx src/index.ts` or local build).
     * **NPM Version**: Ask the user to specify which NPM version to test (e.g. specific version `2.3.3`, `latest`, or `all` published versions).
2. Target Configuration & Environment Setup:
   - If **Local Repository**:
     * Configure `.agents/mcp_config.json` to point to the local workspace server (`npx tsx src/index.ts`).
   - If **NPM Version**:
     * Fetch published versions from NPM registry.
     * Configure `.agents/mcp_config.json` to target `npx -y @hydrochlorix/googledrive-mcp-server@<specified_version>` (or loop through specified versions if `all`).
3. Direct Tool Test Execution:
   - Run Smoke Test Suite via Native Direct Tool Calls (Strict Sequential Order):
     * Test 1 (`drive_create_folder`): Directly invoke the tool to create a folder. The name MUST strictly follow the format: `<target>-<timestamp>` (e.g., `local-1715900000` or `v2.3.3-1715900000`).
     * Test 2 (`drive_list_files`): Directly invoke the tool to fetch recent items. VERIFICATION: Assert that the newly created `<target>-<timestamp>` folder exists in the returned list.
     * Test 3 (`drive_upload_text_file`): Directly invoke the tool to upload a text file. The file name MUST strictly follow the format: `hello-<timestamp>.txt`. Observe Personal Drive storage quota limits gracefully. **Crucial:** Note the `fileId` returned in the successful response.
     * Test 4 (`drive_download_file`): Using the exact `fileId` obtained from Test 3, directly invoke the tool to download `hello-<timestamp>.txt`. Verify successful downloading and automatic local destination directory creation.
     * Test 5 (`drive_download_file_from_url`): Directly invoke the tool to download from an external URL. Verify it handles valid URLs or gracefully handles expected errors for invalid/non-existent URLs.
   - Readonly Mode Verification:
     * Restart/configure the server with `GOOGLE_DRIVE_MODE=readonly` in the environment.
     * Verify that write tools (`drive_create_folder`, `drive_upload_text_file`) are NOT available.
     * Verify that read tools (`drive_list_files`, `drive_download_file`, `drive_download_file_from_url`) are still available.
   - Audit Dashboard UI & Tool Filter Impact Verification:
     * Verify that all tools (including `drive_download_file_from_url`) are present in the Audit Dashboard UI (`src/audit/ui.ts`) tool filter options.
     * Query/check the dashboard audit API (`/api/audit/logs`) to ensure tool invocations are captured and filterable in the SPA Dashboard UI.
4. Debugging & Issue Reporting (On Failure):
   - Inspect error messages, response objects, and stack traces resulting from tool execution failure.
   - Edit local codebase files temporarily to debug and identify the exact root cause.
   - Immediately revert all local code modifications to keep the repository state clean.
   - 🛡️ DATA REDACTION (CRITICAL): Aggressively scrub all execution logs, especially `GaxiosError` outputs. You MUST search for and replace any `refresh_token`, `client_id`, `access_token`, and email addresses with `[REDACTED]` before drafting the bug report.
   - Run `gh issue create --repo HydroChlorix/googledrive-mcp-server` to automatically report findings using ONLY the safely redacted logs.
5. Final Summary & Release Readiness Assessment:
   - Compile a status matrix for all tested targets/versions, specifically noting if the end-to-end flow (folder creation, file upload, and specific file download) was successfully verified.
   - Perform Release Readiness Check (for Local Repository target): verify `git status` (clean), `npm test` (all tests pass), `npm run lint` (0 errors), and `npm run build` (build succeeds).
   - State explicitly whether the codebase is **Ready for Release (READY / NOT READY)** along with any blocking items.

Context:
- Target Package: `@hydrochlorix/googledrive-mcp-server`
- Target GitHub Repository: `HydroChlorix/googledrive-mcp-server`
- Authentication: Local `gcloud` ADC configured with Service Account Impersonation (Keyless Authentication).
- GitHub Credentials: `gh` CLI is pre-authenticated on the host environment.

Condition:
- 🚫 MANDATORY DIRECT TOOL CALLING: Do NOT write Python or Bash scripts to execute or simulate MCP tool calls. You MUST call the tools directly within agent turns.
- ⚙️ DYNAMIC CONFIG UPDATE: Configure target server connection based on user's selection (Local repo vs. specified NPM package version).
- 🚫 STRICTLY NO GIT COMMIT / NO PUSH: Do NOT commit or push local debugging changes under any circumstances.
- 🔄 ALWAYS REVERT CODE: Revert local codebase edits back to clean status immediately after debugging.
- 📌 ISSUE REPORTING ONLY: Post bug reports, RCA, and code fixes exclusively via GitHub Issues on `HydroChlorix/googledrive-mcp-server`.
- 🔒 STRICT DATA SANITIZATION: You must never expose Google Cloud credentials. Inspect all raw outputs and ensure zero tokens or client IDs are included in the GitHub issue body.

Output:
1. Native MCP Tool Call Executions: Direct invocation results logged for each test step per target/version.
2. Created GitHub Issues: For failing tests, open an issue on `HydroChlorix/googledrive-mcp-server` containing:
   - Target Version / Local Repository Commit
   - Redacted Error Logs & Tool Output Stack Traces (Ensure no tokens are present)
   - Root Cause Analysis (RCA) from local code debugging
   - Suggested Fix / Code Snippet
3. Summary Matrix Table & Release Readiness:
   - Markdown table summarizing test results across targets: `| Target | E2E Flow Verified (Folder & File) | Status (PASS/FAIL) | Issue URL | Notes |`
   - **Release Readiness Verdict**: Clearly state **Ready for Release: YES / NO** with verification checklist results (`git status`, `npm test`, `npm run lint`, `npm run build`).
