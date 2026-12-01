# CivicPulse AI — Grievance Root-Cause Intelligence & Repeat-Complaint Prevention

A full-stack web application with a persistent **SQLite** database, a **Python 3.12 REST API**, an **AI/TF-IDF Root-Cause & Repeat-Detection Engine**, and an interactive **Operations Command Center UI**.

## Project Structure

- `backend/db.py` — SQLite schema (`departments`, `root_causes`, `grievances`, `prevention_actions`, `audit_logs`) and realistic civic/service-delivery seed data.
- `backend/intelligence.py` — Unigram + bigram TF-IDF vectorizer, cosine similarity matcher, multi-signal repeat detector, recurrence risk scorer, and dynamic root-cause cluster analyzer.
- `backend/server.py` — Threaded HTTP server serving the REST API (`/api/*`) and static frontend (`frontend/`).
- `frontend/index.html`, `frontend/styles.css`, `frontend/app.js` — Single-page intelligence dashboard with Overview analytics, Root-Cause Clusters, Prevention Playbooks + What-If Simulator, Grievance Ledger + Detail Drawer, and Live AI Intake & Triage.
- `tests/verify_app.py` — Automated end-to-end backend, database, and API verification suite.

## Running Locally

```powershell
C:\msys64\ucrt64\bin\python.exe backend\server.py
```

Then open http://127.0.0.1:8080 in your browser.
