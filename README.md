# Quick Notes

A one-page Quick Notes web application built with Flask, SQLite, HTML, CSS, and JavaScript (`fetch`). Users can write and save short notes, view them newest-first without reloading the page, and keep all notes persisted across server restarts.

![Quick Notes Screenshot](screenshot.png)

## Built with
- Python 3, Flask
- SQLite (`sqlite3`)
- HTML, CSS, Vanilla JavaScript (`fetch`)

## Run it on your computer
Requirements: Python 3.10 or newer.

### Windows (PowerShell)
```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

### macOS / Linux
```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open `http://127.0.0.1:5000` in your browser (if port 5000 is busy, set `PORT=5001` before starting `app.py` and open `http://127.0.0.1:5001`).

## API
| Method | Path | What it does |
|---|---|---|
| `GET` | `/notes` | Returns all saved notes as a JSON list, ordered newest first (`created_at DESC, id DESC`). |
| `POST` | `/notes` | Validates JSON `{"text": "..."}` (non-empty after trimming, max 1000 characters), saves to SQLite, and returns the created note with `201 Created` (or `400` on invalid input). |

> **Timestamp note:** `created_at` is stored using SQLite's `CURRENT_TIMESTAMP` (UTC) and displayed as-is in the UI.

## How it was tested
With the Flask server running, run the automated checker in a second terminal:

```powershell
python check_notes.py
```
Result: `7 passed, 0 failed` (verifies `GET /notes`, `400` rejection for empty/whitespace/missing/non-string/non-JSON payloads, `201` creation, newest-first ordering, and required fields).

Then restart the server and run:
```powershell
python check_notes.py --after-restart
```
Result: `2 passed, 0 failed` (verifies notes persist in `notes.db` after restart).

## Project structure
```text
app.py              Flask server, SQLite setup, and API routes
requirements.txt    Python dependencies (Flask)
check_notes.py      Automated server verification script
static/
  index.html        Single-page HTML structure
  app.js            Fetch API calls and DOM rendering
  style.css         Page styling
README.md           Setup, API, and test documentation
screenshot.png      Running application screenshot
```

## What I learned
- Building REST endpoints (`GET` and `POST`) with Flask and validating JSON payloads on the server.
- Persisting data safely in SQLite using parameterized queries (`?`) and context managers.
- Updating the DOM dynamically with `fetch()` and `textContent` / `createTextNode` without full page reloads.
