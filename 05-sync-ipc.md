# 05 同步与 IPC

Linux 的同步原语几乎都建在 futex 之上，IPC 则统一成"fd + poll"。Windows 分成两层：进程内的用户态轻量锁，和"一切皆可等待"的内核分派器对象（dispatcher objects）；IPC 则种类繁多，最终大多落到命名管道、共享内存和 ALPC 上。

## 总览：Linux 原语 ↔ Windows 原语

| Linux | Windows | 区别要点 |
|---|---|---|
| `__atomic_*` / `<stdatomic.h>` | `Interlocked*`、`<stdatomic.h>`（MSVC 17.5+ 实验）、C++ `std::atomic` | 等价 |
| `pthread_mutex_t` | `SRWLOCK`（独占）/ `CRITICAL_SECTION` | CS 可重入、SRW 不可重入 |
| `pthread_rwlock_t` | `SRWLOCK` | 不能升级/降级，读写无公平保证 |
| `pthread_cond_t` | `CONDITION_VARIABLE` | 可配 SRW 或 CS |
| `pthread_once` | `InitOnceExecuteOnce` | 还支持异步（无锁竞争）初始化 |
| `pthread_barrier_t` | `SYNCHRONIZATION_BARRIER` | Win8+ |
| `futex(FUTEX_WAIT/WAKE)` | `WaitOnAddress` / `WakeByAddressSingle/All` | **仅限进程内**，futex 可跨进程（共享内存） |
| `eventfd` | Event 对象 | 事件是布尔状态，eventfd 是计数器 |
| `sem_open` / SysV sem | Semaphore 对象 | 跨进程按名字共享 |
| 健壮互斥量（`PTHREAD_MUTEX_ROBUST`） | Mutex 对象（内核） | 持有者死亡 → `WAIT_ABANDONED` |
| `timerfd` | Waitable Timer | 可 APC 回调 |
| `poll`/`epoll` 等待一组 fd | `WaitForMultipleObjects` | 最多 64 个；I/O 扩展性靠 IOCP（[07](07-io.md)） |
| `pidfd` / `waitpid` | 进程句柄本身可等待 | |
| `pipe()` / FIFO | 匿名管道 / 命名管道 | 命名管道是全双工、可消息模式、可跨网络 |
| Unix domain socket | 命名管道、ALPC、AF_UNIX（Win10 1803+） | AF_UNIX 无 fd 传递 |
| `shm_open` + `mmap` | `CreateFileMapping` + `MapViewOfFile` | 无持久性、无 `ftruncate` |
| `SCM_RIGHTS` 传 fd | `DuplicateHandle` 到目标进程 | 需要目标进程句柄 |
| D-Bus / binder | ALPC + RPC / COM | 见 [16](16-com-rpc-wmi.md) |
| 信号 | APC / 控制台事件 | 见 [04](04-process-thread.md) |

## 进程内同步（用户态为主，不进内核除非竞争）

### Interlocked 与内存模型

