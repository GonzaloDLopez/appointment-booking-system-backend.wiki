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
