# 04 进程、线程、Job、调度、Fiber

Windows 的进程是"资源容器"，线程才是调度单位；没有 fork、没有信号、没有僵尸进程。本章把 Linux 的 task/进程模型逐项映射到 Windows，并指出类比失效的地方。

## 进程 = 容器：EPROCESS / PEB

Linux 里进程和线程都是 `task_struct`，区别只在 `clone()` 共享了哪些资源。Windows 则严格区分：

- **进程**：私有虚拟地址空间 + 句柄表 + 访问令牌（token）+ 至少一个线程。进程本身不运行。
- **线程**：调度实体，属于且仅属于一个进程。

| 层次 | 进程 | 线程 | 大致的 Linux 对应 |
|---|---|---|---|
| 内核（执行体） | `EPROCESS`（内嵌 `KPROCESS`/`Pcb`） | `ETHREAD`（内嵌 `KTHREAD`/`Tcb`） | `task_struct` + `mm_struct` + `files_struct` + `signal_struct` |
| 用户态 | `PEB`（Process Environment Block） | `TEB`（Thread Environment Block） | 没有直接对应；部分类似 glibc 的 TCB/`struct pthread`、auxv |
| Win32 子系统 | `CSR_PROCESS`（csrss 内）、`W32PROCESS`（win32k） | `CSR_THREAD`、`W32THREAD` | 无 |

- `PEB` 位于进程地址空间，存放映像基址、已加载模块列表（`Ldr`）、进程参数（`ProcessParameters`：命令行、环境块、当前目录）、进程堆等。用户态可以直接读，所以不可信。
- `TEB` 由 x64 的 `gs` 段寄存器指向（x86 是 `fs`），包含 TLS 槽、`LastErrorValue`（`GetLastError()` 就是读它）、栈边界、SEH 链（x86）。
- PID/TID 来自同一个"客户端 ID"句柄表（`PspCidTable`），**是 4 的倍数且会被复用**；PID 0 = Idle，PID 4 = System。
- 没有 `/proc/<pid>`：用 `NtQuerySystemInformation(SystemProcessInformation)`、Toolhelp32（`CreateToolhelp32Snapshot`）或 `EnumProcesses` 枚举。

观察工具：Process Explorer / Process Hacker（System Informer）；WinDbg 内核调试 `!process 0 0`、`!process <addr> 7`、`dt nt!_EPROCESS`、`!peb`、`!teb`；PowerShell `Get-Process`、`Get-CimInstance Win32_Process`（可拿到命令行）。

## 没有 fork：CreateProcess vs fork+exec

Windows 只有"从映像文件新建进程"这一种原语：

```c
STARTUPINFOW si = { sizeof(si) };
PROCESS_INFORMATION pi;
WCHAR cmd[] = L"notepad.exe C:\\temp\\a.txt";   // must be writable: CreateProcessW may modify it
if (CreateProcessW(NULL, cmd, NULL, NULL, FALSE /*inherit handles*/,
                   0, NULL /*env*/, NULL /*cwd*/, &si, &pi)) {
    WaitForSingleObject(pi.hProcess, INFINITE);
    DWORD code; GetExitCodeProcess(pi.hProcess, &code);
    CloseHandle(pi.hThread); CloseHandle(pi.hProcess);
}
```

`fork+exec` 之间你在子进程里做的事（重定向 fd、`setsid`、`chdir`、`setrlimit`、降权、关 fd……），在 Windows 里全部变成 `CreateProcess` 的**参数**：

| fork/exec 之间的操作 | Windows 对应 |
|---|---|
| `dup2` 重定向 stdin/stdout | `STARTUPINFO.hStdInput/hStdOutput` + `STARTF_USESTDHANDLES` + 可继承句柄 |
| 只让特定 fd 继承（`O_CLOEXEC` 反向） | `PROC_THREAD_ATTRIBUTE_HANDLE_LIST`（`STARTUPINFOEX` + `UpdateProcThreadAttribute`） |
| `chdir` | `lpCurrentDirectory` |
| `execve` 的 `envp` | `lpEnvironment`（+ `CREATE_UNICODE_ENVIRONMENT`） |
| `setuid`/降权 | `CreateProcessAsUser` / `CreateProcessWithTokenW`，或受限 token |
| 指定父进程（无对应） | `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS`（"父进程欺骗"，EDR 很关注） |
| `cgroup`/`setrlimit` | 先 `CREATE_SUSPENDED`，再放进 Job，再 `ResumeThread`；或 `PROC_THREAD_ATTRIBUTE_JOB_LIST`（Win10） |
| `ptrace(TRACEME)` | `DEBUG_PROCESS` / `DEBUG_ONLY_THIS_PROCESS` |
| `setsid` / 无控制终端 | `DETACHED_PROCESS`、`CREATE_NEW_CONSOLE`、`CREATE_NO_WINDOW` |

**为什么没有 fork**：Win32 进程状态远不止地址空间——csrss 里的进程记录、win32k 的窗口/桌面对象、加载器锁、COM 套间、各种 DLL 的全局状态、连到服务的 ALPC 连接，都无法被"复制一份"后仍然一致。NT 内核本身其实支持克隆地址空间（POSIX/Interix 子系统和 WSL1 都靠它）：`ntdll!RtlCloneUserProcess` → `NtCreateUserProcess` 以 copy-on-write 复制父进程地址空间。它被用于 **process reflection**（`RtlCreateProcessReflection`，用来在不长时间挂起原进程的情况下生成内存转储），但对 Win32 程序**不受支持**：克隆出的子进程没有向 csrss 注册，调用几乎任何 Win32 API 都可能崩溃或死锁。结论：别用，跨平台代码用 `posix_spawn` 思路去对接 `CreateProcess`。

