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
* **A (Atomicity):Atomicity means either step A,B & C all will be Executed or None of them will be executed, if at some step any task fails before commit (failed transaction wont be resume , it will always restart) then we will roll back to starting point**
* **C (Consistency):before the transcation start and after the transaction is completed the total sum of money will be equal, so data will remain consistent**
* **I (Isolation): isolation means parallel schedule could be convert into serial schedule , but i dont understand it thrugh practical for this eg , maybe if another transaction checks for Acc A value . it wont see half modified value , it can access only after this transaction is done**
* **D (Durability):once the last step is completed the values in DB updated permanently until we chagne it (saved to harddisk RAM->ROM)**

---

### 2. Core Interview Questions
1. **How does Write-Ahead Logging (WAL) guarantee Durability (and crash recovery) if the server loses power 1 millisecond after returning `COMMIT OK`—before the actual table pages are written to disk?** *(3–4 sentences)*
   > I looked up for the answer as it wasnt taught in the video , WAL is like writing everything to log before implementing , lets say i am cooking , before i perform anystep i write it down in my logs , so if i receive a call , i can know at which exact step i left and continue. similarly in database if poser is cut off , syste can resume transaction at exact point crash happened. I guess this thing must be used in distrubuted storages as well which follows BASIC approch for consistency with time .. just a feeling

2. **From `notes/02_Databases_SQL_NoSQL_ACID.md` Section 5: Why should a production FastAPI backend use Connection Pooling (`PgBouncer` / SQLAlchemy pool) instead of opening a fresh Postgres connection on every request?** *(2 sentences)*
   > Opening new TCP+TLS +postgressSQL background per http request will be very slow, so instead maintain a warm pool( what is warm poll btw, learning this way with open book answering and asking que at same time is fun ) of reusable connections in front of postgres to multiplex thousands of app requests onto doxens of real BB connecton is faster (explain me this process in detail)
