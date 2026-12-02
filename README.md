<p align="center">
  <img src="./public/sanctuary.png" alt="SANCTUARY logo" width="220" />
</p>

<h1 align="center">SANCTUARY</h1>

<p align="center">
  <strong>A church community app for prayer, praise, devotionals, and events.</strong>
</p>

<p align="center">
  <a href="https://sanctuary-app-pi.vercel.app"><img src="https://img.shields.io/badge/Live%20Demo-sanctuary--app--pi.vercel.app-22c55e?style=for-the-badge&logo=vercel" alt="Live demo" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-black?logo=next.js" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma" alt="Prisma" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="MIT License" />
</p>

---

## Live demo

**URL:** [https://sanctuary-app-pi.vercel.app](https://sanctuary-app-pi.vercel.app)

Seeded demo accounts (password for all: `demo123`):

| Role | Email |
|------|-------|
| Admin | `admin@sanctuary.demo` |
| Member | `alice@sanctuary.demo` |
| Member | `bob@sanctuary.demo` |

---

## What it does

SANCTUARY is a full-stack web app for a small church community. Members sign in, share prayer requests, celebrate answered prayers, read devotionals, and RSVP to events. Admins publish devotionals and create events from a role-protected admin page.

It is a portfolio project by Phillip Mattern (GitHub [PositivePhill](https://github.com/PositivePhill)), built with a custom auth and session layer instead of a third-party auth provider.

---

## Screenshots

### Landing
![Landing page](./docs/landing.png)

### Login
![Login](./public/img_1.png)

### Dashboard
![Dashboard](./public/img.png)

### Prayer Wall
![Prayer Wall](./public/img_4.png)

### Praise Wall
![Praise Wall](./public/img_5.png)

### Devotionals
![Devotionals](./public/img_6.png)

### Events
![Events](./public/img_7.png)

---

## Features

### Auth and security
- Email and password signup/login with bcrypt hashing (12 rounds)
- Server-stored sessions: cookie holds the raw token; the database stores only a SHA-256 hash
- `httpOnly` session cookie, `SameSite=Lax`, `Secure` in production, 7-day expiry
- CSRF protection via double-submit cookie on state-changing API routes
- In-memory rate limiting on login and signup (5 attempts per 10 minutes per client key)
- Roles: `ADMIN` and `MEMBER`, enforced on the server

### Prayer Wall
- Post prayer requests with an optional anonymous toggle
- Comment on prayers
- Toggle reactions: Praying, Amen, Praise
- Authors can mark their own prayers as answered
- Offset pagination (20 per page)

### Praise Wall
- Shows prayers marked `ANSWERED`
- Praise Report card styling for answered prayers

### Devotionals
- Admins create devotionals with title, scripture reference, content, and publish date
- Members only see devotionals where `publishDate` is now or earlier
- Clean reading layout on the detail page

### Events
- Event list with date, location, and description
- Members can RSVP; duplicate RSVPs are blocked by a unique constraint
- Admins create events from `/admin`

### Dashboard and profile
- Counts for active prayers, upcoming events, and published devotionals
- Scripture of the Day from a local JSON list
- Recent prayers, upcoming events, and recent devotionals
- Settings page to update display name and avatar color style

---

## Tech stack

| Layer | Choice |
|-------|--------|
| Framework | Next.js 14 (App Router, Node runtime) |
| Language | TypeScript (strict) |
| Database | PostgreSQL via Prisma |
| Styling | Tailwind CSS |
| Validation | Zod |
| Icons | Lucide React |
| Auth hashing | bcryptjs |
| Tests | Vitest (unit + API integration) |

---

## How to run it locally

**Requirements**
- Node.js 18+
- A running PostgreSQL database

The Prisma schema uses `provider = "postgresql"`, so local setup needs Postgres (the sample `file:./dev.db` value in `.env.example` will not work with the current schema).

```bash
# 1. Install dependencies
npm install

# 2. Create env file
cp .env.example .env
```

Edit `.env` and set a Postgres URL:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/sanctuary"
```

```bash
# 3. Create tables and load demo data
npm run db:push
npm run db:seed

# 4. Start the app
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and sign in with a demo account above.

### Useful scripts

| Script | What it does |
|--------|----------------|
| `npm run dev` | Start the development server |
| `npm run build` | Generate Prisma client, run `migrate deploy`, then build Next.js |
| `npm run start` | Start the production server |
| `npm run db:push` | Sync the Prisma schema to the database |
| `npm run db:seed` | Clear and reseed demo users, prayers, devotionals, and events |
| `npm test` | Reseed, then run Vitest |
| `npm run db:studio` | Open Prisma Studio |

> Note: `npm run build` calls `prisma migrate deploy`. This repo currently ships schema + `db:push` for local setup. For a fresh local database, prefer `npm run db:push` before developing.

---

## Project structure

```text
app/
  (marketing)/     Landing page
  (auth)/          Login and signup
  (app)/           Dashboard, prayers, praise, devotionals, events, settings
  (admin)/         Admin create forms for devotionals and events
  api/             Auth, CSRF, prayers, comments, reactions, devotionals, events
components/        Shared UI (nav, forms, prayer cards, RSVP)
lib/               Auth, CSRF, rate limit, Prisma client, Zod schemas
prisma/            Schema and seed script
data/              Scripture of the Day JSON
__tests__/         Vitest unit and integration tests
public/            Branding, icons, and README screenshots
```

---

## Privacy and data notes

- Passwords are stored as bcrypt hashes, never as plain text.
- Session tokens are hashed before storage; the browser cookie holds the raw token.
- Anonymous prayers hide the author's name as "Anonymous Member". Comment authors are still shown by name.
- Auth is custom and local to this app. There is no OAuth or third-party identity provider.
- Login/signup rate limiting is in-memory. That is fine for a single process. Multi-instance or serverless hosting needs a shared store (for example Redis) for limits to stay effective across instances.
- Demo credentials above are for the public demo only. Do not reuse them for real accounts.

`SESSION_SECRET` and `CSRF_SECRET` appear in `.env.example` as reserved production placeholders. The current CSRF implementation generates per-request tokens itself; `DATABASE_URL` is the required env var to run the app.

---

## Roadmap

Honest next steps, not promises:

- Shared rate-limit store for production multi-instance deploys
- Align `.env.example` and docs with the Postgres-only Prisma schema
- Admin UI for editing and deleting existing devotionals and events (API routes already exist)
- Wire or remove the unused `next-pwa` dependency (a web app manifest is already linked)
- Keep the Vitest suite green under parallel runs against a shared database

---

## Author

**Phillip Mattern** ([@PositivePhill](https://github.com/PositivePhill))  
CS student and founder of [Possum Mattern Studios](https://www.possummatternstudios.com)

Portfolio: [https://positivephill.github.io/portfolio/](https://positivephill.github.io/portfolio/)

---

## License

MIT. See [LICENSE](./LICENSE).
