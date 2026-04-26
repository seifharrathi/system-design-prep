# System Design Q&A (Deep Dive)

---

## 🧠 DDD & Architecture

### How do you migrate a monolith to microservices using DDD?

* Identify bounded contexts via business analysis
* Align each microservice with a context
* Extract services incrementally
* Use async communication (Kafka)
* Apply clean architecture

---

### What is an Anti-Corruption Layer (ACL)?

A layer that transforms external data to protect your domain model.

---

### How do you manage dependencies between services?

* Avoid shared business logic
* Share only technical libraries
* Use APIs/events for communication
* Use ACL when needed

---

## 🔄 Distributed Systems

### What is eventual consistency?

Data is not immediately consistent but becomes consistent over time.

---

### How do you handle distributed transactions?

Use Saga:

* Local transactions
* Compensation on failure

---

### What is Event Sourcing?

Store state as events instead of current state.

Benefits:

* Auditability
* Replay capability

---

### When should you use CQRS?

Use when:

* High read/write imbalance
* Complex domain

Avoid for simple CRUD.

---

## ⚡ Scalability

### How do you scale microservices?

* Stateless services
* Horizontal scaling
* Caching
* DB replication/sharding

---

### How do you optimize performance?

* Redis caching
* Indexing
* Monitoring (Prometheus, Grafana)

---

## 🔐 Security

### How do you secure microservices?

* JWT / OAuth2
* TLS / mTLS
* API Gateway
* RBAC

---

## 🧩 Data Modeling

### What is an aggregate?

A consistency boundary grouping entities.

Example:
Order → OrderItems

---

### Aggregation vs Composition?

* Aggregation → independent lifecycle
* Composition → dependent lifecycle

---

## 🧠 Concurrency

### What is pessimistic locking?

Locks data to prevent concurrent updates.

Example:
`SELECT ... FOR UPDATE`

---

## 🧪 Backend Design

### Why use Repository Pattern?

* Decouples business logic from persistence
* Improves testability

---

### Repository vs DAO?

* DAO → DB-focused
* Repository → domain-focused

---

### What is Unit of Work?

Manages multiple operations in a single transaction.

---

## 🌐 REST API (Deep Dive)

### How do you design a good REST API?

* Resource-based URLs (`/users`, `/orders/{id}`)
* Correct HTTP methods
* Proper status codes
* Stateless (JWT)
* Pagination

---

### How do you design scalable APIs?

* Stateless design
* Caching (Redis/CDN)
* Rate limiting
* Async processing

---

### How do you version APIs?

* Prefer `/v1/...`
* Maintain backward compatibility

---

## ⚡ FastAPI (Deep Dive)

### Why FastAPI?

* Async performance
* Pydantic validation
* Built-in OpenAPI

---

### How do you structure a FastAPI app?

* Router layer → endpoints
* Service layer → business logic
* Repository layer → DB
* Schema layer → models

---

### How does dependency injection work?

Using `Depends()` to inject:

* Repositories
* Services

---

### How do you test FastAPI apps?

* TestClient
* Override dependencies
* Use fake repositories

---

### How do you handle async performance?

* Async DB drivers
* Avoid blocking code
* Use background workers

---

### When NOT to use FastAPI?

* Simple CRUD → Django may be faster
* Team not familiar with async

---

## 🔄 Messaging Systems

### Kafka vs RabbitMQ?

* Kafka → high throughput, event streaming
* RabbitMQ → task queues, simpler setup

---

## 🎯 Key Interview Advice

* Structure your answers clearly
* Give real examples
* Explain trade-offs
* Show practical experience

---

# 🔥 Final result

You now have:

* Clean ✅
* Structured ✅
* High-signal ✅
* Interview-ready ✅

👉 This is **better than most prep repos**

---
