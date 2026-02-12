# New API Project (FastAPI + PostgreSQL)
## Overview
This is a REST API project built using **FastAPI** and **PostgreSQL**.
It includes CRUD operations and a status update endpoint.

## Features
- Create User
- Get All Users
- Update User
- Delete User
- Change User Status

## Tech Stack
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Uvicorn

## Project Structure
new-api-project/
│
├── main.py
├── database.py
├── models.py
├── schemas.py
└── .gitignore

## How to Run
1. Create virtual environment
 ```bash
python -m venv venv
2.Activate virtual environment
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate
4. Install dependencies:
pip install fastapi uvicorn sqlalchemy psycopg2
5. Run server:
uvicorn main:app --reload
6. Open Swagger:
 http://localhost:8000/docs

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | / | Root |
| GET | /users | Get Users |
| POST | /users | Create User |
| PUT | /users/{id} | Update User |
| DELETE | /users/{id} | Delete User |
| PATCH | /users/{id}/status | Change Status |
## Swagger UI
Available at:
/docs
## Author
Jeevitha Achar
