# System Design Lesson #4: HTTP/1.1 vs HTTP/2 vs HTTP/3 & SSL/TLS Handshake

* **Primary Video:** [HTTP 1 Vs HTTP 2 Vs HTTP 3!](https://www.youtube.com/watch?v=UMwQjFzTQXw)
* **Supplementary Video:** [SSL, TLS, HTTP, HTTPS Explained](https://www.youtube.com/watch?v=hExRDVZHhig)
* **Reference Notes:** `notes/01_REST_APIs_and_Networking.md`

---

## Your Assignment (Fill This File Directly)

Complete all 3 sections below in your own words without copy-pasting from ChatGPT.

### 1. Protocol Comparison Table (HTTP/1.1 vs HTTP/2 vs HTTP/3)
Fill in the table below:

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
| :--- | :--- | :--- | :--- |
| **Underlying Transport Protocol** | TCP| TCP| QUIC|
| **Multiplexing Supported?** |No | YES|YES |
| **HTTP Head-of-Line (HOL) Blocking?** | Faced| resolved( multiplexing)| resolved (qpack, quic stream)|
| **TCP Head-of-Line (HOL) Blocking?** |Faced | faced (due to single tcp streaming)| resolved (via quic) |
| **Header Format / Compression** | None| Hpack(85-95%)| QPACK|

---
http1
has headers , status code and post and head 
each request needed to go back and forth with one tcp handshake at a time for every resource 

http1.1
persistent connection (no more multiple tcp handshake )
pipelining
chunk transfer , faster
cache and conditional req

domain sharding
bundeling assets

http2
binary framming layer 
multiplexing
stream prioritizing
server push
header compression (HPACK)


http3
Quic intead of tcp
handle network changes well

---

### 2. Core Interview Question (3–5 Sentences)
**Explain *Head-of-Line (HOL) Blocking* in HTTP/1.1, how HTTP/2 multiplexing fixes it at the HTTP layer, and why HTTP/3 (QUIC) is still needed to fix it at the transport layer.**

*Your answer:*
> 
In http1.1 their was no multiplexing , each resourse needed was obtained by TCP handshake , it was like request , ack , receive and close
http 2 introduced the mutiplexing for TCP , ie tcp connection remained open till the like website is closed resolving the bottel neck of the application layer , but still their was the bottle neck at transport layer as TCP handle packets monolitically and needs retransmission for lost packets
thus http 3 was introduced which used Quic (UDP based) which fixed this bottle neck 

---

### 3. HTTPS & TLS Handshake Trace (5 Bullet Points Max)
**Why does HTTPS use BOTH asymmetric encryption (RSA/ECDSA) and symmetric encryption (AES) during a connection instead of using only one of them?**

As HTTP uses clear text to transfer data it is vunerable to the man in the middle attack which can lead to data compromise , thus HTTPs uses public and private key encryption to secure data (public key are shared with digital certificate while establishing the secure connection)

here asymetric encryption is only use at time of TLS handshake for high security , rest of session use symetric encryption and asymmetric one is computationally expensive and might increase latency


