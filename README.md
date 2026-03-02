# TaskFlow – Full Stack Project Management System

TaskFlow is a full stack web application designed to manage projects and tasks within a structured and scalable architecture. The system allows users to create accounts, manage projects, organize tasks, and track progress using a secure authentication system.

This project demonstrates full stack development skills including frontend integration, backend API design, authentication, and relational database modeling.

---

## Tech Stack

### Frontend
- React
- JavaScript (ES6+)
- HTML5
- CSS3
- Axios

### Backend
- Python
- Flask
- Flask-JWT-Extended
- SQLAlchemy

### Database
- PostgreSQL (recommended) or MySQL
- Relational database design

---

## Core Features

- User registration and login
- JWT-based authentication
- Protected routes
- Create, update, delete projects
- Create, update, delete tasks
- Task status management (To Do, In Progress, Done)
- Relational data structure (Users → Projects → Tasks)
- Structured API responses
- Error handling and validation

---

## System Architecture

The project follows a modular architecture separating responsibilities:

Backend:
- Models layer (database schema)
- Routes layer (API endpoints)
- Services layer (business logic)
- Configuration layer

Frontend:
- Component-based structure
- API abstraction layer
- Page-based routing
- Context for authentication management

---

## Project Structure

```
taskflow-fullstack/
│
├── backend/
├── frontend/
├── database/
├── docs/
└── README.md
```

Backend and frontend are fully separated and communicate through a RESTful API.

---

## Installation Guide

### 1. Clone the repository

```
git clone https://github.com/yourusername/taskflow-fullstack.git
cd taskflow-fullstack
```

---

### 2. Backend Setup

```
cd backend
python -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

pip install -r requirements.txt
```

Create a `.env` file:

```
FLASK_ENV=development
SECRET_KEY=your_secret_key
DATABASE_URL=your_database_url
JWT_SECRET_KEY=your_jwt_secret
```

Run the backend:

```
python run.py
```

Backend will run on:
```
http://localhost:5000
```

---

### 3. Frontend Setup

```
cd frontend
npm install
npm start
```

Frontend will run on:
```
http://localhost:3000
```

---

## API Overview

### Authentication
- POST /api/auth/register
- POST /api/auth/login

### Projects
- GET /api/projects
- POST /api/projects
- PUT /api/projects/:id
- DELETE /api/projects/:id

### Tasks
- GET /api/tasks
- POST /api/tasks
- PUT /api/tasks/:id
- DELETE /api/tasks/:id

All protected routes require JWT token in Authorization header.

---

## Database Design

Main Entities:

Users
- id
- name
- email
- password_hash

Projects
- id
- name
- user_id (Foreign Key)

Tasks
- id
- title
- description
- status
- priority
- project_id (Foreign Key)

Relationships:
- One user → Many projects
- One project → Many tasks

---

## Learning Objectives

This project was built to strengthen:

- Full stack integration
- RESTful API design
- Authentication implementation
- Database modeling
- Clean code organization
- Modular backend structure

---

## Future Improvements

- Role-based authorization
- Pagination and filtering
- Deployment with Docker
- CI/CD pipeline
- UI improvements
- Unit and integration testing

---

## License

This project is for educational and portfolio purposes.
