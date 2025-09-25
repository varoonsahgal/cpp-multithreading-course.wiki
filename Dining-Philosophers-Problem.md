The **Dining Philosophers Problem** is a classic example in computer science to explain problems of **concurrency** (when multiple processes/threads are running at the same time).

<img width="758" height="698" alt="Screenshot 2025-09-24 at 9 13 47 PM" src="https://github.com/user-attachments/assets/fdadf814-b9fc-440b-8d67-e2b5135a074a" />



### The Setup

* Imagine **5 philosophers** sitting around a circular dining table.
* Each philosopher has a plate of food, but to eat they need **two forks** (one on the left, one on the right).
* Between each pair of philosophers is **one fork** (so 5 philosophers share 5 forks total).

### The Rules

* A philosopher can either **think** or **eat**.
* To eat, a philosopher must **pick up both the left and right fork**.
* After eating, they put both forks back and start thinking again.

### The Problem

* If every philosopher picks up their **left fork at the same time**, then all forks are taken.
* Now, each philosopher is waiting for their right fork (which is already taken by the neighbor).
* Nobody can eat → this is a **deadlock**.

### Why It Matters

This models the real-world situation in computer programs where:

* **Threads (philosophers)** need access to **shared resources (forks)**.
* If they don’t coordinate, the program can get stuck.

### Simple Rule to Avoid Deadlock

One common solution is:
👉 **Always pick up the forks in the same order** (e.g., always pick up the lower-numbered fork first).
This prevents the circular waiting condition that causes deadlock.

---

The dining philosophers problem shows how **poor coordination when sharing resources** can lead to deadlock, and it teaches us strategies for avoiding it.

