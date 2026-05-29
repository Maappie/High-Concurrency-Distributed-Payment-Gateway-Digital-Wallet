This is an excellent decision. Integrating these production-grade concerns—especially financial precision, reconciliation, and event-driven processing—elevates this document from a strong academic capstone to a true enterprise-level architecture specification.

Here is the finalized, enterprise-ready version of your Terms of Reference, fully updated with all the advanced engineering principles.

---

## **Terms of Reference (TOR)**

**Project Title:** High-Concurrency Distributed Payment Gateway & Digital Wallet
**Document Version:** 3.0 (Enterprise-Ready Production Draft)

---

## **1. Project Background and Context**

In the rapidly evolving Financial Technology (FinTech) sector, system reliability, data integrity, and extreme precision are non-negotiable. The proposed system will serve as a robust backend infrastructure designed to manage digital wallets, process high-volume concurrent payments, execute currency conversions, and maintain a strict, immutable transaction ledger.

---

## **2. Project Objectives**

The primary objective of this project is to architect and implement a production-ready FinTech backend system that guarantees ACID compliance, zero data loss under heavy load, and complete system observability.

**Specific Goals:**

* **Prevent Double-Charging:** Implement an idempotency layer capable of handling high request volumes to mitigate duplicate transaction risks completely.
* **Guarantee Data Integrity:** Optimize database concurrency to prevent race conditions during simultaneous read/write operations on a single wallet balance.
* **Ensure Financial Precision:** Enforce strict programmatic rules for monetary calculations to prevent floating-point inaccuracies.
* **Establish Trust & Verification:** Create a tamper-proof audit trail and automated reconciliation jobs for regulatory compliance.
* **Ensure Operational Resilience:** Deploy automated pipelines, live monitoring, circuit breakers, and dead-letter queues to maintain high availability during partial system failures.

---

## **3. Scope of Work**

The system will encompass the following core domains:

### **3.1 In-Scope Functional Modules**

* **Wallet Management:** Account creation, balance retrieval, fund loading, and peer-to-peer (P2P) transfers.
* **Payment Gateway:** Processing of incoming payment requests, authorization, and capture/settlement routing.
* **Currency Conversion Engine:** Real-time or batch-updated exchange rate calculations applied during cross-currency transactions.
* **Ledger & Audit System:** An append-only historical record of all financial movements and system events.

### **3.2 Operational Infrastructure & Observability**

* **Continuous Integration/Continuous Deployment (CI/CD):** Automated pipelines to enforce code quality, run test suites, and containerize the application upon code commits.
* **System Observability:** Real-time telemetry monitoring, structured logging, and distributed tracing to track application health and business-specific metrics.

### **3.3 Out-of-Scope**

* Frontend User Interface (UI) development (Mobile/Web applications).
* Integration with external physical banking hardware (e.g., ATM networks, POS terminals).

---

## **4. Core Technical Requirements**

### **4.1 Architecture Pattern**

* **Clean/Hexagonal Architecture:** The system shall follow Clean Architecture principles to strictly separate domain logic, application services, and infrastructure adapters. External integrations (databases, caches, message brokers) must be decoupled from core business rules.

### **4.2 Financial Precision & Monetary Handling**

* **Strict Typing:** Floating-point types (`float`, `double`) must **never** be used for monetary calculations.
* **Fixed Precision:** All monetary values must utilize fixed-precision decimal types (e.g., `BigDecimal` in Java).
* **Standardization:** Currency rounding rules must follow ISO 4217 standards where applicable.

### **4.3 Idempotency Engine & State Management**

* **Unique Keys:** Every payment API endpoint must require a unique `Idempotency-Key` in the HTTP header.
* **Caching Strategy:** The system must cache the status of an idempotency key upon initial request. Subsequent requests with the same key within a configurable timeframe (e.g., 24 hours) must return the cached response.
* **Source of Truth Clarification:** Redis serves as a transient coordination/cache layer only. Financial state consistency remains strictly governed by PostgreSQL transactional guarantees.

### **4.4 Concurrency Control**

