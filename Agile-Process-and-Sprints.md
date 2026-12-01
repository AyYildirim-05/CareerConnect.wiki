# Agile Process & Sprints

CareerConnect was developed over three iterative Agile sprints for **SOEN 341 — Software Process (Fall 2026)**, guided by formal Git workflows, weekly team standups, explicit quality gates, and transparent GenAI usage tracking.

---

## Branching & Pull Request Strategy

- **Primary Branches:**
  - `main`: Release and integration branch protected by GitHub Actions CI.
  - `develop` / `dev`: Integration branches for sprint work when active.
- **Feature & Bugfix Branches:**
  - Features: `feature/US-<id>-<short-description>` (e.g., `feature/US-02-profile-management`, `feature/US-04-job-search-filtering`, `feature/US-05-application-submission-and-tracking`, `feature/US-25-ui-consistency`)
  - Bugfixes: `bugfix/<issue-id>-<short-description>`
- **PR Requirements:**
  1. Link the corresponding GitHub Issue (`Closes #<issue>`).
  2. Pass all automated CI checks (Backend unit tests + Frontend production build).
  3. Receive at least **one peer code review approval** before merging.

---

## Quality Gates

### Definition of Ready (DoR)
- Follows standard Agile User Story syntax (*"As a `<role>`, I want `<feature>` so that `<benefit>`"*).
- Explicit Acceptance Criteria are defined.
- Story point effort estimation is assigned.
- Technical dependencies and data model impacts are documented.
- Assigned developer has reviewed and accepted the scope.

### Definition of Done (DoD)
- Implementation adheres to modular architecture and global UI consistency standards.
- Backend unit/integration tests pass (`npm test`) and Frontend builds cleanly (`npm run build`).
- Code is peer-reviewed and merged cleanly without conflicts.
- Acceptance criteria are verified in the running application.
- Any GenAI assistance is documented in `Documentation/AI_Usage_Log.md` and `Documentation/AI_Log/`.

---

## Sprint Progression

### Sprint 1 — Foundation & Core Authentication *(Sept 17 – Sept 26, 2026)*
- Initialized GitHub repository, Kanban board, milestones, labels, user story backlog, and team process definitions.
- Built core role-based authentication (`Job Seeker` / `Recruiter`) with `bcryptjs` and JWT (**US-01**).
- Configured Firebase Firestore OOP data models alongside an In-Memory Demo Provider (`mockFirestore.js`).
- Implemented initial PDF resume upload and browser PDF preview.

### Sprint 2 — Core Job Marketplace & First GenAI Capabilities *(Oct 1 – Oct 28, 2026)*

#### Sprint Objectives
- Implement end-to-end candidate profile customization and resume management.
- Develop an intuitive job search interface featuring multi-criteria filtering and application tracking.
- Establish direct communication between candidates and recruiters.

#### Features & Functionality Implemented
- User Profile and Resume Management
- Job Search and Multi-Criteria Filtering
- Job Application Submission & Tracking *(initiated)*
- In-App Direct Messaging
- GenAI Job Compatibility Match Score
- Automated Application Deadline Alerts *(initiated)*
- Candidate Profile Picture / Company Logo Upload, Cropping, and Display

#### Team Innovation & Original Features
- **Intelligent Resume Parsing & Feedback Pipeline:** Instead of treating uploaded resumes as static documents, the platform automatically parses PDF resumes into structured JSON data — drastically reducing storage needs while increasing interactivity with candidate profile data.
- **Resilient GenAI Fallback Architecture:** To guarantee availability and an uninterrupted user experience when the external Gemini API is unreachable, the application implements a local fallback mock engine that provides an approximate compatibility score.

#### Challenges & Resolutions
- **Team:** Highly interdependent features caused workflow bottlenecks and delayed individual tasks, while concurrent development across shared files led to frequent Git merge conflicts. The team established clearer branch isolation, agreed on component interfaces earlier in the development cycle, and adopted structured peer reviews to resolve merge conflicts promptly before integration.
- **Ahmet Yusuf Yildirim:** Figuring out how to parse PDF files into structured JSON format and connect the Gemini API to produce reliable outputs; resolved through iterative research using AI models and Stack Overflow.
- **Darwinsh Saint-Jean:** Adapting to React and web development and determining where new files should be placed to integrate cleanly with the rest of the application; overcome with AI guidance and hands-on practice.
- **Nassim Saidi:** Navigating an unfamiliar web stack at the start of the sprint; resolved through persistence, teammate collaboration, and AI assistance.
- **Shaarav Dhingra:** Getting real-time search and multi-criteria filtering working seamlessly between frontend and backend; solved by structuring search queries cleanly and verifying them with automated tests.

