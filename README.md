# QP-Gen: AI Question Paper Generator

QP-Gen helps an engineering college department produce exam question papers. It turns question banks and syllabi into structured, Bloom's-taxonomy-tagged questions, drafts **VTU-style semester-end and internal papers** from them (with Google Gemini writing any missing questions), and takes each paper through a **professor → HOD → Controller of Examinations** review and release workflow, ending in a print-ready PDF.

It was built for SJB Institute of Technology (SJBIT) and is multi-tenant: each institution is a tenant with its own users and data.

## Features

### Question banks

- **Upload a question bank** as PDF, DOCX, XLSX, CSV or TXT. The parser pulls out the question text, marks, module (`M1`–`M5`, "Module 2", "Unit 3" and similar) and embedded images.
- **Bloom's level tagging (L1–L6):** each question gets a revised-Bloom's level based on the cognitive task it asks for, not just the verbs it contains. Levels proposed by the AI are checked against these rules.
- **HOD review:** questions start as candidates. The HOD edits, approves or approves all, and only approved questions are used in papers.
- **Generate a bank from a syllabus:** upload a syllabus PDF (and optional module notes) and the AI drafts about 300 review candidates in batches of 10. Generation jobs show live progress and can be resumed or abandoned. Each job has a cap on AI calls and tokens, and its actual usage is recorded.
- **Seed a bank from the command line:**
  ```bash
  node scripts/seedQuestionBank.js <file> --tenant <id> --course OS --department ISE \
    --semester 4 --code 23ISI404 [--approve] [--dry-run]
  ```

### Paper generation

- Pick the department, semester and subject, then the format: the **Standard VTU format** or a **custom format**. Custom header formats can be extracted from an uploaded model paper (DOCX or PDF).
- Paper shapes:
  - **Semester End Examination:** 5 modules, 100 marks, 3 hours
  - **Internal Assessment:** 2 modules, 50 marks, 90 minutes
- Each module is split into two to three questions that add up exactly to the section's marks. Bank questions are used first, L1/L2 marks are capped, and any shortfall becomes new **L3 (Apply)** questions written by Gemini from the syllabus and notes.
- An AI summary and analysis of the generated paper, plus warnings about anything the generator had to compromise on.

### Review and release

| Role | Can do |
| --- | --- |
| `professor` | Generate, save and download drafts |
| `hod` | Manage question banks, syllabi, notes and templates; review drafts; comment, request changes or approve |
| `controller_of_exams` | Comment on drafts, **release** approved papers, save final papers |
| `tenant_admin`, `print_admin`, `super_admin` | Defined in the schema; `super_admin` passes every role check |

- Drafts are stored **AES-256-GCM encrypted**.
- Releasing a paper sets an embargo time and records a SHA-256 hash of the paper. Anyone can check a printed paper's authenticity on the public **`/verify`** page.
- PDFs are rendered with Puppeteer (headless Chrome).
- Sign-in is passwordless: a one-time code is emailed with EmailJS, and the session is a JWT in an HTTP-only cookie. Actions are written to an audit log, and the API is rate-limited.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | Next.js 16 (static export), React 19, TypeScript, Tailwind CSS 4, Framer Motion, Recharts, Lucide |
| Backend | Node.js 22, Express 5, Multer, pdf-parse, Mammoth, xlsx, csv-parser, Puppeteer, jsonwebtoken |
| AI | Google Gemini (`@google/genai`, several keys rotated) with an OpenRouter fallback |
| Data | Firebase Admin / Firestore (question banks, questions, syllabi, notes, drafts, final papers, generation jobs), Supabase Postgres (tenants, users, roles, audit logs, OTPs) and Supabase Storage (uploaded source files and images) |
| Hosting | Firebase Hosting (frontend, deployed by GitHub Actions on push to `main`), Render (backend, Docker) |

## Getting started

### Prerequisites

- Node.js 22 (the backend Docker image uses `node:22-slim`)
- A Firebase project with Firestore, and a service-account key
- A Supabase project. Run `backend/src/config/supabase-schema.sql` in its SQL editor to create the tenant, user, audit-log and OTP tables, then add your tenant and users with their roles.
- An EmailJS service and template (fields `{{email}}`, `{{otp}}`, `{{time}}`)
- One or more Google Gemini API keys, and optionally an OpenRouter key

### Backend

```bash
cd backend
cp .env.example .env    # fill in Firebase, Supabase, JWT, EmailJS and AI keys
npm install
npm run dev             # http://localhost:5000 (node --watch)
```

`.env.example` documents every variable: `FIREBASE_SERVICE_ACCOUNT`, `FIREBASE_STORAGE_BUCKET`, `SUPABASE_URL`, `SUPABASE_KEY`, `JWT_SECRET`, `JWT_EXPIRY`, the `EMAILJS_*` keys, `GEMINI_API_KEYS` (comma-separated), `OPENROUTER_API_KEY`, the AI model names and the timeout and rate settings. In Supabase Storage, create the buckets `syllabi`, `notes`, `source_files` (private) and `images` (readable, for printed images).

### Frontend

```bash
cd frontend
npm install
npm run dev             # http://localhost:3000
```

The frontend calls `NEXT_PUBLIC_API_URL`, or `http://localhost:5000` if it is not set.

### Tests

```bash
cd backend
npm test                # Jest: parser, Bloom classifier, generators, draft workflow, OTP routes and more
```

## Deployment

- **Frontend:** `next build` produces a static export in `frontend/out`, which `firebase.json` serves. `.github/workflows/firebase-hosting-merge.yml` builds and deploys it on every push to `main`, and the pull-request workflow deploys preview channels.
- **Backend:** `render.yaml` defines production and staging Docker services rooted at `backend/`. The `Dockerfile` installs Google Chrome for Puppeteer.

## Project structure

```
backend/
├── server.js                 # Express app, OTP auth routes, route mounting
├── src/
│   ├── routes/               # upload (question banks), syllabus, notes, template, draft
│   ├── controllers/          # request handlers for each route
│   ├── services/             # parser, Bloom classifier, paper generator, question-bank generator,
│   │                         # structured AI calls and key manager, PDF, email, generation jobs
│   ├── middleware/           # JWT auth and role checks, rate limiting, audit log
│   ├── config/               # Firebase Admin, Supabase client, Supabase schema
│   └── utils/cryptoUtils.js  # AES-256-GCM encryption and SHA-256 hashing
├── scripts/seedQuestionBank.js
├── tests/                    # Jest test suite
└── Dockerfile
frontend/
└── src/
    ├── app/                  # main app (page.tsx), login, verify
    ├── components/           # ExamSelector, GenerationProgress
    ├── context/AuthContext.tsx
    └── lib/                  # API client and shared types
```
