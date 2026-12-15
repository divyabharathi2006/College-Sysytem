<!-- cinematic-vfx-2026:begin -->
<p align="center"><img src="./readme-vfx/cinematic-2026.svg" width="100%" alt="Project-specific animated artwork" /></p>

## Campus console

| Academic workspace | What to explore |
| --- | --- |
| Student records | Registry and role-based access |
| Attendance | Recording and management workflows |
| Analytics | Attendance prediction |

> **Design note:** The dashboard above is illustrative, not actual attendance data.

[Explore the repository files](https://github.com/divyabharathi2006/College-Sysytem/tree/main)

<!-- cinematic-vfx-2026:end -->


<div align="center">

<img src="College.png" width="100%" alt="College Attendance Prediction System"/>

# ⚡ COLLEGE ATTENDANCE PREDICTION SYSTEM

### `ACADEMIC INTELLIGENCE • ATTENDANCE MANAGEMENT • SECURE ACCESS`

<p>
<img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-Framework-black?style=for-the-badge&logo=flask"/>
<img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite"/>
<img src="https://img.shields.io/badge/Security-Argon2id-purple?style=for-the-badge"/>
</p>

<p>
<img src="https://img.shields.io/badge/Architecture-Role--Based-success?style=flat-square"/>
<img src="https://img.shields.io/badge/Migrations-Alembic-orange?style=flat-square"/>
<img src="https://img.shields.io/badge/Testing-pytest-blue?style=flat-square"/>
<img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=flat-square"/>
</p>

**A Flask-based academic management platform for attendance workflows, student registries, administrative controls, and attendance prediction.**

[Overview](#-overview) •
[Features](#-key-capabilities) •
[Architecture](#-system-architecture) •
[Installation](#-installation) •
[Security](#-security-engineering) •
[Testing](#-testing)

</div>

---

## `01` // Overview

The **College Attendance Prediction System** is a web application designed to support institutional attendance management and academic administration.

It combines role-based access, attendance records, student and affiliated-college registries, leave and correction workflows, CSV operations, dashboard analytics, and attendance prediction.

The application uses Flask with SQLite-backed storage. Database schema changes are managed explicitly through Flask-Migrate/Alembic.

> **Engineering Principle:** Existing records should remain intact during normal startup. Schema changes and destructive operations must be explicit, reviewed, and backed up.

## `02` // Key Capabilities

<table>
<tr>
<td width="50%" valign="top">

### ◈ Identity & Access

- Role-based Admin, Faculty, and Student access.
- Super Admin account and session controls.
- Enabled/disabled account states.
- Persistent, revocable server-side sessions.
- Argon2id password hashing.
- Legacy Werkzeug hash migration.
- Expiring, single-use password-reset tokens.

</td>
<td width="50%" valign="top">

### ◈ Attendance Operations

- Session-linked attendance records.
- Legacy daily attendance compatibility.
- Attendance CSV import and export.
- Staged imports with validation.
- Student leave requests.
- Department-scoped correction review.
- Configurable faculty correction window.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ◈ Academic Administration

- User, student, and faculty management.
- Subject and assignment management.
- Separate student registries.
- Affiliated-college registry.
- College-scoped staff roles.
- Generated DBU registration numbers.
- Verified student email activation.

</td>
<td width="50%" valign="top">

### ◈ Monitoring & Administration

- Dashboard analytics and predictions.
- Append-only security events.
- Administrator Security Center.
- Maintenance and read-only controls.
- Attendance, import, and export controls.
- Last-login tracking.
- Account and session revocation.

</td>
</tr>
</table>

## `03` // Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+, Flask |
| Database | SQLite |
| ORM | SQLAlchemy 2 |
| Migrations | Flask-Migrate / Alembic |
| Authentication | Flask-Login |
| Password Hashing | Argon2id |
| Rate Limiting | Flask-Limiter |
| Testing | pytest |
| Configuration | Environment variables / `.env` |
| Data Exchange | CSV |
| Email | SMTP |

## `04` // System Architecture

<div align="center">

<img src="Diagram.png" width="95%" alt="System Architecture Diagram"/>

**SYSTEM ARCHITECTURE DIAGRAM**

</div>

### Request Lifecycle

```text
       ┌─────────────────────────┐
       │      WEB BROWSER        │
       └────────────┬────────────┘
                    │
                    ▼
       ┌─────────────────────────┐
       │       FLASK APP         │
       │   Routes & Validation   │
       └────────────┬────────────┘
                    │
                    ▼
       ┌─────────────────────────┐
       │ AUTHENTICATION & RBAC   │
       │ CSRF / SESSION CHECKS   │
       └────────────┬────────────┘
                    │
                    ▼
       ┌─────────────────────────┐
       │   APPLICATION LOGIC     │
       │ Attendance / Registry   │
       │ Admin / Prediction      │
       └────────────┬────────────┘
                    │
                    ▼
       ┌─────────────────────────┐
       │ SQLALCHEMY + SQLITE     │
       │ CORE & REGISTRY STORES  │
       └─────────────────────────┘
```

## `05` // Installation

### Requirements

- Python 3.11+
- Git
- Windows PowerShell or compatible terminal
- Dependencies in `requirements.txt`

### 1. Clone Repository

```powershell
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### 2. Create Virtual Environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create or edit your ignored local `.env` file.

```env
SECRET_KEY=<LONG_RANDOM_SECRET>
BOOTSTRAP_ADMIN_USERNAME=<PRIVATE_ADMIN_USERNAME>
BOOTSTRAP_ADMIN_PASSWORD=<STRONG_PRIVATE_PASSWORD>
```

Never commit `.env`, credentials, database files, or private student data.

### 5. Apply Database Migrations

For an existing installation, take and verify a database backup first.

```powershell
flask --app app db upgrade
```

For a new installation, this initializes the current core schema.

**Do not use `db.create_all()` as a production schema-management operation.**

### 6. Initialize Registry Databases

```powershell
flask --app app init-registry-databases
```

Default registry files:

```text
database/
├── attendance.db
├── university_students.db
├── affiliated_students.db
└── affiliated_colleges.db
```

This is an explicit additive operation. It does not drop registry tables or attendance data.

### 7. Create First Administrator

```powershell
flask --app app bootstrap-admin
```

The command reads the bootstrap administrator credentials from the process environment or ignored local `.env`.

### 8. Start Application

```powershell
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000
```

## `06` // Database Safety & Operations

### Explicit Database Reset

Reset is destructive and is never performed during application startup.

```powershell
$db = (Join-Path (Get-Location) 'database\attendance.db')
flask --app app reset-database --confirm-path $db
```

The command:

- Requires the exact configured database path.
- Is restricted to file-backed SQLite.
- Creates a timestamped backup.
- Resets only the attendance database.
- Leaves all three registry databases untouched.

After reset:

```powershell
flask --app app db upgrade
```

Keep the backup until the installation is verified.

## `07` // Student & Affiliated-College Registries

The system maintains separate registries for university students, affiliated students, and affiliated colleges.

### Access Control

| Role | Permissions |
|---|---|
| Super Admin | Creates, disables, and assigns college staff accounts |
| College Admin | Registers and edits assigned college student details |
| Registrar | Registers students |
| Attendance Officer | Read-only attendance summary |

### Registration Numbers

- University registrations use the `DBU300` prefix.
- Affiliated colleges receive independent prefixes beginning at `DBU301`.
- Roll numbers are stored separately.
- Registration numbers, emails, and normalized phone numbers cannot be reused.

### Student Account Activation

New student accounts remain disabled until email verification is completed.

Configure `SMTP_HOST` and `SMTP_FROM` before creating registrations.

The registry stores identification type and manual administrator verification status. It does not store identity-document images or ID numbers.

## `08` // Student Roster Import

Roster import is an explicit operator action and never runs automatically during startup.

### Dry Run

```powershell
flask --app app import-students
```

Default CSV:

```text
tamil_nadu_student_database_6000.csv
```

Dry-run validates the CSV without writing student or account records.

### Commit Import

After reviewing a successful dry-run:

```powershell
flask --app app import-students --commit
```

Validation or identifier conflicts prevent the entire import.

Imported inactive accounts remain disabled. DOB is not stored or rendered; first-login verification uses a purpose-separated keyed HMAC verifier.

> Never commit source student CSV files or import unapproved student data.

## `09` // Attendance CSV Workflow

### Supported CSV Format

```csv
register_number,subject_code,date,status
22CS001,CS201,2026-10-01,PRESENT
22CS002,CS201,2026-10-01,ABSENT
```

Supported attendance statuses:

- `PRESENT`
- `ABSENT`
- `LATE`
- `EXCUSED`
- Legacy `OD` and `LEAVE`

### Staged Import Process

```text
CSV UPLOAD
    │
    ▼
VALIDATE FILE & ROWS
    │
    ▼
CREATE IMPORT PREVIEW
    │
    ▼
REVIEW ERRORS & ACCEPTED ROWS
    │
    ▼
EXPLICIT CONFIRMATION
    │
    ▼
RECHECK CONFLICTS
    │
    ▼
TRANSACTION COMMIT
```

Import protections:

- UTF-8 CSV input.
- Default maximum file size: 2 MiB.
- Default maximum rows: 2,000.
- Owner-bound import preview.
- Default preview expiry: 15 minutes.
- Validation before attendance writes.
- Explicit confirmation before commit.
- Transaction rollback if commit fails.

API commits require:

```text
COMMIT ATTENDANCE IMPORT <stage_id>
```

### Attendance Correction

Faculty can edit attendance within the configured correction window.

```env
ATTENDANCE_CORRECTION_WINDOW_HOURS=24
```

After that window, edits create a pending correction request requiring approval by a different authorized reviewer.

## `10` // Attendance Prediction Methodology

The application calculates attendance from stored records and applies deterministic formulas for:

- Safe absences.
- Required classes.
- Future attendance predictions.

The optional machine-learning module is used only when sufficient historical data exists.

Otherwise, the deterministic prediction engine is used.

Predictions are estimates, not guarantees.

## `11` // Security Engineering

| Security Control | Implementation |
|---|---|
| Password Storage | Argon2id |
| Legacy Password Migration | Werkzeug hash upgrade |
| Session Validation | Persistent server-side sessions |
| Session Protection | Flask-Login |
| CSRF | Enabled in normal application mode |
| Rate Limiting | Flask-Limiter |
| Password Reset | Single-use HMAC token digests |
| Security Events | Append-only ORM layer and SQLite triggers |
| Account Administration | Account disable and session revocation |
| HTTP Security | Security headers and configurable secure cookies |
| Import Safety | Owner-bound staged import and explicit commit |

### Important Configuration

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Flask application secret |
| `SECURITY_HMAC_KEY` | HMAC secret |
| `SESSION_COOKIE_SECURE` | Secure cookie behavior |
| `SESSION_LIFETIME_HOURS` | Session lifetime, default 8 hours |
| `SESSION_IDLE_TIMEOUT_MINUTES` | Inactivity timeout, default 30 minutes |
| `RATELIMIT_STORAGE_URI` | Rate-limit storage |
| `TRUSTED_PROXY_HOPS` | Trusted reverse-proxy count |
| `SMTP_HOST` | SMTP server |
| `SMTP_FROM` | Sender address |
| `PUBLIC_BASE_URL` | Public application URL |
| `PASSWORD_RESET_LIFETIME_MINUTES` | Reset token expiry, default 30 minutes |

### Security Notes

- Use unique, randomly generated secrets.
- Keep database backups private.
- Set `SESSION_COOKIE_SECURE=true` when served over HTTPS.
- Cookies use HttpOnly and SameSite=Lax.
- Trusted proxy headers are ignored by default.
- HSTS is emitted only when Flask considers the request secure.
- Use a shared Redis-compatible rate-limit backend for multi-worker deployments.
- SMTP must be configured for password-reset email delivery.
- The current CSP permits `unsafe-inline` for scripts and styles.
- Security events store HMAC IP identifiers and bounded user-agent strings.

### Known Security Limitations

The application does not currently claim to implement:

- Multi-factor authentication (MFA).
- Configurable account lockout beyond request throttling.
- CSP nonces.
- Government identity verification.
- Compliance certification or security scoring.

## `12` // Security Center

Super Admins can access:

```text
/admin/security
```

The Security Center provides live configuration checks and recent audit events.

Operational controls include:

- Maintenance mode.
- Read-only mode.
- Attendance modification controls.
- Import controls.
- Export controls.
- Session revocation.

Sensitive actions require exact confirmation phrases.

The last enabled Super Admin cannot be disabled, demoted, or deleted.

## `13` // Testing

Run the test suite:

```powershell
pytest
```

Tests intentionally use a testing configuration in which CSRF protection is disabled. Normal application mode keeps CSRF protection enabled.

## `14` // Homepage Gallery & Attribution

The homepage gallery loads three illustrative stock photos from `images.pexels.com`. Image binaries are not stored in this repository.

The photos do not depict Divyabharathi University, its campus, or its events. The people shown do not endorse the university.

- **Campus students:** [RDNE Stock project](https://www.pexels.com/@rdne/) · [Photo source](https://www.pexels.com/photo/college-students-in-a-university-campus-7683694/)
- **Library collaboration:** [Yan Krukau](https://www.pexels.com/@yankrukov/) · [Photo source](https://www.pexels.com/photo/students-studying-inside-the-library-8199659/)
- **Graduation celebration:** [clmcdk fejcn](https://www.pexels.com/@clmcdk-fejcn-2057437867/) · [Photo source](https://www.pexels.com/photo/graduates-celebrating-with-caps-in-the-air-29229903/)

See the [Pexels License](https://www.pexels.com/license/) for usage terms.

## `15` // Repository Structure

```text
project-root/
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
│
├── database/
│   ├── attendance.db
│   ├── university_students.db
│   ├── affiliated_students.db
│   └── affiliated_colleges.db
│
├── migrations/
├── templates/
├── static/
│
├── College.png
├── Diagram.png
└── README.md
```

This is a simplified documentation overview. Actual folders may contain additional modules and templates.

## `16` // Engineering Principles

- Production startup does not create, drop, or reset tables.
- Schema changes use explicit Alembic migrations.
- Existing databases should be backed up before migration.
- Registry initialization is an explicit additive operation.
- Student roster import defaults to dry-run.
- Attendance CSV imports require review and explicit commit.
- Destructive reset requires explicit confirmation.
- Student data and database files remain private.

## `17` // Project Scope

This project is an institutional attendance management and prediction application.

It is not presented as a certified enterprise student information system, a compliance-certified product, or a guarantee of prediction accuracy.

Deployment suitability depends on institutional infrastructure, data protection requirements, backup procedures, operational controls, and security review.

---

<div align="center">

# ⚡ SYSTEM STATUS // DOCUMENTATION

### ENGINEERED FOR STRUCTURED ACADEMIC WORKFLOWS.

**SECURE ACCESS • DATA INTEGRITY • ATTENDANCE INTELLIGENCE**

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:111827,100:1d4ed8&height=3&section=footer" width="100%"/>

<sub>College Attendance Prediction System · Flask · Python · SQLite</sub>

</div>
