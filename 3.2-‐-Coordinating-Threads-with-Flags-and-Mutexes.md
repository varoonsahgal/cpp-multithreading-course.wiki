
# Coordinating Threads with Flags and Mutexes

---

## 🔎 The Scenario

We want to simulate a program with **three threads**:

1. **Fetcher Thread** → downloads (simulated) data.
2. **Progress Bar Thread** → shows how much data has been received so far.
3. **Processor Thread** → waits until the download is complete, then processes the data.

These threads must:

* **Share data** safely (avoid data races).
* **Coordinate** so that each knows when to work or wait.

---

## ⚠️ The Problems

1. **Data races** → multiple threads reading/writing shared data.

   * Solution: use **mutexes** to protect shared variables.
2. **Busy waiting** → if a thread loops endlessly checking a flag, it wastes CPU.

   * Solution: unlock the mutex, sleep briefly, then try again.
   * Use `std::unique_lock` instead of `lock_guard`, because we need `unlock()`.

---

## 🔄 Hot Loops (Busy Waiting)

* A **hot loop** is when a thread repeatedly checks a condition (like a boolean flag) as fast as it can.
* Example:

```cpp
while (!update_progress) {
    // keep checking forever
}
```

* **Problems with hot loops**:

  * Wastes CPU time (can spin millions of times per second).
  * Blocks other threads, especially if the loop keeps a mutex locked.
  * Increases power consumption (CPU core runs at 100%).
  * Can lead to **infinite loops** if the condition is never updated.

👉 Fix:

* Release the mutex, **sleep briefly**, then retry.
* This reduces CPU usage and lets other threads run:

```cpp
while (true) {
    std::unique_lock<std::mutex> lock(dataMutex);
    if (update_progress) { /* do work */ }
    lock.unlock();
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
}
```

* Even better: use **condition variables** (covered next).

---

## 🧩 Shared Variables

* **Data string**: shared between fetcher, progress bar, and processor.
* **update\_progress (bool)**: set `true` when new data arrives.
* **completed (bool)**: set `true` when download finishes.
* **Mutexes**: protect these shared variables.

---

## 💻 Code Sketch

### Shared Data

```cpp
std::string data;         // shared string
bool update_progress = false;
bool completed = false;

std::mutex dataMutex;     // protects data + update_progress
std::mutex completedMutex; 
```

### Fetcher Thread (simulated download)

```cpp
void fetcher() {
    for (int i = 0; i < 3; ++i) {
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
        std::unique_lock<std::mutex> lock(dataMutex);
        data += "chunk";           // append data
        update_progress = true;    // signal progress
    }
    // Mark as complete
    std::lock_guard<std::mutex> lock(completedMutex);
    completed = true;
}
```

### Progress Bar Thread

```cpp
void progressBar() {
    while (true) {
        std::unique_lock<std::mutex> lock(dataMutex);
        if (update_progress) {
            std::cout << "Progress: " << data.size() << " bytes\n";
            update_progress = false; // reset flag
        }
        lock.unlock();
        std::this_thread::sleep_for(std::chrono::milliseconds(50));

        // Exit if download finished
        std::lock_guard<std::mutex> doneLock(completedMutex);
        if (completed) break;
    }
}
```

### Processor Thread

```cpp
void processor() {
    while (true) {
        std::lock_guard<std::mutex> lock(completedMutex);
        if (completed) break; // wait until finished
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
    }
    std::lock_guard<std::mutex> lock(dataMutex);
    std::cout << "Processing final data: " << data << "\n";
}
```

---

## ✨ Key Takeaways

* Use **mutexes** to protect shared data.
* Use **flags (bools)** to coordinate thread activity.
* Avoid **hot loops** (busy waiting) — they waste CPU and block progress.
* Use `std::unique_lock` if you need to unlock/relock inside a loop.
* This approach works, but it’s clunky → better solution: **condition variables**.

---

✅ **Student Exercise**:

* Add a hot loop (remove the sleep) and check CPU usage → what happens?
* Put the sleep back → how does CPU usage change?
* Why is a condition variable a better approach?

---
