

# 📝 Understanding Mutexes in C++

### What is a Mutex?

* **Mutex** = **Mutual Exclusion object**
* Ensures that only **one thread at a time** can execute a critical section.
* Prevents race conditions and scrambled output when threads share resources.

---

### States of a Mutex

* **Locked** → critical section is in use, others must wait.
* **Unlocked** → available, next thread can enter.

---

### Important Functions

* **lock()** → wait until you can lock it (blocking).
* **try\_lock()** → attempt immediately; returns `true` or `false`.
* **unlock()** → release the lock for others.

---

### Minimal Code Example

```cpp
#include <iostream>
#include <thread>
#include <mutex>

std::mutex mtx; // shared mutex

void printMessage(const std::string& msg) {
    mtx.lock();                // acquire lock
    std::cout << msg << "\n";  // critical section
    mtx.unlock();              // release lock
}

int main() {
    std::thread t1(printMessage, "Hello from Thread 1");
    std::thread t2(printMessage, "Hello from Thread 2");

    t1.join();
    t2.join();
}
```

---

### What Happens

* Without the mutex: the two messages might **interleave** on the same line.
* With the mutex: each message is printed cleanly on its own line.

---

⚡ **Key Takeaway:**
Even in very small programs, a mutex ensures **orderly access** to shared resources like `std::cout`.

---
