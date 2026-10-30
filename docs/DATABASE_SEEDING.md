# UniBooking - Database Schema & Data Seeding Guide

This document defines the database architecture, collection schemas, indexes, and initial data seeding procedures for the **UniBooking** platform.

---

## 1. Database Overview

- **Database Engine**: MongoDB Atlas (or local MongoDB v5+)
- **Database Name**: `uniBookingsDB`
- **Driver**: Official `mongodb` npm driver (`^5.8.0`)
- **Connection URI Format**:
  ```text
  mongodb+srv://<DB_USER>:<DB_PASS>@<cluster-url>/?retryWrites=true&w=majority
  ```

---

## 2. Collection Schemas

### 2.1 `colleges` Collection

Stores institutional profiles and admissions information.

```json
{
  "_id": { "$oid": "64bc812a1f2e1a3d5b6c7890" },
  "college": "Stanford University",
  "image": "https://images.unsplash.com/photo-1541339907198-e08756dedf3f",
  "admission_date": "October 15, 2026",
  "admission_process": [
    "Online application form via UniBooking",
    "High school transcript & standard test submissions",
    "Virtual interview with admissions committee"
  ],
  "events_details": "Annual Autumn Hackathon & Global Research Symposium",
  "research_history": "Ranked among top world institutions for patent production and high-impact computing research.",
  "research_number": 842,
  "research_work": "Distributed neural networking and quantum simulation frameworks.",
  "sports": [
    { "sports_category": "Basketball", "details": "NCAA Pac-12 division champions" },
    { "sports_category": "Swimming", "details": "Olympic-grade aquatic center and coaching" }
  ],
  "gallary": [
    { "_id": "1", "image": "https://images.unsplash.com/photo-1562774053-701939374585" },
    { "_id": "2", "image": "https://images.unsplash.com/photo-1523050854058-8df90110c9f1" }
  ],
  "rating": 4.8
}
```

### 2.2 `users` Collection

Stores synchronized student profiles.

```json
{
  "_id": { "$oid": "64bc812a1f2e1a3d5b6c7891" },
  "name": "Alex Mercer",
  "email": "alex.mercer@example.com",
  "image": "https://lh3.googleusercontent.com/a/default-user=s96-c",
  "address": "452 Campus Drive, Palo Alto, CA",
  "college": "Stanford University"
}
```

### 2.3 `admissions` Collection

Stores submitted admission applications.

```json
{
  "_id": { "$oid": "64bc812a1f2e1a3d5b6c7892" },
  "name": "Alex Mercer",
  "subject": "Electrical Engineering & Computer Science",
  "email": "alex.mercer@example.com",
  "phone": "+1 (555) 234-5678",
  "address": "452 Campus Drive, Palo Alto, CA",
  "dob": "2004-03-22",
  "image": "https://example.com/student_photo.jpg",
  "college": "Stanford University"
}
```

### 2.4 `feedback` Collection

Stores student ratings and testimonials.

```json
{
  "_id": { "$oid": "64bc812a1f2e1a3d5b6c7893" },
  "college": "Stanford University",
  "name": "Alex Mercer",
  "email": "alex.mercer@example.com",
  "image": "https://lh3.googleusercontent.com/a/default-user=s96-c",
  "rating": 5,
  "feedback": "Incredible campus, accessible professors, and cutting-edge laboratory facilities."
}
```

---

## 3. Recommended Database Indexes

Run the following commands in the MongoDB Shell (`mongosh`) or MongoDB Compass to optimize performance:

```javascript
use uniBookingsDB;

// Ensure quick lookup for college queries
db.colleges.createIndex({ college: 1 });

// Ensure fast upserts and lookups for user profiles
db.users.createIndex({ email: 1 }, { unique: true });

// Optimize query for student's applied admissions
db.admissions.createIndex({ email: 1 });
db.admissions.createIndex({ college: 1 });

// Index feedback by college
db.feedback.createIndex({ college: 1 });
```

---

## 4. Seeding Initial Data

### Via MongoDB Compass or mongosh:
1. Connect to your cluster.
2. Select or create the database `uniBookingsDB`.
3. Create the collections: `colleges`, `users`, `admissions`, `feedback`.
4. Import sample college documents into `colleges`.
