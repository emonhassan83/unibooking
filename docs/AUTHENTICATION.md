# UniBooking - Authentication & User Session Management

This document details the authentication architecture, user session lifecycle, route protection, and database profile synchronization used throughout the **UniBooking** platform.

---

## 1. Authentication Overview

UniBooking employs **Firebase Authentication** as its Identity Provider (IdP) for client-side user verification, combined with MongoDB database synchronization for extended profile attributes.

Key capabilities:
- **Email & Password Authentication**: Standard registration and login with client validation.
- **Google OAuth 2.0 Provider**: Instant single-click authentication via `GoogleAuthProvider` and `signInWithPopup`.
- **Password Reset**: Automated recovery email dispatch via `sendPasswordResetEmail`.
- **Session Persistence**: Managed automatically by the Firebase Client SDK via IndexedDB/LocalStorage.
- **Database Synchronization**: Upon login or registration, student profiles are automatically upserted into the MongoDB `users` collection via `saveUser()` (`PUT /users/:email`).

---

## 2. Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Student
    participant UI as Login / SignUp View
    participant Context as AuthProviders (React Context)
    participant Firebase as Firebase Auth Service
    participant API as Backend (/users/:email)
    participant DB as MongoDB (users)

    User->>UI: Click "Continue with Google" (or Submit Credentials)
    UI->>Context: signInWithGoogle() / signIn(email, password)
    Context->>Firebase: signInWithPopup(auth, googleProvider)
    Firebase-->>Context: UserCredential (uid, email, displayName, photoURL)
    Context-->>UI: Authenticated user object
    UI->>API: saveUser({ name, email, image })
    API->>DB: usersCollection.updateOne({ email }, { $set: user }, { upsert: true })
    DB-->>API: Acknowledged
    API-->>UI: 200 OK
    UI-->>User: Redirect to requested protected route or /
```

---

## 3. Implementation Details

### 3.1 Auth Provider Context (`client/src/providers/AuthProviders.jsx`)

Provides the central `AuthContext` consumed by UI components:

```javascript
const authInfo = {
  user,              // Current Firebase user or null
  loading,           // Boolean loading state during session hydration
  setLoading,        // Force loading state
  createUser,        // Register with email and password
  signIn,            // Authenticate with email and password
  signInWithGoogle,  // Authenticate via Google popup
  resetPassword,     // Trigger password reset email
  logOut,            // Sign out of current session
  updateUserProfile  // Update displayName and photoURL in Firebase
};
```

### 3.2 Route Guard (`client/src/routes/PrivateRoute.jsx`)

Protects sensitive routes such as College Details (`/college/:id`), My College (`/my-college`), and Student Profile (`/profile`).

```javascript
const PrivateRoute = ({ children }) => {
  const { user, loading } = useContext(AuthContext);
  const location = useLocation();

  if (loading) {
    return <Loader />;
  }

  if (user) {
    return children;
  }

  return <Navigate to="/login" state={{ from: location }} replace />;
};
```

---

## 4. Environment Variables Required

### Client (`client/.env.local`):
```env
VITE_APIKEY=your_firebase_api_key
VITE_AUTHDOMAIN=your_project.firebaseapp.com
VITE_PROJECTID=your_project_id
VITE_STORAGEBUCKET=your_project.appspot.com
VITE_MESSAGINGSENDERID=your_messaging_sender_id
VITE_APPID=your_firebase_app_id
```
