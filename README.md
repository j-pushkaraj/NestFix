<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c2d12,50:ea580c,100:fbbf24&height=210&section=header&text=NestFix&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Home%20Services%20Booking%20and%20Professional%20Verification%20Platform&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="NestFix Banner" />
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=FB923C&center=true&vCenter=true&width=760&height=34&lines=Multi-Role+Home+Services+Marketplace+with+SQLite+WAL;Document-Backed+Professional+Verification+Modals;Automated+Cryptographic+Credential+Provisioning+via+SMTP" alt="Animated Highlights" />
  </p>


<p>
  <a href="https://github.com/j-pushkaraj/NestFix/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/NestFix?style=for-the-badge&color=ea580c&logo=github" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/NestFix/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/NestFix?style=for-the-badge&color=c2410c&logo=github" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/NestFix?style=for-the-badge&color=d97706" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/NestFix?style=for-the-badge&color=b45309" alt="Last Commit" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-3.0-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Flask--Migrate-4.0-9a3412?style=for-the-badge&logo=alembic&logoColor=white" alt="Flask-Migrate" />
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/SQLite_WAL-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="overview"></a>
## 🌟 Overview

**NestFix** is a multi-role home services web application that bridges homeowners with verified local professionals across core maintenance categories such as **Plumbing**, **Electrical**, and **AC Servicing**.

Built with **Flask**, **SQLAlchemy**, **Flask-Migrate (Alembic)**, and **SQLite in WAL (Write-Ahead Logging) mode**, NestFix pairs a responsive animated storefront with a structured document-verification and credential-provisioning pipeline:

- **🪪 Document-Backed Professional Onboarding**: Service professionals submit profile details, skills, service city/pincode, and identity/credential proofs (`PDF`, `DOC/DOCX`, `PNG`, `JPG/JPEG`) via `/hire`.
- **✅ Admin Verification & Automated Credential Delivery**: Admins preview uploaded identity proofs inside a dedicated verification modal (`/verify_profiles`), approve or reject candidates, and trigger automatic cryptographically secure 10-character password generation (`secrets`) emailed via **TLS SMTP**.
- **🔐 Unified Multi-Role Login**: A single `/login` portal authenticates **Customers**, **Verified Professionals**, and the **Administrator**, routing each to their tailored session-backed dashboard.
- **⚡ Concurrency-Ready SQLite Storage**: Configured with `PRAGMA journal_mode=WAL` and Alembic schema migrations for reliable concurrent reads and writes.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="features"></a>
## 🎯 Role-Based Features Showcase

| Role | Core Capabilities | Key Workflows |
|---|---|---|
| **🏠 Customer** | • Self-service account registration (`/signup`) with password confirmation & duplicate-email checks<br>• Dedicated Customer Dashboard (`/customer_dashboard`)<br>• Browse home services (Plumbing, Electrical, AC Servicing) | • Unified session authentication via `/login`<br>• Backed by `Customer`, `Service`, and `ServiceRequest` relational models (`Pending`, `In Progress`, `Completed`, plus reviews) |
| **🔧 Service Professional** | • Comprehensive onboarding form (`/hire`) capturing phone, age, gender, languages, skills, city, pincode & ID proof upload<br>• Dedicated Professional Dashboard (`/prof_dashboard`) | • Starts in `Pending` verification status<br>• Receives an auto-generated password by email immediately upon Admin approval |
| **🛡️ Administrator** | • Centralized Admin Dashboard (`/admin`) for platform oversight<br>• Dedicated Document Verification queue (`/verify_profiles`) with inline modal previews | • One-click **Approve** (`/approve/<id>`) generates credentials & dispatches welcome email<br>• One-click **Reject** (`/reject/<id>`) purges unverified applications |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="architecture"></a>
## 🏗️ System Architecture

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

    style Landing fill:#7c2d12,stroke:#fb923c,color:#ffffff
    style CustUI fill:#9a3412,stroke:#fdba74,color:#ffffff
    style ProfUI fill:#c2410c,stroke:#fcd34d,color:#ffffff
    style AdminUI fill:#78350f,stroke:#fbbf24,color:#ffffff
    style Auth fill:#0f172a,stroke:#ea580c,color:#ffffff
    style Hire fill:#1e293b,stroke:#f59e0b,color:#ffffff
    style Verify fill:#1e293b,stroke:#fbbf24,color:#ffffff
    style SMTP fill:#b45309,stroke:#fde68a,color:#ffffff
    style DB fill:#0c4a6e,stroke:#38bdf8,color:#ffffff
    style Alembic fill:#334155,stroke:#94a3b8,color:#ffffff
    style Uploads fill:#431407,stroke:#fb923c,color:#ffffff
```

### 🗄️ Database Models (`app.py`)
- **`Customer`**: `id`, `name`, `email` *(unique)*, `password`
- **`Professional`**: `id`, `name`, `email` *(unique)*, `phone`, `age`, `gender`, `languages`, `skills`, `city`, `pincode`, `document_filename`, `status` *(default `Pending`)*, `password` *(generated on approval)*
- **`Service`**: `id`, `name`, `description`, `price`, `time_required`, `image_url`
- **`ServiceRequest`**: `id`, `customer_id`, `service_id`, `date`, `time`, `status` *(`Pending` / `In Progress` / `Completed`)*, `professional_id`, `review`

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## 💻 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Backend Framework** | ![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=flat-square&logo=flask&logoColor=white) | Server-side routing, session authentication, and file upload handling |
| **ORM & Migrations** | ![SQLAlchemy](https://img.shields.io/badge/Flask--SQLAlchemy-3.1-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![Flask-Migrate](https://img.shields.io/badge/Flask--Migrate-4.0-ea580c?style=flat-square&logo=alembic&logoColor=white) | Relational schema modeling and Alembic database migrations |
| **Database** | ![SQLite](https://img.shields.io/badge/SQLite-WAL_Mode-003B57?style=flat-square&logo=sqlite&logoColor=white) | Lightweight relational storage configured with `PRAGMA journal_mode=WAL` |
| **Frontend & Animation** | ![Bootstrap](https://img.shields.io/badge/Bootstrap-5_%20_4-7952B3?style=flat-square&logo=bootstrap&logoColor=white) ![AOS](https://img.shields.io/badge/AOS-2.3-f59e0b?style=flat-square&logo=css3&logoColor=white) | Responsive cards, modals, and scroll-triggered UI animations |
| **Notifications & Security** | ![SMTP](https://img.shields.io/badge/smtplib_TLS_%2B_secrets-ea580c?style=flat-square&logo=gmail&logoColor=white) | Cryptographic password generation (`secrets`) and automated Gmail TLS notifications |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## 🚀 Getting Started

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

### 🔑 Default Admin Credentials

| Role | Email | Password |
|---|---|---|
| **Administrator** | `admin@gmail.com` | `admin123` |

> Customers register via `/signup`; Service Professionals apply via `/hire` and receive login passwords automatically upon approval in `/verify_profiles`.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="routes"></a>
## 🔌 Application Routes & Workflows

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="structure"></a>
## 📂 Project Structure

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
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

## 👤 Author

<div align="center">

Built by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)** · Repository: [NestFix](https://github.com/j-pushkaraj/NestFix)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c2d12,50:ea580c,100:fbbf24&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
