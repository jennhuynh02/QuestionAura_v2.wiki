# QuestionAura - Setup Checklist

## Tech Decisions

**Backend**: FastAPI + SQLAlchemy + PostgreSQL  
**Frontend**: Vite + React + TypeScript + React Query  
**State**: React Query (server) + Context API (auth/UI)

---

### Setup (0.5d)
- [x] Add ReadMe

### Backend Scaffolding (0.5d)
- [ ] Virtual env + install: FastAPI, Uvicorn, SQLAlchemy, Alembic, psycopg2, python-jose
- [ ] Project structure: app/, models/, routes/, schemas/
- [ ] DB connection
- [ ] CORS config

### Frontend Scaffolding (0.5d)
- [ ] `npm create vite@latest frontend -- --template react-ts`
- [ ] Install: React Router, React Query, Axios, @auth0/auth0-react
- [ ] Project structure: components/, pages/, api/, types/
- [ ] API client + React Query provider

### User Creation & Auth0 (1-2d)
- [ ] Create Auth0 app + get credentials
- [ ] Backend: User model (with Auth0 user ID), first migration
- [ ] Backend: Auth0 token verification, protected routes
- [ ] Frontend: Auth0Provider setup, login/logout
- [ ] Test: login → token → protected routes → logout

### Connection (0.5d)
- [ ] `.env` files (DB + API + Auth0 URLs)
- [ ] Test end-to-end with auth

### View Questions (2d)
- [ ] Backend: Question, Answer, Vote models + migration
- [ ] Backend: `GET /questions` endpoint
- [ ] Backend: Seed 3-5 questions
- [ ] Frontend: Questions page + fetch/display
- [ ] Test in browser