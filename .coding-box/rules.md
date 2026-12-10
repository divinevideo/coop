# Coop Coding-Box Rules

## Repository Overview

`divinevideo/coop` is a multi-package Node 24 / TypeScript monorepo containing the Coop trust-and-safety platform:

- `client/`: React + Vite frontend (`npm --prefix client run lint`, Vitest unit tests).
- `server/`: Express + Apollo GraphQL API server (`npm --prefix server run typecheck`, `npm --prefix server run lint`).
- `db/`: Database migration runner (`npm --prefix db run typecheck`).
- `migrator/`: `@roostorg/db-migrator` library (`npm --prefix migrator run typecheck`).
- `divine/`: Divine deployment and setup guard scripts.

## Offline Validation Contract

Phase 1 installs dependencies for `client/`, `server/`, `db/`, and `migrator/` using `npm ci --ignore-scripts`. Phase 2 runs with no outbound internet access and executes:

1. `client-lint`: `npm --prefix client run lint` (`tsc --noEmit && eslint ./src`)
2. `client-test`: `npm --prefix client test -- --run ...` (the six CI room-moderation Vitest suites)
3. `server-typecheck`: `npm --prefix server run typecheck`
4. `server-lint`: `npm --prefix server run lint`
5. `db-typecheck`: `npm --prefix db run typecheck`
6. `migrator-typecheck`: `npm --prefix migrator run typecheck`

### CI-Only Multi-Service Suites

Full `server` Jest unit and integration suites (`check_api_server` and `check_api_server_integration`) require Docker Compose with PostgreSQL, Scylla, ClickHouse, HMA, and Redis. Do not invoke `docker compose` or attempt to connect to remote databases or registries inside the offline Phase-2 sandbox. Keep changes compatible with the full CI matrix, and add targeted client Vitest coverage when changing frontend logic.

## Editing and Safety Guidelines

- Preserve exact package boundaries and lockfile consistency across `client/`, `server/`, `db/`, and `migrator/`.
- Never weaken or disable existing TypeScript strictness, ESLint rules, or the six CI Vitest suites.
- Do not introduce new network calls, credentials, or environment-specific hardcoded endpoints in tests or library code.
- Keep migration files in `db/src/scripts/` strictly ordered by timestamp (`YYYY.MM.DDTHH.MM.SS.<name>.(sql|cjs|cql)`) when adding migrations, since CI enforces monotonic migration datestamps.
- Keep diffs scoped to the issue and ensure formatting matches the repo's Prettier configuration so the root `prettier` CI job stays green.
- Use Conventional Commit PR titles and concise descriptions noting which offline checks passed and which Docker-Compose suites remain for GitHub Actions CI.
