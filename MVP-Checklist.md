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
<summary><b>User Creation & Auth0 (1d)</b> ✅</summary>

- [x] Create Auth0 app + get credentials
- [x] Backend: User model (with Auth0 user ID), first migration
- [x] Backend: Auth0 token verification, protected routes
- [x] Frontend: Auth0Provider setup, login/logout
- [x] Test: login → token → protected routes → logout

</details>

<details>
<summary><b>Frontend Scaffolding (0.5d)</b> ✅</summary>

- [x] `npm create vite@latest frontend -- --template react-ts`
- [x] Install: React Router, React Query, Axios, @auth0/auth0-react
- [x] Project structure: components/, pages/, api/, types/
- [x] API client + React Query provider

</details>

<details>
<summary><b>Connection (0.5d)</b> ✅</summary>

- [x] `.env` files (DB + API + Auth0 URLs)
- [x] Test end-to-end with auth

</details>

<details open>
<summary><b>Design & UI - Login Page (0.5d)</b> 🔄 IN PROGRESS</summary>

**Figma Make:**
- [x] Reference original QuestionAura design
- [x] Design login page in Figma Make
- [ ] Set up design tokens (colors, typography, spacing)
- [ ] Create component library for reusable elements
- [ ] Export components/design system

**Frontend Implementation:**
- [x] Create Login page component
- [ ] Style with design tokens from Figma
- [ ] Integrate Auth0 login button
- [ ] Add loading and error states
- [ ] Responsive design (mobile/desktop)

**Testing:**
- [ ] Test login page UI on different screen sizes
- [ ] Verify design matches Figma mockup

</details>

<details>
<summary><b>User Persistence & Caching (1d)</b> ⏳ TODO</summary>

**Backend:**
- [ ] `POST /users` - Create user in DB after first Auth0 login
- [ ] `GET /users/me` - Get current user from DB
- [ ] Middleware/dependency to auto-create user if doesn't exist

**Frontend:**
- [ ] Handle Auth0 redirect/callback properly
- [ ] API client with automatic auth token headers
- [ ] Create user in DB on first login (call POST /users)
- [ ] Cache user info in React Query
- [ ] Display user info in UI

**Testing:**
- [ ] Test: user created in DB on first login
- [ ] Test: user info cached and persists on refresh
- [ ] Test: logout clears cache

</details>
<details>
<summary><b>View Questions (2d)</b> ⏳ TODO</summary>

- [ ] Backend: Question, Answer, Vote models + migration
- [ ] Backend: `GET /questions` endpoint
- [ ] Backend: Seed 3-5 questions
- [ ] Frontend: Questions page + fetch/display
- [ ] Test in browser

</details>

---

## Parking Lot
Post questions/answers, voting, search, images, deployment, testing

---

**Next**: User persistence & caching