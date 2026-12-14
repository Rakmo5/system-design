# System Design Lesson #10: ACID Properties & Write-Ahead Logging (WAL)

* **Primary Video:** [ACID Properties of a Transaction](https://www.youtube.com/watch?v=-GS0OxFJsYQ)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md` (Sections 2 & 5)

---

## Your Assignment (Fill This File Directly)

### 1. Trace an ACID Food Delivery Checkout Transaction
Suppose a customer places a ₹500 order. Inside one database transaction (`BEGIN ... COMMIT`):
- Step A: Deduct ₹500 from `users.wallet_balance`
- Step B: Insert row into `orders`
- Step C: Insert 3 rows into `order_items`

**Explain in 1–2 lines each what each ACID letter guarantees for this checkout:**
* **A (Atomicity):**
* **C (Consistency):**
* **I (Isolation):**
* **D (Durability):**

---

### 2. Core Interview Questions
1. **How does Write-Ahead Logging (WAL) guarantee Durability (and crash recovery) if the server loses power 1 millisecond after returning `COMMIT OK`—before the actual table pages are written to disk?** *(3–4 sentences)*
   > *(Write here)*

2. **From `notes/02_Databases_SQL_NoSQL_ACID.md` Section 5: Why should a production FastAPI backend use Connection Pooling (`PgBouncer` / SQLAlchemy pool) instead of opening a fresh Postgres connection on every request?** *(2 sentences)*
   > *(Write here)*
