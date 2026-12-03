# PharmaOptima — Pharmaceutical Tracking & Analytics

PharmaOptima is a student project that combines a React dashboard with a Flask API and SQLite storage. It is intended as a local demonstration of medicine inventory, patient-record workflows, and pharmaceutical dataset analytics.

## Project capabilities

- Account registration and sign-in through the Flask API.
- Medicine inventory records associated with the signed-in account.
- Patient records associated with the account that created them.
- Medicine expiry alerts for expired items and items expiring within 90 days.
- Analytics based on the included `pharma_dataset.csv` dataset.
- SQLite persistence through `pharma_app.db`.

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | React, Vite |
| Backend | Python, Flask |
| Database | SQLite |
| Data | CSV |
| Frontend tooling | npm |

## Run locally on Windows

### 1. Install backend dependencies

From the repository root:

```powershell
python -m pip install -r requirements.txt
```

### 2. Start the Flask API

From the repository root:

```powershell
python frontend/src/app.py
```

Keep this terminal running.

### 3. Start the React frontend

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite in your browser.

## Configuration and data safety

- The API creates `pharma_app.db` in the project root for account, medicine, and patient records.
- Set `FLASK_SECRET_KEY` to a long, random, private value for persistent sessions.
- Set `PHARMA_DATABASE_PATH` to use a different SQLite database location.
- Set `FLASK_COOKIE_SECURE=true` when serving the API over HTTPS.
- The database may contain sensitive patient information. Do not commit real patient data, share database backups publicly, or expose the development server to the public internet.

## Repository contents

- `frontend/` — React/Vite user interface and Flask application source.
- `pharma_dataset.csv` — dataset used by the analytics features.
- `pharma_app.db` — local SQLite database file; use synthetic/demo records only.
- `requirements.txt` — Python dependencies.

## Author

**Shreya Tripathi**

- GitHub: [@Shreya051104](https://github.com/Shreya051104)
- LinkedIn: [Shreya Tripathi](https://www.linkedin.com/in/shreya-tripathi-570468358)
- Portfolio: [shreya-tripathi.vercel.app](https://shreya-tripathi.vercel.app)

---

This repository is an academic/demo application. Review authentication, authorization, data retention, and deployment security before using it with real patient information.