`InterlockedIncrement`、`InterlockedCompareExchange(64/128/Pointer)`、`InterlockedExchangeAdd` 等是编译器内建函数（`_InterlockedXxx`），在 x64 上编译成 `lock` 前缀指令，带完整屏障。有 `Acquire`/`Release`/`NoFence` 变体（ARM64 上有意义）。`MemoryBarrier()`、`_ReadWriteBarrier()`（仅编译器屏障）。MSVC 的 `volatile` 在 x86/x64 默认有 acquire/release 语义（`/volatile:ms`），ARM64 上默认 `/volatile:iso`（ARM64EC 例外，仍默认 `ms`）——别依赖它，用 `std::atomic`。（ARM64 内存模型详见 [多架构](17-architectures.md#内存模型从-x86-tso-到-arm-弱序)）

`SLIST_HEADER` + `InterlockedPushEntrySList`/`InterlockedPopEntrySList`：内核也在用的无锁 LIFO 单链表（内置 ABA 计数），Linux 内核的 `llist` 近似。

### CRITICAL_SECTION

最老的进程内锁（≈ 可重入的 `pthread_mutex`）：

- `InitializeCriticalSectionAndSpinCount` / `EnterCriticalSection` / `TryEnterCriticalSection` / `LeaveCriticalSection` / `DeleteCriticalSection`。
- **递归**（同线程可重复进入，需配对离开）；可配自旋次数（多核上竞争时先自旋）。
- 结构较大（x64 上 40 字节），需要显式初始化/销毁；竞争时才分配内核等待对象（现代实现基于 keyed event，不会因内存不足在 `Enter` 时失败）。
- 调试：WinDbg `!locks`、`!cs`；Application Verifier 能检测未释放/重复删除。

### SRWLOCK + CONDITION_VARIABLE（首选）

`SRWLOCK` 只有一个指针大小，`SRWLOCK_INIT` 静态初始化、无需销毁；共享/独占两种模式；**不可递归**（递归获取 = 死锁）、不可升级、不记录所有者（不能用来检测"谁持有"）。非竞争路径性能接近 futex 实现的 `pthread_mutex`，体积更小（`pthread_mutex_t` 在 x86-64 glibc 上是 40 字节）。

`CONDITION_VARIABLE` 同样一个指针，`CONDITION_VARIABLE_INIT`；`SleepConditionVariableSRW`/`SleepConditionVariableCS` 原子地释放锁并睡眠；存在虚假唤醒，必须循环检查条件。

有界队列示例：

```c
#include <windows.h>

#define CAP 64
typedef struct {
    SRWLOCK lock;
    CONDITION_VARIABLE notEmpty, notFull;
    void* items[CAP];
    unsigned head, count;
} Queue;

void QueueInit(Queue* q) {
    InitializeSRWLock(&q->lock);
    InitializeConditionVariable(&q->notEmpty);
    InitializeConditionVariable(&q->notFull);
    q->head = q->count = 0;
}

void QueuePush(Queue* q, void* item) {
    AcquireSRWLockExclusive(&q->lock);
    while (q->count == CAP)   // loop: spurious wakeups are allowed
        SleepConditionVariableSRW(&q->notFull, &q->lock, INFINITE, 0);
    q->items[(q->head + q->count++) % CAP] = item;
    ReleaseSRWLockExclusive(&q->lock);
    WakeConditionVariable(&q->notEmpty);
}

void* QueuePop(Queue* q) {
    AcquireSRWLockExclusive(&q->lock);
    while (q->count == 0)
        SleepConditionVariableSRW(&q->notEmpty, &q->lock, INFINITE, 0);
    void* item = q->items[q->head];
    q->head = (q->head + 1) % CAP;
    q->count--;
    ReleaseSRWLockExclusive(&q->lock);
    WakeConditionVariable(&q->notFull);
    return item;
}
```

以共享模式持锁等待时传 `CONDITION_VARIABLE_LOCKMODE_SHARED` 作为最后一个参数。注意 SRW/CV 只在进程内有效——把它们放进共享内存给两个进程用是**未定义行为**（与 `PTHREAD_PROCESS_SHARED` 不同，Windows 没有这个选项）。

### InitOnce

```c
static INIT_ONCE g_once = INIT_ONCE_STATIC_INIT;
static BOOL CALLBACK InitFn(PINIT_ONCE o, PVOID param, PVOID* ctx) {
    *ctx = CreateExpensiveThing();      // returned via lpContext
    return *ctx != NULL;                // FALSE -> next caller retries
}
void* GetThing(void) {
    void* ctx = NULL;
    InitOnceExecuteOnce(&g_once, InitFn, NULL, &ctx);
    return ctx;
}
```

另有 `InitOnceBeginInitialize(INIT_ONCE_ASYNC)` + `InitOnceComplete` 的异步模式：多个线程可并行初始化，第一个完成的胜出（类似 CAS 发布）。C++ 的函数内 `static` 在 MSVC 上也是线程安全的（"magic statics"）。

### WaitOnAddress ≈ futex

Win8 起提供（链接 `Synchronization.lib`）：

```c
volatile LONG g_state = 0;

// waiter
LONG undesired = 0;
while (g_state == undesired)
    WaitOnAddress(&g_state, &undesired, sizeof(g_state), INFINITE);  // sleeps only if *addr == *compare

// waker
InterlockedExchange(&g_state, 1);
WakeByAddressSingle((PVOID)&g_state);   // or WakeByAddressAll
```

与 futex 的差别：

- 只在**同一进程**内有效（等待表由 ntdll 在用户态按虚拟地址哈希维护，睡眠/唤醒借助 `NtWaitForAlertByThreadId` 一类的内核原语；不像 futex 可以按共享页的物理身份匹配）。跨进程只能用内核对象。
- 比较宽度可以是 1/2/4/8 字节；经典 futex 只有 32 位（Linux 6.7 起新的 `futex_wait`/`futex_wake` 系统调用在接口上引入了大小标志，实际支持的宽度以内核文档为准）。
- 可能虚假返回，调用者要重新检查。没有 `FUTEX_REQUEUE`、PI futex 等高级操作。
- 用它可以自己实现任意紧凑的锁；`SRWLOCK`/`CONDITION_VARIABLE` 内部的等待机制与之同源（keyed event / alert-by-thread-id，具体实现随版本变化，不作保证）。

### Synchronization Barrier

`InitializeSynchronizationBarrier(&b, nThreads, spinCount)`、`EnterSynchronizationBarrier(&b, flags)`（最后一个到达的线程返回 `TRUE`，可据此做一次性工作）、`DeleteSynchronizationBarrier`。≈ `pthread_barrier_wait` 返回 `PTHREAD_BARRIER_SERIAL_THREAD`。

## 内核分派器对象："一切皆可等待"

Linux 的统一抽象是 fd：不论 socket、pipe、eventfd、timerfd、signalfd、pidfd，都能放进 `epoll`。Windows 的统一抽象是**分派器对象**：内核对象头里嵌了一个 `DISPATCHER_HEADER`，对象处于 **signaled** 或 **non-signaled** 状态，任何线程可用 `WaitForSingleObject(Ex)` / `WaitForMultipleObjects(Ex)` 等待它变为 signaled。

| 对象 | 何时 signaled | 等待成功的副作用 |
|---|---|---|
| Process | 进程终止 | 无（永久 signaled） |
| Thread | 线程终止 | 无 |
| Job | 仅当其进程因作业 CPU 时间限制被终止时（不是"所有进程退出"；要感知后者用 IOCP 通知） | 无 |
| Event（manual-reset / notification） | `SetEvent` | 无，保持 signaled 直到 `ResetEvent`，**唤醒所有**等待者 |
| Event（auto-reset / synchronization） | `SetEvent` | 自动复位，**只唤醒一个**等待者 |
| Mutex（Mutant） | 无主时 | 等待者获得所有权（可递归），计数 +1 |
| Semaphore | 计数 > 0 | 计数 -1 |
| Waitable timer（manual / sync） | 到期 | sync 型自动复位 |
| File / 设备 | I/O 完成（不推荐依赖，用 overlapped 里的 event） | 无 |
| 控制台输入、目录变更通知（`FindFirstChangeNotification`） | 有输入 / 有变更 | 视对象 |

**等待返回值**：`WAIT_OBJECT_0 + i`、`WAIT_ABANDONED_0 + i`（mutex 的持有者线程已死）、`WAIT_TIMEOUT`、`WAIT_IO_COMPLETION`（可告警等待期间执行了 APC）、`WAIT_FAILED`。超时单位为毫秒；`Nt*` 层是 100ns 单位、负值表示相对时间。

### Event vs eventfd

- auto-reset event ≈ 非 semaphore 模式的 `eventfd` 被一个读者 `read` 走；manual-reset event 则像"一个一直可读、直到有人清零的 fd"——Linux 上没有完全对应，常用 eventfd + 不读取来模拟。
- `SetEvent` 在 event 已 signaled 时不会累积——不是计数器，要计数用 semaphore。
- `PulseEvent` 是已知不可靠的 API（等待中的线程可能因内核 APC 暂时离开等待队列而错过脉冲），不要用。

### Mutex：所有权与"abandoned"

内核 Mutex 有所有者线程、可递归、只能由所有者 `ReleaseMutex`。持有者线程退出未释放 → 下一个等待者得到 `WAIT_ABANDONED`，并**获得**所有权（≈ robust mutex 的 `EOWNERDEAD`，但 Windows 没有 `pthread_mutex_consistent` 的"标记恢复"步骤，你需自行判断共享数据是否一致）。每次获取/释放都是系统调用，比 SRW 慢一到两个数量级——只在跨进程或需要和其他对象一起等待时用它。经典用途：命名 mutex 实现"单实例程序"。

### Semaphore

`CreateSemaphoreW(NULL, initial, max, name)`、`ReleaseSemaphore(h, n, &prev)`。无所有者，任何线程可释放。≈ POSIX 命名信号量。

### Waitable Timer vs timerfd

```c
HANDLE t = CreateWaitableTimerExW(NULL, NULL,
    CREATE_WAITABLE_TIMER_HIGH_RESOLUTION,   // Win10 1803+, finer than clock tick
    TIMER_ALL_ACCESS);
LARGE_INTEGER due; due.QuadPart = -10 * 1000 * 50;   // relative 50 ms, 100ns units
SetWaitableTimer(t, &due, 100 /*period ms*/, NULL /*APC routine*/, NULL, FALSE);
WaitForSingleObject(t, INFINITE);
```

- 可选完成例程：到期时以 APC 形式排到调用 `SetWaitableTimer` 的线程上（需该线程进入可告警等待）。
- `SetWaitableTimerEx` 可指定容忍延迟（tolerable delay），让系统合并定时器以省电（≈ `timerslack`）。
- 没有 `timerfd` 的"读出过期次数"语义；周期定时器错过的 tick 不会被计数。
- 精度受全局时钟分辨率影响（默认 15.625 ms）；历史上用 `timeBeginPeriod(1)` 提升全局精度，Win10 2004 起该设置改为**按进程**生效（据 MS 文档；Win11 上对最小化/不可见窗口的进程可能被忽略）。

### WaitForMultipleObjects 与 64 句柄限制

```c
HANDLE hs[] = { hQuitEvent, hProcess, hTimer };
DWORD r = WaitForMultipleObjects(3, hs, FALSE /*wait any*/, INFINITE);
switch (r) {
case WAIT_OBJECT_0 + 0: /* quit */ break;
case WAIT_OBJECT_0 + 1: /* child exited */ break;
case WAIT_OBJECT_0 + 2: /* tick */ break;
}
```

- `bWaitAll = TRUE` 是**原子**的：只有所有对象同时 signaled 才一起获取（例如同时拿两个 mutex 不会死锁）——`poll` 没有这种语义。
- `bWaitAll = FALSE` 时多个就绪只返回**最小下标**，高下标对象可能饿死；需要公平时轮换数组顺序。
- 上限 `MAXIMUM_WAIT_OBJECTS = 64`（API 层定义的上限；线程自带的内建等待块只有 4 个，等更多对象时内核另行分配等待块数组）。突破方式：
  - 多个线程各等 64 个（老办法）；
  - 线程池等待：`CreateThreadpoolWait` + `SetThreadpoolWait`（或旧的 `RegisterWaitForSingleObject`）。Win8 起线程池内部用"wait completion packet"把对象 signaled 转成 IOCP 包（`NtCreateWaitCompletionPacket`/`NtAssociateWaitCompletionPacket`，未文档化），不再需要每 64 个对象一个等待线程；
  - 对 I/O 根本不该用"等句柄"，而应该用 IOCP，见 [I/O 模型](07-io.md)。
- GUI 线程必须同时处理窗口消息：`MsgWaitForMultipleObjectsEx(n, hs, timeout, QS_ALLINPUT, MWMO_INPUTAVAILABLE | MWMO_ALERTABLE)`，返回 `WAIT_OBJECT_0 + n` 表示消息队列有消息。不要在 GUI/STA 线程里裸调 `WaitForSingleObject(INFINITE)`，会让窗口无响应或让 COM 调用死锁。完整示例见 [GUI 子系统](15-gui-win32k.md)。
- `SignalObjectAndWait(hToSignal, hToWait, ...)`：原子地释放一个、等待另一个（类似 CV 的语义，用内核对象实现）。

### 等待的内部实现（简）

线程等待时，内核为每个对象挂一个 `KWAIT_BLOCK` 到对象的等待链表，线程进入 `Waiting` 状态；对象 signaled 时内核按等待类型（any/all）满足等待者，并给被唤醒线程一个小的优先级提升（见 [04](04-process-thread.md)）。WinDbg：`!thread` 显示线程在等什么对象，`!object`、`dt nt!_DISPATCHER_HEADER`；用户态可用 Process Explorer 线程栈 + 句柄视图，或 `Wait Chain Traversal`（任务管理器"分析等待链"）检测死锁。

## 跨进程共享对象：名字、继承、复制

内核对象有三种方式在进程之间共享（与 [对象与句柄](03-objects-handles-registry.md) 呼应）：

1. **按名字**：`CreateEventW(NULL, FALSE, FALSE, L"Local\\MyApp.Ready")`。已存在时返回现有对象的句柄，`GetLastError() == ERROR_ALREADY_EXISTS`；`OpenEventW` 只打开不创建。名字位于对象管理器命名空间：`Local\` → `\Sessions\<n>\BaseNamedObjects`（默认），`Global\` → `\BaseNamedObjects`（跨会话，例如服务与用户程序通信；在会话 0 之外创建全局 section 需 `SeCreateGlobalPrivilege`）。AppContainer 进程有各自的 `\Sessions\<n>\AppContainerNamedObjects\<SID>`。
   - 风险：**名字抢占（squatting）**——恶意进程先用宽松 DACL 创建同名对象。对策：设置严格的安全描述符；或用**私有命名空间**（`CreateBoundaryDescriptor` + `AddSIDToBoundaryDescriptor` + `CreatePrivateNamespace`/`OpenPrivateNamespace`），其名字前缀只有满足边界条件的进程能打开。
   - 名字是对象的唯一身份；当最后一个句柄关闭时对象消失（不像 `/dev/shm` 文件或 POSIX 命名信号量那样需要 `unlink`）。
2. **继承**：创建时设 `SECURITY_ATTRIBUTES.bInheritHandle = TRUE`（或 `SetHandleInformation(HANDLE_FLAG_INHERIT)`），`CreateProcess(bInheritHandles=TRUE)`，再把句柄数值通过命令行/环境变量告诉子进程。≈ fork 后 fd 继承 + exec 不带 `O_CLOEXEC`。用 `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` 精确限定要继承的句柄，避免多线程程序并发 `CreateProcess` 时句柄泄漏到无关子进程（Linux 上同样的问题靠 `O_CLOEXEC` 解决）。
3. **复制**：`DuplicateHandle(hSrcProc, hSrc, hDstProc, &hDst, access, FALSE, flags)` 把句柄塞进另一进程的句柄表，再通过任意 IPC 告诉对方数值。≈ `SCM_RIGHTS` 或 `pidfd_getfd`，但需要对目标进程有 `PROCESS_DUP_HANDLE` 权限，且对方不会"收到通知"。

### 示例：跨进程命名事件

```c
// Process A (waiter)
HANDLE ev = CreateEventW(NULL, TRUE /*manual reset*/, FALSE, L"Local\\Demo.DataReady");
if (!ev) return GetLastError();
DWORD r = WaitForSingleObject(ev, 30 * 1000);
if (r == WAIT_OBJECT_0)      puts("data ready");
else if (r == WAIT_TIMEOUT)  puts("timed out");
CloseHandle(ev);

// Process B (signaler)
HANDLE ev = OpenEventW(EVENT_MODIFY_STATE, FALSE, L"Local\\Demo.DataReady");
if (ev) { SetEvent(ev); CloseHandle(ev); }
```

若 B 可能先于 A 运行，两边都用 `CreateEventW`（同参数）即可——谁先创建都行，后来者拿到同一个对象。观察：Sysinternals `WinObj` 浏览 `\Sessions\1\BaseNamedObjects`；`handle.exe -a Demo.DataReady` 找出谁持有它。

## IPC 机制

### 管道：匿名管道与命名管道

**匿名管道**：`CreatePipe(&hRead, &hWrite, &sa, size)`，单向，典型用于重定向子进程 stdio（见 [04](04-process-thread.md)）。内部实现上也是命名管道文件系统（NPFS，`\Device\NamedPipe`）上的实例。坑：`CreatePipe` 创建的句柄**不支持 overlapped I/O**；需要异步读子进程输出时，自己用 `CreateNamedPipe` + 唯一名字造一对。

**命名管道**：`\\.\pipe\<name>`（远程：`\\server\pipe\<name>`，走 SMB）。与 Linux FIFO/Unix socket 对比：

| 特性 | Linux FIFO | Unix domain socket | Windows 命名管道 |
|---|---|---|---|
| 方向 | 单向 | 双向 | 单向或双向（`PIPE_ACCESS_DUPLEX`） |
| 多客户端 | 无连接概念，所有写者混在一起 | `accept` 每连接一个 fd | 每个客户端连接一个**服务器端实例**（`CreateNamedPipe` 多次，同名） |
| 消息边界 | 无 | `SOCK_SEQPACKET`/`SOCK_DGRAM` | `PIPE_TYPE_MESSAGE` + `PIPE_READMODE_MESSAGE`（读不完返回 `ERROR_MORE_DATA`） |
| 命名空间 | 文件系统路径 | 文件路径 / 抽象 | NPFS 的扁平命名空间，与磁盘无关 |
| 权限 | 文件 mode | 文件 mode / `SO_PEERCRED` | 完整的安全描述符；`GetNamedPipeClientProcessId`；`ImpersonateNamedPipeClient` 以客户端身份执行 |
| 网络 | 否 | 否 | 是（SMB），用 `PIPE_REJECT_REMOTE_CLIENTS` 禁止 |
| 异步 | `O_NONBLOCK` + epoll | 同左 | `FILE_FLAG_OVERLAPPED` + IOCP |

安全要点：服务器端用 `FILE_FLAG_FIRST_PIPE_INSTANCE` 防止别的进程抢先创建同名管道冒充服务器；显式指定 DACL（默认 DACL 给 Everyone 读权限）；客户端用 `SECURITY_SQOS_PRESENT | SECURITY_IDENTIFICATION` 打开，防止被恶意服务器提权冒充（模拟级别见 [安全](11-security.md)）。

### 示例：命名管道服务器（消息模式，每客户端一线程）

```c
#include <windows.h>
#include <stdio.h>

#define PIPE_NAME L"\\\\.\\pipe\\demo.echo"

static DWORD WINAPI ClientThread(LPVOID p) {
    HANDLE pipe = (HANDLE)p;
    BYTE buf[4096];
    DWORD n, w;
    for (;;) {
        BOOL ok = ReadFile(pipe, buf, sizeof(buf), &n, NULL);
        if (!ok && GetLastError() != ERROR_MORE_DATA) break;  // ERROR_BROKEN_PIPE = client gone
        // A real server would accumulate on ERROR_MORE_DATA until the message is complete.
        if (!WriteFile(pipe, buf, n, &w, NULL)) break;        // echo back
    }
    FlushFileBuffers(pipe);
    DisconnectNamedPipe(pipe);
    CloseHandle(pipe);
    return 0;
}

int wmain(void) {
    BOOL first = TRUE;
    for (;;) {
        HANDLE pipe = CreateNamedPipeW(PIPE_NAME,
            PIPE_ACCESS_DUPLEX | (first ? FILE_FLAG_FIRST_PIPE_INSTANCE : 0),
            PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT | PIPE_REJECT_REMOTE_CLIENTS,
            PIPE_UNLIMITED_INSTANCES, 4096, 4096, 0, NULL /*default DACL*/);
        if (pipe == INVALID_HANDLE_VALUE) { printf("CreateNamedPipe: %lu\n", GetLastError()); return 1; }
        first = FALSE;

        // Blocks until a client calls CreateFile on the pipe.
        BOOL connected = ConnectNamedPipe(pipe, NULL) || GetLastError() == ERROR_PIPE_CONNECTED;
        if (!connected) { CloseHandle(pipe); continue; }

        HANDLE t = CreateThread(NULL, 0, ClientThread, pipe, 0, NULL);
        if (t) CloseHandle(t); else CloseHandle(pipe);
    }
}
```

```mermaid
sequenceDiagram
    participant S as 服务器
    participant N as NPFS
    participant C as 客户端
    S->>N: CreateNamedPipe 创建一个实例
    S->>N: ConnectNamedPipe 等待连接
    C->>N: CreateFile 打开管道名
    N-->>S: 连接建立，ConnectNamedPipe 返回
    S->>S: 交给工作线程，再 CreateNamedPipe 下一个实例
    C->>N: WriteFile 请求消息
    N-->>S: ReadFile 得到完整消息
    S->>N: WriteFile 应答
    N-->>C: ReadFile 得到应答
    S->>N: DisconnectNamedPipe 后 CloseHandle
```

客户端：`CreateFileW(PIPE_NAME, GENERIC_READ | GENERIC_WRITE, 0, NULL, OPEN_EXISTING, 0, NULL)`，失败且 `ERROR_PIPE_BUSY` 时 `WaitNamedPipeW` 后重试；然后 `SetNamedPipeHandleState(PIPE_READMODE_MESSAGE)`。一次往返可用 `TransactNamedPipe` 或 `CallNamedPipeW`。生产代码用 `FILE_FLAG_OVERLAPPED` + IOCP 而非一线程一客户端。

观察：PowerShell `Get-ChildItem \\.\pipe\` 列出所有管道（≈ `ss -xl`）；Sysinternals `pipelist`；Process Explorer 句柄视图中 `\Device\NamedPipe\...`。

### Mailslot

`CreateMailslotW(L"\\\\.\\mailslot\\name", ...)`：单向、不可靠的数据报，客户端 `CreateFile` 后 `WriteFile`；可以向 `\\*\mailslot\name` 在域内广播（基于 SMB1/NetBIOS 数据报，现代网络通常已禁用）。≈ 本地 `SOCK_DGRAM` Unix socket。新代码基本不用。

### 共享内存：File Mapping（Section 对象）

```c
// Creator: pagefile-backed shared memory (~ shm_open + ftruncate + mmap)
HANDLE sec = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE,
                                0, 1 << 20, L"Local\\Demo.Shm");
