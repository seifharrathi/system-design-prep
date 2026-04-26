# How to Approach System Design Interviews

## 🧠 Step 1: Clarify Requirements

Always start by asking:

* What are the functional requirements?
* What are the non-functional requirements?
* What scale are we designing for?

---

## 🧱 Step 2: Define Core Components

Identify:

* Services
* Databases
* External systems

---

## 🏗️ Step 3: High-Level Design

Draw a simple architecture:

User → API Gateway → Services → DB

---

## 🔄 Step 4: Define Data Flow

Explain:

* How requests move through the system
* Sync vs async flows

---

## 🚀 Step 5: Scale the System

* Add caching
* Add load balancing
* Add replication/sharding

---

## ⚠️ Step 6: Handle Failures

* What if service crashes?
* What if DB is down?
* What if payment fails?

---

## 🧠 Step 7: Discuss Trade-offs

* Consistency vs availability
* Performance vs complexity

---

## 🎯 Key Tip

Start simple → then scale
