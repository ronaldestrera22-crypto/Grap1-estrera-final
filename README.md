# FruitFresh

FruitFresh is a full-stack fruit shop application with strict customer/admin separation.

## Tech

- Frontend: React + Vite + React Router v6 + Tailwind CSS
- Backend: Node.js + Express + JWT
- Database: MySQL (`mysql2`)
- Auth: Email/password + Google OAuth (`@react-oauth/google` on frontend, `google-auth-library` on backend)

## Folder layout

```text
src/
  App.jsx
  contexts/
    AuthContext.jsx
  components/
    ProtectedRoute.jsx
  lib/
    api.js
  pages/
    customer/
      LoginPage.jsx
      RegisterPage.jsx
      CustomerDashboardPage.jsx
    admin/
      AdminLoginPage.jsx
      AdminDashboardPage.jsx
server/
  index.js
  db.js
  sql/
    users.sql
```

## Frontend routes

- `/login` customer login with email/password + Google sign-in
- `/register` customer registration + Google sign-in
- `/dashboard` customer dashboard (protected for `customer`)
- `/admin/login` admin login (email/password only)
- `/admin/dashboard` admin dashboard (protected for `admin`)

## Backend auth routes

- `POST /api/auth/register` customer registration
- `POST /api/auth/login` customer login only
- `POST /api/auth/admin/login` admin login only
- `POST /api/auth/google` Google customer login
- `POST /api/auth/google/callback` Google callback-compatible endpoint

## Role security

- JWT middleware checks token validity
- Role checks enforce route ownership
- Wrong-role requests are rejected in backend
- Frontend `ProtectedRoute` redirects users to role-correct dashboard/login

## Environment files

Create `.env` from:

- Root: `.env.example`
- Backend-only template: `server/.env.example`
- Frontend-only template: `src/.env.example`

Required keys include:

- `VITE_GOOGLE_CLIENT_ID`
- `VITE_API_URL`
- `JWT_SECRET`
- `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`
- `GOOGLE_CLIENT_ID`

## SQL

Use `server/sql/users.sql` for the users table (includes `google_id` and `role` as `customer/admin`).

## Run

Install dependencies:

```bash
npm install
```

Frontend:

```bash
npm run dev
```

Backend:

```bash
npm run server
```

Default ports:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:4000`
