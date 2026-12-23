<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:090a0f,55:111827,100:1e293b&height=175&section=header&text=NestFix&fontSize=38&fontColor=f8fafc&fontAlignY=42&desc=Home%20Services%20Booking%20and%20Professional%20Verification%20Platform&descColor=94a3b8&descAlignY=66&descSize=15&animation=fadeIn" width="100%" alt="NestFix Banner" />

<p>
  <a href="https://github.com/j-pushkaraj/NestFix/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/NestFix?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/NestFix/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/NestFix?logo=github&style=flat-square&labelColor=090A0F&logoColor=E2E8F0&color=1E293B" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/NestFix?style=flat-square&labelColor=090A0F&color=1E293B" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/NestFix?style=flat-square&labelColor=090A0F&color=1E293B" alt="Last Commit" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.12-1E293B?logo=python&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-3.0-1E293B?logo=flask&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Flask" />
  <img src="https://img.shields.io/badge/SQLAlchemy-2.0-1E293B?logo=sqlalchemy&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Flask--Migrate-4.0-1E293B?logo=alembic&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Flask-Migrate" />
  <img src="https://img.shields.io/badge/Bootstrap-5.3-1E293B?logo=bootstrap&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/SQLite_WAL-1E293B?logo=sqlite&style=flat-square&labelColor=090A0F&logoColor=E2E8F0" alt="SQLite" />
</p>

<p>
  <a href="#overview"><strong>Overview</strong></a> •
  <a href="#features"><strong>Features</strong></a> •
  <a href="#architecture"><strong>Architecture</strong></a> •
  <a href="#tech-stack"><strong>Tech Stack</strong></a> •
  <a href="#getting-started"><strong>Getting Started</strong></a> •
  <a href="#routes"><strong>Routes & Workflows</strong></a> •
  <a href="#structure"><strong>Structure</strong></a>
</p>

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="overview"></a>
## Overview

**NestFix** is a multi-role home services web application that bridges homeowners with verified local professionals across core maintenance categories such as **Plumbing**, **Electrical**, and **AC Servicing**.

Built with **Flask**, **SQLAlchemy**, **Flask-Migrate (Alembic)**, and **SQLite in WAL (Write-Ahead Logging) mode**, NestFix pairs a responsive animated storefront with a structured document-verification and credential-provisioning pipeline:

- **🪪 Document-Backed Professional Onboarding**: Service professionals submit profile details, skills, service city/pincode, and identity/credential proofs (`PDF`, `DOC/DOCX`, `PNG`, `JPG/JPEG`) via `/hire`.
- **✅ Admin Verification & Automated Credential Delivery**: Admins preview uploaded identity proofs inside a dedicated verification modal (`/verify_profiles`), approve or reject candidates, and trigger automatic cryptographically secure 10-character password generation (`secrets`) emailed via **TLS SMTP**.
- **🔐 Unified Multi-Role Login**: A single `/login` portal authenticates **Customers**, **Verified Professionals**, and the **Administrator**, routing each to their tailored session-backed dashboard.
- **⚡ Concurrency-Ready SQLite Storage**: Configured with `PRAGMA journal_mode=WAL` and Alembic schema migrations for reliable concurrent reads and writes.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="features"></a>
## Role-Based Features Showcase

