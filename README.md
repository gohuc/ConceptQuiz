# Concept Quiz — монорепозиторий

Мобильная обучающая игра по программированию, 3D-моделированию и VR-технологиям (ТЗ № 6, VR Concept).

## Стек

| Часть | Технология | Папка |
|---|---|---|
| Мобильный клиент | Flutter (Android + iOS) | mobile/ |
| Сервер | Python + FastAPI | ackend/ |
| Админ-панель | React + TypeScript (Vite) | dmin/ |
| База данных | PostgreSQL | docker-compose.yml |

## Структура

    concept-quiz-platform/
    ├── mobile/            # Flutter-приложение
    ├── backend/           # FastAPI + SQLAlchemy + Alembic
    ├── admin/             # React-админка контента и соревнований
    ├── shared/            # контракты API и схемы контента (документация)
    ├── docs/              # архитектура, API, правила XP и повторений
    ├── .github/workflows/ # CI для mobile / backend / admin
    ├── docker-compose.yml # подъём backend + postgres для разработки
    └── README.md

## Быстрый старт (заготовка)

1. docker compose up -d db — PostgreSQL.
2. cd backend && uvicorn app.main:app --reload — API.
3. cd admin && npm install && npm run dev — админ-панель.
4. cd mobile && flutter run — клиент.

Подробнее: docs/architecture.md, docs/api.md.
