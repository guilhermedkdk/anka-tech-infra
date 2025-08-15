# Anka Tech — Infra (Docker Compose)

Infraestrutura Docker para subir a stack Anka Tech localmente:

- Postgres 15
- Redis 7
- Backend (FastAPI)
- Frontend (Next.js)
- Jobs one-shot de migrate (Alembic) e seed (admin + dados demo)

## 📝 Requisitos

- Docker Desktop (ou Docker + Docker Compose v2)
- Portas livres: 5432 (Postgres), 6379 (Redis), 8000 (API), 3000 (Web)

## 🗂️ Estrutura de repositórios

Clone os três repositórios de forma que o repositório infra contenha os outros como subpastas:

```bash
anka-tech-infra/
  docker-compose.yml
  backend/    ← anka-tech-backend
  frontend/   ← anka-tech-frontend
```

## 🚀 Comandos para clonar e subir

```bash
# 1) pasta de trabalho
mkdir anka-tech && cd anka-tech

# 2) clonar infra (este repo)
git clone https://github.com/guilhermedkdk/anka-tech-infra.git
cd anka-tech-infra

# 3) clonar os apps nas subpastas esperadas
git clone https://github.com/guilhermedkdk/anka-tech-backend.git backend
git clone https://github.com/guilhermedkdk/anka-tech-frontend.git frontend

# 4) configurar .env do backend
cd backend
cp .env.example .env

# 5) rodar o build do docker
docker compose up -d --build
```

**O que acontece:**

- Sobe db e redis
- Migrate aplica migrações Alembic (one-shot)
- Seed cria admin@example.com e dados demo (one-shot)
- Sobe backend e frontend

## ✅ Acessar

- API: http://localhost:8000/docs
- Web: http://localhost:3000
  
Credenciais demo
```bash
email:    admin@example.com
senha:    admin123
```

## Serviços & portas

- Serviço	Porta	Detalhes
- Postgres	5432	DB investdb (invest/investpw)
- Redis	6379	Database 0
- Backend	8000	FastAPI + JWT + Yahoo/Redis (cotações)
- Frontend	3000	Next.js (build com base URL da API)