#### Sprint 2 Team Contributions
- **Ahmet Yusuf Yildirim:** Developed the resume PDF-to-JSON parsing pipeline, backend data persistence, and frontend interactive editing interface. Integrated the Gemini API for contextual CV evaluation and implemented a local fallback model for API fault tolerance.
- **Andy Su:** Designed, tested, and debugged in-app direct messaging, including shared conversation histories accessible by both parties and per-message timestamps.
- **Le Viet Cuong:** Implemented profile management, configured the navbar profile navigation, and built the PDF resume upload, review, and delete workflows tied to the job seeker's personal information.
- **Darwinsh Saint-Jean:** Implemented Saved Jobs along with the "Saved Jobs" tab, including the saved jobs data model, save/unsave/list API endpoints, and bookmark button. Also began work on automated application deadline alerts (completed in Sprint 3).
- **Nassim Saidi:** Built the job postings and company management features end-to-end — backend `Company` and `JobPosting` models, controllers, and routes with recruiter-only access for creating, editing, publishing, and deleting postings and creating, joining, and editing companies (including logo uploads); React pages and forms for browsing and managing companies and jobs; and automated tests for both features.
- **Shaarav Dhingra:** Implemented job search and multi-criteria filtering, building frontend search/filter components, backend filtering by title, company, location, and work mode, and automated tests for search criteria. Also began work on application submission and tracking (completed in Sprint 3).

### Sprint 3 — AI Interview Experience, Application Pipelines & UI Standardization *(Nov 2 – Nov 16, 2026)*

#### Sprint Objectives
- Deliver an AI-Powered Interview Experience
- Streamline Application & Notification Pipelines
- Standardize UI & Navigation

#### Features & Functionality Implemented
- **AI-Powered Job Interviews:** Context-aware, job-specific mock interview generation, AI evaluation and feedback on candidate answers, and on-demand generation of additional practice questions.
- **Company Banner Management:** Banner cropping, resizing, and uploading for company profiles.
- **Recruiter & Application Tracking Pipeline:** 1-click job applications linked to candidate resumes, live seeker status tracking, recruiter status management, and applicant query filtering.
- **User & Company Profile Management:** Personal profile management for job seekers and recruiters, PDF resume upload/review/delete workflows, and reorganized company profile views and editing layouts.
- **Automated Deadline Notification System & Analytics:** Scheduled 48-hour job expiration reminders (`GET /api/notifications`), top navbar notification dropdown with unread badge, Application Analytics Engine (`GET /api/applications/stats`), status distribution charts, and Application History with date-range filtering.
- **Navigation Bar & UI Enhancements:** Customized navigation bar organizing platform tools cleanly alongside standardized responsive CSS styling.

#### Team Innovation & Technical Challenges
- **Key Innovation:** Context-aware, job-specific interview question generation paired with AI feedback on candidate answers and the ability to generate new questions for further practice.
- **Challenges Addressed:**
  - **Ahmet Yusuf Yildirim:** Setting up the backend and information extraction pipeline feeding job context to the AI model for structured question generation.
  - **Darwinsh Saint-Jean:** Making deadline alerts reliable — computing each posting's expiration date from its creation date and dispatching reminders exactly 48 hours beforehand without sending duplicate notifications across scheduled job runs.
  - **Shaarav Dhingra:** Enforcing backend application uniqueness to prevent duplicate submissions per user per job posting, and resolving merge conflicts across shared models and server routes.
  - **Le Viet Cuong:** Standardizing CSS styling across the project while managing profile and resume workflows.
  - **Andy Su:** Integrating new mock interview modules cleanly with pre-existing code, including editing, debugging, and testing shared components such as `mockInterviewEvaluationPromptBuilder`.

#### Sprint 3 Team Contributions
- **Ahmet Yusuf Yildirim:** Built the prompt pipeline that reads a job posting description and generates 5 structured questions (3 technical/role-specific and 2 behavioral), created the `mock_interviews` table to persist user sessions and responses, and built a step-by-step prompt card interface so users can progress through questions one by one.
- **Darwinsh Saint-Jean:** Built the Deadline Notification Pipeline, including the backend scheduled worker checking upcoming job deadlines, `GET /api/notifications`, and the top navigation bar dropdown with an unread badge delivering 48-hour expiration alerts. Also implemented the Application Analytics Engine (`GET /api/applications/stats`), status distribution charting component, and Application History dashboard page with date-range filtering.
- **Le Viet Cuong:** Customized the navigation bar to organize platform functions under the tools menu, completed the three core PDF resume workflows (upload, review, and delete), and implemented personal information management for job seekers and recruiters.
- **Nassim Saidi:** Expanded the recruiter/company profile by implementing company banner uploading, resizing, and cropping, rearranging elements on both the company profile view and edit pages, and fixing edge-case bugs in image uploading and cropping.
- **Shaarav Dhingra:** Implemented the end-to-end job application submission and tracking pipeline: 1-click apply linking the candidate's profile resume, live application tracking on the seeker dashboard, recruiter status edit dropdowns, an applicant query-filtering endpoint for recruiters, and test cases covering authentication and status checks.
- **Andy Su:** Implemented AI-powered mock interview sessions for job postings in which AI evaluates candidate responses and provides structured feedback.