| Role | Core Capabilities | Key Workflows |
|---|---|---|
| **🏠 Customer** | • Self-service account registration (`/signup`) with password confirmation & duplicate-email checks<br>• Dedicated Customer Dashboard (`/customer_dashboard`)<br>• Browse home services (Plumbing, Electrical, AC Servicing) | • Unified session authentication via `/login`<br>• Backed by `Customer`, `Service`, and `ServiceRequest` relational models (`Pending`, `In Progress`, `Completed`, plus reviews) |
| **🔧 Service Professional** | • Comprehensive onboarding form (`/hire`) capturing phone, age, gender, languages, skills, city, pincode & ID proof upload<br>• Dedicated Professional Dashboard (`/prof_dashboard`) | • Starts in `Pending` verification status<br>• Receives an auto-generated password by email immediately upon Admin approval |
| **🛡️ Administrator** | • Centralized Admin Dashboard (`/admin`) for platform oversight<br>• Dedicated Document Verification queue (`/verify_profiles`) with inline modal previews | • One-click **Approve** (`/approve/<id>`) generates credentials & dispatches welcome email<br>• One-click **Reject** (`/reject/<id>`) purges unverified applications |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="architecture"></a>
## System Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend Views - Bootstrap + AOS + Jinja2"]
        Landing["Public Landing & Services (/)"]
        CustUI["Customer Dashboard"]
        ProfUI["Professional Portal & Onboarding"]
        AdminUI["Admin & Document Verification UI"]
    end

    subgraph Server["Flask Monolith (app.py - Port 5000)"]
        Auth["Unified Role Login & Sessions"]
        Hire["Professional Onboarding & Upload Filter"]
        Verify["Approval Engine + Secrets Password Gen"]
        SMTP["TLS SMTP Mailer (smtplib)"]
    end

    subgraph Storage["Persistence Layer"]
        DB[("SQLite WAL - nestfix.db")]
        Alembic["Alembic Migrations (migrations/)"]
        Uploads["Document Store (static/uploads/)"]
    end

    Landing --> Auth
    Landing --> Hire
    Auth --> CustUI
    Auth --> ProfUI
    Auth --> AdminUI
    Hire --> Uploads
    Hire --> DB
    AdminUI --> Verify
    Verify --> DB
    Verify --> SMTP
    Alembic -.->|Schema Evolution| DB
    Auth <--> DB

    style Landing fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style CustUI fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style ProfUI fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    style AdminUI fill:#0b1120,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    style Auth fill:#171c2b,stroke:#a5b4fc,stroke-width:1.5px,color:#f8fafc
    style Hire fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
    style Verify fill:#111827,stroke:#818cf8,stroke-width:1.5px,color:#f8fafc
    style SMTP fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    style DB fill:#0b1120,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    style Alembic fill:#171c2b,stroke:#a5b4fc,stroke-width:1.5px,color:#f8fafc
    style Uploads fill:#0f172a,stroke:#64748b,stroke-width:1.5px,color:#f8fafc
```

### Database Models (`app.py`)
- **`Customer`**: `id`, `name`, `email` *(unique)*, `password`
- **`Professional`**: `id`, `name`, `email` *(unique)*, `phone`, `age`, `gender`, `languages`, `skills`, `city`, `pincode`, `document_filename`, `status` *(default `Pending`)*, `password` *(generated on approval)*
- **`Service`**: `id`, `name`, `description`, `price`, `time_required`, `image_url`
- **`ServiceRequest`**: `id`, `customer_id`, `service_id`, `date`, `time`, `status` *(`Pending` / `In Progress` / `Completed`)*, `professional_id`, `review`

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Backend Framework** | ![Flask](https://img.shields.io/badge/Flask-3.0-1E293B?logo=flask&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Server-side routing, session authentication, and file upload handling |
| **ORM & Migrations** | ![SQLAlchemy](https://img.shields.io/badge/Flask--SQLAlchemy-3.1-1E293B?logo=sqlalchemy&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![Flask-Migrate](https://img.shields.io/badge/Flask--Migrate-4.0-1E293B?logo=alembic&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Relational schema modeling and Alembic database migrations |
| **Database** | ![SQLite](https://img.shields.io/badge/SQLite-WAL_Mode-1E293B?logo=sqlite&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Lightweight relational storage configured with `PRAGMA journal_mode=WAL` |
| **Frontend & Animation** | ![Bootstrap](https://img.shields.io/badge/Bootstrap-5_%20_4-1E293B?logo=bootstrap&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) ![AOS](https://img.shields.io/badge/AOS-2.3-1E293B?logo=css3&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Responsive cards, modals, and scroll-triggered UI animations |
| **Notifications & Security** | ![SMTP](https://img.shields.io/badge/smtplib_TLS_%2B_secrets-1E293B?logo=gmail&style=flat-square&labelColor=090A0F&logoColor=E2E8F0) | Cryptographic password generation (`secrets`) and automated Gmail TLS notifications |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## Getting Started

### Prerequisites
- **Python** `3.10+` (developed on Python `3.12`)

### Installation & Running Locally

1. **Clone the repository**:
   ```bash
   git clone https://github.com/j-pushkaraj/NestFix.git
   cd NestFix
   ```

2. **Create and activate a fresh virtual environment**:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate       # Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install flask flask-sqlalchemy flask-migrate python-dotenv
   ```

