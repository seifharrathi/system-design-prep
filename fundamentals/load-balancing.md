# Load Balancing

Load balancing is the process of distributing incoming network traffic across multiple servers to ensure reliability, scalability, and high availability.

---

## 🚀 Why Load Balancing Matters

* Prevents server overload
* Improves system availability
* Reduces latency
* Enables horizontal scaling

---

## ⚡ How It Works

A load balancer sits between clients and servers:

Client → Load Balancer → Multiple Servers

It distributes requests so no single server becomes a bottleneck.

---

## 🧠 Types of Load Balancers

### 1. Layer 4 (Transport Layer)

* Operates at TCP/UDP level
* Uses IP + Port

**Pros:**

* Faster
* Less overhead

**Cons:**

* Less intelligent routing

---

### 2. Layer 7 (Application Layer)

* Operates at HTTP/HTTPS level
* Can inspect request content

**Pros:**

* Smart routing (URL, headers)
* Supports caching, SSL termination

**Cons:**

* Higher latency than L4

---

## 🔄 Load Balancing Algorithms

### 1. Round Robin

Requests are distributed sequentially.

**Best for:**

* Equal-capacity servers

---

### 2. Least Connections

Sends traffic to server with fewest active connections.

**Best for:**

* Uneven workloads

---

### 3. IP Hash

Routes requests based on client IP.

**Best for:**

* Session persistence

---

### 4. Weighted Round Robin

Servers receive traffic based on capacity.

---

## 🔗 Session Persistence (Sticky Sessions)

Ensures a user’s requests go to the same server.

**Why needed:**

* Stateful applications (sessions stored on server)

**Downside:**

* Reduces flexibility and scalability

**Better alternative:**

* Store sessions in shared storage (e.g., Redis)

---

## ❤️ Health Checks

Load balancers continuously check server health.

* If a server fails → traffic is redirected
* Improves fault tolerance

---

## 🌍 Types of Load Balancing

### 1. Client-Side

Client decides which server to call.

**Example:**

* Service discovery in microservices

---

### 2. Server-Side

Load balancer distributes traffic.

**Example:**

* Nginx, HAProxy

---

### 3. DNS Load Balancing

Uses DNS to distribute traffic across IPs.

**Pros:**

* Simple

**Cons:**

* No real-time health checks

---

## 🧩 Common Tools

* Nginx
* HAProxy
* AWS Elastic Load Balancer
* Google Cloud Load Balancer

---

## ⚠️ Common Problems

### 1. Single Point of Failure

If load balancer fails → system goes down

**Solution:**

* Use multiple load balancers

---

### 2. Uneven Load Distribution

Some servers overloaded

**Solution:**

* Better algorithms (least connections, weighted)

---

### 3. Latency Overhead

Extra hop between client and server

---

## 🧠 Trade-offs

| Factor      | Impact              |
| ----------- | ------------------- |
| Performance | Improves            |
| Complexity  | Increases           |
| Reliability | Improves            |
| Cost        | Adds infrastructure |

---

## 🎯 Interview Tips

* Always mention load balancer when scaling horizontally
* Talk about **health checks**
* Mention **L4 vs L7 difference**
* Discuss **sticky sessions vs stateless design**
* Bring up **single point of failure + solution**

---

## ✅ Summary

* Load balancing distributes traffic across servers
* Essential for scalability and high availability
* Multiple algorithms exist depending on use case
* Avoid single points of failure with redundancy
