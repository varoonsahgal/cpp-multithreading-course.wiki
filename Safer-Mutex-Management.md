Here’s a **student handout** for your transcript, written as a teaching aid. It explains the **problem with raw `mutex` + exceptions**, and how **`std::lock_guard`** solves it using RAII. I’ve included **code samples** that students can run and compare.

---

# Safer Mutex Management with `std::lock_guard`

---

## ⚠️ The Problem: Exceptions + Mutexes

* Normally, we **lock a mutex before a critical section** and **unlock afterwards**.
* But if an **exception is thrown inside the critical section**, the `unlock()` call may never run.
* This leaves the mutex **permanently locked** → all other threads block forever → program hangs.

### Example (Unsafe Code)

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx;

void unsafeTask() {
    try {
        mtx.lock(); // lock before critical section
        std::cout << "Thread " << std::this_thread::get_id() << " working...\n";

        throw std::runtime_error("Something went wrong!"); 
        // If exception happens here, unlock() below is skipped!

        mtx.unlock(); // this is never reached
    }
    catch (const std::exception& e) {
        std::cout << "Caught: " << e.what() << "\n";
        // Mutex is STILL locked → other threads will block forever!
    }
}

int main() {
    std::thread t1(unsafeTask);
    std::thread t2(unsafeTask);

    t1.join();
    t2.join();
}
```

👉 One thread throws an exception → forgets to unlock → program deadlocks.

---

## ✅ The Solution: `std::lock_guard`

* **RAII (Resource Acquisition Is Initialization):**

  * Constructor acquires the lock.
  * Destructor releases the lock automatically.
* Even if an exception is thrown, the **destructor still runs** during stack unwinding.
* No risk of forgetting to unlock.

### Example (Safe Code)

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx;

void safeTask() {
    try {
        std::lock_guard<std::mutex> lock(mtx);
        // Mutex locked automatically here

        std::cout << "Thread " << std::this_thread::get_id() << " working...\n";

        throw std::runtime_error("Something went wrong!");
        // Exception thrown → lock_guard destructor is still called

    } catch (const std::exception& e) {
        std::cout << "Caught: " << e.what() << "\n";
        // Mutex was unlocked automatically when leaving scope
    }
}

int main() {
    std::thread t1(safeTask);
    std::thread t2(safeTask);

    t1.join();
    t2.join();
}
```

👉 Now, even if a thread throws, the **mutex is always released**.

---

## 🔍 How `lock_guard` Works

* **Constructor:** `std::lock_guard<std::mutex> guard(mtx);` → locks the mutex.
* **Destructor:** Called automatically when `guard` goes out of scope → unlocks the mutex.
* Works even if the scope ends **due to an exception**.

---

## ⚠️ Limitation of `lock_guard`

* Mutex stays locked until the **end of the scope**.
* If there’s extra code after the critical section (but still inside the scope), other threads are blocked unnecessarily.

👉 Later, we’ll see other tools (`std::unique_lock`) that give more flexibility.

---

## ✨ Key Takeaways

1. Using raw `mutex.lock()` / `unlock()` is error-prone → can deadlock on exceptions.
2. `std::lock_guard` solves this by **unlocking automatically** when the guard goes out of scope.
3. Always prefer RAII-style wrappers over manual lock/unlock.

---

✅ **Practical Exercise for Students:**

* Run the **unsafe code**: notice how the program hangs.
* Run the **safe code**: see that both threads continue, even with exceptions.
* Modify the safe code: add extra work **after the lock\_guard goes out of scope**. Notice how other threads can run sooner.

---

