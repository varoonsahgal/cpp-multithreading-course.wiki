
## 📝 Exercise: Scrambled Output Fix with Mutex

### Part 1 – Observe the Problem

* Create a program where **two or more threads** each print a short string (like `"abc"`, `"123"`, `"XYZ"`) to `std::cout`.
* Do **not** use any synchronization at first.
* Run the program several times and observe that the output is often **scrambled** (e.g., `"a1bXc23"`) because the threads interleave.

---

### Part 2 – Apply a Mutex

* Introduce a **global `std::mutex`**.
* Before printing the string, each thread should **lock the mutex**.
* After finishing its full string, the thread should **unlock the mutex**.
* Run the program again and observe that each string now prints in full, without being scrambled.

---

### Part 3 – Try `try_lock()`

* Modify one thread so that instead of `lock()`, it uses `try_lock()` in a loop.
* If `try_lock()` fails, print a message like `"Thread B waiting..."`, sleep briefly, then retry.
* Observe how the second thread patiently waits until the mutex is available, then prints its full string correctly.

---

### Learning Outcomes

* See how **race conditions** scramble output when no synchronization exists.
* Understand how a **mutex enforces mutual exclusion** in a critical section.
* Explore the difference between **blocking (`lock()`)** and **non-blocking (`try_lock()`)** approaches.

---