另一面：`CreateProcess` 很"贵"（相对 Linux 的 `vfork+exec`），Windows 生态更偏好多线程 + 线程池而不是 pre-fork 模型。

### 进程创建流程（简版）

```mermaid
sequenceDiagram
    participant P as 父进程 kernelbase
    participant K as 内核 NtCreateUserProcess
    participant C as csrss
    participant T as 新进程初始线程
    P->>P: CreateProcessInternalW 校验参数、处理属性列表
    P->>K: NtCreateUserProcess
    K->>K: 打开映像、建 section、EPROCESS、地址空间
    K->>K: 映射 ntdll 与映像、建 PEB、挂起的初始线程与 TEB
    K-->>P: 进程与线程句柄
    P->>C: ALPC 通知 csrss 登记新进程/线程
    P->>T: ResumeThread，除非 CREATE_SUSPENDED
    T->>T: LdrInitializeThunk 加载器初始化、DllMain
    T->>T: RtlUserThreadStart 到 mainCRTStartup 到 main
```

`CreateProcessW` → `kernelbase!CreateProcessInternalW`：

1. 校验参数、转换优先级类、处理 `STARTUPINFOEX` 属性列表。
2. `NtCreateUserProcess`（一个系统调用完成大部分工作）：打开映像文件、创建 section（映像映射）、创建 `EPROCESS`、地址空间、映射 ntdll 与映像、创建 PEB、创建初始线程（挂起态）及其栈和 TEB。
3. 打开映像时会检查 IFEO 注册表 `Image File Execution Options\<exe>`：若有 `Debugger` 值，`NtCreateUserProcess` 不建进程而是带回该信息，由 kernelbase 改为启动调试器并把原命令行作为参数——这是一种经典劫持点。
4. 回到用户态通知 csrss（Windows 子系统）登记新进程/线程，处理 SxS manifest 等。
5. 若未指定 `CREATE_SUSPENDED`，恢复初始线程。初始线程从 `ntdll!LdrInitializeThunk` 开始：加载器初始化（下节），然后跳到 `RtlUserThreadStart` → 映像入口（CRT 的 `mainCRTStartup`/`wmainCRTStartup`）→ `main`。

ETW 的 `Microsoft-Windows-Kernel-Process` provider、Process Monitor 的 Process Create 事件、Sysmon Event ID 1 都可观察此过程。

## 命令行是一个字符串，不是 argv

内核只给子进程传**一个** UTF-16 字符串（`PEB->ProcessParameters->CommandLine`），切分成 `argv` 是**被调用者**的事——通常是 CRT 启动代码，或 `CommandLineToArgvW`。后果：

- 父进程必须自己把 argv 拼成字符串并正确加引号；不同程序可以用不同规则解析（`cmd.exe` 的 `^` 转义、MSVC CRT 规则、某些程序直接读 `GetCommandLineW()` 原始串）。
- MSVC CRT 规则要点：空白分隔；`"..."` 组成一个参数；**反斜杠只有紧挨着 `"` 时才特殊**：`2n` 个 `\` + `"` → `n` 个 `\` 加引号开闭；`2n+1` 个 `\` + `"` → `n` 个 `\` + 字面量 `"`。所以 `"C:\dir\"` 会把结尾的 `\"` 当成字面引号——经典坑。
- `lpApplicationName == NULL` 时，系统从命令行首个 token 推断可执行文件；如果路径含空格又没加引号（`C:\Program Files\a b.exe`），会依次尝试 `C:\Program.exe`……（"unquoted path"漏洞）。
- 不存在 shebang；扩展名决定是否可执行（`.exe/.com`，`.bat/.cmd` 由 `CreateProcess` 特殊转交 `cmd.exe /c`，其引号/转义规则又不同——2024 年的 "BatBadBut" 一类问题就源于此）。
- 编码：W 系 API 是 UTF-16；A 系 API 走 ANSI 代码页（可通过 manifest `activeCodePage=UTF-8` 切到 UTF-8，Win10 1903+）。

## 环境变量与当前目录

- 环境块是 `PEB` 里一段 `NAME=VALUE\0...\0\0` 的 UTF-16 内存，`GetEnvironmentVariableW`/`SetEnvironmentVariableW` 操作它。变量名**大小写不敏感**（`Path` 与 `PATH` 是同一个）。CRT 启动时把环境复制了一份给 `getenv` 用：`_putenv` 会同时更新两边，但直接 `SetEnvironmentVariableW` 改的值 `getenv` 看不到——混用是坑。
- 系统/用户级默认环境存于注册表（`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment`、`HKCU\Environment`），Explorer 在收到 `WM_SETTINGCHANGE` 时刷新；已运行的进程不受影响（见 [目录布局与软件部署](19-layout-deployment.md)）。
- **当前目录是进程级**（和 Linux 一样，但没有 `CLONE_FS` 那种按线程分开的选项），多线程里 `SetCurrentDirectory` 会影响所有线程的相对路径解析。
- **每个盘符各有一个当前目录**：cmd 通过隐藏环境变量 `=C:`、`=D:` 记住它们；`D:foo.txt`（无反斜杠）表示"D 盘当前目录下的 foo.txt"。路径语义细节见 [文件系统](08-filesystem-cache.md)。
- 打开的当前目录会持有该目录的句柄，导致目录无法删除（Linux 上可以删 cwd）。

