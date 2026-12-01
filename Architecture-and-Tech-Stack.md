# Architecture & Tech Stack

CareerConnect follows a clean **client–server full-stack architecture** with strict separation of concerns on the backend (`routes → controllers → services / models → config/db`) and a component-driven single-page application on the frontend.

---

## High-Level System Architecture

```mermaid
flowchart LR
    User["Browser Client (Job Seeker / Recruiter)"] --> FE["React 18 SPA (Port 3000)"]
    FE -->|"REST JSON / Multipart + JWT"| API["Express.js REST API (Port 5500)"]

    subgraph Backend["Backend Layers"]
        API --> MW["Middleware (JWT Auth, RBAC, Multer, Rate Limiter)"]
        MW --> CTRL["Controllers"]
        CTRL --> SVC["Services (PDF Parser, Deadlines, Notifications, GenAI)"]
        CTRL --> MDL["OOP Data Models"]
    end

    MDL --> DB["Database Layer (db.js)"]
    DB --> FS["Firebase Cloud Firestore"]
    DB --> MOCK["In-Memory Mock Firestore (Demo / Tests)"]
    DB --> PG["PostgreSQL (Optional)"]

    SVC --> GEMINI["Google Gemini API"]
    SVC --> LOCAL["Local Fallback Analyzers"]
    SVC --> DISK["Local PDF Storage (Backend/uploads)"]
```

---

## Technology Stack

| Layer | Technologies | Notes |
|---|---|---|
| **Frontend** | React `18.2`, React Router `v6`, Create React App (`react-scripts`), Custom CSS Design System | Centralized theme variables in `Frontend/src/index.css`; role-gated routing via `ProtectedRoute` and `AuthContext` |
| **Backend** | Node.js `20.x`, Express `4.19`, `cors`, `dotenv` | Modular Express server (`Backend/server.js`) on default port `5500` |
| **Database** | Firebase Cloud Firestore (`firebase-admin`), In-Memory Mock Firestore (`mockFirestore.js`), optional PostgreSQL (`pg`) | Auto-falls back to pre-seeded In-Memory Mock Firestore when cloud credentials are absent |
| **Auth & Security** | `jsonwebtoken` (JWT), `bcryptjs`, custom rate limiter (`rateLimitMiddleware.js`), input sanitizer (`sanitize.js`) | Role-Based Access Control separating `Job Seeker` and `Recruiter` routes; burst & hourly rate limiting on cover letter generation |
| **Document & Media** | `multer`, `pdf-parse`, HTML5 Canvas (`ImageCropper.js`) | Multipart PDF resume parsing/storage and client-side logo/banner cropping |
| **Generative AI** | Google Gemini API (`gemini-flash-lite-latest`, `gemini-3.6-flash`) + 6 Fallback Mechanisms | Resume critique, job compatibility & skill-gap analysis, 3-paragraph cover letters, and mock interview generation & evaluation — each paired with deterministic local heuristic/template fallbacks plus secondary LLM failover (`GEMINI_FALLBACK_MODEL`) for cover letters |
| **Testing & CI** | Node.js built-in test runner (`node --test`), Jest (`react-scripts test`), ESLint, Prettier, GitHub Actions | 23 backend unit/integration test suites (245 tests) + 20 frontend Jest suites (45 tests) + automated CI lint, coverage, and build checks |

---

## Database & Data Models

Database initialization is handled in `Backend/config/db.js`, supporting three modes via `DB_PROVIDER`:
1. **`firebase` (default):** Connects to Google Cloud Firestore via a service account JSON file, inline credentials, or Application Default Credentials.
2. **`mock` / automatic fallback:** Activates `Backend/config/mockFirestore.js` whenever `DB_PROVIDER=mock` or no Firebase credentials are detected — pre-seeded with demo users, **CloudScale Technologies**, and **52 Canadian job postings**.
3. **`postgres` (optional):** Connects to PostgreSQL via `DATABASE_URL` when `DB_PROVIDER=postgres`.

### Core Collections / Models (`Backend/models/`)

