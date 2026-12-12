# System Design Lesson #8: WebSockets vs Long Polling vs SSE vs WebRTC

* **Primary Video:** [WebSockets in 100 Seconds & Beyond with Socket.io](https://www.youtube.com/watch?v=1BfCnjr_Vjg)
* **Reference Notes:** `notes/01_REST_APIs_and_Networking.md` (Section 4)

---

## Your Assignment (Fill This File Directly)

### 1. Real-Time Protocol Comparison Table
> **Worked Example (Standard REST):** Direction = `Client Request -> Server Response` | Persistent Connection? = `No` | Best For = `Standard CRUD`

Fill in the table below:

| Protocol | Direction | Underlying Transport | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Long Polling** | client pulls , server holds req|HTTP | Rare use case like user asking server every 30 sec is my work done?
| **Server-Sent Events (SSE)** | server to client only|HTTP | Text only | LLM token streaming , ,live dashboards , push notifications, Where server pushes and client only listens
| **WebSockets** | bidirectinal | HTTP -> TCP| where both sides sends frequent messages|
| **WebRTC** | Peer to peer (bidirectional) | UDP| where speed matters more than accuracy |

---

### 2. Scenario Picker (Pick the Optimal Protocol + 1-Line Reason)
1. **WhatsApp / Slack 1-on-1 Live Chat:Websocket** 
2. **Live NSE/BSE Stock Price Ticker (or ChatGPT Token Streaming):SSE**
3. **Zoom / Google Meet P2P Video Call:WebRTC**

---

### 3. Core Interview Question
**Why do ChatGPT / Claude / Gemini APIs stream tokens using Server-Sent Events (SSE) instead of WebSockets?** *(2–3 sentences)*

*Your answer:*
> 1. Tokens are text
> 2. Client doesnt send anything after 1st interaction , only streaming api sends the data (ie server-> client) which is idealy done in SSE
> 3. sticks user to one server , and uses simple http so any load balancer can route the request (this point is take from ai , i didnt know exact answer so i searched up)
> 4. simple auto reconnect
> 5. Web socket or webRTC is needed in live agents like gemini live mode where user can interact and interput the agent
