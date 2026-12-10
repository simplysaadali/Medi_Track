<div align="center">

![Medi Track banner](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027&height=210&section=header&text=Medi%20Track&fontSize=68&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Healthcare%20appointment%20management&descSize=20&descAlignY=56&descAlign=50)

# Medi Track

**A secure, full-stack clinic portal for patients and staff**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_App-14B8A6?style=for-the-badge&logo=vercel&logoColor=white)](https://medi-track-blue-sigma.vercel.app)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=0F172A)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

</div>

Medi Track connects patients with a clear appointment workflow while giving clinic staff a protected view of the full schedule. Patients can register, log in, request appointments, review their status, and reset their password. Staff can review all appointments and confirm or cancel requests.

<div align="center">
  <img src="https://raw.githubusercontent.com/simplysaadali/Medi_Track/main/ScreenShots/Dashboard.png" alt="Medi Track dashboard" width="900">
</div>

---

## Features

### For patients

- Create an account and sign in securely
- Request an appointment with a doctor, date, time, and reason
- View personal appointment history and current status
- Cancel appointments that belong to them
- Recover a forgotten password using a time-limited reset token

### For clinic staff

- View the clinic-wide appointment queue
- Confirm or cancel appointment requests
- Work through patient name, reason, doctor, and appointment details
- Access staff features only when the server verifies the staff role

### Security

- Passwords hashed with `bcryptjs`
- JWT authentication stored in an HttpOnly cookie
- Server-side authentication and role checks
- Protected frontend routes
- Helmet security headers
- MongoDB query sanitization
- Authentication route rate limiting
- Credentialed CORS configuration

---

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite, React Router, Redux Toolkit, Axios |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens, HttpOnly cookies, bcryptjs |
| Security | Helmet, express-rate-limit, express-mongo-sanitize |
| Deployment | Vercel |

---

## Application Flow

```mermaid
flowchart LR
    A[Patient or Staff Login] --> B[JWT Session Cookie]
    B --> C[Protected React Routes]
    C --> D[Appointment Request]
    D --> E[(MongoDB)]
    E --> F[Staff Schedule]
    F --> G{Staff Decision}
    G --> H[Confirmed]
    G --> I[Cancelled]
    E --> J[Patient Status View]

    style A fill:#0F766E,color:#FFFFFF,stroke:#0F766E
    style B fill:#14B8A6,color:#FFFFFF,stroke:#14B8A6
    style E fill:#5E60CE,color:#FFFFFF,stroke:#5E60CE
    style F fill:#14B8A6,color:#FFFFFF,stroke:#14B8A6
    style H fill:#22C55E,color:#FFFFFF,stroke:#22C55E
    style I fill:#EF4444,color:#FFFFFF,stroke:#EF4444
```

---

## Project Structure

```text
Medi_Track/
├── client/
│   ├── src/
│   │   ├── api/axios.js
│   │   ├── app/store.js
│   │   ├── components/Navbar.jsx
│   │   ├── features/
│   │   │   ├── appointments/
│   │   │   └── auth/
│   │   ├── routes/
│   │   └── styles.css
│   └── package.json
├── server/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── index.js
│   └── package.json
├── ScreenShots/
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB locally or an Atlas connection string

### 1. Configure the backend

```bash
cd server
npm install
```

Create `server/.env` from `.env.example`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/meditrack
JWT_SECRET=replace-with-a-long-random-secret
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Start the API:

```bash
npm run dev
```

The API will be available at `http://localhost:5000`.

### 2. Configure the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173`.

For local frontend setup, create `client/.env` if needed:

```env
VITE_API_URL=http://localhost:5000
```

> Use the same host for the frontend and API configuration. Mixing `localhost` and `127.0.0.1` can place authentication cookies in a separate browser cookie scope.

---

## Staff Account Setup

New accounts are registered with the `patient` role. To test the staff workflow, set an existing account's role in MongoDB:

```js
db.users.updateOne(
  { email: "staff@example.com" },
  { $set: { role: "staff" } }
)
```

Sign out and sign in again after changing the role. The staff schedule link will then appear in the navigation bar.

---

## API Overview

### Authentication

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create a patient account |
| `POST` | `/api/auth/login` | Sign in and set the auth cookie |
| `GET` | `/api/auth/me` | Restore the current session |
| `POST` | `/api/auth/logout` | Clear the auth cookie |
| `POST` | `/api/auth/forgot-password` | Request a password reset |
| `POST` | `/api/auth/reset-password/:raw` | Set a new password |

### Appointments

| Method | Endpoint | Access |
| --- | --- | --- |
| `GET` | `/api/appointments` | Authenticated patient |
| `POST` | `/api/appointments` | Authenticated patient |
| `DELETE` | `/api/appointments/:id` | Appointment owner |
| `GET` | `/api/staff/appointments` | Staff only |
| `PATCH` | `/api/staff/appointments/:id/status` | Staff only |

### Health Check

```text
GET http://localhost:5000/api/health
```

---

## Screenshots

### Login

<div align="center">
  <img src="https://raw.githubusercontent.com/simplysaadali/Medi_Track/main/ScreenShots/Login_Page.png" alt="Medi Track login page" width="900">
</div>

### Patient Dashboard

<div align="center">
  <img src="https://raw.githubusercontent.com/simplysaadali/Medi_Track/main/ScreenShots/Dashboard.png" alt="Medi Track patient dashboard" width="900">
</div>

### My Appointments

<div align="center">
  <img src="https://raw.githubusercontent.com/simplysaadali/Medi_Track/main/ScreenShots/My_Appointments.png" alt="Medi Track appointments" width="900">
</div>

### Staff Clinic Schedule

<div align="center">
  <img src="https://raw.githubusercontent.com/simplysaadali/Medi_Track/main/ScreenShots/Staff_Approving.png" alt="Medi Track staff approval screen" width="900">
</div>

---

## Validation

Build the frontend:

```bash
cd client
npm run build
```

Check the backend entrypoint:

```bash
cd server
node --check index.js
```

---

## License

No license has been specified for this project.

<div align="center">

**Built for clear appointments, calmer clinics, and better patient follow-up.**

</div>
