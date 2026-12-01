# CareerConnect — Project Wiki

Welcome to the official documentation wiki for **CareerConnect**, a full-stack Job Search, Recruitment, and Application Tracking Platform built for **SOEN 341 — Software Process (Fall 2026)** at Concordia University.

> **Repository:** [AyYildirim-05/CareerConnect](https://github.com/AyYildirim-05/CareerConnect)  
> **Primary Users:** Job Seekers and Recruiters

---

## Project Overview

**CareerConnect** centralizes the end-to-end hiring lifecycle into a single web platform:

- **For Job Seekers:** Build a career profile, upload and preview PDF resumes, automatically parse resumes into editable structured JSON profiles, search and filter jobs, bookmark roles with automatic deadline alerts, submit or withdraw applications with tailored cover letters and instant notifications, track recruitment funnels (`Applied` → `Under Review` → `Interview` → `Offered` → `Rejected`) with analytics charts, post anonymous company interview reviews (US-19), message recruiters directly, and leverage a full **Generative AI suite** (resume critiques, job compatibility & `100% → 0%` recommendations, AI cover letter generation, and automated mock interviews with 100-point rubric evaluations).
- **For Recruiters:** Manage personal recruiter profiles (US-35), create or join branded company pages (with custom cropped logos and banners), publish and manage job postings with application deadlines, filter and review candidates (by status, date, keyword, and skills) alongside resumes, cover letters, and internal team notes, update statuses with customizable notification templates, close postings cleanly, and message applicants directly.

---

## Wiki Directory

| Page | Description |
|---|---|
| **[Architecture & Tech Stack](Architecture-and-Tech-Stack)** | System architecture diagram, frontend/backend structure, database providers (Firestore + In-Memory Demo Mode), and GenAI pipeline |
| **[Setup & Demo Guide](Setup-and-Demo-Guide)** | Prerequisites, installation, `.env` variables, local startup, and pre-seeded demo credentials |
| **[Features & User Guide](Features-and-User-Guide)** | Detailed walkthrough of Job Seeker, Recruiter, Messaging, Notification, and GenAI workflows |
| **[API Reference](API-Reference)** | Complete Express REST API endpoints, authentication/role rules, and route groupings |
| **[Testing](Testing)** | Full testing strategy and inventory of all **23 Backend (245 tests)** and **20 Frontend Jest (45 tests)** automated test suites (**290 tests total**) |
| **[Testing & CI/CD](Testing-and-CI-CD)** | GitHub Actions CI/CD pipeline (Lint & Format, Backend Tests with Coverage, Frontend Tests & Build) and static analysis enforcement |
| **[Agile Process & Sprints](Agile-Process-and-Sprints)** | Branching strategy, DoR/DoD, Sprint 1–4 delivery summary, weekly meeting minutes, and AI usage governance |
| **[Contributors](Contributors)** | Full team roster, individual feature breakdowns, and system ownership across Sprints 1–4 |

---

## Team Members

See the dedicated **[Contributors](Contributors)** page for detailed individual contributions and system ownership.

| Member Name | Student ID | GitHub Handle | Primary Role | Key Contributions |
|---|---|---|---|---|
| **Ahmet Yusuf Yildirim** | `40340020` | `@AyYildirim-05` | Scrum Master / Full-Stack & AI | Repo & Agile setup, Auth (US-01), Firestore OOP models, PDF viewer & JSON resume parser (US-21), CI & ESLint (US-30), AI resume feedback, AI job compatibility & recommendations (US-36), Automated mock interview engine & grading UI, Conversation history (US-31), Application withdrawal & notifications (US-32), Under Review & applicant filter UI (US-33/34), Recruiter profile (US-35), unit tests & Sprint 4 quality docs |
| **Le Viet Cuong** | `40151142` | `@cuonglv1108` | Frontend & Profile Lead | Job Seeker profile management (US-02), PDF resume upload/preview/delete, Global CSS design system & responsive UI consistency (US-25), Anonymous Interview Review Hub (US-19) |
| **Nassim Saidi** | `40345885` | `@nassimsaidipro` | Backend & Recruiter Lead | Company profiles & multi-recruiter support, logo & banner upload/cropping, recruiter job postings CRUD & deadlines, cover letter attachment & recruiter applicant review panel with notes (US-14), backend unit tests |
| **Darwinsh Saint-Jean** | `40341644` | `@Darivaci` | Full-Stack Developer | Job model, Saved Jobs & bookmarks, Notification & deadline reminder system, Application history & analytics charts, AI Cover Letter generator |
| **Shaarav Dhingra** | `40297531` | `@shaaravd` | Full-Stack Developer | Job search & multi-criteria filtering (US-04), Application submission & status tracking pipeline (US-05), Candidate triage & filtering engine (US-15), Database cleanup & seeding utility (US-27) |
| **Andy Su** | `40226463` | `@su_andy` | Full-Stack & AI / QA | In-app direct messaging (US-07), AI mock interview evaluation (US-12), Recruiter notification templates & job closure workflow (US-20), Agile governance & documentation |
