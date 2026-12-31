<div align="center">

![JUC 并发编程学习笔记 Banner](readme-assets/banner.png)

# JUC 并发编程学习笔记

**从线程基础、管程锁与内存模型，到 AQS、线程池与并发集合源码**

**简体中文** | [English](README.md)

[![GitHub Stars](https://img.shields.io/github/stars/zhangzb040630/JUC-Learning-Notes?style=flat-square&logo=github&color=2563eb)](https://github.com/zhangzb040630/JUC-Learning-Notes/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/zhangzb040630/JUC-Learning-Notes?style=flat-square&logo=git&color=4f46e5)](https://github.com/zhangzb040630/JUC-Learning-Notes/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/zhangzb040630/JUC-Learning-Notes?style=flat-square&color=0891b2)](https://github.com/zhangzb040630/JUC-Learning-Notes)
![Content Lines](https://img.shields.io/badge/笔记体量-11%2C500%2B_行-059669?style=flat-square)
![Diagrams](https://img.shields.io/badge/原理配图-177_张-7c3aed?style=flat-square)
![Chapters](https://img.shields.io/badge/核心专题-7_基础_%2B_20_进阶-d97706?style=flat-square)

<br />

[📖 开始阅读主笔记](./juc并发编程%20.md) · [🗺️ 知识全景](#-知识体系全景图) · [⚡ 核心速查](#-核心知识点深度速查) · [⚖️ 选型矩阵](#-并发工具对比选型矩阵) · [🚧 避坑指南](#-常见并发坑与最佳实践) · [💻 核心代码](#-精选核心代码片段) · [🖼️ 笔记预览](#-笔记精选预览) · [🎯 面试速查](#-高频面试题速查) · [📚 完整目录](#-完整章节目录)

</div>

---

> [!TIP]
> 本仓库是系统整理的 **Java 并发编程（JUC）长篇实战与源码学习笔记**，主文件为 **[juc并发编程 .md](./juc并发编程%20.md)**（11,500+ 行 · 177 张配图）。
> 如果你准备复习后端并发面试，建议先浏览本页的「**核心速查 / 选型矩阵 / 避坑指南 / 面试速查**」，再通过锚点跳转至主笔记查看完整源码推导与图解。
>
> **作者碎碎念**：
> - 花了将近一个月学的 JUC，内容实在是太多了，以后哪块忘了看哪块，这里把自己理解的都总结成了笔记，有需要的小伙伴自取哦 😉
> - 建议将 `juc并发编程 .md` 放到 **Typora** 中观看，可以根据目录自行选择需要的部分，里面包含了很多图文帮助理解 😎
> - 既可以从 0 学习（我就是从 0 学的），也可以当作面试八股文查漏补缺，底层实现原理和源码解析都在里面。

---

## 🗺️ 知识体系全景图

![JUC 知识体系全景图](readme-assets/juc-roadmap.png)

### 推荐学习顺序时间线

按「**概念 → 锁机制 → 内存语义 → 无锁优化 → 工具源码 → 并发集合**」由浅入深推进，建议分 6 个阶段逐层攻克：

| 阶段 | 专题模块 | 对应章节 | 学习重点 | 建议定位 |
| :---: | :--- | :--- | :--- | :---: |
| **01** | **线程基础** | [一 ~ 七](./juc并发编程%20.md#一进程和线程) | 进程/线程、并发/并行、栈帧与上下文切换、`start`/`run`/`join`/`interrupt`、守护线程 | 入门打底 |
| **02** | **管程与锁** | [共享模型之管程 一 ~ 十四](./juc并发编程%20.md#共享模型之管程) | `synchronized`、Monitor、锁升级、`wait`/`notify`、`park`/`unpark`、`ReentrantLock`、经典同步模式 | 核心重点 |
| **03** | **内存模型** | [十五. 共享模型之内存](./juc并发编程%20.md#十五共享模型之内存) | JMM、可见性/原子性/有序性、`volatile` 内存屏障、DCL 单例、`happens-before` 规则 | 理论进阶 |
| **04** | **无锁与不可变** | [十六 ~ 十七](./juc并发编程%20.md#十六共享模型之无锁) | CAS + `volatile`、原子类、ABA 问题、`LongAdder`、`final` 原理、享元模式、自定义连接池 | 性能进阶 |
| **05** | **并发工具与 AQS** | [十八 ~ 十九](./juc并发编程%20.md#十八并发工具) | 手写线程池、`ThreadPoolExecutor`、Fork/Join、AQS、读写锁、`StampedLock`、三大协作工具 | 源码攻坚 |
| **06** | **并发安全集合** | [二十. 并发安全集合类](./juc并发编程%20.md#二十并发安全集合类) | `HashMap` 并发问题、`ConcurrentHashMap`（JDK 7 / JDK 8）、`CopyOnWriteArrayList` | 综合收官 |

---

## ⚡ 核心架构图解深度剖析

![synchronized 锁升级路径与 Monitor 结构图](readme-assets/lock-escalation.png)

![Java 内存模型与 volatile / happens-before 机制图](readme-assets/jmm-volatile.png)

![AQS 底层同步器架构与子类生态图](readme-assets/aqs-architecture.png)

![ThreadPoolExecutor 调度引擎与 ConcurrentHashMap 演进图](readme-assets/threadpool-chm.png)

---

## 📌 核心知识点深度速查

### 1. 线程安全三要素与解决手段

| 特性 | 含义 | 常见破环原因 | 典型解决手段 |
| :--- | :--- | :--- | :--- |
| **原子性** | 一组操作要么全部执行且不被中断，要么都不执行 | CPU 时间片切换导致指令交错执行 | `synchronized`、`ReentrantLock`、原子类（CAS） |
| **可见性** | 一个线程对共享变量的修改能及时被其他线程看到 | CPU 缓存 / 工作内存副本未及时同步回主内存 | `volatile`、`synchronized`、`Lock`、`final` |
| **有序性** | 程序代码按预期顺序生效 | 编译器与处理器为了优化进行的指令重排序 | `volatile`（内存屏障）、`happens-before` 规则 |

### 2. `synchronized` 锁升级与 Monitor 要点

- **加锁位置与锁对象**：修饰代码块锁括号内指定对象；修饰普通方法锁 `this` 实例；修饰静态方法锁当前类的 `Class` 对象（详解：[二. synchronized](./juc并发编程%20.md#二synchronized)）。
- **Monitor（重量级锁）核心结构**：对象头 `MarkWord` 关联操作系统 Monitor，内部由 **`Owner`**（当前持锁线程）、**`EntryList`**（`BLOCKED` 竞争队列）、**`WaitSet`**（`WAITING` 等待集合）组成（详解：[五. Monitor](./juc并发编程%20.md#五monitor)）。
- **锁优化阶梯**：
  - **偏向锁**：同一线程反复重入时减少无谓 CAS 开销；出现竞争或调用 hashCode 等场景时触发撤销。
  - **轻量级锁**：线程交替执行、无激烈竞争时，通过栈帧 Lock Record 与对象头进行 CAS 交换加锁。
  - **锁膨胀 & 自旋优化**：CAS 失败升级为重量级锁；竞争短暂场景通过自旋避免线程频繁挂起/唤醒的上下文切换开销。

### 3. `ThreadPoolExecutor` 7 大核心参数与拒绝策略

| 参数 | 作用 | 关键注意事项 |
| :--- | :--- | :--- |
| `corePoolSize` | 核心线程数（默认常驻保留） | IO 密集型可适当放大，CPU 密集型接近核数 |
| `maximumPoolSize` | 最大线程数（核心 + 救急线程） | 只有**阻塞队列满**后才会创建救急线程 |
| `keepAliveTime` / `unit` | 救急线程空闲存活时间与单位 | 空闲超时后自动回收，避免资源浪费 |
| `workQueue` | 阻塞任务队列 | **无界队列**会导致救急线程永不创建且有 OOM 风险 |
| `threadFactory` | 创建线程的工厂 | 建议自定义**有意义的线程名称**，方便排查问题 |
| `handler` | 队列满且达到最大线程数时的拒绝策略 | 按业务容忍度选择抛异常、回退执行或丢弃 |

> **为什么用单个 `ctl` 整数存状态和线程数？** 将高 3 位存线程池状态、低 29 位存线程数量合并到一个 `AtomicInteger ctl` 中，更新时只需**一次 CAS 操作**即可同时保证状态与数量的原子性（详解：[3. ThreadPoolExecutor](./juc并发编程%20.md#3threadpoolexecutor)）。

| 拒绝策略 | 行为 | 适用场景 |
| :--- | :--- | :--- |
| **`AbortPolicy`**（默认） | 直接抛出 `RejectedExecutionException` | 核心业务，需立即感知过载并告警 |
| **`CallerRunsPolicy`** | 由提交任务的**调用者线程**自己执行 | 允许背压降速、不想丢失任务的场景 |
| **`DiscardOldestPolicy`** | 丢弃队列头部**等待最久**的任务并重试提交 | 允许旧数据过期的实时任务 |
| **`DiscardPolicy`** | 静默丢弃新任务，不抛异常 | 非核心统计、日志上报等可容忍丢失的任务 |

### 4. `volatile` 与 `happens-before` 核心规则

- **`volatile` 保证**：**可见性**（写后刷主存，读前失效缓存）+ **有序性**（写屏障/读屏障禁止重排序）；**不保证原子性**（例如 `i++` 仍需加锁或原子类）。
- **`happens-before` 常见规则**（[查看详解](./juc并发编程%20.md#10happens-before规则)）：
  - 解锁 `synchronized` 之前的写 → 后续同一把锁加锁之后的读可见。
  - `volatile` 变量写 → 后续对该变量的读可见。
  - 线程 `start()` 之前的写 → 该线程启动后的读可见。
  - 线程结束前的写 → 其他线程调用 `t.join()` 返回后的读可见。
  - 线程调用 `t2.interrupt()` 之前的写 → `t2` 检测到中断状态后的读可见。
  - 传递性：若 A happens-before B，且 B happens-before C，则 A happens-before C。

---

## ⚖️ 并发工具对比选型矩阵

### 1. 锁机制选型

| 维度 | `synchronized` | `ReentrantLock` | `ReentrantReadWriteLock` | `StampedLock` |
| :--- | :--- | :--- | :--- | :--- |
| **实现层面** | JVM 关键字（Monitor） | JDK 层面（AQS） | JDK 层面（AQS 状态拆分） | JDK 8 印章锁 |
| **释放方式** | 自动释放（含异常） | 需 `finally` 手动 `unlock()` | 需手动释放读/写锁 | 需配合印章 `stamp` 释放 |
| **可中断 / 超时** | 不支持 | 支持 `lockInterruptibly` / `tryLock` | 支持 | 支持 |
| **公平锁 / 多条件变量** | 非公平 · 单 `WaitSet` | 支持公平/非公平 · 多 `Condition` | 支持公平/非公平 | 不支持 `Condition` |
| **读写分离 / 乐观读** | 不支持 | 不支持 | 读读并发、读写/写写互斥 | **支持乐观读** `tryOptimisticRead` |
| **推荐场景** | 简单互斥、竞争不复杂 | 需超时、中断、多条件唤醒 | 读多写少、一致性要求高 | 极度读多写少、追求极致吞吐 |

### 2. 线程协作工具选型

| 工具类 | 核心机制 | 是否可复用 | 典型场景 | 笔记跳转 |
| :--- | :--- | :---: | :--- | :---: |
| **`CountDownLatch`** | 倒计数归零后唤醒等待线程 | ❌ 一次性 | 主线程等待多个并行子任务全部完成 | [查看](./juc并发编程%20.md#6countdownlatch) |
| **`CyclicBarrier`** | 多线程互相等待到达屏障后统一放行 | ✅ 可循环复用 | 多轮次批处理 / 阶段性并行计算 | [查看](./juc并发编程%20.md#7cyclicbarrier) |
| **`Semaphore`** | 限制同时访问共享资源的许可数 | ✅ 归还许可复用 | 接口限流、连接池 / 资源池并发控制 | [查看](./juc并发编程%20.md#5semaphore-信号量) |

### 3. 线程通信原语对比

| 维度 | `wait()` / `notify()` | `LockSupport.park()` / `unpark()` |
| :--- | :--- | :--- |
| **前提条件** | 必须在 `synchronized` 同步代码块内调用 | 无需获取任何锁即可调用 |
| **精确唤醒** | `notify()` 随机唤醒、`notifyAll()` 全部唤醒 | 可**指定唤醒某个具体线程** |
| **调用顺序** | 必须先 `wait` 后 `notify`（否则丢失信号） | 支持先 `unpark` 后 `park`（许可机制） |
| **阻塞对象** | 挂在 Monitor 的 `WaitSet` 上 | 直接作用在目标线程上 |

### 4. 无锁计数与并发集合演进

| 对比项 | `AtomicLong` | `LongAdder` |
| :--- | :--- | :--- |
| **核心原理** | 单一 `volatile value` + CAS 自旋更新 | 分段累加：`base` + `Cell[]` 数组分散竞争，最后汇总 |
| **低并发场景** | 性能优秀、内存开销小 | 略逊或持平 |
| **高并发写场景** | CAS 竞争激烈、频繁失败重试 | **吞吐量显著更高**（热点分散） |
| **适用场景** | 少量线程、需实时精确值 | 高并发统计（QPS、点击量、监控计数） |

| 对比维度 | JDK 7 `ConcurrentHashMap` | JDK 8 `ConcurrentHashMap` |
| :--- | :--- | :--- |
| **底层数据结构** | `Segment[]`（不可扩容）+ `HashEntry[]` + 链表 | `Node[]` + 链表 + **红黑树**（树化优化查询） |
| **初始化时机** | 构造器**立即创建** `Segment` 数组 | **懒惰初始化**，仅算容量存入 `sizeCtl`，首次使用创建 |
| **锁机制与粒度** | **分段锁**（`Segment` 继承 `ReentrantLock`，默认 16） | **`CAS` + `synchronized`**，仅锁住哈希桶头节点 |
| **并发扩容** | 单 `Segment` 独立扩容，并发度受限 | 引入 **`ForwardingNode`**，支持多线程**协作扩容** |
| **链表插入（扩容）** | `HashMap` JDK 7 使用**头插法**（多线程易成环死循环） | 改用**尾插法**，避免成环问题 |
| **对应章节** | [JDK 7 实现原理](./juc并发编程%20.md#4concurrenthashmap-jdk-7实现原理) | [JDK 8 实现原理](./juc并发编程%20.md#3concurrenthashmap-jdk-8实现原理) |

---

## 🚧 常见并发坑与最佳实践

| # | 常见踩坑 | 根因分析 | 推荐做法 | 笔记定位 |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **直接调用 `t.run()` 未开启新线程** | `run()` 只是普通方法调用，仍在当前线程执行 | 必须调用 `t.start()` 由 JVM 启动新 OS 线程 | [查看](./juc并发编程%20.md#1run-和-start) |
| 2 | **组合调用线程安全类仍出现竞态** | 单个方法虽加锁，但「先查后改」多步组合非原子 | 对整个临界区组合逻辑加锁或使用原子复合方法 | [查看](./juc并发编程%20.md#1方法组合使用线程不一定安全) |
| 3 | **DCL 单例遗漏 `volatile`** | `new Singleton()` 可能指令重排序，返回半初始化对象 | 实例字段必须加 `volatile` 禁止重排序 | [查看](./juc并发编程%20.md#9double-checked-locking-问题解决) |
| 4 | **`ReentrantLock` 忘记释放锁** | 业务抛异常跳过 `unlock()`，导致锁永久泄露 | 始终在 **`try { ... } finally { lock.unlock(); }`** 中释放 | [查看](./juc并发编程%20.md#1使用) |
| 5 | **多把锁顺序不一致引发死锁** | 线程互相持锁并等待对方释放，永久阻塞 | 统一加锁顺序、缩小锁粒度，或用 `tryLock` 超时机制 | [查看](./juc并发编程%20.md#死锁) |
| 6 | **CAS 忽略 ABA 问题** | 值从 `A → B → A`，普通 CAS 误以为未发生变化 | 使用 `AtomicStampedReference` 携带版本号校验 | [查看](./juc并发编程%20.md#原子引用-aba-问题) |
| 7 | **盲目使用无界队列线程池引发 OOM** | `Executors` 部分快捷方法队列/线程数无界，任务堆积 | 推荐手动 `new ThreadPoolExecutor(...)` 明确边界与拒绝策略 | [查看](./juc并发编程%20.md#3threadpoolexecutor) |
| 8 | **误以为 `CopyOnWriteArrayList` 强一致** | 读操作基于旧数组快照无锁遍历，写操作复制新数组 | 仅用于**读多写少**且允许**弱一致性**的场景 | [查看](./juc并发编程%20.md#get--弱一致性) |

---

## 💻 精选核心代码片段

以下片段直接节选自 [juc并发编程 .md](./juc并发编程%20.md)，点击折叠条可展开阅读：

<details>
<summary><b>1. DCL 双重检查锁单例（<code>volatile</code> 防止指令重排序）</b></summary>

```java
public final class Singleton {
    private Singleton() { }
    private static volatile Singleton INSTANCE = null;
    public static Singleton getInstance() {
        // 首次访问会同步，而之后的使用没有 synchronized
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
> 完整原理见 [9. double-checked locking 问题解决](./juc并发编程%20.md#9double-checked-locking-问题解决)

</details>

<details>
<summary><b>2. 基于 AQS 手写自定义独占锁（<code>MyLock</code> + <code>MySync</code>）</b></summary>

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
            // 先清空持有者再将 state 置 0，确保 volatile 写对后续线程可见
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
    // ... lock / unlock 委托给 sync.acquire(1) / sync.release(1)
}
```
> 完整实现见 [使用同步器，自定义锁](./juc并发编程%20.md#使用同步器自定义锁)

</details>

<details>
<summary><b>3. 手写线程池核心调度逻辑（<code>ThreadPool.execute</code>）</b></summary>

```java
public void execute(Runnable task) {
    synchronized (workers) {
        // 如果工作线程数小于核心线程数，创建新 worker 直接执行
        if (workers.size() < corePoolSize) {
            Worker worker = new Worker(task);
            log.debug("新增worker：{}, {}", worker, task);
            workers.add(worker);
            worker.start();
        } else {
            // 否则加入阻塞任务队列等待消费
            log.debug("加入任务队列：{}", task);
            taskQueue.put(task);
        }
    }
}
```
> 完整代码（含 `BlockingQueue`、超时等待与拒绝策略）见 [2. 自定义线程池](./juc并发编程%20.md#2自定义线程池)

</details>

---

## 🖼️ 笔记精选预览

以下 6 张图解直接精选自仓库真实笔记配图，点击标题可跳转查看完整推导：

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./juc并发编程.assets/屏幕截图%202026-03-23%20215235.png" alt="Monitor 监视器锁原理图" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#2monitor监视器锁">Monitor 监视器锁结构</a></b><br />Owner · EntryList · WaitSet</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程.assets/屏幕截图%202026-03-29%20225400.png" alt="Java 线程状态转换全景图" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#十一线程状态转换">Java 六种线程状态转换</a></b><br />完整状态流转路径</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程%20%201.assets/579981643-7e89c9e5096439ee_fix732.webp" alt="JMM 内存模型示意图" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#1java内存模型">JMM 主内存与工作内存</a></b><br />共享变量与线程副本</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./juc并发编程%20%201.assets/屏幕截图%202026-04-06%20164750.png" alt="自定义线程池与阻塞队列模型图" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#2自定义线程池">自定义线程池与阻塞队列</a></b><br />poll 消费与 put 投递</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程%20.assets/屏幕截图%202026-04-07%20174704.png" alt="四种拒绝策略 UML 图" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#拒绝策略">四种拒绝策略 UML</a></b><br />RejectedExecutionHandler</sub>
    </td>
    <td align="center" width="33%">
      <img src="./juc并发编程%20.assets/屏幕截图%202026-04-19%20230904.png" alt="ConcurrentHashMap JDK 7 分段锁结构图" width="98%" />
      <br />
      <sub><b><a href="./juc并发编程%20.md#4concurrenthashmap-jdk-7实现原理">CHM (JDK 7) 分段锁</a></b><br />Segment + HashEntry + 链表</sub>
    </td>
  </tr>
</table>

---

## 🎯 高频面试题速查

| # | 高频问题 | 一句话核心提示 | 直达笔记 |
| :-: | :--- | :--- | :---: |
| 1 | `start()` 和 `run()` 有什么区别？ | `start()` 启动新线程异步执行；直接调 `run()` 仅是当前线程普通方法调用 | [详解](./juc并发编程%20.md#1run-和-start) |
| 2 | `sleep()` 和 `wait()` 的核心区别？ | `sleep()` 是 `Thread` 静态方法且不释放锁；`wait()` 属 `Object` 且会释放 Monitor 锁 | [详解](./juc并发编程%20.md#3sleep) |
| 3 | `synchronized` 底层怎么实现与优化？ | 对象头 MarkWord 关联 Monitor，并引入偏向锁、轻量级锁、锁膨胀与自旋优化 | [详解](./juc并发编程%20.md#六synchronized优化原理) |
| 4 | `wait`/`notify` 与 `park`/`unpark` 区别？ | 前者依赖锁、按集合唤醒；后者面向线程本身，支持先 `unpark` 后 `park` | [详解](./juc并发编程%20.md#十park--unpark) |
| 5 | 死锁、活锁、饥饿分别是什么？ | 死锁互相持锁等待、活锁反复避让、饥饿长期拿不到执行机会 | [详解](./juc并发编程%20.md#死锁) |
| 6 | `volatile` 如何保证可见性与有序性？ | 写屏障强制刷回主存并禁止重排序，读屏障确保读取最新值（不保证原子性） | [详解](./juc并发编程%20.md#7volatile原理) |
| 7 | DCL 单例为什么必须加 `volatile`？ | 防止 `new Singleton()` 指令重排序导致其他线程拿到半初始化对象 | [详解](./juc并发编程%20.md#9double-checked-locking-问题解决) |
| 8 | 什么是 `happens-before` 规则？ | 规定多线程间写操作对读操作可见的偏序保证（锁、`volatile`、`join`、`interrupt` 等） | [详解](./juc并发编程%20.md#10happens-before规则) |
| 9 | CAS 原理是什么？ABA 问题怎么解决？ | 比较并交换原子指令 + `volatile`；用 `AtomicStampedReference` 加版本号解决 | [详解](./juc并发编程%20.md#原子引用-aba-问题) |
| 10 | `LongAdder` 为什么比 `AtomicLong` 更快？ | 分散竞争到多个 `Cell` 累加单元，最终汇总求值降低 CAS 失败自旋 | [详解](./juc并发编程%20.md#8原子累加器) |
| 11 | `ThreadPoolExecutor` 参数与提交流程？ | 核心线程 → 阻塞队列 → 最大线程 → 拒绝策略，`ctl` 合并状态与线程数 | [详解](./juc并发编程%20.md#3threadpoolexecutor) |
| 12 | AQS 底层是如何实现锁与同步器的？ | `state` + CLH 队列 + 模板方法，子类重写获取/释放钩子即可定制同步器 | [详解](./juc并发编程%20.md#1aqs-原理) |
| 13 | `ConcurrentHashMap` JDK 7 与 8 区别？ | 分段锁 + 头插法演进为 `CAS + synchronized` 锁桶头 + 红黑树 + 协作扩容 | [详解](./juc并发编程%20.md#3concurrenthashmap-jdk-8实现原理) |
| 14 | `CopyOnWriteArrayList` 为何弱一致性？ | 写操作加锁复制新数组替换，读操作无锁基于旧数组快照遍历 | [详解](./juc并发编程%20.md#5copyonwritearraylist) |

---

## 🛠️ 手写核心代码与经典模式清单

| 实现 / 模式 | 核心类 / 关键机制 | 设计思想 | 章节跳转 |
| :--- | :--- | :--- | :---: |
| **两阶段终止模式（一）** | `TwoPhaseTermination` | 基于 `interrupt()` 优雅停止线程 | [跳转](./juc并发编程%20.md#11两阶段终止模式-一) |
| **两阶段终止模式（二）** | `TwoPhaseTermination2` | 使用 `volatile` 停止标记改进可见性 | [跳转](./juc并发编程%20.md#4两阶段终止模式二) |
| **犹豫模式（Balking）** | `TwoPhaseTermination2` | 避免重复启动/重复执行初始化动作 | [跳转](./juc并发编程%20.md#5犹豫模式) |
| **保护性暂停模式** | `GuardedObject` | 单结果线程间同步传递（含超时与解耦） | [跳转](./juc并发编程%20.md#八同步模式-保护性暂停) |
| **生产者 / 消费者模式** | `MessageQueue` | 基于阻塞队列实现异步解耦与流量缓冲 | [跳转](./juc并发编程%20.md#九异步模式-生产者消费者) |
| **自定义连接池** | `Pool` | 基于 `AtomicIntegerArray` 与 `wait`/`notify` 复用连接 | [跳转](./juc并发编程%20.md#5自定义连接池) |
| **手写自定义线程池** | `BlockingQueue<T>` + `ThreadPool` | 完整实现任务队列、工作线程、超时与拒绝策略 | [跳转](./juc并发编程%20.md#2自定义线程池) |
| **自定义独占锁** | `MyLock` + `MySync` | 继承 `AbstractQueuedSynchronizer` 实现 `Lock` 接口 | [跳转](./juc并发编程%20.md#使用同步器自定义锁) |

---

## 📚 完整章节目录

<details>
<summary><b>点击展开全部 7 个基础章节 + 20 个进阶专题（直达对应锚点）</b></summary>

<br />

### 第一部分：线程基础

| 章节 | 核心内容 |
| :--- | :--- |
| [一. 进程和线程](./juc并发编程%20.md#一进程和线程) | 进程与线程的概念、资源分配与指令流 |
| [二. 并行和并发](./juc并发编程%20.md#二并行和并发) | 宏观并发与微观交替、多核并行及混合场景 |
| [三. 同步和异步](./juc并发编程%20.md#三同步和异步) | 同步等待与异步执行、单核/多核效率结论 |
| [四. Java 线程](./juc并发编程%20.md#四java线程) | `Thread`、`Runnable`、`FutureTask` + `Callable` 创建线程及原理 |
| [五. 线程运行原理](./juc并发编程%20.md#五线程运行原理) | 虚拟机栈与栈帧结构、线程上下文切换（Thread Context Switch） |
| [六. 线程方法](./juc并发编程%20.md#六线程方法) | `start`/`run`、线程状态、`sleep`、`interrupt`、`yield`、优先级、`join`、两阶段终止模式（一） |
| [七. 主线程和守护线程](./juc并发编程%20.md#七主线程和守护线程) | 守护线程生命周期及 `setDaemon(true)` |

### 第二部分：[共享模型之管程](./juc并发编程%20.md#共享模型之管程)及进阶专题

| 章节 | 核心内容 |
| :--- | :--- |
| [一. 线程安全问题](./juc并发编程%20.md#一线程安全问题) | 临界区、竞态条件 |
| [二. synchronized](./juc并发编程%20.md#二synchronized) | 代码块、普通方法与静态方法加锁方式及锁对象 |
| [三. 变量的线程安全](./juc并发编程%20.md#三变量的线程安全) | 成员变量、静态变量与局部变量的线程安全性分析 |
| [四. 常见的线程安全类](./juc并发编程%20.md#四常见的线程安全类) | 方法组合调用的非原子性、`String` 的安全性 |
| [五. Monitor](./juc并发编程%20.md#五monitor) | Java 对象头、Monitor 监视器锁结构与工作流程 |
| [六. synchronized 优化原理](./juc并发编程%20.md#六synchronized优化原理) | 轻量级锁、锁膨胀、自旋优化、偏向锁 |
| [七. wait / notify](./juc并发编程%20.md#七wait--notify) | 等待唤醒原理、核心 API 与实践案例 |
| [八. 同步模式 - 保护性暂停](./juc并发编程%20.md#八同步模式-保护性暂停) | 设计思路、超时控制、`join` 原理、解耦（Mailboxes） |
| [九. 异步模式 - 生产者/消费者](./juc并发编程%20.md#九异步模式-生产者消费者) | 消息队列模型与多线程生产消费实现 |
| [十. Park & UnPark](./juc并发编程%20.md#十park--unpark) | API 使用、与 `wait`/`notify` 对比、底层原语原理 |
| [十一. 线程状态转换](./juc并发编程%20.md#十一线程状态转换) | Java 六种线程状态的流转全景 |
| [十二. 多把锁](./juc并发编程%20.md#十二多把锁) | 锁粒度拆分与活跃性问题（死锁、活锁、饥饿） |
| [十三. ReentrantLock 可重入锁](./juc并发编程%20.md#十三reentrantlock-可重入锁) | 可重入、可打断、锁超时、公平锁、条件变量（`Condition`） |
| [十四. 同步模式 - 控制线程运行次序](./juc并发编程%20.md#十四同步模式-控制线程运行次序) | 固定顺序执行与交替输出模式 |
| [十五. 共享模型之内存](./juc并发编程%20.md#十五共享模型之内存) | JMM、可见性、原子性、有序性、两阶段终止模式（二）、犹豫模式、`volatile`、DCL、`happens-before` 规则 |
| [十六. 共享模型之无锁](./juc并发编程%20.md#十六共享模型之无锁) | CAS 工作方式与 `volatile`、原子整数/引用（ABA 解决）/数组/字段更新器、`LongAdder` 等原子累加器 |
| [十七. 共享模型之不可变](./juc并发编程%20.md#十七共享模型之不可变) | 不可变类、`String` 不可变、保护性拷贝、享元模式、自定义连接池、`final` 原理 |
| [十八. 并发工具](./juc并发编程%20.md#十八并发工具) | 手写自定义线程池、`ThreadPoolExecutor` 核心参数与拒绝策略、工作线程模式、Tomcat 线程池、Fork/Join |
| [十九. JUC 工具包](./juc并发编程%20.md#十九juc工具包) | AQS 底层原理、`ReentrantLock` 源码、`ReentrantReadWriteLock`、`StampedLock`、`Semaphore`、`CountDownLatch`、`CyclicBarrier` |
| [二十. 并发安全集合类](./juc并发编程%20.md#二十并发安全集合类) | `HashMap` 并发问题、`ConcurrentHashMap`（JDK 8 & JDK 7 底层源码对比）、`CopyOnWriteArrayList` |

</details>

---

## 📁 仓库结构

```text
.
├── README.md                 # English README（GitHub 默认首页，英文版文档与索引）
├── README.zh-CN.md           # 中文 README（项目门面、全景图、速查手册与面试索引）
├── readme-assets/            # README 专属暗色架构风配图（2x 高清 PNG + SVG 源文件）
│   ├── banner.png            # 顶部封面 Banner（同目录保留 .svg 矢量源）
│   ├── juc-roadmap.png       # 四步全景与学习路线图
│   ├── lock-escalation.png   # synchronized 锁升级与 Monitor 结构图
│   ├── jmm-volatile.png      # JMM 内存模型与 volatile 屏障图
│   ├── aqs-architecture.png  # AQS 底层架构与子类生态图
│   └── threadpool-chm.png    # ThreadPoolExecutor 与 ConcurrentHashMap 演进图
├── juc并发编程 .md            # 主学习笔记（含完整代码、原理讲解与源码分析）
├── juc并发编程.assets/        # 笔记配图资源（第 1 批，72 个文件）
├── juc并发编程 .assets/       # 笔记配图资源（第 2 批，93 个文件）
└── juc并发编程  1.assets/     # 笔记配图资源（第 3 批，36 个文件）
```

> [!NOTE]
> 主笔记文件名末尾包含一个空格（`juc并发编程 .md`），配图分别位于三个 `.assets` 目录中。为避免已有外链与图片路径失效，仓库保留了原始目录结构；克隆到本地后，推荐直接使用 **Typora**、**VS Code** 或 **Obsidian** 打开即可完整渲染。

---

## 👥 适用人群与声明

- **适用人群**：Java 后端开发者 · 准备后端面试的求职者 · 想深入理解 JUC 同步器与并发容器源码的学习者
- **内容来源**：JDK 源码阅读与调试分析、一线大厂技术博客与公众号深度解析、优质并发编程视频教程总结、AI 讲解与个人实践思考整理
- **图片声明**：`readme-assets/` 中的 SVG 矢量图专为本仓库设计制作；笔记正文中的部分示意图来自网络资料、视频教程与技术文章（仅用于个人学习交流，如有侵权请联系删除）

---

<div align="center">

如果这份笔记对你有帮助，欢迎点一颗 ⭐ **[Star](https://github.com/zhangzb040630/JUC-Learning-Notes)** 支持一下！

<sub>Happy Coding &amp; Keep Concurrency Safe</sub>

</div>
