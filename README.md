<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:155e75,100:0284c7&height=190&section=header&text=MediCore%20HMS&fontSize=46&fontAlignY=38&desc=Hospital%20Management%20System%20%7C%20EHR%20%7C%20Clinical%20Operations%20Portal&descAlignY=62&descSize=16&fontColor=ffffff" width="100%" alt="MediCore HMS Header" />

  <p align="center">
    <b>A full-stack Hospital Management &amp; Electronic Health Records (EHR) platform built for clinical coordination, inpatient/outpatient workflows, pharmacy &amp; lab tracking, billing, and role-based administration.</b>
  </p>

  <p align="center">
    <a href="https://hospital-management-system-green-eight.vercel.app" target="_blank"><img src="https://img.shields.io/badge/Live_Demo-Launch_Portal-0284c7?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" /></a>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
    <img src="https://img.shields.io/badge/Express.js-REST_API-000000?style=flat-square&logo=express&logoColor=white" alt="Express.js" />
    <img src="https://img.shields.io/badge/MySQL-Relational_DB-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
    <img src="https://img.shields.io/badge/Frontend-Vanilla_JS_SPA-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JS SPA" />
    <img src="https://img.shields.io/badge/JWT-RBAC_Security-1f2937?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT RBAC" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License" /></a>
  </p>

</div>

---

## Core Operational Modules

| Module | Core Functionality | Impact |
| :--- | :--- | :--- |
| **Patient & EHR Engine** | OPD/IPD registration, admissions, clinical history, vitals tracking, and digital medical records. | Centralizes longitudinal patient records across departments. |
| **Doctor & Appointment Desk** | Department-based appointment scheduling across Cardiology, Orthopedics, Neurology, Pediatrics, Oncology, and more. | Prevents slot conflicts and organizes consultation queues. |
| **Pathology & Lab Diagnostics** | Diagnostic test requisitions, sample tracking, result entry, and clinical reporting. | Speeds up lab turnaround between clinicians and diagnostics staff. |
| **Pharmacy & Stock Control** | Medication inventory management, prescription dispensing, and stock level monitoring. | Helps prevent stockouts and ensures accurate prescription fulfillment. |
| **Billing & Financial Reporting** | Consolidated consultation, pharmacy, and lab invoicing with payment tracking and reports. | Simplifies financial reconciliation and receipt generation. |
| **Audit Trail & Scheduled Backups** | API-level audit logging (`middleware/audit.js`) plus automated cron database backup jobs (`utils/scheduler.js`). | Supports traceability and scheduled disaster recovery snapshots. |

---

## System Architecture

MediCore uses a Single Page Application (SPA) frontend served alongside a modular Express REST API backed by MySQL:

```mermaid
graph LR
    subgraph Client["Frontend SPA (HTML5 / CSS3 / JS)"]
        UI["Modular Page Controllers\n(frontend/js/pages/)"]
        RBAC["Role-Based View Gating\n(frontend/js/rbac.js)"]
        API_CLIENT["Authenticated Fetch Client\n(frontend/js/api.js)"]
    end

    subgraph Server["Node.js + Express Backend"]
        ROUTER["REST API Routers\n(backend/routes/)"]
        AUTH["JWT & RBAC Middleware\n(backend/middleware/auth.js)"]
        AUDIT["Audit Trail Interceptor\n(backend/middleware/audit.js)"]
    end

    subgraph DataStore["MySQL & Recovery"]
        DB[("MySQL Database\n(mysql2/promise Pool)")]
        BACKUP["Cron & Manual Backups\n(backend/db/backup.js)"]
    end

    UI --> RBAC --> API_CLIENT --> ROUTER --> AUTH --> AUDIT --> DB
    DB --> BACKUP
```

<details>
<summary><b>Project Structure</b></summary>

```text
Hospital-Management-System/
â”œâ”€â”€ frontend/
â”‚   â”œâ”€â”€ index.html             # SPA shell entry point
â”‚   â”œâ”€â”€ css/styles.css         # Application styling
â”‚   â””â”€â”€ js/
â”‚       â”œâ”€â”€ app.js             # Router & global application state
â”‚       â”œâ”€â”€ api.js             # Authenticated REST client
â”‚       â”œâ”€â”€ rbac.js            # Role-based navigation & permissions
â”‚       â”œâ”€â”€ utils.js           # Formatting & UI helpers
â”‚       â””â”€â”€ pages/             # Module views (patients, doctors, emr, lab, pharmacy, billing, reports, staff, users)
â”œâ”€â”€ backend/
â”‚   â”œâ”€â”€ index.js               # Express entry point & static serving
â”‚   â”œâ”€â”€ .env.example           # Environment template
â”‚   â”œâ”€â”€ config/db.js           # MySQL connection pool & query helpers
â”‚   â”œâ”€â”€ middleware/            # JWT auth & audit trail middleware
â”‚   â”œâ”€â”€ routes/                # 13 REST domain routers
â”‚   â”œâ”€â”€ utils/scheduler.js     # Automated backup cron scheduler
â”‚   â””â”€â”€ db/                    # SQL schema, migration, seeders & backup logic
â””â”€â”€ package.json
```

