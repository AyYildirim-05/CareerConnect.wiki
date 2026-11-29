# Setup & Demo Guide

This guide covers everything needed to install, configure, and run **CareerConnect** locally — including zero-config **Demo Mode** for quick testing and evaluation.

---

## Prerequisites

- **Node.js**: `v20.x` recommended (`v18.x` or higher supported)
- **npm**: `v9.x` or higher
- **Git**
- *(Optional)* **Firebase Firestore** service account credentials
- *(Optional)* **Google Gemini API Key** for live Generative AI responses

---

## 1. Clone & Install Dependencies

```bash
git clone https://github.com/AyYildirim-05/CareerConnect.git
cd CareerConnect

# Install root, Backend, and Frontend packages in one command
npm run install:all
```

---

## 2. Environment Configuration

### Backend (`Backend/.env`)

Create `Backend/.env` with the following configuration:

```env
PORT=5500
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=24h

# Database provider: "firebase" (default), "mock" (in-memory demo), or "postgres"
DB_PROVIDER=firebase

# --- Option A: Firebase Firestore via service account JSON (path relative to Backend/) ---
FIREBASE_SERVICE_ACCOUNT_PATH=config/firebase-service-account.json
FIREBASE_PROJECT_ID=your_firebase_project_id

# --- Option B: Firebase Firestore via inline environment variables ---
# FIREBASE_CLIENT_EMAIL=your_service_account_email
# FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# --- Option C: PostgreSQL (requires DB_PROVIDER=postgres) ---
# DATABASE_URL=postgresql://postgres:password@localhost:5432/careerconnect
# PG_SSL=false

# --- Generative AI (Google Gemini) ---
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-flash-lite-latest

# Optional tuning for Cover Letter generation:
# COVER_LETTER_MODEL=gemini-3.6-flash
# GEMINI_FALLBACK_MODEL=gemini-flash-lite-latest
# COVER_LETTER_TIMEOUT_MS=20000
```

> **Zero-Config Tip:** If you leave out all Firebase credentials (or set `DB_PROVIDER=mock`), the backend automatically boots in **In-Memory Demo Mode** with pre-seeded data — no external database setup required!

### Frontend (`Frontend/.env`)

Create `Frontend/.env`:

```env
REACT_APP_API_BASE_URL=http://localhost:5500/api
```

---

## 3. Running the Application

### Option A — Run Everything Together (Recommended)
From the repository root (uses `concurrently`):

```bash
npm run dev
```

### Option B — Run Services Separately

```bash
# Terminal 1: Backend API (http://localhost:5500)
cd Backend
npm run dev

# Terminal 2: Frontend App (http://localhost:3000)
cd Frontend
npm start
```

Verify the backend is healthy by visiting `http://localhost:5500/api/health`, then open the app at **`http://localhost:3000`**.

---

## 4. Demo Mode & Pre-Seeded Accounts

When running with the In-Memory Firestore Provider (`Backend/config/mockFirestore.js`), CareerConnect automatically seeds:
- **2 Demo Users** (one Job Seeker, one Recruiter)
- **CloudScale Technologies** (sample company profile)
- **52 Job Postings** across Canada covering multiple job types, work modes, and departments

| Role | Email | Password |
|---|---|---|
| **Job Seeker** | `jobseeker@careerconnect.com` | `Password123!` |
| **Recruiter** | `recruiter@careerconnect.com` | `Password123!` |

### Recommended Quick Walkthrough
1. **Sign in as Job Seeker (`jobseeker@careerconnect.com`)**:
   - Visit `/profile` or `/resume-management` to upload a PDF resume and inspect/edit the parsed JSON profile.
   - Browse `/jobs`, filter by location or work mode, bookmark a job, run **AI Job Compatibility & Skill-Gap Analysis**, or launch an **Automated Mock Interview** and evaluate your answers.
   - Generate a tailored cover letter on `/cover-letter`, apply to a job with it attached, and track progress on `/dashboard` and `/application-analytics`.
2. **Sign in as Recruiter (`recruiter@careerconnect.com`)**:
   - Manage your company profile, logo, and banner at `/recruiter/company`.
   - Create or edit job postings with deadlines at `/recruiter/jobs`.
   - Open an active posting's **Applicant Review Panel**, inspect submitted resumes and cover letters, add internal notes, and update candidate statuses using customizable notification templates.
   - Message candidates directly via `/messages`.

---

## 5. Useful Root NPM Scripts

| Command | Description |
|---|---|
| `npm run install:all` | Installs dependencies for root, `Backend/`, and `Frontend/` |
| `npm run dev` / `npm start` | Starts Backend (`nodemon`) and Frontend (`react-scripts`) concurrently |
| `npm run start:backend` | Starts only the Backend server in dev mode |
| `npm run start:frontend` | Starts only the Frontend React dev server |
| `npm test` | Runs the full Backend test suite (`node --test`) |
