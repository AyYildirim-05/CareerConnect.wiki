# Testing & CI/CD

CareerConnect automates quality verification on every push and pull request through **GitHub Actions** (`.github/workflows/ci.yml`), running full-repository static analysis, **23 Backend test suites (245 tests)** with code coverage artifacts, **20 Frontend Jest test suites (45 tests)**, and React production builds.

> For the complete suite-by-suite test inventory, testing isolation strategy, and AI validation tests, see the dedicated **[Testing](Testing)** wiki page.

---

## Quick Commands

```bash
# Run ESLint across Backend & Frontend (--max-warnings=0)
npm run lint

# Run all 23 Backend test suites (245 tests)
npm test

# Run Backend tests with code coverage report
cd Backend && npm run test:coverage

# Run all 20 Frontend Jest test suites (45 tests)
CI=true npm run test:frontend

# Verify warning-free Frontend production build
cd Frontend && CI=true npm run build
```

---

## Continuous Integration Pipeline (`.github/workflows/ci.yml`)

The CI workflow runs automatically on every `push` and `pull_request` targeting `main`, `dev`, or `develop`, as well as on manual triggers (`workflow_dispatch`), with concurrency cancellation enabled for superseded runs on the same ref.

```mermaid
flowchart LR
    Trigger["Push / PR / workflow_dispatch"] --> Job1["Job 1: Lint & Format (Node 20.x)"]
    Trigger --> Job2["Job 2: Backend Tests (Node 20.x)"]
    Trigger --> Job3["Job 3: Frontend Tests & Build (Node 20.x)"]

    Job1 --> L1["node --check (Backend)"] --> L2["ESLint --max-warnings=0"] --> L3["Prettier --check (Modified Files)"]
    Job2 --> B1["npm ci (Backend/)"] --> B2["npm run test:coverage (245 tests)"] --> B3["Step Summary + Coverage Artifact"]
    Job3 --> F1["npm ci (Frontend/)"] --> F2["CI=true npm test (45 tests)"] --> F3["CI=true npm run build"]
```

### CI Jobs & Quality Gates

1. **Lint & Format (`ubuntu-latest`, Node `20.x`)**:
   - Restores npm cache from `Backend/package-lock.json` and `Frontend/package-lock.json` and runs `npm ci` in both workspaces.
   - Verifies syntax across all Backend `.js` files with `node --check`.
   - Runs Backend ESLint (`Backend/.eslintrc.json`) and Frontend ESLint (`Frontend/.eslintrc.json`, `react-app`) with `--max-warnings=0`.
   - Enforces Prettier `3.3.3` formatting (`.prettierrc`) on all modified `.js`, `.jsx`, `.css`, and `.json` files.
2. **Backend Tests (`ubuntu-latest`, Node `20.x`)**:
   - Executes all **23 test suites (245 tests)** via `npm run test:coverage` with `NODE_ENV=test` against the in-memory Firestore provider.
   - Publishes the coverage summary directly to `$GITHUB_STEP_SUMMARY` and uploads `backend-test-coverage-report` as a downloadable build artifact.
3. **Frontend Build & Tests (`ubuntu-latest`, Node `20.x`)**:
   - Executes all **20 Jest test suites (45 tests)** with `CI=true npm test`.
   - Verifies a clean, warning-free production bundle via `CI=true npm run build`.

---

## Related Quality Documentation
- **[Testing](Testing)** — Complete inventory of all 43 Backend & Frontend test suites (290 tests)
- **[Static Analysis & Maintenance Report](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/Static_Analysis_Report.md)** — ESLint/Prettier findings, resolutions, and linked commits
- **[AI Feature Validation](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/AI_Feature_Validation.md)** — AI feature test strategies, fallback models, privacy, and edge cases
