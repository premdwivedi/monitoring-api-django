# Django Threat Monitoring & Alert Management Platform

A comprehensive security threat monitoring API built with Django and Django REST Framework.

## 🚀 Features

- **Authentication**: JWT-based auth with Role-Based Access Control (Admin, Analyst).
- **Core Models**: Security Events, Alerts, Audit Logs.
- **Automation**: Signals to auto-generate alerts from high-severity events.
- **Security**: Rate limiting, security headers, role-based permissions.
- **Documentation**: Swagger/OpenAPI integration.
- **Deployment**: Dockerized setup ready for production.

## 🛠️ Tech Stack

- Python 3.11+
- Django 4.2
- Django REST Framework
- PostgreSQL (Production) / SQLite (Dev)
- Redis (Caching - Optional)

## 🏗️ Project Architecture

The Threat Monitor API follows a modular Django structure, separating concerns into distinct apps and services.

### System Diagram

```mermaid
graph TD
    Client[Client / Frontend] -->|HTTPs requests| API[Django API Layer]
    
    subgraph "Threat Monitor System"
        API --> Auth[Authentication & RBAC]
        API --> Mon[Monitoring Engine]
        API --> Rep[Reporting Module]
        
        Mon -->|Signals| AlertSystem[Alert System]
        AlertSystem -->|Triggers| Notifications[Notification Service]
        
        Mon --> DB[(PostgreSQL DB)]
        Auth --> DB
        Rep --> DB
        
        API --> Cache[(Redis Cache)]
    end
    
    API -.-> Swagger[Swagger Docs]
```

### Core Components

1.  **Authentication (`apps.authentication`)**: Handles User registration, Login, JWT issuance, and Role-Based Access Control (RBAC).
2.  **Monitoring (`apps.monitoring`)**: Captures Security Events (e.g., failed logins, suspicious IPs) and manages the logic for threat detection.
3.  **Core (`apps.core`)**: Contains shared utilities, base models, and global configurations.
4.  **Signals & Automation**: Django signals are used to decouple event creation from alert generation, allowing for asynchronous processing and cleaner code.

## � Project Structure

```text
threat-monitor-api/
├── apps/
│   ├── authentication/   # User management & RBAC
│   ├── monitoring/       # Threat detection logic
│   └── core/             # Shared utilities & base models
├── config/
│   ├── settings/         # Django settings (base, local, prod)
│   ├── urls.py           # Main URL routing
│   └── wsgi.py           # WSGI entry point
├── tests/                # Pytest test suite
├── .dockerignore
├── .gitignore
├── Dockerfile            # Docker build instructions
├── docker-compose.yml    # Docker services config
├── manage.py             # Django management script
└── README.md             # Project documentation
```

## �📦 Setup Instructions

### Prerequisites

- Python 3.11+
- Git

### Local Development

1. **Clone the repository:**
   ```bash
   git clone <repo_url>
   cd threat-monitor-api
   ```

2. **Create virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Variables:**
   Copy `.env.example` to `.env` (created automatically in setup).
   Ensure `DJANGO_SETTINGS_MODULE=config.settings.local`.

5. **Run Migrations:**
   ```bash
   python manage.py migrate
   ```

6. **Create Superuser:**
   ```bash
   python manage.py createsuperuser
   ```

7. **Run Server:**
   ```bash
   python manage.py runserver
   ```

8. **Access API:**
   - API Root: `http://localhost:8000/api/v1/`
   - Swagger Docs: `http://localhost:8000/api/docs/`

## 🧪 Running Tests

```bash
pytest
```

## 🐳 Docker Setup

```bash
docker-compose up --build
```

## 📚 API Documentation

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| POST | `/api/v1/auth/register/` | Register new user | Any |
| POST | `/api/v1/auth/login/` | Login & get JWT | Any |
| GET | `/api/v1/events/` | List security events | Authenticated |
| POST | `/api/v1/events/` | Create security event | Authenticated |
| GET | `/api/v1/alerts/` | List alerts | Authenticated |
| POST | `/api/v1/alerts/{id}/resolve/` | Resolve alert | Analyst/Admin |
| GET | `/api/v1/auditlogs/` | View audit logs | Admin only |

For full documentation, visit the Swagger UI at `/api/docs/`.
