# Scalability

Scalability is the ability of a system to handle increased load (users, traffic, data) without degrading performance.

---

## 🚀 Types of Scalability

### 1. Vertical Scaling (Scaling Up)

Increasing the resources of a single machine.

**Examples:**

* Adding more RAM
* Upgrading CPU

**Pros:**

* Simple to implement
* No major architecture changes

**Cons:**

* Hardware limits
* Single point of failure
* Expensive at scale

---

### 2. Horizontal Scaling (Scaling Out)

Adding more machines to distribute load.

**Examples:**

* Adding more servers behind a load balancer

**Pros:**

* Better fault tolerance
* Practically unlimited scaling
* Cost-effective long term

**Cons:**

* More complex system design
* Requires distributed systems handling

---

## ⚖️ Vertical vs Horizontal

| Feature           | Vertical Scaling | Horizontal Scaling |
| ----------------- | ---------------- | ------------------ |
| Complexity        | Low              | High               |
| Scalability Limit | Limited          | High               |
| Fault Tolerance   | Low              | High               |
| Cost Efficiency   | Low (at scale)   | High               |

---

## 📈 Key Concepts in Scalability

### 1. Load Balancing

Distributes incoming requests across multiple servers.

**Why it matters:**

* Prevents overload on a single server
* Improves availability

---

### 2. Caching

Stores frequently accessed data in fast storage.

**Examples:**

* Redis
* CDN

**Benefits:**

* Reduces database load
* Improves response time

---

### 3. Database Scaling

#### Read Replicas

* Multiple copies of database for read operations

#### Sharding

* Splitting data across multiple databases

---

### 4. Asynchronous Processing

Using queues to process tasks in the background.

**Examples:**

* Email sending
* Notifications

**Tools:**

* Kafka
* RabbitMQ

---

## 🔥 Bottlenecks in Scaling

Common issues when systems grow:

* Database becoming slow
* Network latency
* CPU/memory limits
* Single point of failure

---

## 🧠 Trade-offs

Scaling introduces trade-offs:

* Consistency vs Availability (CAP theorem)
* Complexity vs Performance
* Cost vs Reliability

---

## 🎯 Interview Tips

* Always clarify **scale** (users, requests/sec)
* Start with a simple design, then scale it
* Mention **bottlenecks early**
* Explain **trade-offs clearly**

---

## ✅ Summary

* Vertical scaling is simple but limited
* Horizontal scaling is complex but powerful
* Real systems use a combination of both
* Good system design = identifying bottlenecks + applying the right scaling strategy
