# API Reference

Base URL (local development): **`http://localhost:5500/api`**

Protected endpoints require an `Authorization: Bearer <JWT_TOKEN>` header. Role restrictions are noted in the **Access** column.

---

## Health Check

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/health` | Public | Verifies API availability (`{ status: "OK" }`) |

---

## Authentication (`/api/auth`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register a new `Job Seeker` or `Recruiter` account |
| `POST` | `/api/auth/login` | Public | Authenticate with email/password and receive a JWT |
| `GET` | `/api/auth/me` | Authenticated | Return current logged-in user details and profile |

---

## Job Seeker Profile & Resume File (`/api/profile`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/profile` | Job Seeker | Fetch authenticated job seeker's profile |
| `PUT` | `/api/profile` | Job Seeker | Update profile details (name, bio, phone, location, skills) |
| `POST` | `/api/profile/resume` | Job Seeker | Upload a PDF resume (`multipart/form-data`, field: `resume`) |
| `GET` | `/api/profile/resume` | Job Seeker | Preview/stream the uploaded PDF resume |
| `DELETE` | `/api/profile/resume` | Job Seeker | Remove the stored profile PDF resume |

---

## Resume Parsing, JSON Profile & AI Feedback (`/api/resumes`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/resumes/upload` | Optional Auth | Upload PDF (`resume`), parse into structured JSON, and sync if authenticated |
| `POST` | `/api/resumes/feedback` | Optional Auth | Run GenAI resume critique against a target role (accepts PDF or JSON) |
| `POST` | `/api/resumes/upload-json` | Authenticated | Upload structured JSON resume profile directly to Firestore |
| `GET` | `/api/resumes/profile` | Authenticated | Retrieve parsed/edited JSON resume profile |
| `PUT` | `/api/resumes/profile` | Authenticated | Save manual edits to structured JSON resume profile |
| `GET` | `/api/resumes/download` | Authenticated | Download structured resume profile as a `.json` file |

---

## Companies (`/api/companies`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/companies` | Authenticated | List all companies |
| `GET` | `/api/companies/:id` | Authenticated | Fetch a specific company page and its details |
| `GET` | `/api/companies/mine` | Recruiter | Get the recruiter's owned or joined company |
| `POST` | `/api/companies` | Recruiter | Create a new company (prevents duplicate names) |
| `PUT` | `/api/companies/mine` | Recruiter | Update company details (propagates name changes to jobs) |
| `POST` | `/api/companies/:id/join` | Recruiter | Join an existing company as a collaborating recruiter |
| `PUT` | `/api/companies/mine/logo` | Recruiter | Upload/replace company logo (`multipart/form-data`, field: `logo`) |
| `DELETE` | `/api/companies/mine/logo` | Recruiter | Remove company logo |
| `PUT` | `/api/companies/mine/banner` | Recruiter | Upload/replace company banner (`multipart/form-data`, field: `banner`) |
| `DELETE` | `/api/companies/mine/banner` | Recruiter | Remove company banner |

---

## Job Postings, Bookmarks & AI Job Match (`/api/jobs`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/jobs` | Authenticated | List and filter published job postings (supports keyword, location, category/department, type, workMode filters) |
| `GET` | `/api/jobs/recommendations` | Job Seeker | Rank published jobs from `100%` down to `0%` compatibility (`US-36`) |
| `GET` | `/api/jobs/mine` | Recruiter | List all postings owned by the recruiter/company (including drafts) |
| `GET` | `/api/jobs/saved` | Authenticated | List authenticated user's bookmarked jobs |
| `GET` | `/api/jobs/:id` | Authenticated | Fetch full details of a single job posting |
| `GET` | `/api/jobs/:id/applicants` | Recruiter | Filter and sort applicants for posting `:id` (`status`, `startDate`, `endDate`, `skill`, `experience`, `location`, `keyword`, `sortBy`, `order`) |
| `GET` / `POST` | `/api/jobs/:id/match` | Authenticated | Run AI Compatibility & Skill-Gap analysis for the user against job `:id` |
| `POST` | `/api/jobs/:id/save` | Authenticated | Bookmark a published job posting |
| `DELETE` | `/api/jobs/:id/save` | Authenticated | Remove a job from saved bookmarks |
| `POST` | `/api/jobs` | Recruiter | Create a new job posting (supports optional deadline) |
| `PUT` | `/api/jobs/:id` | Recruiter | Update an existing job posting |
| `PATCH` | `/api/jobs/:id/publish` | Recruiter | Publish a draft job posting |
| `DELETE` | `/api/jobs/:id` | Recruiter | Delete a job posting |