4. **Configure SMTP credentials** *(optional — required for sending approval emails)*:
   Update `sender_email` and `sender_password` inside `send_email()` in `app.py` with your Gmail App Password (or switch to environment variables before deploying).

5. **Run the application**:
   ```bash
   python app.py
   ```
   > Tables are created automatically via `db.create_all()` on startup. Visit **`http://127.0.0.1:5000`**.

### Default Admin Credentials

| Role | Email | Password |
|---|---|---|
| **Administrator** | `admin@gmail.com` | `admin123` |

> Customers register via `/signup`; Service Professionals apply via `/hire` and receive login passwords automatically upon approval in `/verify_profiles`.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="routes"></a>
## Application Routes & Workflows

<details open>
<summary><strong>Click to expand / collapse all Flask Routes</strong></summary>

| Method | Route | Access | Description |
|---|---|---|---|
| `GET` | `/` | Public | Animated landing page showcasing NestFix overview and core home services. |
| `GET` / `POST` | `/login` | Public | Unified authentication for Customers, Admin, and Approved Professionals. |
| `GET` / `POST` | `/signup` | Public | Customer account registration with duplicate-email check. |
| `GET` / `POST` | `/hire` | Public | Professional onboarding with document upload (`pdf`, `docx`, `doc`, `jpg`, `jpeg`, `png`). |
| `GET` | `/customer_dashboard` | Customer | Session-protected dashboard for browsing and managing service requests. |
| `GET` | `/prof_dashboard` | Professional | Session-protected dashboard for verified service professionals. |
| `GET` | `/admin` | Admin | Administrative control center with quick links to verification and platform tools. |
| `GET` | `/verify_profiles` | Admin | Lists all `Pending` professionals with modal document previews. |
| `POST` | `/approve/<id>` | Admin | Approves a professional, generates a random 10-char password, and emails login credentials. |
| `POST` | `/reject/<id>` | Admin | Rejects and deletes a pending professional application. |

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

<a id="structure"></a>
## Project Structure

```text
NestFix/
├── app.py                         # Main Flask application, SQLAlchemy models, SMTP & all routes (Port 5000)
├── migrations/                    # Alembic / Flask-Migrate database migration environment & versions
├── instance/
│   └── nestfix.db                 # SQLite instance database
├── static/
│   ├── images/                    # Hero banner & service category imagery
│   └── uploads/                   # Uploaded professional verification documents
├── templates/
│   ├── index.html                 # Public landing storefront with AOS animations
│   ├── login.html                 # Unified multi-role login page
│   ├── signup.html                # Customer registration page
│   ├── hire.html                  # Professional application & document upload form
│   ├── customer_dashboard.html    # Customer service management dashboard
│   ├── prof_dashboard.html        # Verified professional dashboard
│   ├── admin_dashboard.html       # Admin control panel
│   ├── verification.html          # Pending professional document verification & modals
│   ├── service_professionals.html # Professional directory template
│   └── settings.html              # Account settings template
└── README.md
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg" width="100%" alt="" />
</div>

## Author

<div align="center">

Built by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)** · Repository: [NestFix](https://github.com/j-pushkaraj/NestFix)

<img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/footer.svg" width="100%" alt="Footer Wave" />

</div>
