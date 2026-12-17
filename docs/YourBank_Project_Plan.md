# YourBank — Digital Banking Backend
## Project Planning & Technical Specification

**Project name:** YourBank  
**Project type:** Backend engineering / digital banking simulation  
**Status:** Planning and MVP development  
**Primary stack:** Java 25, Spring Boot, PostgreSQL, Spring Security, JWT  
**Repository:** `https://github.com/<YOUR_GITHUB_USERNAME>/yourbank`

---

## 1. Project Overview

YourBank is a production-inspired digital banking backend designed to simulate core banking operations and explore the engineering challenges behind reliable financial systems.

The project will provide REST APIs for user authentication, bank account management, deposits, withdrawals, fund transfers, transaction history and account statements. Beyond basic CRUD functionality, the long-term goal is to implement reliable financial record-keeping, concurrency protection, fraud checks, asynchronous event processing and operational monitoring.

YourBank is an educational simulation. It is not a real banking platform and will not connect to real bank accounts or process real customer funds.

### 1.1 Project goals

- Build a well-structured Java and Spring Boot backend.
- Design secure authentication and authorization.
- Implement correct and auditable money movement.
- Protect financial operations against duplicate requests and concurrent updates.
- Practice database design, testing and API documentation.
- Gradually introduce Redis, Kafka and distributed-system patterns where they solve real problems.
- Produce a clean, well-documented GitHub project that can be explained confidently in technical interviews.

### 1.2 Engineering principles

1. Correctness before complexity.
2. Financial records must be auditable.
3. Never use floating-point types for money.
4. Validate and authorize every sensitive operation.
5. Prefer database-enforced invariants where possible.
6. Test failure cases, not only successful requests.
7. Introduce microservices only when there is a clear architectural reason.
8. Clearly distinguish implemented functionality from planned functionality.

---

## 2. Product Scope

### 2.1 User and identity management

**Planned capabilities**
- User registration.
- Secure password hashing using BCrypt or an appropriate Spring Security password encoder.
- Login and token-based authentication.
- JWT access-token validation.
- Role-based authorization, initially with roles such as `CUSTOMER` and `ADMIN`.
- View and update permitted profile information.
- Account/session security improvements in a later phase.

### 2.2 Bank account management

**Planned capabilities**
- Create a simulated bank account for an authenticated user.
- Generate a unique account number or public account identifier.
- Support account types such as savings and current accounts, if needed.
- Retrieve accounts belonging to the authenticated user.
- View account details and balance.
- Activate, freeze or close accounts through authorized workflows.
- Prevent unauthorized access to another user's account.

### 2.3 Deposits and withdrawals

**Planned capabilities**
- Deposit simulated funds into an account.
- Withdraw funds when sufficient available balance exists.
- Validate positive amounts and supported currency.
- Record every operation in the transaction history and ledger.
- Reject operations on inactive or frozen accounts.
- Apply transaction limits in a later phase.

Deposits are simulated within the application. They do not represent real payment or cash settlement.

### 2.4 Fund transfers

**Planned capabilities**
- Transfer funds between eligible YourBank accounts.
- Validate sender, recipient, amount and account status.
- Prevent self-transfer where the business rules require it.
- Check available funds before completing a transfer.
- Record debit and credit sides of the transfer.
- Maintain a clear transaction status and reference.
- Return useful results for successful, rejected and failed requests.

### 2.5 Beneficiary management

**Planned capabilities**
- Add and list saved beneficiaries.
- Associate beneficiaries with the authenticated user.
- Validate beneficiary details.
- Prevent users from managing another user's beneficiaries.
- Add beneficiary verification or cooling-off rules as a later enhancement.

### 2.6 Transaction history and statements

**Planned capabilities**
- List transactions for an account the user is authorized to access.
- Filter by date range, type and status.
- Support pagination and sorting.
- Retrieve transaction details by reference.
- Generate downloadable account statements in a later phase.
- Preserve historical records rather than editing completed financial entries.

### 2.7 Notifications

**Planned capabilities**
- Notify users about completed or rejected transactions.
- Use asynchronous events for notification delivery in the advanced phase.
- Track notification status and retry failed delivery attempts.
- Use a development mail provider or console logging initially; do not require a paid provider for local development.

---

## 3. Core Financial Engineering

These capabilities distinguish YourBank from a basic CRUD banking demo.

### 3.1 Double-entry ledger

The ledger will record the accounting impact of financial operations.

