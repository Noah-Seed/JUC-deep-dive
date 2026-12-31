<div align="center">

![JUC Concurrency Learning Notes Banner](readme-assets/banner.png)

# JUC Concurrency Learning Notes

**From Thread Fundamentals, Monitor Locks, and JMM to AQS, Thread Pools, and Concurrent Collections**

[简体中文](README.zh-CN.md) | **English**

[![GitHub Stars](https://img.shields.io/github/stars/zhangzb040630/JUC-Learning-Notes?style=flat-square&logo=github&color=2563eb)](https://github.com/zhangzb040630/JUC-Learning-Notes/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/zhangzb040630/JUC-Learning-Notes?style=flat-square&logo=git&color=4f46e5)](https://github.com/zhangzb040630/JUC-Learning-Notes/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/zhangzb040630/JUC-Learning-Notes?style=flat-square&color=0891b2)](https://github.com/zhangzb040630/JUC-Learning-Notes)
![Content Lines](https://img.shields.io/badge/Lines-11%2C500%2B-059669?style=flat-square)
![Diagrams](https://img.shields.io/badge/Diagrams-177-7c3aed?style=flat-square)
![Chapters](https://img.shields.io/badge/Chapters-7_Basics_%2B_20_Advanced-d97706?style=flat-square)

<br />

[📖 Main Note (Chinese)](./juc并发编程%20.md) · [🗺️ Panorama](#-architecture-panorama--roadmap) · [⚡ Deep Dives](#-visual-architecture-deep-dives) · [📌 Quick Reference](#-core-concepts-quick-reference) · [⚖️ Comparisons](#-concurrency-tool-selection-matrix) · [🚧 Pitfalls](#-common-pitfalls--best-practices) · [💻 Code](#-selected-code-snippets) · [🖼️ Previews](#-selected-note-previews) · [🎯 Interviews](#-high-frequency-interview-qa) · [📚 Full TOC](#-full-chapter-directory)

</div>

---

> [!TIP]
> This repository contains a comprehensive **Java Concurrency (`java.util.concurrent` / JUC)** study notebook centered on **[juc并发编程 .md](./juc并发编程%20.md)** (11,500+ lines · 177 diagrams, written in **Chinese**).
> This English README serves as a complete architectural overview, quick-reference handbook, comparison matrix, and interview index with direct anchor links into the main note.
>
> **Author's Note**:
> - Spent nearly a month learning JUC — there is a lot to absorb, so I summarized everything I understood here as a reference whenever I forget a topic. Feel free to use it 😉
> - Opening `juc并发编程 .md` in **Typora** is recommended so you can jump through the table of contents alongside all diagrams 😎
> - Great both for learning from scratch and for backend interview prep covering underlying principles and JDK source code.

---

## 🗺️ Architecture Panorama & Roadmap

![JUC Architecture Panorama and Roadmap](readme-assets/juc-roadmap.png)

### Recommended 6-Stage Learning Timeline

Follow a progressive path from **concepts → lock mechanisms → memory semantics → lock-free optimizations → executor source code → concurrent collections**:

| Stage | Module | Chapters | Key Focus | Level |
| :---: | :--- | :--- | :--- | :---: |
| **01** | **Thread Basics** | [Ch. 1 – 7](./juc并发编程%20.md#一进程和线程) | Processes vs. threads, concurrency vs. parallelism, stack frames & context switching, `start`/`run`/`join`/`interrupt`, daemon threads | Foundation |
| **02** | **Monitors & Locks** | [Monitors Ch. 1 – 14](./juc并发编程%20.md#共享模型之管程) | `synchronized`, Monitor, lock escalation, `wait`/`notify`, `park`/`unpark`, `ReentrantLock`, classic coordination patterns | Core |
| **03** | **Memory Model (JMM)** | [Ch. 15](./juc并发编程%20.md#十五共享模型之内存) | JMM, visibility/atomicity/ordering, `volatile` memory barriers, DCL singleton, `happens-before` rules | Theory |
| **04** | **Lock-Free & Immutability** | [Ch. 16 – 17](./juc并发编程%20.md#十六共享模型之无锁) | CAS + `volatile`, atomic classes, ABA problem, `LongAdder`, `final` semantics, flyweight pattern, custom connection pool | Performance |
| **05** | **Executors & AQS** | [Ch. 18 – 19](./juc并发编程%20.md#十八并发工具) | Hand-written thread pool, `ThreadPoolExecutor`, Fork/Join, AQS internals, `ReadWriteLock`, `StampedLock`, synchronizers | Source Code |
| **06** | **Concurrent Collections** | [Ch. 20](./juc并发编程%20.md#二十并发安全集合类) | `HashMap` concurrency bugs, `ConcurrentHashMap` (JDK 7 vs. JDK 8), `CopyOnWriteArrayList` | Capstone |

---

## ⚡ Visual Architecture Deep Dives

![synchronized Lock Escalation and Monitor Structure](readme-assets/lock-escalation.png)

![Java Memory Model and volatile / happens-before](readme-assets/jmm-volatile.png)

![AQS Synchronizer Architecture and Ecosystem](readme-assets/aqs-architecture.png)

![ThreadPoolExecutor Scheduling and ConcurrentHashMap Evolution](readme-assets/threadpool-chm.png)

---

## 📌 Core Concepts Quick Reference

### 1. The Three Pillars of Thread Safety

| Property | Meaning | Common Root Cause | Typical Solutions |
| :--- | :--- | :--- | :--- |
| **Atomicity** | An operation executes completely without interleaving or interruption | CPU time-slice switching interleaves multi-step instructions | `synchronized`, `ReentrantLock`, atomic classes (CAS) |
| **Visibility** | Writes by one thread are promptly visible to other threads | CPU caches / working memory replicas not flushed to main memory | `volatile`, `synchronized`, `Lock`, `final` |
| **Ordering** | Instructions take effect in the expected program order | Compiler and CPU instruction reordering optimizations | `volatile` (memory barriers), `happens-before` rules |

### 2. `synchronized` Lock Escalation & Monitor Internals

- **Lock targets**: synchronized blocks lock the specified object; instance methods lock `this`; static methods lock the `Class` object ([Ch. 2: synchronized](./juc并发编程%20.md#二synchronized)).
- **Monitor (heavyweight lock)**: the object header `MarkWord` points to a Monitor containing **`Owner`** (current holder), **`EntryList`** (`BLOCKED` waiters), and **`WaitSet`** (`WAITING` threads) ([Ch. 5: Monitor](./juc并发编程%20.md#五monitor)).
- **Escalation ladder**:
  - **Biased Lock**: avoids redundant CAS overhead on repeated uncontended entry by the same thread; revokes on contention or `hashCode()` calls.
  - **Lightweight Lock**: uses CAS to swap the stack-frame Lock Record pointer into `MarkWord` under alternating, low-contention access.
  - **Inflation & Adaptive Spinning**: escalates to heavyweight Monitor on CAS contention; spinning reduces costly OS context switches during short critical sections.

### 3. `ThreadPoolExecutor`: 7 Parameters & 4 Rejection Policies

| Parameter | Purpose | Key Consideration |
| :--- | :--- | :--- |
| `corePoolSize` | Core worker threads kept alive by default | Scale up for I/O-bound workloads; stay close to CPU cores for CPU-bound tasks |
| `maximumPoolSize` | Maximum worker count (core + emergency threads) | Emergency threads spawn **only after the work queue is full** |
| `keepAliveTime` / `unit` | Idle timeout for emergency threads | Reclaims idle threads after traffic spikes |
| `workQueue` | Blocking task queue | **Unbounded queues** prevent emergency threads from spawning and risk OOM |
| `threadFactory` | Factory used to instantiate worker threads | Always assign **meaningful thread names** for diagnostics |
| `handler` | Policy invoked when queue & max pool are both full | Choose fail-fast, caller backpressure, or drop based on SLA |

> **Why pack `runState` and `workerCount` into a single `AtomicInteger ctl`?** Storing the state in the top 3 bits and the count in the lower 29 bits lets `ThreadPoolExecutor` update both atomically with **a single CAS operation** ([3. ThreadPoolExecutor](./juc并发编程%20.md#3threadpoolexecutor)).

| Rejection Policy | Behavior | Best For |
| :--- | :--- | :--- |
| **`AbortPolicy`** (default) | Throws `RejectedExecutionException` | Critical workloads requiring immediate overload alerts |
| **`CallerRunsPolicy`** | Runs the task on the **calling thread** | Backpressure throttling where task loss is unacceptable |
| **`DiscardOldestPolicy`** | Drops the **oldest** queued task and retries | Real-time pipelines where stale tasks lose value |
| **`DiscardPolicy`** | Silently discards the incoming task | Best-effort metrics, logging, or non-critical events |

### 4. `volatile` & `happens-before` Rules

- **`volatile` guarantees**: **visibility** (write flushes to main memory; read invalidates local cache) and **ordering** (memory barriers prohibit reordering). It does **not** guarantee atomicity (e.g., `i++` still requires a lock or atomic class).
- **Common `happens-before` rules** ([details](./juc并发编程%20.md#10happens-before规则)):
  - Unlocking a `synchronized` monitor happens-before any subsequent lock on the same monitor.
  - A write to a `volatile` field happens-before any subsequent read of that field.
  - Writes before `thread.start()` are visible inside the started thread.
  - Writes inside a thread before termination are visible after another thread returns from `thread.join()`.
  - Writes before `t1` calls `t2.interrupt()` are visible once `t2` observes the interrupted status.
  - Transitivity: if A happens-before B and B happens-before C, then A happens-before C.

---

## ⚖️ Concurrency Tool Selection Matrix

### 1. Lock Mechanisms

| Dimension | `synchronized` | `ReentrantLock` | `ReentrantReadWriteLock` | `StampedLock` |
| :--- | :--- | :--- | :--- | :--- |
| **Layer** | JVM keyword (Monitor) | JDK (AQS) | JDK (split AQS `state`) | JDK 8 stamped lock |
| **Release** | Automatic (including exceptions) | Manual `unlock()` in `finally` | Manual read/write unlock | Requires matching `stamp` |
| **Interruptible / Timeout** | No | Yes (`lockInterruptibly` / `tryLock`) | Yes | Yes |
| **Fairness / Conditions** | Non-fair · single `WaitSet` | Fair/Non-fair · multiple `Condition`s | Fair/Non-fair | No `Condition` support |
| **Read/Write / Optimistic** | No | No | Concurrent reads; exclusive writes | **Optimistic read** (`tryOptimisticRead`) |
| **Best Use Case** | Simple mutual exclusion | Timeouts, interrupts, multi-condition signaling | Read-heavy with strong consistency | Ultra-read-heavy, peak throughput |

### 2. Thread Coordination Utilities

| Utility | Mechanism | Reusable | Typical Scenario | Note Link |
| :--- | :--- | :---: | :--- | :---: |
| **`CountDownLatch`** | Counts down to zero, then wakes waiting threads | ❌ One-shot | Main thread awaits multiple parallel subtasks | [Read](./juc并发编程%20.md#6countdownlatch) |
| **`CyclicBarrier`** | Threads wait for each other at a barrier before proceeding | ✅ Reusable | Multi-round batch / phased parallel computation | [Read](./juc并发编程%20.md#7cyclicbarrier) |
| **`Semaphore`** | Limits concurrent access via permits | ✅ Reusable | Rate limiting, connection/resource pool throttling | [Read](./juc并发编程%20.md#5semaphore-信号量) |

### 3. Wait/Notify vs. Park/Unpark

| Dimension | `wait()` / `notify()` | `LockSupport.park()` / `unpark()` |
| :--- | :--- | :--- |
| **Lock Requirement** | Must hold the object's `synchronized` Monitor | No lock required |
| **Targeted Wake-Up** | `notify()` picks arbitrarily; `notifyAll()` wakes all | Can **unpark a specific thread** |
| **Call Order** | Must call `wait` before `notify` (otherwise lost signal) | Supports `unpark` **before** `park` (permit-based) |
| **Target** | Monitor `WaitSet` | Directly targets the thread instance |

### 4. Lock-Free Counters & ConcurrentHashMap Evolution

| Aspect | `AtomicLong` | `LongAdder` |
| :--- | :--- | :--- |
| **Mechanism** | Single `volatile value` + CAS retry loop | Striped accumulation: `base` + `Cell[]` summed on read |
| **Low Contention** | Excellent speed, minimal memory | Comparable or slightly heavier |
| **High Write Contention** | Heavy CAS spinning and retries | **Dramatically higher throughput** |
| **Best For** | Low contention, exact live reads | High-concurrency counters (QPS, hits, metrics) |

| Dimension | JDK 7 `ConcurrentHashMap` | JDK 8 `ConcurrentHashMap` |
| :--- | :--- | :--- |
| **Data Structure** | Fixed `Segment[]` + `HashEntry[]` + linked list | `Node[]` + linked list + **Red-Black Tree** |
| **Initialization** | Eagerly allocates `Segment` array in constructor | **Lazy initialization**; stores capacity in `sizeCtl` |
| **Lock Granularity** | **Segment locking** (`Segment` extends `ReentrantLock`, default 16) | **`CAS` + `synchronized`** on bucket head node only |
| **Concurrent Resizing** | Per-segment independent resize | **`ForwardingNode`** enables cooperative multi-thread resize |
| **Linked-List Insertion** | JDK 7 `HashMap` used **head insertion** (cycle risk on race) | Switched to **tail insertion** |
| **Note Link** | [JDK 7 Internals](./juc并发编程%20.md#4concurrenthashmap-jdk-7实现原理) | [JDK 8 Internals](./juc并发编程%20.md#3concurrenthashmap-jdk-8实现原理) |

---

## 🚧 Common Pitfalls & Best Practices

| # | Pitfall | Root Cause | Recommended Fix | Note Link |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **Calling `t.run()` directly** | Executes synchronously as a plain method on the caller thread | Always call `t.start()` to spawn a new OS thread | [Read](./juc并发编程%20.md#1run-和-start) |
| 2 | **Chaining thread-safe methods** | Individual methods are atomic, but check-then-act compositions aren't | Guard the entire compound critical section or use atomic APIs | [Read](./juc并发编程%20.md#1方法组合使用线程不一定安全) |
| 3 | **Missing `volatile` in DCL singleton** | `new Singleton()` may reorder and expose a half-initialized object | Mark `INSTANCE` as `volatile` | [Read](./juc并发编程%20.md#9double-checked-locking-问题解决) |
| 4 | **Forgetting `unlock()` on `ReentrantLock`** | Exceptions skip manual unlock, permanently leaking the lock | Always release in **`try { ... } finally { lock.unlock(); }`** | [Read](./juc并发编程%20.md#1使用) |
| 5 | **Inconsistent lock ordering (Deadlock)** | Threads hold locks and wait cyclically for each other | Enforce global lock ordering, shrink scope, or use `tryLock` timeout | [Read](./juc并发编程%20.md#死锁) |
| 6 | **Ignoring the ABA problem in CAS** | Value changes `A → B → A`, fooling plain CAS checks | Use `AtomicStampedReference` with version stamps | [Read](./juc并发编程%20.md#原子引用-aba-问题) |
| 7 | **Unbounded queues in thread pools (OOM)** | Some `Executors` factories allow unbounded queues or thread counts | Construct `new ThreadPoolExecutor(...)` explicitly with bounds | [Read](./juc并发编程%20.md#3threadpoolexecutor) |
| 8 | **Expecting strong consistency in COW lists** | Reads traverse an immutable old array snapshot without locking | Reserve `CopyOnWriteArrayList` for **read-heavy, weakly consistent** cases | [Read](./juc并发编程%20.md#get--弱一致性) |

---

## 💻 Selected Code Snippets

Excerpts directly from [juc并发编程 .md](./juc并发编程%20.md) (click to expand):

<details>
<summary><b>1. Double-Checked Locking Singleton (<code>volatile</code> prevents reordering)</b></summary>

```java
public final class Singleton {
    private Singleton() { }
    private static volatile Singleton INSTANCE = null;
    public static Singleton getInstance() {
        // Synchronizes only on first initialization; subsequent calls are lock-free
        if (INSTANCE == null) {
            synchronized (Singleton.class) {
                if (INSTANCE == null) {
                    INSTANCE = new Singleton();
                }
            }
        }
        return INSTANCE;
    }
}
```
> Full explanation: [9. double-checked locking 问题解决](./juc并发编程%20.md#9double-checked-locking-问题解决)

</details>

<details>
<summary><b>2. Custom Exclusive Lock on AQS (<code>MyLock</code> + <code>MySync</code>)</b></summary>

```java
class MyLock implements Lock {
    class MySync extends AbstractQueuedSynchronizer {
        @Override
        protected boolean tryAcquire(int arg) {
            if (this.compareAndSetState(0, 1)) {
                this.setExclusiveOwnerThread(Thread.currentThread());
                return true;
            }
            return false;
        }

        @Override
        protected boolean tryRelease(int arg) {
            // Clear owner before volatile write state = 0 for guaranteed visibility
            this.setExclusiveOwnerThread(null);
            this.setState(0);
            return true;
        }

        @Override
        protected boolean isHeldExclusively() {
            return this.getState() == 1;
        }

        public Condition newCondition() {
            return new ConditionObject();
        }
    }
    // lock / unlock delegate to sync.acquire(1) / sync.release(1)
}
```
> Full implementation: [使用同步器，自定义锁](./juc并发编程%20.md#使用同步器自定义锁)

</details>

<details>
<summary><b>3. Hand-Written Thread Pool Dispatch (<code>ThreadPool.execute</code>)</b></summary>

```java
public void execute(Runnable task) {
    synchronized (workers) {
        // Spawn a new worker while below corePoolSize
        if (workers.size() < corePoolSize) {
            Worker worker = new Worker(task);
            log.debug("新增worker：{}, {}", worker, task);
            workers.add(worker);
            worker.start();
        } else {
            // Otherwise enqueue into the blocking task queue
            log.debug("加入任务队列：{}", task);
            taskQueue.put(task);
        }
    }
}
```
> Full source (including `BlockingQueue`, timeouts & rejection policies): [2. 自定义线程池](./juc并发编程%20.md#2自定义线程池)

</details>

---

## 🖼️ Selected Note Previews

Six diagrams curated directly from the main notebook (click captions to jump to the corresponding section):

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./juc并发编程.assets/屏幕截图%202026-03-23%20215235.png" alt="Monitor Structure" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#2monitor监视器锁">Monitor Structure</a></b><br />Owner · EntryList · WaitSet</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程.assets/屏幕截图%202026-03-29%20225400.png" alt="Java Thread State Transitions" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#十一线程状态转换">Java Thread States</a></b><br />Complete transition lifecycle</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程%20%201.assets/579981643-7e89c9e5096439ee_fix732.webp" alt="Java Memory Model" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#1java内存模型">JMM Memory Model</a></b><br />Main memory vs. working copies</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./juc并发编程%20%201.assets/屏幕截图%202026-04-06%20164750.png" alt="Custom Thread Pool & Blocking Queue" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#2自定义线程池">Custom Thread Pool</a></b><br />Worker poll &amp; producer put</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程%20.assets/屏幕截图%202026-04-07%20174704.png" alt="RejectedExecutionHandler UML" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#拒绝策略">Rejection Policies UML</a></b><br />RejectedExecutionHandler</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程%20.assets/屏幕截图%202026-04-19%20230904.png" alt="ConcurrentHashMap JDK 7 Segment Array" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#4concurrenthashmap-jdk-7实现原理">CHM (JDK 7) Segments</a></b><br />Segment + HashEntry + List</sub>
    </td>
  </tr>
</table>

---

## 🎯 High-Frequency Interview Q&A

| # | Question | Core Takeaway | Note Link |
| :-: | :--- | :--- | :---: |
| 1 | `start()` vs. `run()`? | `start()` spawns a new OS thread asynchronously; `run()` is a plain method call | [Read](./juc并发编程%20.md#1run-和-start) |
| 2 | `sleep()` vs. `wait()`? | `sleep()` is on `Thread` and keeps locks; `wait()` is on `Object` and releases the Monitor | [Read](./juc并发编程%20.md#3sleep) |
| 3 | How does `synchronized` optimize locking? | `MarkWord` escalates across biased, lightweight (CAS), adaptive spin, and heavyweight Monitor | [Read](./juc并发编程%20.md#六synchronized优化原理) |
| 4 | `wait`/`notify` vs. `park`/`unpark`? | Former requires a Monitor; latter targets threads directly and allows `unpark` before `park` | [Read](./juc并发编程%20.md#十park--unpark) |
| 5 | Deadlock vs. livelock vs. starvation? | Cyclic waiting vs. perpetual yielding vs. indefinite scheduling deprivation | [Read](./juc并发编程%20.md#死锁) |
| 6 | How does `volatile` ensure visibility & ordering? | Store/load memory barriers flush writes and prohibit reordering (no atomicity) | [Read](./juc并发编程%20.md#7volatile原理) |
| 7 | Why is `volatile` required for DCL? | Prevents `new Singleton()` reordering from publishing an uninitialized instance | [Read](./juc并发编程%20.md#9double-checked-locking-问题解决) |
| 8 | What are `happens-before` rules? | Partial ordering guaranteeing memory visibility across locks, `volatile`, `start`/`join`, `interrupt` | [Read](./juc并发编程%20.md#10happens-before规则) |
| 9 | How does CAS handle ABA? | Atomic compare-and-swap + `volatile`; `AtomicStampedReference` tracks version stamps | [Read](./juc并发编程%20.md#原子引用-aba-问题) |
| 10 | Why is `LongAdder` faster than `AtomicLong`? | Stripes updates across `Cell[]` to slash CAS contention, then sums on read | [Read](./juc并发编程%20.md#8原子累加器) |
| 11 | `ThreadPoolExecutor` dispatch flow? | Core threads → work queue → max threads → rejection policy; `ctl` packs state & count | [Read](./juc并发编程%20.md#3threadpoolexecutor) |
| 12 | How does AQS work internally? | `volatile int state` + CLH queue + template hooks (`tryAcquire`/`tryRelease`) | [Read](./juc并发编程%20.md#1aqs-原理) |
| 13 | `ConcurrentHashMap` JDK 7 vs. JDK 8? | Segment locks evolved into bucket-head `CAS + synchronized`, red-black trees & cooperative resize | [Read](./juc并发编程%20.md#3concurrenthashmap-jdk-8实现原理) |
| 14 | Why is `CopyOnWriteArrayList` weakly consistent? | Writes copy and swap a new array under lock; reads iterate old snapshots lock-free | [Read](./juc并发编程%20.md#5copyonwritearraylist) |

---

## 🛠️ Hand-Written Implementations & Classic Patterns

| Pattern / Component | Key Classes | Core Idea | Link |
| :--- | :--- | :--- | :---: |
| **Two-Phase Termination (v1)** | `TwoPhaseTermination` | Graceful shutdown using `interrupt()` | [Read](./juc并发编程%20.md#11两阶段终止模式-一) |
| **Two-Phase Termination (v2)** | `TwoPhaseTermination2` | Improved visibility using a `volatile` stop flag | [Read](./juc并发编程%20.md#4两阶段终止模式二) |
| **Balking Pattern** | `TwoPhaseTermination2` | Guard against duplicate startup / repeated initialization | [Read](./juc并发编程%20.md#5犹豫模式) |
| **Guarded Suspension** | `GuardedObject` | Synchronized single-result handoff (with timeout & decoupling) | [Read](./juc并发编程%20.md#八同步模式-保护性暂停) |
| **Producer / Consumer** | `MessageQueue` | Asynchronous decoupling & buffering via blocking queue | [Read](./juc并发编程%20.md#九异步模式-生产者消费者) |
| **Custom Connection Pool** | `Pool` | Reuses connections via `AtomicIntegerArray` + `wait`/`notify` | [Read](./juc并发编程%20.md#5自定义连接池) |
| **Custom Thread Pool** | `BlockingQueue<T>` + `ThreadPool` | Complete task queue, workers, timeouts & rejection policies | [Read](./juc并发编程%20.md#2自定义线程池) |
| **Custom Exclusive Lock** | `MyLock` + `MySync` | Extends `AbstractQueuedSynchronizer` to implement `Lock` | [Read](./juc并发编程%20.md#使用同步器自定义锁) |

---

## 📚 Full Chapter Directory

<details>
<summary><b>Click to expand all 7 Foundation Chapters + 20 Advanced Topics (jumps to main Chinese note)</b></summary>

<br />

### Part 1: Thread Fundamentals

| Chapter | Topics |
| :--- | :--- |
| [1. Processes & Threads](./juc并发编程%20.md#一进程和线程) | Concepts, resource allocation, instruction streams |
| [2. Parallelism & Concurrency](./juc并发编程%20.md#二并行和并发) | Macro concurrency vs. true multi-core parallelism |
| [3. Synchronous & Asynchronous](./juc并发编程%20.md#三同步和异步) | Blocking wait vs. async execution, single/multi-core efficiency |
| [4. Java Threads](./juc并发编程%20.md#四java线程) | Creating threads with `Thread`, `Runnable`, `FutureTask` + `Callable` |
| [5. Thread Execution Internals](./juc并发编程%20.md#五线程运行原理) | JVM stack frames & thread context switching |
| [6. Thread Methods](./juc并发编程%20.md#六线程方法) | `start`/`run`, states, `sleep`, `interrupt`, `yield`, priority, `join`, Two-Phase Termination (v1) |
| [7. Main & Daemon Threads](./juc并发编程%20.md#七主线程和守护线程) | Daemon lifecycle & `setDaemon(true)` |

### Part 2: [Monitors](./juc并发编程%20.md#共享模型之管程) & Advanced JUC Topics

| Chapter | Topics |
| :--- | :--- |
| [1. Thread Safety Issues](./juc并发编程%20.md#一线程安全问题) | Critical sections & race conditions |
| [2. synchronized](./juc并发编程%20.md#二synchronized) | Block, instance method, and static method locking |
| [3. Thread Safety of Variables](./juc并发编程%20.md#三变量的线程安全) | Member, static, and local variables |
| [4. Common Thread-Safe Classes](./juc并发编程%20.md#四常见的线程安全类) | Non-atomic composition & `String` safety |
| [5. Monitor](./juc并发编程%20.md#五monitor) | Object headers & Monitor internals |
| [6. synchronized Optimizations](./juc并发编程%20.md#六synchronized优化原理) | Lightweight lock, inflation, adaptive spinning, biased lock |
| [7. wait / notify](./juc并发编程%20.md#七wait--notify) | Mechanism, API, and examples |
| [8. Guarded Suspension](./juc并发编程%20.md#八同步模式-保护性暂停) | Design, timeouts, `join` internals, Mailbox decoupling |
| [9. Producer / Consumer](./juc并发编程%20.md#九异步模式-生产者消费者) | Async message queue implementation |
| [10. Park & UnPark](./juc并发编程%20.md#十park--unpark) | Usage, comparison with `wait`/`notify`, native internals |
| [11. Thread State Transitions](./juc并发编程%20.md#十一线程状态转换) | Complete diagram of Java's six thread states |
| [12. Multiple Locks](./juc并发编程%20.md#十二多把锁) | Lock granularity, deadlock, livelock, starvation |
| [13. ReentrantLock](./juc并发编程%20.md#十三reentrantlock-可重入锁) | Reentrancy, interruption, timeouts, fairness, `Condition` |
| [14. Controlling Execution Order](./juc并发编程%20.md#十四同步模式-控制线程运行次序) | Fixed sequencing & alternating execution |
| [15. Memory Model (JMM)](./juc并发编程%20.md#十五共享模型之内存) | Visibility, atomicity, ordering, Two-Phase (v2), Balking, `volatile`, DCL, `happens-before` |
| [16. Lock-Free Concurrency](./juc并发编程%20.md#十六共享模型之无锁) | CAS + `volatile`, atomic classes, ABA fixes, `LongAdder` |
| [17. Immutability](./juc并发编程%20.md#十七共享模型之不可变) | Immutable classes, `String`, defensive copying, flyweight, connection pool, `final` |
| [18. Concurrency Utilities](./juc并发编程%20.md#十八并发工具) | Custom thread pool, `ThreadPoolExecutor`, Worker Thread pattern, Tomcat, Fork/Join |
| [19. JUC Synchronizers](./juc并发编程%20.md#十九juc工具包) | AQS internals, `ReentrantLock`, `ReadWriteLock`, `StampedLock`, `Semaphore`, `CountDownLatch`, `CyclicBarrier` |
| [20. Concurrent Collections](./juc并发编程%20.md#二十并发安全集合类) | `HashMap` concurrency bugs, `ConcurrentHashMap` (JDK 8 & JDK 7), `CopyOnWriteArrayList` |

</details>

---

## 📁 Repository Structure

```text
.
├── README.md                 # English README & visual handbook (default homepage)
├── README.zh-CN.md           # Chinese README & visual handbook (中文版文档与索引)
├── readme-assets/            # Dark architecture-style diagrams (2x PNG + SVG sources)
│   ├── banner.png            # Hero cover banner (plus .svg source)
│   ├── juc-roadmap.png       # 4-step panorama & learning roadmap
│   ├── lock-escalation.png   # synchronized lock escalation & Monitor
│   ├── jmm-volatile.png      # JMM & volatile memory barriers
│   ├── aqs-architecture.png  # AQS architecture & synchronizer ecosystem
│   └── threadpool-chm.png    # ThreadPoolExecutor & ConcurrentHashMap evolution
├── juc并发编程 .md            # Main Chinese study notebook (code, diagrams & analysis)
├── juc并发编程.assets/        # Notebook image assets (batch 1, 72 files)
├── juc并发编程 .assets/       # Notebook image assets (batch 2, 93 files)
└── juc并发编程  1.assets/     # Notebook image assets (batch 3, 36 files)
```

> [!NOTE]
> The main notebook filename includes a trailing space before the extension (`juc并发编程 .md`), and its diagrams live across three `.assets` folders. This layout is intentionally preserved to avoid breaking existing links. For local reading, **Typora**, **VS Code**, or **Obsidian** are recommended.

---

## 👥 Audience & Disclaimer

- **Target Audience**: Java backend developers · Interview candidates · Learners diving into JUC synchronizers & concurrent collection source code
- **Sources**: JDK source reading & debugging, engineering blogs, technical video tutorials, AI-assisted explanations, and personal study notes
- **Image Credits**: Diagrams in `readme-assets/` were custom-designed for this repository; some figures in the main notebook originate from public tutorials and technical articles for personal study only (please contact to remove if any credit/removal is needed)

---

<div align="center">

If these notes help you, consider giving the repo a ⭐ **[Star](https://github.com/zhangzb040630/JUC-Learning-Notes)**!

<sub>Happy Coding &amp; Keep Concurrency Safe</sub>

</div>
