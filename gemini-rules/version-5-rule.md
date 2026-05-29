# Version 5 Rules — Production-Ready (Observability & CI/CD)

> **Scope:** Wraps the complete system from Versions 1–4 in production-grade operational infrastructure.
> **Goal:** Make the system deployable, monitorable, documented, and reviewable — fully satisfying all TOR deliverables.

---

## Rule 1 — The docker-compose.yml Must Orchestrate the Entire Stack with a Single Command

The final `docker-compose.yml` must bring up **all** required services — Spring Boot application, PostgreSQL, Redis, RabbitMQ/Kafka, Prometheus, and Grafana — with a single `docker-compose up` command. Each service must define health checks so that dependent services wait for their dependencies to be healthy before starting. The Spring Boot app must not start until PostgreSQL, Redis, and the message broker report healthy. Environment variables for secrets (database credentials, JWT keys) must be injected via a `.env` file — no secrets may be hardcoded in `docker-compose.yml`. This directly satisfies TOR Deliverable #6.

---

## Rule 2 — Every Business-Critical Operation Must Emit a Prometheus Metric and a Structured JSON Log

The following custom Prometheus metrics **must** be implemented using Micrometer: (1) `payment_processed_total` (counter, tagged by status: success/failure), (2) `payment_processing_duration_seconds` (histogram, for p95 latency tracking), (3) `wallet_balance_total` (gauge, for spot-checking total money in the system). All application logs must be output in structured JSON format (using Logback with `logstash-logback-encoder` or equivalent). Every log entry must include a `correlationId` field that is passed from the inbound HTTP `X-Correlation-ID` header through all downstream calls and message broker events.

---

## Rule 3 — The GitHub Actions CI/CD Pipeline Must Fully Gate the Main Branch

The GitHub Actions workflow must run automatically on every pull request targeting `main` and must execute in order: (1) compile and unit tests, (2) Testcontainers integration tests (the full suite from all versions), (3) code quality analysis (SonarQube or equivalent), and (4) Docker image build and push to Docker Hub (only on successful merge to `main`). The `main` branch must have branch protection rules enabled: no direct pushes, and all status checks must pass before a merge is allowed. A failing CI pipeline must block the merge — it is not advisory.

---

## Rule 4 — Grafana Dashboards Must Cover Both Infrastructure and FinTech Business Metrics

At least two Grafana dashboards must be delivered as exportable JSON templates: (1) an **Infrastructure Dashboard** covering CPU usage, memory utilization, JVM heap, database connection pool, and Redis memory, and (2) a **FinTech Business Dashboard** covering transaction throughput (payments per minute), payment success/failure rate, p95 API latency (sourced from the Prometheus histogram), and the count of messages in the DLQ. Dashboards must be auto-provisioned at startup via Grafana's provisioning configuration — a user must not need to manually import JSON files after `docker-compose up`.

---

## Rule 5 — All TOR Deliverables Must Be Explicitly Verified and Documented Before Version 5 Is Complete

Before Version 5 is marked done, a checklist must be completed confirming every TOR deliverable is satisfied:
- **README.md** — includes local setup instructions (`docker-compose up`) and Mermaid.js/Draw.io architectural diagrams.
- **ADRs** — a dedicated `/docs/adr/` directory with decision records explaining `BigDecimal`, PostgreSQL as source of truth, pessimistic locking choice, and broker selection.
- **Source Code** — branch protection rules active on the repository, all code version-controlled.
- **CI/CD** — GitHub Actions passing with Testcontainers, SonarQube, and Docker Hub publish verified.
- **Observability** — Prometheus scraping and Grafana dashboards operational with `docker-compose up`.
- **API Docs** — `springdoc-openapi` Swagger UI accessible at `/swagger-ui.html` with all endpoints documented including auth requirements.
- **Test Coverage** — Integration test coverage report showing **≥ 80% coverage**, with explicit test names highlighted for race-condition and `BigDecimal` precision scenarios.

No version 5 is "done" until every item above is checked and verifiable by a third party following only the README.
