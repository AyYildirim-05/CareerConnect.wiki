# Features & User Guide

CareerConnect organizes its functionality around two primary user roles — **Job Seekers** and **Recruiters** — supported by shared communication tools and a comprehensive **Generative AI Suite**.

---

## 1. Authentication & Role-Based Access (US-01)

- Users register at `/register` and choose either **Job Seeker** or **Recruiter**.
- Passwords are salted and hashed with `bcryptjs`; authenticated sessions use signed JWT tokens stored in `AuthContext`.
- Frontend routes are guarded by `ProtectedRoute` (`allowedRoles`), and backend endpoints enforce `authenticateToken` and `authorizeRoles(...)`.

---

## 2. Job Seeker Workflows

### Profile & PDF Resume Management (US-02)
- **Profile Page (`/profile`)**: Edit full name, phone, location, bio, and skills. Upload, preview in-browser, replace, or delete a PDF resume (`ProfileResumeManager.js`).
- **Resume Management (`/resume-management`)**: Dedicated hub combining PDF upload, automated parsing, structured JSON editing, and AI resume feedback.

### Automated PDF Resume Parsing & Editable JSON Profile (US-21)
- Uploading a PDF triggers `ResumeParserService` (`pdf-parse`), extracting structured sections (personal info, summary, work experience, education, projects, skills, links) into JSON.
- Candidates can manually refine every extracted field inside `ResumeProfileEditor.js`, save changes directly to Firestore, upload an existing JSON resume, or download their structured profile as a `.json` file.

### Job Search, Filtering & Saved Jobs (US-04)
- **Job Listings (`/jobs`)**: Debounced search (`useDebounce`) with multi-criteria filters (keyword, location, category/department, work mode, employment type, company) plus `Best Match (100% → 0%)` / `Newest First` sorting (`US-36`).
- **Saved Jobs (`/saved-jobs`)**: Bookmark or unbookmark postings from any job card (`BookmarkButton.js`).
- **Automated Deadline Alerts**: `Backend/services/deadlineService.js` runs on startup and every 24 hours to check upcoming `0–3 day` deadlines on saved jobs with reminder deduplication and notifies seekers before postings expire.

### Application Submission, Withdrawal, Tracking & Analytics (US-05, US-32, US-33)
- **Apply & Withdraw (`ApplyButton.js`)**: Submit applications using a stored resume and an optional manual or AI-generated cover letter (with an immediate confirmation toast). Duplicate applications per `(userId, jobId)` are prevented. Once applied, candidates can click **Remove** to withdraw atomically with a confirmation dialog, toast feedback, and in-app notifications.
- **Application Tracker (`/application-tracking`, `ApplicationTracker.js`)**: Monitor application statuses across the 5-stage funnel (`Applied` → `Under Review` → `Interview` → `Offered` → `Rejected`), cancel active applications with confirmation and toast feedback, and inspect archived job snapshots if a posting is later closed or edited.
- **Application Analytics (`/application-analytics`)**: Visualizes application volume, conversion rates, and status breakdowns via `ApplicationCharts.js`.

### Anonymous Interview Review Hub (US-19)
- **Company Interview Reviews (`/companies/:id`, `InterviewReviewHub.js`)**: Job seekers who are eligible for a company can submit, edit, and delete anonymous interview reviews (difficulty, outcome, rating, and feedback) visible on public company pages.

---

## 3. Recruiter & Company Workflows

### Company Profiles, Multi-Recruiter Support & Branding
- **Company Setup (`/recruiter/company`)**: Recruiters without a company can create a new company profile (with duplicate-name protection) or **join an existing company** so multiple recruiters can collaborate under the same organization.
- **Logo & Banner Cropping (`ImageCropper.js`)**: Upload and crop company logos and banners (`PNG`, `JPEG`, `WebP`) with live preview and delete support.
- **Public Company Directory (`/companies`, `/companies/:id`)**: Job seekers can browse companies and inspect active openings per company.

