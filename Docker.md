# Agendify Portfolio Docker stack

This directory is the single entry point for the isolated portfolio environment. It builds the backend and frontend from the sibling repositories and creates dedicated `agendify-portfolio` containers, network, database, and volumes.

## Start from scratch

```powershell
cd C:\Users\lopez\OneDrive\Desktop\appointment-booking-system\docker
Copy-Item .env.example .env
docker compose up --build
```

Google and Gemini variables are optional for the core appointment flows.

## URLs

- Frontend: http://localhost:5173
- Backend: http://localhost:9000
- Health: http://localhost:9000/actuator/health
- Swagger: http://localhost:9000/swagger-ui/index.html
- n8n: http://localhost:5678

## Stop

```powershell
docker compose down
```

For this disposable portfolio environment only, `docker compose down -v` also deletes its PostgreSQL and n8n data volumes.

## Docker-compose

```
name: agendify

services:
  postgres:
    image: postgres:15.13-alpine
    container_name: agendify-postgres
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-agendify}
      POSTGRES_USER: ${POSTGRES_USER:-agendify}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-agendify_local}
      TZ: America/Argentina/Buenos_Aires
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}
      interval: 5s
      timeout: 5s
      retries: 15
    networks:
      - agendify-network
    restart: unless-stopped

  n8n:
    image: n8nio/n8n:2.17.3
    container_name: agendify-n8n
    environment:
      N8N_HOST: 0.0.0.0
      N8N_PORT: 5678
      N8N_PROTOCOL: http
      N8N_SECURE_COOKIE: "false"
      GENERIC_TIMEZONE: America/Argentina/Buenos_Aires
      TZ: America/Argentina/Buenos_Aires
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    networks:
      - agendify-network
    restart: unless-stopped

  backend:
    image: agendify-backend:local
    container_name: agendify-backend
    build:
      context: ../appointment-booking-system-backend
      dockerfile: Dockerfile
    environment:
      TZ: America/Argentina/Buenos_Aires
      SPRING_PROFILES_ACTIVE: docker

      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${POSTGRES_DB:-agendify}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER:-agendify}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD:-agendify_local}

      AGENDIFY_AUTH_SECRET: ${AGENDIFY_AUTH_SECRET:-agendify-local-secret-change-before-deploy}
      AGENDIFY_CORS_ALLOWED_ORIGINS: ${AGENDIFY_CORS_ALLOWED_ORIGINS:-http://localhost:5173}
      AGENDIFY_BOOTSTRAP_ENABLED: ${AGENDIFY_BOOTSTRAP_ENABLED:-true}

      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID:-}
      GEMINI_API_KEY: ${GEMINI_API_KEY:-}
      API_KEY_GEMINI: ${API_KEY_GEMINI:-}

      AGENDIFY_CHATBOT_GEMINI_ENABLED: ${AGENDIFY_CHATBOT_GEMINI_ENABLED:-true}
      INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL: ${INTEGRATIONS_N8N_TURNO_CONFIRMADO_URL:-http://n8n:5678/webhook/turno-confirmado}
    ports:
      - "9000:9000"
    depends_on:
      postgres:
        condition: service_healthy
      n8n:
        condition: service_started
    healthcheck:
      test:
        - CMD
        - curl
        - --fail
        - --silent
        - http://localhost:9000/actuator/health
      interval: 10s
      timeout: 5s
      retries: 20
      start_period: 30s
    networks:
      - agendify-network
    restart: unless-stopped

  frontend:
    image: agendify-frontend:local
    container_name: agendify-frontend
    build:
      context: ../appointment-booking-system-frontend
      dockerfile: Dockerfile
      args:
        VITE_API_URL: ${VITE_API_URL:-http://localhost:9000}
        VITE_GOOGLE_CLIENT_ID: ${VITE_GOOGLE_CLIENT_ID:-}
    ports:
      - "5173:8080"
    depends_on:
      backend:
        condition: service_healthy
    healthcheck:
      test:
        - CMD-SHELL
        - wget -q -O - http://127.0.0.1:8080/ >/dev/null 2>&1
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s
    networks:
      - agendify-network
    restart: unless-stopped

networks:
  agendify-network:
    name: agendify-network

volumes:
  postgres_data:
    name: agendify-postgres-data
  n8n_data:
    name: agendify-n8n-data
```