# Section 16 — Multithreading & Concurrency

## Interview Questions

### 1. Process vs thread, and what does each thread own?
A process has its own address space; threads share the process's heap and metaspace but each has its **own stack, program counter and thread-local storage**. So threads communicate cheaply (shared heap) and dangerously (shared mutable state).

### 2. Four ways to create a thread, and which you should use.
```java
new Thread(() -> work()).start();                        // raw thread — rarely right
class W implements Runnable { public void run() {...} }   // the classic
ExecutorService pool = Executors.newFixedThreadPool(4);  // what you should actually use
pool.submit(callable);                                    // returns a Future
Thread.ofVirtual().start(() -> work());                   // Java 21 virtual threads
```
Prefer an `ExecutorService` — it separates task submission from execution policy, reuses threads, and gives you `Future` for results and exceptions. Extending `Thread` couples your task to a thread and wastes your single inheritance slot.

### 3. Draw the thread lifecycle.
`NEW` → `RUNNABLE` → (`BLOCKED` waiting for a monitor / `WAITING` on `wait`,`join`,`park` / `TIMED_WAITING` on `sleep(n)`, `wait(n)`) → `TERMINATED`. Note the JVM has no "RUNNING" state — `RUNNABLE` covers both ready and executing, because the JVM can't see OS scheduling. A terminated thread cannot be restarted.

### 4. `synchronized` vs `volatile` vs `AtomicInteger` — what does each guarantee?
| | Mutual exclusion | Visibility | Atomicity of compound ops |
|---|---|---|---|
| `volatile` | ✘ | ✔ | ✘ (`v++` is still a race) |
| `synchronized` | ✔ | ✔ | ✔ |
| `Atomic*` | ✘ (lock-free CAS) | ✔ | ✔ for its own operations |

`volatile` is for a flag or a safely-published reference. `Atomic*` for counters and CAS loops — faster than a lock under contention. `synchronized` when you must make **multiple** fields consistent together.

### 5. What is the Java Memory Model, in practical terms?
It defines when a write by one thread becomes **visible** to another, via the *happens-before* relation. Key edges: unlocking a monitor happens-before any later lock of it; a `volatile` write happens-before any later read of that field; `Thread.start()` happens-before everything the thread does; everything a thread does happens-before another thread's successful `join()`. Without a happens-before edge, the compiler, CPU and cache are all free to reorder — which is why unsynchronised code can see stale values forever, not just briefly.

### 6. `wait`/`notify` vs `Condition` vs `CountDownLatch`?
`wait`/`notify` are `Object` methods, must be called while holding that object's monitor, and `wait` must **always** be in a `while` loop (spurious wakeups + the condition may have changed before you reacquire the lock). `notifyAll` is safer than `notify`.
`Condition` (from `ReentrantLock.newCondition()`) allows multiple wait sets per lock — e.g. `notFull`/`notEmpty` in a bounded buffer.
For one-off coordination use the higher-level tools: `CountDownLatch` (wait for N events, one-shot), `CyclicBarrier` (reusable rendezvous), `Semaphore` (permits), `Phaser`. Prefer them — hand-rolled `wait`/`notify` is where deadlocks come from.

### 7. What is a deadlock, and how do you prevent it?
Two or more threads each holding a lock the other needs. The four Coffman conditions must all hold: mutual exclusion, hold-and-wait, no preemption, circular wait. Break any one:
- **Global lock ordering** — always acquire locks in the same order (most practical fix).
- **Timeouts** — `tryLock(timeout)` so you can back off.
- **Reduce scope** — don't call foreign/unknown code while holding a lock.
- **Single lock** or lock-free structures.

Related: **livelock** (threads keep responding to each other and make no progress) and **starvation** (a thread never gets scheduled/never wins the lock).

### 8. What is `ExecutorService`, and how do you shut it down correctly?
A thread pool abstraction: `submit`/`invokeAll` for tasks, `Future` for results. Correct shutdown:
```java
pool.shutdown();                                  // stop accepting, finish queued work
if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
    pool.shutdownNow();                           // interrupt running tasks
}
```
`shutdown()` alone doesn't wait; forgetting `awaitTermination` means the JVM may exit (or not — pool threads are non-daemon by default, so a forgotten pool keeps the JVM alive forever, a classic hang).

