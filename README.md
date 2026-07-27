# TaskFlow API

A RESTful task management API built with Django REST Framework, featuring JWT authentication and ownership-based data isolation.

## Features
- JWT-based authentication (login, token refresh)
- Full CRUD for Projects and Tasks
- Ownership-based permissions — users can only access their own data
- Nested serialization (tasks shown within their parent project)

## Tech Stack
Django, Django REST Framework, SimpleJWT, SQLite (dev)

## Setup
\`\`\`bash
git clone <your-repo-url>
cd taskflow-api
python -m venv venv
venv\Scripts\activate  # or source venv/bin/activate on Mac/Linux
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
\`\`\`

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/token/ | Obtain JWT access + refresh token |
| POST | /api/token/refresh/ | Refresh access token |
| GET/POST | /api/projects/ | List or create projects |
| GET/PUT/DELETE | /api/projects/{id}/ | Retrieve, update, delete a project |
| GET/POST | /api/tasks/ | List or create tasks |
| GET/PUT/DELETE | /api/tasks/{id}/ | Retrieve, update, delete a task |

## Security
Each user can only view/modify their own projects and tasks, enforced via custom queryset filtering and permission classes.