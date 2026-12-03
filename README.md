# Concept Quiz — монорепозиторий

Мобильная обучающая игра по программированию, 3D-моделированию и VR-технологиям (ТЗ № 6, VR Concept).

## Стек

| Часть | Технология | Папка |
|---|---|---|
| Мобильный клиент | Flutter (Android + iOS) | mobile/ |
| Сервер | Python + FastAPI | backend/ |
| Админ-панель | React + TypeScript (Vite) | admin/ |
| База данных | PostgreSQL | docker-compose.yml |

## Структура

    concept-quiz-platform/
├── mobile/                  # Flutter-клиент (Android + iOS)
│   ├── lib/
│   │   ├── app/             # main, router
│   │   ├── core/            # api, theme, storage, виджеты
│   │   ├── models/          # user, lesson, card, exercise…
│   │   └── features/        # auth, onboarding, map, task, review…
│   ├── assets/              # images/, fonts/ (.gitkeep)
│   ├── test/                # unit/, widget/
│   ├── android/ ios/        # (пусто, .gitkeep)
│   └── pubspec.yaml
├── backend/                 # Python + FastAPI
│   ├── app/
│   │   ├── api/v1/          # auth, catalog, lessons, attempts, progress, review, competitions, sync, admin
│   │   ├── core/            # config, security, database
│   │   ├── models/          # SQLAlchemy: user, card, lesson, competition…
│   │   ├── schemas/         # Pydantic
│   │   ├── services/        # xp, review, competition, sync
│   │   └── repositories/
│   ├── alembic/             # миграции + versions/
│   ├── tests/               # unit/, integration/
│   └── requirements.txt, pyproject.toml
├── admin/                   # React + TS (Vite)
│   └── src/
│       ├── components/      # ui/, layout/
│       ├── pages/           # dashboard, catalog, cards, lessons, competitions, users, settings
│       ├── store/ hooks/ utils/
│       └── main.tsx, App.tsx
├── shared/                  # api/contracts, content/schema
├── docs/                    # architecture, api, xp-rules, review-algorithm, sync, competitions
├── .github/workflows/       # CI: mobile, backend, admin
├── docker-compose.yml       # postgres + backend + admin
└── README.md, .gitignore, .env.example

## Быстрый старт (заготовка)

1. docker compose up -d db — PostgreSQL.
2. cd backend && uvicorn app.main:app --reload — API.
3. cd admin && npm install && npm run dev — админ-панель.
4. cd mobile && flutter run — клиент.

Подробнее: docs/architecture.md, docs/api.md.
