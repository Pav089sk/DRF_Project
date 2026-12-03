# Django + Celery + Redis + PostgreSQL в Docker

Проект Django с фоновыми задачами (Celery), кэшем/брокер-очередью (Redis) и базой данных (PostgreSQL), собранный в Docker Compose.

## Как запустить


1. Создайте файл .env из шаблона:
    ```cp .env.example .env```
2. Запуск:
    ```docker compose up --build```
3. Применить миграции
    ```docker compose exec web python manage.py migrate```
4. Создать суперпользователя (чтобы зайти в админку)
    ```docker compose exec web python manage.py createsuperuser```

5. Приложение: ```http://localhost:8000```

6. Админка: ```http://localhost:8000/admin```