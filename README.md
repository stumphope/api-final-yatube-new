# Yatube API

## Описание проекта

Yatube API — программный интерфейс социальной сети Yatube. Позволяет создавать публикации, оставлять комментарии, просматривать сообщества и подписываться на других пользователей.

## Использованные технологии

- Python
- Django
- Django REST Framework
- Djoser
- SimpleJWT
- SQLite
- pytest


## Установка

1. Клонируйте репозиторий:

   ```bash
   git clone <адрес-репозитория>
   cd api-final-yatube-new
   ```

2. Создайте виртуальное окружение:

   ```bash
   python -m venv venv
   ```

3. Активируйте виртуальное окружение.

   Windows (Git Bash):

   ```bash
   source venv/Scripts/activate
   ```

   Linux/macOS:

   ```bash
   source venv/bin/activate
   ```

4. Установите зависимости:

   ```bash
   pip install -r requirements.txt
   ```

5. Перейдите в директорию с `manage.py`:

   ```bash
   cd yatube_api
   ```

6. Выполните миграции:

   ```bash
   python manage.py migrate
   ```

7. Запустите сервер:

   ```bash
   python manage.py runserver
   ```

API будет доступно по адресу `http://127.0.0.1:8000/`.

Документация API: `http://127.0.0.1:8000/redoc/`.

## Примеры запросов к API

Получение списка публикаций:

```http
GET http://127.0.0.1:8000/api/v1/posts/
```

Создание публикации:

```http
POST http://127.0.0.1:8000/api/v1/posts/
Content-Type: application/json
```

```json
{
  "text": "Моя первая публикация"
}
```

Получение списка сообществ:

```http
GET http://127.0.0.1:8000/api/v1/groups/
```

Получение комментариев к публикации:

```http
GET http://127.0.0.1:8000/api/v1/posts/1/comments/
```

Получение JWT-токена:

```http
POST http://127.0.0.1:8000/api/v1/jwt/create/
Content-Type: application/json
```

```json
{
  "username": "your_username",
  "password": "your_password"
}
```

Для создания публикаций, комментариев и подписок необходима авторизация.

## Postman-коллекция для проверки API

Файл `API_for_yatube.postman_collection.json` содержит Postman-коллекцию — набор заранее подготовленных запросов для проверки работы API

## Автор

Автор проекта: stumphope (https://github.com/stumphope).
