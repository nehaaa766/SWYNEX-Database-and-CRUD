# SWYNEX Database and CRUD

A Student Management REST API built with Python, FastAPI, SQLAlchemy, and SQLite for SWYNEX Task 2.

## Features
- Create, read, update, and delete student records.
- Persistent SQLite database (`students.db`).
- Validation for name, email, course, and age.
- Duplicate email prevention and useful HTTP error responses.
- Interactive Swagger documentation.

## Project structure
```text
SWYNEX-Database-and-CRUD/
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```
The database file is generated automatically and is excluded from GitHub.

## Requirements
- Python 3.10 or newer
- pip

## Run locally
1. Clone the repository:
```bash
git clone https://github.com/YOUR-USERNAME/SWYNEX-Database-and-CRUD.git
cd SWYNEX-Database-and-CRUD
```
2. Create and activate a virtual environment (Windows):
```bash
python -m venv .venv
.venv\\Scripts\\activate
```
macOS/Linux:
```bash
python3 -m venv .venv
source .venv/bin/activate
```
3. Install packages:
```bash
pip install -r requirements.txt
```
4. Start the API:
```bash
uvicorn main:app --reload
```
Open `http://127.0.0.1:8000/docs` to test the API.

## Endpoints
| Method | Endpoint | Description |
|---|---|---|
| POST | `/students` | Create a student |
| GET | `/students` | List all students |
| GET | `/students/{student_id}` | Get one student |
| PUT | `/students/{student_id}` | Update a student |
| DELETE | `/students/{student_id}` | Delete a student |

## Sample requests

Create:
```bash
curl -X POST "http://127.0.0.1:8000/students" -H "Content-Type: application/json" -d "{\"name\":\"Aarav Sharma\",\"email\":\"aarav@example.com\",\"course\":\"Computer Science\",\"age\":20}"
```
Read all:
```bash
curl "http://127.0.0.1:8000/students"
```
Read one:
```bash
curl "http://127.0.0.1:8000/students/1"
```
Update:
```bash
curl -X PUT "http://127.0.0.1:8000/students/1" -H "Content-Type: application/json" -d "{\"course\":\"Artificial Intelligence\",\"age\":21}"
```
Delete:
```bash
curl -X DELETE "http://127.0.0.1:8000/students/1"
```

## Validation and errors
- Name and course: 2–100 characters; blank values are rejected.
- Email: basic email-format validation; must be unique.
- Age: between 16 and 100.
- Invalid input: `422 Unprocessable Entity`.
- Duplicate email: `409 Conflict`.
- Unknown student ID: `404 Not Found`.

## Database
SQLAlchemy maps the Student model to a SQLite `students` table. Records persist in `students.db` after the server is stopped and restarted.

## Technologies
Python, FastAPI, SQLite, SQLAlchemy, Pydantic, and Uvicorn.

## Learning outcomes
Database connectivity, persistent storage, REST API CRUD operations, input validation, error handling, and API testing.
