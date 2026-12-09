# 10 系统机制

本章把内核的 "底层管道"（中断/IRQL/DPC/APC、计时器、工作线程、内核锁、异常分发）以及用户可见的系统基础设施（服务、计划任务、事件日志/ETW、崩溃转储、启动/关机、更新）放到一起，逐一对应 Linux。系统调用路径见 [架构](01-architecture.md)，WMI 见 [COM/RPC/WMI](11-com-rpc-wmi.md)，调试器用法见 [工具与调试](13-tools-debugging.md)。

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

- **IRQL ≥ DISPATCH_LEVEL 时访问 paged-out 内存 = 蓝屏**（`IRQL_NOT_LESS_OR_EQUAL` 0x0A / `DRIVER_IRQL_NOT_LESS_OR_EQUAL` 0xD1）。因为缺页处理需要等待 I/O，而这个级别不能等待。Linux 的对应规则是 "原子上下文不能睡眠"（`might_sleep()` 报 "BUG: scheduling while atomic"），但 Linux 内核内存本身不换页，所以没有 "分页池" 这个陷阱。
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
- **User APC**：`QueueUserAPC`；只有当目标线程进入 **alertable wait**（`SleepEx(..., TRUE)`、`WaitForSingleObjectEx(..., TRUE)`、`MsgWaitForMultipleObjectsEx(MWMO_ALERTABLE)`、`GetQueuedCompletionStatusEx(..., TRUE)`）时才执行。`ReadFileEx`/`WriteFileEx` 的完成例程就是 user APC（见 [I/O](06-io.md)）。
- **Special user APC**（Windows 11 / Server 2022 起，`QueueUserAPC2` + `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC`）：不需要 alertable，强制打断线程执行 —— 最接近 Linux 的异步信号，所以同样有信号安全问题。
- 线程终止也是靠向线程排一个内核 APC 实现的（≈ Linux 的 `SIGKILL` 在返回用户态时处理）。

对比：user APC ≈ "只能在 `sigsuspend`/`ppoll` 时投递的信号"；kernel APC ≈ `task_work_add()`。

## Kernel dispatcher 与等待

- 所有可等待对象（event、mutex(mutant)、semaphore、timer、process、thread、queue、gate……）头部是 `DISPATCHER_HEADER`，含 `SignalState` 和等待链表。用户态 `WaitForMultipleObjects` 最终进入 `KeWaitForMultipleObjects`。
- 每个等待线程用 `KWAIT_BLOCK` 挂到对象上（一个线程最多等 64 个对象 = `MAXIMUM_WAIT_OBJECTS`；线程自带 4 个内建 wait block）。对象被 signal 时内核遍历 wait block 唤醒线程，并按对象类型做 "副作用"（auto-reset event 复位、semaphore 计数减一、mutant 记录 owner）。
- 早期有全局 dispatcher lock，Windows 7 起改为每对象锁 + 线程锁，扩展性大幅提升。
- 与 Linux 的映射：`DISPATCHER_HEADER` 等待链表 ≈ `wait_queue_head_t`，`KWAIT_BLOCK` ≈ `wait_queue_entry`。但 Linux 没有一个统一的 "可等待对象" 抽象——用户态多路等待靠 fd + `epoll`/`poll`（eventfd、timerfd、pidfd、signalfd 都是把东西变成 fd）。Windows 是反过来：一切都是可等待对象，handle 直接可等。
- `WaitOnAddress`（≈ futex）不走 dispatcher 对象，而是基于 keyed event/alert by thread ID 的机制（见 [同步与 IPC](04-sync-ipc.md)）。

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

用户态对应物是线程池（`TP_WORK`，见 [同步与 IPC](04-sync-ipc.md) / [进程与线程](03-process-thread.md)）。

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
5. 都不处理 → 线程入口处的顶层 handler 调用 `UnhandledExceptionFilter`（可用 `SetUnhandledExceptionFilter` 定制）：有调试器时交给调试器做 **second-chance** 处理；否则走 WER（见后文）→ 进程终止。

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

