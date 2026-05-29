# Version 2 Rules — Data Integrity (The "Safe" System)

> **Scope:** Builds directly on Version 1. Introduces pessimistic locking and local idempotency backed by PostgreSQL.
> **Goal:** Make the system mathematically bulletproof against race conditions and duplicate transactions.

---

## Rule 1 — Pessimistic Locking Is the Only Accepted Strategy for Wallet Mutations

Whenever a wallet balance is read with the intent to modify it (debit or credit), the query **must** use `PESSIMISTIC_WRITE` locking via Spring Data JPA (i.e., `@Lock(LockModeType.PESSIMISTIC_WRITE)`). Reading a wallet balance without this lock for any write-path operation is a critical bug, not a minor issue. Optimistic locking (`@Version`) may be used on non-critical, low-contention entities, but it is **forbidden** as a substitute for pessimistic locking on wallet balance rows.

---

## Rule 2 — Every Mutating API Endpoint Must Require and Validate an Idempotency-Key Header

The `POST /api/v1/payments` endpoint (and any other state-mutating endpoint) must reject requests that do not include an `Idempotency-Key` HTTP header with an HTTP `400 Bad Request`. In Version 2, the idempotency record (key + status + cached response) is stored in a dedicated PostgreSQL table. The system must check for an existing key **before** opening the payment transaction. If the key exists and is `SUCCESS`, the system must return the cached response immediately without re-executing the payment logic.

---

## Rule 3 — Testcontainers Are Mandatory for All Concurrency-Related Tests

All tests that validate locking and idempotency behavior **must** use Testcontainers to spin up a real, ephemeral PostgreSQL instance. Mocked repositories are insufficient for proving that database-level locks work. At minimum, two concurrent-thread integration tests must be written: (1) two simultaneous debits on the same wallet proving only one succeeds when funds are insufficient, and (2) two simultaneous requests with the same `Idempotency-Key` proving only one payment is processed. These tests must pass on every run, not flakily.

---

## Rule 4 — Transactions Must Be Explicitly Scoped and Never Leaked

Every service method that performs a database write must be annotated with `@Transactional` with explicitly defined propagation and isolation levels appropriate to the operation. Read-only methods must use `@Transactional(readOnly = true)`. No database operation may be initiated outside of a managed transaction context. Transaction boundaries must be defined at the **service layer**, never at the repository or controller layer, to ensure the pessimistic lock covers the full business operation atomically.

---

## Rule 5 — All Failure Paths Must Produce a Rolled-Back State and a Correct HTTP Response

If any step within a payment transaction fails (validation error, database error, insufficient funds), the entire transaction **must** roll back completely — no partial ledger entries, no partial balance changes. The rollback must be verified by the integration test suite. The API must return a structured error response (consistent with the Version 1 envelope) with the appropriate HTTP code (`400` for business rule violations, `409 Conflict` for duplicate idempotency key in `PENDING` state, `500` for unexpected system errors). Silent failures and swallowed exceptions are strictly prohibited.