* **Pessimistic Locking:** Applied at the database level (e.g., `PESSIMISTIC_WRITE` via Spring Data JPA) for highly contested resources, such as wallet balances, to serialize transactions and prevent race conditions.
* **Optimistic Locking:** Utilized via `@Version` annotations for less critical entities where collisions are rare.

### **4.5 Failure Recovery & Resilience**

* **Transient Failures:** The system must support automatic retry mechanisms for transient network or cache failures.
* **Circuit Breakers:** Critical operations must implement circuit breaker patterns (e.g., Resilience4j) to prevent cascading failures across services.
* **Dead Letter Queues (DLQ):** Failed asynchronous jobs must be redirected to a DLQ for investigation and replay.
* **Rollbacks:** Database transactions must mathematically guarantee rollback behavior on application failure.

### **4.6 Event-Driven Processing**

* **Domain Events:** The system should publish domain events (e.g., `PaymentProcessed`, `WalletDebited`, `WalletCredited`) after successful transaction commits.
* **Asynchronous Messaging:** Message brokers (Kafka or RabbitMQ) must be used to decouple core ledgering from secondary tasks like notifications or analytics.

### **4.7 Reconciliation & Consistency Verification**

* **Automated Auditing:** Scheduled reconciliation jobs must programmatically compare active wallet balances against the sum of historical ledger entries.
* **Alerting:** Any imbalance or inconsistency must immediately trigger high-priority alerts.

### **4.8 Performance & Indexing Requirements**

* **Indexing:** Wallet lookup operations and idempotency checks must be heavily indexed for low-latency retrieval.
* **Querying:** Ledger queries must support pagination and time-range filtering.
* **Targets:** The system should target **p95 API latency** below 200ms and support horizontal scalability via stateless application instances.

---

## **5. Technology Stack**

| Component | Technology / Framework | Justification |
| --- | --- | --- |
| **Backend Framework** | Java 21, Spring Boot | Enterprise-grade stability, robust ecosystem, native Clean Architecture support. |
| **Data Access** | Spring Data JPA, Hibernate | Built-in concurrency tools and pessimistic locking abstraction. |
| **Security** | Spring Security, OAuth2 / JWT | Stateless API access control and authentication. |
| **Primary Database** | PostgreSQL | Authoritative source of truth, strict ACID compliance. |
| **Caching & Locking** | Redis | Transient coordination, idempotency keys, and rate-limiting counters. |
| **Messaging & Async** | RabbitMQ or Apache Kafka | Highly scalable event-driven architecture and DLQ management. |
| **Resilience** | Resilience4j | Implementation of Circuit Breakers and Retry policies. |
| **Testing Suite** | JUnit 5, Mockito, Testcontainers | Comprehensive unit testing and ephemeral Docker testing against real DBs. |
| **CI/CD Pipeline** | GitHub Actions | Native automated testing, building, and Docker image publishing. |
| **Metrics & Tracing** | Prometheus, OpenTelemetry | Time-series scraping and distributed request tracing. |
| **Data Visualization** | Grafana | Dashboards for hardware health and business FinTech metrics. |

---

## **6. Security and Compliance**

### **6.1 API Abuse Prevention**

* **Rate Limiting:** APIs must implement Redis-based distributed rate limiting to prevent brute-force attacks and transaction flooding.
* **Response Handling:** Excessive requests should trigger an HTTP `429 Too Many Requests` response.

### **6.2 Secrets & Configuration Management**

* **Environment Injection:** Sensitive configuration values must never be hardcoded. Secrets (database credentials, JWT signing keys) must be injected via environment variables or a dedicated secret management system.

### **6.3 Data Retention & Audit Policies**

* **Immutability:** The transaction ledger must be strictly append-only. Database permissions must restrict `UPDATE` and `DELETE` operations entirely.
* **Retention:** Audit logs and historical ledger records must remain immutable, queryable, and retained for a configurable period to support compliance investigations.
* **Encryption:** All data in transit must be encrypted via TLS 1.2+. Sensitive user data must be encrypted at rest within the database.

---

## **7. System Operational Workflows**

### **7.1 Standard Payment & Ledger Flow (The "Happy Path")**