</details>

---

## Quick Demo Access

Explore the deployed portal with any of the pre-seeded role accounts:

| Role | Username | Password | Access Scope |
| :--- | :--- | :--- | :--- |
| **System Admin** | `admin` | `Admin@123` | Full administrative controls, user management, audit logs & backups |
| **Chief Doctor** | `dr.silva` | `Doctor@123` | Consultations, prescriptions, appointments & medical records |
| **Nurse Lead** | `nurse.kumari` | `Nurse@123` | Inpatient wards, patient vitals & admissions |
| **Patient** | `patient` | `Patient@123` | Personal health portal, appointments & billing |

<details>
<summary><b>Full Seeded Roster (21 Multi-Department Demo Accounts)</b></summary>

| Role | Username | Password | Full Name | Department / Focus |
| :--- | :--- | :--- | :--- | :--- |
| **Administrator** | `admin` | `Admin@123` | Kavindu Perera | System Admin / Full Access |
| **Doctor** | `dr.silva` | `Doctor@123` | Dr. Nuwan Silva | Cardiology |
| **Doctor** | `dr.fernando` | `Doctor@123` | Dr. Dilani Fernando | Orthopedics |
| **Doctor** | `dr.jayawardena` | `Doctor@123` | Dr. Asanka Jayawardena | Neurology |
| **Doctor** | `dr.wickramasinghe` | `Doctor@123` | Dr. Thilini Wickramasinghe | Pediatrics |
| **Doctor** | `dr.rajapaksa` | `Doctor@123` | Dr. Chamari Rajapaksa | Gynecology |
| **Doctor** | `dr.dissanayake` | `Doctor@123` | Dr. Roshan Dissanayake | General Medicine |
| **Doctor** | `dr.bandara` | `Doctor@123` | Dr. Sachini Bandara | Oncology |
| **Nurse** | `nurse.kumari` | `Nurse@123` | Kumari Rathnayake | Inpatient Ward |
| **Nurse** | `nurse.sewwandi` | `Nurse@123` | Sewwandi Gunawardena | Emergency Ward |
| **Nurse** | `nurse.priyanka` | `Nurse@123` | Priyanka Herath | General Ward |
| **Receptionist** | `reception.imalka` | `Staff@123` | Imalka Senanayake | Front Desk & Appointments |
| **Receptionist** | `reception.nadeesha` | `Staff@123` | Nadeesha Wijesinghe | Patient Registration |
| **Pharmacist** | `pharma.ruwan` | `Pharma@123` | Ruwan Karunaratne | Pharmacy Dispenser |
| **Pharmacist** | `pharma.sanduni` | `Pharma@123` | Sanduni Amarasinghe | Pharmacy Stock Lead |
| **Lab Technician** | `lab.saman` | `Lab@123` | Saman Kodithuwakku | Pathology & Blood Lab |
| **Lab Technician** | `lab.nishani` | `Lab@123` | Nishani Pathirana | Diagnostics Lab |
| **Accountant** | `accounts.dinesh` | `Accounts@123` | Dinesh Madushanka | Billing & Cashier |
| **Accountant** | `accounts.hiruni` | `Accounts@123` | Hiruni Jayasooriya | Financial Reports |
| **Patient** | `patient.kasun` | `Patient@123` | Kasun Perera | Personal Health Records |
| **Patient** | `patient` | `Patient@123` | Kasun Perera (Patient) | Quick Patient Demo |

</details>

---

## Local Development Setup

### Prerequisites
- **Node.js 18+** and **npm**
- **MySQL 8.0+** running locally or remotely

### 1. Clone & Install
```bash
git clone https://github.com/Sh3hann/Hospital-Management-System.git
cd Hospital-Management-System
npm install
```

### 2. Configure Environment
Copy `backend/.env.example` to `backend/.env` and fill in your MySQL credentials:

```bash
cp backend/.env.example backend/.env
```

```env
PORT=3000
NODE_ENV=development
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=hms_db
JWT_SECRET=replace-with-a-secure-jwt-secret
JWT_EXPIRES_IN=8h
```

### 3. Migrate & Seed Database
```bash
npm run migrate
npm run seed
```

### 4. Start the Server
```bash
npm run dev     # Development mode with nodemon
npm start       # Production start
```

Open **http://localhost:3000** in your browser.

---

## License

Released under the [MIT License](LICENSE) Â© 2026 [Akil Shehan](https://github.com/Sh3hann).

<div align="center">

<a href="https://itzshehan.xyz/"><img src="https://img.shields.io/badge/Portfolio-itzshehan.xyz-f59e0b?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/akil-shehan"><img src="https://img.shields.io/badge/LinkedIn-Akil_Shehan-0077b5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Sh3hann"><img src="https://img.shields.io/badge/GitHub-@Sh3hann-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>

</div>
