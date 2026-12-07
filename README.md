# API для Yatube

REST API для публикаций, групп, комментариев и подписок. Публикации,
группы и комментарии доступны для чтения. Запись требует JWT, а менять
или удалять публикации и комментарии могут их авторы. Список подписок
доступен только владельцу.

## Локальный запуск

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python yatube_api/manage.py migrate
python yatube_api/manage.py createsuperuser
python yatube_api/manage.py runserver
```

Документация с примерами доступна по адресу `http://127.0.0.1:8000/redoc/`.

## Примеры

Отправьте логин и пароль на `POST /api/v1/jwt/create/`, чтобы получить
`access` и `refresh`. Передавайте `Authorization: Bearer <access>` в
авторизованных запросах.

- `GET /api/v1/posts/?limit=10&offset=0` — первая страница публикаций.
- `POST /api/v1/posts/` с телом `{"text": "Первая запись"}` — публикация.
- `POST /api/v1/posts/1/comments/` с телом `{"text": "Комментарий"}` — комментарий.
- `POST /api/v1/follow/` с телом `{"following": "username"}` — подписка.
- `GET /api/v1/follow/?search=username` — поиск среди своих подписок.

Команда `python -m pytest` запускает автотесты из корня репозитория.
