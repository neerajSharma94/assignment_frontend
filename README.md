> **📦 This project has moved.** It now lives in the [hospital-management-system](https://github.com/neerajSharma94/hospital-management-system) monorepo (`apps/web`), rewritten in TypeScript with tests, CI and Docker. This repository is archived.

# 🏥 Hospital Management System: Frontend

A React dashboard for a hospital management system. Each role (admin, hospital admin, doctor, nurse) gets its own views for managing staff, registering patients, recording vitals and viewing patient health trends.

Backend API: [assignment_backend](https://github.com/neerajSharma94/assignment_backend)

## ✨ Features

- 🔐 **Login with role-based routing**: each user lands on the dashboard for their role
- 🛡️ **Admin**: onboard hospital admins
- 🧑‍💼 **Hospital admin**: add doctors and nurses, view the staff table
- 🩺 **Nurse**: register patients and record measurements with a date-time picker
- 📈 **Doctor**: patient list with **heart-rate trend charts** (Chart.js)
- 🔔 Toast notifications, a responsive layout, and the Material UI design system

## 🧰 Tech stack

React 18 · Vite · React Router · Redux · Context API · Material UI (MUI / Joy UI / X Date Pickers) · Chart.js · Axios · Day.js · React Toastify

## 🗂️ Project structure

```
src/
├── components/       # Header, Layout, AddUser, DateTimePicker
├── routes/           # Route definitions
├── utils/            # User context, auth helpers, API URLs
└── view/
    ├── Login/
    ├── AdminDashboard/
    ├── HospitalAdmin/
    ├── Staff/
    ├── NurseDashboard/   # Add patient, add measurements
    └── DoctorDashboard/  # Patients + heart-rate chart
```

## 🚀 Getting started

```bash
git clone https://github.com/neerajSharma94/assignment_frontend.git
cd assignment_frontend
npm install
```

Point the app at your backend in `.env`:

```env
VITE_BASE_URL=http://localhost:8000/api/
```

Run the dev server:

```bash
npm run dev
```
