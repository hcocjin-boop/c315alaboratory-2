# CS315A Laboratory 2 — FastAPI Student API

## Overview
A simple REST API built with FastAPI for managing a student list. Supports creating, reading, updating, and deleting students.

## Stack
- **Language:** Python 3.12
- **Framework:** FastAPI
- **Server:** Uvicorn (with hot-reload)

## Running the app
The app is configured to start automatically via the "Start application" workflow:

```
uvicorn main:app --host 0.0.0.0 --port 5000 --reload
```

Once running, visit `/docs` in the preview for the interactive Swagger UI.

## API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET | `/student/{student_id}` | Get a student by index |
| POST | `/student/{student_name}` | Add a new student |
| PUT | `/student/{student_id}` | Update a student by index |
| DELETE | `/student/{student_id}` | Delete a student by index |

## Notes
- Student data is stored **in-memory** — it resets every time the server restarts.
- The pre-seeded list is: Diego, Paul, Alex, Napoleon, Kent, Torre.

## User preferences