### Job Posting Lifecycle & Deadlines (`/recruiter/jobs`)
- Create draft or published postings (`JobPostingForm.js`), edit existing postings, set **application deadlines**, publish drafts, close active roles, or delete postings.
- Updating a company's name automatically propagates the updated name across its job postings.

### Applicant Review Panel, Triage & Notification Templates (US-14, US-15, US-20, US-34)
- **Recruiter Profile (`/profile`, US-35)**: Recruiters can view and edit their personal professional details alongside their company profile.
- **Applicant Review (`ApplicantReviewPanel.js`)**: Inspect each candidate's profile, resume, and submitted cover letter (including whether it was manually written or AI-assisted), and filter applicants by status (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`), date range, keyword, and technical skill tags (`SkillTagFilter.js`).
- **Internal Team Notes**: Recruiters belonging to the same company can add and read private notes on any applicant for their company's postings.
- **Status Pipeline & Templates (`NotificationTemplateModal.js`)**: Transition candidates across `Applied`, `Under Review`, `Interview`, `Offered`, and `Rejected` (or close a job posting to notify remaining candidates) with customizable message templates and placeholder substitution.

---

## 4. Communication & Notifications

- **In-App Direct Messaging (`/messages`, US-07, US-31)**: Start conversations and exchange messages directly between Job Seekers and Recruiters via `Messages.js`, with per-user soft delete, clear history, and automatic mutual Firestore batch purge once all participants delete a conversation.
- **In-App Notification Center**: Accessible from `Navbar.js` (refreshing on a 30s interval and immediately after application submit/withdraw actions via `cc-notifications-refresh`), surfacing alerts for new job applications (`application_submitted`), application withdrawals (recruiter `application_withdrawn` and seeker `application_withdrawn_confirmation`), application status changes, and upcoming `0–3 day` saved-job deadlines, with individual read toggles, **Mark All Read**, and **Clear All** actions.

---

## 5. Generative AI Suite

### AI Resume Feedback & Critique (`ResumeFeedbackCard.js`)
- Evaluates a candidate's PDF resume or stored JSON profile against a specified target role.
- Returns structured **Strengths**, **Missing Keywords**, and **Actionable Revisions**.

### AI Job Compatibility & Skill-Gap Analyzer (`JobMatchWidget.js`, `SkillGapAnalysisPanel.js`)
- Available on job listings to evaluate how well a candidate's resume matches a specific job posting.
- Produces a visual compatibility progress badge (`CompatibilityProgressBadge.js`), matched skills, missing skills, and concrete recommendations.
- Backed by `localCompatibilityAnalyzer.js` as a seamless fallback when Gemini API access is unavailable.

### AI Cover Letter Generator (`/cover-letter`, `CoverLetterGenerator.js`)
- Generates a polished, tailored **3-paragraph cover letter** using the candidate's saved resume profile (or pasted resume text) and a target job posting/description.
- Protected by input sanitization (`sanitize.js`) and per-user rate limiting (burst + hourly limits).
- Can be generated standalone or attached directly during job application submission.

### Automated Mock Interview Engine & 100-Point Evaluation (`MockInterviewModal.js`, `MockInterviewScorecard.js`, US-12)
- **Question Generation**: Launches a job-specific interview with **5 structured questions** (3 technical/role-specific + 2 behavioral STAR questions) derived from the job description and requirements.
- **Dynamic Question Additions**: Candidates can generate additional AI questions or insert their own custom practice questions mid-session.
- **Transcript Persistence**: Sequential answers are saved to Firestore so candidates can resume sessions anytime.
- **AI Rubric Evaluation & Saved Critiques**: Grades candidate transcripts on a **100-point scale** with letter grades, per-question rubric breakdowns, and suggested "Better Answers" for low-scoring responses. Candidates can save evaluations and revisit them anytime in `SavedCritiques.js`.
