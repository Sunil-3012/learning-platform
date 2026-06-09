# Learning Platform — Roadmap

This project replicates the **McKinsey & Company** experience from Sunil's resume:

> Interactive learning modules (Sudoku, Jigsaw, Painting) built with Next.js + React + Tailwind + HTML5 Canvas, backed by PostgreSQL + Prisma, with Python-based AI/ML services for personalization, exposed through Node.js/Go REST APIs, deployed to AWS via Docker + GitHub Actions.

## Folder layout

```
learning-platform/
├── frontend/        Next.js app — the Sudoku game (what users see in their browser)
├── backend/         Node.js + Express REST API — talks to the database
├── database/        PostgreSQL schema + Prisma migrations
├── ml-service/      Python (FastAPI) service — gives personalized hints / recommendations
├── infra/           Dockerfiles + GitHub Actions workflows + AWS deployment configs
└── docs/            Notes, diagrams, this roadmap
```

## Phases

| # | Phase | Resume bullet it maps to | What you'll learn |
|---|-------|--------------------------|--------------------|
| 0 | Architecture & setup | (all) | Big picture, how the pieces fit |
| 1 | Frontend (Sudoku) | Bullet 1 | Next.js, React, Tailwind, HTML5 Canvas |
| 2 | Database | Bullet 2 | PostgreSQL, Prisma ORM, data modeling, indexing |
| 3 | Backend API | Bullet 4 | Node.js, Express, REST APIs, JWT auth |
| 4 | ML service | Bullets 3 & 6 | Python, FastAPI, ML inference APIs |
| 5 | DevOps | Bullet 5 | Docker, GitHub Actions, deployment, monitoring |

## How a single user click flows through the system (the big picture)

```
USER BROWSER
   │  clicks "Submit Sudoku" button
   ▼
FRONTEND (Next.js, runs in browser)
   │  sends HTTP request: POST /api/sessions/submit
   ▼
BACKEND API (Node.js Express, runs on server)
   │  ├─→ writes to PostgreSQL via Prisma  (saves the game session)
   │  └─→ calls ML SERVICE (Python FastAPI)
   ▼                              ▼
DATABASE                    ML SERVICE
(stores history)            (returns: "Try easier puzzles next")
   │                              │
   └──────────┬───────────────────┘
              ▼
        BACKEND combines results
              │
              ▼
        FRONTEND shows the result to USER
```

Every concept in your resume is just one of those boxes. We'll build them one at a time.
