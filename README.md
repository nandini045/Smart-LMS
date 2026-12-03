# Smart LMS — AI-Powered Learning Management System

Smart LMS is a role-based learning management application built with React, FastAPI and MySQL. It combines course management, enrollment workflows, learning materials, assignments and face-based attendance.

## Features

- Student, teacher and admin roles
- User registration, login and JWT-protected API endpoints
- Course creation, browsing and enrollment requests
- Teacher approval or rejection of enrollment requests
- Course material uploads and access for enrolled students
- Assignment creation, submissions, grading and feedback
- User profile photo management
- Consent-based face registration with five samples and FaceNet embeddings
- Teacher attendance sessions and student face-scan attendance

> **Biometric notice:** Face verification is a prototype. The similarity threshold must be calibrated and validated before real-world use. Obtain informed consent and follow applicable privacy and biometric-data requirements.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Database | MySQL, PyMySQL |
| Authentication | JWT, pwdlib |
| Face processing | PyTorch, facenet-pytorch (MTCNN + InceptionResnetV1), NumPy, Pillow |

## Source code

The cleaned source bundle is prepared separately as `Smart-LMS-source.zip`. To add it to this repository, upload the ZIP from the GitHub repository page using **Add file → Upload files**, then commit the upload. Extract it locally to browse the `backend/`, `frontend/` and `face_service/` folders.

## Prerequisites

- Python 3.11 recommended for face processing
- Node.js 20+ and npm
- MySQL Server
- Webcam for face registration and attendance scanning

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/nandini045/Smart-LMS.git
cd Smart-LMS
```

After adding the source archive, download and extract it from the repository page. Run setup commands from the extracted source directory.

### 2. Configure environment variables

Copy the root `.env.example` to `.env` and replace the placeholder values:

```powershell
Copy-Item .env.example .env
```

Create the MySQL database:

```sql
CREATE DATABASE smart_lms;
```

Never commit `.env`. Use a unique, randomly generated `SECRET_KEY`.

### 3. Start the FastAPI backend

```powershell
cd backend/app
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r ../requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8001
```

API docs: `http://127.0.0.1:8001/docs`  
Health check: `http://127.0.0.1:8001/health`

### 4. Start the FaceNet service

Open another terminal in the source directory:

```powershell
cd backend/app
python -m venv .venv-face
.\.venv-face\Scripts\Activate.ps1
pip install -r ../../face_service/requirements.txt
uvicorn face_service:app --reload --host 127.0.0.1 --port 8002
```

Health check: `http://127.0.0.1:8002/health`. The first start may download pretrained FaceNet weights. PyTorch installation can vary by operating system and hardware.

### 5. Start the React frontend

```bash
cd frontend
npm install
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173`. To change the backend URL, create `frontend/.env` with `VITE_API_URL=http://127.0.0.1:8001`.

## Main API areas

| Area | Example endpoints |
|---|---|
| Authentication | `POST /users`, `POST /login`, `GET /me` |
| Courses | `GET /courses`, `POST /courses` |
| Enrollment | `POST /courses/{course_id}/enroll`, `GET /teacher/enrollment-requests` |
| Materials | `POST /courses/{course_id}/materials` |
| Assignments | `POST /courses/{course_id}/assignments`, `POST /assignments/{assignment_id}/submissions` |
| Face registration | `GET/POST/DELETE /me/face-registration` |
| Attendance | `POST /teacher/attendance/sessions`, `POST /student/attendance/sessions/{session_id}/scan` |

Protected endpoints require a bearer token returned by `POST /login`. See FastAPI's `/docs` for exact request and response schemas.

## Security and data handling

- Keep `.env`, database credentials and JWT secrets out of version control.
- Runtime uploads, student records, biometric samples and database dumps must not be committed.
- Use HTTPS and review authentication, authorization, upload limits, CORS settings and biometric privacy before production deployment.
- The source is configured for local development; production hosting is not included.

## License

No license has been added. All rights remain with the project owner unless a license is added.