| Model File | Responsibility |
|---|---|
| `userModel.js` | User credentials, hashed passwords, and role (`Job Seeker` / `Recruiter`) |
| `jobSeekerModel.js` | Job seeker profile details, skills, PDF resume metadata, and parsed JSON resume data |
| `recruiterModel.js` | Recruiter profile details and company affiliation |
| `companyModel.js` | Company profile, owner/member recruiter IDs, logo, and banner metadata |
| `companyReviewModel.js` | Anonymous company interview reviews (`US-19`) and reviewer eligibility checks |
| `jobPostingModel.js` | Job title, description, requirements, location, job type, work mode, status (`draft`/`published`/`closed`), and deadlines |
| `savedJobModel.js` | Composite-keyed bookmarked jobs per user (`userId_jobId`) |
| `applicationModel.js` | Job applications with resume URL, cover letter + source, status pipeline, timestamps, and archived job snapshots |
| `applicationNoteModel.js` | Internal recruiter notes attached to specific applications |
| `conversationModel.js` & `messageModel.js` | Direct messaging threads and messages between Job Seekers and Recruiters |
| `notificationModel.js` | In-app notifications (application submissions, withdrawals, status updates, expiring saved-job deadlines) |
| `mockInterviewModel.js` | Mock interview sessions, question sets, candidate transcripts, AI evaluation scorecards, and saved critiques |

---

## Generative AI Pipeline Architecture

All GenAI features live in `Backend/services/` and follow a resilient design pattern:
- **Prompt Builders** (`matchPromptBuilder.js`, `coverLetterPrompt.js`, `mockInterviewPromptBuilder.js`, `mockInterviewEvaluationPromptBuilder.js`): Construct strictly structured prompts with sanitized inputs to prevent prompt injection.
- **Response Normalization & Validation**: Enforce deterministic JSON schemas (e.g., 3 technical + 2 behavioral STAR questions, clamped 0–100 rubric scores, 3-paragraph cover letters).
- **Graceful Degradation (6 Fallback Mechanisms across all 4 GenAI Features):**
  - `resumeFeedbackService.js` falls back to a role-aware local heuristic analyzer (`provider: 'heuristic-analyzer'`) across 7 curated role keyword buckets when `GEMINI_API_KEY` is missing or the API fails.
  - `compatibilityService.js` falls back to `localCompatibilityAnalyzer.js` (`provider: 'heuristic-analyzer'`, 70+ skills & 19 alias groups) when Gemini is unavailable or `mode=local` is requested.
  - `coverLetterService.js` uses a two-tier fallback: exponential backoff + secondary LLM failover (`GEMINI_FALLBACK_MODEL`) on retries/timeouts, plus an offline keyword template generator (`fallbackLetter`, `source: 'template'`) when no API key is set.
  - `mockInterviewService.js` falls back to a heuristic question generator (`provider: 'heuristic-generator'`) for both initial 5-question sessions and deduplicated additional questions.
  - `mockInterviewEvaluationService.js` falls back to a heuristic transcript evaluator (`provider: 'heuristic-evaluator'`) scoring Clarity, Relevance, and Technical Depth / STAR coverage with `<60` model coaching answers.
  - Full prompt, fallback, privacy, and edge-case validation details are documented in [`Documentation/AI_Feature_Validation.md`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/AI_Feature_Validation.md).
- **Rate Limiting**: `rateLimitMiddleware.js` enforces burst (`2 req / 10s`) and hourly (`10 req / hr`) per-user quotas on expensive GenAI calls.

---

## Frontend Structure (`Frontend/src/`)

- **`App.js`**: Declares all client routes wrapped in `AuthProvider` and `ProtectedRoute` (supporting `allowedRoles` and `allowWithoutCompany` checks).
- **`context/AuthContext.js`**: Persists JWT session state and exposes login/logout/user context.
- **`pages/`**: Top-level page views (`Profile.js`, `ResumeManagement.js`, `ApplicationAnalytics.js`, `ApplicationTracking.js`).
- **`components/`**: Modular feature components covering Dashboards, Job Listings/Filters/Cards, Company Pages, Interview Review Hub (`InterviewReviewHub.js`), Image Cropper, Application Tracker/Charts & Recruiter Applicant Review Panel, Saved Jobs, Messages, Notifications, Resume Upload/Editor/Feedback, Job Match & Skill-Gap Panel, Cover Letter Generator, and Mock Interview Modal/Scorecard/Saved Critiques.
- **`services/`**: Dedicated HTTP client wrappers (`apiRequest.js`, `authService.js`, `jobService.js`, `applicationService.js`, `companyService.js`, `companyReviewService.js`, `profileService.js`, `resumeService.js`, `jobMatchService.js`, `mockInterviewService.js`, `aiService.js`, `messageService.js`, `notificationService.js`).
