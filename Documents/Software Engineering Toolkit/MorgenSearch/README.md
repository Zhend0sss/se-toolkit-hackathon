# MorgenSearch

Локальный сервис с Telegram-ботом, который принимает слово или строку и возвращает названия песен исполнителя Morgenshtern, где встречается введенный фрагмент.

Стек и обязательные компоненты:

- bot: Telegram Bot (python-telegram-bot)
- backend: FastAPI
- postgres: PostgreSQL
- pgAdmin: web UI для наблюдения за БД
- orchestration: Docker Compose (3 контейнера)

## Структура

```
.
├── backend/
│   ├── app/main.py
│   ├── Dockerfile
│   └── requirements.txt
├── bot/
│   ├── bot.py
│   ├── Dockerfile
│   └── requirements.txt
├── db/
│   └── init/01_init.sql
├── .env.example
├── docker-compose.yml
└── README.md
```

## Как работает

1. Пользователь отправляет сообщение в Telegram-бот.
2. Бот отправляет GET-запрос в backend: `/search?q=<ваш_текст>`.
3. Backend ищет совпадения в Postgres таблице `songs` по колонке `search_text`.
4. Бот возвращает список подходящих названий песен.

Источник текстов подключен через внешний API `lyrics.ovh`.
Тексты загружаются в Postgres и используются для поиска.

## Подготовка

1. Создайте Telegram-бота через BotFather и получите токен.
2. В корне проекта создайте файл `.env` на основе шаблона:

```bash
cp .env.example .env
```

Если вы на PowerShell:

```powershell
Copy-Item .env.example .env
```

3. Откройте `.env` и укажите реальный `TELEGRAM_BOT_TOKEN`.
4. При необходимости добавьте параметры backend:

```env
LYRICS_SOURCE=lyricsovh
AUTO_SYNC_LYRICS=false
PGADMIN_DEFAULT_EMAIL=admin@local.dev
PGADMIN_DEFAULT_PASSWORD=admin
```

## Запуск локально через Docker

```bash
docker compose up --build
```

После старта:

- backend доступен на `http://localhost:8000`
- healthcheck backend: `http://localhost:8000/health`
- pgAdmin: `http://localhost:5050`

Вход в pgAdmin:

- email: значение `PGADMIN_DEFAULT_EMAIL`
- password: значение `PGADMIN_DEFAULT_PASSWORD`

Подключение сервера Postgres внутри pgAdmin:

- Host name/address: `postgres`
- Port: `5432`
- Maintenance database: `${POSTGRES_DB}` (по умолчанию `morgensearch`)
- Username: `${POSTGRES_USER}` (по умолчанию `morgen`)
- Password: `${POSTGRES_PASSWORD}` (по умолчанию `morgen`)

## Загрузка текстов из источника

После запуска подтяните тексты в БД:

```bash
curl -X POST "http://localhost:8000/admin/sync-lyrics?limit=50&force=true"
```

Параметры:

- `limit`: сколько песен обработать за вызов
- `force=true`: перезагрузить тексты даже если поле `search_text` уже заполнено

Если в `.env` выставить `AUTO_SYNC_LYRICS=true`, backend попытается загрузить тексты автоматически при старте.

## Быстрая проверка backend

Пример запроса:

```bash
curl "http://localhost:8000/search?q=money"
```

Пример ответа:

```json
{
  "artist": "Morgenshtern",
  "query": "money",
  "count": 3,
  "songs": ["Cadillac", "Cristal & МОЁТ", "Yung Hefner"]
}
```

## Остановка

```bash
docker compose down
```

Чтобы удалить volume базы данных:

```bash
docker compose down -v
```

## Важно

- База данных инициализируется из `db/init/01_init.sql`.
- Поиск работает по данным, загруженным из внешнего источника `lyrics.ovh`, и хранится в Postgres.
- Если в базе старые seed-данные, перезапустите с очисткой volume: `docker compose down -v`, затем `docker compose up --build`.
