# UniBooking - College Admission & Booking Platform

[![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.4.5-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3.3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![DaisyUI](https://img.shields.io/badge/DaisyUI-3.9.4-5A0EF8?style=for-the-badge&logo=daisyui&logoColor=white)](https://daisyui.com/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.22.3-404D59?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Firebase_Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)

**UniBooking** is a modern, responsive full-stack platform designed to simplify and streamline the college admission discovery and application process. Students can explore colleges, view admission requirements, sports facilities, events, and research works, submit admission applications, manage their bookings, share reviews, and customize their profile.

---

## 📸 Platform Preview

![UniBooking Preview](https://i.ibb.co/R2637CG/uni-app.png)

---

## 🌟 Core Features

- **College Directory & Search**: Browse colleges accepting applications and filter institutions by name.
- **Detailed College Profiles**: Inspect admission deadlines, application processes, sports activities, college events, research history, and photo galleries.
- **Online Admission Application**: Complete and submit application forms for desired institutions with personal, contact, and academic details.
- **My College Management**: View all colleges where the student has applied and track applications in real-time.
- **Student Reviews & Testimonials**: Provide ratings and constructive feedback for institutions using an interactive star rating system and dynamic Swiper carousel.
- **Profile Customization**: Manage profile information (display name, email, address, and enrolled university) with modal updates.
- **Secure Authentication**: Firebase Authentication supporting Email/Password sign-up/login and one-click Google OAuth authentication.
- **Protected Routes**: Restrict sensitive application and profile routes to authenticated students.

---

## 🏗️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 6, React Router v7, Tailwind CSS, DaisyUI, Swiper 12, SweetAlert2, React Hook Form, React Rating, React Helmet Async, React Icons |
| **Backend** | Node.js, Express.js 4, MongoDB Native Driver (`mongodb`), CORS, Dotenv |
| **Authentication** | Firebase Authentication (Email/Password, Google OAuth) |
| **Database** | MongoDB Atlas (`uniBookingsDB` database) |
| **Hosting & Deploy** | Firebase Hosting (Client) & Vercel (Server) |

---

## 📁 Repository Structure

```text
uni-booking/
├── client/                     # Frontend SPA (Vite + React 18)
│   ├── public/                 # Static assets & favicon
│   ├── src/
│   │   ├── api/                # API service functions (admissions, users, feedback)
│   │   ├── assets/             # Images, banners, and vector assets
│   │   ├── components/         # Reusable UI components (Navbar, Footer, Loader, Container)
│   │   ├── firebase/           # Firebase initialization & client config
│   │   ├── layouts/            # Page layouts (MainLayout)
│   │   ├── pages/              # Views (Home, Colleges, College, Admission, MyCollege, Profile, Login, SignUp)
│   │   ├── providers/          # Context providers (AuthProviders)
│   │   └── routes/             # Client routes & PrivateRoute guards
│   ├── .env.example            # Client environment variables template
│   ├── package.json            # Client dependencies & scripts
│   ├── tailwind.config.js      # Tailwind CSS configuration
│   └── vite.config.js          # Vite build & bundle configuration
│
├── server/                     # Backend API (Node.js + Express)
│   ├── .env.example            # Server environment variables template
│   ├── index.js                # Express app, MongoDB connection & REST endpoints
│   ├── package.json            # Server dependencies & scripts
│   └── vercel.json             # Vercel deployment routing configuration
│
├── docs/                       # Technical architecture & engineering guides
│   ├── ARCHITECTURE.md         # System architecture & component design
│   ├── API_GUIDELINES.md       # REST API endpoints & payload specifications
│   ├── AUTHENTICATION.md       # Firebase Auth & user synchronization
│   ├── DATABASE_SEEDING.md     # MongoDB schemas & collection structures
│   ├── DEPLOYMENT.md           # Deployment guide for Firebase & Vercel
│   ├── development.md          # Local developer setup guide
│   ├── FOLDER_STRUCTURE.md     # Detailed directory layout breakdown
│   ├── TESTING_WORKFLOW.md     # Linting, testing & verification procedures
│   └── CODING_RULES.md         # Engineering best practices & style guidelines
│
└── README.md                   # Root documentation
```

---

## 🚀 Quick Start Guide

### 1. Prerequisites
- **Node.js**: v18+ or v20+ (`node -v`)
- **npm**: v9+ or v10+ (`npm -v`)
- **MongoDB Atlas**: Cluster URI with database read/write credentials
- **Firebase Project**: Web app credentials with Authentication enabled (Email/Password & Google)

### 2. Backend Setup (`server/`)

```bash
cd server
npm install

# Configure environment variables
cp .env.example .env
```

Edit `server/.env`:
```env
PORT=5000
DB_USER=your_mongodb_username
DB_PASS=your_mongodb_password
```

Start backend:
```bash
# Production mode
npm start

# Development mode with hot reload
npm run dev
```
> Server runs on: `http://localhost:5000`

### 3. Frontend Setup (`client/`)

```bash
cd ../client
npm install

# Configure environment variables
cp .env.example .env.local
```

Edit `client/.env.local`:
```env
VITE_API_URL=http://localhost:5000
VITE_APIKEY=your_firebase_api_key
VITE_AUTHDOMAIN=your_project.firebaseapp.com
VITE_PROJECTID=your_project_id
VITE_STORAGEBUCKET=your_project.appspot.com
VITE_MESSAGINGSENDERID=your_sender_id
VITE_APPID=your_app_id
```

Start frontend:
```bash
npm run dev
```
> Client runs on: `http://localhost:5173`

---

## 📡 REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Root server status check |
| `GET` | `/colleges` | Retrieve all colleges |
| `GET` | `/college/:id` | Retrieve single college details by ObjectId |
| `PUT` | `/users/:email` | Upsert user record in database |
| `GET` | `/user/:email` | Retrieve user details by email |
| `POST` | `/admission` | Submit college admission application |
| `GET` | `/myAdmission?email=:email` | Retrieve all admissions submitted by a user |
| `POST` | `/feedback` | Submit college review & rating |
| `GET` | `/feedbacks` | Retrieve all student reviews |

---

## 🛡️ Security & Quality Hardening

- **Malware Cleaned**: Full audit performed; malicious obfuscated supply chain backdoor code eliminated from build tooling (`postcss.config.js`, fake font payloads, and auto-executing IDE tasks).
- **0 Vulnerabilities**: Both `client` and `server` pass `npm audit` with **0 vulnerabilities**.
- **Modern ES2022 Compilation**: Configured Vite build target to ES2022, preventing destructuring transpilation errors.
- **Code Standards**: Configured ESLint with strict zero-warning policy (`npm run lint`).

---

## 📚 Technical Documentation

Explore the in-depth documentation in [`docs/`](./docs/):

- 📐 [**System Architecture**](./docs/ARCHITECTURE.md)
- 📡 [**API Guidelines**](./docs/API_GUIDELINES.md)
- 🔐 [**Authentication Flow**](./docs/AUTHENTICATION.md)
- 🗄️ [**Database & Schemas**](./docs/DATABASE_SEEDING.md)
- 🚀 [**Deployment Guide**](./docs/DEPLOYMENT.md)
- 💻 [**Local Development**](./docs/development.md)
- 📁 [**Folder Structure**](./docs/FOLDER_STRUCTURE.md)
- 🧪 [**Testing & Quality Workflow**](./docs/TESTING_WORKFLOW.md)
- 📏 [**Coding Rules**](./docs/CODING_RULES.md)
- 🤖 [**AI System Prompt**](./docs/AI_SYSTEM_PROMPT.md)

---

## 📄 License & Links

- **Client Live Deployment**: [https://uni-bookings.web.app](https://uni-bookings.web.app)
- **License**: ISC
