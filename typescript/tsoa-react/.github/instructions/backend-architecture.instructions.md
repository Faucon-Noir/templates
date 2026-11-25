---
description: "Use when working anywhere in the TSplate backend: Express bootstrap, tsoa controllers, shared contracts, Swagger UI, Jest unit and HTTP failure-mode tests, coverage/report scripts, and runtime configuration. Architectural analysis excludes generated artifacts and Git-ignored files."
applyTo: "backend/**"
---

# Backend Architecture and Node.js Conventions

## Scope and Ignore Rules

- These instructions apply to the entire `backend/` directory (`tsplate-backend` workspace package). They describe the existing template architecture and active conventions, not a redesign to perform during unrelated tasks.
- Respect the root `.gitignore` (`/.gitignore`) and any nested ignore files. Before exploring additional files on disk, use `git ls-files --cached --others --exclude-standard -- backend` to identify tracked/unignored files and `git check-ignore --no-index -v -- <paths>` to verify exclusions.
- Exclude Git-ignored and generated artifacts from architectural analysis and never edit them manually:
  - `backend/src/routes.ts` (matched by `backend/**/routes.ts`): tsoa-generated Express route registration (`RegisterRoutes`).
  - `backend/src/swagger.json` (matched by `backend/**/swagger.json`): tsoa-generated OpenAPI 3 specification consumed by Swagger UI and frontend `client:gen`.
  - `backend/tsoa.json` (matched by `tsoa.json`): generated tsoa configuration written by `backend/src/scripts/preTsoaGen.ts`.
  - `backend/openapitools.json` (matched by `openapitools.json`): OpenAPI Generator CLI metadata file.
  - `backend/.env*` (matched by `.env`, `.env.*`): local environment configuration; never read or expose `.env` contents.
  - `backend/coverage/` and `*.lcov` (matched by `coverage`, `*.lcov`): generated Jest coverage output and `coverage/jest-report.html`.
  - `backend/node_modules/`, `.log` / `*.log`, `**/schemas/`, `**/sbom/`, and `**/notes/`.
- `backend/build/` is configured as `outDir` in `backend/tsconfig.json`, but root `.gitignore` only ignores `build/Release`. Treat any `backend/build/` output as compiled artifacts excluded from architectural analysis rather than editable source.
- Handwritten tests (`backend/tests/**/*.test.ts`), Jest/TypeScript configurations (`backend/jest.config.cjs`, `backend/tsconfig.json`, `backend/tsconfig.test.json`), and handwritten scripts (`backend/src/scripts/*.ts`) are in scope as architectural references.

## Directory Ownership

| Location | Responsibility |
| --- | --- |
| `backend/src/index.ts` | Express application construction, middleware registration, generated `RegisterRoutes(app)`, Swagger UI (`/api-docs`), startup Swagger check, and HTTP listener |
| `backend/src/controllers/HelloController.ts` | Template tsoa controller (`@Route("hello")`, `@Tags("Hello")`) exposing `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` endpoints on `/hello` |
| `backend/src/services/` | Placeholder directory (`.gitkeep`) reserved for domain business logic and services called by controllers |
| `backend/src/utils/` | Placeholder directory (`.gitkeep`) reserved for backend-local utilities and helpers |
| `backend/src/scripts/preTsoaGen.ts` | Handwritten generator script that reads `API_URL` and `API_PREFIX` from environment and writes `backend/tsoa.json` |
| `backend/src/scripts/checkCoverage.ts` | Per-file 90% coverage gate across `statements`, `branches`, `functions`, and `lines` using `coverage/coverage-summary.json` |
| `backend/src/scripts/postJestReport.ts` | Post-test enhancer injecting coverage summary/details tables and dark theme CSS into `coverage/jest-report.html` |
| `backend/src/theme/swagger-dark.css` | Custom dark theme CSS injected into Swagger UI at `/api-docs` |
| `backend/src/theme/jest-report.css` | Custom dark theme CSS injected into `coverage/jest-report.html` by `postJestReport.ts` |
| `backend/tests/controllers/HelloController.test.ts` | Unit tests for `HelloController` methods |
| `backend/tests/utils/ApiFailureModes.test.ts` | Cross-cutting HTTP integration tests exercising `RegisterRoutes` with Supertest (`404`, `400` malformed JSON, `500` controller error) |
| `backend/jest.config.cjs`, `backend/tsconfig.test.json` | Jest test runner, coverage rules, `jest-html-reporter`, and `ts-jest` TypeScript configuration |
| `backend/nodemon.json` | Development watcher configuration (`src/`, `../shared/`) executing `pnpm run tsoa:gen && tsx ./src/index.ts` |

