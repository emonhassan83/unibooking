# UniBooking - Folder Structure & Codebase Map

This document provides a comprehensive breakdown of the file and directory organization within the **UniBooking** repository.

---

## 1. Monorepo Overview

```text
uni-booking/
├── client/                     # Frontend Vite + React SPA
├── server/                     # Backend Node.js + Express API
├── docs/                       # Project specifications & technical guides
├── .gitignore                  # Git ignore rules for both client and server
└── README.md                   # Primary project overview
```

---

## 2. Frontend Directory (`client/`)

```text
client/
├── .eslintrc.cjs               # ESLint linting configuration & rules
├── .firebaserc                 # Firebase project target binding (uni-bookings)
├── firebase.json               # Firebase Hosting configuration & SPA rewrite rules
├── index.html                  # HTML entry point for Vite
├── package.json                # Frontend dependencies, scripts & overrides
├── postcss.config.js           # PostCSS configuration (Tailwind & Autoprefixer)
├── tailwind.config.js          # Tailwind CSS theme extensions & DaisyUI plugin
├── vite.config.js              # Vite compiler settings & build targets
├── public/                     # Static files directly served
│   └── vite.svg                # Application icon
└── src/                        # Application source code
    ├── main.jsx                # React root bootstrap & RouterProvider injection
    ├── App.jsx                 # Root demo component
    ├── App.css                 # Base application styles
    ├── index.css               # Global CSS, Google Fonts import & Tailwind directives
    │
    ├── api/                    # Backend API client integration
    │   ├── addmission.js       # Admission submission & student admissions queries
    │   ├── feedback.js         # Feedback submission API caller
    │   └── users.js            # User profile creation, retrieval & update functions
    │
    ├── assets/                 # Static graphical assets
    │   ├── 404/                # 404 illustration vectors
    │   ├── banner/             # Home hero banner background image
    │   ├── blogs/              # Blog & resource showcase imagery
    │   ├── logo/               # Google OAuth & partner logos
    │   ├── section/            # Section promotional graphics
    │   └── react.svg           # React framework icon
    │
    ├── components/             # Reusable UI components
    │   ├── Loader/
    │   │   └── Loader.jsx      # Animated spinner for async states
    │   └── Shared/
    │       ├── Container/
    │       │   └── Container.jsx # Responsive max-width wrapper
    │       ├── Footer/
    │       │   └── Footer.jsx  # Application footer with navigation & copyright
    │       ├── Navbar/
    │       │   └── Navbar.jsx  # Main responsive header, search & profile dropdown
    │       └── SocialLogin/
    │           └── SocialLogin.jsx # Reusable Google OAuth button
    │
    ├── firebase/
    │   └── firebase.config.js  # Firebase SDK initialization & export
    │
    ├── layouts/
    │   └── MainLayout.jsx      # Common layout with Navbar, Outlet & Footer
    │
    ├── pages/                  # Page-level route views
    │   ├── Admission/          # College application form & submission modal
    │   ├── College/            # Detailed single college view
    │   ├── Colleges/           # Full searchable college directory
    │   ├── ErrorPage/          # 404 Not Found page
    │   ├── Home/               # Landing page modules
    │   │   ├── Banner/         # Hero banner with search input
    │   │   ├── Gallery/        # Campus life image gallery
    │   │   ├── Home/           # Home index composer
    │   │   ├── Resources/      # Educational articles & blog resources
    │   │   ├── Testimonial/    # Swiper testimonial carousel with Star Rating
    │   │   └── TopColleges/    # Grid of featured top institutions
    │   ├── Login/              # Authentication login view
    │   ├── MyCollege/          # Student applied colleges & review modal
    │   ├── Profile/            # Student profile details & edit modal
    │   └── SignUp/             # Account registration view
    │
    ├── providers/
    │   └── AuthProviders.jsx   # Global Firebase AuthContext provider
    │
    └── routes/
        ├── PrivateRoute.jsx    # Guard redirecting unauthenticated users
        └── Routes.jsx          # React Router v7 browser router configuration
```

---

## 3. Backend Directory (`server/`)

```text
server/
├── .env.example                # Server environment variables template
├── index.js                    # Express application entry, MongoDB driver connection & REST endpoints
├── package.json                # Server dependencies, scripts & overrides
└── vercel.json                 # Vercel serverless function configuration
```

---

## 4. Documentation Directory (`docs/`)

```text
docs/
├── AI_SYSTEM_PROMPT.md         # Context prompt & system guidelines for AI assistants
├── API_GUIDELINES.md           # REST endpoint documentation, schemas & payloads
├── ARCHITECTURE.md             # System architecture & sequence diagrams
├── AUTHENTICATION.md           # Firebase Auth, session lifecycle & guards
├── CODING_RULES.md             # Code standards, formatting & best practices
├── DATABASE_SEEDING.md         # MongoDB collection structures & indexing
├── DEPLOYMENT.md               # Firebase & Vercel deployment procedures
├── development.md              # Local developer environment setup guide
├── FOLDER_STRUCTURE.md         # This codebase map
└── TESTING_WORKFLOW.md         # Quality assurance, linting & verification workflow
```
