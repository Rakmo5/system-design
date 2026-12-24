# System Design Lesson #12: Database Indexing Deep Dive (How B+ Trees Work)

* **Primary Video:** [How Database Indexes Work (B+ Trees)](https://www.youtube.com/watch?v=fsG1XaZEa78)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md` (Section 3)

---

## Your Assignment (Fill This File Directly)

### 1. B+ Tree & Index Types (2–3 Sentences Each)
1. **Why do databases use B+ Trees instead of a plain sorted array or Binary Search Tree (BST) on disk?** *(Hint: disk I/O pages, branching factor, tree height $O(\log N)$, and range queries via leaf linked list.)*
   > B+ trees keep the data sorted and provinde faster search with faster insert and delete , and also b+ tree can pack hundreds of key per disk page , this reduces the total hops drastically, but arrays are bad at deleting and inseritng from/in middle

2. **Clustered Index vs. Non-Clustered (Secondary) Index:** What is the physical difference, and why can a table have only **one** Clustered Index?
   > Because every insert , update and delete must update the primary table and all the indexes in B+ treeson disk which takes lots of time and degrade the throughput
   >the actual rows on the disk are physically sorted in the indexes order , because bytes on the disk can have only one clustered index 

---

### 2. Composite Index Design Challenge (Classic Interview Question)
Consider your Food Delivery `orders` table with 50 million rows, running this hot query:
```sql
SELECT id, total_amount, created_at
FROM orders
WHERE user_id = 42 AND status = 'ACTIVE'
ORDER BY created_at DESC
LIMIT 10;
```

1. **In what exact column order should you create the composite B+ Tree index?**  
   *(Pick one and explain why: `(created_at, status, user_id)` vs `(user_id, status, created_at)`)*
   > i will use the composite index user_id, status . created_at DESC

2. **Leftmost Prefix Rule:** If you created `CREATE INDEX idx_orders_lookup ON orders (user_id, status, created_at DESC);`, which of these two queries **can** still use that index and which **cannot**?
   * Query A: `WHERE user_id = 42` 
   * Query B: `WHERE status = 'ACTIVE'`
   > A can use , B cant as indexes are dependent on columns arrangement at creation , without user_id . status will be scattered
