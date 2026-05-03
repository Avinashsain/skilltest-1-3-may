# multiEnv — Multi-Environment Docker Setup

A fullstack project that runs **frontend**, **backend-dev**, and **backend-prod** services simultaneously using Docker Compose, with isolated environments for development and production backends.

---

## Project Structure

![Project Structure](./screenshots/project-structure.png)

---

## Folder Structure

```
multiEnv/
├── backend/
│   ├── dev/
│   │   ├── templates/
│   │   ├── .env
│   │   ├── app.py
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   └── prod/
│       ├── templates/
│       ├── .env
│       ├── app.py
│       ├── Dockerfile
│       └── requirements.txt
├── frontend/
│   ├── public/
│   └── src/
│       ├── pages/
│       ├── App.css
│       ├── App.js
│       ├── App.test.js
│       ├── index.css
│       ├── index.js
│       ├── logo.svg
│       └── setupTests.js
│   ├── Dockerfile
│   ├── package.json
│   └── README.md
├── screenshots/
│   ├── project-structure.png
│   ├── Frontend-main.png
│   ├── frontend.png
│   ├── backend-dev.png
│   ├── backend-prod.png
│   └── db-dev.png
├── docker-compose.yml
└── README.md
```

---

## Services

| Service | Container Name | Port |
|---|---|---|
| `frontend` | `frontend-app` | `3000:3000` |
| `backend-dev` | `backend-dev-app` | `3001:3001` |
| `backend-prod` | `backend-prod-app` | `3002:3002` |

All services communicate over the shared `multi-env-network` Docker bridge network.

---

## docker-compose.yml Overview

```yaml
version: "3.9"

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: frontend-app
    ports:
      - "3000:3000"
    depends_on:
      - backend-dev
      - backend-prod
    networks:
      - multi-env-network

  backend-dev:
    build:
      context: ./backend/dev
      dockerfile: Dockerfile
    container_name: backend-dev-app
    ports:
      - "3001:3001"
    env_file:
      - ./backend/dev/.env
    networks:
      - multi-env-network

  backend-prod:
    build:
      context: ./backend/prod
      dockerfile: Dockerfile
    container_name: backend-prod-app
    ports:
      - "3002:3002"
    env_file:
      - ./backend/prod/.env
    networks:
      - multi-env-network

networks:
  multi-env-network:
    driver: bridge
```

> **Note:** The `version` attribute is deprecated in newer versions of Docker Compose and will be ignored. You can safely remove it to avoid the warning.

---

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) installed
- [Docker Compose](https://docs.docker.com/compose/) v2+

### Start All Services

```bash
docker compose up -d
```

This will build and start all 4 containers:
- `Network multienv_multi-env-network` — Created
- `Container backend-prod-app` — Started
- `Container backend-dev-app` — Started
- `Container frontend-app` — Started

### Stop All Services

```bash
docker compose down
```

This removes all running containers and the shared network.

### Rebuild & Restart

```bash
docker compose down
docker compose up -d --build
```

---

## Access the App

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend Dev | http://localhost:3001 |
| Backend Prod | http://localhost:3002 |

---

## Screenshots

### Frontend

![Frontend Main](./screenshots/Frontend-main.png)

![Frontend List](./screenshots/frontend.png)

### Backend Dev

![Backend Dev](./screenshots/backend-dev.png)

### Backend Prod

![Backend Prod](./screenshots/backend-prod.png)

---

## Environment Variables

Each backend environment has its own `.env` file:

- `backend/dev/.env` — Dev-specific variables
- `backend/prod/.env` — Prod-specific variables

### Dev Database

![Backend Dev DB](./screenshots/db-dev.png)

### Prod Database

![Backend Prod DB](./screenshots/backend-prod.png)

---

## Notes

- The frontend `depends_on` both `backend-dev` and `backend-prod`, ensuring backends start before the frontend.
- Each service has its own `Dockerfile` for independent build customization.
- All services share the same Docker network (`multi-env-network`) for internal service discovery.