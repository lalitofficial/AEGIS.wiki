# API

Base URL (local): `http://localhost:8000/api/v1`

## Core endpoints
- `GET /health`
- `GET /api/v1/dashboard/metrics`
- `GET /api/v1/fraud/alerts`
- `POST /api/v1/fraud/analyze`
- `GET /api/v1/accounts/monitored`
- `GET /api/v1/compliance/frameworks`

## Notes
- The frontend uses `/api/v1` by default. You can override with `VITE_API_URL`.
- API returns JSON and uses standard HTTP status codes.
