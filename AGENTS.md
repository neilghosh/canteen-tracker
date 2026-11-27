# Canteen Tracker

## Commands

- Start: `npm start` (http://localhost:3000)
- Test: `npm test`

## Working guidance

- Keep the app zero-dependency.
- Make minimal, tightly scoped changes; avoid refactoring unrelated code, extra styling, or unnecessary helpers.
- Verify API behavior with `npm test` and UI workflows against the running app.

## Cloud Run & Observability

- **GCP Project**: `demoneil`
- **Cloud Run Service**: `canteen-tracker` (default region: `us-central1`)
- **Runtime**: `server.js` listens on `process.env.PORT || 3000` (Cloud Run injects `PORT`).
- **Deploy**: Follow `.agents/skills/cloud-run-deploy/SKILL.md` (supports both direct `gcloud run deploy` for quick demos and GitHub Actions CI/CD).
- **Monitor & Debug Errors**: Follow `.agents/skills/cloud-run-debug/SKILL.md` to inspect GitHub Actions, Cloud Build, and Cloud Run logs.
- **Guardrail**: Always run `npm test` before deploying and confirm with the user before mutating cloud resources.
