# Quick Notes

Quick Notes is a simple single-page note-taking application. Users can write notes, save them through a Flask JSON API, and view saved notes newest first. Notes are stored persistently in a local SQLite database.

## Built with
- Python 3.10+
- Flask
- SQLite (`sqlite3`)
- HTML, CSS and JavaScript (`fetch`)

## Run it on your computer

**Requirements:** Python 3.10 or newer.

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

Open http://127.0.0.1:5000 in your browser.

## API

| Method | Path | Description | Success response |
|---|---|---|---|
| GET | `/notes` | Returns all notes, newest first | `200` JSON array |
| POST | `/notes` | Saves a note from `{"text": "..."}` | `201` JSON note object |

`POST /notes` returns `400` with an `error` message if the body is invalid, the text is missing/not a string/blank, or the trimmed text exceeds 1,000 characters. Leading and trailing whitespace is removed before saving.

Each note contains `id`, `text`, and `created_at`. SQLite's `CURRENT_TIMESTAMP` is UTC; the interface labels the displayed timestamp as UTC.

## How I tested it

1. Start the Flask server in one terminal.
2. In a second terminal, run:
   ```bash
   python check_notes.py
   ```
3. Stop and restart the server, then run:
   ```bash
   python check_notes.py --after-restart
   ```

The checker creates two sample notes beginning with `check-`. They can be removed from the database if desired.

## Project structure
```text
app.py                 Flask server and API routes
requirements.txt       Python dependencies
static/
  index.html           Single-page interface
  app.js               Fetch requests and DOM rendering
  style.css            Responsive styling
check_notes.py         API and persistence checker
api_contract.md        API specification
curl_tests.md          Manual API tests
sqlite_guide.md        SQLite reference notes
request_flow.png       Request/response flow diagram
notes.db               Created automatically on first run
```

## What I learned
- How a browser sends JSON requests to a Flask backend using `fetch`.
- How to validate API input and return suitable HTTP status codes.
- How to use parameterised SQLite queries and commit database changes.
- How to render user-provided text safely with `textContent`.
- How to verify persistence by restarting the server.

## Credits
Starter project, task specification and checker supplied by VirtualWorks. No external images or icon libraries are used.
