# 🎟️ Event Ticketing System (Ticketmaster-like)

---

## 🎤 Interview Scenario

**Interviewer:**

> Design a system like Ticketmaster where users can search for events and book tickets.

---

## 🤔 Clarifying Questions (What I ask)

Before starting the design, I clarify:

* What scale are we targeting (users, traffic)?
* Do we need real-time seat availability?
* Is preventing double booking critical?
* What payment methods are supported?
* Are cancellations/refunds required?

---

## ✅ Assumptions

* High traffic spikes for popular events
* Strong consistency required for booking
* Search can be eventually consistent
* External payment system is used (e.g., Stripe)

---

## 1. 📋 Requirements

### ✅ Functional Requirements

* Users can search for events
* Users can view event details
* Users can reserve tickets
* Users can complete payments
* Users receive booking confirmation

---

### ⚙️ Non-Functional Requirements

* Low latency search (< 200ms)
* High availability (99.9%+)
* Strong consistency for booking
* High scalability (traffic spikes)
* High throughput

---

### 🚫 Out of Scope

* Refunds and cancellations
* Analytics and monitoring

---

## 2. 📊 Estimations

* Daily active users: 10M
* Events: 1M
* Peak traffic: 50K requests/sec
* Concurrent bookings: 100K
* Data growth: TBs/year

---

## 3. 🧩 Core Entities

* **User** → id, email
* **Event** → id, name, venue_id
* **Ticket** → id, event_id, price, status, user_id
* **Venue / Performer** → metadata

---

## 4. 🔌 API Design

```http id="q1z8ds"
GET /events/{eventId}
GET /search?term=&location=

POST /booking/reserve
POST /booking/payment
```

---

## 5. 🏗️ High-Level Architecture

### Components:

* **API Gateway**

  * Authentication, routing, rate limiting

* **Search Service**

  * Uses Elasticsearch for fast search

💡 Note:
Search is separated from booking because it is read-heavy and can tolerate eventual consistency.

---

* **Event Service**

  * Manages event data

* **Booking Service**

  * Handles reservation + payment

---

* **Database (PostgreSQL)**

  * Source of truth

* **Redis**

  * Cache + distributed lock

💡 Note:
Redis is used for locking because it provides low-latency coordination between services.

---

* **Payment Service**

  * External system (Stripe)

⚠️ Real-world Constraint:
Payment providers can fail or have rate limits, requiring retries and fallback handling.

---

## 🖼️ Architecture Diagram

Below is the high-level design:

![System Design](./diagram.png)

---

## 6. 🔄 Data Flow

### 🔍 Search Flow

1. Client → API Gateway
2. → Search Service
3. → Elasticsearch
4. Return results

---

### 🎟️ Booking Flow

1. User selects ticket
2. Booking Service tries to acquire Redis lock
3. If lock acquired → reserve ticket
4. Call payment service
5. If success → mark ticket as booked
6. If failure → release ticket

⚠️ Edge Case:
If a user holds a ticket but doesn’t complete payment, the ticket must be released after a timeout.

---

💡 Note:
The Redis lock ensures only one user can reserve a ticket at a time.

---

## 7. 🔒 Consistency & Concurrency

* Redis distributed lock prevents double booking
* TTL ensures temporary reservation
* Idempotency keys prevent duplicate requests
* DB transactions ensure correctness

🧠 Trade-off:
Strong consistency is required for booking, even if it increases latency.

---

## 8. 🚀 Scaling Strategy

* Stateless services → horizontal scaling
* Elasticsearch → scalable search
* Redis → fast locking + caching
* DB:

  * Read replicas
  * Sharding (if needed)
* CDN for static content

🧠 Trade-off:
Separating search and booking improves scalability but adds system complexity.

---

## 9. 🔥 Failure Handling

* Payment failure → release ticket
* Lock expiration → ticket becomes available
* Service crash → retry with idempotency
* External service failure → retry with backoff

⚠️ Real-world Constraint:
Network failures or payment delays can lead to temporary inconsistencies.

---

## 10. ⚠️ Bottlenecks

* DB under heavy booking load
* Redis contention during high-demand events
* Hot events causing uneven traffic
* Search indexing delays

💡 Note:
Popular events can create traffic spikes that stress specific components.

---

## 11. 🧠 Trade-offs

* Strong consistency vs availability
* Redis lock adds latency but ensures correctness
* Elasticsearch is eventually consistent
* External payment adds dependency

💡 Insight:
Preventing double booking is more important than minimizing latency in booking systems.

---

## 🎤 Interview Discussion

### Common Questions

* How do you prevent double booking?
* How do you handle traffic spikes?
* What happens if payment fails?
* How do you scale search?

---

### How to Answer

* Use Redis lock → prevent race conditions
* Use async processing → handle spikes
* Use retries + idempotency → ensure reliability
* Separate search and booking systems

---

## 🎯 Key Design Decisions

* Separate read-heavy (search) from write-heavy (booking)
* Use distributed locking for concurrency
* Use Elasticsearch for fast search
* Use stateless services for scaling

---

## 📈 Example Scale

* 10M users
* 50K requests/sec peak
* 100K concurrent bookings
* 99.9% availability

---

## ⚠️ Common Mistakes

* Ignoring concurrency and double booking issues
* Not releasing tickets after failed payment
* Treating search and booking the same (they have different requirements)
* Not handling traffic spikes for popular events

---

## ✅ Summary

* Prevent double booking using distributed locks
* Handle high traffic with scalable architecture
* Separate system concerns (search vs booking)
* Design for failures and retries