## 映像加载器（ntdll Ldr）vs ld.so

Linux 的动态链接器 `ld.so` 是 ELF 的 `PT_INTERP` 指定的一个普通用户态程序；Windows 的加载器则内建在 **ntdll.dll**（`Ldr*` 函数），每个进程都会映射 ntdll，且它是第一个被映射的 DLL。

初始化（`LdrpInitializeProcess`）大致：初始化堆、TLS、加载器锁 → 解析导入表（IAT），递归加载依赖 DLL → 应用重定位 → 按依赖顺序调用各 DLL 的 `DllMain(DLL_PROCESS_ATTACH)` 和 TLS 回调 → 交给映像入口。Win10 起依赖加载可以并行（加载器工作线程池，在线程列表里能看到 `ntdll!TppWorkerThread`）。

| 概念 | Linux | Windows |
|---|---|---|
| 动态链接器 | `ld-linux.so`（独立程序） | ntdll 内的 Ldr |
| 符号绑定 | 按符号名全局查找（符号插入/interposition） | **两级命名**：导入表写死"DLL 名 + 函数名/序号"，不存在全局符号空间 |
| 延迟绑定 | PLT/GOT lazy binding | 默认加载时全部绑定；**Delay Load**（链接选项 `/DELAYLOAD:x.dll` + `delayimp.lib`）首次调用时才 `LoadLibrary` |
| 运行时加载 | `dlopen`/`dlsym`/`dlclose` | `LoadLibraryExW`/`GetProcAddress`/`FreeLibrary` |
| 搜索路径配置 | `rpath`/`runpath`、`LD_LIBRARY_PATH`、`ld.so.conf` | 应用目录、`SetDefaultDllDirectories`/`AddDllDirectory`、`LOAD_LIBRARY_SEARCH_*`、SxS manifest |
| 预加载注入 | `LD_PRELOAD`、`/etc/ld.so.preload` | 无等价物；见下"DLL 注入" |
| 初始化 | `.init_array`/`__attribute__((constructor))` | `DllMain` + TLS 回调，**在加载器锁内执行** |
| 版本 | soname（`libfoo.so.1`） | 文件名 + SxS/WinSxS 组件、API Set（`api-ms-win-*` 虚拟 DLL 名重定向到真实宿主） |

### DLL 搜索顺序

默认（`SafeDllSearchMode` 开启，`LoadLibrary` 未带特殊标志）：

1. 已加载模块 / **KnownDLLs**（`HKLM\...\Session Manager\KnownDLLs`，预映射到 `\KnownDlls` 对象目录的 section，无法被同名文件劫持）；API Set 先被解析
2. 应用程序（exe）所在目录
3. `System32`
4. 16 位 `System` 目录
5. Windows 目录
6. **当前目录**
7. `PATH` 中的目录

第 2 和第 6 步是"DLL 劫持/预加载"漏洞的根源。现代代码应在启动早期调用 `SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_DEFAULT_DIRS)`，并用 `LOAD_LIBRARY_SEARCH_SYSTEM32` 加载系统 DLL。用 Process Monitor 过滤 `NAME NOT FOUND` 的 `.dll` 能直观看到搜索过程；`loader snaps`（`gflags /i app.exe +sls`，在调试器里输出）能看到加载器详细日志。

### DllMain 与加载器锁

`DllMain` 在持有**加载器锁**（`PEB->LoaderLock`，一个 critical section）时被调用，线程创建/退出也会以 `DLL_THREAD_ATTACH/DETACH` 回调所有 DLL。因此在 `DllMain` 里：

- 不要 `LoadLibrary`、不要等待其他线程（那个线程启动/退出时也要拿加载器锁 → 死锁）、不要调用 COM、不要做复杂的同步或 I/O。
- 可以做：初始化静态数据、`TlsAlloc`、`DisableThreadLibraryCalls`。
- 进程退出时 `DLL_PROCESS_DETACH` 发生在其他线程已被**强行终止**之后，它们持有的锁可能永远不会释放。

对照 Linux：`ld.so` 也有全局锁（`dl_load_lock`），constructor 里 `dlopen` 也危险，但 Windows 把线程创建/退出也串到这把锁上，问题更常见。

### DLL 注入与 Hook

Windows 上没有 `LD_PRELOAD`，常见手段：

- `CreateRemoteThread(hProc, ..., LoadLibraryW, remoteStr)`（需要 `PROCESS_CREATE_THREAD | PROCESS_VM_WRITE | PROCESS_VM_OPERATION`）或 `QueueUserAPC` 到目标线程。
- `SetWindowsHookEx`（全局消息钩子会把 DLL 加载进所有 GUI 进程）。
- `AppInit_DLLs` 注册表（启用 Secure Boot 时被禁用，已基本淘汰）、IFEO、Shim Engine（应用兼容性）。
- 用户态 inline hook：Microsoft Detours、IAT patch。
- 防御侧：进程缓解策略 `SetProcessMitigationPolicy`（`ProcessSignaturePolicy` 只允许微软签名 DLL、`ProcessDynamicCodePolicy` 禁止动态代码 ACG 等）、PPL（见下）。