x86 vs x64：x86 32 位 SEH 是**栈上链表**（`FS:[0]` 链，运行时开销 + 容易被溢出覆盖，所以有 SafeSEH/SEHOP）；x64/ARM64 是**表驱动**：编译器在 PE 的 `.pdata`（`RUNTIME_FUNCTION`）与 `.xdata`（`UNWIND_INFO`）中记录每个函数的 prolog 与 handler，零运行时开销 ≈ Linux 的 `.eh_frame`/DWARF CFI。JIT 生成的代码需调用 `RtlAddFunctionTable`/`RtlInstallFunctionTableCallback` 注册（≈ `__register_frame`）。MSVC 的 C++ 异常也是 SEH，异常码 `0xE06D7363`（"msc"）。内核同样使用 SEH（`ProbeForRead` + `__try` 访问用户内存 ≈ `copy_from_user` 的 exception table fixup）。

| Linux 信号 | Windows 对应 | 区别 |
|---|---|---|
| `SIGSEGV`/`SIGBUS` | `EXCEPTION_ACCESS_VIOLATION` (0xC0000005)、`EXCEPTION_IN_PAGE_ERROR` | SEH 有作用域、可 unwind；不需要 `sigaltstack`（栈溢出有 `EXCEPTION_STACK_OVERFLOW` + guard page，`SetThreadStackGuarantee`） |
| `SIGFPE` | `EXCEPTION_INT_DIVIDE_BY_ZERO` 等 | 同上 |
| `SIGILL`/`SIGTRAP` | `EXCEPTION_ILLEGAL_INSTRUCTION`/`EXCEPTION_BREAKPOINT` | — |
| `SIGABRT` (`abort()`) | CRT `abort()` → `__fastfail` / `raise(SIGABRT)` 仿真 | `__fastfail`（`int 0x29`）直接终止，不走任何 handler |
| `SIGINT` | `SetConsoleCtrlHandler`（`CTRL_C_EVENT`） | handler 在**新线程**中执行，不打断原线程（传播规则见 [14](14-console-terminal.md)） |
| `SIGTERM` | 无真正对应：控制台 `CTRL_CLOSE_EVENT`、GUI `WM_CLOSE`/`WM_ENDSESSION`、服务 `SERVICE_CONTROL_STOP` | 外部 "礼貌终止" 机制按程序类型而不同 |
| `SIGKILL` | `TerminateProcess` | 不可捕获，相同 |
| `SIGCHLD` | 等待子进程 handle | 进程 handle 可直接 wait |
| `SIGALRM`、`SIGIO` | 可等待计时器、IOCP/APC | — |
| `SIGSTOP`/`SIGCONT` | 无公开 API（`NtSuspendProcess` 未文档化；调试器挂起） | — |

CRT 提供的 `signal()` 只是对少数几种的仿真，不要依赖。

## WNF (Windows Notification Facility)

WNF 是内核里的**无注册发布/订阅**状态机制（Windows 8 起）：64 位的 "state name" 对应一小块数据（≤ 4 KB），发布者更新，订阅者收到回调；可以在发布者存在之前订阅，状态可以持久化（跨重启存在注册表中）。系统大量使用（网络状态、飞行模式、电源、Store 应用状态、各种 broker）。API（`NtCreateWnfStateName`、`NtUpdateWnfStateData`、`RtlSubscribeWnfStateChangeNotification`）**未公开文档化**，主要对理解系统和安全研究有意义。Linux 无直接对应（最接近的是 D-Bus 属性变更信号 + 持久化）。WinDbg：`!wnf`。

## 服务与 SCM vs systemd

Service Control Manager（`services.exe`）由 wininit 启动，读取 `HKLM\SYSTEM\CurrentControlSet\Services\<name>` 中的配置（驱动也在这里；boot/system-start 驱动由 winload 和 I/O 管理器加载，SCM 负责 auto-start 与按需启动的驱动）。

| 值 | 含义 |
|---|---|
| `Type` | 1 kernel driver、2 file system driver、0x10 own process、0x20 share process（svchost）、0x50/0x60 user service |
| `Start` | 0 Boot、1 System（这两种仅驱动）、2 Automatic、3 Manual/Demand、4 Disabled；`DelayedAutostart=1` 延迟自动 |
| `ImagePath` | 可执行文件或驱动路径（svchost 服务为 `svchost.exe -k <group>`，实际 DLL 在 `Parameters\ServiceDll`） |
| `ObjectName` | 运行账户 |
| `DependOnService`/`DependOnGroup` | 依赖 |
| `FailureActions` | 失败后重启/运行程序/重启电脑 |
| `ServiceSidType`、`RequiredPrivileges` | 服务 SID 与最小特权集合 |
| `ErrorControl` | 启动失败时的严重程度（忽略 / 记录 / 回退配置或失败） |

