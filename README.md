# BackupGuardian 1

> Automated backup solution for databases and file systems

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Python, Click, SQLite, Docker

## 🏗️ Architecture
Backend service with Python, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/backupguardian-1
cd backupguardian-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