## 退出、等待与"没有僵尸"

- 退出：`ExitProcess(code)`（会走 DLL detach、CRT 清理）或 `TerminateProcess(h, code)`（**任何进程都可以对任何拿到 `PROCESS_TERMINATE` 句柄的进程调用**，无清理，相当于 `SIGKILL`）。主线程从 `main` 返回 → CRT 调 `exit` → `ExitProcess`。注意：**进程在最后一个线程退出时结束**，而 `main` 返回会通过 `ExitProcess` 杀掉其它线程。
- 退出码是 32 位 `DWORD`（不是 Linux 的 8 位 `status & 0xff`）。崩溃时退出码通常就是 `NTSTATUS`，如 `0xC0000005`（访问违例）、`0xC0000409`（栈缓冲区溢出/`__fastfail`）。`GetExitCodeProcess` 返回 `STILL_ACTIVE`（259）表示仍在运行——所以别用 259 当退出码。
- **没有 `wait()`/`SIGCHLD`/僵尸**：进程对象本身是可等待的，退出时变为 signaled。任何持有 `SYNCHRONIZE` 访问权的句柄的人（不限父进程）都可以 `WaitForSingleObject(hProcess)`。进程对象在所有句柄关闭后才释放，"已退出但仍被句柄引用"的进程在内核里还存在（Process Explorer 看不到，但 `!process` 能看到），这是 Windows 版"僵尸"——是句柄泄漏，不是父进程没 `wait`。
- 父子关系很弱：只记录了 `InheritedFromUniqueProcessId`，父进程退出后子进程不会被 reparent，也不会收到任何通知；PID 复用后"父 PID"可能指向无关进程。要"父死子随"，用 Job + `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`（对应 Linux `PR_SET_PDEATHSIG`）。

## 没有信号：控制台事件、APC、结构化异常

Linux 信号身兼数职：异步通知（`SIGTERM/SIGINT/SIGCHLD`）、同步错误（`SIGSEGV/SIGFPE`）、作业控制（`SIGSTOP/SIGTSTP`）。Windows 分别用不同机制：

| Linux 信号用途 | Windows 机制 |
|---|---|
| `SIGINT`/`SIGQUIT`（Ctrl+C/Ctrl+\） | 控制台控制事件 `CTRL_C_EVENT`/`CTRL_BREAK_EVENT`，处理函数由 `SetConsoleCtrlHandler` 注册，**在一个新注入的线程里**执行 |
| `SIGHUP`、关机时 `SIGTERM` | `CTRL_CLOSE_EVENT`、`CTRL_LOGOFF_EVENT`、`CTRL_SHUTDOWN_EVENT`（后两者只有未加载 user32/gdi32 的控制台进程和服务才收得到）；GUI 程序收 `WM_CLOSE`/`WM_QUERYENDSESSION`；服务收 SCM 的 `SERVICE_CONTROL_STOP` |
| `kill(pid, SIGTERM)` 给任意进程 | 没有通用的"礼貌请求退出"。只能：对 GUI 发 `WM_CLOSE`；对同控制台进程组 `GenerateConsoleCtrlEvent`；或自定义命名事件/管道 |
| `SIGKILL` | `TerminateProcess` |
| `SIGSTOP`/`SIGCONT` | 无公开 API；`NtSuspendProcess`/`NtResumeProcess`（未文档化，Process Explorer 的 Suspend 用它）、Job 的 freeze（内部）、逐线程 `SuspendThread` |
| `SIGSEGV`/`SIGFPE`/`SIGILL` | **结构化异常（SEH）**：`__try/__except`、向量化异常处理 `AddVectoredExceptionHandler`（VEH）、`SetUnhandledExceptionFilter` |
| `SIGALRM` | 可等待定时器 + APC 回调，或线程池定时器 |
| `pthread_kill`/`SIGUSR1` 打断某线程 | `QueueUserAPC`（需目标处于可告警等待）、`CancelSynchronousIo` |

Ctrl+C 处理（控制台进程组与事件传播详见 [控制台与终端](14-console-terminal.md)）：

```c
static BOOL WINAPI OnCtrl(DWORD type) {
    if (type == CTRL_C_EVENT || type == CTRL_BREAK_EVENT || type == CTRL_CLOSE_EVENT) {
        SetEvent(g_quitEvent);   // runs on a separate thread created by the system
        return TRUE;             // handled; FALSE -> next handler (default: ExitProcess)
    }
    return FALSE;
}
SetConsoleCtrlHandler(OnCtrl, TRUE);
```

```mermaid
flowchart LR
    Trap["CPU trap"] --> KDE["内核 KiDispatchException"]
    KDE --> KUED["ntdll!KiUserExceptionDispatcher"]
    KUED --> VEH["VEH<br/>AddVectoredExceptionHandler"]
    VEH -->|"未处理"| SEH["基于帧的 SEH<br/>x64 查 .pdata unwind 表"]
    SEH -->|"未处理"| UEF["UnhandledExceptionFilter"]
    UEF --> WER["WER 生成转储并终止"]
```

