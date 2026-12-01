# Testing Strategy & Automated Test Suites

CareerConnect maintains a multi-layered automated testing architecture spanning **43 test suites and 290 automated tests** across both the Node.js/Express backend and the React 18 frontend, backed by static analysis, formatting verification, and continuous execution in GitHub Actions CI.

| Layer | Framework / Tool | Suites | Tests | Command | CI Enforcement |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Backend Unit & Integration** | Node.js Test Runner (`node --test`) + In-Memory Mock Firestore | **23** | **245** | `npm test` / `cd Backend && npm run test:coverage` | Blocking + coverage artifact |
| **Frontend Unit & Component** | Jest (`react-scripts test`) + React 18 `createRoot` & `act` | **20** | **45** | `CI=true npm run test:frontend` | Blocking (`CI=true`) |
| **Static Analysis & Syntax** | ESLint (`--max-warnings=0`), `node --check`, Prettier `3.3.3` | Full Repo | — | `npm run lint` | Blocking (`--max-warnings=0`) |
| **Acceptance Testing** | Codebase-linked GitHub Acceptance Tests (`US-01` – `US-36`) | All Stories | — | Verified per PR & Sprint Demo | Tracked on GitHub Issues |

---

## 1. Testing Architecture & Isolation Principles

1. **Zero-Dependency Local & CI Execution:** Backend tests run against the built-in **In-Memory Firestore Provider** (`DB_PROVIDER=mock`, `Backend/config/mockFirestore.js`), ensuring deterministic, isolated execution without requiring live Firebase credentials or mutating production data.
2. **Deterministic AI Testing (No External API Flakiness):** Every Generative AI feature (Resume Feedback, Job Compatibility & Recommendations, Cover Letter Generator, Mock Interview Generation & 100-Point Evaluation) is tested against both mocked LLM responses and its built-in **fallback models (6 mechanisms total: 5 deterministic local heuristic/template fallbacks + 1 configurable secondary LLM failover via `GEMINI_FALLBACK_MODEL`)**, verifying schema normalization, score clamping (`0–100`), rate limiting, prompt-injection sanitization, and outage failover.
3. **Frontend Component Isolation:** React components and API services are tested with Jest, `react-dom/client` (`createRoot`), `act`, `MemoryRouter`, and mocked auth/API modules to validate rendering, form validation, RBAC guards, user interactions, confirmation modals, and sort/filter state transitions.
4. **Static Analysis & Build Gates:** Every push and pull request must pass V8 syntax checks (`node --check`), Backend & Frontend ESLint (`--max-warnings=0`), Prettier formatting checks on modified files, all 290 automated tests, and a clean production React build (`CI=true npm run build`).

---

## 2. Running Tests Locally

```bash
# Run all 23 Backend test suites (245 tests) from the repository root
npm test

# Run Backend tests with native code coverage report
cd Backend && npm run test:coverage

# Run all 20 Frontend Jest test suites (45 tests)
CI=true npm run test:frontend

# Run ESLint across both Backend and Frontend (--max-warnings=0)
npm run lint
```

### Run a Single Test Suite
```bash
# Single Backend test file
cd Backend && node --test tests/jobMatch.test.js

# Single Frontend Jest test file
cd Frontend && CI=true npx react-scripts test --watchAll=false src/components/JobListings.test.js
```

---

## 3. Backend Test Suite Inventory (`Backend/tests/` — 23 Suites, 245 Tests)

