# DailySpend

**Full-Stack Personal Finance, Peer Debt Ledger & Recurring Expense Tracker**

[![Java 17](https://img.shields.io/badge/Java-17-B07219?style=flat&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot 3.5.10](https://img.shields.io/badge/Spring%20Boot-3.5.10-0F766E?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular 17.3](https://img.shields.io/badge/Angular-17.3-C3002F?style=flat&logo=angular&logoColor=white)](https://angular.dev/)
[![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Flyway 10.20](https://img.shields.io/badge/Flyway-10.20-CC0200?style=flat&logo=flyway&logoColor=white)](https://flywaydb.org/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Deployment: Local](https://img.shields.io/badge/Deployment-Local-475569?style=flat)](#local-setup)

[Overview](#overview) · [Screenshots](#screenshots) · [Architecture](#architecture) · [Local Setup](#local-setup) · [API Reference](#api-reference) · [Project Structure](#project-structure)

---

## Overview

DailySpend is a personal finance web application built with **Spring Boot 3.5.10**, **PostgreSQL 16**, **Flyway**, and **Angular 17**. It unifies daily expense/income recording, multi-account balance management, peer-to-peer lending ledgers, bill splitting, recurring schedules, and trend analytics under stateless JWT authentication.

### Key Capabilities

- **Multi-Account Management**: Track Cash, Bank, and Credit accounts with optimistic locking (`@Version`) and soft deletion.
- **Typed Transaction Ledger**: Record `Expense`, `Income`, `Money Given`, `Money Taken`, and `Batch` transactions with filtering and pagination.
- **People Ledger & UPI Payloads**: Monitor net balances owed to/from each contact and generate UPI QR payloads (`/api/v1/people/{id}/qr-payload`).
- **Bill Splitter & Recurring Schedules**: Split shared expenses across contacts and automate recurring transactions with pause/resume lifecycle controls.
- **Reports & Visual Analytics**: Monthly summaries, category breakdowns, people reports, and net cash-flow analytics powered by ApexCharts and Chart.js.
- **Versioned Database Migrations**: All schema changes are enforced via 13 immutable Flyway migrations (`V1`–`V13`) with Hibernate `ddl-auto: validate`.

---

## Screenshots

| Dashboard | Transactions |
| --- | --- |
| ![Dashboard](docs/Screenshots/dashboard.png) | ![Transactions](docs/Screenshots/transaction.png) |
| **People Ledger** | **Reports & Analytics** |
| ![People](docs/Screenshots/people.png) | ![Reports](docs/Screenshots/reports.png) |

---

## Architecture

```mermaid
flowchart LR
    UI["Angular 17 SPA (:4200)"] -->|JWT Bearer + REST| API["Spring Boot 3.5.10 API (:8080)"]
    API --> SEC["Spring Security + jjwt"]
    API --> JPA["Spring Data JPA (validate)"]
    FLY["Flyway Migrations (V1-V13)"] --> DB[("PostgreSQL 16 (:5432)")]
    JPA --> DB
```

Additional engineering notes are available in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/RULES.md](docs/RULES.md).

---

## Tech Stack

| Layer | Technology | Version / Notes |
| --- | --- | --- |
| Backend Runtime | Java & Spring Boot | Java 17, Spring Boot `3.5.10`, Maven Wrapper |
| Security | Spring Security & `jjwt` | Stateless JWT (`0.11.5`) |
| Persistence | PostgreSQL, Spring Data JPA, Flyway | PostgreSQL 16, Flyway `10.20.1` (`V1`–`V13`) |
| Frontend | Angular & Angular Material | Angular `17.3.0`, Material `17.3.10`, SCSS |
| Visualization & QR | ApexCharts, Chart.js, QRCode | `apexcharts 3.44`, `chart.js 4.5`, `qrcode 1.5` |
| Containerization | Docker & Docker Compose | Multi-stage JDK 17/JRE 17 backend + `postgres:16-alpine` |

---

## Local Setup

### Prerequisites

- **Docker Desktop** (for containerized backend + PostgreSQL), or **Java 17+**, **PostgreSQL 14+**, and **Node.js 18+** for manual execution.

### Option A: Docker Compose (Backend + PostgreSQL) + Local Frontend

1. **Clone the repository and configure environment variables:**
   ```bash
   git clone https://github.com/ishashirsath/Dailyspend.git
   cd Dailyspend
   cp .env.example .env
   ```
   Update `DATABASE_PASSWORD` and `JWT_SECRET` inside `.env` (never commit `.env`).

2. **Start PostgreSQL and the Spring Boot backend:**
   ```bash
   docker compose up --build
   ```
   The backend starts on `http://localhost:8080` once PostgreSQL (`5432`) passes its healthcheck and Flyway applies migrations `V1`–`V13`.

3. **Start the Angular frontend in a separate terminal:**
   ```bash
   cd dailyspend-frontend
   npm install
   npm start
   ```
   Open `http://localhost:4200`.

### Option B: Manual Local Execution (Without Docker)

1. Create PostgreSQL database `dailyspend`:
   ```sql
   CREATE DATABASE dailyspend;
   ```

2. Create `dailyspend-backend/src/main/resources/application-local.yml` (gitignored):
   ```yaml
   spring:
     datasource:
       url: jdbc:postgresql://localhost:5432/dailyspend
       username: your_postgres_username
       password: your_postgres_password

   jwt:
     secret: replace_with_at_least_32_char_secret_key
     expiration: 864000000
   ```

3. Run the backend and frontend in separate terminals:
   ```bash
   # Terminal 1 — Backend (:8080)
   cd dailyspend-backend
   ./mvnw spring-boot:run -Dspring-boot.run.profiles=local
   # On Windows PowerShell / CMD: .\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=local

   # Terminal 2 — Frontend (:4200)
   cd dailyspend-frontend
   npm install
   npm start
   ```

---

## API Reference

All routes except `/api/auth/**` require `Authorization: Bearer <token>`.

| Controller | Method & Endpoint | Purpose |
| --- | --- | --- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login` | Account registration and JWT issuance |
| Profile | `GET /api/v1/profile`, `PATCH /api/v1/profile` | Fetch and update user profile settings |
| Accounts | `GET/POST /api/v1/accounts`, `GET /api/v1/accounts/{id}/balance`, `DELETE /api/v1/accounts/{id}` | Financial account management and balances |
| Categories | `GET/POST /api/v1/categories`, `PUT/DELETE /api/v1/categories/{id}` | Global and custom category management |
| Transactions | `GET/POST/PUT/DELETE /api/v1/transactions`, `POST .../expense`, `.../income`, `.../money-given`, `.../money-taken`, `.../batch`, `GET .../filter` | Transaction recording, batch entries, and filtered pagination |
| People | `GET/POST /api/v1/people`, `GET .../with-balances`, `GET .../{id}/transactions`, `GET .../{id}/qr-payload` | Contact balances, shared ledger history, and UPI QR payloads |
| Schedules | `GET/POST /api/v1/recurring-transactions`, `PATCH .../{id}/status`, `DELETE .../{id}` | Recurring transaction rules and status toggles |
| Reports | `GET /api/v1/reports/monthly`, `/categories`, `/people`, `/people/{personId}`, `/summary` | Aggregated period, category, and contact reports |
| Analytics | `GET /api/v1/analytics/income`, `/expense`, `/net` | Time-series income, expense, and net flow metrics |

---

## Project Structure

```text
Dailyspend/
├── dailyspend-backend/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/dailyspend/   # controller, service, repository, entity, dto, config, exception, util
│       └── resources/
│           ├── application.yaml
│           └── db/migration/              # Flyway SQL scripts (V1–V13)
├── dailyspend-frontend/
│   ├── package.json
│   └── src/app/                           # core, layout, models, shared, features (dashboard, transactions, people, reports, accounts, split, schedules, settings)
├── docs/
│   ├── ARCHITECTURE.md
│   ├── RULES.md
│   └── Screenshots/                       # dashboard.png, transaction.png, people.png, reports.png
├── docker-compose.yml
├── .env.example
└── LICENSE
```

---

Maintained by [Isha Shirsath](https://github.com/ishashirsath) · [Repository](https://github.com/ishashirsath/Dailyspend) · [MIT License](LICENSE)