For a simple transfer of ₹1,000 between two customer accounts:

| Account | Entry type | Amount |
|---|---|---:|
| Sender | Debit | ₹1,000 |
| Recipient | Credit | ₹1,000 |

For each balanced transfer, total debits must equal total credits. The ledger is the auditable record of financial movements; an account balance may be maintained as a carefully controlled projection or cached value.

**Design rules**
- Store amounts using PostgreSQL `NUMERIC` and Java `BigDecimal`.
- Do not use `float` or `double` for money.
- Ledger entries for completed operations should be immutable.
- Correct mistakes through explicit reversal entries, not by silently editing history.
- Define currency and rounding rules explicitly.

### 3.2 Idempotency

A client may retry a request after a timeout or send the same request twice. YourBank should not execute the same financial operation more than once.

**Planned approach**
- Accept an `Idempotency-Key` on eligible mutation endpoints.
- Persist the key, authenticated user or scope, request fingerprint, processing state and response reference.
- Enforce uniqueness in the database.
- Return the original outcome for a legitimate retry.
- Reject reuse of the same key with a materially different request body.

### 3.3 Concurrency control

Concurrent withdrawals or transfers must not spend the same funds twice.

**Planned approach**
- Use explicit database transaction boundaries.
- Evaluate PostgreSQL row-level locking, such as `SELECT ... FOR UPDATE`, for balance-changing operations.
- Lock accounts in a consistent order when more than one account is involved to reduce deadlock risk.
- Consider optimistic locking where appropriate.
- Add integration tests that execute competing requests concurrently.

### 3.4 Atomicity and failure handling

For the initial modular monolith, related balance and ledger updates should be committed in one database transaction. If a required step fails, the database transaction should roll back.

When functionality is later distributed across services, a single local database transaction cannot make all services atomic. That phase will explore the transactional outbox and Saga patterns, including explicit compensating actions where appropriate.

---

## 4. Target Architecture

### 4.1 Initial architecture: modular monolith

The first implementation will be a single Spring Boot application with clear feature boundaries. This keeps development and deployment manageable while preserving separation of responsibilities.

**Logical modules**
- Identity: users, credentials, roles and authentication.
- Account: account lifecycle and account queries.
- Transaction: deposits, withdrawals and transfers.
- Ledger: immutable debit and credit records.
- Beneficiary: saved recipient management.
- Fraud: transaction risk rules and verification decisions.
- Notification: notification creation and delivery.
- Common: shared configuration, errors, validation and response conventions.
- Infrastructure: database, Redis and Kafka integration as they are introduced.

### 4.2 Future distributed architecture

After the modular application is stable and tested, selected modules may be extracted into independent services.

Potential services:
- API Gateway
- Identity Service
- Account Service
- Transaction Service
- Ledger Service
- Fraud Detection Service
- Notification Service

Service extraction is a future architectural option, not an MVP requirement. It will require explicit decisions about service ownership, data boundaries, event contracts, consistency, retries, observability and deployment.

### 4.3 High-level request flow

1. A client sends an authenticated request to YourBank.
2. Security filters validate the access token.
3. The relevant controller validates the request shape.
4. The application service enforces business rules.
5. The database transaction applies the required account and ledger changes.
6. The API returns a stable response and transaction reference.
7. In the advanced architecture, an outbox event is published for downstream consumers such as notifications and fraud analytics.

---

## 5. Technology Stack

| Area | Technology | Planned use |
|---|---|---|
| Language | Java 25 | Backend implementation |
| Framework | Spring Boot | REST API and application services |
| Security | Spring Security | Authentication and authorization |
| Token format | JWT | Stateless access-token validation |
| Database | PostgreSQL | Persistent application and financial data |
| Persistence | Spring Data JPA / Hibernate | ORM and repository layer |
| Migrations | Flyway | Version-controlled database schema |
| Build | Maven | Build and dependency management |
| API documentation | SpringDoc / OpenAPI | Interactive API documentation |
| Testing | JUnit 5, Mockito | Unit and service tests |
| Integration testing | Testcontainers | Tests with real PostgreSQL and later dependencies |
| API testing | Postman | Manual endpoint verification |
| Cache / temporary data | Redis | Later caching, OTP and rate limiting |
| Messaging | Apache Kafka | Later asynchronous event processing |
| Containers | Docker, Docker Compose | Reproducible development environment |
| CI | GitHub Actions | Automated build and test workflow |
| Monitoring | Actuator, Prometheus, Grafana | Later health and metrics visibility |