SEH 要点：异常由 CPU trap → 内核 `KiDispatchException` → 回到用户态 `ntdll!KiUserExceptionDispatcher` → 先 VEH、再基于栈帧的 SEH（x64 上是基于表的 unwind 信息 `.pdata`，非 x86 的 `fs:[0]` 链表）→ 未处理则走 `UnhandledExceptionFilter` → WER（Windows Error Reporting）生成转储并终止。与信号处理函数相比，SEH 处理器运行在出错线程的原栈上、可以安全 unwind（C++ 异常在 MSVC 中就是建在 SEH 之上的），也没有"async-signal-safe"的限制——因为它是同步的。崩溃转储收集见 [工具与调试](20-tools-debugging.md)。

## 线程：ETHREAD/TEB，CreateThread vs pthread

```c
DWORD WINAPI Worker(LPVOID arg) { /* ... */ return 0; }
HANDLE h = CreateThread(NULL, 0 /*default stack*/, Worker, arg, 0, &tid);
WaitForSingleObject(h, INFINITE);   // ~ pthread_join
CloseHandle(h);                     // ~ pthread_detach semantics: closing doesn't kill the thread
```

| pthread | Win32 |
|---|---|
| `pthread_create` | `CreateThread`（用 CRT 时历史上推荐 `_beginthreadex`，现代 UCRT 下两者差异已很小） |
| `pthread_join` | `WaitForSingleObject(hThread)` + `GetExitCodeThread` |
| `pthread_detach` | `CloseHandle`（线程对象引用计数归零才释放） |
| `pthread_cancel` | 无安全等价物。`TerminateThread` 极危险（不释放锁、不释放栈、可能留下持有加载器锁/堆锁的残骸） |
| `gettid()` | `GetCurrentThreadId()`；`GetCurrentThread()` 返回伪句柄 `-2` |
| `pthread_setname_np` | `SetThreadDescription`（Win10 1607+，调试器/ETW 可见） |
| `__thread`/`thread_local` | 隐式 TLS（PE 的 `.tls` 节，`__declspec(thread)`）；动态 `TlsAlloc/TlsGetValue/TlsSetValue/TlsFree` |
| `pthread_key_create` 析构函数 | `FlsAlloc(callback)`——FLS 带回调，线程（或 fiber）结束时调用；TLS 无回调 |
| 栈大小 `ulimit -s`/attr | PE 头的 `SizeOfStackReserve/Commit`（链接选项 `/STACK`），或 `CreateThread` 的 `STACK_SIZE_PARAM_IS_A_RESERVATION` |

每个线程有两个栈（用户栈 + 内核栈），用户栈按需提交，靠 guard page 增长（见 [内存](06-memory.md)）。线程创建时 ntdll 也会为每个 DLL 调用 `DllMain(DLL_THREAD_ATTACH)`，所以 Windows 线程创建比 Linux 的 `clone` 重。生产代码通常用**线程池**（`TrySubmitThreadpoolCallback`、`CreateThreadpoolWork`；内核层是 Worker Factory 对象）而不是裸线程，I/O 部分见 [I/O 模型](07-io.md)。

## 调度：32 级优先级 vs CFS/EEVDF

Linux 的普通任务用 CFS（6.6 起是 EEVDF）按虚拟运行时间公平分配，`nice` 只调整权重；实时任务走 `SCHED_FIFO/RR` 的 1–99 级。Windows 是**纯粹的抢占式优先级调度**：总是运行最高优先级的就绪线程，同优先级轮转（round-robin，时间片 = quantum）。没有"公平性"的概念，低优先级线程可以被饿死（靠饥饿提升缓解）。

### 优先级

- 0–31 共 32 级：0 仅 zero page 线程；1–15 为**动态（可变）**区；16–31 为**实时**区（不做动态提升，需要 `SeIncreaseBasePriorityPrivilege` 才能设到实时类，否则 `REALTIME_PRIORITY_CLASS` 会静默降为 `HIGH`）。
- 线程基本优先级 = 进程**优先级类** + 线程**相对优先级**：

| 优先级类（`SetPriorityClass`） | 基值 | Linux 大致感觉 |
|---|---|---|
| `IDLE_PRIORITY_CLASS` | 4 | `nice 19` / `SCHED_IDLE` |
| `BELOW_NORMAL_PRIORITY_CLASS` | 6 | `nice 10` |
| `NORMAL_PRIORITY_CLASS` | 8 | `nice 0` |
| `ABOVE_NORMAL_PRIORITY_CLASS` | 10 | `nice -5` |
| `HIGH_PRIORITY_CLASS` | 13 | `nice -15` |
| `REALTIME_PRIORITY_CLASS` | 24 | `SCHED_FIFO`（但不完全等价：Windows 的"实时"仍会被中断/DPC 抢占，也非硬实时） |

线程相对优先级（`SetThreadPriority`）：`IDLE`、`LOWEST`(-2)、`BELOW_NORMAL`(-1)、`NORMAL`(0)、`ABOVE_NORMAL`(+1)、`HIGHEST`(+2)、`TIME_CRITICAL`。`IDLE` 和 `TIME_CRITICAL` 是饱和值：动态区分别为 1 和 15，实时区分别为 16 和 31。

注意类比失效：`nice` 改变的是 CPU **份额**，Windows 改变的是**绝对次序**——把计算线程设成 `HIGHEST` 可以让同机所有 normal 线程几乎拿不到 CPU。

