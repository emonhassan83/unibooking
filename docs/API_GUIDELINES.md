# UniBooking - API Guidelines & Endpoint Reference

This document provides complete technical specifications for the RESTful API endpoints exposed by the **UniBooking** backend server.

---

## 1. General Principles

- **Base URL (Local)**: `http://localhost:5000`
- **Base URL (Production)**: Injected via `VITE_API_URL`
- **Data Format**: `application/json` for both request bodies and responses.
- **CORS**: Configured with `credentials: true` and permissive origins for SPA integration.

---

## 2. API Endpoints

### 2.1 Health Check

#### `GET /`
- **Description**: Verifies that the API server is operational.
- **Response**:
  ```text
  Uni bookings Server is running....!
  ```

---

### 2.2 Colleges

#### `GET /colleges`
- **Description**: Returns all colleges available in the system.
- **Response `200 OK`**:
  ```json
  [
    {
      "_id": "64bc812a1f2e1a3d5b6c7890",
      "college": "Harvard University",
      "image": "https://example.com/harvard.jpg",
      "admission_date": "15th August 2026",
      "admission_process": [
        "Online application submission",
        "Entrance examination",
        "Document verification"
      ],
      "events_details": "Annual Innovation & Tech Symposium",
      "research_history": "Pioneering medical and technological discoveries over 3 centuries",
      "research_number": 1540,
      "research_work": "Breakthrough artificial intelligence neural mappings",
      "sports": [
        { "sports_category": "Football", "details": "NCAA Division I varsity team" },
        { "sports_category": "Rowing", "details": "Historic national championships" }
      ],
      "gallary": [
        { "_id": "1", "image": "https://example.com/campus1.jpg" }
      ],
      "rating": 4.9
    }
  ]
  ```

#### `GET /college/:id`
- **Description**: Fetches detailed information for a single college by its MongoDB `ObjectId`.
- **URL Parameters**:
  - `id` *(string, required)*: 24-character hexadecimal MongoDB `_id`.
- **Response `200 OK`**: Single college JSON object matching the schema above.

---

### 2.3 User Management

#### `PUT /users/:email`
- **Description**: Upserts a user in the `users` collection based on email address.
- **URL Parameters**:
  - `email` *(string, required)*: User's primary email.
- **Request Body**:
  ```json
  {
    "name": "Jane Doe",
    "email": "jane@example.com",
    "image": "https://example.com/avatar.jpg",
    "address": "Cambridge, MA",
    "college": "Harvard University"
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "acknowledged": true,
    "modifiedCount": 1,
    "upsertedId": null,
    "upsertedCount": 0,
    "matchedCount": 1
  }
  ```

#### `GET /user/:email`
- **Description**: Fetches profile data for a specific user.
- **URL Parameters**:
  - `email` *(string, required)*: User email.
- **Response `200 OK`**:
  ```json
  {
    "_id": "64bc812a1f2e1a3d5b6c7891",
    "name": "Jane Doe",
    "email": "jane@example.com",
    "image": "https://example.com/avatar.jpg",
    "address": "Cambridge, MA",
    "college": "Harvard University"
  }
  ```

---

### 2.4 Admissions

#### `POST /admission`
- **Description**: Submits an admission booking application for a selected college.
- **Request Body**:
  ```json
  {
    "name": "Jane Doe",
    "subject": "Computer Science",
    "email": "jane@example.com",
    "phone": "+1-555-0199",
    "address": "123 Academic Way",
    "dob": "2004-05-12",
    "image": "https://example.com/student.jpg",
    "college": "Harvard University"
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "acknowledged": true,
    "insertedId": "64bc812a1f2e1a3d5b6c7892"
  }
  ```

#### `GET /myAdmission`
- **Description**: Retrieves all college records where the specified student has submitted an admission application.
- **Query Parameters**:
  - `email` *(string, required)*: Student email.
- **Aggregation Logic**:
  1. Finds all applications in `admissions` matching `email`.
  2. Extracts college names.
  3. Uses MongoDB aggregation pipeline (`$match: { college: { $in: collegeNames } }`) to return fully hydrated college documents.
- **Response `200 OK`**: Array of college objects.

---

### 2.5 Feedback & Reviews

#### `POST /feedback`
- **Description**: Submits a review and rating for a college.
- **Request Body**:
  ```json
  {
    "college": "Harvard University",
    "name": "Jane Doe",
    "email": "jane@example.com",
    "image": "https://example.com/avatar.jpg",
    "rating": 5,
    "feedback": "Outstanding faculty, world-class libraries, and supportive community!"
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "acknowledged": true,
    "insertedId": "64bc812a1f2e1a3d5b6c7893"
  }
  ```

#### `GET /feedbacks`
- **Description**: Returns all student feedbacks and ratings to display in testimonial carousels.
- **Response `200 OK`**: Array of feedback objects.
