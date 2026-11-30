# Job Tracker API

A backend app to track internship and job applications: where I applied, what stage each one is in, and what to do next.

## Goal
Replace my messy list of applications with an API (and later a simple UI) that I actually use during my internship search. Built to show backend skills: REST API design, a relational database, validation, authentication and deployment.

## Tech stack
- **Python + FastAPI** for the API
- **SQLAlchemy** (ORM) with **SQLite** first, PostgreSQL later
- **Pydantic** for request and response validation
- **Pytest** for tests (added in v2)
- **Deployment:** Render or Railway (v3)

## Features

### v1 (build first, keep it small)
- Add, view, update and delete applications
- Add and view companies
- Filter applications by status and by company
- Stats endpoint: how many applications per status
- Validation and proper error codes (404, 422)

### v2
- Login with JWT, so each user only sees their own data
- Search by role or company name
- Follow-up reminders: list applications not updated in 7+ days
- Notes and an interview date per application
- Basic tests

### v3
- Simple frontend (Streamlit, or HTML and JavaScript)
- Deploy it with a live link
- README with screenshots and endpoint docs

### v4 (optional, ties into GenAI later)
- Paste a job description and get a match score against my resume
- A summary of what skills to add for a given role

## Database design

**companies**
| Column | Type | Notes |
|---|---|---|
| id | integer | primary key |
| name | text | required, unique |
| website | text | optional |

**applications**
| Column | Type | Notes |
|---|---|---|
| id | integer | primary key |
| company_id | integer | foreign key -> companies.id |
| role | text | e.g. "Backend Intern" |
| status | text | one of: applied, interview, offer, rejected |
| applied_date | date | defaults to today |
| source | text | LinkedIn, Internshala, referral, etc. |
| notes | text | optional |

Relationship: **one company has many applications**.

**Index idea:** add an index on `applications.status` and `applications.company_id`, since I filter and join on them.

## API endpoints (v1)

| Method | Path | What it does |
|---|---|---|
| POST | /companies | Create a company |
| GET | /companies | List companies |
| POST | /applications | Create an application (returns 201) |
| GET | /applications | List all; supports `?status=applied` and `?company_id=1` |
| GET | /applications/{id} | Get one (404 if missing) |
| PUT | /applications/{id} | Update fields (404 if missing) |
| DELETE | /applications/{id} | Delete (404 if missing) |
| GET | /stats | Count of applications per status |

## Rules and validation
- `status` must be one of the allowed values (use a Python `Enum`).
- `role` cannot be empty.
- Creating an application for a company that doesn't exist returns 404.
- Company names are unique.

## Project structure (target)
```
job-tracker/
  app/
    main.py          # FastAPI app and routes
    models.py        # SQLAlchemy tables
    schemas.py       # Pydantic models
    database.py      # engine and session
  tests/
  requirements.txt
  .gitignore         # venv/, *.db
  README.md
  PLAN.md
```

## Build order (about 2 weeks, ~1.5 hrs per day alongside DSA)
1. **Setup:** new repo, virtual environment, `.gitignore`, folder structure
2. **Models:** `companies` and `applications` tables in SQLAlchemy
3. **Companies endpoints:** POST and GET
4. **Applications CRUD:** all five endpoints
5. **Filters and stats**
6. **Error handling and validation:** 404s, 422s, the status enum
7. **README:** how to run it, the endpoint list, an example request
8. **Auth (v2):** register, login, JWT, protect the routes
9. **Tests, then deploy (v3)**

## Resume line (draft, fill in when done)
> **Job Tracker API** | FastAPI, SQLAlchemy, SQLite/PostgreSQL, JWT
> - Built a REST API with [N] endpoints to track applications across [N] related tables, with status filtering and aggregate stats.
> - Implemented JWT authentication and request validation with Pydantic; deployed with a live link.

## Definition of done
- [ ] All v1 endpoints work and are tested in `/docs`
- [ ] README explains how to run it in under 5 steps
- [ ] Pushed to GitHub with clean commits
- [ ] Deployed with a live URL
- [ ] I can explain every part of it in an interview

## My additions
(Write your own ideas here.)

-
-
-
