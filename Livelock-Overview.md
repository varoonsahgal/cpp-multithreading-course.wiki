
# 📝 Livelock Overview

---

## ⚠️ Deadlock Recap

* **Deadlock**: Threads are blocked forever, each waiting for the other to release resources.
* Classic case: two threads each lock one mutex and then wait on the other mutex.

👉 In deadlock, **threads stop running**.

---

## 🔁 Livelock

* **Livelock**: Threads are **not blocked** — they are actively running, but making **no progress**.
* Often caused by a *bad attempt to avoid deadlock*.

### Example: Using `try_lock()` incorrectly

* Each thread tries to lock mutexes in a different order.
* If it can’t lock the second mutex, it backs off (`try_lock` fails) and tries again.
* Both threads keep retrying, colliding forever → livelock.

---

### Code Example: Livelock with `try_lock`

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <chrono>

std::mutex m1, m2;

void threadA() {
    while (true) {
        if (m1.try_lock()) {
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            if (m2.try_lock()) {
                std::cout << "Thread A got both locks\n";
                m2.unlock();
                m1.unlock();
                break;
            } else {
                std::cout << "Thread A backing off\n";
                m1.unlock();
                std::this_thread::sleep_for(std::chrono::milliseconds(10));
            }
        }
    }
}

void threadB() {
    while (true) {
        if (m2.try_lock()) {
            std::this_thread::sleep_for(std::chrono::milliseconds(10));
            if (m1.try_lock()) {
                std::cout << "Thread B got both locks\n";
                m1.unlock();
                m2.unlock();
                break;
            } else {
                std::cout << "Thread B backing off\n";
                m2.unlock();
                std::this_thread::sleep_for(std::chrono::milliseconds(10));
            }
        }
    }
}

int main() {
    std::thread t1(threadA);
    std::thread t2(threadB);

    t1.join();
    t2.join();
}
```

👉 Both threads repeatedly back off and retry, but can still collide endlessly.
This is **livelock**: *busy but useless*.

---

## ✅ Avoiding Livelock

* Use **`std::scoped_lock`** or `std::lock()` to acquire multiple mutexes in a safe, atomic way.
* Ensures all required locks are taken together, without collisions.

### Code Example: Fix with `std::scoped_lock`

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex m1, m2;

void task(const std::string& name) {
    {
        std::scoped_lock lock(m1, m2); // locks both atomically
        std::cout << name << " got both locks\n";
    } // both mutexes unlocked automatically here
}

int main() {
    std::thread t1(task, "Thread A");
    std::thread t2(task, "Thread B");

    t1.join();
    t2.join();
}
```

👉 With `scoped_lock`, **no livelock or deadlock occurs**.

---

## 🌍 Real-World Analogy

* Two people at a doorway:

  * Deadlock → they stand blocking each other, neither moves.
  * Livelock → they step aside repeatedly, saying “You first!” — but they **never actually go through**.

---

## 🥵 Resource Starvation

* **Resource starvation**: a thread cannot get the resources it needs to run.
* Deadlock and livelock are both special cases of starvation.
* Other causes:

  * System is out of memory or thread slots.
  * Scheduler gives too much CPU time to high-priority threads, starving low-priority threads.

👉 Modern operating systems handle scheduling to minimize starvation, but it’s still possible.

---

## ✨ Key Takeaways

1. **Deadlock**: threads are blocked forever.
2. **Livelock**: threads are running, but doing nothing useful.
3. **Starvation**: thread can’t get resources to run.
4. **Fix**: use higher-level locking (`scoped_lock`, `lock_guard`, `std::lock`) and careful design.

---

✅ **Student Exercise**:

* Run the `try_lock` livelock example → observe both threads backing off.
* Replace with `std::scoped_lock` → see the problem solved.
* Think of a real-world example of livelock (like two people at a door, or cars at a four-way stop).

---