void* p = MapViewOfFile(sec, FILE_MAP_ALL_ACCESS, 0, 0, 0);

// Other process
HANDLE sec2 = OpenFileMappingW(FILE_MAP_READ, FALSE, L"Local\\Demo.Shm");
const void* q = MapViewOfFile(sec2, FILE_MAP_READ, 0, 0, 0);
// ... UnmapViewOfFile(q); CloseHandle(sec2);
```

- 内核对象叫 **Section**；第一个参数传文件句柄就是文件映射（≈ `mmap(MAP_SHARED)` 文件），传 `INVALID_HANDLE_VALUE` 则由页面文件支撑（≈ `shm_open` / `memfd_create`）。
- 大小在创建时固定（页面文件支撑的 section 无法扩大），没有 `ftruncate`；需要可增长时用 `SEC_RESERVE` 预留大范围再 `VirtualAlloc(MEM_COMMIT)` 逐步提交。
- 无持久性：最后一个句柄和视图消失时对象就没了（没有 `/dev/shm` 残留，也不用 `shm_unlink`）。
- 视图在不同进程中地址可能不同，结构里用偏移而不是指针；`MapViewOfFileEx` 可指定地址但不保证成功。
- 同步必须用跨进程内核对象（命名 mutex/event/semaphore），或在共享内存上自旋 + `Interlocked*`；**不能**用 SRW/CV/`WaitOnAddress`。
- 这也是 Windows 上进程间高带宽通信的底层：ALPC 大消息、DirectX/DWM 共享表面都基于 section。详见 [内存](06-memory.md)。

### ALPC（Advanced Local Procedure Call）

Windows 内部最重要的本地 IPC，≈ Unix socket + binder 的混合体：

- 内核对象 **ALPC Port**：服务器创建命名的**连接端口**（通常在 `\RPC Control\` 下），客户端连接后双方各得一个**通信端口**（≈ `listen`/`accept` 模型）。
- 消息传递：小消息直接拷贝（双拷贝经内核缓冲）；大消息通过共享 section 视图零拷贝传递；还可以随消息传递**句柄**、安全上下文（服务器可模拟客户端）、"视图"等属性。
- 支持同步请求/应答、异步、通过 IOCP 接收；端口关闭时对端收到通知。
- API（`NtAlpcCreatePort`、`NtAlpcSendWaitReceivePort` 等）**未文档化**；应用程序通过 **RPC 的 `ncalrpc` 传输**或 COM 间接使用它。使用方包括 csrss、LSASS、SCM、各种服务、Windows Defender 等。
- 与 Linux 对比：D-Bus 是用户态总线守护进程 + Unix socket；binder 是内核驱动 + 对象引用 + 线程池——ALPC 位于"内核内的点对点消息端口"这一层，上面的 RPC/COM 才提供接口描述（IDL）、对象引用、序列化，约等于 binder 的 AIDL 层。见 [COM、RPC 与 WMI](16-com-rpc-wmi.md)。
```mermaid
sequenceDiagram
    participant C as 客户端进程
    participant K as 内核 ALPC
    participant S as 服务器进程
    S->>K: NtAlpcCreatePort 创建命名连接端口
    S->>K: NtAlpcSendWaitReceivePort 等待消息
    C->>K: NtAlpcConnectPort 连接
    K->>S: 连接请求，附带客户端身份
    S->>K: NtAlpcAcceptConnectPort 接受
    K-->>C: 客户端通信端口
    K-->>S: 服务器通信端口
    C->>K: 发送请求并等待应答，小消息拷贝或大消息走 section 视图
    K->>S: 投递消息，可附带句柄和安全上下文
    S->>K: 回复
    K-->>C: 应答
