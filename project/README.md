# 🍔 Evolving System Design Project: Food Delivery Backend

Instead of building 6 disconnected mini-projects, you will build **ONE real backend system** here and evolve it from a **single-database modular monolith (Phase 2)** into a **cached, rate-limited, queue-driven distributed system (Phase 3)**—experiencing firsthand *why* every HLD component exists.

*(Dockerization, CI/CD, and Observability are covered directly in your AI Engineering Phase 8 & 10 Capstone so there is zero duplicated effort.)*

---

## Milestone 1: Database-Backed Modular Monolith *(End of SD Phase 2 — After Lesson #18)*
**Stack:** Python, FastAPI, SQLite/PostgreSQL, Raw SQL / SQLAlchemy

* **Blueprint:** Start directly from your Lesson #9 schema (`practice/09_rdbms_schema.md`: `users`, `restaurants`, `menu_items`, `orders`, `order_items`).
* **Core Features to Build:**
  1. Normalized tables with `PK`, `FK`, `CHECK`, and `unit_price_at_order` price snapshot.
  2. Composite B-Tree indexes for common queries (`orders` by `user_id, created_at DESC`) verified with `EXPLAIN`.
  3. **ACID Checkout Transaction:** Atomically verify menu availability, compute order total, insert `orders` + `order_items`, and commit/rollback together.
  4. **Connection Pooling:** Configure bounded SQLAlchemy pool size (`pool_size`, `max_overflow`).

---

## Milestone 2: Scalable Distributed Upgrade *(End of SD Phase 3 — After Lesson #28)*
**Stack Upgrade:** + Redis + Background Queue Worker (RabbitMQ / Redis Queue)

* **Upgrades Applied to the Exact Same Codebase:**
  1. **Cache-Aside Menu Read (`Redis`):** Cache restaurant menus (`TTL + jitter` to prevent Cache Avalanche!).
  2. **Idempotency-Key Middleware:** Protect `POST /orders` against double-charging on mobile network retries.
  3. **Distributed Lock (`SET NX EX`):** Prevent race-condition overselling on limited-stock items.
  4. **Rate Limiter:** Cap `POST /orders` or menu searches at N req/min per user (`429 Too Many Requests`).
  5. **Transactional Outbox + Async Worker:** Offload invoice/email/driver-dispatch notifications to a background queue so checkout latency drops from ~2s to <150ms.

---

## Bonus Paper HLD Exercise *(Phase 5 — Alongside Lessons #36–#40)*
* **Ticketmaster Seat Reservation System:** Design on paper (`practice/`) combining Redis distributed locks, DB row-level locking (`SELECT ... FOR UPDATE`), 10-minute TTL seat holds, and idempotent payment checkout.