---

## Applications & Recruiter Pipeline (`/api/applications`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/applications` | Job Seeker | Submit application for a job (with resume + optional cover letter) |
| `GET` | `/api/applications/mine` | Job Seeker | List all applications submitted by the job seeker |
| `GET` | `/api/applications/stats` | Job Seeker | Retrieve application counts and funnel analytics stats |
| `GET` | `/api/applications/:id/job-details` | Job Seeker | View archived job details associated with an application |
| `DELETE` | `/api/applications/job/:jobId` | Job Seeker | Withdraw/cancel application by job ID and send withdrawal notifications (`US-32`) |
| `DELETE` | `/api/applications/:id` | Job Seeker | Withdraw/cancel application by application ID and send withdrawal notifications (`US-32`) |
| `GET` | `/api/applications/job/:jobId` | Recruiter | List all applicants for a job posting |
| `GET` | `/api/applications/:id/applicant` | Recruiter | View applicant details, resume, and cover letter |
| `GET` | `/api/applications/:id/notes` | Recruiter | List internal company notes on an application |
| `POST` | `/api/applications/:id/notes` | Recruiter | Add an internal review note to an application |
| `GET` | `/api/applications/notification-templates` | Recruiter | Fetch customizable notification message templates |
| `PATCH` | `/api/applications/:id/status` | Recruiter | Update application status (`Applied`/`Under Review`/`Interview`/`Offered`/`Rejected`) and notify candidate |
| `POST` | `/api/applications/job/:jobId/close` | Recruiter | Close a published job posting and notify remaining candidates |

---

## Anonymous Interview Reviews (`/api/company-reviews`, US-19)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/company-reviews/company/:companyId` | Public | List anonymous interview reviews for a company |
| `GET` | `/api/company-reviews/eligibility/:companyId` | Job Seeker | Check whether the current job seeker is eligible to review the company |
| `POST` | `/api/company-reviews` | Job Seeker | Submit a new anonymous interview review |
| `PUT` | `/api/company-reviews/:id` | Job Seeker | Update an existing review owned by the user |
| `DELETE` | `/api/company-reviews/:id` | Job Seeker | Delete an existing review owned by the user |

---

## Direct Messaging (`/api/conversations`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/conversations` | Authenticated | List active conversations for the current user |
| `POST` | `/api/conversations` | Authenticated | Start or retrieve a conversation with another user |
| `GET` | `/api/conversations/:id/messages` | Authenticated | Fetch message history for a conversation |
| `POST` | `/api/conversations/:id/messages` | Authenticated | Send a message in a conversation |
| `DELETE` | `/api/conversations/:id` | Authenticated | Soft-delete a conversation for the user (auto-purges once all participants delete, `US-31`) |
| `DELETE` | `/api/conversations` | Authenticated | Clear all conversations for the user (`US-31`) |

---

## Notifications (`/api/notifications`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/notifications` | Authenticated | List notifications for the authenticated user |
| `PATCH` | `/api/notifications/read` | Authenticated | Mark all notifications as read |
| `PATCH` | `/api/notifications/:id/read` | Authenticated | Mark a single notification as read |
| `DELETE` | `/api/notifications` | Authenticated | Clear all notifications |

---

## Automated Mock Interviews & Evaluation (`/api/mock-interviews` & `/api/interviews`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/mock-interviews/job/:jobId/start` | Authenticated | Start or resume a 5-question AI mock interview for a job |
| `GET` | `/api/mock-interviews/job/:jobId` | Authenticated | List past mock interview sessions for a job |
| `GET` | `/api/mock-interviews/:interviewId` | Authenticated | Retrieve a specific mock interview session and transcript |
| `PUT` | `/api/mock-interviews/:interviewId` | Authenticated | Save/update sequential candidate answers (transcript) |
| `POST` | `/api/mock-interviews/:interviewId/questions` | Authenticated | Add a new AI-generated or custom question to the session |
| `POST` | `/api/mock-interviews/:interviewId/evaluate` | Authenticated | Run 100-point rubric AI evaluation on the interview transcript |
| `PATCH` | `/api/mock-interviews/:interviewId/evaluation/save` | Authenticated | Bookmark or unbookmark an interview critique |
| `GET` | `/api/mock-interviews/evaluations/saved` | Authenticated | List all saved mock interview evaluations |

---

## Generative AI Utilities (`/api/ai`)

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/ai/cover-letter` | Job Seeker *(Rate-limited)* | Generate a tailored 3-paragraph cover letter from resume text or saved JSON profile (`2 req / 10s` burst, `10 req / hr` hourly limit) |