此外还有**内存优先级**、**I/O 优先级**（`SetThreadPriority(THREAD_MODE_BACKGROUND_BEGIN)` 同时降低 CPU、I/O、内存页优先级，类似 `ionice` + `nice` 组合），以及 Win11 的 EcoQoS / 能效模式（`SetProcessInformation(ProcessPowerThrottling)`，在混合架构 CPU 上倾向调度到 E-core）。

### 动态提升（boost）

动态区线程的当前优先级可以临时高于基本优先级，之后每个 quantum 递减回落：

- **I/O 完成提升**：驱动在 `IoCompleteRequest` 时指定提升量（磁盘 1、网络 2、键盘/鼠标 6、声卡 8 等）。
- **等待事件/信号量后的唤醒提升**（通常 +1）。
- **前台进程**的线程在等待完成后获得额外提升；GUI 线程收到窗口消息时提升。
- **CPU 饥饿**：平衡集管理器（Balance Set Manager）每秒扫描，就绪超过约 4 秒的线程提升到 15，并给它相当于 3 个 quantum 单位的时间，用完立即回落。
- **锁所有权提升**、**自动提升（AutoBoost）**：缓解优先级反转（Linux 对应 PI futex/rt_mutex）。
- **MMCSS**（Multimedia Class Scheduler Service，`AvSetMmThreadCharacteristics(L"Pro Audio", ...)`）：把多媒体线程临时提到实时区。

### Quantum

- 客户端默认 2 个时钟间隔，服务器 12 个（时钟间隔典型为 15.625 ms，但可被 `timeBeginPeriod` 等调小，用 Sysinternals `clockres` 查看）。实际按 CPU 周期计数（quantum target）而非 tick 计数，比较精确。
- 客户端上前台进程的 quantum 可以被拉长（"quantum stretching"，由 `HKLM\SYSTEM\CurrentControlSet\Control\PriorityControl\Win32PrioritySeparation` 控制，"调整以优化性能：程序/后台服务"就是改它）。
- Linux CFS 没有固定时间片（由 `sched_latency`/`min_granularity` 动态算出），EEVDF 用请求的 slice。

### 多处理器：处理器组、亲和性、理想处理器、CPU 集

- **处理器组（Processor Group）**：亲和性掩码是 `KAFFINITY`（64 位），所以每组最多 64 个逻辑处理器，超过 64 核的机器被分成多个组（Win7 引入）。传统上一个进程只在一个组上运行，需显式 `SetThreadGroupAffinity` 才能用别的组。**Windows 11 / Server 2022 起，进程和线程默认可跨所有组调度**（"primary group"概念保留以兼容旧 API）。Linux 的 `cpu_set_t` 没有这层折腾。
- **亲和性**：`SetProcessAffinityMask`、`SetThreadAffinityMask`/`SetThreadGroupAffinity` ≈ `sched_setaffinity`。是硬约束。
- **理想处理器**（`SetThreadIdealProcessorEx`）：软偏好，调度器优先放在那里（新线程按轮转分配理想处理器），类似 Linux 的唤醒亲和启发。
- **CPU Sets**（Win10）：`GetSystemCpuSetInformation`、`SetProcessDefaultCpuSets`、`SetThreadSelectedCpuSets`。是"软亲和性"，可与系统保留（例如游戏模式为前台游戏保留核）协同，更接近 cpuset cgroup 的用法。
- NUMA：`GetNumaHighestNodeNumber`、`VirtualAllocExNuma`；SMT 与异构核（P/E core）调度由内核 + Thread Director 配合。
- 观察：任务管理器"详细信息"可改优先级/亲和性；`start /affinity 0x3 /high app.exe`；Process Explorer 线程页看 base/dynamic priority；WPA 的 CPU Usage (Precise) 视图看上下文切换（≈ `perf sched`）。

## Job 对象 ≈ cgroups（+ 一点 PR_SET_PDEATHSIG）

Job 是一个内核对象，把一组进程作为整体管理。进程一旦进入 Job 就无法离开；子进程默认自动进入（除非 `JOB_OBJECT_LIMIT_BREAKAWAY_OK` + `CREATE_BREAKAWAY_FROM_JOB`）。Win8 起支持**嵌套 Job**（层级，类似 cgroup v2 树），此前一个进程只能属于一个 Job。

```c
HANDLE job = CreateJobObjectW(NULL, NULL);
JOBOBJECT_EXTENDED_LIMIT_INFORMATION li = {0};
li.BasicLimitInformation.LimitFlags =
    JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE |      // kill all when last job handle closes
    JOB_OBJECT_LIMIT_JOB_MEMORY |             // total committed memory cap
    JOB_OBJECT_LIMIT_ACTIVE_PROCESS;
li.BasicLimitInformation.ActiveProcessLimit = 16;   // ~ pids.max
li.JobMemoryLimit = 512ull << 20;                   // ~ memory.max (but counts commit, not RSS)
SetInformationJobObject(job, JobObjectExtendedLimitInformation, &li, sizeof(li));

JOBOBJECT_CPU_RATE_CONTROL_INFORMATION cpu = {0};
cpu.ControlFlags = JOB_OBJECT_CPU_RATE_CONTROL_ENABLE | JOB_OBJECT_CPU_RATE_CONTROL_HARD_CAP;
cpu.CpuRate = 2500;                                 // 25.00% of total CPU, ~ cpu.max
SetInformationJobObject(job, JobObjectCpuRateControlInformation, &cpu, sizeof(cpu));

// Create child suspended, assign, then resume -> no window where it runs unconfined
CreateProcessW(NULL, cmd, NULL, NULL, FALSE, CREATE_SUSPENDED, NULL, NULL, &si, &pi);
AssignProcessToJobObject(job, pi.hProcess);
ResumeThread(pi.hThread);
```

