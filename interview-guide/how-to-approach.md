# How to Approach System Design Interviews

This guide helps you structure your thinking and communication during a system design interview.

---

## 🎯 Interview Flow

1. Clarify Requirements
2. Estimate Scale
3. High-Level Design
4. Deep Dive
5. Scaling
6. Trade-offs

---

## 🧠 Step 1: Clarify Requirements

💬 Start like this:

> “Let me clarify the requirements first…”

Ask:

* What are the functional requirements?
* What are the non-functional requirements?
* What scale are we designing for?

🧠 Checkpoint:

* Do I understand what we are building?
* Do I know the scale?

---

## 📊 Step 2: Estimate Scale

💬 What to say:

> “Let me estimate the scale of the system…”

* Number of users
* Requests per second
* Data size

🧠 Checkpoint:

* Is this a small system or large-scale system?

---

## 🏗️ Step 3: High-Level Design

💬 What to say:

> “I’ll start with a high-level design…”

Example:

User → API Gateway → Services → Database

Include:

* API Gateway
* Services
* Database
* Cache
* Queue

🧠 Checkpoint:

* Is the architecture simple and clear?

---

## 🔄 Step 4: Define Data Flow

💬 What to say:

> “Let me walk through the data flow…”

Explain:

* How requests move through the system
* Sync vs async processing

🧠 Checkpoint:

* Is the flow easy to follow?

---

## 🔒 Step 5: Handle Concurrency & Consistency

* How to prevent race conditions
* Idempotency
* Transactions / locks

💡 Example:

* Booking systems → need strong consistency

---

## 🚀 Step 6: Scale the System

💬 What to say:

> “Now I’ll discuss how to scale the system…”

* Add caching
* Add load balancing
* Add replication/sharding
* Use async processing

🧠 Checkpoint:

* Can this system handle growth?

---

## 🔥 Step 7: Handle Failures

💬 What to say:

> “Let’s consider failure scenarios…”

* What if service crashes?
* What if DB is down?
* What if external services fail?

Solutions:

* Retries
* DLQ
* Timeouts

---

## 🧠 Step 8: Discuss Trade-offs

💬 What to say:

> “Here are the trade-offs of this design…”

* Consistency vs availability
* Sync vs async
* Complexity vs performance

---

## ⚠️ Common Mistakes

* Jumping into design too quickly
* Not clarifying requirements
* Ignoring scale
* Not explaining trade-offs
* Overcomplicating early

---

## 🧪 How to Practice

1. Pick a system (e.g., notification system)
2. Follow this structure
3. Time yourself (20–30 min)
4. Review using feedback guide

---

## 🎯 Key Insight

System design interviews are not about the perfect system.

They are about:

* Clear thinking
* Structured communication
* Understanding trade-offs
