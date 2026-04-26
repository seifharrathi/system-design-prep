# Common System Design Interview Questions

This section contains common questions asked during system design interviews, along with guidance on how to answer them.

---

## 📋 Requirements

* What are the functional requirements?
* What are the non-functional requirements?
* What assumptions are you making?

👉 How to answer:

* Clearly define what the system should do
* Mention scale, latency, and consistency
* State assumptions explicitly

---

## 🏗️ High-Level Design

* Can you design the system architecture?
* What are the main components?
* How do they interact?

👉 How to answer:

* Start simple (API → Service → DB)
* Explain each component’s role
* Keep the architecture clear and logical

---

## 🔍 Deep Dive

* How do you prevent race conditions?
* How do you ensure consistency?
* How do you handle high traffic?

👉 How to answer:

* Talk about locks, idempotency, transactions
* Mention strong vs eventual consistency
* Use async processing when needed

---

## 💾 Data

* What database would you use?
* How do you scale it?
* How do you model the data?

👉 How to answer:

* Justify SQL vs NoSQL
* Mention indexing, read replicas, sharding
* Keep schema simple and clear

---

## ⚡ Performance

* How do you reduce latency?
* Where would you use caching?

👉 How to answer:

* Use caching (Redis)
* Use CDNs for static content
* Optimize database queries

---

## 🔄 Failure Handling

* What happens if a service fails?
* How do you retry failed operations?

👉 How to answer:

* Retries with backoff
* Dead Letter Queue (DLQ)
* Timeouts and circuit breakers

---

## 🧠 Trade-offs

* Why did you choose this design?
* What are the drawbacks?

👉 How to answer:

* Always explain “why”
* Mention alternatives
* Be honest about limitations

---

## 🚀 Scaling

* How would this system handle 10M users?

👉 How to answer:

* Horizontal scaling
* Load balancing
* Caching + database scaling
* Async processing

---

## 🎯 Key Tip

Don’t just answer the question —
👉 explain your reasoning and trade-offs.

---

## ⚠️ Common Mistakes

* Giving generic answers without context
* Not justifying design choices
* Ignoring scale and constraints
* Overcomplicating the system

---

## 🧪 How to Practice

* Pick a question
* Answer it out loud
* Use the answer framework
* Review and improve