| cgroup v2 / 相关 | Job 对象 |
|---|---|
| `cgroup.procs` | `AssignProcessToJobObject`，`QueryInformationJobObject(JobObjectBasicProcessIdList)` |
| `cpu.max` / `cpu.weight` | `JobObjectCpuRateControlInformation`（硬上限 / 权重 / min-max） |
| `memory.max` | `JobMemoryLimit` / `ProcessMemoryLimit`（按**提交量**，非 RSS）；工作集上下限 |
| `pids.max` | `ActiveProcessLimit` |
| `io.max` | `JobObjectIoRateControlInformation`（Win10） |
| `net_cls`/tc | `JobObjectNetRateControlInformation`（Win10） |
| `cpuset` | `JobObjectGroupInformationEx`、CPU sets |
| `memory.events` / 通知 | 关联 IOCP（`JobObjectAssociateCompletionPortInformation`）接收进程新建/退出/超限消息 |
| `cgroup.kill` | `TerminateJobObject` |
| `PR_SET_PDEATHSIG`、systemd `KillMode` | `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` |
| 无 | UI 限制（禁止访问剪贴板、全局原子、`ExitWindows` 等）、`JOB_OBJECT_LIMIT_DIE_ON_UNHANDLED_EXCEPTION` |

**Silo**：Job 的扩展。Application silo 用于 Desktop Bridge/打包应用；**Server silo** 为 Windows Server 容器提供对象命名空间、注册表、网络等的隔离——这是 Windows 版的"namespaces"，与 Job（≈ cgroups）组合成容器。详见 [虚拟化与容器](18-virtualization-containers.md)。

观察：Process Explorer 可以给 Job 内的进程配置颜色高亮（Options → Configure Colors → Jobs），属性页有 Job 标签；WinDbg `!job`；`Get-CimInstance Win32_Process` 拿不到 Job 信息，需 API。

## APC：最接近"信号"的东西

APC（Asynchronous Procedure Call）是挂在**特定线程**上的回调队列：

- **内核 APC**：内核内部使用（例如 I/O 完成后把数据拷回发起线程的地址空间、线程挂起与终止都是 APC 实现）。
- **用户 APC**：`QueueUserAPC(fn, hThread, param)`。只有当目标线程进入**可告警等待（alertable wait）**时才执行：`SleepEx(.., TRUE)`、`WaitForSingleObjectEx(.., TRUE)`、`WaitForMultipleObjectsEx`、`MsgWaitForMultipleObjectsEx(MWMO_ALERTABLE)`、`SignalObjectAndWait`、`GetQueuedCompletionStatusEx(.., TRUE)`。等待函数返回 `WAIT_IO_COMPLETION`。
- **特殊用户 APC**（内核机制自 Win10 RS5 起存在，经 `NtQueueApcThreadEx` 暴露；公开 API `QueueUserAPC2` + `QUEUE_USER_APC_FLAGS_SPECIAL_USER_APC` 要求 Windows 11）：不需要可告警状态就会打断线程执行，语义更接近信号，也继承了信号的所有重入难题。

与信号的差别：APC 面向线程而非进程；普通用户 APC 是**协作式**的（只在你同意的点交付），因此没有 async-signal-safety 问题，也没有 `EINTR` 遍地开花。`ReadFileEx`/`WriteFileEx` 的完成回调、`SetWaitableTimer` 的回调都通过 APC 交付（见 [I/O 模型](07-io.md)）。

## Fiber：用户态协作式线程 ≈ ucontext

```c
static LPVOID g_main, g_co;
static VOID CALLBACK CoProc(LPVOID p) {
    for (;;) { puts("in fiber"); SwitchToFiber(g_main); }   // must never return
}
int main(void) {
    g_main = ConvertThreadToFiber(NULL);           // ~ getcontext() on current thread
    g_co   = CreateFiber(0, CoProc, NULL);         // ~ makecontext() with new stack
    SwitchToFiber(g_co);                           // ~ swapcontext()
    SwitchToFiber(g_co);
    DeleteFiber(g_co);
    ConvertFiberToThread();
}
```

- 内核不知道 fiber 的存在；fiber 在所属线程的时间片里运行，切换完全在用户态（保存寄存器、切栈、改 TEB 中的 fiber 字段）。
- 每个 fiber 有自己的栈和 **FLS**（`FlsAlloc` 槽在 fiber 切换时跟着走；TLS 则属于线程，所有 fiber 共享）。
- 坑：一个 fiber 阻塞（系统调用）整个线程阻塞；`GetLastError`、CRT 的线程状态、很多库假设"线程 = 执行流"。实际用途：SQL Server 的 fiber 模式、游戏引擎任务系统（Naughty Dog 式 job system）、移植依赖 `ucontext` 的代码。现代 C++20 协程/状态机通常更好。
- **UMS（User-Mode Scheduling）**：Win7 x64 引入的"内核可感知的用户态调度"——用户态线程阻塞时内核通知用户态调度器。已被弃用，Windows 11 起不再支持（据官方文档；仅剩历史意义）。