### 9. `Runnable` vs `Callable`, `Future` vs `CompletableFuture`?
`Runnable.run()` returns nothing and can't throw checked exceptions. `Callable.call()` returns `V` and **can** throw — its exception is captured and rethrown wrapped in `ExecutionException` from `Future.get()`.

`Future` is a blocking handle: `get()` blocks, and you can't compose. `CompletableFuture` adds non-blocking composition (`thenApply`, `thenCompose`, `thenCombine`, `allOf`, `exceptionally`, `handle`) and lets you complete it manually — it's the basis of async pipelines. Always pass an explicit executor to `*Async` methods rather than defaulting to the shared `ForkJoinPool.commonPool()`.

### 10. What are virtual threads? (Java 21)
Lightweight threads scheduled by the JVM onto a small pool of carrier OS threads. Blocking a virtual thread parks it and frees the carrier, so you can have millions of them and write plain blocking code that scales like async code. Use `Executors.newVirtualThreadPerTaskExecutor()`. Caveats: they're for **I/O-bound** work (not CPU-bound — no gain), don't pool them (creation is nearly free), `synchronized` blocks used to pin the carrier (much improved in 24), and `ThreadLocal` at that scale is a memory concern.

### 11. Why are `HashMap` and `SimpleDateFormat` unsafe to share, and what do you use instead?
Concurrent `HashMap` writes can corrupt the internal structure (pre-Java-8, resize could create a cycle and spin a CPU forever). `SimpleDateFormat` holds parse state in a field. Use `ConcurrentHashMap` and the immutable `java.time` types (`DateTimeFormatter` is thread-safe). General rule: check whether a class documents thread safety, and never assume it.

### 12. What does `ThreadLocal` do, and what's the leak risk?
Gives each thread its own copy of a variable, keyed off the thread. Useful for per-request context and non-thread-safe helpers. The leak: in a **pooled** environment the thread outlives your request, so an un-removed value stays reachable — always `remove()` in a `finally`. In Java 21, `ScopedValue` is the safer, structured replacement.

---

## Coding Exercises

### Easy 1 — Race condition demonstration and fix
Spin up 100 threads each incrementing a shared counter 1,000 times. Show the result is less than 100,000, then fix it three ways: `synchronized`, `AtomicInteger`, and `LongAdder`.

<details><summary>Solution</summary>

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class RaceDemo {
    static int unsafe = 0;
    static int guarded = 0;
    static final AtomicInteger atomic = new AtomicInteger();
    static final LongAdder adder = new LongAdder();

    static synchronized void incGuarded() { guarded++; }

    public static void main(String[] args) throws Exception {
        int threads = 100, perThread = 1_000;
        try (ExecutorService pool = Executors.newFixedThreadPool(16)) {
            CountDownLatch done = new CountDownLatch(threads);
            for (int t = 0; t < threads; t++) {
                pool.submit(() -> {
                    for (int i = 0; i < perThread; i++) {
                        unsafe++;              // RACE: read-modify-write is not atomic
                        incGuarded();
                        atomic.incrementAndGet();
                        adder.increment();
                    }
                    done.countDown();
                });
            }
            done.await();
        }
        System.out.println("expected : " + threads * perThread);
        System.out.println("unsafe   : " + unsafe);      // < 100000, varies per run
        System.out.println("sync     : " + guarded);     // 100000
        System.out.println("atomic   : " + atomic.get());// 100000
        System.out.println("adder    : " + adder.sum()); // 100000
    }
}
```
`i++` compiles to load–add–store; two threads can interleave and lose an update. `LongAdder` beats `AtomicInteger` under heavy contention because it stripes across cells instead of hammering one CAS. Try-with-resources on `ExecutorService` requires Java 19+.
</details>

### Easy 2 — Ordered execution with `join`
Start three threads that each print their name five times, and force them to complete in order T1 → T2 → T3 using `join()`.

<details><summary>Solution</summary>

```java
public class JoinOrder {
    static Runnable task(String name) {
        return () -> {
            for (int i = 1; i <= 5; i++) System.out.println(name + " " + i);
        };
    }

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(task("T1"));
        Thread t2 = new Thread(task("T2"));
        Thread t3 = new Thread(task("T3"));

