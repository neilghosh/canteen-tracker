# Canteen Tracker

## Commands

- Start: `npm start` (http://localhost:3000)
- Test: `npm test` (`node --test`)

## Architecture & Patterns

- **Zero-dependency ESM**: Uses `"type": "module"` with Node built-ins (`node:http`, `node:test`, `node:assert/strict`) and no external npm packages.
- **Testable server export**: `server.js` exports `createApp()` (returning an `http.Server`) and only calls `.listen()` when executed directly, so tests can bind to ephemeral port `0`.
- **Single-file UI + API**: `server.js` holds an in-memory `expenses` array, serves the HTML/JS UI (`page`) at `GET /`, and routes JSON endpoints via `req.method` + `req.url`.

## How to Modify (Best Practices)

- **Keep changes minimal and zero-dependency**: Use built-in `node:*` APIs and standard browser Fetch/DOM APIs; avoid refactoring unrelated code, extra styling, or unnecessary helpers.
- **API routes**: Set explicit HTTP status codes and `Content-Type: application/json`, wrap `JSON.parse` in `try/catch`, and validate request payloads before mutating state.
- **UI updates**: Use safe DOM APIs (`createElement`, `textContent`, `replaceChildren`) instead of `innerHTML` for dynamic data, and re-render the list after mutations.
- **Server contract**: Preserve `createApp()` and `Number(process.env.PORT) || 3000` so both `npm test` and Cloud Run continue to work.
- **Verification**: Add or update tests in `server.test.js` (using `createApp().listen(0)` and `t.after(() => server.close(...))`), run `npm test`, and verify UI workflows against `npm start`.

## Cloud Run Deployment & Debugging

- **Target**: GCP Project `demoneil` | Service `canteen-tracker` | Region `us-central1`
- **Runtime**: `server.js` listens on `process.env.PORT || 3000` (Cloud Run injects `PORT`).
- **Guardrail**: Always run `npm test` before deploying and confirm with the user before mutating cloud resources.
- **Deploy**:
  - *Direct (quick demos)*: `gcloud run deploy canteen-tracker --source . --region us-central1 --project demoneil --allow-unauthenticated` (or via the `gcloud` MCP server's `run_gcloud_command`).
  - *CI/CD*: Push to `main` or trigger `.github/workflows/deploy-cloud-run.yml` (`gh workflow run deploy-cloud-run.yml`), which runs `npm test` and deploys to Cloud Run.
  - *Verify*: Get the service URL (`gcloud run services describe canteen-tracker --region us-central1 --project demoneil --format="value(status.url)"`) and smoke-test the app.
- **Monitor & Debug (MCP & CLI)**:
  - **MCP servers** (`.mcp.json` / `.agents/plugins/gcp-mcp/`):
    - `gcloud` (`run_gcloud_command`): inspect Cloud Run services/revisions and Cloud Build logs (`builds list`, `builds log <id>`).
    - `observability` (`list_log_entries`, `list_time_series`, `list_traces`, `list_alerts`): query Cloud Run logs with filters like `resource.type="cloud_run_revision" AND resource.labels.service_name="canteen-tracker" AND severity>=ERROR` (or `httpRequest.status>=500`).
  - **CLI fallbacks**: `gh run list --workflow=deploy-cloud-run.yml` / `gh run view <id> --log-failed` (GitHub Actions), `gcloud builds list --project demoneil` (Cloud Build), and `gcloud logging read ... --project demoneil` (runtime logs).
- **Optional runbooks**: `.agents/skills/cloud-run-deploy/SKILL.md` and `.agents/skills/cloud-run-debug/SKILL.md` provide expanded step-by-step checklists if needed.
