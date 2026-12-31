# 🍔 Evolving System Design Project: Food Delivery Backend

Instead of building 6 disconnected mini-projects, you will build **ONE real backend system** here and evolve it from a **single-database modular monolith (Phase 2)** into a **cached, rate-limited, queue-driven distributed system (Phase 3)**—experiencing firsthand *why* every HLD component exists.

*(Dockerization, CI/CD, and Observability are covered directly in your AI Engineering Phase 8 & 10 Capstone so there is zero duplicated effort.)*

---

## Milestone 1: Polyglot Database-Backed Modular Monolith *(End of SD Phase 2 — After Lesson #18)*
**Stack:** Python, FastAPI, SQLite/PostgreSQL (SQL via Raw SQL / SQLAlchemy) + Document NoSQL (MongoDB / `mongomock`)

* **Why Both SQL & NoSQL (Polyglot Persistence):** Use each database for what it does best—**SQL** for strict ACID money/order relationships, and **Document NoSQL** for flexible, varying per-item schemas.
* **SQL Core (`users`, `restaurants`, `menu_items`, `orders`, `order_items` from Lesson #9):**
  1. Normalized tables with `PK`, `FK`, `CHECK`, and `unit_price_at_order` price snapshot.
  2. Composite B-Tree indexes for common queries (`orders` by `user_id, created_at DESC`) verified with `EXPLAIN`.
  3. **ACID Checkout Transaction:** Atomically verify menu availability, compute order total, insert `orders` + `order_items`, and commit/rollback together.
  4. **Connection Pooling:** Configure bounded SQLAlchemy pool size (`pool_size`, `max_overflow`).
* **NoSQL Core (Document Store — `dish_customizations` & `reviews`):**
  5. **Flexible Schema Documents:** Store per-cuisine customization trees (e.g., Pizza `crust`/`toppings`, Biryani `spice_level`/`portion`) and nested user reviews/photos in Document NoSQL linked by `restaurant_id` / `menu_item_id`, plus an API endpoint combining SQL + NoSQL data in one response.

---

## Milestone 2: Scalable Distributed Upgrade *(End of SD Phase 3 — After Lesson #28)*
**Stack Upgrade:** + Key-Value NoSQL (Redis) + Background Queue Worker (RabbitMQ / Redis Queue)

* **Upgrades Applied to the Exact Same Codebase:**
  1. **Cache-Aside Menu Read (`Redis`):** Cache restaurant menus (`TTL + jitter` to prevent Cache Avalanche!).
  2. **Idempotency-Key Middleware:** Protect `POST /orders` against double-charging on mobile network retries.
  3. **Distributed Lock (`SET NX EX`):** Prevent race-condition overselling on limited-stock items.
  4. **Rate Limiter:** Cap `POST /orders` or menu searches at N req/min per user (`429 Too Many Requests`).
  5. **Transactional Outbox + Async Worker:** Offload invoice/email/driver-dispatch notifications to a background queue so checkout latency drops from ~2s to <150ms.

---

## Bonus Paper HLD Exercise *(Phase 5 — Alongside Lessons #36–#40)*
* **Ticketmaster Seat Reservation System:** Design on paper (`practice/`) combining Redis distributed locks, DB row-level locking (`SELECT ... FOR UPDATE`), 10-minute TTL seat holds, and idempotent payment checkout.
