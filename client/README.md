# UniBooking - Frontend Client

The frontend client application for the **UniBooking** platform, built with React 18, Vite, Tailwind CSS, DaisyUI, and Firebase Authentication.

## Features
- **College Exploration**: Search and browse detailed college profiles, research achievements, sports, and campus galleries.
- **Online Admission Application**: Complete and submit college admission forms with instant feedback.
- **My College Portal**: View applied colleges and submit ratings and reviews.
- **Firebase Authentication**: Email/Password and Google OAuth login integration.
- **Student Profile**: Manage personal contact details, college enrollment, and address.

## Quick Start
```bash
# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local

# Start development server
npm run dev

# Build for production
npm run build

# Lint source code
npm run lint
```
Client runs on `http://localhost:5173`.

## Deployment
Hosted on Firebase Hosting (`https://uni-bookings.web.app`):
```bash
npm run build
firebase deploy --only hosting
```