- Shared cross-package helpers and contracts belong in the `tsplate-shared` workspace package (`shared/`, currently exporting `getErrorMessage`). Reuse `tsplate-shared` when sharing types or error utilities between `backend` and `frontend`.

## Express Bootstrap and Runtime Lifecycle

- `backend/src/index.ts` imports generated `RegisterRoutes` (`./routes`) and `swaggerDocument` (`./swagger.json`), calls `dotenv.config()`, parses `PORT` (`parseInt(process.env.PORT || "0")`), and creates the Express `app`.
- Middleware registration order is:
  1. `cors()`
  2. `express.json()`
  3. `express.urlencoded({ extended: true })`
  4. `RegisterRoutes(app)`
  5. Swagger UI at `/api-docs` (`swaggerUi.serve`, `swaggerUi.setup(swaggerDocument, { customCss })`)
- Place any new request-processing or authentication middleware before `RegisterRoutes(app)` if it must apply to tsoa controller routes, and place Express error-handling middleware after `RegisterRoutes(app)`.
- `index.ts` reads `src/theme/swagger-dark.css` synchronously via `path.join(process.cwd(), "src/theme/swagger-dark.css")`. Running `index.ts` therefore requires the working directory to be `backend/`.
- Importing `src/index.ts` immediately calls `app.listen(PORT, ...)` and exports both `{ app }` and `export default server`. Because importing `index.ts` has side effects (starting an HTTP listener and reading `swagger-dark.css` from `process.cwd()`), tests should construct a local `express()` instance and call `RegisterRoutes(app)` rather than importing `src/index.ts`.
- `PORT` defaults to `0` (OS-assigned port) when unset. `CLIENT_URL` is logged in the startup console messages (`Express is listening at ...`, `Swagger is listening at .../api-docs`) and does not control the bind address or port.
- The bootstrap does not register a custom Express error-handling middleware or graceful-shutdown hook by default.

## tsoa Controllers and Service Boundaries

- Controller files live in `backend/src/controllers/` and must match `src/controllers/*Controller.ts` (configured in `controllerPathGlobs` inside `src/scripts/preTsoaGen.ts`) to be discovered by tsoa.
- Controllers use tsoa decorators (`@Route`, `@Tags`, `@Get`, `@Post`, `@Put`, `@Patch`, `@Delete`) and explicit TypeScript return types on public `async` methods so tsoa can generate accurate OpenAPI schemas and route handlers.
- Route paths in `@Route(...)` combine with `basePath` (`API_PREFIX`, defaulting to `api`) from `preTsoaGen.ts`. Declare `@Route("hello")` rather than hardcoding `/api/hello` in controller decorators.
- `HelloController` is the template reference controller:
  - `getHello()` returns `Promise<{ message: string }>` (`{ message: "Hello from TSplate 🚀" }`).
  - `postHello()`, `putHello()`, `patchHello()`, and `delHello()` are template placeholders that log the HTTP verb to `console.log`.
- As domain features are added, keep controllers focused on HTTP transport metadata and delegate business logic to modules under `backend/src/services/` and reusable helpers under `backend/src/utils/` or `tsplate-shared`.

## Generation, Scripts, and Tooling

- Run backend workflows through pnpm from the repository root (`pnpm --filter tsplate-backend run <script>`) or from `backend/`.
- `src/scripts/preTsoaGen.ts` loads `.env` via `dotenv.config()`, reads `API_URL` (default `''`) and `API_PREFIX` (default `'api'`), and writes `./tsoa.json` with:
  - `entryFile: "src/index.ts"`
  - `noImplicitAdditionalProperties: "throw-on-extras"`
  - `controllerPathGlobs: ["src/controllers/*Controller.ts"]`
  - OpenAPI 3 spec output in `src/swagger.json` and Express routes in `src/routes.ts` using `basePath: apiPrefix`.
