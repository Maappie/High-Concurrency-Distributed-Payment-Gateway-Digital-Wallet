# Version 1 Rules — The MVP (Core Business Logic & Precision)

> **Scope:** Spring Boot + PostgreSQL only. No Redis, no Kafka, no Docker, no complex security.
> **Goal:** A working "Happy Path" for wallet creation and P2P transfers with perfect financial precision.

---

## Rule 1 — BigDecimal Is Non-Negotiable from Day One

Every single monetary value in every layer of the application — entity fields, service method parameters, DTO fields, API response bodies, and database columns — **must** use `BigDecimal`. The types `float`, `double`, `Float`, and `Double` are **strictly forbidden** for any field or variable that represents money. PostgreSQL columns must be declared as `NUMERIC(19, 4)` (or higher precision) to match. This rule has zero exceptions and must never be retrofitted later; violating it in Version 1 invalidates the entire foundation.

---

## Rule 2 — The Ledger Is Append-Only, Period

The transaction ledger table must be implemented as a strict **INSERT-only** table from the very first migration. No `UPDATE` or `DELETE` statements may ever target a ledger record. Database-level constraints (e.g., revoke `UPDATE`/`DELETE` privileges on the ledger table for the application role) must enforce this, not just application logic. Every debit and credit must produce its own immutable ledger entry linked to the originating transaction ID.

---

## Rule 3 — Clean/Hexagonal Architecture Must Be Established Now

The package structure must enforce the separation of **Domain**, **Application (Use Cases)**, and **Infrastructure** from the very first commit. Domain entities (`Wallet`, `Transaction`) must contain zero Spring annotations or JPA annotations — those belong in infrastructure adapters. Service classes must depend only on repository interfaces (ports), never on concrete JPA implementations directly. Violating this boundary in Version 1 means every future version will be built on a crumbling architecture.

---

## Rule 4 — Every Feature Must Have a Passing JUnit 5 Unit Test Before It Is Considered Done

No feature is "done" until a corresponding JUnit 5 unit test covers its primary success path and at least one failure/edge-case path. Service logic must be tested with mocked repository interfaces (using Mockito). Specifically, the following scenarios **must** be covered before Version 1 is marked complete: wallet creation, successful P2P transfer, transfer with insufficient funds (`InsufficientFundsException`), and ledger entry creation after a transfer.

---

## Rule 5 — The API Contract Must Be Explicitly Defined and Consistent

All REST endpoints must follow a consistent contract from the start: `POST /api/v1/wallets` for creation, `GET /api/v1/wallets/{id}/balance` for balance retrieval, and `POST /api/v1/payments` for transfers. All API responses must use a standardized JSON envelope (e.g., `{ "data": {...}, "status": "SUCCESS" }`). HTTP status codes must be semantically correct: `201 Created` for resource creation, `200 OK` for successful reads, `400 Bad Request` for business rule violations (e.g., insufficient funds), and `404 Not Found` for missing resources. This contract, once set in Version 1, is the immutable foundation all future versions build upon.
