# Getting started

## Requirements
- Python 3.11
- Node.js 20
- Docker (optional)

## Local development
### API
1. `cd api`
2. `cp .env.example .env`
3. `python -m venv .venv && source .venv/bin/activate`
4. `pip install -r ../requirements.txt`
5. `uvicorn app.main:app --reload`

### Frontend
1. `cd frontend`
2. `npm install`
3. `npm run dev`

## Docker (production)
1. `docker compose up --build`
2. Frontend: `http://localhost:3000`
3. API: `http://localhost:8000`

## Docker (dev workflow)
1. `docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build`
2. Frontend (Vite dev): `http://localhost:3000`
3. API (reload): `http://localhost:8000`
