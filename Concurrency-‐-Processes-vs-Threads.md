
# Concurrency – Processes vs Threads

## Recap

* Concurrency can be achieved with **multiple processes** or **multiple threads**.
* Both allow activities to run concurrently, but they differ in cost, complexity, and how they share data.

---

## Single-Threaded Concurrency (via Multiple Processes)

* Each **process** runs independently with a single thread of execution (starting at `main()` and ending at program exit).
* To achieve concurrency, you start **multiple processes**.
* Example:

  * One process performs the main computation.
  * Another process displays a progress counter.
  * They must communicate using **inter-process communication (IPC)**.

### Key Points

* **Isolation**: Each process has its own private memory space (no accidental interference).
* **Flexibility**: Processes can run on different machines (enabling load balancing).
* **Costs**:

  * Creating a new process is slower and more memory-intensive.
  * IPC is complex and not directly supported in standard C++.

---

## Multi-Threaded Concurrency (via Threads)

* One process contains **multiple threads**.
* Each thread has its own execution path (stack and processor state).
* Example:

  * Main thread does the computation.
  * A worker thread shows the progress bar.
  * The threads share data directly within the same program.

### Key Points

* **Lightweight**: Threads are faster to create, switch, and use less memory than processes.
* **Shared Memory**: All threads see the same global data → easy communication.
* **Risks**:

  * Threads can accidentally overwrite or corrupt each other’s data.
  * Requires synchronization (mutexes, locks, etc.) to prevent errors.

---

## Advantages of Concurrency

* **Responsiveness** → Programs remain interactive even during long tasks.
* **Throughput** → Better performance, especially with many users or workloads.
* **Separation of Concerns** → Different tasks can run independently.
* **Hardware Utilization** → Threads can run on multiple cores in parallel.

---

## Disadvantages of Concurrency

* **Complexity** → Code is harder to write, debug, and reason about.
* **Bugs** → Data races, deadlocks, and other concurrency errors are common.
* **Overheads** → Synchronization and thread management can reduce performance.
* **Not Always Faster** → More threads ≠ guaranteed speedup; sometimes the overhead outweighs benefits.

---

✅ **Summary**:
Processes provide isolation but are heavy and harder to connect. Threads are lightweight and efficient but require careful coordination. Always measure whether concurrency truly benefits your program before using it.