The stack is a target plan. The README and resume must identify which technologies are actually implemented at any given time.

---

## 6. Initial Database Plan

The schema will evolve through Flyway migrations. The following is a conceptual starting point; exact columns, constraints and relationships will be finalized during implementation.

| Table | Responsibility |
|---|---|
| `users` | User identity and password hash |
| `roles` / `user_roles` | Authorization roles |
| `accounts` | Account number, owner, type and status |
| `account_balances` | Controlled balance projection, if separated from account data |
| `transactions` | Business-level transaction and status |
| `ledger_entries` | Immutable debit and credit records |
| `idempotency_records` | Duplicate-request protection |
| `beneficiaries` | Saved recipients |
| `audit_logs` | Security-sensitive and administrative actions |
| `fraud_events` | Later risk decisions and signals |
| `notifications` | Later notification records |
| `outbox_events` | Later reliable event publication |

**Database requirements**
- Use foreign keys and appropriate unique constraints.
- Add indexes for common account, transaction and reference lookups.
- Store timestamps consistently, preferably in UTC.
- Use `NUMERIC` for monetary values.
- Define supported currency and precision.
- Avoid exposing internal database identifiers unnecessarily.
- Protect password hashes and other sensitive data.
- Define retention and audit requirements for the simulation.

---

## 7. Initial REST API Plan