```

- 观察：WinDbg 内核 `!alpc /p <port>`、`!alpc /lpp <process>`；WinObj 看 `\RPC Control`；ETW `Microsoft-Windows-Kernel-ALPC`（`ALPC` kernel flag）。

### 窗口消息与 WM_COPYDATA

GUI 线程拥有消息队列（≈ 每个 GUI 线程一个事件循环，内核在 win32k 中）。跨进程可以：

- `PostMessage`（异步）/ `SendMessage`（同步，发送线程阻塞直到接收线程处理完；接收方在 `GetMessage`/`PeekMessage` 等点处理它）。普通消息只能传两个指针大小的参数（`WPARAM`/`LPARAM`），跨进程传指针毫无意义。
- `WM_COPYDATA`：配 `COPYDATASTRUCT`，系统把数据拷贝进接收进程。必须用 `SendMessage`（或 `SendMessageTimeout`）。
- `RegisterWindowMessage(L"MyApp.Msg")` 取得全系统唯一的消息号（基于原子表）。
- 限制：**UIPI**（用户界面特权隔离）禁止低完整性级别进程向高完整性窗口发大部分消息，接收方可用 `ChangeWindowMessageFilterEx` 放行；跨桌面/会话的窗口不可见。服务（会话 0）无法和用户桌面窗口通信。
- 这是"Shatter attack"的历史背景；新设计不要用窗口消息做 IPC，除非本来就是 GUI 程序之间的互操作。

### 剪贴板

`OpenClipboard(hwnd)` → `EmptyClipboard` → `SetClipboardData(CF_UNICODETEXT, hGlobal)` → `CloseClipboard`；读取用 `GetClipboardData`。数据格式可用 `RegisterClipboardFormat` 自定义，支持延迟渲染（`SetClipboardData(fmt, NULL)` 后在 `WM_RENDERFORMAT` 时提供）。`AddClipboardFormatListener` 监听变化。剪贴板属于窗口站（window station），Job 可通过 UI 限制禁止访问。属于用户交互机制，不是可靠 IPC。

### AF_UNIX socket（Windows 10 1803+）

Winsock 支持 `AF_UNIX` + `SOCK_STREAM`（头文件 `afunix.h`，`struct sockaddr_un`）：

- 路径是 NTFS 上的文件（显示为 reparse point），权限由文件 ACL 控制。
- **不支持** `SOCK_DGRAM`/`SOCK_SEQPACKET`、**不支持** `SCM_RIGHTS` 句柄传递和 `SCM_CREDENTIALS`；有 `SIO_AF_UNIX_GETPEERPID` ioctl 获取对端 PID。
- 能和 WSL1 中的 Linux 进程互通；适合移植依赖 Unix socket 的跨平台代码（OpenSSH、Docker 等都在用）。抽象命名空间的支持情况我不确定，建议只用路径名套接字。
- 套接字整体模型见 [网络](10-networking.md)。

### RPC、COM 与其它

- **MS-RPC**：IDL 描述接口，MIDL 生成 stub，传输可选 `ncalrpc`（本地，走 ALPC）、`ncacn_np`（命名管道）、`ncacn_ip_tcp`。Windows 服务对外几乎都是 RPC 接口。详见 [16-com-rpc-wmi.md](16-com-rpc-wmi.md)。
- **COM 进程外服务器**：建立在 RPC 之上（DCOM/ORPC）。
- **原子表（Atom table）**：系统维护的"字符串 ↔ 16 位整数"表。全局原子表（`GlobalAddAtom`，属于窗口站）可在进程间共享短字符串；本地原子表（`AddAtom`）在进程内。`RegisterWindowMessage`、`RegisterClipboardFormat`、窗口类名也用原子实现，但用的是 win32k 的会话级 user atom table，与全局原子表不是同一张。字符串原子数量有限（0xC000–0xFFFF，约 16K 个），泄漏会耗尽导致 `RegisterClassEx` 等失败。Job UI 限制可隔离全局原子。
- **DDE**：远古遗留，不要用。
- **TCP loopback / 文件锁 / 注册表**：也常被拿来做 IPC，注册表变更通知 `RegNotifyChangeKeyValue` 有时被用作"配置推送"。

## 选型建议

| 需求 | 推荐 |
|---|---|
| 进程内互斥/读写锁 | `SRWLOCK`（需要递归时才用 `CRITICAL_SECTION`） |
| 进程内条件等待 | `CONDITION_VARIABLE` + SRW |
| 自制轻量锁/位标志等待 | `WaitOnAddress` |
| 与其它句柄一起等 / 跨进程信号 | Event / Semaphore / Mutex（命名或复制） |
| 等子进程、线程结束 | 等待它的句柄 |
| 本地 C/S 流式或消息通信 | 命名管道 + overlapped/IOCP；跨平台代码可用 AF_UNIX |
| 大数据量本地共享 | File Mapping + 命名事件/信号量 |
| 结构化调用、系统服务接口 | RPC（`ncalrpc`）或 COM |
| 大规模 I/O 事件循环 | IOCP，而非 `WaitForMultipleObjects`（[07](07-io.md)） |

## 延伸阅读

- Windows 10 System Programming Part 1, Ch.7 Thread Synchronization (Intra-Process)（Interlocked、CS、SRW、CV、InitOnce、WaitOnAddress、Barrier）
- Windows 10 System Programming Part 1, Ch.8 Thread Synchronization (Inter-Process)（分派器对象、Mutex/Semaphore/Event/Timer、命名对象、私有命名空间）
- Windows 10 System Programming Part 1, Ch.2 Objects and Handles（共享对象的三种方式）、Ch.9 Thread Pools（线程池等待）
- Windows Internals 7th Part 2, Ch.8 System mechanisms（同步：分派器对象、等待块、keyed event、推锁；ALPC；Wait completion packets；原子表）
- Windows Internals 7th Part 1, Ch.5 Memory management（Section 对象与共享内存）
