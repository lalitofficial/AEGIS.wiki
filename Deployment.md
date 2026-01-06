# Deployment

## Dev vs prod
- Dev uses `docker-compose.dev.yml` (bind mounts, hot reload, Vite dev server).
- Prod uses `docker-compose.yml` or `docker-compose.prod.yml` (immutable images + Nginx).
- Config moves via env vars and CI/CD.

## Docker Hub images
Build and push:
```
docker build -t <dockerhub_user>/aegis-api:1.0.0 -f api/Dockerfile .
docker build -t <dockerhub_user>/aegis-frontend:1.0.0 -f frontend/Dockerfile frontend
docker push <dockerhub_user>/aegis-api:1.0.0
docker push <dockerhub_user>/aegis-frontend:1.0.0
```

Run in prod:
```
DOCKERHUB_USERNAME=<dockerhub_user> IMAGE_TAG=1.0.0 \
  docker compose -f docker-compose.prod.yml up -d
```