All endpoints will use a versioned prefix such as `/api/v1`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/users/me` | Retrieve current user's profile |
| POST | `/accounts` | Create an account |
| GET | `/accounts/me` | List current user's accounts |
| GET | `/accounts/{accountId}` | Retrieve an authorized account |
| GET | `/accounts/{accountId}/balance` | Retrieve balance |
| POST | `/accounts/{accountId}/deposit` | Simulate a deposit |
| POST | `/accounts/{accountId}/withdraw` | Withdraw funds |
| POST | `/transfers` | Transfer between accounts |
| GET | `/transactions` | List authorized transaction history |
| GET | `/transactions/{transactionId}` | Retrieve transaction details |
| GET | `/accounts/{accountId}/statement` | Later statement export |
| POST | `/beneficiaries` | Add a beneficiary |
| GET | `/beneficiaries` | List beneficiaries |

**API conventions**
- Validate request DTOs using Bean Validation.
- Use consistent response and error formats.
- Use appropriate HTTP status codes.
- Paginate potentially large result sets.
- Enforce object-level authorization.
- Never trust a user ID supplied by the client to determine ownership.
- Document request and response examples in OpenAPI.

---

## 8. MVP Scope — Build This First

The MVP is the first demonstrable, working version. It should be small enough to finish quickly but substantial enough to show real backend skills.

### MVP features

**MVP 1 — Project foundation**
- Create the Spring Boot Maven project.
- Configure PostgreSQL.
- Configure Flyway migrations.
- Establish package structure.
- Add common exception handling and response conventions.
- Add configuration through environment variables.

**MVP 2 — Authentication**
- User registration.
- Password hashing.
- Login.
- JWT authentication.
- Protected endpoints.
- Basic customer/administrator authorization.

**MVP 3 — Accounts**
- Create an account.
- List the authenticated user's accounts.
- Retrieve account details.
- Retrieve balance.
- Enforce account ownership and account status.

**MVP 4 — Basic financial operations**
- Simulated deposit.
- Withdrawal with insufficient-funds validation.
- Transfer between two YourBank accounts.
- Database transaction boundaries for balance changes.
- Transaction reference and status.
- Transaction history with pagination.

**MVP 5 — Quality and presentation**
- DTOs and request validation.
- Global exception handling.
- Unit tests for business rules.
- Integration tests for database-backed operations.
- Postman collection.
- OpenAPI / Swagger documentation.
- Useful README with setup instructions.
- Docker Compose for local PostgreSQL, if time permits.

### MVP acceptance criteria

The MVP is ready to demonstrate when:
- A user can register and log in.
- An unauthenticated user cannot access protected account APIs.
- A user cannot access another user's account.
- A user can create and view an account.
- Deposits and withdrawals validate their amounts and account status.
- A transfer updates both sides consistently.
- An insufficient-funds transfer is rejected without partial financial updates.
- Transaction history reflects completed operations.
- Core business rules have automated tests.
- Another developer can run the project using the README.

**MVP non-goals**
- Real-money transfers.
- Real bank or payment-gateway integration.
- Full microservices deployment.
- Kafka-based workflows.
- Production-grade fraud machine learning.
- Mobile or frontend application.
- Regulatory certification or claims of production banking compliance.

---

## 9. Advanced Development Roadmap

### Phase 1 — Resume-ready MVP
**Objective:** Deliver a working and demonstrable backend.

- Spring Boot and PostgreSQL setup.
- Flyway schema migrations.
- Registration, login and JWT security.
- Account management.
- Deposit, withdrawal and transfer.
- Transaction history.
- Validation, exception handling and initial tests.
- README, Postman collection and OpenAPI.

**Deliverable:** A functional modular banking backend.

### Phase 2 — Financial correctness and reliability
**Objective:** Make money movement robust.

- Double-entry ledger.
- Idempotency keys.
- Concurrency control and locking.
- Immutable ledger entries and reversal workflow.
- Audit logging.
- Transaction limits.
- Strong integration and concurrency tests.
- Statement generation.

**Deliverable:** A transaction engine with documented financial invariants and tested failure handling.

### Phase 3 — Fraud detection and verification
**Objective:** Add risk-aware transaction workflows.

- Configurable rule-based fraud detection.
- Risk scoring based on transaction signals.
- Suspicious transaction flags.
- Additional verification for selected high-risk operations.
- OTP lifecycle and expiry using Redis.
- Rate limiting and abuse controls.
- Administrative review workflow.

**Deliverable:** An explainable, testable fraud-rule module. This is not a claim of a production fraud detection system.

### Phase 4 — Event-driven processing
**Objective:** Introduce asynchronous workflows safely.

- Apache Kafka integration.
- Transactional outbox pattern.
- Event contracts and versioning.
- Notification consumers.
- Retry and dead-letter handling.
- Duplicate event handling and consumer idempotency.
- Observability for event processing.
- Saga orchestration if a genuinely distributed workflow requires it.

**Deliverable:** Reliable event-driven processing with documented delivery and failure semantics.

### Phase 5 — Production-inspired operations
**Objective:** Improve deployability and operational visibility.

- Docker images and Docker Compose.
- GitHub Actions CI pipeline.
- Environment-specific configuration.
- Health checks and metrics.
- Prometheus and Grafana dashboards.
- Structured logging and correlation IDs.
- Distributed tracing if multiple services are extracted.
- Deployment documentation and a public demo environment if feasible.

**Deliverable:** A reproducible, observable deployment.

### Phase 6 — Microservices evolution
**Objective:** Explore independent service ownership and deployment.

- Define bounded contexts and service contracts.
- Extract selected modules only when justified.
- Introduce an API Gateway if needed.
- Define service-specific data ownership.
- Implement inter-service event contracts.
- Handle eventual consistency and distributed failures.
- Add tracing, service health and deployment orchestration.

**Deliverable:** A documented microservices evolution, supported by measurable architectural reasons.

---

## 10. Testing Strategy

Testing is essential because financial bugs can invalidate the entire project.

### Unit tests
- Amount validation.
- Insufficient-funds rules.
- Account status checks.
- Transfer business rules.
- Ledger balancing rules.
- Fraud-rule evaluation.
- Authorization decisions.

### Integration tests
- Registration and login flow.
- Database persistence.
- Deposit and withdrawal.
- Successful transfer.
- Rollback after a failed operation.
- Idempotent retry.
- Account ownership enforcement.

### Concurrency tests
- Two withdrawals competing for the same balance.
- Two transfers from the same account.
- Duplicate requests arriving simultaneously.
- Lock ordering and deadlock handling where relevant.

### Later distributed-system tests
- Kafka consumer retries.
- Duplicate event delivery.
- Outbox publication recovery.
- Notification failure and retry.
- Compensation behavior in distributed workflows.

---

## 11. Security and Safety Requirements

- Hash passwords using a suitable password encoder.
- Keep secrets out of source control.
- Use environment variables or a secrets manager for credentials.
- Validate JWT signature, issuer, expiry and relevant claims.
- Apply authorization at the resource and operation level.
- Validate all client-supplied amounts and identifiers.
- Protect against duplicate financial requests.
- Apply rate limiting to sensitive endpoints.
- Avoid logging passwords, tokens, OTPs or sensitive personal information.
- Use HTTPS in deployed environments.
- Keep dependencies updated and scan for known vulnerabilities.

YourBank is a learning project and must not be presented as a certified or production-ready banking system.

---

## 12. GitHub Repository Plan

Suggested repository structure:

```text
yourbank/
├── src/
│   ├── main/
│   │   ├── java/com/yourbank/
│   │   │   ├── common/
│   │   │   ├── identity/
│   │   │   ├── account/
│   │   │   ├── transaction/
│   │   │   ├── ledger/
│   │   │   ├── beneficiary/
│   │   │   ├── fraud/
│   │   │   ├── notification/
│   │   │   └── infrastructure/
│   │   └── resources/
│   │       ├── application.yml
│   │       └── db/migration/
│   └── test/
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   └── decisions/
├── postman/
├── docker/
├── .github/workflows/
├── docker-compose.yml
├── Dockerfile
├── pom.xml
└── README.md
```

The exact package and deployment structure may evolve as the project grows.

### Suggested commit style

Use small, meaningful commits that reflect actual completed work.

Examples:
- `chore: initialize Spring Boot project`
- `docs: add YourBank project plan`
- `feat: add user registration`
- `feat: implement JWT authentication`
- `feat: add account creation API`
- `feat: implement transactional fund transfer`
- `test: cover insufficient funds scenarios`
- `docs: add transfer API examples`

Do not create commits merely to increase contribution counts. Each commit should represent a useful change.

---

## 13. Resume Strategy

The project may be listed while in progress, provided the description accurately reflects its current state.

### Early-stage resume description

**YourBank — Digital Banking Backend (In Progress)**  
*Java, Spring Boot, PostgreSQL*

- Developing a digital banking backend with REST APIs for user authentication, account management and financial operations.
- Designing secure fund-transfer workflows with a focus on database consistency, validation and transaction integrity.
- Planning an auditable double-entry ledger and reliable transaction processing architecture.

Only retain bullets that accurately describe work already started or demonstrably designed. Replace planning language with implementation achievements as features are completed.

### Stronger description after the relevant features exist

- Implemented JWT-based authentication and role-based access control using Spring Security.
- Built account and fund-transfer APIs with PostgreSQL-backed transactional operations.
- Implemented double-entry ledger accounting and idempotency to protect financial operations against duplicate requests.
- Added concurrency controls and integration tests for competing balance updates.

Do not claim any feature until it is implemented and can be explained.

---

## 14. Project Milestones and Definition of Done

| Milestone | Completion evidence |
|---|---|
| Repository foundation | Public repository, README, build succeeds |
| Database foundation | PostgreSQL connection and Flyway migrations work |
| Authentication | Registration/login and protected endpoint tests pass |
| Account management | Ownership and account lifecycle tests pass |
| Financial MVP | Deposit, withdrawal and transfer tests pass |
| Ledger | Debit/credit balancing and reversal tests pass |
| Reliability | Idempotency and concurrency tests pass |
| Event processing | Outbox and Kafka recovery tests pass |
| Operations | CI, containers, health checks and metrics work |
| Architecture evolution | Service boundaries and trade-offs documented |

A milestone is complete when the feature works, tests pass, documentation is updated and the GitHub repository reflects the implementation.

---

## 15. Immediate Action Plan

Start with these tasks, in order:

1. Create a public GitHub repository named `yourbank`.
2. Add this planning document under `docs/PROJECT_PLAN.md`.
3. Generate the Spring Boot Maven project.
4. Configure PostgreSQL and Flyway.
5. Establish the initial package structure.
6. Implement user registration and password hashing.
7. Implement JWT authentication.
8. Test the authentication flow using Postman.
9. Add the first working API examples to the README.
10. Continue with account management and financial operations.

### First release target

The first release should demonstrate a working, secured banking backend with account management and basic fund transfers. Advanced features should be added incrementally rather than being advertised as complete from the beginning.

---

## 16. Success Criteria

YourBank will be a strong portfolio project when a reviewer can:

- Clone and run it using clear instructions.
- Understand the architecture from the documentation.
- Explore working APIs through OpenAPI or Postman.
- Inspect meaningful tests for critical financial behavior.
- Follow the Git history and see genuine development progress.
- Understand why the project uses its chosen technologies.
- Ask about concurrency, idempotency, ledger design and failure handling and receive technically sound explanations.

**The final objective is not to build the largest banking application. It is to build a backend whose important engineering decisions are correct, tested, documented and explainable.**
