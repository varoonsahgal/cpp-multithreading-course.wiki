## Pre-req reading

Read here before reading this: https://github.com/varoonsahgal/cpp-multithreading-course/wiki/.5-%E2%80%90-System-Threads-and-CPP
---

## 1. Standard C++ Threads vs System Threads

* `std::thread` in C++ is built on top of the system’s native thread implementation.
* Sometimes you need features not included in the C++ standard (because the standard must run on all platforms, even limited ones).
* Examples of system-level features not exposed directly in C++:

  * **Thread priority** – request more or less CPU time for a thread.
  * **Thread affinity** – “pin” a thread to always run on the same CPU core.

    * This avoids costly context switching.
    * Example: finance apps often dedicate one thread per stock ticker, pinned to a specific core.

**Code Sample – Simple `std::thread`:**

```cpp
#include <iostream>
#include <thread>

void worker() {
    std::cout << "Running in a worker thread\n";
}

int main() {
    std::thread t(worker);   // start new thread
    t.join();                // wait for it to finish
    std::cout << "Main thread finished\n";
}
```

---

## 2. Native Handles

* Every system thread has an internal **handle** (like an ID card).
* It’s **opaque** → you don’t know what it points to, and you don’t need to.
* You can access it in C++ with `thread.native_handle()`.

  * Before thread finishes → handle is valid.
  * After thread completes → handle becomes null.
* Implementation differs by system (e.g., looks like pointers or indexes in MinGW).

**Code Sample – Accessing native handle (platform-specific):**

```cpp
#include <iostream>
#include <thread>

void work() {
    std::cout << "Thread doing work...\n";
}

int main() {
    std::thread t(work);
    auto handle = t.native_handle();  // system-specific handle
    std::cout << "Native handle obtained!\n";
    t.join();
}
```
We use auto because thread.native_handle() returns a system-specific type that isn’t portable across platforms. auto lets the compiler deduce it correctly without tying your code to one OS.

---

## 3. Thread Identifiers

* Each execution thread also has a **thread identifier (ID)**.

* Unique while the thread is alive, but IDs can be **reused** once a thread ends.

* Accessing IDs:

  * `thread.get_id()` → ID of a specific `std::thread` object.
  * `this_thread::get_id()` → ID of the *current* thread.

* Use case:

  * Store threads in containers (e.g., a map keyed by ID).
  * Compare IDs to see if two objects refer to the same execution thread.

**Code Sample – Printing thread IDs:**

```cpp
#include <iostream>
#include <thread>

void task() {
    std::cout << "Task running in thread " 
              << std::this_thread::get_id() << "\n";
}

int main() {
    std::thread t(task);
    std::cout << "Main thread ID: " << std::this_thread::get_id() << "\n";
    std::cout << "Child thread ID: " << t.get_id() << "\n";
    t.join();
}
```

---

## 4. Sleeping Threads

* Modern C++ (since C++11) provides a way to pause a thread.

* Function: `this_thread::sleep_for(duration)`.

  * Example: `this_thread::sleep_for(2s);` (C++14 or later, using literals).

* Key points:

  * Only makes the **current thread** sleep. You can’t put other threads to sleep.
  * Actual sleep time may be longer (the OS decides when to resume).
  * Works even in single-threaded programs (i.e., `main()` thread).

* Needs `#include <thread>` and `#include <chrono>`.

**Code Sample – Sleeping:**

```cpp
#include <iostream>
#include <thread>
#include <chrono>

int main() {
    std::cout << "Sleeping for 2 seconds...\n";
    std::this_thread::sleep_for(std::chrono::seconds(2));
    std::cout << "Awake now!\n";
}
```

---

## 5. Example: Hello, Thread!

* A simple program that creates a thread to print `"hello"`.
* If we add `sleep_for(2s)`, the thread waits two seconds before printing.
* Output order shows:

  * `"hello"` comes from the child thread.
  * `"goodbye"` comes from the main thread.

**Code Sample – Hello and Goodbye:**

```cpp
#include <iostream>
#include <thread>
#include <chrono>

void say_hello() {
    std::this_thread::sleep_for(std::chrono::seconds(2));
    std::cout << "hello\n";
}

int main() {
    std::thread t(say_hello);
    std::cout << "goodbye\n";
    t.join();
}
```

### Output ordering summary

* With the `sleep_for(2s)`:
  `"goodbye"` is printed first, followed by `"hello"`.
* Without `sleep_for`:
  The order is **not guaranteed**. The OS scheduler decides which thread runs first, so possible outputs include:

  ```
  goodbye
  hello
  ```

  or

  ```
  hello
  goodbye
  ```

---

## Key Takeaways

* C++ threads wrap **system threads**, but system APIs may expose extra controls (priority, affinity).

  * In practice: rarely needed unless doing **high-performance or real-time programming** (e.g., finance, game engines). Most apps don’t change priorities or pin threads.

* **Native handles** = system’s internal reference to a thread.

  * In practice: almost never needed in everyday C++ development. Used only if you must call **OS-specific APIs** directly (Windows, Linux, etc.).

* **Thread IDs** = unique identifiers (can be reused after thread ends).

  * In practice: occasionally useful for **logging** or **debugging**, or when storing/managing threads in containers.

* `this_thread::sleep_for()` lets the current thread pause execution.

  * In practice: commonly used for **simple demos, rate limiting, or polling loops**, but avoided in production when better synchronization (mutexes, condition variables) is available.

* Always join() threads to avoid abrupt program termination.

In practice: raw join() is mostly used in small programs, examples, or when managing a small number of manual threads. In production code, it’s usually hidden inside higher-level abstractions like thread pools, async tasks, or concurrency frameworks.

---
