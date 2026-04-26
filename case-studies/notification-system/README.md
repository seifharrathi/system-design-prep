# 🔔 Notification System (Multi-Channel: SMS, Email, Push)

---

## 🎤 Interview Scenario

**Interviewer:**

> Design a notification system that can send messages via multiple channels (SMS, Email, Push) and handle high throughput reliably.

---

## 🤔 Clarifying Questions (What I ask)

* What channels are supported? (SMS, Email, Push, etc.)
* Do we need real-time delivery or eventual is fine?
* What is the expected scale (messages/sec)?
* Should users be able to opt-in/out?
* Do we need retries and delivery guarantees?

---

## ✅ Assumptions

* System must support high throughput (millions of messages)
* Eventual consistency is acceptable
* Messages should not be lost (high reliability)
* External providers (SMS, Email, Push) are used
* Retries are required for failures

---

## 1. 📋 Requirements

### ✅ Functional Requirements

* Send notifications (SMS, Email, Push)
* Receive notifications (user side)
* Enable/disable notifications
* Support multiple providers
* Template-based notifications

---

### ⚙️ Non-Functional Requirements

* High availability
* High scalability
* High throughput
* Reliability (no message loss)
* Fault tolerance

---

### 🚫 Out of Scope

* User management
* Advanced analytics
* Monitoring/logging

---

## 2. 📊 Estimations

* Messages/day: 100M+
* Peak: 1M messages/sec
* Channels: SMS, Email, Push
* Retry rate: ~1–5%

---

## 3. 🧩 Core Entities

* **User**

  * id, notification_enabled

* **Device**

  * id, user_id, device_token, type

* **Notification**

  * id, user_id, status, sent_at

* **Template**

  * id, content, type

---

## 4. 🔌 API Design

```http
POST /notifications/send
PUT /notifications/settings
```

---

## 5. 🏗️ High-Level Architecture

### Components:

* **API Gateway**

  * Authentication, routing, rate limiting

* **Notification Service**

  * Core orchestration logic

* **Notification Handler**

  * Validates and prepares messages

* **Priority Queue**

  * Buffers incoming requests

* **Kafka (Message Broker)**

  * Distributes messages across channels

💡 Note:
Kafka decouples producers and consumers, allowing the system to handle high throughput and failures independently.

---

* **Channel Handlers**

  * SMS Handler
  * Email Handler
  * iOS Handler
  * Android Handler

💡 Note:
Separating handlers per channel allows independent scaling and failure isolation.

---

* **External Providers**

  * SMS, Email, Push services

⚠️ Real-world Constraint:
External providers often have rate limits and may throttle requests.

---

* **Database (PostgreSQL)**

  * Stores user/device info

* **NoSQL (MongoDB)**

  * Stores templates

* **Redis**

  * Caching (templates, user preferences)

---

## 🖼️ Architecture Diagram

![System Design](./diagram.png)

---

## 6. 🔄 Data Flow

### 📩 Send Notification Flow

1. Client → API Gateway
2. → Notification Handler (validation)
3. → Priority Queue
4. → Notification Service
5. → Fetch template (Redis / DB)
6. → Publish event to Kafka
7. → Kafka routes to channel topic

⚠️ Real-world Constraint:
High traffic may require throttling to avoid overwhelming downstream systems.

---

### 📤 Delivery Flow

1. Kafka → Channel Handler (SMS / Email / Push)
2. Handler → External Provider
3. If success → update status
4. If failure → retry
5. If max retries exceeded → send to Dead Letter Queue

⚠️ Edge Case:
A message may be delivered multiple times due to retries → requires idempotency handling.

---

## 7. 🔒 Consistency & Reliability

* At-least-once delivery
* Retry mechanism with backoff
* Dead Letter Queue for failed messages
* Idempotency handling to avoid duplicates

💡 Note:
At-least-once delivery ensures no message loss, but duplicates must be handled.

---

## 8. 🚀 Scaling Strategy

* Kafka partitions → parallel processing
* Stateless services → horizontal scaling
* Separate queues per priority
* Redis caching → reduce DB load
* Independent scaling per channel

🧠 Trade-off:
Kafka improves scalability but introduces operational complexity (partitioning, monitoring).

---

## 9. 🔥 Failure Handling

* Provider failure → retry
* Service crash → Kafka retains messages
* Message failure → DLQ
* Temporary issues → exponential backoff

⚠️ Real-world Constraint:
External providers can fail unpredictably or return errors intermittently.

---

## 10. ⚠️ Bottlenecks

* Kafka lag under high load
* External provider rate limits
* Hot users (many notifications)
* Retry storms

💡 Note:
Hot users or large campaigns can create uneven load across partitions.

---

## 11. 🧠 Trade-offs

* At-least-once delivery → possible duplicates
* Kafka adds complexity but ensures durability
* Eventual consistency vs real-time delivery
* Multiple handlers increase flexibility but add overhead

💡 Insight:
In distributed systems, avoiding data loss is usually more important than avoiding duplicates.

---

## 🎤 Interview Discussion

### Common Questions

* Why use Kafka instead of direct calls?
* How do you ensure messages are not lost?
* How do you handle retries?
* What happens if a provider is down?

---

### How to Answer

* Kafka decouples services and ensures durability
* Use retries + DLQ for reliability
* Use idempotency to avoid duplicates
* Use separate handlers for each channel

---

## 🎯 Key Design Decisions

* Use Kafka for decoupling and scalability
* Separate handlers per channel
* Use DLQ for failure handling
* Use caching for templates and user preferences

---

## 📈 Example Scale

* 100M messages/day
* 1M messages/sec peak
* Multiple channels
* High availability

---

## ⚠️ Common Mistakes

* Sending notifications synchronously (does not scale)
* Not handling retries and failures
* Ignoring provider rate limits
* Not designing for idempotency
* Coupling notification logic with business logic

---

## ✅ Summary

* Use event-driven architecture for scalability
* Kafka ensures reliable message delivery
* Retry + DLQ handle failures
* Separate channels for flexibility
