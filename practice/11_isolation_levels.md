# System Design Lesson #11: Transaction Isolation Levels & Concurrency Anomalies

* **Primary Video:** [Relational Database ACID Transactions (Explained by Example)](https://www.youtube.com/watch?v=pomxJOFVcQs)
* **Reference Notes:** `notes/02_Databases_SQL_NoSQL_ACID.md`

---

## Your Assignment (Fill This File Directly)

### 1. Isolation Levels vs. Concurrency Anomalies Matrix
> **Worked Example (`Read Uncommitted`):** Dirty Reads = `Possible` | Non-Repeatable Reads = `Possible` | Phantom Reads = `Possible`

Fill in **`Possible`** or **`Prevented`** for each SQL Isolation Level:

| Isolation Level | Dirty Reads | Non-Repeatable Reads | Phantom Reads | Notes / Default In |
| :--- | :---: | :---: | :---: | :--- |
| **Read Uncommitted** | Possible | Possible | Possible | Rarely used |
| **Read Committed** | | | | *PostgreSQL default* |
| **Repeatable Read** | | | | *MySQL InnoDB default* |
| **Serializable** | | | | Slowest, strictest |

---

### 2. Core Interview Scenario: Double-Spending Race Condition
You have **₹600** in your Food Delivery wallet.  
You tap **"Place Order (₹500)"** on your phone ($T_1$) and laptop ($T_2$) at the exact same millisecond:
```text
T1: SELECT wallet_balance FROM users WHERE id = 1;  -- reads 600
T2: SELECT wallet_balance FROM users WHERE id = 1;  -- reads 600!
T1: UPDATE users SET wallet_balance = 600 - 500; COMMIT;
T2: UPDATE users SET wallet_balance = 600 - 500; COMMIT;  <-- OVERWRITES T1!
```
1. **Why does PostgreSQL's default `Read Committed` still allow this double-spend bug if you compute `600 - 500` in Python?** *(2–3 sentences)*
   > *(Write here)*

2. **Name TWO concrete ways to prevent this double-spend in PostgreSQL (`Isolation` / `Row Locking`).** *(Hint: `SELECT ... FOR UPDATE` or `Serializable` / atomic `UPDATE ... WHERE wallet_balance >= 500`)*
   > *(Write here)*
