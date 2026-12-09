# 12 内核机制

本章讲内核的 "底层管道"：trap/中断、IRQL、DPC、APC、dispatcher 与等待、计时器、工作线程、内核锁、异常分发（SEH）、WNF，逐一对应 Linux。系统调用路径与启动流程见 [架构](01-architecture.md)；建立在这些机制之上的服务、事件日志/ETW、崩溃转储与蓝屏见 [服务、日志与诊断](13-services-diagnostics.md)；调试器用法见 [工具与调试](20-tools-debugging.md)。

## Trap、中断与异常

Windows 用 "trap" 统称中断、异常、系统调用的入口。内核的 trap handler（`KiXxx`，如 `KiPageFault`、`KiSystemCall64`）保存一个 **trap frame**（`KTRAP_FRAME`，≈ Linux 的 `struct pt_regs`），然后分派：

| 来源 | Windows 处理 | Linux 处理 |
|---|---|---|
| 设备中断 | IDT → `KiInterruptDispatch` → 驱动的 ISR（`KINTERRUPT` 对象）在 DIRQL 运行 | IDT → `common_interrupt` → `handle_irq` → `irq_handler_t` |
| 异常（#PF、#GP、#DE…） | `KiXxxFault` → `KiDispatchException` → SEH / 调试器 / bugcheck | trap handler → `force_sig`、`do_page_fault`，内核里则 oops/fixup |
| 系统调用 | `syscall` → `KiSystemCall64` → SSDT | `entry_SYSCALL_64` → `sys_call_table` |
| IPI | `KiIpiInterrupt`，IRQL=IPI_LEVEL | `smp_call_function` 向量 |

中断控制器：APIC/x2APIC，Windows 抽象成 HAL 里的 "中断向量 ↔ IRQL" 映射（x64 上 IRQL 直接是 CR8 = TPR 的高 4 位，向量号 / 16 即 IRQL）。MSI/MSI-X 驱动通过 `IoConnectInterruptEx` 连接。

观察：WinDbg `!idt`（中断表）、`!irql`、`!pcr`/`!prcb`；Process Explorer 的伪进程 "Interrupts"（硬件中断与 DPC 合计）显示 CPU 时间；WPR/WPA 的 "DPC/ISR" 图（≈ `/proc/interrupts` + `perf` 的 irq 统计）。

## IRQL：Windows 最核心的概念之一

IRQL（Interrupt Request Level）是每个 CPU 当前的 "中断屏蔽级别"。一个 CPU 运行在某 IRQL 时，同级或更低的中断被屏蔽。x64 取值：

| IRQL | 值 | 含义 | 能做什么 | Linux 对应上下文 |
|---|---|---|---|---|
| `PASSIVE_LEVEL` | 0 | 普通线程代码 | 一切：等待、访问可分页内存 | 进程上下文，可睡眠 |
| `APC_LEVEL` | 1 | 屏蔽 APC（fast mutex 持有时） | 可分页内存，可做部分等待 | 进程上下文 + 屏蔽某些 task_work |
| `DISPATCH_LEVEL` | 2 | 调度器被屏蔽；DPC 与 spinlock 持有者运行于此 | **不能等待（不能阻塞）**，**不能访问可分页内存** | `preempt_disable()` / `local_bh_disable()` / softirq 上下文 |
| DIRQL | 3–11 | 设备中断 | 只能做最少的事并排 DPC | hardirq 上下文 |
| `SYNCH_LEVEL` | 12 | 内核内部同步（IPI 相关） | — | — |
| `CLOCK_LEVEL` | 13 | 时钟中断 | — | timer hardirq |
| `IPI_LEVEL`/`POWER_LEVEL` | 14 | 处理器间中断、电源失效 | — | IPI 处理 |
| `PROFILE_LEVEL`/`HIGH_LEVEL` | 15 | 性能采样、屏蔽一切 | — | NMI 近似（实际 NMI 不受 IRQL 屏蔽） |

要点：

