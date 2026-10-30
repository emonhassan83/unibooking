# UniBooking - Production Deployment Guide

This document covers deployment procedures for hosting the **UniBooking** frontend on **Firebase Hosting** and the backend API on **Vercel**.

---

## 1. Architecture Overview

```text
  [Internet]
     │
     ├─── HTTPS ───> Firebase Hosting (client/ SPA - https://uni-bookings.web.app)
     │
     └─── HTTPS ───> Vercel Serverless Function (server/ API - index.js)
                           │
                           └─── TCP/TLS ───> MongoDB Atlas Database
```

---

## 2. Frontend Deployment (Firebase Hosting)

The frontend Single Page Application is hosted on Google Firebase Hosting with automatic routing rewrites (`dist/index.html`).

### 2.1 Prerequisites
- Firebase CLI installed globally or via npx:
  ```bash
  npm install -g firebase-tools
  ```
- Authenticate with Firebase:
  ```bash
  firebase login
  ```

### 2.2 Build & Deploy Steps
1. Navigate to the client directory:
   ```bash
   cd client
   ```
2. Create production environment file `.env.production` or `.env.local`:
   ```env
   VITE_API_URL=https://your-server-domain.vercel.app
   VITE_APIKEY=your_production_firebase_api_key
   VITE_AUTHDOMAIN=uni-bookings.firebaseapp.com
   VITE_PROJECTID=uni-bookings
   VITE_STORAGEBUCKET=uni-bookings.appspot.com
   VITE_MESSAGINGSENDERID=your_sender_id
   VITE_APPID=your_app_id
   ```
3. Build the production bundle:
   ```bash
   npm run build
   ```
   *Output files will be generated in `client/dist/`.*
4. Deploy to Firebase:
   ```bash
   firebase deploy --only hosting
   ```
5. Verified live URL: `https://uni-bookings.web.app`

---

## 3. Backend Deployment (Vercel)

The backend Express.js server runs as a serverless Node.js function on Vercel using the configuration defined in `server/vercel.json`:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "/index.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/",
      "methods": ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"]
    }
  ]
}
```

### 3.1 Vercel CLI Deployment
1. Navigate to the server directory:
   ```bash
   cd server
   ```
2. Deploy using Vercel CLI:
   ```bash
   npx vercel
   ```
   *(For production release, run `npx vercel --prod`)*

### 3.2 Environment Variables Configuration
In the Vercel Project Dashboard (under **Settings > Environment Variables**), configure:
- `DB_USER`: MongoDB Atlas database user.
- `DB_PASS`: MongoDB Atlas user password.
- `PORT`: Optional (Vercel assigns port automatically).

### 3.3 MongoDB Atlas Network Access
In the MongoDB Atlas console:
1. Navigate to **Network Access**.
2. Add IP access for `0.0.0.0/0` (Allow Access from Anywhere) to permit connections from dynamic Vercel serverless IP addresses.

---

## 4. Post-Deployment Verification

1. **Verify Backend Health**:
   ```bash
   curl https://your-server-domain.vercel.app/
   # Expected response: "Uni bookings Server is running....!"
   ```
2. **Verify College Data**:
   ```bash
   curl https://your-server-domain.vercel.app/colleges
   # Expected response: JSON array of colleges
   ```
3. **Verify Frontend**: Open `https://uni-bookings.web.app` and test college search, Google login, and admission submission.