### 与 systemd 的对照

| systemd | Windows SCM |
|---|---|
| unit 文件 `/etc/systemd/system/x.service` | 注册表键 `Services\x`（`sc create` / `New-Service` 写入） |
| `Type=simple/notify` | 服务程序必须调用 SCM API 报告状态（`SetServiceStatus`），普通 exe 不能直接作服务 |
| `WantedBy=multi-user.target` | `Start=2`（Automatic） |
| `After=`/`Requires=` | `DependOnService`（只有 "需要"，没有独立的排序语义） |
| socket/path/dbus activation | Trigger-start（设备接入、IP 地址可用、域加入、防火墙端口、ETW 事件、组策略），`sc triggerinfo` |
| `Restart=on-failure` | `sc failure x reset= 86400 actions= restart/5000/restart/5000/restart/5000` |
| `User=`、`DynamicUser=` | `ObjectName`：LocalSystem、`NT AUTHORITY\LocalService`、`NetworkService`、virtual account `NT SERVICE\x`、gMSA |
| `ProtectSystem=`、`CapabilityBoundingSet=` 等沙箱 | 服务 SID + restricted SID 类型、`RequiredPrivileges`、受保护服务（PPL） |
| cgroup 跟踪进程 | 无；服务退出只看主进程；可自己用 Job object |
| journald 捕获 stdout | **无 stdout**；服务运行在 session 0、没有控制台，日志须写 Event Log/ETW/文件 |
| `systemctl --user` | per-user service（模板服务 + `_<LUID>` 后缀实例） |
| `systemctl` | `sc.exe`、`Get-Service`/`Start-Service`/`Set-Service`、`services.msc` |

**svchost 分组**：许多系统服务是 DLL，被打包进共享的 `svchost.exe -k <group>` 进程以节省内存。Windows 10 1703 起，内存 ≥ 3.5 GB（`SvcHostSplitThresholdInKB`）的机器上默认每个服务一个 svchost 进程（命令行有 `-s <Service>`），便于隔离与诊断。`tasklist /svc` 可以查看 PID ↔ 服务映射。

**Session 0 隔离**（Vista 起）：服务运行在 session 0，交互用户在 session 1+，服务不能直接显示 UI（服务里的隐藏窗口与通知见 [GUI 子系统](15-gui-win32k.md)）。

最小服务骨架：

```c
static SERVICE_STATUS_HANDLE g_h;
static SERVICE_STATUS g_st = { SERVICE_WIN32_OWN_PROCESS };
static HANDLE g_stop;

static DWORD WINAPI Ctrl(DWORD ctl, DWORD type, LPVOID data, LPVOID ctx) {
    if (ctl == SERVICE_CONTROL_STOP || ctl == SERVICE_CONTROL_SHUTDOWN) {
        g_st.dwCurrentState = SERVICE_STOP_PENDING;
        SetServiceStatus(g_h, &g_st);
        SetEvent(g_stop);
        return NO_ERROR;
    }
    return ctl == SERVICE_CONTROL_INTERROGATE ? NO_ERROR : ERROR_CALL_NOT_IMPLEMENTED;
}

static void WINAPI SvcMain(DWORD argc, LPWSTR *argv) {
    g_stop = CreateEventW(NULL, TRUE, FALSE, NULL);  // before any control can arrive
    g_h = RegisterServiceCtrlHandlerExW(L"MySvc", Ctrl, NULL);
    g_st.dwControlsAccepted = SERVICE_ACCEPT_STOP | SERVICE_ACCEPT_SHUTDOWN;
    g_st.dwCurrentState = SERVICE_RUNNING;
    SetServiceStatus(g_h, &g_st);
    WaitForSingleObject(g_stop, INFINITE);       // do real work on other threads
    g_st.dwCurrentState = SERVICE_STOPPED;
    SetServiceStatus(g_h, &g_st);
}

int wmain(void) {
    SERVICE_TABLE_ENTRYW t[] = { { L"MySvc", SvcMain }, { NULL, NULL } };
    return StartServiceCtrlDispatcherW(t) ? 0 : (int)GetLastError();
}
```

