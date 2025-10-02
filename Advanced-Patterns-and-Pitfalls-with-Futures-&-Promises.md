
---

# Advanced Patterns and Pitfalls with Futures & Promises (Part 4)

---

## 1. Recap

* `std::promise` and `std::future` let threads communicate one result or exception.
* `std::async` and `std::packaged_task` simplify task launching.
* Futures block at `get()`, ensuring safe result retrieval.

Now we’ll dig into **timeouts, polling, pitfalls, and advanced patterns** that real developers face.

---

## 2. Futures Are One-Shot

A `std::future` can only be **consumed once**. Calling `get()` multiple times is an error.

```cpp
#include <iostream>
#include <future>
#include <thread>

void work(std::promise<int> p) {
    p.set_value(42);
}

int main() {
    std::promise<int> p;
    std::future<int> f = p.get_future();

    std::thread t(work, std::move(p));

    std::cout << f.get() << "\n";  // OK
    try {
        std::cout << f.get() << "\n";  // ERROR: second get
    } catch (const std::future_error& e) {
        std::cout << "Caught error: " << e.what() << "\n";
    }

    t.join();
}
```

**Takeaway:** Futures are **single-use**. If you need multiple readers, use `std::shared_future`.

---

## 3. Timeouts and Polling

Instead of blocking forever, you can **check if a future is ready**.

### `wait_for` example

```cpp
#include <iostream>
#include <future>
#include <thread>
#include <chrono>

void slowWork(std::promise<int> p) {
    std::this_thread::sleep_for(std::chrono::seconds(3));
    p.set_value(99);
}

int main() {
    std::promise<int> p;
    std::future<int> f = p.get_future();
    std::thread t(slowWork, std::move(p));

    if (f.wait_for(std::chrono::seconds(1)) == std::future_status::timeout) {
        std::cout << "Still working...\n";
    }

    std::cout << "Result = " << f.get() << "\n"; // waits if needed
    t.join();
}
```

---

### `wait_until` example

```cpp
if (f.wait_until(std::chrono::system_clock::now() + std::chrono::seconds(2)) 
    == std::future_status::ready) {
    std::cout << "Result is ready!\n";
}
```

**Takeaway:** `wait_for` and `wait_until` let you check readiness without blocking indefinitely.

---

## 4. Exception Handling Revisited

If a worker throws, the exception is stored inside the future.

```cpp
#include <iostream>
#include <future>
#include <stdexcept>

int risky() {
    throw std::runtime_error("Boom!");
}

int main() {
    std::future<int> f = std::async(risky);

    try {
        int x = f.get();  // rethrows exception here
    } catch (const std::exception& e) {
        std::cout << "Caught exception: " << e.what() << "\n";
    }
}
```

**Takeaway:** Exceptions propagate safely across threads using futures.

---

## 5. Chaining Tasks (Composing Futures)

C++11/14 futures don’t support continuations directly. But we can chain them manually:

```cpp
#include <iostream>
#include <future>
#include <thread>

int computeValue() { return 10; }
int square(int x) { return x * x; }

int main() {
    std::future<int> f1 = std::async(computeValue);

    // manually chain: wait, then launch another
    int value = f1.get();
    std::future<int> f2 = std::async(square, value);

    std::cout << "Squared = " << f2.get() << "\n";
}
```

> Note: C++20 adds `future::then` in some implementations, making chaining easier.

---

## 6. Real-World Example: Multiple Tasks with Futures

Launch several async computations and gather results:

```cpp
#include <iostream>
#include <future>
#include <vector>

int compute(int n) { return n * n; }

int main() {
    std::vector<std::future<int>> futures;

    for (int i = 1; i <= 5; i++) {
        futures.push_back(std::async(compute, i));
    }

    for (auto& f : futures) {
        std::cout << "Result = " << f.get() << "\n";
    }
}
```

---

## 7. Common Pitfalls

1. **Forgetting to set promise value** → future throws `std::future_error`.
2. **Multiple `get()` calls** → only the first works.
3. **Blocking forever** → if the worker never sets a value, future will hang.
4. **Exceptions in worker** → must be caught and set with `set_exception`.
5. **Choosing wrong launch policy in `async`** → task may not run when expected.

---

## 8. Hands-On Exercises

1. **Timeout handling**

   * Modify a worker that sleeps for 5 seconds.
   * Use `wait_for` to print a “Still waiting…” message every second until done.

2. **Safe square calculator**

   * Worker squares a number.
   * If the number is negative, throw an exception.
   * Main thread should catch it via the future.

3. **Parallel batch**

   * Launch 10 tasks with `std::async`, each computing factorial.
   * Collect and print results in order.

---

## 9. Final Takeaways

* Futures are **single-use**; use `shared_future` if multiple readers are needed.
* `wait_for` and `wait_until` let you poll or timeout safely.
* Exceptions propagate automatically through futures.
* You can chain tasks, but it’s manual before C++20.
* Most **thread pools** return futures when you submit work — connecting this topic to real-world usage.

---

🎉 You now have the **full toolkit for futures and promises**:

* Basics (`promise` / `future`)
* Higher-level (`async` / `packaged_task`)
* Advanced (timeouts, chaining, pitfalls)

👉 Next step: apply this knowledge to **thread pools**, where futures are the natural way to collect results from many tasks.

---
