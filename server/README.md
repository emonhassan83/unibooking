# UniBooking - Backend Server

The backend REST API for the **UniBooking** platform, built with Node.js, Express, and MongoDB.

## Features
- RESTful endpoints for colleges, admissions, student profiles, and reviews.
- Native MongoDB Driver with aggregation pipeline filtering.
- CORS configured for frontend integration.
- Ready for serverless deployment on Vercel.

## Quick Start
```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env

# Start development server
npm run dev

# Start production server
npm start
```
Server runs on `http://localhost:5000`.

## Scripts
- `npm start`: Runs `node index.js`.
- `npm run dev`: Runs `nodemon index.js` with auto-reload.
- `npm run build`: Build check for deployment pipelines.