| # | Test File | Feature / Story | What Is Verified |
| :---: | :--- | :--- | :--- |
| 1 | [`auth.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/auth.test.js) | Auth & RBAC (`US-01`) | Registration validation, duplicate email rejection, `bcryptjs` hashing, JWT login, timing-safe errors, `authenticateToken` & `authorizeRoles` middleware |
| 2 | [`profile.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/profile.test.js) | Seeker & Recruiter Profiles (`US-02`, `US-35`) | Job Seeker & Recruiter `GET`/`PUT /api/profile`, PDF resume upload/preview/delete & size/type validation |
| 3 | [`resumeParser.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/resumeParser.test.js) | Resume Parsing (`US-21`) | PDF text extraction, section parsing across varied headings, contact/link extraction, malformed input handling |
| 4 | [`resumeUpdate.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/resumeUpdate.test.js) | Structured Resume CRUD (`US-21`) | Firestore JSON resume updates/merges, JSON upload/download endpoints, auth guards |
| 5 | [`company.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/company.test.js) | Company Profiles & Media | Company creation, duplicate checks, multi-recruiter join, rename propagation to postings, logo & banner upload/size/MIME validation |
| 6 | [`jobPosting.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/jobPosting.test.js) | Recruiter Job CRUD | Creating drafts/published jobs, editing, publishing, deleting, ownership checks, required field validation |
| 7 | [`jobDeadline.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/jobDeadline.test.js) | Job Deadlines | Future deadline validation, read-time expiration filtering, extending/clearing deadlines (`expiresAt` reset), saved-job deadline propagation |
| 8 | [`jobSearch.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/jobSearch.test.js) | Job Search & Filtering (`US-04`) | Multi-criteria filtering across keyword, location, category/department, employment type (`jobType`), work mode (`workMode`), and combined queries |
| 9 | [`savedJobs.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/savedJobs.test.js) | Saved Jobs | Composite bookmark keys, idempotent duplicate prevention, published-only saved listing, unsave & DB error handling |
| 10 | [`application.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/application.test.js) | Application Lifecycle, Stats & Withdrawal (`US-05`, `US-32`, `US-33`) | Duplicate prevention, 5-stage lifecycle (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`), submission & withdrawal notifications, transactional withdrawal & note cleanup, application stats/monthly activity, and archived history fallback |
| 11 | [`applicationNotification.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/applicationNotification.test.js) | Notification Templates & Job Closure (`US-20`) | Template rendering (`{{candidateName}}`, `{{jobTitle}}`, `{{companyName}}`), status change alerts, bulk job-closure notifications |
| 12 | [`applicationReview.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/applicationReview.test.js) | Recruiter Review & Notes (`US-14`) | Same-company team note access, cross-company `403` isolation, empty/oversized note validation |
| 13 | [`candidateTriage.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/candidateTriage.test.js) | Candidate Triage & Filtering (`US-15`, `US-34`) | Filtering applicants by status, date range (`startDate`/`endDate`), technical skills, experience, location, keyword, and sorting |
| 14 | [`notification.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/notification.test.js) | Notification Center & Deadlines | Listing user notifications, mark read, mark all read, clear all, and `DeadlineService.checkExpiringSavedJobs()` |
| 15 | [`conversationHistory.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/conversationHistory.test.js) | Direct Messaging & Purge (`US-07`, `US-31`) | Per-user soft delete (`deletedBy`, `clearedAt`), clear all conversations, automatic mutual Firestore batch purge |
| 16 | [`resumeFeedback.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/resumeFeedback.test.js) | AI Resume Feedback | Prompt/text flattening, role/length validation, sliding-window rate limiting (`429`), Gemini & heuristic fallback output normalization |
| 17 | [`jobMatch.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/jobMatch.test.js) | AI Job Match & Recommendations (`US-36`) | Compatibility prompt, `0–100` score clamping, local analyzer, `rankJobsForCandidate()` descending `100 → 0` sort, `/api/jobs/recommendations` filters, `limit`, and missing-profile fallback |
| 18 | [`coverLetter.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/coverLetter.test.js) | AI Cover Letter Generator | HTML/prompt-injection sanitization, 3-paragraph normalizer, tone rules, backoff retries, secondary model failover, template fallback, burst/hourly rate limiting |
| 19 | [`coverLetterApply.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/coverLetterApply.test.js) | Cover Letter Attachment (`US-14`) | Submitting job applications with manual, AI-generated, and AI-enhanced cover letters |
| 20 | [`mockInterview.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/mockInterview.test.js) | AI Mock Interview Engine (`US-12`) | 5-question generation (3 technical + 2 behavioral STAR), custom/extra question appending, transcript persistence, ownership guards |
| 21 | [`mockInterviewEvaluation.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/mockInterviewEvaluation.test.js) | AI 100-Point Evaluation (`US-12`) | 100-point rubric grading (`Clarity`, `Relevance`, `Technical Depth`), unanswered-question zeroing, `<60` Better Answer generation, heuristic fallback, SHA-256 transcript caching |
| 22 | [`seed.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/seed.test.js) | Database Seeding (`US-27`) | Production environment guard (`NODE_ENV=production`), relational integrity across collections, idempotent re-seeding |
| 23 | [`companyReview.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Backend/tests/companyReview.test.js) | Anonymous Interview Review Hub (`US-19`) | Review validation, eligibility checks, role guards (Job Seeker only), anonymous public listing, review create/update/delete |

---

## 4. Frontend Test Suite Inventory (`Frontend/src/` — 20 Suites, 45 Tests)

