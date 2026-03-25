# SLU Alumni Connect

SLU Alumni Connect is a full-stack alumni engagement prototype for Saint Louis University built with Next.js 16, React 19, TypeScript, and Tailwind CSS 4. It brings alumni discovery, event management, mentorship, donations, messaging, notifications, profile management, and admin analytics into one application.

This repository is best understood as a polished demo platform with real UI coverage and realistic seeded data. The current runtime is mostly JSON-backed and file-persistent, while Prisma is included as the migration path toward a proper database-backed production system.

## Snapshot

- 3,510 alumni profiles loaded from seeded data
- 150 event records
- 2,100 donation records
- 950 mentorship records
- Student/alumni and admin experiences in the same app
- File-backed writes for local demo workflows such as registration, messages, notifications, campaigns, connections, approvals, and RSVPs

## What the App Covers

- Alumni directory with search, filters, profile cards, connection requests, quick views, and admin CRUD actions
- Event discovery, RSVP flows, event creation, deletion, analytics, and admin settings
- Mentorship marketplace with mentor discovery, mentor applications, request/approval flows, ratings, and admin analytics
- Donation campaigns, quick donate flows, donor history, and campaign analytics
- Messaging inbox with thread view, unread/read states, and notifications
- Notification center with in-app read tracking and optional email notifications
- Profile editing with profile-completeness scoring and sync back into the directory dataset
- Admin dashboard for platform metrics, user oversight, event summaries, and donation snapshots

## Current Architecture

The app has two layers of persistence:

1. Seeded domain data
   - Stored under `src/data` in JSON form
   - Includes alumni, events, donations, mentorship, RSVP, and engagement datasets

2. Runtime demo data
   - Also stored under `src/data`
   - Includes messages, notifications, connections, approved mentors, mentor applications, mentorship requests, registered users, session events, session RSVPs, and campaign records

In practice, this means the app behaves like a stateful local prototype:

- reads come from JSON fixtures and service classes in `src/lib`
- many writes are persisted directly to tracked JSON files
- some UI settings are kept in browser `localStorage`
- auth state is persisted on the client with Zustand

Prisma, SQLite, migrations, and a seed script are included, but the default app flow does not currently depend on Prisma for most runtime features.

## Tech Stack

- Next.js 16 with the App Router
- React 19
- TypeScript
- Tailwind CSS 4
- Radix UI primitives and custom UI components
- Zustand for client auth state
- Recharts for analytics dashboards
- Prisma with SQLite scaffold
- File-backed JSON services for local demo persistence

## Repository Layout