```bat
:: Note the mandatory space after "=" in sc.exe syntax.
sc create MySvc binPath= "C:\svc\mysvc.exe" start= auto obj= "NT SERVICE\MySvc"
sc failure MySvc reset= 86400 actions= restart/5000
sc start MySvc & sc query MySvc & sc qc MySvc
```

SCM 有超时：服务进程须在约 30 s 内调用 `StartServiceCtrlDispatcher` 连上 SCM（`ServicesPipeTimeout` 可调），初始化较慢时要以 `SERVICE_START_PENDING` + `dwCheckPoint`/`dwWaitHint` 汇报进度，否则会被判为启动失败；关机时服务只有有限时间（`SERVICE_CONTROL_PRESHUTDOWN` 可要更多）。

## 任务计划程序 vs cron / systemd timers

- `Schedule` 服务（svchost 内）执行任务，任务定义是 XML，存放在 `C:\Windows\System32\Tasks\` 及注册表 `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache`。
- 触发器比 cron 丰富：时间/重复、开机、登录、空闲、事件日志中出现某事件、会话连接/锁屏、注册/修改任务时 ≈ cron + systemd timer + path unit + 部分 udev 规则。条件：仅交流电、网络可用、空闲时。设置：错过则尽快运行（≈ `Persistent=true`/anacron）、超时终止、并发策略。
- 运行身份：任意用户（存储密码或 S4U）、SYSTEM、"仅在用户登录时运行"（在用户会话中显示 UI）。可选 "以最高权限运行" = 使用 elevated token，常被用来无 UAC 提示地启动管理员程序。
- 工具：`schtasks /query /fo list /v`、`schtasks /create /tn X /tr "cmd" /sc daily /st 03:00 /ru SYSTEM`；PowerShell `Get-ScheduledTask`、`Register-ScheduledTask`、`New-ScheduledTaskTrigger`；`taskschd.msc`。Windows 自身大量维护工作（磁盘优化、更新、遥测）都是计划任务，位于 `\Microsoft\Windows\` 文件夹下。

## 事件日志与 ETW

### Event Log ≈ journald/syslog

- `EventLog` 服务管理日志，文件为 `%SystemRoot%\System32\winevt\Logs\*.evtx`（二进制 XML）。
- 经典日志：Application、System、Security（只有 LSASS 写，见 [安全](09-security.md)）、Setup；以及 Vista 起的 "Applications and Services Logs"，按 provider 分 channel：**Admin**、**Operational**（默认开启）、**Analytic**、**Debug**（默认关闭，高频）。
- 事件是结构化的（provider、event ID、level、keywords、task/opcode、模板化字段），消息文本由 manifest 中的资源在**查看时**渲染 ≈ journald 的结构化字段，但比 syslog 文本强得多。
- 写入：旧 API `RegisterEventSource`/`ReportEvent`；新方式是基于 manifest 的 ETW provider 并把事件导向 Admin/Operational channel —— **Event Log 本身就是 ETW 的一个消费者**。
- 查询：`Get-WinEvent -LogName System -MaxEvents 50`、`Get-WinEvent -FilterHashtable @{LogName='System'; Id=7036; StartTime=(Get-Date).AddHours(-1)}`、`wevtutil qe System /q:"*[System[(Level=2)]]" /c:10 /f:text`、`wevtutil el`（列日志）、`eventvwr.msc`。转发：Windows Event Forwarding（WEF/WEC）≈ rsyslog 远程转发。

### ETW ≈ perf + ftrace + tracepoints（不含 eBPF 的可编程性）

ETW（Event Tracing for Windows）是贯穿内核与用户态的统一高性能追踪框架：

- **Provider**：产生事件的组件，用 GUID 标识。类型：manifest-based（`.man` + `mc.exe` 生成头文件）、**TraceLogging**（自描述，无需 manifest，推荐）、WPP（驱动的 printf 式追踪）、经典 MOF。内核本身是 "NT Kernel Logger"/SystemTraceProvider（进程、线程、映像加载、上下文切换、DPC/ISR、磁盘 I/O、文件 I/O、页错误、网络、syscall、采样 profile + 栈回溯）。
- **Controller**：创建 session、启用 provider（`StartTrace`、`EnableTraceEx2`，按 level/keyword 过滤）。
- **Session**：内核中 per-CPU 缓冲区（≈ ftrace ring buffer / perf mmap buffer），写入 `.etl` 文件或实时分发。默认最多 64 个并发 session（新版本可通过注册表调高，以官方文档为准）。AutoLogger（注册表配置）在开机早期就启动 session。
- **Consumer**：`OpenTrace` + `ProcessTrace` 读取文件或实时 session；TDH API（`TdhGetEventInformation`）解析事件。

```mermaid
flowchart LR
    C["Controller<br/>logman, wpr, StartTrace, EnableTraceEx2"] -.->|"创建 session, 启用 provider"| S
    P1["Kernel provider<br/>SystemTraceProvider"] --> S
    P2["User provider<br/>manifest, TraceLogging"] --> S
    S["Session<br/>per-CPU buffers in kernel"] --> F["etl file"]
    S --> RT["Real-time consumer<br/>ProcessTrace, Event Log, Sysmon"]
    F --> A["Offline consumer<br/>WPA, PerfView, tracerpt"]
