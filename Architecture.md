# Architecture

```mermaid
flowchart LR
  Analyst[Analyst Dashboard] -->|HTTPS| Nginx
  Nginx --> Frontend[React/Vite SPA]
  Frontend -->|/api/v1| API[FastAPI API]
  API --> DB[(Postgres)]
  API --> ML[ML Models: Fraud Detector, Risk Scorer, Graph GNN]
  API --> Logs[(Logs)]
```

## Signal flow
![Signal flow](https://raw.githubusercontent.com/lalitofficial/AEGIS/main/assets/flow.svg)

## Deployment topology
![Deployment topology](https://raw.githubusercontent.com/lalitofficial/AEGIS/main/assets/deployment.svg)
