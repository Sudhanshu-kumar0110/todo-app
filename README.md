# Todo App

A full-stack Todo Application built with FastAPI, SQLAlchemy, SQLite, JWT Authentication, and Jinja2 Templates.

## Features

- User Registration
- User Login
- JWT Authentication
- Create Tasks
- Update Tasks
- Delete Tasks
- Mark Tasks as Complete
- User-specific Todos
- Responsive UI

## Tech Stack

- FastAPI
- Python
- SQLAlchemy
- SQLite
- Jinja2 Templates
- Bootstrap 5

## Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/todo-app.git
cd todo-app
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
uvicorn main:app --reload
```

## Project Structure

```text
todo-app/
│
├── main.py
├── database.py
├── models.py
├── routers/
├── templates/
├── static/
├── requirements.txt
├── .gitignore
└── README.md
```

## Learning Outcomes

This project helped me learn:

- FastAPI Fundamentals
- REST API Development
- Database Design with SQLAlchemy
- Authentication using JWT
- CRUD Operations
- Template Rendering with Jinja2
- Project Organization

## Author

Sudhanshu Kumar
