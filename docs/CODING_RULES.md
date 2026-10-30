# UniBooking - Coding Standards & Engineering Guidelines

This document outlines the coding standards, patterns, and conventions followed across the **UniBooking** codebase.

---

## 1. Frontend Standards (React & Vite)

### 1.1 Component Structure
- Use functional components with hooks exclusively.
- Place view-specific components inside their respective `src/pages/<PageName>/` directory.
- Place reusable multi-page components in `src/components/`.
- Export components as `default` at the bottom of the file.

### 1.2 Routing & Data Loading
- Use React Router v7 components (`RouterProvider`, `Outlet`, `Link`, `NavLink`, `useNavigate`, `useLocation`).
- Pass loader functions via route definitions in `src/routes/Routes.jsx`.
- Protect sensitive routes by wrapping them with `<PrivateRoute>`.

### 1.3 State Management & Context
- Consume authentication state exclusively through `useContext(AuthContext)`.
- Use local component state (`useState`) for UI-level toggles (e.g., modals, form loading spinners).
- Use `react-hook-form` for complex form state management and validation.

### 1.4 Styling with Tailwind CSS & DaisyUI
- Prefer semantic Tailwind utility classes over custom CSS classes.
- Use DaisyUI components (`btn`, `modal`, `card`, `input`) for consistent UI element styling.
- Responsive design: always design mobile-first using Tailwind's breakpoint prefixes (`sm:`, `md:`, `lg:`, `xl:`).

### 1.5 Security in JSX
- External links (`target="_blank"`) **must** include `rel="noreferrer"` to protect against `window.opener` exploits.
- Never commit hardcoded API keys or secrets in JSX components.

---

## 2. Backend Standards (Express.js & MongoDB)

### 2.1 Endpoint Handlers
- Use modern `async/await` syntax for all MongoDB collection operations.
- Set appropriate HTTP status codes (e.g. 200 for successful operations, 400 for bad parameters, 500 for unhandled exceptions).
- Return uniform JSON data structures.

### 2.2 Database Querying
- Always wrap 24-character hex ID strings in `new ObjectId(id)` when querying MongoDB `_id` fields.
- Use projection or aggregation pipelines (`$match`, `$in`) to retrieve only necessary fields.
- Handle null or missing parameters gracefully before executing database queries.

### 2.3 Configuration & Secrets
- Never hardcode MongoDB connection strings or credentials.
- Read runtime configuration through `process.env` (loaded via `dotenv.config()`).
- Always maintain an up-to-date `.env.example` file.

---

## 3. Dependency Management

- Never install packages without checking security advisories.
- Regularly run `npm audit` on both `client` and `server`.
- If an indirect dependency introduces a critical or high vulnerability, pin a secure version in `overrides` within `package.json`.
