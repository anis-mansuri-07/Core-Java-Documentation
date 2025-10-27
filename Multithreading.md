## 📘 11. Multithreading in Java

---

### 🧠 What is Multithreading?

* **Multithreading** = executing **multiple parts (threads)** of a program **simultaneously** to increase efficiency.
* Each thread runs **independently**, sharing the **same memory** of the process.

🧩 **Example use-cases:**

* Web servers handling many requests at once
* Games or apps performing animation + sound + user input
* Background tasks like file download, logging, etc.

---

## ⚙️ 1. Creating Threads

There are **two main ways** to create threads in Java 👇

---

### ✅ (a) By Extending the `Thread` Class

```java
class MyThread extends Thread {
    public void run() {
        // Code to be executed by this thread
        for (int i = 1; i <= 5; i++) {
            System.out.println(Thread.currentThread().getName() + " - Count: " + i);
        }
    }
}

public class ThreadExample1 {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        MyThread t2 = new MyThread();

        t1.start(); // start new thread (calls run() internally)
        t2.start();
    }
}
```

🟢 **Output Example (order may vary):**

```
Thread-0 - Count: 1
Thread-1 - Count: 1
Thread-0 - Count: 2
...
```

> `start()` → launches a new thread.
> `run()` → contains the logic of the thread.

---

### ✅ (b) By Implementing the `Runnable` Interface

```java
class MyRunnable implements Runnable {
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(Thread.currentThread().getName() + " - Value: " + i);
        }
    }
}

public class ThreadExample2 {
    public static void main(String[] args) {
        Thread t1 = new Thread(new MyRunnable());
        Thread t2 = new Thread(new MyRunnable());
        t1.start();
        t2.start();
    }
}
```

> Recommended when your class already **extends another class** (since Java doesn’t support multiple inheritance).

---

## 🌀 2. Thread Life Cycle

A thread goes through several **states**:

| State                 | Description                                      |
|-----------------------|--------------------------------------------------|
| **New**               | Thread created, not started yet (`new Thread()`) |
| **Runnable**          | `start()` called, ready to run                   |
| **Running**           | Thread is executing `run()`                      |
| **Blocked / Waiting** | Waiting for resource or signal                   |
| **Terminated**        | Execution finished                               |

---

### 🧭 Diagram

```
NEW → start() → RUNNABLE → RUNNING 
       ↑                     ↓
       ← WAITING ← sleep(), join(), wait()
       ↓
   TERMINATED (after run() completes)
```

---

## 🔒 3. Synchronization

When multiple threads access **shared data**, we must **synchronize** to prevent **race conditions** (inconsistent results).

### ✅ Example (Without Synchronization)

```java
class Counter {
    int count = 0;
    void increment() {
        count++; // not thread-safe
    }
}

public class SyncExample1 {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();

        Thread t1 = new Thread(() -> {
            for(int i=0;i<1000;i++) c.increment();
        });
        Thread t2 = new Thread(() -> {
            for(int i=0;i<1000;i++) c.increment();
        });

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Count: " + c.count);
    }
}
```

**Output (varies, often < 2000)** ❌ (data race)

---

### ✅ Example (With Synchronization)

```java
class Counter {
    int count = 0;
    synchronized void increment() { // thread-safe
        count++;
    }
}

public class SyncExample2 {
    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();

        Thread t1 = new Thread(() -> { for(int i=0;i<1000;i++) c.increment(); });
        Thread t2 = new Thread(() -> { for(int i=0;i<1000;i++) c.increment(); });

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Count: " + c.count);
    }
}
```

**Output:**

```
Count: 2000 ✅
```

---

## 🧰 4. Important Thread Methods

| Method          | Description                                      |
|-----------------|--------------------------------------------------|
| `sleep(ms)`     | Pauses the thread for given milliseconds         |
| `join()`        | Waits for another thread to complete             |
| `wait()`        | Causes thread to wait until `notify()` is called |
| `notify()`      | Wakes up one waiting thread                      |
| `notifyAll()`   | Wakes up all waiting threads                     |
| `setPriority()` | Sets thread priority (1–10)                      |
| `isAlive()`     | Checks if thread is still running                |

---

### 💤 `sleep()` Example

```java
public class SleepExample {
    public static void main(String[] args) throws InterruptedException {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Count: " + i);
            Thread.sleep(1000); // 1-second delay
        }
    }
}
```

---

### 🤝 `join()` Example

```java
public class JoinExample {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 3; i++) {
                System.out.println("Thread 1 - " + i);
            }
        });
        t1.start();

        t1.join(); // main thread waits until t1 finishes
        System.out.println("Main thread resumes after t1");
    }
}
```

---

### 🧏 `wait()` / `notify()` Example (Inter-thread communication)

```java
class Shared {
    synchronized void printMsg() {
        try {
            System.out.println("Waiting for signal...");
            wait();  // wait for notify()
            System.out.println("Got signal! Resuming...");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    synchronized void sendSignal() {
        System.out.println("Sending signal...");
        notify(); // wake up waiting thread
    }
}

public class WaitNotifyExample {
    public static void main(String[] args) throws InterruptedException {
        Shared obj = new Shared();

        Thread t1 = new Thread(() -> obj.printMsg());
        Thread t2 = new Thread(() -> obj.sendSignal());

        t1.start();
        Thread.sleep(1000);
        t2.start();
    }
}
```

**Output:**

```
Waiting for signal...
Sending signal...
Got signal! Resuming...
```

---

## 🧾 Summary Table

| Concept             | Description                                 | Example               |
|---------------------|---------------------------------------------|-----------------------|
| **Thread creation** | Extend `Thread` / implement `Runnable`      | `t.start()`           |
| **Synchronization** | Avoid race conditions                       | `synchronized` block  |
| **sleep()**         | Pause thread temporarily                    | `Thread.sleep(1000)`  |
| **join()**          | Wait for another thread                     | `t1.join()`           |
| **wait()/notify()** | Thread communication                        | `wait()` + `notify()` |
| **Thread States**   | New, Runnable, Running, Waiting, Terminated | —                     |

---

### 💡 Real-life Analogy

Think of a **restaurant kitchen** 🍳:

* Each **chef = a thread**
* Shared **counter = shared resource**
* Synchronization ensures chefs don’t **grab same dish at once**
* `wait()`/`notify()` are like signaling when an order is ready

