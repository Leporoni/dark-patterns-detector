# 🔍 Dark Patterns Detector

A full-stack system to detect dark patterns on the web, process captured data, and display analyses through an interactive dashboard.

## 🏗️ Architecture

```
Extension (Chrome) → Backend (Go) → PostgreSQL → Frontend (React Dashboard)
```

| Component | Technology |
|-----------|-----------|
| Backend | Go 1.22+, Chi router, GORM |
| Frontend | React 18+, Vite |
| Database | PostgreSQL |
| Extension | Chrome Manifest V3 |
| Infra | Docker Compose |

## 📁 Project Structure

```
/dark-patterns-detector
  /backend          → Go API (chi + GORM)
    /cmd/server     → Application entrypoint
    /internal       → handler, service, repository, model, dto, config
    /pkg            → Shared packages
  /frontend         → React dashboard
  /extension        → Chrome extension (Manifest V3)
  /docker           → Dockerfiles and docker-compose
  /docs             → Documentation and specs
```

## 🚀 Getting Started

> **Prerequisites:** Go 1.22+, Node.js 18+, Docker, Docker Compose

```bash
# Clone the repository
git clone https://github.com/leporoni/dark-patterns-detector.git
cd dark-patterns-detector

# Backend
cd backend && go run ./cmd/server

# Frontend
cd frontend && npm install && npm run dev

# Docker (full stack)
cd docker && docker compose up -d
```

## 🔄 Data Flow

1. **Extension** captures DOM data from web pages
2. **Backend** processes and stores the data
3. **PostgreSQL** persists the analysis results
4. **Frontend** dashboard visualizes the findings

## 📝 License

MIT
