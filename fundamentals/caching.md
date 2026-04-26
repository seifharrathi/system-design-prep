# Caching

Caching is the technique of storing frequently accessed data in a fast storage layer to reduce latency and system load.

---

## 🚀 Why Caching Matters

* Improves response time
* Reduces database load
* Handles high traffic efficiently
* Lowers system cost

---

## ⚡ Where Caching is Used

### 1. Client-side (Browser Cache)

* Stores static assets (HTML, CSS, JS)

---

### 2. CDN (Content Delivery Network)

* Caches content closer to users geographically

---

### 3. Application Cache

Caching at the application level using in-memory data stores or language-specific tools.

**Common tools:**

* Redis
* Memcached

---

#### 🔹 Python-specific caching

Python provides built-in and library-based caching options:

##### `functools.lru_cache`

Used for caching function results in memory.

```python
from functools import lru_cache

@lru_cache(maxsize=100)
def get_user(user_id):
    # simulate expensive operation
    return fetch_from_database(user_id)
```

**Use case:**

* Caching expensive computations
* Repeated function calls with same inputs

---

##### Django Cache Framework

If using Django, it provides built-in caching support.

```python
from django.core.cache import cache

cache.set("key", "value", timeout=60)
value = cache.get("key")
```

Supports:

* Redis
* Memcached
* Local memory cache

---

##### Flask-Caching

Used in Flask applications.

```python
from flask_caching import Cache

cache = Cache(config={'CACHE_TYPE': 'simple'})
cache.init_app(app)

@cache.cached(timeout=60)
def get_data():
    return "expensive result"
```

---

**When to use Python-level caching:**

* Small-scale systems
* Function-level optimization
* Reducing repeated computations

**Limitations:**

* Not distributed (unless backed by Redis/Memcached)
* Limited scalability compared to external cache systems

---

### 4. Database Cache

* Query results or frequently accessed rows

---

## 🧠 Common Caching Strategies

### 1. Cache-Aside (Lazy Loading)

Application checks cache first, then database.

**Flow:**

1. Check cache
2. If miss → fetch from DB
3. Store in cache
4. Return response

**Pros:**

* Simple
* Only caches needed data

**Cons:**

* Cache miss latency
* Stale data risk

---

### 2. Write-Through Cache

Data is written to cache and database at the same time.

**Pros:**

* Cache always up-to-date

**Cons:**

* Slower writes
* Unnecessary caching

---

### 3. Write-Back (Write-Behind)

Write to cache first, database later (async).

**Pros:**

* Fast writes

**Cons:**

* Risk of data loss
* Complex consistency handling

---

### 4. Read-Through Cache

Cache itself fetches data from DB on miss.

**Pros:**

* Simpler application logic

**Cons:**

* Less control over caching behavior

---

## 🔄 Cache Eviction Policies

When cache is full, data must be removed:

* **LRU (Least Recently Used)** → most common
* **LFU (Least Frequently Used)**
* **FIFO (First In First Out)**

---

## ⏱️ Cache Expiration

* TTL (Time To Live)
* Helps prevent stale data
* Must balance freshness vs performance

---

## ⚠️ Common Problems

### 1. Cache Miss

* Data not found → slower response

---

### 2. Cache Stampede

Many requests hit DB simultaneously on cache miss

**Solutions:**

* Locking
* Request coalescing

---

### 3. Cache Invalidation (Hard Problem 🚨)

Keeping cache consistent with database

**Solutions:**

* TTL expiration
* Write-through strategy
* Event-based invalidation

---

### 4. Stale Data

Cache returns outdated information

---

## 🧩 When NOT to Use Caching

* Frequently changing data
* Strong consistency requirements
* Low-read systems

---

## 🧠 Trade-offs

| Factor      | Impact              |
| ----------- | ------------------- |
| Performance | Improves            |
| Complexity  | Increases           |
| Consistency | Harder to maintain  |
| Cost        | Adds infrastructure |

---

## 🎯 Interview Tips

* Always mention **cache-aside** first (default choice)
* Talk about **TTL + invalidation**
* Mention **Redis or Memcached**
* Discuss **cache hit vs miss**
* Bring up **cache stampede** (this impresses interviewers)

---

## ✅ Summary

* Caching improves performance and scalability
* Cache-aside is the most commonly used strategy
* Cache invalidation is the biggest challenge
* Always consider trade-offs between speed and consistency
