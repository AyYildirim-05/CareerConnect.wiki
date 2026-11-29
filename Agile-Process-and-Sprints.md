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
- Completed Job Seeker profile management and PDF resume CRUD (**US-02**).
- Built Automated PDF-to-JSON resume parsing with manual editing and JSON export (**US-21**).
- Implemented Company profiles, multi-recruiter company joining, logo upload & cropping, and Recruiter Job Postings CRUD.
- Delivered Job Search & multi-criteria filtering (**US-04**), Saved Jobs bookmarking, and In-App Direct Messaging (**US-07**).
- Configured GitHub Actions CI pipeline (`.github/workflows/ci.yml`).
- Delivered the first two GenAI modules: **AI Resume Feedback** and **AI Job Compatibility & Skill-Gap Analyzer** (with local fallback).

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
