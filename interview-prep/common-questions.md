# Common System Design & Backend Interview Questions

This document contains high-frequency questions for backend and system design interviews.

---

## 📋 Fundamentals

### What is a microservice?

An independently deployable service responsible for a specific business capability.

---

### Why use microservices?

* Scalability
* Fault isolation
* Independent deployment

**Trade-offs:**

* Increased complexity
* Distributed system challenges

---

### What is Domain-Driven Design (DDD)?

An approach focused on modeling software around business domains using:

* Bounded Contexts
* Aggregates
* Entities

---

### What is CQRS?

Separates:

* Commands (writes)
* Queries (reads)

---

## 🏗️ Architecture

### What is an API Gateway?

A single entry point that handles routing, authentication, and rate limiting.

---

### What is Event-Driven Architecture?

Services communicate via events (Kafka, RabbitMQ), enabling loose coupling.

---

### What is Service Discovery?

Allows services to dynamically find each other.

---

## ⚡ Scalability & Performance

### How do you scale a system?

* Horizontal scaling
* Load balancing
* Caching
* DB replication/sharding

---

### How do you handle high traffic?

* Caching (Redis)
* Queues (Kafka)
* Rate limiting
* CDN

---

## 🔄 Data & Consistency

### What is eventual consistency?

Data may not be immediately consistent but will converge over time.

---

### What is a Saga?

A pattern for distributed transactions using local transactions + compensation.

---

## 💾 Databases

### SQL vs NoSQL?

* SQL → strong consistency
* NoSQL → scalability

---

### What is sharding?

Splitting data across multiple databases.

---

## 🔐 Security

### How do you secure microservices?

* JWT / OAuth2
* TLS / mTLS
* API Gateway
* RBAC

---

## ⚠️ Reliability

### How do you handle failures?

* Retries
* Circuit breakers
* Timeouts
* Dead Letter Queue (DLQ)

---

## 🧠 Design Patterns

### What is Repository Pattern?

Separates data access from business logic.

---

### What is Unit of Work?

Groups operations into a single transaction.

---

### What is Anti-Corruption Layer?

Protects your domain from external systems.

---

## 🌐 REST API Design

### REST API best practices?

* Use proper HTTP methods
* Resource-based URLs
* Proper status codes
* Stateless design
* Pagination & filtering

---

### Common HTTP status codes?

* 200 → OK
* 201 → Created
* 400 → Bad request
* 401 → Unauthorized
* 404 → Not found
* 500 → Server error

---

### How do you design scalable APIs?

* Stateless
* Caching
* Rate limiting
* Pagination

---

### How do you version APIs?

* `/v1/...` (preferred)
* Header versioning

---

## ⚡ FastAPI

### Why FastAPI?

* High performance (async)
* Automatic validation (Pydantic)
* Built-in docs

---

### How does dependency injection work?

Using `Depends()` to inject services or repositories.

---

### How to structure a FastAPI project?

* routers/
* services/
* repositories/
* models/

---

### How do you handle async?

* Use `async def`
* Async DB drivers
* Avoid blocking calls

---

### How do you test FastAPI apps?

* TestClient
* Override dependencies
* Fake repositories

---

## 🎯 Interview Tip

* Clarify requirements first
* Estimate scale
* Start simple → then scale
* Always explain trade-offs

---