- **IRQL ≥ DISPATCH_LEVEL 时访问 paged-out 内存 = 蓝屏**（`IRQL_NOT_LESS_OR_EQUAL` 0x0A / `DRIVER_IRQL_NOT_LESS_OR_EQUAL` 0xD1）。因为缺页处理需要等待 I/O，而这个级别不能等待。Linux 的对应规则是 "原子上下文不能睡眠"（`might_sleep()` 报 "BUG: scheduling while atomic"），但 Linux 内核内存本身不换页，所以没有 "分页池" 这个陷阱。蓝屏与内核转储见 [13 章](13-services-diagnostics.md#bugcheck蓝屏vs-kernel-panic)。
- IRQL 是**处理器**属性，不是线程属性。线程在 DISPATCH_LEVEL 时不会被切换，直到降回去。
- 用户态代码总在 PASSIVE_LEVEL。
- 驱动 API 文档都标注了 "IRQL <= DISPATCH_LEVEL" 这样的要求，Driver Verifier 会检查（≈ `CONFIG_DEBUG_ATOMIC_SLEEP` + lockdep）。

API：`KeGetCurrentIrql()`、`KeRaiseIrql()`/`KeLowerIrql()`；WinDbg `!irql`。

## DPC ≈ softirq/tasklet

ISR 在 DIRQL 只做最少工作（ack 硬件、读状态），然后 `KeInsertQueueDpc` 排一个 **DPC**（Deferred Procedure Call，`KDPC` 对象），等 CPU IRQL 降到 DISPATCH_LEVEL 以下时触发 DISPATCH_LEVEL 软件中断来执行 DPC 队列。I/O 完成（`IoCompleteRequest`）通常在 DPC 里做。

| | Linux | Windows |
|---|---|---|
| 下半部 | softirq（固定几类）、tasklet（基于 softirq，已不推荐）、threaded IRQ、workqueue | DPC（per-CPU 队列）、threaded DPC、work item |
| 运行上下文 | softirq 不可睡眠，可被 hardirq 打断 | DISPATCH_LEVEL，不可等待，可被 DIRQL 打断 |
| 过载 | 转给 `ksoftirqd/N` 线程 | DPC 队列在 idle 线程或 DPC 深度阈值触发时排空；无类似 ksoftirqd 的 "降级到普通线程" |
| 看门狗 | softlockup/hardlockup detector | DPC watchdog：单个 DPC 或累计 DPC 时间过长 → `DPC_WATCHDOG_VIOLATION` (0x133) |
| 定向 CPU | `raise_softirq` 只在本 CPU | `KeSetTargetProcessorDpc`、DPC importance（较高 importance 的远程 DPC 会向目标 CPU 发 IPI） |
| 线程化 | `request_threaded_irq` | Threaded DPC（`KeInitializeThreadedDpc`），在 PASSIVE 的实时优先级线程中运行，可通过注册表全局关掉 |

DPC 延迟是 Windows 音频/实时性能问题的头号原因，诊断用 **LatencyMon** 或 WPR 的 DPC/ISR 分析（`xperf -on PROC_THREAD+LOADER+DPC+INTERRUPT`）。

## APC：在特定线程上下文中执行

APC（Asynchronous Procedure Call）是 "排给某个**线程**的回调"，在该线程上下文里执行（DPC 不关心当前是哪个线程）。

- **Kernel APC**：special kernel APC（APC_LEVEL 执行，`KeEnterCriticalRegion` 挡不住，只能靠提升 IRQL 或 `KeEnterGuardedRegion`）、normal kernel APC（PASSIVE 执行）。I/O 管理器用它把 I/O 完成结果拷回发起线程的地址空间（"I/O completion APC"），也用于 `NtSuspendThread`、`NtGetContextThread` 等。
- **User APC**：`QueueUserAPC`；只有当目标线程进入 **alertable wait**（`SleepEx(..., TRUE)`、`WaitForSingleObjectEx(..., TRUE)`、`MsgWaitForMultipleObjectsEx(MWMO_ALERTABLE)`、`GetQueuedCompletionStatusEx(..., TRUE)`）时才执行。`ReadFileEx`/`WriteFileEx` 的完成例程就是 user APC（见 [I/O](07-io.md)）。
- **Special user APC**（Windows 11 / Server 2022 起，`QueueUserAPC2` + `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC`）：不需要 alertable，强制打断线程执行 —— 最接近 Linux 的异步信号，所以同样有信号安全问题。
- 线程终止也是靠向线程排一个内核 APC 实现的（≈ Linux 的 `SIGKILL` 在返回用户态时处理）。

对比：user APC ≈ "只能在 `sigsuspend`/`ppoll` 时投递的信号"；kernel APC ≈ `task_work_add()`。

## Kernel dispatcher 与等待

- 所有可等待对象（event、mutex(mutant)、semaphore、timer、process、thread、queue、gate……）头部是 `DISPATCHER_HEADER`，含 `SignalState` 和等待链表。用户态 `WaitForMultipleObjects` 最终进入 `KeWaitForMultipleObjects`。
- 每个等待线程用 `KWAIT_BLOCK` 挂到对象上（一个线程最多等 64 个对象 = `MAXIMUM_WAIT_OBJECTS`；线程自带 4 个内建 wait block）。对象被 signal 时内核遍历 wait block 唤醒线程，并按对象类型做 "副作用"（auto-reset event 复位、semaphore 计数减一、mutant 记录 owner）。
- 早期有全局 dispatcher lock，Windows 7 起改为每对象锁 + 线程锁，扩展性大幅提升。
- 与 Linux 的映射：`DISPATCHER_HEADER` 等待链表 ≈ `wait_queue_head_t`，`KWAIT_BLOCK` ≈ `wait_queue_entry`。但 Linux 没有一个统一的 "可等待对象" 抽象——用户态多路等待靠 fd + `epoll`/`poll`（eventfd、timerfd、pidfd、signalfd 都是把东西变成 fd）。Windows 是反过来：一切都是可等待对象，handle 直接可等。
- `WaitOnAddress`（≈ futex）不走 dispatcher 对象，而是基于 keyed event/alert by thread ID 的机制（见 [同步与 IPC](05-sync-ipc.md)）。

WinDbg：`!thread` 显示 wait blocks 与等待原因，`!object`，`!locks`。用户态：Process Explorer 线程页显示 wait reason；Wait Chain Traversal（`GetThreadWaitChain`，资源监视器 "分析等待链"）可以找死锁。

## 计时器与时钟

- **时钟中断**：默认间隔 15.625 ms（64 Hz）。这是 `Sleep(1)` 实际睡 ~15 ms、`GetTickCount` 分辨率 ~16 ms 的原因。Linux 对应 `CONFIG_HZ`（典型 250/1000）+ hrtimer。
- **`timeBeginPeriod(1)`**：请求更高的时钟中断频率（`timeBeginPeriod` 最小 1 ms；未文档化的 `NtSetTimerResolution` 可到约 0.5 ms）。历史上是**全局**效果（一个程序调用影响整个系统功耗）。Windows 10 2004 起改为按进程计算：未调用的进程不再从中受益；Windows 11 起最小化/不可见窗口的进程请求可能被忽略。查看当前分辨率：Sysinternals `clockres`；查谁请求了高精度：`powercfg /energy`。
- **Dynamic tick**（Windows 8 起）：空闲 CPU 不再周期性收到时钟中断 ≈ Linux `NO_HZ_IDLE`。只有一个 "clock owner" CPU 维护系统时间。
- **Timer coalescing**：`SetWaitableTimerEx` 的 `TolerableDelay`、内核 `KeSetCoalescableTimer` 允许把到期时间对齐到更粗的边界，减少唤醒次数 ≈ Linux 的 `timer_slack_ns` / `prctl(PR_SET_TIMERSLACK)`、round_jiffies。
- **高精度可等待计时器**：`CreateWaitableTimerExW(..., CREATE_WAITABLE_TIMER_HIGH_RESOLUTION, ...)`（Windows 10 1803 起）不依赖全局时钟频率 ≈ hrtimer/`timerfd`。
- 内核计时器（`KTIMER`）按到期时间哈希到 per-CPU 的 timer table ≈ Linux timer wheel。
- 时间源：`QueryPerformanceCounter`（基于 invariant TSC，≈ `clock_gettime(CLOCK_MONOTONIC_RAW)`）、`GetSystemTimePreciseAsFileTime`（≈ `CLOCK_REALTIME`）；KUSER_SHARED_DATA 共享页 ≈ vDSO 数据页。

## 系统工作线程 ≈ kworker/workqueue

驱动在 DISPATCH_LEVEL 无法做的事（等待、访问分页内存、调用 PASSIVE-only API）需要推迟到线程中：

- `IoQueueWorkItem`/`IoQueueWorkItemEx`（推荐，持有 device object 引用防卸载）、`ExQueueWorkItem`（旧）。
- System 进程（PID 4）中有一组 executive worker threads，按优先级分队列（`CriticalWorkQueue`、`DelayedWorkQueue`、`HyperCriticalWorkQueue` 等），线程数按需动态扩展（基于 KQUEUE，与 IOCP 同一个内核对象）。
- 驱动也可用 `PsCreateSystemThread` 自建线程 ≈ `kthread_run`。

| Linux | Windows |
|---|---|
| `kworker/*`、`queue_work`、`system_wq`/`system_highpri_wq` | System 进程中的 worker threads、`IoQueueWorkItem`、critical/delayed 队列 |
| `kthread_create` | `PsCreateSystemThread` |
| `kthreadd` 父进程 | 都属于 System (PID 4) 进程 |
| `ps` 中直接可见 `[kworker/0:1]` | Process Explorer 打开 System 进程线程页，按起始地址（模块!函数）区分 |

用户态对应物是线程池（`TP_WORK`，见 [同步与 IPC](05-sync-ipc.md) / [进程与线程](04-process-thread.md)）。

## 内核同步原语

| Windows | 特点 | Linux 近似 |
|---|---|---|
| `KSPIN_LOCK` + `KeAcquireSpinLock` | 提升到 DISPATCH_LEVEL 后自旋 | `spin_lock_bh` / `spin_lock` + 关抢占 |
| `KeAcquireSpinLockAtDpcLevel` | 已在 DISPATCH 时用 | `spin_lock` in softirq |
| Interrupt spinlock（`KeSynchronizeExecution`、`KeAcquireInterruptSpinLock`） | 提升到 DIRQL，与 ISR 同步 | `spin_lock_irqsave` |
| Queued spinlock（`KeAcquireInStackQueuedSpinLock`） | 每个等待者在自己的栈上自旋，FIFO 公平、缓存友好 | qspinlock（MCS 思想） |
| Executive spinlock（`ExAcquireSpinLockShared/Exclusive`） | 读写自旋锁 | `rwlock_t` |
| Fast mutex / guarded mutex | 不可递归，fast mutex 提升到 APC_LEVEL；Windows 8 起二者实现相同 | `struct mutex` |
| Pushlock（`EX_PUSH_LOCK`；minifilter 可用 `FltAcquirePushLock*`，`ExAcquirePushLock*` 对普通驱动的可用性以 WDK 文档为准） | 指针大小、共享/独占、无递归，内核内部大量使用 | `rw_semaphore` |
| `ERESOURCE`（`ExAcquireResourceSharedLite/ExclusiveLite`） | 共享/独占、**可递归**、记录 owner、可由独占降为共享（`ExConvertExclusiveToSharedLite`），文件系统常用 | `rw_semaphore`（但 Linux 不支持递归） |
| `KMUTEX`（dispatcher mutex） | 可递归，有 owner，可与其他对象一起 `KeWaitForMultipleObjects` | 无直接对应 |
| `KEVENT`/`KSEMAPHORE` | 可等待对象 | `completion`、`wait_event`、`semaphore` |
| Rundown protection（`ExAcquireRundownProtection`） | 保护对象在使用者全部退出前不被删除 | `percpu_ref`、SRCU |
| `InterlockedXxx` | 原子操作 | `atomic_*`、`cmpxchg` |

- 用户态的 SRWLock 与内核 pushlock 设计同源；CRITICAL_SECTION ≈ 带自旋的递归 mutex（futex 版 pthread mutex）。
- Windows 内核没有与 RCU 对等的通用机制（有一些内部类似的 "deferred free" 方案，但驱动 API 中没有 `rcu_read_lock`）。
- 调试：`!locks`（ERESOURCE）、`!qlocks`、Driver Verifier 的 deadlock detection（≈ lockdep）。

## 结构化异常处理 (SEH) vs 信号

Windows 中 CPU 异常（访问违例、除零、非法指令、断点）与软件异常（`RaiseException`）统一为 **SEH**，在发生异常的**线程上同步**处理：

```c
#include <windows.h>
#include <stdio.h>

static LONG Filter(DWORD code, PEXCEPTION_POINTERS ep) {
    printf("code=0x%08lx addr=%p\n", code, ep->ExceptionRecord->ExceptionAddress);
    return code == EXCEPTION_ACCESS_VIOLATION ? EXCEPTION_EXECUTE_HANDLER
                                              : EXCEPTION_CONTINUE_SEARCH;
}

static LONG CALLBACK Veh(PEXCEPTION_POINTERS ep) {
    // Runs before any frame-based handler, for every thread in the process.
    return EXCEPTION_CONTINUE_SEARCH;
}

int main(void) {
    AddVectoredExceptionHandler(1 /* first */, Veh);
    __try {
        *(volatile int *)0 = 42;           // access violation 0xC0000005
    } __except (Filter(GetExceptionCode(), GetExceptionInformation())) {
        puts("recovered");
    }
    __try {
        puts("body");
    } __finally {
        puts("always runs, even on exception or early return");
    }
}
```

分发流程（用户态异常）：

1. CPU trap → 内核 `KiDispatchException` 构造 `EXCEPTION_RECORD` + `CONTEXT`。
2. 若有调试器：**first-chance** 通知调试器。
3. 返回用户态 `ntdll!KiUserExceptionDispatcher` → `RtlDispatchException`：先调用 **VEH**（Vectored Exception Handlers），然后沿调用栈找**帧式 handler**（`__except` 过滤器）。
4. 过滤器返回 `EXCEPTION_EXECUTE_HANDLER` → **unwind**（执行中间帧的 `__finally`/C++ 析构）后跳到 handler；`EXCEPTION_CONTINUE_EXECUTION` → 用（可能被修改的）CONTEXT 恢复执行；`EXCEPTION_CONTINUE_SEARCH` → 继续往上找。
5. 都不处理 → 线程入口处的顶层 handler 调用 `UnhandledExceptionFilter`（可用 `SetUnhandledExceptionFilter` 定制）：有调试器时交给调试器做 **second-chance** 处理；否则走 WER（见 [13 章](13-services-diagnostics.md#wer-与用户态崩溃转储--core-dump)）→ 进程终止。

```mermaid
flowchart TB
    T["CPU trap 或 RaiseException"] --> K["KiDispatchException<br/>EXCEPTION_RECORD + CONTEXT"]
    K --> D1{"调试器 first-chance 处理?"}
    D1 -->|"是"| R["恢复执行"]
    D1 -->|"否"| U["ntdll KiUserExceptionDispatcher<br/>RtlDispatchException"]
    U --> V["VEH 链"]
    V --> F["帧式 __except 过滤器<br/>沿栈查找"]
    F -->|"EXECUTE_HANDLER"| W["unwind: __finally 与析构<br/>跳到 handler"]
    F -->|"CONTINUE_EXECUTION"| R
    F -->|"无人处理"| UEF["UnhandledExceptionFilter"]
    UEF --> S["调试器 second-chance<br/>或 WER"]
    S --> X["进程终止"]
```

x86 vs x64：x86 32 位 SEH 是**栈上链表**（`FS:[0]` 链，运行时开销 + 容易被溢出覆盖，所以有 SafeSEH/SEHOP）；x64/ARM64 是**表驱动**（ARM64 的 packed unwind 见 [17](17-architectures.md#arm64-abiwindows-vs-aapcs64linux)）：编译器在 PE 的 `.pdata`（`RUNTIME_FUNCTION`）与 `.xdata`（`UNWIND_INFO`）中记录每个函数的 prolog 与 handler，零运行时开销 ≈ Linux 的 `.eh_frame`/DWARF CFI。JIT 生成的代码需调用 `RtlAddFunctionTable`/`RtlInstallFunctionTableCallback` 注册（≈ `__register_frame`）。MSVC 的 C++ 异常也是 SEH，异常码 `0xE06D7363`（"msc"）。内核同样使用 SEH（`ProbeForRead` + `__try` 访问用户内存 ≈ `copy_from_user` 的 exception table fixup）。

| Linux 信号 | Windows 对应 | 区别 |
|---|---|---|
| `SIGSEGV`/`SIGBUS` | `EXCEPTION_ACCESS_VIOLATION` (0xC0000005)、`EXCEPTION_IN_PAGE_ERROR` | SEH 有作用域、可 unwind；不需要 `sigaltstack`（栈溢出有 `EXCEPTION_STACK_OVERFLOW` + guard page，`SetThreadStackGuarantee`） |
| `SIGFPE` | `EXCEPTION_INT_DIVIDE_BY_ZERO` 等 | 同上 |
| `SIGILL`/`SIGTRAP` | `EXCEPTION_ILLEGAL_INSTRUCTION`/`EXCEPTION_BREAKPOINT` | — |
| `SIGABRT` (`abort()`) | CRT `abort()` → `__fastfail` / `raise(SIGABRT)` 仿真 | `__fastfail`（`int 0x29`）直接终止，不走任何 handler |
| `SIGINT` | `SetConsoleCtrlHandler`（`CTRL_C_EVENT`） | handler 在**新线程**中执行，不打断原线程（传播规则见 [14](14-console-terminal.md)） |
| `SIGTERM` | 无真正对应：控制台 `CTRL_CLOSE_EVENT`、GUI `WM_CLOSE`/`WM_ENDSESSION`、服务 `SERVICE_CONTROL_STOP`（见 [13 章](13-services-diagnostics.md#服务与-scm-vs-systemd)） | 外部 "礼貌终止" 机制按程序类型而不同 |
| `SIGKILL` | `TerminateProcess` | 不可捕获，相同 |
| `SIGCHLD` | 等待子进程 handle | 进程 handle 可直接 wait |
| `SIGALRM`、`SIGIO` | 可等待计时器、IOCP/APC | — |
| `SIGSTOP`/`SIGCONT` | 无公开 API（`NtSuspendProcess` 未文档化；调试器挂起） | — |

CRT 提供的 `signal()` 只是对少数几种的仿真，不要依赖。

## WNF (Windows Notification Facility)

WNF 是内核里的**无注册发布/订阅**状态机制（Windows 8 起）：64 位的 "state name" 对应一小块数据（≤ 4 KB），发布者更新，订阅者收到回调；可以在发布者存在之前订阅，状态可以持久化（跨重启存在注册表中）。系统大量使用（网络状态、飞行模式、电源、Store 应用状态、各种 broker）。API（`NtCreateWnfStateName`、`NtUpdateWnfStateData`、`RtlSubscribeWnfStateChangeNotification`）**未公开文档化**，主要对理解系统和安全研究有意义。Linux 无直接对应（最接近的是 D-Bus 属性变更信号 + 持久化）。WinDbg：`!wnf`。

## 机制总览对照表

| 机制 | Linux | Windows | 观察工具 |
|---|---|---|---|
| 原子上下文规则 | preempt count / `in_atomic()` | IRQL | `!irql`、Driver Verifier |
| 中断下半部 | softirq/tasklet/threaded IRQ | DPC / threaded DPC | WPA DPC/ISR、LatencyMon |
| 线程定向回调 | 信号、`task_work` | APC | `!apc`、`!thread` |
| 内核工作队列 | kworker | System worker threads | Process Explorer → System 线程 |
| 时钟 | HZ、NO_HZ、hrtimer、timer slack | 15.6 ms tick、dynamic tick、high-res timer、coalescing | `clockres`、`powercfg /energy` |
| 读写锁 | `rw_semaphore` | pushlock、ERESOURCE | `!locks` |
| 同步错误 | 信号（SIGSEGV） | SEH | 调试器 first/second chance |
| 发布订阅状态 | D-Bus 属性（近似） | WNF | `!wnf` |

服务、日志、追踪、崩溃转储与更新的对照见 [13 章](13-services-diagnostics.md#机制总览对照表)。

## 延伸阅读

- Windows Internals 7th Part 2, Ch.8 System mechanisms（trap dispatching、IRQL、DPC、APC、timers、system worker threads、synchronization、WNF、exception dispatching）
- Windows 10 System Programming Part 1, Ch.7–9（用户态同步、线程池）、Ch.10 Advanced threading（Wait Chain Traversal）、Ch.11 File and Device I/O（APC、alertable I/O）
- 本书相关章节：[架构](01-architecture.md)、[同步与 IPC](05-sync-ipc.md)、[I/O](07-io.md)、[服务、日志与诊断](13-services-diagnostics.md)、[工具与调试](20-tools-debugging.md)
