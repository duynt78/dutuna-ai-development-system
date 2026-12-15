# DUTUNA AI DEVELOPMENT SYSTEM V1.1

Multi-Agent Software Engineering Platform — Phase 1–4 foundation.

## What is included

- Phase 1 — Planner, Context, Memory: project registry, task plans, handoff notes, project rules, task tracking and status updates.
- Phase 2 — Multi-Agent: six specialist agents coordinated in parallel through an OpenAI-compatible provider.
- Phase 3 — MCP Hub: remote MCP Streamable HTTP JSON-RPC client with explicit server allow-list and tool inventory.
- Phase 4 — CodeGuard: static checks, AI review, risk verdict, human approval gate, GitHub PR handoff.

## Important boundaries

This is a deployable starter implementation, not a claim that your Cloudflare account has already been changed.
It does not deploy itself, create paid services, or modify existing Workers or repositories.
The Worker cannot execute arbitrary shell commands or run `npm test` on a user's machine. For that, attach a separate isolated runner later.
GitHub PR creation is optional and requires a GitHub token with narrowly scoped repository permissions.
Remote MCP servers are only contacted after you configure their URLs and credentials as Worker secrets.
The app does not store provider API keys in browser storage or D1.

## Stack

- Frontend: single-page HTML/CSS/JS, mobile-first Safari compatible.
- Backend: Cloudflare Worker.
- Database: Cloudflare D1 (SQLite).
- AI: OpenAI-compatible Chat Completions endpoint; configure any compatible provider.
- GitHub: optional REST integration.
- MCP: optional remote Streamable HTTP MCP endpoints.

## Quick start

1. Create a **new, separate** Cloudflare Worker named `dutuna-ai-development-system`.
2. Create a **new, separate** D1 database named `dutuna-ai-development-system-db`.
3. Bind the database to the Worker as `DB`.
4. Apply `migrations/0001_init.sql`.
5. Configure Worker variables/secrets:
   - `APP_NAME` = `DUTUNA AI DEVELOPMENT SYSTEM`
   - `ALLOWED_ORIGIN` = your deployed frontend origin (or `*` for a temporary public demo; do not use `*` with production credentials)
   - `ADMIN_TOKEN` = long random secret (required for write/API routes)
   - `AI_BASE_URL` = provider base URL, e.g. `https://api.openai.com/v1`
   - `AI_MODEL` = provider model identifier
   - `AI_API_KEY` = provider API key (secret; never put it in HTML)
   - Optional: `GITHUB_TOKEN`, `GITHUB_OWNER`, `GITHUB_REPO`
   - Optional MCP: `MCP_SERVERS_JSON` (JSON array of named servers and URLs); set per-server bearer credentials as Worker secrets named `MCP_TOKEN_<UPPERCASE_NAME>`.
6. Deploy the Worker with Wrangler.
7. Host `public/index.html` on Vercel using `public` as the Output Directory. Set the API URL and admin token in the app's Settings screen. The token is stored in sessionStorage only for the current browser tab/session.

### Wrangler

`wrangler.toml` is a template. Replace `database_id` with the ID of the new D1 database.
Do not reuse or overwrite any existing Worker or D1 resource.

```bash
npx wrangler d1 execute dutuna-ai-development-system-db --remote --file=migrations/0001_init.sql
npx wrangler deploy
```

## API

- `GET /api/health`
- `GET/POST /api/projects`
- `GET/POST /api/tasks`
- `POST /api/plans`
- `POST /api/handoff`
- `GET/POST /api/agents`
- `POST /api/agents/run`
- `GET/POST /api/mcp/servers`
- `POST /api/mcp/tools/list`
- `POST /api/mcp/tools/call`
- `POST /api/codeguard/review`
- `POST /api/deploy/approve`
- `POST /api/github/pull-request`

All routes except health require `Authorization: Bearer <ADMIN_TOKEN>`.
`/api/deploy/approve` records a human approval decision; it does not deploy automatically.
`/api/github/pull-request` opens a draft PR only when GitHub credentials and repository configuration exist.

## Security checklist

- Use a long random `ADMIN_TOKEN`; rotate it if exposed.
- Restrict `ALLOWED_ORIGIN` to the deployed app origin.
- Keep `AI_API_KEY`, `GITHUB_TOKEN`, and MCP bearer tokens in Worker secrets.
- Use read-only GitHub permissions until PR creation is needed.
- Configure MCP servers only when trusted; remote tools can access data according to their server-side permissions.
- Never send private keys, passwords, or production secrets into prompts.
- Do not enable automatic deployment in production. Require a human review and external CI checks.
- Set Cloudflare spending/usage alerts in the Cloudflare dashboard; this app does not enforce a Cloudflare billing cap.

## Development

The Worker uses Web APIs only and has no runtime package dependency.
Run local checks with Wrangler in a local environment. Add an isolated runner before claiming repository tests have executed.


## V1.1 changes

- Added task creation and task status workflow (planned, in progress, blocked, completed).
- Added task status update API: `POST /api/tasks/update`.
- Improved connection diagnostics and corrected the settings flow so it does not report a successful connection when the backend check fails.
- Kept provider keys and GitHub/MCP credentials on the Worker only.

## Vercel deployment

1. Push this project to the GitHub repository connected to Vercel.
2. In Vercel Project Settings → Build & Development Settings, use Framework Preset `Other`, Build Command empty, Install Command empty, Output Directory `public`.
3. Redeploy. The static dashboard is served from `public/index.html`.
4. Deploy the Worker separately with Wrangler after creating a new D1 database and replacing `database_id` in `wrangler.toml`.
5. Set Worker `ALLOWED_ORIGIN` to `https://dutuna-ai-development-system.vercel.app` (exact origin), then configure `ADMIN_TOKEN` and AI provider secrets as Worker secrets.
6. In the dashboard Settings tab, enter the Worker URL and ADMIN_TOKEN for the current browser session. Never put the admin token or AI API key in Vercel client-side environment variables or source files.

Vercel hosts the frontend only. It does not run `src/worker.js`; the Worker and D1 must be deployed on Cloudflare separately.
