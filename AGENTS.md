## Cursor Cloud specific instructions

### Project overview

Vibekit is a TypeScript pnpm monorepo at `typescript/` for building autonomous DeFi AI agents. The core library is `lib/agent-node` (an A2A-compliant agent framework). See `CLAUDE.md` for all development commands, testing, and code quality rules.

### Environment requirements

- **Node.js >= 22** (pinned in `typescript/.nvmrc`)
- **pnpm 10.7.0** (pinned in `typescript/package.json` `packageManager` field; activate with `corepack enable && corepack prepare pnpm@10.7.0 --activate`)
- All work happens in `typescript/` — run `pnpm install --frozen-lockfile` there

### Running the agent-node dev server

The `lib/agent-node` dev server (`pnpm dev`) requires:

1. A scaffolded config workspace: run `pnpm cli:dev init --yes --target ./config` inside `lib/agent-node/`
2. A `.env` file with at least one valid AI provider key (e.g. `OPENAI_API_KEY` or `OPENROUTER_API_KEY`) and the corresponding `AI_PROVIDER` set
3. Without a real API key, the server starts but fails at provider validation. Set a placeholder key (e.g. `OPENAI_API_KEY=sk-placeholder`) and `AI_PROVIDER=openai` to verify the server boots — actual AI calls will fail but the A2A endpoints work

### Testing

- `pnpm lint` — runs ESLint across workspace (uses Turbo, takes ~2-3 min cold)
- `pnpm build` — TypeScript compilation across workspace (~2-4 min cold)
- `pnpm test:ci` — runs unit + integration tests for all packages
- `lib/agent-node` integration tests require `OPENROUTER_API_KEY` in `lib/agent-node/.env.test`; without it, those integration tests fail with "Provider not available" errors. Root-level and other package tests pass without API keys.
- Console logs are suppressed in tests by default; use `LOG_LEVEL=debug` prefix to see output

### Key endpoints (when agent-node is running)

- Health: `GET /health`
- Agent card: `GET /.well-known/agent-card.json`
- A2A endpoint: `POST /a2a`