        t1.start(); t1.join();     // join establishes happens-before: everything t1 did is visible
        t2.start(); t2.join();
        t3.start(); t3.join();
        System.out.println("all done");
    }
}
```
Worth noting: this serialises them completely, so it defeats the point of threads — the exercise is about `join` semantics and the happens-before edge, not a good design.
</details>

### Medium 1 — Producer/consumer with a bounded buffer
Implement a bounded blocking buffer twice: once with `wait`/`notifyAll`, once with `ArrayBlockingQueue`. Run 2 producers and 3 consumers, and shut down cleanly with a poison pill.

<details><summary>Solution</summary>

**Version 1 — hand-rolled with `wait`/`notifyAll`:**

```java
import java.util.ArrayDeque;
import java.util.Queue;

class BoundedBuffer<T> {
    private final Queue<T> queue = new ArrayDeque<>();
    private final int capacity;

    BoundedBuffer(int capacity) { this.capacity = capacity; }

    public synchronized void put(T item) throws InterruptedException {
        while (queue.size() == capacity) wait();   // WHILE, not if — spurious wakeups
        queue.add(item);
        notifyAll();                               // wake consumers
    }

    public synchronized T take() throws InterruptedException {
        while (queue.isEmpty()) wait();
        T item = queue.remove();
        notifyAll();                               // wake producers
        return item;
    }
}
```

**Version 2 — what you'd actually ship:**

```java
import java.util.concurrent.*;

public class ProducerConsumer {
    private static final String POISON = "__DONE__";

    public static void main(String[] args) throws Exception {
        BlockingQueue<String> queue = new ArrayBlockingQueue<>(10);
        int producers = 2, consumers = 3;

        ExecutorService pool = Executors.newFixedThreadPool(producers + consumers);

        for (int p = 0; p < producers; p++) {
            int id = p;
            pool.submit(() -> {
                try {
                    for (int i = 0; i < 5; i++) queue.put("p" + id + "-item" + i);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                return null;
            });
        }

        for (int c = 0; c < consumers; c++) {
            pool.submit(() -> {
                try {
                    while (true) {
                        String item = queue.take();
                        if (POISON.equals(item)) {
                            queue.put(POISON);          // pass it on to the next consumer
                            return null;
                        }
                        System.out.println(Thread.currentThread().getName() + " got " + item);
                    }
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return null;
                }
            });
        }

        Thread.sleep(500);          // stand-in for "producers finished"
        queue.put(POISON);

        pool.shutdown();
        if (!pool.awaitTermination(5, TimeUnit.SECONDS)) pool.shutdownNow();
        System.out.println("shut down cleanly");
    }
}
```
Three details that get you the point: `while` around `wait`, `notifyAll` rather than `notify` (with one condition variable serving two wait reasons, `notify` can wake the wrong party and deadlock), and re-inserting the poison pill so every consumer sees it.
</details>

### Medium 2 — Parallel aggregation with `CompletableFuture`
Fetch three "remote" values concurrently (simulate with sleeps), combine them, apply a 2-second timeout, and fall back to a default on failure — without blocking on `get()` until the very end.

<details><summary>Solution</summary>

```java
import java.util.concurrent.*;

public class AsyncAggregate {
    static ExecutorService io = Executors.newFixedThreadPool(4);

    static CompletableFuture<Integer> fetch(String name, int value, long delayMs, boolean fail) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                Thread.sleep(delayMs);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new CompletionException(e);
            }
            if (fail) throw new IllegalStateException(name + " unavailable");
            System.out.println("fetched " + name);
            return value;
        }, io);                                    // explicit executor, not commonPool()
    }

    public static void main(String[] args) throws Exception {
        CompletableFuture<Integer> a = fetch("A", 10, 300, false);
        CompletableFuture<Integer> b = fetch("B", 20, 500, false);
        CompletableFuture<Integer> c = fetch("C", 30, 200, false);

        CompletableFuture<Integer> total = a
                .thenCombine(b, Integer::sum)
                .thenCombine(c, Integer::sum)
                .orTimeout(2, TimeUnit.SECONDS)         // Java 9+
                .exceptionally(ex -> {
                    System.out.println("falling back: " + ex.getMessage());
                    return -1;
                });

        System.out.println("total = " + total.join());   // 60 — the only blocking point
        io.shutdown();
    }
}
```
Three concurrent fetches taking 300/500/200 ms complete in ~500 ms, not 1000 ms. Points to make: `thenCombine` for independent futures vs `thenCompose` for dependent ones, `orTimeout` + `exceptionally` as the resilience pair, and always passing your own executor so a slow I/O task can't starve the JVM-wide common pool.
</details>
