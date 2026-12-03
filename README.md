# PharmaOptima — Pharmaceutical Tracking & Analytics

PharmaOptima is a student project combining a React dashboard, a Flask API, and SQLite storage. It demonstrates medicine inventory, patient-record workflows, and pharmaceutical dataset analytics.

## Features

- Account registration and sign-in through the Flask API.
- Medicine inventory records associated with the signed-in account.
- Patient records associated with the account that created them.
- Expiry alerts for medicines already expired or expiring within 90 days.
- Interactive analytics based on the included `pharma_dataset.csv` dataset.
- SQLite persistence for user, medicine, and patient records.

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, Vite 8, Axios, Recharts |
| Backend | Python, Flask, Flask-CORS |
| Database | SQLite |
| Data analysis | pandas |
| Styling | CSS |

## Repository layout

The frontend and backend files are in the repository root:

- `App.jsx`, `main.jsx`, `index.html`, `index.css`, `App.css` — React/Vite frontend.
- `app.py` — Flask API and SQLite database initialization.
- `pharma_dataset.csv` — dataset loaded by the API.
- `requirements.txt` — Python dependencies.
- `package.json` and `package-lock.json` — frontend dependencies and scripts.
- `pharma_app.db` — SQLite database created/used by the application.

## Run locally on Windows

Use two terminals from the repository root.

### 1. Install and start the Flask API

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

The API runs at `http://127.0.0.1:5000`.

### 2. Install and start the React frontend

In a second terminal, from the same repository root:

```powershell
npm install
npm run dev
```

Open the Vite URL shown in the terminal (normally `http://localhost:5173`). Vite proxies `/api` requests to the Flask server on port 5000.

### 3. Create a production frontend build

```powershell
npm run build
```

## Configuration and data safety

- Set `FLASK_SECRET_KEY` to a long, random, private value for persistent sessions. The application generates a temporary random key when none is configured, so sessions will not survive a server restart.
- Set `PHARMA_DATABASE_PATH` to choose a different SQLite database location.
- Set `FLASK_COOKIE_SECURE=true` when serving the API over HTTPS.
- The database can contain account credentials (password hashes), medicine inventory, and patient information. Use only synthetic/demo records. Never commit real patient information or database backups, and do not expose the development server publicly.
- Keep local environment files and SQLite databases out of version control. The ignore rules cover future untracked local database and environment files; files already committed to Git require separate removal from tracking/history.

## Author

**Shreya Tripathi**

- GitHub: [@Shreya051104](https://github.com/Shreya051104)
- LinkedIn: [Shreya Tripathi](https://www.linkedin.com/in/shreya-tripathi-570468358)
- Portfolio: [shreya-tripathi.vercel.app](https://shreya-tripathi.vercel.app)

---

This is an academic/demo application. Review authentication, authorization, data retention, and deployment security before using it with real patient information.
