# UniBooking - Local Development Setup Guide

This guide provides step-by-step instructions for running the **UniBooking** full-stack development environment locally.

---

## 1. Prerequisites

Ensure your machine has the following installed:
- **Node.js**: v18.0.0 or higher (`node -v`)
- **npm**: v9.0.0 or higher (`npm -v`)
- **MongoDB Atlas** account (or local MongoDB server)
- **Firebase Console** account with a configured web project

---

## 2. Clone the Repository

```bash
git clone https://github.com/your-username/uni-booking.git
cd uni-booking
```

---

## 3. Backend Setup (`server/`)

### Step 1: Navigate to server folder & install dependencies
```bash
cd server
npm install
```

### Step 2: Configure Environment Variables
Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

Populate `server/.env`:
```env
PORT=5000
DB_USER=your_mongodb_username
DB_PASS=your_mongodb_password
```

### Step 3: Start Backend Server
```bash
# Development mode with hot reload (nodemon)
npm run dev

# Or standard production mode
npm start
```
The server will start at: `http://localhost:5000`
Test healthcheck: `http://localhost:5000/`

---

## 4. Frontend Setup (`client/`)

### Step 1: Navigate to client folder & install dependencies
```bash
cd ../client
npm install
```

### Step 2: Configure Environment Variables
Copy `.env.example` to `.env.local`:
```bash
cp .env.example .env.local
```

Populate `client/.env.local`:
```env
VITE_API_URL=http://localhost:5000

# Firebase Credentials
VITE_APIKEY=your_firebase_api_key
VITE_AUTHDOMAIN=your_project.firebaseapp.com
VITE_PROJECTID=your_project_id
VITE_STORAGEBUCKET=your_project.appspot.com
VITE_MESSAGINGSENDERID=your_messaging_sender_id
VITE_APPID=your_firebase_app_id
```

### Step 3: Start Frontend Dev Server
```bash
npm run dev
```
The Vite development server will start at: `http://localhost:5173`

---

## 5. Development Verification & Scripts

### Client Scripts:
- `npm run dev`: Starts local Vite development server with HMR.
- `npm run build`: Generates optimized production build in `dist/`.
- `npm run lint`: Validates code quality and styling using ESLint.
- `npm run preview`: Previews the production build locally.

### Server Scripts:
- `npm run dev`: Runs the Express server with nodemon auto-restart.
- `npm start`: Runs the Express server directly using Node.js.
- `npm run build`: Verified build check for deployment pipelines.

---

## 6. Common Troubleshooting

1. **MongoDB Connection Fails**:
   - Check if your current IP is whitelisted under **Network Access** in MongoDB Atlas.
   - Verify `DB_USER` and `DB_PASS` in `server/.env` contain no unescaped special characters.

2. **Firebase Auth Domain Error**:
   - If Google login fails with `auth/unauthorized-domain`, add `localhost` to **Authorized Domains** in Firebase Console under Authentication > Settings.

3. **CORS Error**:
   - Verify `server/index.js` CORS settings allow requests from `http://localhost:5173`.
