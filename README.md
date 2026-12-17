# YourBank: Digital Banking Backend

A backend that simulates core banking operations: authentication, accounts and fund transfers. This is a learning project and does not handle real money.

> **Status:** In development

## Progress

- [ ] Project setup, PostgreSQL and Flyway
- [ ] User registration and login (JWT)
- [ ] Account creation and ownership checks
- [ ] Deposit and withdrawal
- [ ] Fund transfer in a single database transaction
- [ ] Transaction history with pagination
- [ ] Unit and integration tests

**Planned later:** double-entry ledger, idempotency keys, concurrency control, fraud rules, Kafka notifications.

## Tech Stack

Java 25, Spring Boot, Spring Security, PostgreSQL, Flyway, Maven

## Architecture

Planned as microservices: API gateway, account, transaction, payment,
fraud detection and notification services. Development starts with the
account and transaction services; the others are not implemented yet.

```mermaid
flowchart LR
  Client --> Security[JWT security filter]
  Security --> Controller --> Service --> Repository --> DB[(PostgreSQL)]
```

## Run Locally

Requirements: JDK 25 and PostgreSQL.

```bash
git clone https://github.com/deb-argha/yourbank.git
cd yourbank

export DB_URL=jdbc:postgresql://localhost:5432/yourbank
export DB_USERNAME=<username>
export DB_PASSWORD=<password>
export JWT_SECRET=<random-string-of-32-or-more-characters>

**Setup steps are coming soon.**
```

## API

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Register | Planned |
| POST | `/api/v1/auth/login` | Log in | Planned |
| POST | `/api/v1/accounts` | Create account | Planned |
| POST | `/api/v1/transfers` | Transfer funds | Planned |

## Design Decisions

- Money uses `BigDecimal` and `NUMERIC`, never floating point.
- Users can access only their own accounts.

## Tests


## Documentation

[Project plan](docs/YourBank_Project_Plan.md)