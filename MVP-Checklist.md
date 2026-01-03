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

<details open>
<summary><b>Login Page & User State (1d)</b> 🔄 IN PROGRESS</summary>

- [x] Login page component with Auth0 integration
- [x] Username validation and error handling
- [x] Cache user info in React Query
- [x] Display user info in navbar/header
- [ ] Loading screen component
- [x] Test: logout clears cache

</details>

<details>
<summary><b>Demo User & Seeding (0.5d)</b> ⏳ TODO</summary>

- [ ] Seed demo user account in database
- [ ] Enable demo login portal on login page
- [ ] Seed 3-5 sample questions with answers
- [ ] Test demo login flow

</details>

<details>
<summary><b>Questions & Answers (3d)</b> ⏳ TODO</summary>

- [ ] Backend: Question, Answer, Vote models + migration
- [ ] Backend: Question CRUD endpoints
- [ ] Backend: Answer CRUD endpoints
- [ ] Frontend: Questions list page
- [ ] Frontend: Question detail page
- [ ] Frontend: Post question/answer forms
- [ ] Test full Q&A flow

</details>

---

## Parking Lot
Voting system, search/filtering, user profiles, media upload (S3/Cloudinary), component library, deployment, testing

---

**Next**: Complete user state caching + demo user setup 