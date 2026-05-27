# EcoSentinel - Human-Wildlife Conflict Management System

EcoSentinel is a Flask-based web application for human-wildlife conflict reporting, officer/admin workflows, maps, and BI dashboards.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python Flask |
| Database | SQLite for local fallback, PostgreSQL for deployment |
| ORM | SQLAlchemy, Flask-SQLAlchemy |
| BI Module | Pandas, Matplotlib, Seaborn |
| Map | Leaflet.js |
| Auth | Local login and Google OAuth for community users |

## Features

- Admin and officer login.
- Community signup/login with Google OAuth support.
- Incident reporting and verification workflow.
- Admin user management.
- Community report review workflow.
- Interactive map with incident markers.
- BI charts for risk, species, districts, conflict type, seasonality, and damage comparison.
- PostgreSQL-ready deployment using `DATABASE_URL`.

## Project Structure

```text
ecosentinel/
|-- app.py
|-- database.py
|-- requirements.txt
|-- Procfile
|-- .env.example
|-- data/
|   |-- tamil_nadu_full_districts_100.csv
|   |-- users.json
|-- static/
|-- templates/
|-- images/
|-- charts/
```

## Local Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd ecosentinel
```

### 2. Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create local environment file

Copy `.env.example` to `.env` and update the values.

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS/Linux:

```bash
cp .env.example .env
```

Example `.env`:

```env
ECOSENTINEL_SECRET_KEY=change-this-local-secret
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/ecosentinel
ECOSENTINEL_ADMIN_PASSWORD=admin123
ECOSENTINEL_OFFICER_PASSWORD=officer123
GOOGLE_CLIENT_ID=your-google-oauth-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret
```

Do not commit `.env`. It contains secrets and is ignored by Git.

### 5. Database setup

For quick local testing, remove or comment out `DATABASE_URL` in `.env`. The app will use local SQLite automatically.

For PostgreSQL:

1. Install PostgreSQL.
2. Create a database named `ecosentinel`.
3. Set `DATABASE_URL` in `.env`:

```env
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/ecosentinel
```

If your PostgreSQL password contains special characters, URL-encode them. For example, `@` becomes `%40`.

### 6. Run the app

```bash
python app.py
```

Open:

```text
http://localhost:5050
```

On first run, the app creates tables and seeds data from:

- `data/users.json`
- `data/tamil_nadu_full_districts_100.csv`

## Demo Logins

| Role | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Officer | `officer` | `officer123` |

These passwords can be overridden with:

```env
ECOSENTINEL_ADMIN_PASSWORD=your-admin-password
ECOSENTINEL_OFFICER_PASSWORD=your-officer-password
```

## Google OAuth Setup

Create a Google OAuth Client ID in Google Cloud Console.

For local development, add:

```text
Authorized JavaScript origins:
http://localhost:5050

Authorized redirect URIs:
http://localhost:5050/community-google/callback
```

For deployed production, add your deployed domain:

```text
Authorized JavaScript origins:
https://your-deployed-domain

Authorized redirect URIs:
https://your-deployed-domain/community-google/callback
```

Then set these environment variables:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

Community Google login page:

```text
/community-login
```

## Deployment

This project is ready for Procfile-based Python hosting such as Render, Railway, or Heroku-compatible platforms.

The `Procfile` contains:

```text
web: gunicorn app:app
```

Typical deployment settings:

```text
Build command:
pip install -r requirements.txt

Start command:
gunicorn app:app
```

Set these environment variables in the hosting dashboard:

```env
ECOSENTINEL_SECRET_KEY=your-production-secret
DATABASE_URL=your-production-postgresql-url
ECOSENTINEL_ADMIN_PASSWORD=your-admin-password
ECOSENTINEL_OFFICER_PASSWORD=your-officer-password
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

After deployment, update Google Cloud OAuth with the deployed callback URL:

```text
https://your-deployed-domain/community-google/callback
```

## Main Routes

| Route | Feature |
| --- | --- |
| `/` | Home and KPI summary |
| `/login` | Admin/officer login |
| `/community-login` | Community login with Google OAuth |
| `/community-signup` | Community account signup |
| `/community-report` | Community report form |
| `/admin-dashboard` | Admin dashboard |
| `/officer-dashboard` | Officer dashboard |
| `/incidents` | Officer incident reporting |
| `/admin/incidents` | Admin incident verification |
| `/admin/users` | Admin user management |
| `/bi` | BI analytics |
| `/map` | Incident map |

## API Endpoints

| Endpoint | Description |
| --- | --- |
| `GET /api/summary` | KPI totals and verification counts |
| `GET /api/incidents` | Paginated incidents with filters/search |
| `POST /api/incidents/add` | Add a new incident |
| `POST /api/incidents/<id>/verify` | Update verification status |
| `GET /api/community_reports` | List community reports |
| `POST /api/community_reports/add` | Add community report |
| `POST /api/community_reports/<id>/status` | Update community report status |
| `GET /api/users` | List users |
| `POST /api/users/add` | Create user |
| `POST /api/users/<username>/toggle` | Enable/disable user |
| `GET /api/filters` | Filter options |
| `GET /api/map_data` | Map marker data |
| `GET /api/patrol_plan` | Patrol planning data |
| `GET /api/charts/species_donut` | Species chart |
| `GET /api/charts/conflict_bar` | Conflict type chart |
| `GET /api/charts/season_risk` | Seasonal risk chart |
| `GET /api/charts/risk_histogram` | Risk histogram |
| `GET /api/charts/monthly_trend` | Monthly trend chart |
| `GET /api/charts/top_districts` | Hotspot district chart |
| `GET /api/charts/response_pie` | Response action chart |
| `GET /api/charts/species_conflict_heatmap` | Species/conflict heatmap |
| `GET /api/charts/damage_comparison` | Damage comparison chart |

## Notes Before Pushing to GitHub

- Commit `.env.example`, but never commit `.env`.
- Do not commit local database files such as `*.db` or `*.sqlite`.
- Do not commit `.venv/`, `__pycache__/`, IDE folders, or generated logs.
- Add production secrets only in the deployment platform environment variable settings.

## Authors

EcoSentinel - Academic Project, India-wide forest department use case.
