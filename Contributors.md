# Contributors

**CareerConnect** was designed, built, tested, and documented by a six-person team for **SOEN 341 — Software Process (Fall 2026)** at Concordia University.

> **Repository:** [AyYildirim-05/CareerConnect](https://github.com/AyYildirim-05/CareerConnect)  
> **GitHub Contributors Graph:** [Insights → Contributors](https://github.com/AyYildirim-05/CareerConnect/graphs/contributors)

---

## Team Overview

| Member Name | Student ID | GitHub | Primary Role |
|---|---|---|---|
| **Ahmet Yusuf Yildirim** | `40340020` | [@AyYildirim-05](https://github.com/AyYildirim-05) | Scrum Master / Full-Stack & AI |
| **Le Viet Cuong** | `40151142` | [@cuonglv1108](https://github.com/cuonglv1108) | Frontend & Profile Lead |
| **Nassim Saidi** | `40345885` | [@nassimsaidipro](https://github.com/nassimsaidipro) | Backend & Recruiter Lead |
| **Darwinsh Saint-Jean** | `40341644` | [@Darivaci](https://github.com/Darivaci) | Full-Stack Developer |
| **Shaarav Dhingra** | `40297531` | [@shaaravd](https://github.com/shaaravd) | Full-Stack Developer |
| **Andy Su** | `40226463` | [@Bah-Sheeples](https://github.com/Bah-Sheeples) (`@su_andy`) | Full-Stack & AI / QA |

---

## Detailed Contributions

### Ahmet Yusuf Yildirim — *Scrum Master / Full-Stack & AI*
- **Project Setup & DevOps:** Initialized the GitHub repository, Kanban board, milestones, and Agile workflow; configured the GitHub Actions CI pipeline (`.github/workflows/ci.yml`) and resolved cross-version npm lockfile sync issues.
- **Core Auth & Data Layer:** Implemented role-based registration and JWT login (**US-01**), Firestore OOP data models, and local demo seeding.
- **Resume Viewing & Parsing:** Built in-browser PDF resume preview and automated PDF-to-JSON resume extraction with manual field editing (**US-21**).
- **Generative AI Suite:** Implemented the Gemini-powered AI Resume Feedback pipeline, AI Job Compatibility & Skill-Gap Analyzer (including a deterministic local fallback analyzer and unit tests), and the Automated Mock Interview Engine (`MockInterviewModal.js`, `MockInterviewWidget.js`, `MockInterviewScorecard.js`) with 100-point rubric grading, custom/AI question additions, and saved critiques.
- **Documentation:** Maintained weekly meeting minutes, project `README.md`, and detailed GenAI usage logs.

### Le Viet Cuong — *Frontend & Profile Lead*
- **Job Seeker Profile & Resume Management:** Implemented the Job Seeker profile management experience (**US-02**) and integrated PDF resume upload, preview, replacement, and deletion workflows.
- **Global Design System & Responsive UI:** Standardized visual styling, layout consistency, and responsive behavior across the Dashboard, Navbar, Job Cards, Company Pages, and core application views (**US-25**).
- **Anonymous Interview Review Hub:** Implemented the full-stack Anonymous Interview Review Hub (**US-19**) with Job Seeker eligibility checks, anonymous public company reviews, difficulty/round analytics, review CRUD, and 29 backend unit tests.

### Nassim Saidi — *Backend & Recruiter Lead*
- **Company Profiles & Branding:** Built company creation, multi-recruiter company joining with duplicate protection, and interactive logo and banner image upload/cropping with unit tests.
- **Recruiter Job Postings & Deadlines:** Implemented recruiter job postings CRUD lifecycle, application deadline support, and model cleanup.
- **Applicant Review Workflow:** Added cover letter attachment support to applications and built the recruiter Applicant Review Panel with internal review notes.
- **Testing & Documentation:** Authored backend unit tests for job postings, company management, and image uploads, and contributed to meeting notes and AI usage logs.

### Darwinsh Saint-Jean — *Full-Stack Developer*
- **Job Model & Saved Jobs:** Created the core Job model and implemented Saved Jobs bookmarking, toggle endpoints, Saved Jobs page, and accompanying test cases.
- **Notifications & Deadline Reminders:** Built the in-app notification system covering approaching job deadlines, application status updates for seekers, recruiter notifications, and clear-all controls.
- **Application History & Analytics:** Implemented extended application history views and visual recruitment pipeline analytics charts.
- **AI Cover Letter Generator:** Built and optimized the AI-powered Cover Letter Generator feature.

### Shaarav Dhingra — *Full-Stack Developer*
- **Job Search & Filtering:** Implemented job search and multi-criteria filtering across keywords, location, work mode, job type, and company (**US-04**).
- **Application Submission & Pipeline Tracking:** Built the end-to-end job application submission flow and candidate application status tracking pipeline (**US-05**).
- **Candidate Triage & Database Seeding:** Built the recruiter candidate triage & skill-filtering engine (**US-15**) and the guarded database cleanup & seeding utility (**US-27**).

### Andy Su — *Full-Stack & AI / QA*
- **In-App Direct Messaging:** Built the real-time direct messaging system between Job Seekers and Recruiters (**US-07**) and resolved integration/merge issues.
- **AI Mock Interview Evaluation:** Implemented the AI interview transcript evaluation flow (**US-12**).
- **Recruiter Notifications & Closure Workflow:** Delivered recruiter status notification templates and the job posting closure workflow (**US-20**).
- **Governance & Documentation:** Contributed to Agile governance documentation, README updates, and AI usage log maintenance.

---

## Ownership by System Area

| System Area | Primary Contributors |
|---|---|
| **Authentication, Firestore Models & CI/CD** | Ahmet Yusuf Yildirim |
| **Job Seeker Profile, Resume Upload & Global UI (US-02, US-25)** | Le Viet Cuong |
| **Company Profiles, Media Cropping & Recruiter Review** | Nassim Saidi |
| **Job Search, Filtering & Application Pipeline (US-04, US-05)** | Shaarav Dhingra |
| **Saved Jobs, Notifications, Analytics & AI Cover Letters** | Darwinsh Saint-Jean |
| **Direct Messaging, Notification Templates & AI Evaluation (US-07, US-12, US-20)** | Andy Su |
| **PDF-to-JSON Parsing, AI Resume Feedback, Job Match & Mock Interview Engine** | Ahmet Yusuf Yildirim, Andy Su |

---

## Contributing Workflow

All team contributions follow the branching, code review, Definition of Ready/Done, and automated CI rules documented in **[Agile Process & Sprints](Agile-Process-and-Sprints)**.
