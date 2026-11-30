# Dockerized Django Todo Application

## Final Examination Task - Containerize an Existing Application

This project containerizes the existing **Experiment 15 Django Todo Application** using Docker.

The application supports Todo operations and uses SQLite for data storage. Docker volume mapping preserves application data even after the container is stopped, removed, and recreated.

## Features

- Create Todo tasks
- View Todo tasks
- Mark tasks as complete or incomplete
- Delete Todo tasks
- SQLite database storage
- Docker containerization
- Port mapping
- Persistent database storage

## Technologies Used

- Python
- Django
- SQLite
- HTML
- CSS
- Docker

## Project Structure

```text
Experiment 15/
├── todo/
├── todo_project/
├── docker-data/
│   └── db.sqlite3
├── manage.py
├── db.sqlite3
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── README.md