# Version 3 Rules — The Distributed Layer (Speed & Resilience)

> **Scope:** Builds on Version 2. Introduces Redis as the distributed cache/lock layer and Resilience4j for fault tolerance.
> **Goal:** Offload idempotency and rate limiting from PostgreSQL to Redis, and protect all external calls with circuit breakers.

---

## Rule 1 — Redis Is a Coordination Layer Only; PostgreSQL Remains the Source of Financial Truth

Redis must **never** be treated as the authoritative store for wallet balances or ledger records. Its sole responsibilities in Version 3 are: (1) idempotency key coordination via atomic `SETNX` operations, and (2) distributed rate limiting counters. If Redis becomes unavailable, the system must degrade gracefully — idempotency checks may fall back to the PostgreSQL table from Version 2 rather than rejecting all requests. No financial state may exist exclusively in Redis without a corresponding PostgreSQL record.

---

## Rule 2 — Idempotency Checks Must Use Atomic Redis SETNX Operations

The Redis-based idempotency check must be implemented using an atomic `SET key value NX EX <ttl>` command (or equivalent via Spring Data Redis `RedisTemplate`). This guarantees that only one concurrent request can "win" the lock for a given key. A key that exists but is `PENDING` (meaning the original request is still processing) must return HTTP `409 Conflict` immediately. A key that is `SUCCESS` must return the cached HTTP response without touching PostgreSQL. The TTL for idempotency keys must be configurable via `application.properties` (defaulting to 24 hours per the TOR).

---

## Rule 3 — All APIs Must Enforce Redis-Based Distributed Rate Limiting

Every inbound API request must pass through a rate-limiting filter before hitting the business logic. The rate limiter must use Redis to maintain sliding-window or token-bucket counters per client identifier (e.g., IP address or authenticated user ID). Requests exceeding the configured threshold must receive an HTTP `429 Too Many Requests` response with a `Retry-After` header. The rate limit thresholds must be configurable via `application.properties`, not hardcoded. This protects against brute-force attacks and transaction flooding as required by TOR Section 6.1.

---

## Rule 4 — Resilience4j Circuit Breakers and Retry Policies Must Wrap All External Calls

Any operation that calls an external dependency — including Redis operations, database calls susceptible to timeout, and future external service calls — must be wrapped in a Resilience4j `CircuitBreaker`. Transient failures (e.g., Redis connection timeouts) must additionally be wrapped in a Resilience4j `Retry` policy with exponential backoff. Circuit breaker and retry configurations (failure rate threshold, wait duration, retry attempts) must be externalized in `application.yml`. A tripped circuit breaker must log a structured warning and, where applicable, trigger a graceful fallback behavior.

---

## Rule 5 — All New Infrastructure Must Be Covered by Integration Tests Using Testcontainers

Redis must be provisioned as a Testcontainers container for all integration tests in Version 3 — no mocking of Redis behavior in integration test scope. The following scenarios **must** have passing integration tests: (1) concurrent requests with the same idempotency key — only one payment executes, (2) rate limit threshold breach — HTTP `429` is returned on the (N+1)th request, and (3) Redis unavailability simulation — system falls back gracefully without data corruption. The full Testcontainers test suite from Version 2 must continue to pass without modification.
