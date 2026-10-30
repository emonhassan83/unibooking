# UniBooking - Quality Assurance & Testing Workflow

This document outlines the testing, linting, build verification, and security auditing workflows for the **UniBooking** platform.

---

## 1. Quality Assurance Checklist

Before pushing commits or deploying to production, execute the following verification pipeline:

```mermaid
flowchart LR
    A["1. Code Linting (ESLint)"] --> B["2. Security Audit (npm audit)"]
    B --> C["3. Production Build (Vite)"]
    C --> D["4. API Endpoint Checks"]
    D --> E["5. Deployment Ready"]
```

---

## 2. Code Linting & Static Analysis

Ensure all React JSX and JavaScript code conforms to project standards:

```bash
cd client
npm run lint
```

- **Standards**: Zero errors and zero warnings (`--max-warnings 0`).
- **Configured Rules**:
  - `react/jsx-no-target-blank`: Enforces `rel="noreferrer"` on external links.
  - `no-unused-vars`: Disallows unused declared variables.
  - `react-hooks/rules-of-hooks`: Validates React Hook call ordering.

---

## 3. Dependency Security Auditing

Both client and server must maintain zero vulnerabilities:

### Client Audit:
```bash
cd client
npm audit
```

### Server Audit:
```bash
cd server
npm audit
```

*Expected output for both: `found 0 vulnerabilities`.*

---

## 4. Production Build Verification

Verify that bundling executes cleanly without compilation or transpilation issues:

```bash
# In client
cd client
npm run build
```

Expected output:
- Generates minified bundles in `client/dist/`.
- Validates ES2022 target syntax.

```bash
# In server
cd server
npm run build
```

Expected output:
- Returns clean exit code `0`.

---

## 5. API Endpoint Testing with cURL

Once the local server is running at `http://localhost:5000`:

### 1. Healthcheck
```bash
curl -i http://localhost:5000/
# Expected: HTTP 200 OK - "Uni bookings Server is running....!"
```

### 2. Colleges Directory
```bash
curl -i http://localhost:5000/colleges
# Expected: HTTP 200 OK - JSON array of colleges
```

### 3. User Upsert
```bash
curl -i -X PUT http://localhost:5000/users/test@example.com \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com","address":"123 Main St"}'
# Expected: HTTP 200 OK - { "acknowledged": true, ... }
```

### 4. Feedbacks
```bash
curl -i http://localhost:5000/feedbacks
# Expected: HTTP 200 OK - JSON array of feedbacks
```

---

## 6. Manual End-to-End Test Plan

1. **Authentication**:
   - Register new user at `/signup`.
   - Log in with email and password at `/login`.
   - Log in using Google popup.
2. **College Exploration**:
   - View top colleges on `/`.
   - Search for college in hero banner.
   - Click "Details" to open `/college/:id` (verifying `PrivateRoute` redirect if unauthenticated).
3. **Admission Application**:
   - Navigate to `/admission`.
   - Select college and submit application modal.
   - Verify success modal appears.
4. **My College Portal**:
   - Open `/my-college` to verify applied colleges are aggregated.
   - Click "Give Feedback" to submit rating and review.
   - Verify new review appears in the Home testimonials carousel.
5. **Profile Editing**:
   - Open `/profile` and edit name, college, and address.
   - Save and confirm updated details render immediately.
