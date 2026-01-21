git # Quick Start Guide

Get the Patient Management System running in 5 minutes.

## Prerequisites

- Python 3.11+
- PostgreSQL 14+

## Setup Steps

### 1. Create Database

```bash
psql -U postgres
CREATE DATABASE patient_management_db;
\q
```

### 2. Configure Environment

```bash
cd backend
cp .env.example .env
```

Edit `.env` and set your PostgreSQL password:
```env
DATABASE_PASSWORD=your-postgres-password
```

### 3. Install & Run

```bash
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Start server
python manage.py runserver
```

### 4. Access Application

Open browser: **http://localhost:8000/**

## Optional: Create Admin User

```bash
python manage.py createsuperuser
```

Access admin: **http://localhost:8000/admin/**

## Troubleshooting

**Database connection error?**
- Check PostgreSQL is running
- Verify credentials in `.env`

**Port already in use?**
```bash
python manage.py runserver 8001
```

## Next Steps

1. Register a patient
2. Add vitals (BMI calculated automatically)
3. Complete assessment form (routed by BMI)
4. View patient listing

---

See `README.md` for complete documentation.