| # | Test File | Feature Area | What Is Verified |
| :---: | :--- | :--- | :--- |
| 1 | [`ProtectedRoute.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/ProtectedRoute.test.js) | Auth & RBAC | Loading state, unauthenticated redirect to `/login`, role redirect to `/dashboard`, recruiter company-setup guard (`allowWithoutCompany`) |
| 2 | [`Login.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/Login.test.js) | Authentication | Email/password client validation, login submission & `/dashboard` navigation, server error alert rendering |
| 3 | [`Profile.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/pages/Profile.test.js) | Seeker & Recruiter Profiles (`US-35`) | Role-adaptive fields for Job Seekers vs. Recruiters, profile updates, hiding resume panels for Recruiters |
| 4 | [`Dashboard.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/Dashboard.test.js) | Role Dashboards | Recruiter tool cards rendered exclusively as interactive `<Link>` elements with no dead placeholder cards |
| 5 | [`Navbar.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/Navbar.test.js) | Navigation & Notifications | Guest vs. authenticated links, unread notification badge count, mark-as-read, mark-all-read, Clear All, targeted recruiter alert navigation, and instant `cc-notifications-refresh` updates |
| 6 | [`JobSearchFilter.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/JobSearchFilter.test.js) | Job Search (`US-04`) | Result counter, disabled/enabled Clear Filters button, active filter pills, reset callback |
| 7 | [`JobListings.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/JobListings.test.js) | AI Job Recommendations (`US-36`) | `sortJobsForDisplay()` descending `100 → 0` ordering, Job Seeker ranked listing render, toggling between `Best Match (100% → 0%)` and `Newest First` |
| 8 | [`BookmarkButton.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/BookmarkButton.test.js) | Saved Jobs | Save/unsave API calls, `aria-pressed` accessibility state, `onChange` callback |
| 9 | [`ApplyButton.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/ApplyButton.test.js) | Apply & AI Cover Letter (`US-32`) | Role restriction (hidden for Recruiters), AI cover letter generation inside modal, submission & withdrawal confirmation toasts, and Remove withdrawal confirmation |
| 10 | [`ApplicationTracker.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/ApplicationTracker.test.js) | Application Lifecycle (`US-05`, `US-32`, `US-33`) | 5-stage status rendering (`Under Review`, `Interview`, etc.), withdrawal modal confirmation, cancellation toast feedback, empty state |
| 11 | [`ApplicationCharts.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/ApplicationCharts.test.js) | Application Analytics | Empty states, 5-stage status distribution percentages, monthly timeline columns |
| 12 | [`SkillTagFilter.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/SkillTagFilter.test.js) | Recruiter Candidate Triage (`US-15`, `US-34`) | Adding/removing skill tags, duplicate prevention, keyboard submission |
| 13 | [`CompatibilityProgressBadge.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/CompatibilityProgressBadge.test.js) | AI Compatibility & Gap Panel | Loading/invalid states, `0–100` score clamping, Strong/Moderate/Skill Gaps tiers, `SkillGapAnalysisPanel` 3-bullet cap & skill chips |
| 14 | [`ResumeFeedbackCard.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/ResumeFeedbackCard.test.js) | AI Resume Feedback | Role selection, custom role validation, Gemini provider badge, strengths/missing keywords/revisions rendering, error states |
| 15 | [`MockInterviewScorecard.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/MockInterviewScorecard.test.js) | AI Mock Interview Evaluation (`US-12`) | `getLetterGrade()` rubric bands (`A`–`F`), `buildCritiqueText()` export text, rubric toggle, `<60` Better Answer expansion, Save & Re-evaluate triggers |
| 16 | [`applicationService.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/services/applicationService.test.js) | Application API Client | Query string encoding for recruiter applicant filters (`status`, `startDate`, `endDate`, `skill`, `keyword`, `sortBy`, `order`) |
| 17 | [`jobMatchService.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/services/jobMatchService.test.js) | Job & Match API Client (`US-36`) | Query string encoding for `fetchRecommendedJobs()`, `fetchJobMatch()`, `analyzeCustomJobMatch()`, and `fetchPublishedJobs()` |
| 18 | [`InterviewReviewHub.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/InterviewReviewHub.test.js) | Anonymous Interview Review Hub (`US-19`) | Public review summary & anonymous card rendering, Recruiter read-only view, eligible Job Seeker review submission & owned-review deletion |
| 19 | [`CoverLetterGenerator.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/CoverLetterGenerator.test.js) | AI Cover Letter Generator | Generating a 3-paragraph cover letter from a saved resume profile, inline content-editable editing, and TXT & PDF export |
| 20 | [`SavedJobs.test.js`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Frontend/src/components/SavedJobs.test.js) | Saved Jobs Dashboard | Listing saved job postings, unbookmarking via `unsaveJob`, and transitioning to the empty state |

---

## 5. AI Feature Validation & Quality Reports

For detailed documentation on AI prompt validation, edge-case testing, fallback models, privacy/PII controls, and static analysis defect resolutions:
- **[AI Feature Validation & Fallback Architecture](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/AI_Feature_Validation.md)**
- **[Static Analysis & Maintenance Report](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/Static_Analysis_Report.md)**
- **[Testing & CI/CD Pipeline](Testing-and-CI-CD)** — GitHub Actions workflow jobs, coverage summaries, and artifact uploads
