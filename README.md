<div align="center">

# 🏥 MEDILINK-AI

### A Secure, Paperless & AI-Integrated Digital Health Ecosystem

**One Health Identity. Connected Healthcare. Better Access.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://medilink-ai-9ey8.onrender.com)
![React](https://img.shields.io/badge/React_18-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

</div>

> ⏳ **Live demo note:** The application is hosted on Render's free tier. The first load may take around **30–40 seconds** while the server wakes up. Subsequent requests should load normally.

---

## 📌 Overview

Medical records are often scattered across hospitals, diagnostic labs and paper files. **MEDILINK-AI** aims to bring healthcare information together through a single **Digital Health ID**, connecting patients, doctors, hospitals and diagnostic labs on one platform.

The platform is designed around patient-controlled access, allowing patients to manage who can view their medical information.

## 🎬 Live Demo

🔗 **Try MEDILINK-AI:** https://medilink-ai-9ey8.onrender.com

The live application may use demonstration data. Please do not enter real or sensitive medical information.

## 📸 Application Screenshots

### Sign In

<img src="./screenshots/login.webp" alt="MEDILINK-AI sign-in page" width="100%">

### Emergency Medical Access

<img src="./screenshots/emergency-access.webp" alt="Emergency medical access page" width="100%">

### Patient Dashboard

<img src="./screenshots/patient-dashboard.webp" alt="Patient dashboard with Health ID and QR health card" width="100%">

### Doctor Dashboard

<img src="./screenshots/doctor-dashboard.webp" alt="Doctor dashboard and quick actions" width="100%">

### Hospital Dashboard

<img src="./screenshots/hospital-dashboard.webp" alt="Hospital dashboard and operational overview" width="100%">

### Patient Health Journey

<img src="./screenshots/patient-health-journey.webp" alt="Patient health journey and medical timeline" width="100%">

## 🚀 Key Features

- 🆔 **Digital Health ID:** A unique identity for every patient.
- 📂 **Unified Medical Records:** Treatment history, prescriptions and diagnostic reports in one place.
- 🔐 **Patient-Controlled Access:** Doctors and hospitals can request access; patients can grant or revoke permissions.
- 📱 **QR-Based Access:** Quick access to patient health information through a QR code.
- 🚑 **Emergency Handling:** Temporary records for unconscious or unverified patients, which can later be linked to the patient's history after verification.
- 🙂 **Face Identification:** Assists in identifying unconscious patients using face matching with `face-api.js`.
- 🧪 **Lab Integration:** Diagnostic staff can upload test results directly to patient records.
- 🤖 **AI Medical Insights:** Generates summaries of medical information to support doctors.
- 📄 **PDF Export:** Download medical records as PDF.

## 👥 User Roles

| Role | Capabilities |
|---|---|
| **Patient** | Manage health records, appointments and access permissions |
| **Doctor** | View patient history (with permission), manage consultations and prescriptions |
| **Hospital** | Manage check-ins, staff and hospital operations |
| **Lab / Diagnostic Staff** | Upload and manage patient test reports |
| **Admin** | Manage users and platform operations |

## 🔄 How It Works

```mermaid
flowchart LR
    A[Patient registers] --> B[Gets Digital Health ID]
    B --> C[Doctor / Hospital requests access]
    C --> D{Patient approves?}
    D -- Yes --> E[Doctor views records & treats]
    D -- No --> F[Access denied]
    E --> G[Lab uploads reports]
    G --> B
    H[Emergency: unknown patient] --> I[Temporary record created]
    I --> J[Verified later and merged into history]
```

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Wouter, TanStack Query, React Hook Form + Zod |
| **Backend** | Node.js, Express.js, TypeScript, Passport.js + JWT, WebSockets |
| **Database** | Drizzle ORM with SQLite (local development) and PostgreSQL (production) |
| **Other** | face-api.js, QR code generation & scanning, AI summarization, jsPDF + html2canvas |
| **Deployment** | Render (`render.yaml`) |

## 🧠 Technical Highlights

- Role-based access control across five user roles.
- Permission-based data sharing: records are visible only after patient approval.
- Real-time updates using WebSockets.
- End-to-end type safety with TypeScript, Zod validation and Drizzle ORM.
- Infrastructure as code through a one-file Render deployment configuration (`render.yaml`).

## 💻 Local Setup

**Prerequisites:** Node.js (v18+), npm and Git.

```bash
# 1. Clone the repository
git clone https://github.com/shivanandray215/MEDILINK-AI.git
cd MEDILINK-AI

# 2. Install dependencies
npm install

# 3. Configure the environment variables required by the application

# 4. Set up the database
npm run db:push

# 5. Start the development server
npm run dev
```

Refer to the application's configuration and deployment files for the environment settings required to run it locally.

## 🔒 Security & Privacy

- Role-based authentication and authorization.
- Patient-controlled access to medical data.
- Password hashing and JWT-based sessions.
- Application secrets are managed through environment configuration.

> **Disclaimer:** MEDILINK-AI is a learning project / prototype, not a certified clinical system. Face identification and AI-generated summaries must not be treated as definitive identity verification or medical diagnosis. Do not use real patient data.

## 🗺️ Future Improvements

- [ ] Appointment reminders (SMS / email)
- [ ] Multi-language support
- [ ] Improved AI summaries with source citations
- [ ] Automated tests and CI pipeline

---

<div align="center">

**MEDILINK-AI — One Health Identity. Connected Healthcare. Better Access.**

</div>
