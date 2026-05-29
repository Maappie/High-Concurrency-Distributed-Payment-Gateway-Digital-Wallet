# Version 4 Rules — Event-Driven Processing (The Enterprise Polish)

> **Scope:** Builds on Version 3. Introduces RabbitMQ or Apache Kafka for asynchronous messaging, domain events, and a reconciliation background worker.
> **Goal:** Decouple the core payment thread from secondary tasks and build a self-verifying system that catches inconsistencies automatically.

---

## Rule 1 — Domain Events Must Be Published Only After a Successful PostgreSQL Commit

The message broker (RabbitMQ or Kafka) must **never** be the first write in a payment flow. The sequence is strictly enforced: (1) PostgreSQL transaction commits successfully, (2) only then is the domain event (e.g., `PaymentProcessed`, `WalletDebited`, `WalletCredited`) published to the broker. Publishing before commit, or using the broker as a substitute for a database transaction, is a critical architectural violation. If the broker is unavailable at publish time, the event must be retried via the Resilience4j retry policy; it must **not** roll back the already-committed payment.

---

## Rule 2 — Dead Letter Queues (DLQ) Are Mandatory for Every Consumer

Every message consumer must be paired with a corresponding Dead Letter Queue. If a message fails to process after the configured maximum retry attempts (configurable in `application.yml`), it must be automatically routed to its DLQ — it must **never** be silently discarded. The DLQ must be a named, durable queue. A structured log entry at `ERROR` level must be written every time a message is moved to a DLQ, including the original message payload and the failure reason. This satisfies TOR Section 4.5 on failure recovery.

---

## Rule 3 — The Reconciliation Job Must Run on a Configurable Schedule and Alert on Any Imbalance

A scheduled background worker must periodically query PostgreSQL and mathematically verify that every wallet's `current_balance` equals the sum of all ledger entries (credits minus debits) for that wallet. The job's cron schedule must be configurable via `application.properties`. If any wallet's balance does not reconcile, the system must: (1) log a structured `CRITICAL` alert with the wallet ID, the stored balance, and the calculated-from-ledger balance, and (2) publish a `ReconciliationAlert` event to the broker. The reconciliation job must never modify data — it is read-only and must use `@Transactional(readOnly = true)`.

---

## Rule 4 — Message Consumers Must Be Idempotent

Every message consumer must be designed to handle duplicate message delivery safely. Consuming the same event twice must produce the same end state as consuming it once — no double-notifications, no double-writes. This is typically achieved by tracking processed message IDs in the database. This rule is essential because message brokers offer at-least-once delivery guarantees. A consumer that is not idempotent is a data integrity bug waiting to happen, which directly contradicts the TOR's guarantee of zero data loss.

---

## Rule 5 — All New Components Must Have Integration Tests with a Real Broker via Testcontainers

RabbitMQ or Kafka must be provisioned as a Testcontainers container for all Version 4 integration tests. The following scenarios **must** have passing tests: (1) a successful payment results in a `PaymentProcessed` event being consumed and processed by a subscriber, (2) a failing consumer retries the configured number of times and lands the message in the DLQ, and (3) the reconciliation job correctly identifies a manually injected inconsistency between a wallet balance and its ledger sum. All tests from Versions 1–3 must continue to pass.
