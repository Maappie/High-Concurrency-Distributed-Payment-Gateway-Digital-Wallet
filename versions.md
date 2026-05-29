Here is the iterative development roadmap broken down into five distinct, deployable milestones based on the finalized Terms of Reference. Each version will serve as a fully working system on its own, gradually introducing layers of architectural complexity so you can build the project without burning out.

### **Version 1: The MVP (Core Business Logic & Precision)**

**Goal:** Get the fundamental logic working perfectly without fancy infrastructure. Just a robust Spring Boot app and a relational database.

* 
**Focus:** The "Happy Path" for wallet creation and P2P transfers.


* 
**Database:** PostgreSQL.


* 
**Precision (Crucial):** Implement `BigDecimal` for all monetary calculations from day one. Do not skip this; retrofitting precision later requires rewriting your entire database schema and service layer.


* 
**Audit Trail:** Implement the basic, append-only transaction ledger.


* 
**Testing:** Basic JUnit 5 unit tests for your service layer.


* 
**Skip For Now:** Redis, Kafka, Docker, locking, and complex security.



---

### **Version 2: Data Integrity (The "Safe" System)**

**Goal:** Make the system mathematically bulletproof against race conditions so you never lose or duplicate money.

* 
**Focus:** Concurrency control and local idempotency.


* 
**Concurrency:** Implement Spring Data JPA Pessimistic Locking (`PESSIMISTIC_WRITE`) to serialize concurrent deductions on the same wallet.


* 
**Local Idempotency:** Require an `Idempotency-Key`. For now, just store and check it in PostgreSQL alongside the transaction rather than spinning up a separate cache.


* 
**Testing Upgrade:** Introduce **Testcontainers**. Write integration tests that fire multiple simultaneous threads at your API to prove your pessimistic locks hold up under pressure.



---

### **Version 3: The Distributed Layer (Speed & Resilience)**

**Goal:** Offload heavy lifting from the primary database to make the system scalable and resilient to network lag.

* 
**Focus:** Caching, distributed locks, and API protection.


* 
**Infrastructure:** Introduce **Redis**.


* 
**Idempotency Upgrade:** Move the idempotency checks to Redis using `SETNX` for atomic locking.


* 
**Abuse Prevention:** Implement Redis-based distributed rate limiting (returning HTTP 429 for abusers).


* 
**Resilience:** Add **Resilience4j** to implement retry mechanisms and circuit breakers for any external calls or database timeouts.



---

### **Version 4: Event-Driven Processing (The Enterprise Polish)**

**Goal:** Decouple your system so the core payment thread isn't slowed down by secondary tasks.

* 
**Focus:** Asynchronous messaging and background jobs.


* 
**Infrastructure:** Introduce **RabbitMQ or Apache Kafka**.


* 
**Domain Events:** After a successful PostgreSQL commit, publish events like `PaymentProcessed` to your message broker.


* 
**Reconciliation:** Build an asynchronous background worker that occasionally sweeps the database to verify that wallet balances match the sum of the ledger.


* 
**Failure Handling:** Set up a Dead Letter Queue (DLQ) for messages that fail to process.



---

### **Version 5: Production-Ready (Observability & CI/CD)**

**Goal:** Wrap the working system in day-two operational infrastructure so it is ready to be deployed, monitored, and reviewed by recruiters.

* 
**Focus:** DevOps, Telemetry, and Documentation.


* 
**Deployment:** Create the final `docker-compose.yml` that orchestrates your Spring app, Postgres, Redis, and message broker all at once.


* 
**Observability:** Integrate **Prometheus** and **Grafana** to track your custom business metrics (e.g., transaction throughput). Add correlation IDs for distributed tracing.


* 
**CI/CD:** Set up GitHub Actions to run your Testcontainers and push your final Docker image to Docker Hub.


* 
**API Docs:** Integrate `springdoc-openapi` for auto-generated Swagger documentation.