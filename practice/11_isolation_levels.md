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
| **Read Committed** | Prevented| Possible| Possible| *PostgreSQL default* |
| **Repeatable Read** | Prevented| Prevented| Possible| *MySQL InnoDB default* |
| **Serializable** | Prevented| Prevented| Prevented| Slowest, strictest |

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
   > for efficiency purpose , Postgress make sure no dirty read happens , but non readble and phantom reads are to be avoided at application or code layer
   > Lost update happen as both T1 and T2 are reading commited value 600 , but one will update teh value blindly causing lost record
2. **Name TWO concrete ways to prevent this double-spend in PostgreSQL (`Isolation` / `Row Locking`).** *(Hint: `SELECT ... FOR UPDATE` or `Serializable` / atomic `UPDATE ... WHERE wallet_balance >= 500`)*
   > 1st is serialization , its like no parallel exectuion is allowed so 2nd transaction will notice the updated value and wont allow 
   > then their is also locking ( X-lock) , if the TX1 is using resource TX2 cannot read it so thus this double spending is prevented (S lock i dont think we can use for this case as if the read permision is allowed to TX2 than it will think that their are 600 rs in account)

# Notes
## Transaction:
A transaction is nothing but collection of queries, one unit of work
Commit: Everything worked out (unlike in your case😂) make it persistent in disk
Roll back : L*ode lagaye , abort! abort!
## Atomicity:
You cannot divide this , either all or nothing, either you succed or fail at everything (ohh, reminds me of someone's love life) 
## Isolation: 
To be alone , ie can this transaction see the changes made by other transaction ? is that okay? 
lack of isolation you can get read phenomena
Isolation levels Fixes the read phenomenas

### Read Phenomena:

1. Dirty Read:  TX 1 made the change but didnt commited it , TX 2 readed that value and used it (but as TX 1 didnt commited the change it could roll it back anytime ,.. dhoka yk)

 
2. Non-repeatable reads: TX 1 start , it reads some value and process the transaction , but at sma etime TX2 update those value and commit ( so now TX1 is using the old data)
3. Phantom reads: I inserted the new record but i pick that up where i shouldnt have pick that up
4. Lost updates: You made a change and before you commit the value someone else updated that value (so your update was loss)

### Isolation levels

1. Read unCommitted:
No isolation , any changes happening are visible to outside transaction

2. Read Commited:
only commited stuff is visble to transaction ( on the go commited stuff as well)

3. Repeatable Read:
Each query sees the commited updates only , but at the state of the begining of the transaction [ exclusive lock : no one can update the stuff when transaction is using it, shared lock : others can read but not write]

4. Serialization:
only one thing at a time
