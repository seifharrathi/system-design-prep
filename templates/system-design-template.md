# System Design Template

Use this template to approach any system design problem in a structured, scalable, and interview-ready way.

---

## 1. 📋 Requirements

### ✅ Functional Requirements

What should the system do?

* Users should be able to:

  * ...
  * ...
* System should support:

  * ...

---

### ⚙️ Non-Functional Requirements

* **Latency:** (e.g., < 200ms)
* **Scalability:** (e.g., millions of users)
* **Availability:** (e.g., 99.9%)
* **Consistency:** (strong vs eventual)
* **Throughput:** (requests/sec)

---

### 🚫 Out of Scope

* GDPR / privacy
* Monitoring / logging
* Advanced failure recovery

---

## 2. 📊 Estimations

Define system scale (very important):

* Daily active users (DAU):
* Requests per second (RPS):
* Peak traffic:
* Data generated per day:
* Storage per year:

---

## 3. 🧩 Core Entities

Define main data models and relationships:

### Example:

* **User**

  * id
  * email
  * created_at

* **EntityX**

  * id
  * user_id (FK)
  * status
  * created_at

---

## 4. 🔌 API Design

Define key endpoints:

```http
POST /resource
GET /resource/{id}
GET /users/{id}/resources
```

**Notes:**

* Use JWT for authentication
* Define request/response clearly

---

## 5. 🏗️ High-Level Architecture

### 🔹 Entry Layer

* API Gateway

  * Authentication
  * Rate limiting
  * Routing
  * Load balancing

---

### 🔹 Service Layer

* Service A (core logic)
* Service B (processing / async)

---

### 🔹 Data Layer

* Primary Database (source of truth)
* Cache (Redis)

---

### 🔹 Async Layer

* Message Queue (Kafka / RabbitMQ)
* Consumers / Workers

---

## 6. 🔄 Data Flow

### 🔹 Synchronous Flow

1. Client → API Gateway
2. Routed to Service
3. Service → DB
4. Response returned

---

### 🔹 Asynchronous Flow

1. Client → API Gateway
2. Service produces event
3. Event → Queue
4. Consumer processes
5. Updates DB / triggers actions

---

## 7. ⚡ Consistency & Concurrency

* Strong vs Eventual consistency
* Idempotency (avoid duplicate processing)
* Distributed locks (e.g., Redis)
* Retry mechanisms

---

## 8. 🚀 Scaling the System

### Techniques:

* Horizontal scaling (multiple service instances)
* Load balancing
* Caching (Redis)
* Database scaling:

  * Read replicas
  * Sharding

---

## 9. 🔥 Failure Handling

Plan for failures:

* What if service crashes?
* What if DB is down?
* What if queue fails?

### Strategies:

* Retries with backoff
* Dead Letter Queue (DLQ)
* Circuit breaker
* Graceful degradation

---

## 10. ⚠️ Bottlenecks

Identify system limits:

* Database overload
* Queue backlog
* Cache miss rate
* Network latency
* Hot partitions

---

## 11. 🧠 Trade-offs

Explain design decisions:

* Consistency vs Availability
* Sync vs Async processing
* SQL vs NoSQL
* Cache vs fresh data
* Cost vs performance

---

## 🎯 Interview Tips

* Start simple → then scale
* Clarify requirements first
* Always estimate scale
* Talk through trade-offs clearly
* Mention bottlenecks early
* Keep system modular

---

## ✅ Summary

* Structured thinking is key
* Separate sync vs async flows
* Always justify decisions
* Focus on scalability, reliability, and trade-offs
