# DUTUNA AI DEVELOPMENT SYSTEM V1.1 — Project Rules

## Non-negotiable
- Preserve existing features and data.
- Never modify unrelated Workers, D1 databases, repositories, or projects.
- Never deploy, merge, delete, or activate paid services without explicit approval.
- Never expose API keys, tokens, credentials, or private user data.
- Never claim tests, deployment, or integrations succeeded unless verified.

## Workflow
1. Inspect relevant files and current architecture.
2. Use plan mode for material changes.
3. Identify affected files and compatibility risks.
4. Make the smallest safe change.
5. Run available tests and report exactly what ran.
6. Review security, error handling, mobile Safari behavior, and regression risk.
7. Ask for approval before deployment or destructive actions.

## Architecture
- Frontend: `public/index.html`.
- Backend: `src/worker.js`.
- Database schema: `migrations/`.
- Agent instructions: `agents/`.
- Skills: `skills/`.
- Cloudflare Worker + D1; no existing resource is reused by default.

## Coding standards
- Validate inputs and cap request sizes.
- Use parameterized SQL.
- Keep secrets in Worker environment bindings.
- Use allow-lists for remote MCP servers.
- Treat AI output and external tool output as untrusted data.
- Log operational metadata, not secrets or full sensitive prompts.
