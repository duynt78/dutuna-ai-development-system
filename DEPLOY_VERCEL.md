# Deploy DUTUNA AI DEVELOPMENT SYSTEM V1.1

## Frontend on Vercel

- Framework Preset: Other
- Root Directory: project root (`./`)
- Build Command: empty
- Install Command: empty
- Output Directory: `public`
- Entry file: `public/index.html`

Push the updated project to the GitHub branch connected to Vercel, then wait for the production deployment to finish.

## Backend on Cloudflare (separate deployment)

1. Create a NEW Worker named `dutuna-ai-development-system`.
2. Create a NEW D1 database named `dutuna-ai-development-system-db`.
3. Put the new database ID in `wrangler.toml` and bind it as `DB`.
4. Set `ALLOWED_ORIGIN` to `https://dutuna-ai-development-system.vercel.app` (or the exact custom frontend origin).
5. Set `ADMIN_TOKEN`, `AI_BASE_URL`, `AI_MODEL`, and `AI_API_KEY` as Worker secrets/variables. Do not put secrets in Vercel frontend variables.
6. From this project directory, run:

```bash
npx wrangler d1 execute dutuna-ai-development-system-db --remote --file=migrations/0001_init.sql
npx wrangler deploy
```

7. Check `https://YOUR-WORKER.workers.dev/api/health`.
8. In the Vercel app → Cấu hình, enter the Worker URL and ADMIN_TOKEN.

## V1.1 verification

- Frontend JavaScript syntax check: `node --check` on the extracted script.
- Worker JavaScript syntax check: `node --check src/worker.js`.
- Database schema: apply migration `0001_init.sql` to the new D1 database.
- End-to-end AI, D1 and MCP tests require your deployed Worker and configured credentials.
