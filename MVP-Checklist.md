# MVP Checklist

## Stack
Backend: FastAPI + SQLAlchemy + PostgreSQL | Frontend: Vite + React + TS + React Query | Auth: Auth0

---

## Tasks

<details>
<summary><b>Setup (0.5d)</b> ✅</summary>

- [x] Add ReadMe

</details>

<details>
<summary><b>Backend Scaffolding (1d)</b> ✅</summary>

- [x] Project structure: app/, models/, routes/, schemas/
- [x] Virtual env + install: FastAPI, Uvicorn
- [x] Database Connection: SQLAlchemy, Alembic, psycopg2, python-jose
- [x] CORS config
- [x] Add sample `.env.example` file for environment variables

</details>

<details>
<summary><b>Frontend Scaffolding (0.5d)</b> ✅</summary>

- [x] `npm create vite@latest frontend -- --template react-ts`
- [x] Install: React Router, React Query, Axios, @auth0/auth0-react
- [x] Project structure: components/, pages/, api/, types/
- [x] API client + React Query provider

</details>

<details>
<summary><b>User Authentication & Creation (2d)</b> ✅</summary>

- [x] Create Auth0 app + get credentials
- [x] Backend: User model with username field + migration
- [x] Backend: Auth0 token verification, protected routes
- [x] Backend: `/users/me` endpoints (POST/GET)
- [x] Backend: Auto-create user dependency
- [x] Frontend: Auth0Provider setup, login/logout
- [x] Frontend: Username selection modal
- [x] Frontend: User sync with backend
- [x] Test: signup → username → user created in DB

</details>

<details>
<summary><b>Connection (0.5d)</b> ✅</summary>

- [x] `.env` files (DB + API + Auth0 URLs)
- [x] Test end-to-end with auth

</details>

<details>
<summary><b>Login Page & User State (1d)</b> ✅</summary>

- [x] Login page component with Auth0 integration
- [x] Username validation and error handling
- [x] Cache user info in React Query
- [x] Display user info in navbar/header
- [x] Loading screen component
- [x] Test: logout clears cache

</details>

<details>
<summary><b>Demo User & Seeding (0.5d)</b> ✅</summary>

- [x] Seed demo user account in database
- [x] Enable demo login portal on login page
- [x] Test demo login flow

</details>

<details open>
<summary><b>Questions & Answers (3d)</b> 🔄 IN PROGRESS</summary>

- [x] Backend: Question, Answer, Topic models + migration
- [x] Backend: Question CRUD endpoints
- [x] Backend: Answer CRUD endpoints
- [x] Seed 3-5 sample questions with answers
- [x] Frontend: Questions list page
- [x] Frontend: Question detail page
- [ ] Frontend: Post question/answer forms
- [ ] Test full Q&A flow

</details>

<details>
<summary><b>Media Upload (1d)</b> ⏳ TODO</summary>

- [ ] Provision image hosting (AWS S3 or equivalent)
- [ ] Backend: Signed upload URL endpoint
- [ ] Backend: Persist image metadata (owner, entity type, URL)
- [ ] Frontend: Image upload component
- [ ] Attach images to questions and answers
- [ ] Enforce file size, type, and count limits

</details>

<details>
<summary><b>Search & Filtering (1d)</b> ⏳ TODO</summary>

- [ ] Backend: Search questions by keyword
- [ ] Backend: Filter questions (author, date, popularity)
- [ ] Backend: Pagination support
- [ ] Frontend: Search input with debounce
- [ ] Frontend: Filter and sort controls
- [ ] Sync search state with URL params

</details>

<details>
<summary><b>Deployment (1d)</b> ⏳ TODO</summary>

- [ ] Frontend deployment on Vercel
- [ ] Backend deployment + production database
- [ ] Configure Auth0 production callbacks and origins
- [ ] Configure environment variables (frontend + backend)
- [ ] Seed production demo data
- [ ] Smoke test auth, CRUD, media, and search flows

</details>

---

## Parking Lot
Voting system, user profiles, component library, testing

