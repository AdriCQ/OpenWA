# AGENTS.md

OpenWA: a NestJS 11 + TypeScript 6 (Node 22) WhatsApp API gateway. Dual pluggable engine (`ENGINE_TYPE`: whatsapp-web.js default, baileys), SQLite/PostgreSQL, a separate React 19 dashboard, and 5 client SDKs (go/java/javascript/php/python). This repo is docs-driven: many test suites assert that docs, SDKs, and the committed OpenAPI snapshot track the code. Changing an API surface without updating the matching docs/contracts breaks CI.

## Commands

- Install: `npm ci`. The `postinstall` hook runs `npm ci` inside `dashboard/` and applies load-bearing engine patches (`scripts/patch-*.js`) to the pinned `whatsapp-web.js` / `@whiskeysockets/baileys` versions. A failing patch aborts the install — re-run `npm install` after fixing. Don't bump those two deps casually.
- Dev: `npm run dev` → API on :2785, dashboard Vite on :2886. Build all: `npm run build:all`.
- Typecheck the way CI does (covers `*.spec.ts`): `npx tsc --noEmit -p tsconfig.json`. `nest build` uses `tsconfig.build.json`, which excludes specs, so type errors in spec files are invisible without this.
- Format: `npm run format:check`. The root glob only reaches `src/`, `test/`, and `*.md` — `dashboard/` has its own `format:check`.
- Lint: `npm run lint`.

## Test lanes (all run in CI)

- **Unit**: `npm test -- --coverage` — jest with `rootDir=src`, colocated `*.spec.ts`. Per-directory coverage thresholds are enforced (e.g. `src/common/security/` ~90%); `--coverage` is required for them to apply.
- **Governance/doc-lint**: `npm run test:docs` — ~22 specs that read docs, manifests, and contracts and assert they track the code (excluded from the default `npm test` run). **Editing a controller, DTO, env var, or doc file without updating the corresponding docs/contracts will fail these.**
- **Scripts**: `npm run test:scripts` — node:test for `scripts/*.spec.js` (postinstall, patchers, check scripts).
- **E2E**: `npm run test:e2e` — `test/*.e2e-spec.ts`, booting the real app against temp SQLite. Runs **serially** (`maxWorkers: 1`); parallel workers share a data root and the plugin registry and fail intermittently. `test/queue-on.e2e-spec.ts` needs real Redis and self-skips without `REDIS_HOST`/`REDIS_PORT`. Heavily-used `@whiskeysockets/baileys`, `archiver`, and proxy-agent modules are mocked in `test/__mocks__/`.

## Contract gates

- `openapi.json` is a committed snapshot. After any controller/DTO change, regenerate it: `npm run openapi:export`, or `npm run openapi:check` fails CI.
- The `check:*` family gates CI: `check:versions`, `check:dockerignore`, `check:sdk-routes`, `check:sdk-coverage`, `check:sdk-events`, `check:sdk-docs`, `check:contract-shapes`, `check:chart`, `check:audit`. SDK and dashboard changes must keep parity with the contract and docs.

## Architecture conventions (design/ESLint-enforced)

- **No path aliases** — no `baseUrl`/`paths`, no `@/`. Import with relative paths (`../common/services/logger.service`).
- **Global modules are frozen at ten**: Auth, Audit, Events, Engine, Plugins, Hooks, Cache, Storage, Logger, AgentTools. Do not add an eleventh without an ADR-level justification; new modules use the standard `imports`/`exports` template.
- **Controllers must not resolve engines directly** (ESLint architecture guard): no `IWhatsAppEngine`, no `EngineRegistry`/`getEngine()`, no `engines.require()`/`engines.get()` in controllers. Controllers call capability services; services reach the live engine via the injected `EngineRegistry` from the global `EngineModule` — `engines.require(sessionId)` throws 400 "Session is not started" by default.
- **No custom exception base class, no global exception filter, no response envelope.** Throw NestJS built-in HTTP exceptions; engine-agnostic recurring failures use named errors in `src/common/errors/` that extend the built-ins. Dashboard `src/services/api.ts` reads raw payloads.
- Use `createLogger(...)` from `src/common/services/logger.service`, never `console.*`.
- Files kebab-case, classes PascalCase, methods camelCase, enums PascalCase with PascalCase string values.

## Databases and migrations

- Two TypeORM datasources: `src/database/data-source.ts` (data DB) and `data-source-main.ts` (auth/audit "main" DB). Migration scripts run through `typeorm-ts-node-commonjs`:
  `npm run migration:generate --name=Foo`, `npm run migration:run`, `migration:show`, etc. (each has a `-main` and `:prod` variant).
- Postgres-only behavior is covered by `npm run test:pg-smoke` and `src/database/**/*.pg.spec.ts` (self-skip unless `DATABASE_TYPE=postgres`).

## Env and runtime quirks

- First boot generates `data/.env.generated` (SQLite/local). Precedence: process env > `.env` > `data/.env.generated`; `.env` is optional (`cp .env.minimal .env` for a minimal dev profile). `ALLOW_DEV_API_KEY=true` seeds the well-known `dev-admin-key`.
- Env config changes must be reflected in `.env.example` (asserted by a governance spec). `wa-web-version.ts` pins a wwebjs-compatible WhatsApp Web version — check the pinned engine pairing when touching it.
- Docker: dev compose (`docker-compose.dev.yml`, service `openwa`) vs prod (`docker-compose.yml`, service `openwa-api`, profiles `postgres`/`redis`/`minio`/`full`). The image runs non-root via gosu; a `docker-proxy` sidecar gates the docker socket.
- `dashboard/` is a separate npm tree (React 19 + Vite, own lockfile): run `lint`, `format:check`, `typecheck`, `i18n:check`, `build`, `test:unit` from inside it.
- Commits use conventional commits (`feat(session): …`); CI triggers on `main`/`develop`.
