# ts-cli-toolkit

> TS CLI Toolkit: Developer CLI toolkit with scaffolding, linting, and project templates

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
TypeScript, Bun, Elysia, PostgreSQL, Drizzle ORM

## 🏗️ Architecture
Three-tier architecture: TypeScript, Bun backend, React/TypeScript frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/ts-cli-toolkit
cd ts-cli-toolkit

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