```text
.
|- prisma/
|  |- migrations/
|  |- schema.prisma
|  |- seed.ts
|  `- dev.db
|- public/
|- scripts/
|  `- validate-features.ts
|- src/
|  |- app/
|  |  |- admin/
|  |  |- api/
|  |  |- directory/
|  |  |- donate/
|  |  |- events/
|  |  |- login/
|  |  |- mentorship/
|  |  |- messages/
|  |  |- notifications/
|  |  |- profile/
|  |  `- signup/
|  |- components/
|  |- data/
|  |- hooks/
|  |- lib/
|  `- stores/
|- ANALYSIS_REPORT.md
|- DELETE_TESTING_GUIDE.md
|- PROJECT_COMPLETE_ANALYSIS.md
|- env.example
`- package.json
```

## Important Pages

- `/` - marketing-style landing page with live summary stats
- `/login` - demo sign-in
- `/signup` - self-registration flow
- `/directory` - alumni discovery, filters, analytics, and admin actions
- `/events` - event browsing, RSVP, admin management, and event analytics
- `/mentorship` - mentor discovery, requests, applications, approvals, and analytics
- `/donate` - campaigns, donor history, and fundraising analytics
- `/messages` and `/messages/[id]` - inbox and thread views
- `/notifications` - notification feed
- `/profile` - profile editing and completeness scoring
- `/admin` - admin-only dashboard

## Important API Areas

This is not an exhaustive list, but these are the core route groups:

- `/api/auth/*` - demo login and registration
- `/api/directory` and `/api/directory/[id]` - alumni reads and admin updates
- `/api/events`, `/api/events/[id]`, `/api/events/[id]/rsvp`, `/api/events/stats`
- `/api/mentorship`, `/api/mentorship/*` - mentors, applications, requests, approvals, analytics
- `/api/donations` and `/api/donations/campaigns`
- `/api/messages` and `/api/messages/[id]`
- `/api/notifications`, `/api/notifications/send`, `/api/notifications/newsletter`
- `/api/profile/*`
- `/api/admin/*`
- `/api/stats`
- `/api/connections`

## Demo Authentication

The current auth flow is intentionally simple and meant for local demos.

- Admin login: `admin@slu.edu` / `admin123`
- Alumni login: any existing email in `src/data/slu_alumni_data.json` with password `password123`
- Newly registered users keep the password they entered at signup and are persisted to `src/data/registered_users.json`

Important note:

- Server-side identity is resolved from the `x-user-email` request header in demo APIs
- Client auth state is stored in Zustand and persisted in browser storage
- This is not production-grade authentication

## Local Setup

### Prerequisites

- Node.js 20+ recommended
- npm 10+ recommended
- A writable filesystem inside the project directory

### Install

```bash
npm install
```

### Environment

The app can run locally without a full `.env.local` because most integrations fall back to demo defaults. If you want to configure it, start from `env.example`.

Useful variables:

- `DATABASE_URL`
- `NEXTAUTH_SECRET`
- `NEXTAUTH_URL`
- `EMAIL_API_KEY`
- `FROM_EMAIL`
- `STRIPE_PUBLIC_KEY`
- `STRIPE_SECRET_KEY`
- `CLOUDINARY_*`
- `GOOGLE_ANALYTICS_ID`
- `GOOGLE_MAPS_API_KEY`
- `ENABLE_DONATIONS`
- `ENABLE_MENTORSHIP`
- `ENABLE_EVENTS`
- `ENABLE_ADMIN_DASHBOARD`
- `NEXT_PUBLIC_APP_URL` for absolute links in event emails
- `NEXT_PUBLIC_BASE_URL` for internal notification calls from the messaging API

### Run the App

```bash
npm run dev
```

Then open `http://localhost:3000`.

### Production Build

```bash
npm run build
npm start
```

### Lint

```bash
npm run lint
```

## Available Scripts

- `npm run dev` - start the Next.js dev server
- `npm run build` - create a production build
- `npm run start` - run the production server
- `npm run lint` - run ESLint
- `npm run db:seed` - seed the Prisma/SQLite scaffold
- `npm run db:reset` - reset Prisma migrations and reseed the SQLite scaffold

Database scripts are optional for the current prototype because the main app still operates on JSON-backed services.

## Data and Persistence Notes

This section matters if you are cloning the repo and testing flows locally.

- The repository writes to files under `src/data`
- Running the app can change tracked JSON files and make `git status` dirty
- Registration updates both `registered_users.json` and the alumni dataset
- Messages and notifications persist to JSON files
- Mentorship approvals, requests, campaigns, RSVPs, and event mutations also persist locally
- Several user-facing settings are stored in browser `localStorage`

This is convenient for demos, but it also means:

- local test activity can become committed accidentally if you do not review your git diff
- stateless or read-only deployments will not preserve these writes

## Deployment Reality Check

The UI can be deployed, but the current persistence model is not a good fit for serverless production hosting.

Before treating this as a production app, replace the demo pieces below:

- file-backed writes under `src/data`
- header-based demo auth
- simulated email sending
- client-side role persistence
- loosely coupled absolute URL handling

The Prisma schema, migration history, and seed file are already in place to support the move toward a real database-backed architecture.

## Existing Project Docs

The repository already includes supporting documentation:

- `ANALYSIS_REPORT.md` - repository analysis and implementation notes
- `PROJECT_COMPLETE_ANALYSIS.md` - deeper project summary
- `DELETE_TESTING_GUIDE.md` - deletion-flow testing notes
- `scripts/validate-features.ts` - small validation script for analytics and notifications

## Productionization Roadmap

If you want to evolve this from demo to production, the highest-value next steps are:

1. Replace demo auth with real session-based authentication.
2. Move mutable data from JSON files to Prisma-backed tables.
3. Wire email, payments, and file uploads to real providers.
4. Add automated tests for API routes and critical user flows.
5. Add CI checks so seeded data changes do not slip into unrelated commits.

## Summary

SLU Alumni Connect already delivers a broad, polished alumni portal experience locally. Its main strength is feature coverage and realistic seeded data. Its main limitation is persistence and auth: those pieces are demo-friendly today and should be hardened before production use.