---

### Sprint 4 — Quality Assurance, Maintenance & Finalization *(Nov 17 – Nov 30, 2026)*

#### Sprint Objectives
- Enforce automated static analysis, formatting, and expanded unit test coverage in CI
- Finalize end-to-end seeker & recruiter lifecycle workflows (withdrawal notifications, 5-stage triage, conversation purge, recruiter profiles, ranked AI recommendations, and anonymous interview reviews)
- Complete Sprint 4 quality, validation, and contribution documentation

#### Features & Functionality Implemented
- **Code Quality & CI Enforcement (`US-30`, `US-27`):** Full-repository ESLint (`--max-warnings=0`) and Prettier checks in `.github/workflows/ci.yml`, backend test coverage reporting, guarded database seeding (`Backend/scripts/seed.js`), and expanded test coverage (**23 backend suites / 245 tests + 20 frontend Jest suites / 45 tests = 290 automated tests**).
- **Application Lifecycle, Withdrawal & Notifications (`US-32`, `US-33`):** Added `"Under Review"` 5-stage status tracking, transactional application withdrawal (`DELETE /api/applications/:id` and `/job/:jobId`) with recruiter/seeker withdrawal notifications (`application_withdrawn`, `application_withdrawn_confirmation`), confirmation toasts (`ApplyButton.js`, `ApplicationTracker.js`), instant Navbar bell refresh, and `0–3 day` deduplicated saved-job deadline reminders.
- **Recruiter Triage, Profiles & Messaging (`US-15`, `US-31`, `US-34`, `US-35`):** Wired recruiter applicant status/date/keyword/skill-tag filters (`SkillTagFilter.js`), recruiter personal profile editing on `/profile`, and per-user conversation deletion with mutual Firestore purge.
- **AI Recommendations & Anonymous Interview Reviews (`US-36`, `US-19`):** Ranked job recommendations from `100% → 0%` on `/jobs` and Dashboard Top 3 (`GET /api/jobs/recommendations`), category/department search filtering, and anonymous company interview reviews (`/api/company-reviews`, `InterviewReviewHub.js`).
- **Quality & Validation Reports:** Published [`Documentation/AI_Feature_Validation.md`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/AI_Feature_Validation.md), [`Documentation/Static_Analysis_Report.md`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/Static_Analysis_Report.md), and [`Documentation/Contribution_Log.md`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/Contribution_Log.md).

---

## Meeting Minutes Summary

Full weekly meeting notes are maintained in [`Documentation/Meeting Notes.md`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/Meeting%20Notes.md):

| Date | Duration | Highlights |
|---|---|---|
| Sept 17 | 15 min | Created team Discord and communication channels |
| Sept 24 | 75 min | Created backlog tasks and initial task separation |
| Sept 26 | 120 min | Sprint 1 submission review, requirement check, and documentation |
| Oct 1 | ~60 min | Sprint 2 planning, user stories, and task assignments |
| Oct 8 | 25 min | Mid-sprint progress check across all active user stories |
| Oct 22 | 25 min | Sprint 2 wrap-up planning and redistribution of remaining tasks |
| Oct 26 | 75 min | Sprint 2 submission verification and report writing |
| Oct 29 | 25 min | Sprint 3 task distribution and creation of UI consistency story (US-25) |
| Nov 5 | 25 min | Progress review on Sprint 3 user stories |
| Nov 12 | 35 min | Frontend state review, individual progress, and capacity check |
| Nov 16 | 25 min | Scope refinement: removed 2 lower-priority tasks and rebalanced remaining work |
| Nov 19 | 30 min | Task separation and polish planning for Sprint 3 functionalities |
| Nov 26 | 30 min | Final feature adjustments, deadline alignment, and final presentation setup |

---

## Generative AI Usage Governance

All team use of Generative AI tools (Gemini, Claude, Antigravity) during brainstorming, debugging, testing, and implementation is transparently recorded in:
- Consolidated log table: [`Documentation/AI_Usage_Log.md`](https://github.com/AyYildirim-05/CareerConnect/blob/main/Documentation/AI_Usage_Log.md)
- Detailed session transcripts: [`Documentation/AI_Log/`](https://github.com/AyYildirim-05/CareerConnect/tree/main/Documentation/AI_Log)