```

```c
#include <windows.h>
#include <TraceLoggingProvider.h>

// Provider name and GUID (any fixed GUID; by convention derived from the name).
TRACELOGGING_DEFINE_PROVIDER(g_prov, "Demo.MyApp",
    (0x3970f9cf, 0x2c0c, 0x4f11, 0xb1, 0xcc, 0xe3, 0xa1, 0xe9, 0x95, 0x88, 0x33));

int main(void) {
    TraceLoggingRegister(g_prov);
    TraceLoggingWrite(g_prov, "RequestDone",
        TraceLoggingLevel(WINEVENT_LEVEL_INFO),
        TraceLoggingUInt32(200, "Status"),
        TraceLoggingWideString(L"/index", "Path"));
    TraceLoggingUnregister(g_prov);
}
```

采集与分析：

```bat
:: List providers / sessions
logman query providers | findstr /i kernel
logman query -ets

:: Record a user provider to a file, then convert to text/XML
:: TraceLogging providers are not registered, so pass the GUID, not the name
logman start mytrace -p {3970F9CF-2C0C-4F11-B1CC-E3A1E9958833} -o my.etl -ets
logman stop mytrace -ets
tracerpt my.etl -o my.xml -of XML

:: Whole-system profiling (like "perf record -a -g") with Windows Performance Recorder
wpr -start CPU -start DiskIO -filemode
wpr -stop out.etl
:: Analyze out.etl in WPA (Windows Performance Analyzer)

