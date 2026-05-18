# MedCare – Doctor Appointment Booking App

A full-featured React app for booking doctor appointments with login/registration flow.

## Features
- 🔐 Login & Registration (with demo account)
- 🩺 Browse 6 specialist doctors
- 🔍 Search & filter by specialty
- 📅 Select date & time slot
- ✅ Booking confirmation
- 🗓️ My Appointments page (view & cancel)
- 🔔 Toast notifications

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Run development server
```bash
npm run dev
```

### 3. Open in browser
Visit: http://localhost:5173

## Demo Login
- **Email:** demo@medcare.com
- **Password:** demo123

## Project Structure
```
medcare-app/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx       ← React entry point
    └── App.jsx        ← Main app (all pages & logic)
```

## Build for Production
```bash
npm run build
```
Output will be in the `dist/` folder.

## Tech Stack
- React 18 (Hooks)
- Vite 5
- Pure CSS-in-JS (no external UI library)
- Google Fonts (DM Sans)
