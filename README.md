# 🩸 BloodBridge

<div align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16%2B-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Secure-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**A mission-critical blood donation platform bridging hospitals, eligible donors, and administrators during emergency blood shortages.**

[Preview](#-preview) • [Features](#-key-features) • [Workflow](#-workflow-overview) • [Tech Stack](#-tech-stack) • [Setup Guide](#-getting-started) • [API Endpoints](#-api-architecture)

</div>

---

## 📸 Preview

<div align="center">

![BloodBridge Home Page](docs/screenshots/home.png)

*BloodBridge landing page featuring real-time emergency network alerts, live blood request feed, and quick-access donor & hospital portals.*

</div>

---

## 📌 Problem Statement

During critical medical emergencies, hospitals struggle to locate compatible blood donors on short notice. Traditional channels—phone chains, spreadsheets, social media posts, and manual outreach—are slow, fragmented, and prone to coordination failures.

**BloodBridge** streamlines the end-to-end blood procurement and donation process. Hospitals broadcast urgent blood requests, eligible donors receive actionable alerts, applications are tracked transparently, and completed donations are recognized with verifiable digital donation certificates.

---

## ⚡ Workflow Overview

```text
       HOSPITAL                         DONOR                          ADMIN
          │                               │                              │
  Creates Blood Request                   │                     Verifies Accounts &
  (Urgency, Blood Group, Units)           │                     Monitors System Stats
          │                               │                              │
          ▼                               │                              │
  System Broadcasts ──────────────▶ Receives Alert                       │
                                          │                              │
                                   Reviews Request                       │
                                          │                              │
                                   Applies to Donate                     │
          │                               │                              │
  Reviews Donor Profile ◀─────────────────┘                              │
          │                                                              │
    Accept / Reject                                                      │
          │                                                              │
          ▼                                                              │
   Donation Completed ───────────────────────────────────────────▶ Generates Digital
                                                                   Donation Certificate
```

---

## 🚀 Key Features

### 🏥 Hospital Portal
* **Emergency Blood Requests:** Publish targeted requests with required units, blood group, urgency levels (`NORMAL`, `URGENT`, `CRITICAL`), and expiration timestamps.
* **Applicant Review & Verification:** View full donor profiles, medical eligibility, and past history. Accept or reject applications in one click.
* **Automated Request Fulfillment:** Real-time tracking of units needed vs. donors accepted.
* **Hospital Profile Management:** Maintain accredited hospital details, license numbers, address, and emergency contact numbers.

### 🩸 Donor Portal
* **Live Emergency Feed:** Browse, filter, and search active blood requests by blood group, urgency, and hospital location.
* **Seamless Application Tracking:** Monitor application status (`PENDING`, `ACCEPTED`, `REJECTED`, `COMPLETED`).
* **Interactive Notifications:** Notification center with instant alerts when applications are reviewed or urgent requests match their blood group.
* **Donor Profile:** Manage contact details, city, blood group, and emergency availability.
* **📜 Digital Donation Certificates:** Earn verifiable, printable, high-resolution certificates of appreciation upon verified completion of donations.

### 🛡️ Admin Portal
* **Platform Oversight:** Centralized command dashboard for platform-wide donor and hospital verification.
* **Entity Management:** Review registrations, inspect credentials, and activate/deactivate accounts.
* **Live Platform Analytics:** Real-time counts of total requests, fulfilled applications, active donors, and accredited hospitals.

### 🔐 Security & Identity
* **Role-Based Access Control (RBAC):** Distinct roles (`ROLE_DONOR`, `ROLE_HOSPITAL`, `ROLE_ADMIN`) enforced via Spring Security 6.
* **JWT Authentication:** Stateless, encrypted JSON Web Tokens for API authorization.
* **Email OTP Verification:** Self-service Forgot Password and Reset Password workflow powered by Spring Mail and one-time password (OTP) verification.
* **Input Validation & Sanitization:** Strict request validation with centralized error handling in `GlobalExceptionHandler`.

---

## 🛠️ Tech Stack

### Frontend
* **Core:** React 19, JavaScript (ESNext), HTML5, CSS3
* **Bundler & Tooling:** Vite 8
* **Routing:** React Router DOM (v6+)
* **HTTP Client:** Axios with JWT interceptors
* **UI & Aesthetics:** Custom design system, CSS design tokens, SVG icon library, Toast alerts, responsive glassmorphism and modern cards

### Backend
* **Language & Runtime:** Java 21 (LTS)
* **Framework:** Spring Boot 3.5+
* **Security:** Spring Security & jjwt (JSON Web Token)
* **Data Access:** Spring Data JPA & Hibernate ORM
* **Mailing:** Spring Boot Starter Mail (SMTP)
* **Build System:** Apache Maven

### Database
* **Relational Store:** PostgreSQL 16+

---

## 📂 Architecture & Domain Model

```text
                  ┌──────────────────────┐
                  │       Hospital       │
                  └──────────┬───────────┘
                             │ 1
                             │
                             ▼ N
                  ┌──────────────────────┐
                  │     BloodRequest     │
                  └──────────┬───────────┘
                             │ 1
                             │
                             ▼ N
                  ┌──────────────────────┐
                  │ DonationApplication  │
                  └──────────▲───────────┘
                             │ N
                             │
                             │ 1
                  ┌──────────┴───────────┐
                  │        Donor         │
                  └──────────────────────┘
```

---

## 💻 Getting Started

### Prerequisites
* **Java:** JDK 21+ installed and configured
* **Node.js:** v18.0+ & npm installed
* **Database:** PostgreSQL running locally or via Docker
* **SMTP Credentials:** Gmail app password or any SMTP provider (for OTP emails)

---

### 1. Clone the Repository
```bash
git clone https://github.com/kavya685/BloodBridge.git
cd BloodBridge
```

---

### 2. Configure Environment Variables
Create a `.env` file in the project root directory:

```env
# Database Credentials
DB_USERNAME=postgres
DB_PASSWORD=your_db_password

# Email / OTP Service (Gmail App Password)
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password

# Security & Admin Defaults
JWT_SECRET=YourSuperSecretKeyForJwtAuthenticationMustBeAtLeast256BitsLong2026!
ADMIN_EMAIL=admin@bloodbridge.com
ADMIN_PASSWORD=Admin@12345
```

---

### 3. Backend Setup
1. Create a PostgreSQL database named `bloodbridge`:
   ```sql
   CREATE DATABASE bloodbridge;
   ```
2. Build and run the Spring Boot application:
   ```bash
   ./mvnw clean spring-boot:run
   ```
   The backend will start at: `http://localhost:8080`

---

### 4. Frontend Setup
1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd bloodbridge-frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   The frontend will start at: `http://localhost:5173`

---

## 📡 API Architecture

| Domain | Method | Endpoint | Access |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/auth/donor/register` | Public |
| **Auth** | `POST` | `/api/auth/donor/login` | Public |
| **Auth** | `POST` | `/api/auth/hospital/register` | Public |
| **Auth** | `POST` | `/api/auth/hospital/login` | Public |
| **Auth** | `POST` | `/api/auth/forgot-password/generate-otp` | Public |
| **Auth** | `POST` | `/api/auth/forgot-password/verify-otp` | Public |
| **Auth** | `POST` | `/api/auth/forgot-password/reset-password` | Public |
| **Blood Requests** | `GET` | `/api/blood-requests` | Authenticated |
| **Blood Requests** | `POST` | `/api/blood-requests` | Hospital Only |
| **Blood Requests** | `PUT` | `/api/blood-requests/{id}` | Hospital Only |
| **Applications** | `POST` | `/api/applications/apply/{requestId}` | Donor Only |
| **Applications** | `GET` | `/api/applications/donor/my-applications` | Donor Only |
| **Applications** | `PUT` | `/api/applications/{id}/status` | Hospital Only |
| **Notifications** | `GET` | `/api/notifications` | Authenticated |
| **Notifications** | `PUT` | `/api/notifications/{id}/read` | Authenticated |
| **Admin** | `GET` | `/api/admin/dashboard-stats` | Admin Only |
| **Admin** | `PUT` | `/api/admin/verify-hospital/{id}` | Admin Only |
| **Admin** | `PUT` | `/api/admin/verify-donor/{id}` | Admin Only |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to check out [Issues](https://github.com/kavya685/BloodBridge/issues).
