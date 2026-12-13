
# Django + Celery + Redis + PostgreSQL в Docker

Django-проект с фоновыми задачами (Celery), PostgreSQL и Redis в Docker Compose.
CI/CD: GitHub Actions — при push в `main` запускаются тесты, после их успеха
проект автоматически деплоится на сервер.

## Локальный запуск

- `cp .env.template .env` — создать и заполнить переменные окружения
- `docker compose up --build` — запустить проект
- `docker compose exec web python manage.py migrate` — миграции
- `docker compose exec web python manage.py createsuperuser` — суперпользователь
- Приложение: `http://localhost:8000`, админка: `http://localhost:8000/admin/`

## Деплой на сервер

- Сервер: Ubuntu-VM (Yandex Cloud), установлены Docker и Docker Compose
- Открыты порты 80 (HTTP) и 22 (SSH), остальные закрыты
- SSH-ключ для деплоя лежит в GitHub Secrets, публичный — в `authorized_keys` на сервере
- Секреты в GitHub: `SSH_HOST`, `SSH_USER`, `SSH_KEY`, `SECRET_KEY`, `DB_PASSWORD`
- Все приватные данные вынесены в secrets и `.env` — в репозитории их нет
- Workflow (`.github/workflows/deploy.yml`): тесты → линт → билд → деплой по SSH (`git pull`, `docker compose up -d --build`)
- Контейнеры с `restart: always` — авто-перезапуск после сбоя или ребута сервера
- Приложение доступно по IP: `http://46.21.246.156/admin/`

## Переменные окружения

Полный список — в `.env.template`.
