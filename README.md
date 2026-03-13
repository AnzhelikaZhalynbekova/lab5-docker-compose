# Lab 5 - Multi-container Application with Docker Compose

## Описание
Многоконтейнерное приложение с использованием:
- Flask API
- PostgreSQL
- Redis
- Docker Compose

## Структура проекта
```bash
lab5-compose/
├── docker-compose.yml
├── .env
├── .env.example
├── .gitignore
├── api/
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   └── config.py
├── nginx/
│   └── nginx.conf
└── README.md