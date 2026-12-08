# Reklama Tozalovchi | AdCleaner

A Telegram bot for detecting and removing unauthorized ads in groups. It uses configurable rules for promotional phrases, links, and forwarded posts, with per-group protection modes, allowlists, and deletion logs.

## Run locally

Use Docker Compose and a development Telegram bot. Copy `.env.example` to `.env`, set `BOT_TOKEN`, and supply local database credentials and an API session secret. Start the core services with:

```sh
docker compose up --build postgres bot api web
```

The dashboard is at `http://localhost:5001`. To test moderation, add the development bot to a test group and grant it permission to delete messages.

## Project layout

- `app/` contains the aiogram bot, detection rules, and moderation workflows.
- `api/` contains the FastAPI admin API.
- `web/` contains the React and TypeScript admin dashboard.
- `migrations/` contains Alembic migrations for PostgreSQL.
- [Keyword notes](keywords.md) describe the phrase rules.

The Python test suite is in `tests/`. Use a development database and keep real bot tokens, session secrets, and message exports out of Git.