:: Older xperf syntax
xperf -on PROC_THREAD+LOADER+PROFILE -stackwalk Profile
xperf -d out.etl
```

其他工具：**PerfView**（.NET 与 CPU/内存分析的利器）、`pktmon`（网络，基于 ETW）、Sysmon（安全事件）、`krabsetw`/`TraceEvent` 库（编程消费）、Process Monitor（基于文件系统 minifilter + ETW，≈ strace 的观察效果但不是 syscall 级）。

| Linux | Windows |
|---|---|
| tracepoints / `TRACE_EVENT` | ETW provider 事件（内核与用户态都有大量预置） |
| `perf record -a -g` | `wpr -start CPU` / `xperf -on ... -stackwalk` |
| `perf report` / flamegraph | WPA、PerfView |
| ftrace function tracer | 无等价物（不能动态挂任意内核函数） |
| kprobes/uprobes、eBPF | 基本无；**DTrace for Windows**（Windows 10 1903 引入、当前版本要求 2004+（以官方文档为准），需单独安装，`dtrace.exe`，需启用 `bcdedit /set dtrace on`）提供 syscall/fbt/ETW provider；eBPF for Windows 项目目前主要面向网络钩子 |
| `strace` | 无官方；Process Monitor、API Monitor、ETW syscall 事件、`NtTrace` 等第三方 |
| `trace-cmd`/`perf` 文件 | `.etl` 文件 |
| journald | Event Log（ETW 消费者） |
| `auditd` | Security 日志 + Sysmon |

ETW 最大的优势是**默认就在**：所有系统组件都有 provider，生产环境无需重编译即可开启；最大的劣势是**不可编程**：只能开关 provider/keyword，不能像 eBPF 那样在内核里聚合或自定义过滤逻辑（Windows 8.1/10 起可通过 `EVENT_FILTER_DESCRIPTOR` 按 PID/exe/event ID 等过滤）。

## WER 与用户态崩溃转储 ≈ core dump

- 未处理异常 → `UnhandledExceptionFilter` → 通过 ALPC 通知 WER 服务（`WerSvc`）→ 启动 `WerFault.exe` 收集信息、可选生成 dump 并上报微软（企业可用 Corporate WER 拦截）。
- **LocalDumps**（≈ `core_pattern` + `ulimit -c`）：

```bat
reg add "HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" /v DumpFolder /t REG_EXPAND_SZ /d C:\dumps /f
reg add "HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" /v DumpType /t REG_DWORD /d 2 /f
reg add "HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" /v DumpCount /t REG_DWORD /d 10 /f
:: DumpType: 0 = custom, 1 = minidump, 2 = full dump. Per-app: create subkey "LocalDumps\myapp.exe".
:: Default folder: %LOCALAPPDATA%\CrashDumps
```

- 编程方式：`MiniDumpWriteDump`（dbghelp）≈ `gcore`；dump 类型从几十 KB 的 minidump（线程栈 + 模块列表）到含全部内存的 full dump（`MiniDumpWithFullMemory`）。
- Sysinternals **ProcDump**：`procdump -ma -e -x C:\dumps app.exe`（启动并在异常时 dump），`procdump -ma <pid>`（立即 dump），`procdump -c 80 -s 5 <pid>`（CPU 高时 dump），`procdump -i`（注册为 AeDebug 的 JIT 调试器）。
- **AeDebug**（`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AeDebug`）：未处理异常时自动挂接的 "just-in-time" 调试器。
- 任务管理器 → 右键进程 → "创建转储文件" 也可生成 full dump。分析见 [工具与调试](13-tools-debugging.md)（WinDbg `!analyze -v`）。

区别：Linux core dump 由内核在信号默认动作中写出（ELF core），Windows 用户态 dump 由**用户态组件**（WER/dbghelp）从外部读取目标进程内存生成，格式是 minidump（`.dmp`）。

## Bugcheck（蓝屏）vs kernel panic

- 内核或驱动检测到不可恢复状态时调用 `KeBugCheckEx(code, p1, p2, p3, p4)` → 冻结其他 CPU → 显示蓝屏（Windows 11 部分版本改为黑屏）→ 写 dump → 重启。
- **Linux 有 oops（杀掉当前任务、内核继续运行，除非 `panic_on_oops`）**；Windows 没有 oops 这种 "带伤继续" 的模式：内核态未处理异常 = 直接 bugcheck。
- 常见 stop code：`0x0A IRQL_NOT_LESS_OR_EQUAL`、`0xD1 DRIVER_IRQL_NOT_LESS_OR_EQUAL`、`0x50 PAGE_FAULT_IN_NONPAGED_AREA`、`0x3B SYSTEM_SERVICE_EXCEPTION`、`0x7E SYSTEM_THREAD_EXCEPTION_NOT_HANDLED`、`0x133 DPC_WATCHDOG_VIOLATION`、`0x139 KERNEL_SECURITY_CHECK_FAILURE`、`0x109 CRITICAL_STRUCTURE_CORRUPTION`（PatchGuard 检测到内核被篡改）、`0xEF CRITICAL_PROCESS_DIED`（如 csrss/smss 退出）。
- 内存转储配置：`HKLM\SYSTEM\CurrentControlSet\Control\CrashControl`（`CrashDumpEnabled`：1 complete、2 kernel、3 small、7 automatic（默认）；另有 Active memory dump）。输出 `%SystemRoot%\MEMORY.DMP` 与 `%SystemRoot%\Minidump\*.dmp`。

| | Linux kdump | Windows crash dump |
|---|---|---|
| 写 dump 的代码 | 预留内存中的第二个内核（kexec crash kernel）+ 用户态 makedumpfile | 崩溃的内核自身，经由 `crashdmp.sys` + 专用 "dump mode" 存储驱动栈（启动时就预先准备好、与正常 I/O 路径隔离） |
| 写到哪 | 任意（本地、NFS、ssh） | 页面文件（或 dedicated dump file），下次启动时 smss/WerKernel 提取为 `MEMORY.DMP` |
| 过滤 | makedumpfile `-d` 级别 | 类型（small/kernel/complete/active） |
| 分析 | `crash` + vmlinux debuginfo | WinDbg + 微软公共符号服务器（无需自备 debuginfo） |
| 不崩溃的在线 dump | `/proc/kcore`、`crash` live | Live kernel dump（任务管理器 "创建实时内核内存转储文件"、`LiveKd`、WinDbg 本地内核调试） |
| 强制崩溃 | `echo c > /proc/sysrq-trigger` | `CrashOnCtrlScroll` 注册表 + 右 Ctrl+ScrollLock×2、`NotMyFault`、`.crash`（调试器） |

**Kernel Patch Protection（PatchGuard）**：x64 内核定期校验关键结构（SSDT、IDT、GDT、内核代码、关键 MSR），被修改即 bugcheck 0x109。这就是为什么 Windows 上不能像 Linux 早期 rootkit/安全软件那样 hook syscall 表，安全产品只能用官方回调（`PsSetCreateProcessNotifyRoutineEx`、`ObRegisterCallbacks`、`CmRegisterCallbackEx`、minifilter、WFP）。启用 HVCI 后部分保护改由 hypervisor 强制（HyperGuard），见 [虚拟化与容器](12-virtualization-containers.md)。

## 启动与关机（简述）

```mermaid
flowchart TB
    FW["UEFI firmware<br/>Secure Boot"] --> BM["bootmgfw.efi<br/>reads BCD"]
    BM --> WL["winload.efi<br/>ntoskrnl, hal, SYSTEM hive, boot-start drivers"]
    WL --> KI["ntoskrnl Phase 0 / Phase 1<br/>system-start drivers"]
    KI --> SM["smss.exe"]
    SM --> S0["Session 0: csrss.exe + wininit.exe"]
    SM --> S1["Session 1: csrss.exe + winlogon.exe"]
    S0 --> SV["services.exe, lsass.exe"]
    S1 --> LU["LogonUI, userinit.exe, explorer.exe"]
