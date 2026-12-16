# Electricity Usage Tracker(Project 106)

This web application helps households keep dated electricity meter readings in one place, review monthly consumption, and estimate costs. It addresses the difficulty of tracking usage by comparing readings manually.

## Implementation

The **Next.js and React client** (`client/`) provides the pages and forms. The **Django REST API** (`server/`) verifies requests, enforces household data access, validates readings, and calculates usage and estimates. **Supabase** (`supabase/`) provides PostgreSQL storage and account authentication.

Users can manage meters and dated readings. The system checks that readings do not decrease over time and calculates usage from the difference between successive readings (the previous reading and the current added one). It displays monthly usage and estimates bills using tariff bands. Each household can access only its own data. Tariffs are sample values; the app does not connect to physical meters, process payments, or produce official bills.

## Run locally

Requires Python 3.11+, Node.js 18+, and a Supabase project. Set up `server/.env` and `client/.env.local` from their example files.

For a new database, run `supabase/schema.sql` in Supabase. **It drops and recreates the project tables; do not rerun it if you need to keep existing data.**

In separate terminals:

```powershell
cd server
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py runserver
```

```powershell
cd client
npm install
npm run dev
```

Open <http://localhost:3000>. The server has 25 automated tests for login and data access, meter and reading rules, monthly usage, and bill estimates. Run them with `python manage.py test` from the `server` folder.
