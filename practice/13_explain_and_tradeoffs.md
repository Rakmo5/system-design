# System Design Lesson #13: Indexing Trade-offs & `EXPLAIN` Query Plans

* **Primary Video (PostgreSQL `EXPLAIN`):** [What Is a Database Index? Seq Scan vs Index Scan on 200,000 Rows (PostgreSQL EXPLAIN)](https://www.youtube.com/watch?v=L6AIfcLvlGo)
* **Write Trade-Offs (10 mins):** [Database Indexing Explained in 10 Minutes!](https://www.youtube.com/watch?v=7YUcbU622wc)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md` (Section 3)

---

## Your Assignment (Fill This File Directly)

### 1. Reading a Real PostgreSQL `EXPLAIN ANALYZE` Plan
Look at these two plans on your 50M-row `orders` table for `WHERE user_id = 42 AND status = 'ACTIVE' ORDER BY created_at DESC LIMIT 10`:

**Plan A (Before your Lesson #12 composite index):**
```text
Limit  (cost=985412.10..985413.25 rows=10) (actual time=1842.31..1842.34 rows=10)
  ->  Sort  (cost=985412.10..985537.10 rows=50000)
        Sort Key: created_at DESC
        Sort Method: external merge Disk: 4120kB
        ->  Seq Scan on orders  (actual time=0.45..1810.12 rows=42)
              Filter: ((user_id = 42) AND (status = 'ACTIVE'))
              Rows Removed by Filter: 49999958
```

**Plan B (After creating `idx_orders_hot (user_id, status, created_at DESC)`):**
```text
Limit  (cost=0.56..14.82 rows=10) (actual time=0.08..0.11 rows=10)
  ->  Index Scan using idx_orders_hot on orders  (actual time=0.07..0.10 rows=10)
        Index Cond: ((user_id = 42) AND (status = 'ACTIVE'))
```

1. **In Plan A, what two bottlenecks caused the `1842 ms` latency? (Look at `Seq Scan`, `Rows Removed by Filter`, and `Sort Method`.)** *(2–3 sentences)*
   > scaner has to go through the each individual row and then sort multiple time each thinf and at last so many rows were filtered out, this is inefficient process , instead , we use indexing , like in a book , we open index , find the range of pages on DB where possible data exist and scan like 10 rows and obtain results much faster

2. **Why did the `Sort` step completely disappear in Plan B?** *(1–2 sentences)*
   > we need to arrange everything for range query, but with indexing we were able to find the query results directly based on the index

---

### 2. Core Interview Question (Write Amplification Trade-Off)
**A junior engineer puts a B+ Tree index on all 12 columns of the `orders` table ("just to make every query fast"). Explain specifically what happens on disk during an `INSERT` or `UPDATE` and why write throughput collapses.** *(2–3 sentences)*
> disk is fucked up fr , indexes consumes space , lot of it , and each time you insert or update index needs to be updated which needs lots of time and computation , system will be more focused on renewing the indexes over finding the query with using those indexes  , system throughput will be so down
