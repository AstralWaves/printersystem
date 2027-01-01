# 🖨️ PrintOS — Smart Printer Management System

**A Full-Stack Printer Management & Operating System Project**

PrintOS is a comprehensive printer management system built on Linux, combining CUPS printing infrastructure, Bash automation, a Python FastAPI backend, and a modern React dashboard.

It provides centralized printer management, print job monitoring, user access control, quota management, CPU scheduling simulation, analytics, and system monitoring through both a command-line interface and a web-based dashboard.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [System Requirements](#-system-requirements)
- [Installation](#-installation)
- [Backend Setup](#-backend-setup)
- [Frontend Setup](#-frontend-setup)
- [Database Configuration](#-database-configuration)
- [Running the Application](#-running-the-application)
- [Admin Account Setup](#-admin-account-setup)
- [API Documentation](#-api-documentation)
- [CPU Scheduling Algorithms](#-cpu-scheduling-algorithms)
- [Testing](#-testing)
- [Security](#-security)
- [Troubleshooting](#-troubleshooting)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

# 📖 Overview

PrintOS is designed to simplify printer infrastructure management in Linux-based environments.

Traditional printer management often requires administrators to interact with multiple command-line utilities and configuration files.

PrintOS brings these operations together into a unified management platform.

The system consists of three major layers:

1. **Core Printing Engine:** Linux CUPS and Bash-based printer management toolkit.
2. **Backend API:** Python FastAPI application that connects the printing engine with the web interface.
3. **Frontend Dashboard:** React-based web application for monitoring and managing printing operations.

The web application acts as an interface to the existing CUPS and Bash toolkit rather than replacing its underlying functionality.

---

# ✨ Key Features

## 1. Smart Print Queue Management

- Monitor active print queues.
- View pending and processing jobs.
- Hold and release print jobs.
- Cancel print jobs.
- Change job priorities.
- Move jobs between printers (administrator only).
- Submit print documents.
- Manage multiple printer destinations.

## 2. File Management & Print History

- Track submitted print jobs.
- Maintain job history.
- Monitor job status.
- View completed and failed jobs.
- Track print activity.

## 3. User Access Control

- Administrator, Staff, and Guest roles.
- Role-based access control.
- User provisioning.
- User activation and blocking.
- Secure web authentication.
- Session management.
- Password hashing.

## 4. Print Quota Management

- Monitor user printing quotas.
- Track printing activities.
- Restrict printing based on assigned permissions.
- Reset user quotas (administrator only).

## 5. CPU Scheduling Simulator

Supports multiple CPU scheduling algorithms:

| Algorithm | Description |
|---|---|
| FCFS | First Come, First Served |
| SJF | Shortest Job First |
| SRTF | Shortest Remaining Time First |
| Priority | Non-preemptive Priority Scheduling |
| Round Robin | Time-sharing scheduling |

Scheduling metrics include:

- Average Waiting Time
- Average Turnaround Time
- Average Response Time
- Context Switches

## 6. System & Process Monitoring

- Monitor system metrics.
- View running processes.
- Administrator-only process monitoring.
- Controlled process actions.
- Monitor printer availability.

## 7. Web Dashboard & Analytics

- Centralized dashboard.
- Printer status monitoring.
- Print job statistics.
- Printing activity analytics.
- Printer-wise job statistics.
- Job status distribution.
- Historical printing data visualization.

## 8. Printer Protocol Support

The underlying CUPS infrastructure supports:

- IPP (Internet Printing Protocol)
- LPD (Line Printer Daemon)
- SMB printing (optional Samba setup)
- AppSocket / JetDirect (optional)
- mDNS printer discovery

---

# 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | UI development |
| TypeScript | Type safety |
| Vite 6 | Development server and build tool |
| React Router | Client-side routing |
| Recharts | Data visualization |
| Lucide React | Icons |
| CSS | Interface styling |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API framework |
| Uvicorn | ASGI server |
| SQLAlchemy | ORM |
| Alembic | Database migrations |
| Pydantic | Data validation |
| Python-dotenv | Environment configuration |

### System & Infrastructure

| Technology | Purpose |
|---|---|
| Ubuntu / Debian | Operating system |
| CUPS | Printing infrastructure |
| Bash | System automation |
| SQLite | Development database |
| PostgreSQL | Production database option |
| Linux systemd | Background service management |
| ShellCheck | Shell script analysis |

---

# 🏗️ System Architecture

```text
                 ┌──────────────────────────┐
                 │       Web Browser        │
                 │                          │
                 │    React + TypeScript     │
                 │       Vite Frontend      │
                 └────────────┬─────────────┘
                              │
                              │ HTTP / REST API
                              │
                 ┌────────────▼─────────────┐
                 │       FastAPI Backend    │
                 │                          │
                 │ Authentication           │
                 │ Job Management           │
                 │ User Management          │
                 │ Scheduling               │
                 │ Analytics                │
                 └────────────┬─────────────┘
                              │
                              │ Secure API Bridge
                              │
                 ┌────────────▼─────────────┐
                 │       Bash Toolkit       │
                 │                          │
                 │ Queue Manager            │
                 │ File History             │
                 │ Process Manager          │
                 │ CPU Scheduler            │
                 │ Access & Quota           │
                 └────────────┬─────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │       Linux System       │
                 │                          │
                 │          CUPS            │
                 │       Print Queues       │
                 │        Printers          │
                 │     System Processes     │
                 └──────────────────────────┘

                 ┌──────────────────────────┐
                 │       Database           │
                 │                          │
                 │ SQLite / PostgreSQL      │
                 │ Web Users                │
                 │ Sessions                 │
                 │ Audit Events             │
                 │ Scheduling History       │
                 └──────────────────────────┘
```

---

# 📂 Project Structure

```text
printer_system/
│
├── backend/
│   ├── api/
│   │   ├── auth.py
│   │   ├── bridge.py
│   │   ├── cli.py
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── security.py
│   │   └── system_metrics.py
│   │
│   ├── migrations/
│   ├── tests/
│   ├── requirements.txt
│   └── requirements-dev.txt
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── api.ts
│   │   ├── main.tsx
│   │   └── styles.css
│   │
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── modules/
│   ├── 01_queue_manager.sh
│   ├── 02_file_history.sh
│   ├── 03_process_manager.sh
│   ├── 04_scheduler_sim.sh
│   ├── 05_access_quota.sh
│   ├── api_bridge.sh
│   └── dashboard.sh
│
├── lib/
│   ├── common.sh
│   └── quota.sh
│
├── config/
│   ├── printers.conf
│   └── settings.conf
│
├── setup/
│   ├── setup_server.sh
│   ├── setup_client.sh
│   └── protocol_test.sh
│
├── deploy/
│   ├── printos-api.service
│   └── printos-api.sudoers
│
├── data/
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── REPORT.md
│   ├── SETUP_GUIDE.md
│   ├── WEB_SETUP.md
│   └── web-integration-analysis.md
│
├── tests/
│   ├── demo.sh
│   └── ...
│
├── printer.sh
├── .env.example
├── .gitignore
└── README.md
```

---

# 💻 System Requirements

Recommended environment:

| Component | Requirement |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Alternative OS | Ubuntu 22.04 / Debian 12 |
| Python | 3.10+ |
| Node.js | 20+ |
| npm | Compatible with installed Node.js |
| RAM | 4 GB minimum |
| Storage | 2 GB recommended |
| Printing Service | CUPS |
| Browser | Chrome / Firefox |

**Important:** The complete printing functionality requires a Linux system with CUPS installed. Windows is not supported for end-to-end printer and system integration.

---

# 🚀 Installation

## Step 1: Clone the Repository

```bash
git clone https://github.com/AstralWaves/printersystem.git
```

Navigate to the project:

```bash
cd printersystem/printer/printer_system
```

Make the shell scripts executable:

```bash
chmod +x printer.sh
chmod +x modules/*.sh
chmod +x setup/*.sh
chmod +x tests/*.sh
```

## Step 2: Install System Dependencies

Update packages:

```bash
sudo apt update
```

Install the required packages:

```bash
sudo apt install -y \
    python3 \
    python3-pip \
    python3-venv \
    nodejs \
    npm \
    cups \
    cups-client \
    cups-bsd \
    cups-ipp-utils \
    git \
    shellcheck
```

Check installed versions:

```bash
python3 --version
node --version
npm --version
```

---

# ⚙️ Backend Setup

The backend is developed using Python and FastAPI.

## Step 1: Navigate to Backend

```bash
cd backend
```

## Step 2: Create Virtual Environment

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

## Step 3: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

## Step 4: Configure Environment

For local development, configure the environment variables according to your Linux installation.

The example configuration is available at:

```text
.env.example
```

Production deployments should use a protected environment file outside the repository.

Important configuration variables:

| Variable | Description |
|---|---|
| PRINTOS_ROOT | Main toolkit installation directory |
| PRINTOS_DATA_DIR | Data and upload directory |
| DATABASE_URL | Database connection URL |
| CORS_ORIGINS | Allowed frontend origins |
| SESSION_COOKIE_SECURE | Secure cookie setting |
| SESSION_MAX_AGE_SECONDS | Session lifetime |
| MAX_UPLOAD_BYTES | Maximum document upload size |
| PRINTOS_SUDO_PATH | Sudo executable path |
| PRINTOS_BRIDGE_PATH | API bridge script path |

Do not commit actual passwords, tokens, or production credentials.

## Step 5: Initialize Database

Run database migrations:

```bash
alembic upgrade head
```

## Step 6: Start Backend Server

```bash
uvicorn api.main:app --host 127.0.0.1 --port 8000 --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

Health check:

```text
http://127.0.0.1:8000/api/health
```

---

# 🎨 Frontend Setup

The frontend is built using React, TypeScript, and Vite.

**Open a new terminal window.**

## Step 1: Navigate to Frontend

From the project root:

```bash
cd frontend
```

## Step 2: Install Node Dependencies

```bash
npm ci
```

## Step 3: Start Development Server

```bash
npm run dev
```

The frontend will be available at:

```text
http://127.0.0.1:5173
```

Open the URL in your browser.

## Step 4: Build Frontend for Production

```bash
npm run build
```

The production build will be generated inside:

```text
frontend/dist/
```

## Step 5: Preview Production Build

```bash
npm run preview
```

---

# 🗄️ Database Configuration

PrintOS supports SQLite for development and PostgreSQL for production.

### SQLite

SQLite is the default development and single-host database option.

Example:

```env
DATABASE_URL=sqlite:///./printos.sqlite3
```

### PostgreSQL

For production environments, PostgreSQL is recommended.

Example:

```env
DATABASE_URL=postgresql+psycopg://username:password@localhost:5432/printos
```

Install PostgreSQL and configure database credentials before using this option.

Run migrations:

```bash
alembic upgrade head
```

**Note:** The web application database stores web credentials, sessions, audit events, and scheduling history. Existing toolkit databases such as `job_history.db`, `quota.db`, and `roles.db` remain authoritative for their respective CLI workflows.

---

# ▶️ Running the Application

To run the complete web application locally, use two separate terminals.

### Terminal 1 — Start Backend

```bash
cd printer_system/backend

source .venv/bin/activate

alembic upgrade head

uvicorn api.main:app --host 127.0.0.1 --port 8000 --reload
```

### Terminal 2 — Start Frontend

```bash
cd printer_system/frontend

npm run dev
```

### Access the Application

| Service | URL |
|---|---|
| Frontend Dashboard | http://127.0.0.1:5173 |
| Backend API | http://127.0.0.1:8000 |
| API Health | http://127.0.0.1:8000/api/health |
| Swagger API Docs | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |

The Vite development server proxies `/api` requests to the local backend.

**Important:** Starting the frontend and backend alone does not configure a working print server. Live printer operations require CUPS, the Bash toolkit, the API bridge, and the required Linux permissions.

---

# 👨‍💼 Admin Account Setup

Web accounts are associated with existing Linux user accounts.

The system does not provide public registration or automatic Linux account creation.

For a production installation, first complete the server setup and database migration.

Create a Linux account if required:

```bash
sudo useradd -m printadmin
```

Then provision the first administrator:

```bash
cd /opt/printer_system/backend

sudo -H /opt/printos-api-venv/bin/python \
    -m api.cli create-user printadmin admin
```

The command prompts for a password.

The Linux account must exist, and the user must have an appropriate printing role.

Further users can be provisioned through the administrator interface after the initial administrator is created.

---

# 🔌 API Documentation

PrintOS provides REST API endpoints through FastAPI.

Main API groups include:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/health` | GET | API health check |
| `/api/auth/login` | POST | User authentication |
| `/api/auth/me` | GET | Current user information |
| `/api/auth/logout` | POST | Logout |
| `/api/dashboard` | GET | Dashboard statistics |
| `/api/printers` | GET | Printer information |
| `/api/jobs` | GET | Print jobs |
| `/api/jobs` | POST | Submit print job |
| `/api/history` | GET | Print history |
| `/api/quotas` | GET | User quotas |
| `/api/users` | GET | User management |
| `/api/scheduling/algorithms` | GET | Available algorithms |
| `/api/scheduling/run` | POST | Execute scheduling |
| `/api/scheduling/compare` | POST | Compare algorithms |
| `/api/analytics` | GET | Printing analytics |
| `/api/processes` | GET | Process monitoring |
| `/api/system/health` | GET | System health |

For the complete interactive API reference, start the backend and visit:

```text
http://127.0.0.1:8000/docs
```

---

# 🧮 CPU Scheduling Algorithms

PrintOS integrates CPU scheduling simulations into the management platform.

Supported algorithms:

1. First Come, First Served (FCFS)
2. Shortest Job First (SJF)
3. Shortest Remaining Time First (SRTF)
4. Non-preemptive Priority Scheduling
5. Round Robin (RR)

Performance evaluation includes:

- Waiting Time
- Turnaround Time
- Response Time
- Context Switches

The system can compare scheduling algorithms using the same process input.

---

# 🧪 Testing

## Backend Tests

Navigate to backend:

```bash
cd backend
```

Install development dependencies:

```bash
pip install -r requirements-dev.txt
```

Run tests:

```bash
python -m pytest
```

## Shell Script Validation

Install ShellCheck:

```bash
sudo apt install shellcheck
```

Run:

```bash
cd ..
shellcheck -x printer.sh lib/*.sh modules/*.sh setup/*.sh tests/*.sh backend/slowfile
```

## Complete Demo Test

```bash
sudo ./tests/demo.sh
```

Run with pauses between sections:

```bash
sudo ./tests/demo.sh -p
```

Run a specific test section:

```bash
sudo ./tests/demo.sh -s 5
```

**Note:** Backend tests use an isolated SQLite database and mocked bridge results. Live CUPS integration requires testing on an actual Ubuntu/Debian print server.

---

# 🔐 Security

PrintOS includes several security mechanisms:

- Password hashing using scrypt.
- Session-based authentication.
- CSRF token protection.
- HTTP-only session cookies.
- Role-based authorization.
- Login attempt restrictions.
- Temporary account lockout.
- Restricted API bridge execution.
- File upload size limits.
- Job ownership validation.
- Administrator-only system operations.

### Production Security Recommendations

- Use HTTPS.
- Keep environment files outside version control.
- Never expose unrestricted sudo permissions.
- Restrict API access to authorized users.
- Configure CORS for trusted frontend origins only.
- Use a protected PostgreSQL database where appropriate.
- Review systemd service permissions before deployment.

---

# 🐛 Troubleshooting

| Problem | Possible Solution |
|---|---|
| CUPS is not running | `sudo systemctl restart cups` |
| Backend dependencies missing | `pip install -r requirements.txt` |
| Frontend dependencies missing | `npm ci` |
| Port 8000 already in use | Use another backend port and update Vite proxy configuration |
| Port 5173 already in use | Stop the other Vite process |
| Database migration error | Check `DATABASE_URL` and run `alembic upgrade head` |
| Printer unavailable | Check `lpstat -p` and CUPS status |
| API permission denied | Verify Linux user roles and API bridge permissions |
| Login unsuccessful | Verify that the web account and Linux account are correctly provisioned |
| Frontend API connection failed | Verify that the backend is running and Vite proxy is configured correctly |

For more detailed instructions, see:

- `docs/SETUP_GUIDE.md`
- `docs/WEB_SETUP.md`
- `docs/ARCHITECTURE.md`

---

# 🚧 Future Improvements

Potential future development directions:

- Advanced printer analytics.
- Real-time dashboard updates.
- Extended printer diagnostics.
- Enhanced notification system.
- Additional printer protocol integrations.
- Advanced reporting and export functionality.
- Expanded deployment automation.
- Improved monitoring and observability.

---

# 👨‍💻 Author

**AstralWaves**

GitHub: https://github.com/AstralWaves

Repository: https://github.com/AstralWaves/printersystem

---

# 📄 License

See the repository's LICENSE file for licensing information.