| | Linux | Windows |
|---|---|---|
| 用户态上下文切换 | `getcontext/makecontext/swapcontext`（glibc，切换时还会做 sigprocmask 系统调用） | `ConvertThreadToFiber/CreateFiber/SwitchToFiber`（纯用户态） |
| 上下文局部存储 | 无标准设施 | FLS |
| 内核协助的 M:N | 无（历史上的 NGPT 已消亡） | UMS（已弃用） |

## 特殊进程类型（简述）

- **受保护进程（PP）/ 轻量受保护进程（PPL）**：Vista 为 DRM（音视频路径）引入 PP；Win8.1 引入 PPL，带"签名者级别"（如 `WinTcb`、`Windows`、`Lsa`、`Antimalware`）。即使管理员也只能以有限权限（如 `PROCESS_QUERY_LIMITED_INFORMATION`、`PROCESS_TERMINATE` 视级别而定）打开它们，不能读写内存/注入代码；可加载的 DLL 必须有相应签名。典型：`csrss.exe`、`smss.exe`、`services.exe`（PPL）、启用 LSA 保护时的 `lsass.exe`、反恶意软件服务（Defender 的 `MsMpEng.exe`）。Linux 中没有直接对应（最接近的是 LSM + `ptrace_scope`/lockdown）。更强的隔离是 VBS 下的 **IUM/Trustlet**（如 `LsaIso.exe`），见 [安全](11-security.md)。
- **最小进程（minimal process）**：只有地址空间的空壳，没有 PEB/ntdll/TEB，内核组件用它占地址空间。例子：`Registry`（注册表 hive 缓存）、`Memory Compression`（压缩页存储）。
- **Pico 进程**：最小进程 + 一个"pico provider"驱动处理其系统调用与异常。WSL1 的 `lxcore.sys` 就是 pico provider，把 Linux 系统调用在 NT 内核上翻译执行（WSL2 则是真 Linux 内核跑在 Hyper-V 虚拟机里）。Pico 进程的概念源自微软研究院的 Drawbridge（库操作系统）项目。
- **打包应用（UWP/MSIX）**：运行在 AppContainer（低权限 token + 能力 SID）中，受 PLM（Process Lifetime Manager）管理——UWP 应用最小化后可能被挂起（≈ 被 `SIGSTOP` 的 cgroup freezer）乃至终止；有包标识（package identity），文件/注册表虚拟化。传统 Win32 桌面程序打包为 MSIX 后可以不进 AppContainer（full trust）。
- **Windows 服务**：由 SCM 管理的后台进程，≈ systemd unit，见 [服务、日志与诊断](13-services-diagnostics.md#服务与-scm-vs-systemd)。

## Linux → Windows 速查

| Linux | Windows | 备注 |
|---|---|---|
| `fork()` + `exec()` | `CreateProcessW` | 无 fork；属性放在 `STARTUPINFOEX` |
| `posix_spawn` | `CreateProcessW` | 理念最接近 |
| `waitpid` | `WaitForSingleObject(hProcess)` + `GetExitCodeProcess` | 任何人都可等待；无僵尸，只有句柄泄漏 |
| `kill -9` | `TerminateProcess` | |
| `kill -TERM` | 无通用机制 | `WM_CLOSE` / 控制台事件 / 服务控制 |
| `sigaction(SIGSEGV)` | VEH / SEH | 同步、可 unwind |
| `/proc/self/cmdline` | `GetCommandLineW()` | 单一字符串 |
| `clone(CLONE_THREAD)` | `CreateThread` | |
| `sched_setaffinity` | `SetThreadGroupAffinity` / CPU Sets | 64 核一组 |
| `nice` / `setpriority` | `SetPriorityClass` / `SetThreadPriority` | 绝对优先级，非份额 |
| `sched_setscheduler(SCHED_FIFO)` | `REALTIME_PRIORITY_CLASS` | 需特权 |
| cgroups v2 | Job 对象 | 内存按 commit 计 |
| namespaces | Server Silo | 见 [18](18-virtualization-containers.md) |
| `prctl(PR_SET_PDEATHSIG)` | Job `KILL_ON_JOB_CLOSE` | |
| `pthread_kill` | `QueueUserAPC(2)` | |
| `swapcontext` | `SwitchToFiber` | |
| `LD_PRELOAD` | 无直接等价 | 注入/Detours/Shim |
| `ldd` | `dumpbin /dependents`、Dependencies（lucasg） | |
| `strace -f -e trace=process` | Process Monitor、ETW Kernel-Process | |

## 延伸阅读

- Windows Internals 7th Part 1, Ch.3 Processes and jobs（进程创建流程、受保护进程、最小/Pico 进程、Job、Silo、映像加载器）
- Windows Internals 7th Part 1, Ch.4 Threads（线程结构、调度、优先级与提升、quantum、处理器组、CPU sets、UMS）
- Windows Internals 7th Part 1, Ch.5 Memory management（process reflection 与 `RtlCloneUserProcess`）
- Windows Internals 7th Part 2, Ch.8 System mechanisms（APC、异常分发、特殊用户 APC）
- Windows 10 System Programming Part 1, Ch.3 Processes、Ch.4 Jobs、Ch.5 Threads Basics、Ch.6 Thread Scheduling、Ch.10 Advanced Threading（TLS、Fiber、APC）
