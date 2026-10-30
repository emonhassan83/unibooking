# UniBooking - AI Assistant Context & System Prompt

This document provides foundational context, architectural boundaries, and operational constraints for AI assistants working with the **UniBooking** codebase.

---

## 1. Project Context & Identity

- **Project Name**: UniBooking (College Admission & Booking Platform)
- **Repository Type**: Full-stack Monorepo containing:
  - `client/`: Single Page Application (React 18 + Vite 6 + Tailwind CSS + DaisyUI)
  - `server/`: REST API backend (Node.js + Express 4 + MongoDB Native Driver)
  - `docs/`: Engineering architecture, API specifications, and setup documentation
- **Primary Domain**: College directory, admission application processing, student profile management, and institutional ratings/testimonials.

---

## 2. Core Constraints & Technologies

### 2.1 Technology Stack (Do Not Hallucinate Alternate Frameworks)
- **Frontend**: React 18 with JSX (JavaScript, **not** TypeScript, **not** Next.js).
- **Frontend Bundler**: Vite 6 (`vite.config.js` with `build.target: 'es2022'`).
- **CSS Framework**: Tailwind CSS with DaisyUI 3.x plugins.
- **Routing**: React Router v7 (`createBrowserRouter`, `RouterProvider`).
- **Auth Provider**: Firebase Authentication (Client SDK, Email/Password + Google OAuth).
- **Backend**: Node.js with Express 4 (`index.js`).
- **Database**: MongoDB Atlas (`mongodb` official driver, **not** Mongoose, **not** Prisma, **not** PostgreSQL).

---

## 3. Environment Variables Reference

### Client (`client/.env.local`):
- `VITE_API_URL` (Base backend URL, e.g. `http://localhost:5000`)
- `VITE_APIKEY`
- `VITE_AUTHDOMAIN`
- `VITE_PROJECTID`
- `VITE_STORAGEBUCKET`
- `VITE_MESSAGINGSENDERID`
- `VITE_APPID`

### Server (`server/.env`):
- `PORT` (Default: `5000`)
- `DB_USER` (MongoDB username)
- `DB_PASS` (MongoDB password)

---

## 4. Key Engineering Directives for AI

1. **Maintain Zero Vulnerabilities**: When adding or updating dependencies, verify security advisories. Transitive vulnerabilities should be resolved via `overrides` in `package.json`.
2. **ESLint Cleanliness**: Always ensure JSX complies with ESLint standards (`rel="noreferrer"` on external links, clean hooks, no unused vars).
3. **Build Integrity**: Ensure `npm run build` in `client` completes cleanly into `client/dist/`.
4. **Preserve Database Pattern**: Backend queries use `client.db("uniBookingsDB").collection("<name>")`. Maintain this native driver pattern rather than introducing ORMs.
