
---

# Single Processor with Cache Memory

## 1. Background

* **1980s computers**: CPU and RAM only.
* **1990s computers**: CPUs became ~10× faster, but RAM only ~50% faster.
* Result: CPUs often sat idle, waiting for RAM.

**Analogy**: CPU = sports car, RAM = slow lorry. The car is fast, but often stuck waiting.

---

## 2. The Role of Cache

To solve this bottleneck, designers introduced **cache memory**:

* The word *cache* comes from the French *caché* (hidden).
* Cache sits between the **CPU registers** and **main memory**.

### How it works:

* When data is fetched from RAM, it’s also stored in the cache.
* If the CPU needs that data again soon:

  * **Cache hit** → Data is served instantly from cache.
  * **Cache miss** → Data must be fetched from RAM, but will then be cached for next time.

---

## 3. Write Operations and Performance

* Without cache: CPU waits while data is written to RAM.
* With cache: CPU writes to cache and continues working.

  * The cache later updates RAM in the background.
* This decoupling greatly improves performance.

---

## 4. Cache Characteristics

* **Location**: Physically very close to the CPU (today, usually on the same chip).
* **Speed**: Built from **static RAM (SRAM)** → much faster than the **dynamic RAM (DRAM)** used in main memory.
* **Cost**: More expensive and power-hungry than DRAM.
* **Size**: Much smaller than RAM (e.g., 1 MB cache per 1 GB RAM).

  * More cache = better performance, but higher cost and power consumption.

---

## 5. Cache Controller and Cache Lines

* A **cache controller** manages data transfers.
* Data moves between RAM and cache in fixed-size blocks called **cache lines**.
* Modern cache lines are typically **64 bytes** (512 bits, or ~8 machine words).
* Each cache line maps to a memory address so the controller knows where to find data.

---

## 6. Key Terms

* **Cache hit**: Requested data found in cache → very fast.
* **Cache miss**: Data not in cache → must be fetched from RAM.
* **Latency**: Time delay before data is available (cache reduces latency).

---

## 7. Summary

* CPU performance quickly outpaced RAM in the 1990s, causing delays.
* Cache was introduced to bridge this gap.
* Cache provides faster access to frequently used data, reduces CPU idle time, and enables more efficient multithreading and overall system performance.

---
