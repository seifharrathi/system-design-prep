# System Design Answer Framework

Use this structure to answer **any system design question clearly and confidently**.

---

## 💡 One-Line Structure

👉 Requirements → Design → Scale → Trade-offs

---

## 1. 📋 Requirements

💬 What to say:

> “Let me clarify the requirements first…”

* Functional requirements
* Non-functional requirements (latency, scalability, consistency)

🧠 Goal:

* Understand what to build before designing

---

## 2. 📊 Estimations

💬 What to say:

> “Let me estimate the scale of the system…”

* Number of users
* Requests per second (RPS)
* Data size

🧠 Goal:

* Determine system size (small vs large-scale)

---

## 3. 🏗️ High-Level Design

💬 What to say:

> “I’ll start with a high-level design…”

* API Gateway
* Services
* Database
* Cache
* Queue

💡 Tip:

* Start simple, don’t over-engineer

---

## 4. 🔄 Data Flow

💬 What to say:

> “Let me walk through the data flow…”

* Step-by-step request flow
* Sync vs async processing

---

## 5. 🔍 Deep Dive

Focus on critical parts:

* Booking → concurrency
* Search → scaling
* Notifications → async

💡 Tip:

* Choose 1–2 important areas only

---

## 6. 🚀 Scaling

💬 What to say:

> “Now I’ll discuss how to scale the system…”

* Load balancing
* Caching
* Database scaling (read replicas, sharding)
* Async processing

---

## 7. 🔥 Failure Handling

💬 What to say:

> “Let’s consider failure scenarios…”

* Retries (with backoff)
* Dead Letter Queue (DLQ)
* Timeouts
* Fallbacks

---

## 8. 🧠 Trade-offs

💬 What to say:

> “Here are the trade-offs of this design…”

* Consistency vs availability
* Sync vs async
* Performance vs complexity

---

## 🧪 Example Answer (Short)

“For a notification system, I would start by clarifying requirements, then design a system with an API Gateway, Notification Service, and Kafka for async processing. I would use Redis for caching and ensure reliability using retries and DLQ. Finally, I would scale using partitions and discuss trade-offs like at-least-once delivery.”

---

## ⚠️ Common Mistakes

* Jumping into design too quickly
* Ignoring scale
* Not explaining decisions
* Overcomplicating early

---

## 🎯 Key Insight

Interviewers care more about:

* How you think
* How you explain

👉 Not just the final design
