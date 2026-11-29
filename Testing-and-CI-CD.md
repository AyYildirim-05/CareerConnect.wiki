# Testing & CI/CD

CareerConnect uses Node.js's built-in test runner (`node --test`) for backend unit/integration testing and **GitHub Actions** to verify every push and pull request automatically.

---

## Running Tests Locally

```bash
# Run all 16 backend test suites from repository root
npm test

# Or inside Backend/
cd Backend
npm test
```

To run a single test file:
```bash
cd Backend
node --test tests/application.test.js
```

---

## Backend Test Suite Inventory (`Backend/tests/`)

| Test File | Coverage Area |
|---|---|
| `application.test.js` | Application composite keys, duplicate prevention, submission validation, pipeline status transitions, RBAC enforcement |
| `applicationNotification.test.js` | Template placeholder rendering, status change notifications, job closure bulk rejection & candidate notifications |
| `applicationReview.test.js` | Multi-recruiter company note access, cross-company authorization guards, note validation |
| `company.test.js` | Company creation, duplicate name checks, multi-recruiter join, edits & job name propagation, logo/banner upload validation |
| `coverLetter.test.js` | Input sanitization, prompt structure, 3-paragraph normalizer, fallback generator, rate limiter, model thinking config |
| `coverLetterApply.test.js` | Submitting applications with manual/AI cover letters and default source handling |
| `jobDeadline.test.js` | Job posting deadline validation, expiration behavior, and saved-job deadline checks |
| `jobMatch.test.js` | AI job compatibility scoring, skill-gap extraction, and local deterministic fallback analyzer |
| `jobPosting.test.js` | Recruiter job CRUD, publishing workflow, authorization, and validation |
| `jobSearch.test.js` | Multi-criteria filtering (keyword, location, employment type, work mode, combined filters) |
| `mockInterview.test.js` | Prompt construction (3 technical + 2 behavioral STAR), `mock_interviews` schema persistence, sequential transcript saving |
| `mockInterviewEvaluation.test.js` | 100-point rubric prompt, score clamping, "Better Answer" suggestions, heuristic fallback evaluator, ownership & caching |
| `resumeFeedback.test.js` | Profile-to-text formatting, input validation, sliding-window rate limiting, structured Strengths/Keywords/Revisions output |
| `resumeParser.test.js` | PDF buffer extraction, section parsing across varied headings, international phone/link extraction, invalid input handling |
| `resumeUpdate.test.js` | Firestore JSON resume updates/merges, JSON upload/download endpoints, auth validation |
| `savedJobs.test.js` | Composite bookmark keys, duplicate prevention, listing published-only saved jobs, deletion & DB error handling |

---

## Continuous Integration Pipeline (`.github/workflows/ci.yml`)

The CI workflow runs automatically on every `push` and `pull_request` targeting `main`, `dev`, or `develop` (with concurrency cancellation for outdated runs on the same ref).

```mermaid
flowchart LR
    Trigger["Push / PR to main, dev, develop"] --> Job1["Job 1: Backend Tests (Node 20.x)"]
    Trigger --> Job2["Job 2: Frontend Build (Node 20.x)"]

    Job1 --> B1["npm ci (Backend/)"] --> B2["npm test (NODE_ENV=test)"]
    Job2 --> F1["npm ci (Frontend/)"] --> F2["npm run build (CI=true)"]
```

### CI Checks
1. **Backend Tests (`ubuntu-latest`, Node `20.x`)**:
   - Restores npm cache from `Backend/package-lock.json`
   - Runs `npm ci` inside `Backend/`
   - Executes all 16 test suites via `npm test` with `NODE_ENV=test`
2. **Frontend Build (`ubuntu-latest`, Node `20.x`)**:
   - Restores npm cache from `Frontend/package-lock.json`
   - Runs `npm ci` inside `Frontend/`
   - Verifies a warning-free production bundle via `npm run build` with `CI=true`