1. **Request Initiation:** The client sends a `POST /api/v1/payments` request, including an `Idempotency-Key`.
2. **Idempotency Check:** The API Gateway queries Redis. Finding no record, it registers the key as `PENDING`.
3. **Database Transaction:** The service layer opens a new transaction.
4. **Pessimistic Lock:** The system queries the sender's wallet via `SELECT ... FOR UPDATE`, physically locking the row in PostgreSQL.
5. **Validation & Mutation:** The system validates funds using `BigDecimal`. The sender's balance is decremented; the receiver's is incremented.
6. **Audit Ledger:** An immutable record is `INSERT`ed into the append-only ledger.
7. **Commit & Release:** The database transaction commits, releasing the row-level lock.
8. **Event Publishing:** A `PaymentProcessed` domain event is published to the message broker.
9. **Idempotency Update:** Redis is updated to `SUCCESS`, caching the final HTTP response.
10. **Response:** HTTP `200 OK` is returned.

### **7.2 The Idempotency Flow (Mitigating Network Lag)**

1. **Duplicate Requests:** The user double-clicks "Pay". Requests A and B are dispatched milliseconds apart with the same key.
2. **Atomic Lock:** Both hit Redis. The system uses a `SETNX` command.
3. **Routing:** Redis grants the lock to Request A. Request B's `SETNX` fails.
4. **Interception:** If Request A is processing, Request B returns HTTP `409 Conflict`. If Request A finished, Request B retrieves the cached HTTP `200 OK` without touching PostgreSQL.

### **7.3 The Concurrency Flow (Preventing Race Conditions)**

1. **Scenario Trigger:** A user has **$100**. A subscription renewal (Thread A) and a manual transfer (Thread B) for **$100** trigger simultaneously.
2. **Lock Contention:** Both attempt `SELECT ... FOR UPDATE`.
3. **Serialization:** PostgreSQL grants the lock to Thread A. Thread B is physically blocked.
4. **Thread A Execution:** Thread A deducts **$100**, writes the ledger, and commits. The lock releases.
5. **Thread B Unblocked:** Thread B executes against the newly committed data.
6. **Validation Failure:** Thread B reads the new balance (**$0**), triggers an `InsufficientFundsException`, rolls back, and returns HTTP `400 Bad Request`.

---

## **8. Observability & Environments**

### **8.1 Distributed Tracing & Structured Logging**

* **Correlation IDs:** Every incoming API request must be stamped with a Correlation ID passed downstream to all logs and message queues for complete traceability.
* **Structured Logs:** All application logs must be output in JSON format for easy ingestion by log aggregation tools.

### **8.2 Deployment Environments**

* **Environment Separation:** Separate configurations must exist for Development, Staging, and Production deployments.
* **Pipeline Enforcement:** CI/CD pipelines must enforce environment-specific secrets and manual deployment approvals for Production.

---

## **9. Project Deliverables**

1. **System Documentation:** A stellar `README.md` including local setup instructions via `docker-compose up` and Mermaid.js/Draw.io architectural diagrams.
2. **Architectural Decision Records (ADRs):** A dedicated section breaking down the "why" behind the design choices (e.g., choosing `BigDecimal`, relying on PG for consistency vs Redis, pessimistic locking).
3. **Source Code:** Version-controlled repository with strict branch protection rules requiring passing status checks before merges.
4. **Automated CI/CD:** GitHub Actions workflows running JUnit/Testcontainers, SonarQube, and Docker Hub publishing.
5. **Observability Dashboards:** Grafana JSON templates connected to Prometheus for hardware utilization and FinTech metrics.
6. **Deployment Orchestration:** Complete `docker-compose.yml` for the Spring Boot app, PostgreSQL, Redis, Message Broker, Prometheus, and Grafana.
7. **API Contract (OpenAPI):** Endpoints must expose OpenAPI/Swagger documentation (`springdoc-openapi`) detailing request schemas and auth requirements.
8. **Automated Testing:** Integration test coverage report demonstrating at least **80% coverage**, specifically highlighting locked race-condition scenarios and decimal precision checks.