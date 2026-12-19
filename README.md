# Crystal People Lite

A React + Supabase prototype for monthly performance check-ins for a 20-person team. It includes a hardcoded demo login, a manager review workflow, an employee feedback timeline, and optional AI-generated coaching insights using Google's Gemini API.

## Features

- Two demo roles: Manager and Employee.
- Manager can select a team member, score Output Quality, Attendance, and Teamwork from 1–5, add written feedback, and submit a monthly review.
- One review per employee per month. Saving the same employee/month updates the existing review.
- Employee sees only their own review history in a monthly timeline.
- Team overview with review coverage, average score, recent reviews, and a performance snapshot.
- Gemini-powered review summary, strengths, and suggested improvement actions.
- Supabase persistence. If Supabase is not configured, the app uses browser localStorage so the prototype can still be explored.

## Run locally

Requirements: Node.js 18+ and npm.

```bash
npm install
cp .env.example .env
npm run dev
```

Open the local URL printed by Vite.

## Demo accounts

| Role | Email | Password |
|---|---|---|
| Manager | manager@crystal.demo | manager123 |
| Employee | aarav@crystal.demo | employee123 |

All 20 employee demo accounts use `employee123`. Their email addresses are listed in `src/data.js`.

## Configure Supabase

1. Create a Supabase project.
2. Open the SQL Editor and run `supabase/schema.sql`.
3. In Project Settings → API, copy the Project URL and anon/public key.
4. Add them to `.env`:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

5. Restart the Vite development server.

The table stores employee identity, review month, three integer scores, manager comment, and timestamp. A unique constraint prevents duplicate monthly reviews for the same employee.

### Prototype security note

This assignment explicitly allows hardcoded users and does not require a full auth system. Therefore, the supplied SQL policies allow anonymous prototype reads and writes. The employee filtering in the UI is a demonstration convenience, **not a security boundary**. Before production use, integrate Supabase Auth, associate authenticated users with employee records, enforce role/employee access in RLS, and remove anonymous write access.

## Configure Gemini AI

1. Create an API key in Google AI Studio: https://aistudio.google.com/app/apikey
2. Add it to `.env`:

```env
VITE_GEMINI_API_KEY=YOUR_GEMINI_API_KEY
```

3. Restart the app.

The AI feature uses Gemini 3.5 Flash-Lite through the Google Generative Language REST API. It receives the selected review's scores and manager comment and returns a short summary, strengths, and actionable improvement suggestions. It does not change scores or make employment decisions. API availability, quotas, and model access depend on Google's current free-tier terms.

**Key handling:** Vite exposes `VITE_*` values to the browser bundle. This is acceptable only for a demo API key with suitable restrictions/quotas. For production, move Gemini calls to a server-side function and keep the key secret.

## Build

```bash
npm run build
npm run preview
```

The production build is generated in `dist/`.

## Deployment

Deploy the repository to Vercel or Netlify as a Vite app. Set the three environment variables in the hosting dashboard. Build command: `npm run build`; output directory: `dist`.

## Suggested production improvements

- Replace hardcoded login with Supabase Auth and manager/employee roles.
- Enforce row-level security for employee-specific data.
- Add audit history and review edit permissions.
- Move AI requests to a server-side function, redact unnecessary personal data, and log consent.
- Add tests for review validation, role access, and monthly upsert behavior.
- Add pagination and export for larger teams.