- Modify `src/scripts/preTsoaGen.ts` when changing tsoa configuration; never edit `backend/tsoa.json`, `backend/src/routes.ts`, or `backend/src/swagger.json` directly.
- Generation commands:
  - `tsoa:gen:backend`: runs `tsx ./src/scripts/preTsoaGen.ts && tsoa spec && tsoa routes` (generates backend `tsoa.json`, `src/swagger.json`, and `src/routes.ts` without invoking frontend OpenAPI generator).
  - `tsoa:gen`: runs `preTsoaGen.ts`, `tsoa spec`, `tsoa routes`, and then `pnpm --dir ../frontend run client:gen` to synchronize the frontend client.
  - `dev`: runs `nodemon` (`backend/nodemon.json`), watching `src/` and `../shared/` (ignoring `*/routes.ts` and `*/swagger.json`) and executing `pnpm run tsoa:gen && tsx ./src/index.ts`.
- TypeScript configuration (`backend/tsconfig.json`) targets `es6` with `module: "commonjs"`, `experimentalDecorators: true`, `emitDecoratorMetadata: true`, `resolveJsonModule: true`, `noImplicitAny: true`, `noUnusedLocals: true`, and `noUnusedParameters: true`.

## Jest Configuration, Tests, and Coverage Gates

- Jest (`backend/jest.config.cjs`) runs in the `node` environment with `roots: ["<rootDir>/src", "<rootDir>/tests"]`, `testMatch: ["**/tests/**/**/*.test.ts"]`, and `clearMocks: true`.
- `ts-jest` compiles tests using `backend/tsconfig.test.json` (extending `./tsconfig.json` with `types: ["node", "jest"]` and `include: ["src", "tests"]`) with `diagnostics: false`.
- Existing test suites:
  - `backend/tests/controllers/HelloController.test.ts`: instantiates `HelloController` directly, verifies `getHello()` returns `{ message: "Hello from TSplate 🚀" }`, spies on `console.log` for `postHello`/`putHello`/`patchHello`/`delHello`, and restores mocks in `afterEach`.
  - `backend/tests/utils/ApiFailureModes.test.ts`: mocks `HelloController`, mounts generated `RegisterRoutes(app)` on a local `express()` app with `express.json()` and a test error middleware, and uses Supertest to verify `404` on unknown routes, `400` on malformed JSON, and `500` when a controller rejects.
- Tests that import `../../src/routes` (`ApiFailureModes.test.ts`) require `tsoa:gen:backend` to have generated `src/routes.ts` first.
- Coverage and reporting pipeline:
  - `jest.config.cjs` collects coverage from `src/**/*.ts`, excluding `!src/index.ts`, `!src/routes.ts`, and `!src/scripts/**`, with global 90% thresholds on `branches`, `functions`, `lines`, and `statements`.
  - `posttest` automatically runs `tsx ./src/scripts/postJestReport.ts` after `pnpm run test`, reading `coverage/coverage-summary.json`, `coverage/lcov.info`, and `src/theme/jest-report.css` to inject summary/detail tables and dark styling into `coverage/jest-report.html`.
  - `test:ci` (with `pretest:ci` running `tsoa:gen:backend`, and executed in CI by `.github/workflows/backend-minimal-coverage.yml` via `pnpm run ci:backend`) runs `pnpm run test` followed by `tsx ./src/scripts/checkCoverage.ts`, which enforces at least 90% on every metric (`statements`, `branches`, `functions`, `lines`) for **every individual covered file**, not just the global aggregate.

## Modification Rules

- Keep controller methods, tsoa decorators, and return types aligned with the HTTP contract; regenerate `src/routes.ts` and `src/swagger.json` via `tsoa:gen:backend` (or `tsoa:gen` when frontend client updates are also needed) after any controller change.
- Never manually edit `backend/src/routes.ts`, `backend/src/swagger.json`, `backend/tsoa.json`, `backend/openapitools.json`, or `backend/coverage/`.
- Preserve the 90% per-file coverage requirement enforced by `checkCoverage.ts` when adding or modifying covered files under `backend/src/` (outside `src/index.ts` and `src/scripts/`).
- Validate backend changes with `pnpm run ci:backend` (or `pnpm --filter tsplate-backend run test:ci`).
- Prefer the smallest, most direct implementation that solves the task; do not write verbose boilerplate or extra layers when a concise function suffices.
- Keep changes limited to the requested behavior. Do not introduce a new persistence system, restructure all services, or repair unrelated lifecycle issues as part of routine work.