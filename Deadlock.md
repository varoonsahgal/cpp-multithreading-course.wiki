Here’s a **student handout** based on your transcript, written as a clear teaching resource. It explains the concept of **deadlock**, shows the classic mutex example, and includes code samples students can run.

---

# Understanding Deadlocks in C++

---

## What is Deadlock?

* A **deadlock** occurs when one or more threads cannot make progress because they are each **waiting on the other**.
* In mutual deadlock:

  * **Thread A waits for Thread B**.
  * **Thread B waits for Thread A**.
  * Neither can continue → program is stuck.

👉 Deadlock is the **second most common multithreading problem** (after data races).

---

## 🔒 Classic Example: Mutex Deadlock

Imagine we have **two mutexes** (`mutex1` and `mutex2`) and **two threads**.

1. Thread A locks `mutex1`.
2. Thread B locks `mutex2`.
3. Thread A tries to lock `mutex2` (but it’s held by B).
4. Thread B tries to lock `mutex1` (but it’s held by A).

Now each thread is **waiting forever** for the other to release a lock.

### Code Example (Deadlock)

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mutex1;
std::mutex mutex2;

void threadA() {
    std::lock_guard<std::mutex> lock1(mutex1);
    std::cout << "Thread A locked mutex1\n";

    std::this_thread::sleep_for(std::chrono::milliseconds(100));

    std::lock_guard<std::mutex> lock2(mutex2); // waits forever!
    std::cout << "Thread A locked mutex2\n";
}

void threadB() {
    std::lock_guard<std::mutex> lock2(mutex2);
    std::cout << "Thread B locked mutex2\n";

    std::this_thread::sleep_for(std::chrono::milliseconds(100));

    std::lock_guard<std::mutex> lock1(mutex1); // waits forever!
    std::cout << "Thread B locked mutex1\n";
}

int main() {
    std::thread t1(threadA);
    std::thread t2(threadB);

    t1.join();
    t2.join();
}
```

👉 Running this program will usually **hang** — you’ll need to stop it manually (Ctrl+C).

---

## How to Avoid Deadlock

### Rule: **Always lock mutexes in the same order**

* If all threads lock `mutex1` first, then `mutex2`, deadlock cannot happen.
* One thread will wait, but eventually continue when the other releases both locks.

### Fixed Code Example

```cpp
void threadA() {
    std::lock_guard<std::mutex> lock1(mutex1);
    std::cout << "Thread A locked mutex1\n";

    std::this_thread::sleep_for(std::chrono::milliseconds(100));

    std::lock_guard<std::mutex> lock2(mutex2);
    std::cout << "Thread A locked mutex2\n";
}

void threadB() {
    std::lock_guard<std::mutex> lock1(mutex1); // same order as A
    std::cout << "Thread B locked mutex1\n";

    std::this_thread::sleep_for(std::chrono::milliseconds(100));

    std::lock_guard<std::mutex> lock2(mutex2);
    std::cout << "Thread B locked mutex2\n";
}
```

👉 Now both threads complete successfully, one after the other.

---

## 🔎 Other Deadlock Situations

* Waiting for a **result** from another thread that’s also waiting for you.
* Waiting for a **message or event** from another thread that depends on your work.
* Complex programs with many locks → harder to keep track of lock order.

---

## ✨ Key Takeaways

1. **Deadlock = threads stuck waiting on each other forever.**
2. Most common cause in C++: **mutexes locked in different orders**.
3. **Prevention strategy:** Always lock mutexes in the **same order**.
4. In small programs → order works. In large programs → we need better tools (e.g., `std::lock()`, higher-level concurrency primitives).

---

✅ **Student Exercise:**

* Run the “Deadlock” code → observe that it hangs.
* Modify it so both threads lock `mutex1` then `mutex2` → program finishes.
* Think of a real-world scenario where two people/processes could deadlock (e.g., two drivers at a one-lane bridge).

---

Would you like me to also prepare a **diagram (two threads, two mutexes, arrows showing circular wait)** for the handout, so students can *visualize* the deadlock cycle?