```

| 阶段 | Windows | Linux |
|---|---|---|
| 固件 | UEFI（Secure Boot 校验 bootmgr 签名） | UEFI + shim/GRUB |
| 引导管理器 | `bootmgfw.efi` 读取 **BCD**（`bcdedit`），选择启动项 | GRUB + `grub.cfg` |
| OS loader | `winload.efi`：加载 `ntoskrnl.exe`、`hal.dll`、SYSTEM 注册表 hive、**boot-start 驱动**（`Start=0`，如存储、文件系统、ELAM）；Measured Boot 写 TPM | 内核 + initramfs（存放早期驱动） |
| 内核初始化 | `KiSystemStartup` → Phase 0（单 CPU，内存管理、对象管理器等）→ Phase 1（其他 CPU、I/O 管理器加载 system-start 驱动 `Start=1`） | `start_kernel` → `rest_init` |
| 第一个用户态进程 | **`smss.exe`**（Session Manager，≈ initramfs 中的 init 早期阶段）：pagefile、环境变量、`BootExecute`（如 autochk ≈ fsck）、`PendingFileRenameOperations`、为 session 0 启动 `csrss.exe` + `wininit.exe`，为 session 1 启动 `csrss.exe` + `winlogon.exe` | `/sbin/init`（systemd） |
| 服务 | `wininit` → `services.exe`（auto-start 服务与驱动）、`lsass.exe` | systemd units |
| 登录 | `winlogon` → LogonUI → `userinit.exe` → `explorer.exe` | display manager → session |

- **关机**：`ExitWindowsEx`/`InitiateShutdown` → csrss 向每个 GUI 进程发 `WM_QUERYENDSESSION`/`WM_ENDSESSION`、向控制台进程发 `CTRL_SHUTDOWN_EVENT`（超时后强杀）→ winlogon → SCM 发 `SERVICE_CONTROL_PRESHUTDOWN`/`SHUTDOWN` → 内核 `NtShutdownSystem`（刷缓存、通知驱动 `IRP_MJ_SHUTDOWN`、关电源）。
- **Fast Startup**（混合关机）：关机时注销用户但让 session 0 内核 **休眠**到 `hiberfil.sys`，下次 "开机" 实际是恢复 —— 所以 "关机再开机" 不等于 "重启"，驱动问题排查时要用重启。
- **安全模式 / WinRE**（Last Known Good 自 Windows 8 起默认不再提供）：`bcdedit /set {current} safeboot minimal`；WinRE 位于恢复分区 ≈ rescue initramfs。
- 启动诊断：`bcdedit /set bootlog yes`（`ntbtlog.txt`）、WPR 的 boot trace（`wpr -start GeneralProfile -onoffscenario boot`）、Event Log `Microsoft-Windows-Diagnostics-Performance/Operational`（≈ `systemd-analyze`）。

## Windows Update 与组件服务（简述）

应用级安装（MSI/MSIX/winget）见 [目录布局、部署与 WOW64](17-layout-deployment-wow64.md)。

- **CBS**（Component Based Servicing）+ `TrustedInstaller.exe`（Windows Modules Installer 服务）负责安装/卸载系统组件与更新 ≈ dpkg/rpm 的事务层。
- **WinSxS**（`C:\Windows\WinSxS`）：组件存储，保存所有系统组件的各版本；`System32` 中的文件大多是到 WinSxS 的**硬链接**，所以 Explorer 显示的 WinSxS 大小严重高估。清理：`DISM /Online /Cleanup-Image /StartComponentCleanup`；分析：`DISM /Online /Cleanup-Image /AnalyzeComponentStore`。
- 修复：`sfc /scannow`（按组件存储校验系统文件 ≈ `rpm -Va`/`debsums` + 修复）、`DISM /Online /Cleanup-Image /RestoreHealth`（从 Windows Update 修复组件存储本身）。
- **为什么 Windows 更新总要重启**：Windows 上正被作为 image 映射的 exe/DLL 不能被删除或覆盖写（文件系统发现存在 image section 会拒绝；不过通常允许重命名），而 Linux 可以 unlink 旧文件、放入新文件，旧进程继续用旧 inode。Windows 只能用 `MoveFileEx(..., MOVEFILE_DELAY_UNTIL_REBOOT)`（写入 `PendingFileRenameOperations`，由 smss 在下次启动早期执行）或在 "更新中，请勿关机" 阶段由 CBS 完成 pending 操作。（POSIX 删除语义 `FILE_DISPOSITION_POSIX_SEMANTICS` 在 Windows 10 1709+ 的 NTFS 上部分缓解了这个问题，见 [文件系统与缓存](07-filesystem-cache.md)。）
- Hotpatch（Windows Server 2022 Azure Edition、Windows 11 企业版部分场景）可在不重启的情况下打部分补丁 ≈ livepatch/kpatch。
- 日志：`%SystemRoot%\Logs\CBS\CBS.log`、`Get-WindowsUpdateLog`（把 ETW 日志转为文本）。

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
| 服务管理 | systemd | SCM | `sc`、`Get-Service`、`tasklist /svc` |
| 定时任务 | cron、systemd timer | Task Scheduler | `schtasks`、`Get-ScheduledTask` |
| 日志 | journald、syslog | Event Log | `Get-WinEvent`、`wevtutil` |
| 追踪 | perf、ftrace、eBPF | ETW（+ DTrace） | WPR/WPA、xperf、logman、PerfView |
| 用户态崩溃 | core dump | WER + minidump | ProcDump、LocalDumps |
| 内核崩溃 | oops/panic + kdump | bugcheck + crash dump | WinDbg `!analyze -v` |
| 发布订阅状态 | D-Bus 属性（近似） | WNF | `!wnf` |
| 包/组件管理 | dpkg/rpm | CBS/WinSxS | DISM、sfc |

## 延伸阅读

- Windows Internals 7th Part 2, Ch.8 System mechanisms（trap dispatching、IRQL、DPC、APC、timers、system worker threads、synchronization、WNF、exception dispatching、Kernel Patch Protection、WER）
- Windows Internals 7th Part 2, Ch.10 Management, diagnostics, and tracing（services、Task Scheduler、ETW、Event Log、WER、DTrace）
- Windows Internals 7th Part 2, Ch.12 Startup and shutdown（boot 流程、smss/wininit/winlogon、crash dump 生成、Fast Startup）
- Windows Internals 7th Part 2, Ch.9 Virtualization technologies（HyperGuard、Secure Kernel，见 [12-virtualization-containers.md](12-virtualization-containers.md)）
- Windows 10 System Programming Part 1, Ch.7–9（用户态同步、线程池）、Ch.10 Advanced threading（Wait Chain Traversal）、Ch.11 File and Device I/O（APC、alertable I/O）
- 本书相关章节：[架构](01-architecture.md)、[同步与 IPC](04-sync-ipc.md)、[I/O](06-io.md)、[安全](09-security.md)、[COM/RPC/WMI](11-com-rpc-wmi.md)、[工具与调试](13-tools-debugging.md)
