# System Design Lesson #7: HTTP Status Codes & API Error Handling

* **Primary Video:** [Learn HTTP Status Codes In 10 Minutes](https://www.youtube.com/watch?v=wJa5CTIFj7U)
* **Reference Notes:** `notes/01_REST_APIs_and_Networking.md` (Section 3)

---

## Your Assignment (Fill This File Directly)

### 1. Status Code Quick-Pick (Match the Scenario to the Exact Code)
> **Worked Example:** Client tries to submit JSON with a missing required field $\to$ **`400 Bad Request`** (or `422 Unprocessable Entity`).

Write the exact HTTP status code (`200`, `201`, `204`, `301`, `400`, `401`, `403`, `404`, `429`, `500`, `502`, `504`) for each real backend scenario:
1. User logs in with an **expired JWT token**: `401`
2. User is logged in as a regular viewer, but tries to call **`DELETE /api/v1/admin/users/5`**: `403`
3. User calls an LLM API 200 times in 5 seconds and hits the **rate limiter**: `429`
4. Reverse proxy (Nginx) forwards a request to your FastAPI server, and FastAPI **crashes/returns garbage**: `502`
5. Nginx waits 60s for FastAPI to respond, and FastAPI **never replies in time**: `504`
6. `DELETE /api/v1/cart/items/12` succeeds with **no response body needed**: `204`

---

### 2. Core Interview Question: `401` vs `403` and `502` vs `504`
Answer in 2–3 crisp sentences each:
1. **Explain the difference between `401 Unauthorized` and `403 Forbidden` with a concrete example.**
   > *(Write here)*
401 vs 403: you want to do something which need authentication , either your authentication failed or server is like asking to send api key for authentication while 403 is like they have been verified ,but they dont have the permission to execute the task , like regular user trying to remove system admin
 502 vs 504: 502 means Ngnix (user request reached the server) but server side (ie fast api) crashed
 504 is returned when the fastapi is up but the request take too long ( like operation of searching through db or something ) and njinx is timedout , this is returned

2. **In production behind Nginx, when does a user see `502 Bad Gateway` vs `504 Gateway Timeout`?**

