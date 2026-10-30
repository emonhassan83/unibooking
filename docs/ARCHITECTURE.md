# UniBooking - System Architecture & Engineering Blueprint

This document details the software architecture, data flow, component hierarchy, and integration patterns for the **UniBooking** college admission and booking platform.

---

## 1. High-Level System Architecture

UniBooking is built on a decoupled full-stack architecture comprising a **React 18 Single Page Application (SPA)** powered by **Vite**, an **Express.js REST API**, **MongoDB Atlas** for data persistence, and **Firebase Authentication** for identity and access management.

```mermaid
graph TD
    subgraph Frontend ["Client Tier (Firebase Hosting)"]
        ReactApp["React 18 SPA (Vite + Tailwind + DaisyUI)"]
        Router["React Router v7"]
        AuthContext["Auth Context (Firebase Client SDK)"]
        APIClient["Fetch API Service Modules"]
    end

    subgraph Auth ["Authentication Provider"]
        FirebaseAuth["Firebase Auth (Email/Pass & Google OAuth)"]
    end

    subgraph Backend ["Backend Tier (Vercel / Node.js)"]
        ExpressApp["Express.js 4 REST API"]
        CORS["CORS Middleware"]
        JSONParser["Body Parser"]
        Routes["REST Endpoints (/colleges, /admission, /users, /feedback)"]
        MongoDriver["MongoDB Node.js Driver"]
    end

    subgraph Database ["Database Tier (MongoDB Atlas)"]
        MongoDB[("uniBookingsDB")]
        CollegesCol[("colleges")]
        UsersCol[("users")]
        AdmissionsCol[("admissions")]
        FeedbackCol[("feedback")]
    end

    ReactApp --> Router
    ReactApp --> AuthContext
    AuthContext <-->|OAuth / Token Validation| FirebaseAuth
    ReactApp --> APIClient

    APIClient -->|HTTP / JSON Requests| ExpressApp
    ExpressApp --> CORS
    CORS --> JSONParser
    JSONParser --> Routes
    Routes --> MongoDriver
    MongoDriver --> MongoDB

    MongoDB --> CollegesCol
    MongoDB --> UsersCol
    MongoDB --> AdmissionsCol
    MongoDB --> FeedbackCol
```

---

## 2. Core Interaction Flows

### A. Admission Application Flow

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student
    participant UI as React UI (Admission Modal)
    participant Auth as AuthContext
    participant API as Backend (/admission)
    participant DB as MongoDB (admissions)

    Student->>UI: Fill Admission Form (Name, Subject, Email, Phone, Address, DOB, Image)
    UI->>Auth: Verify current authenticated student
    alt Not Logged In
        UI-->>Student: Redirect to /login
    else Logged In
        UI->>API: POST /admission with Application Payload
        API->>DB: admissionsCollection.insertOne(admissionData)
        DB-->>API: InsertResult { acknowledged: true, insertedId: "..." }
        API-->>UI: 200 OK + Result
        UI-->>Student: Success SweetAlert Notification
    end
```

### B. "My Colleges" Aggregation Flow

```mermaid
sequenceDiagram
    autonumber
    actor Student as Student
    participant Page as MyCollege Page
    participant API as Backend (/myAdmission?email=...)
    participant DB as MongoDB Atlas

    Student->>Page: Access /my-college
    Page->>API: GET /myAdmission?email=student@example.com
    API->>DB: admissionsCollection.find({ email }).toArray()
    DB-->>API: List of admissions
    API->>DB: collegesCollection.aggregate([ $match: { college: { $in: collegeNames } } ])
    DB-->>API: Hydrated College Documents
    API-->>Page: Return Filtered Colleges Array
    Page-->>Student: Render Applied College Cards & Review Action
```

---

## 3. Component Breakdown

### Frontend Modules (`client/src`)
1. **Providers**:
   - `AuthProviders.jsx`: Wraps application in `AuthContext` to broadcast user authentication state, token refresh, and login/logout handlers.
2. **Routes & Route Guards**:
   - `Routes.jsx`: Central route definitions via `createBrowserRouter`.
   - `PrivateRoute.jsx`: Enforces route protection, redirecting unauthorized visitors to `/login` with referral state.
3. **API Layer**:
   - `src/api/users.js`: User synchronization (`saveUser`, `getUser`, `updateUser`).
   - `src/api/addmission.js`: Admission submission and retrieval (`addAdmission`, `getMyAdmissions`).
   - `src/api/feedback.js`: Review submission (`addFeedback`).

### Backend Architecture (`server/`)
- Single entry point at `index.js` connecting to MongoDB via `MongoClient`.
- Handles CORS allowing cross-origin requests from the client.
- Exposes RESTful JSON endpoints manipulating `uniBookingsDB` collections directly with official MongoDB native driver.

---

## 4. Security Architecture

1. **Authentication Boundary**: All student identity tokens and Google OAuth sessions are managed by Firebase.
2. **Sensitive Database Credentials**: Stored exclusively in environment variables (`DB_USER`, `DB_PASS`) and injected at runtime.
3. **Input Sanitization**: JSON request bodies parsed via standard `express.json()` and mapped to MongoDB query filters.
4. **Clean Supply Chain**: Fully audited dependencies with zero vulnerabilities.
