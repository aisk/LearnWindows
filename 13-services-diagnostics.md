# 13 服务、日志与诊断

本章覆盖用户可见的系统基础设施：服务（SCM）、计划任务、事件日志与 ETW、用户态崩溃转储（WER）、蓝屏与内核转储、Windows Update/组件服务，逐一对应 systemd、cron、journald、perf/ftrace、core dump、kdump、dpkg/rpm。底层内核机制（IRQL、DPC、APC、SEH 等）见 [内核机制](12-kernel-mechanisms.md)，服务在启动过程中的位置见 [架构：启动与关机](01-architecture.md#启动与关机)，WMI 见 [COM/RPC/WMI](16-com-rpc-wmi.md)，调试器用法见 [工具与调试](20-tools-debugging.md)。

## 服务与 SCM vs systemd

Service Control Manager（`services.exe`）由 wininit 启动（启动顺序见 [01 章](01-architecture.md#启动与关机)），读取 `HKLM\SYSTEM\CurrentControlSet\Services\<name>` 中的配置（驱动也在这里；boot/system-start 驱动由 winload 和 I/O 管理器加载，SCM 负责 auto-start 与按需启动的驱动）。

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
- 经典日志：Application、System、Security（只有 LSASS 写，见 [安全](11-security.md)）、Setup；以及 Vista 起的 "Applications and Services Logs"，按 provider 分 channel：**Admin**、**Operational**（默认开启）、**Analytic**、**Debug**（默认关闭，高频）。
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

- 未处理异常（SEH 分发流程见 [12 章](12-kernel-mechanisms.md#结构化异常处理-seh-vs-信号)）→ `UnhandledExceptionFilter` → 通过 ALPC 通知 WER 服务（`WerSvc`）→ 启动 `WerFault.exe` 收集信息、可选生成 dump 并上报微软（企业可用 Corporate WER 拦截）。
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
- 任务管理器 → 右键进程 → "创建转储文件" 也可生成 full dump。分析见 [工具与调试](20-tools-debugging.md)（WinDbg `!analyze -v`）。

区别：Linux core dump 由内核在信号默认动作中写出（ELF core），Windows 用户态 dump 由**用户态组件**（WER/dbghelp）从外部读取目标进程内存生成，格式是 minidump（`.dmp`）。

## Bugcheck（蓝屏）vs kernel panic

- 内核或驱动检测到不可恢复状态时调用 `KeBugCheckEx(code, p1, p2, p3, p4)` → 冻结其他 CPU → 显示蓝屏（Windows 11 部分版本改为黑屏）→ 写 dump → 重启。
- **Linux 有 oops（杀掉当前任务、内核继续运行，除非 `panic_on_oops`）**；Windows 没有 oops 这种 "带伤继续" 的模式：内核态未处理异常 = 直接 bugcheck。
- 常见 stop code：`0x0A IRQL_NOT_LESS_OR_EQUAL`、`0xD1 DRIVER_IRQL_NOT_LESS_OR_EQUAL`（成因见 [IRQL](12-kernel-mechanisms.md#irqlwindows-最核心的概念之一)）、`0x50 PAGE_FAULT_IN_NONPAGED_AREA`、`0x3B SYSTEM_SERVICE_EXCEPTION`、`0x7E SYSTEM_THREAD_EXCEPTION_NOT_HANDLED`、`0x133 DPC_WATCHDOG_VIOLATION`（见 [DPC](12-kernel-mechanisms.md#dpc--softirqtasklet)）、`0x139 KERNEL_SECURITY_CHECK_FAILURE`、`0x109 CRITICAL_STRUCTURE_CORRUPTION`（PatchGuard 检测到内核被篡改）、`0xEF CRITICAL_PROCESS_DIED`（如 csrss/smss 退出）。
- 内存转储配置：`HKLM\SYSTEM\CurrentControlSet\Control\CrashControl`（`CrashDumpEnabled`：1 complete、2 kernel、3 small、7 automatic（默认）；另有 Active memory dump）。输出 `%SystemRoot%\MEMORY.DMP` 与 `%SystemRoot%\Minidump\*.dmp`。

| | Linux kdump | Windows crash dump |
|---|---|---|
| 写 dump 的代码 | 预留内存中的第二个内核（kexec crash kernel）+ 用户态 makedumpfile | 崩溃的内核自身，经由 `crashdmp.sys` + 专用 "dump mode" 存储驱动栈（启动时就预先准备好、与正常 I/O 路径隔离） |
| 写到哪 | 任意（本地、NFS、ssh） | 页面文件（或 dedicated dump file），下次启动时 smss/WerKernel 提取为 `MEMORY.DMP` |
| 过滤 | makedumpfile `-d` 级别 | 类型（small/kernel/complete/active） |
| 分析 | `crash` + vmlinux debuginfo | WinDbg + 微软公共符号服务器（无需自备 debuginfo） |
| 不崩溃的在线 dump | `/proc/kcore`、`crash` live | Live kernel dump（任务管理器 "创建实时内核内存转储文件"、`LiveKd`、WinDbg 本地内核调试） |
| 强制崩溃 | `echo c > /proc/sysrq-trigger` | `CrashOnCtrlScroll` 注册表 + 右 Ctrl+ScrollLock×2、`NotMyFault`、`.crash`（调试器） |

**Kernel Patch Protection（PatchGuard）**：x64 内核定期校验关键结构（SSDT、IDT、GDT、内核代码、关键 MSR），被修改即 bugcheck 0x109。这就是为什么 Windows 上不能像 Linux 早期 rootkit/安全软件那样 hook syscall 表，安全产品只能用官方回调（`PsSetCreateProcessNotifyRoutineEx`、`ObRegisterCallbacks`、`CmRegisterCallbackEx`、minifilter、WFP）。启用 HVCI 后部分保护改由 hypervisor 强制（HyperGuard），见 [虚拟化与容器](18-virtualization-containers.md)。

## Windows Update 与组件服务（简述）

应用级安装（MSI/MSIX/winget）见 [目录布局与软件部署](19-layout-deployment.md)。

- **CBS**（Component Based Servicing）+ `TrustedInstaller.exe`（Windows Modules Installer 服务）负责安装/卸载系统组件与更新 ≈ dpkg/rpm 的事务层。
- **WinSxS**（`C:\Windows\WinSxS`）：组件存储，保存所有系统组件的各版本；`System32` 中的文件大多是到 WinSxS 的**硬链接**，所以 Explorer 显示的 WinSxS 大小严重高估。清理：`DISM /Online /Cleanup-Image /StartComponentCleanup`；分析：`DISM /Online /Cleanup-Image /AnalyzeComponentStore`。
- 修复：`sfc /scannow`（按组件存储校验系统文件 ≈ `rpm -Va`/`debsums` + 修复）、`DISM /Online /Cleanup-Image /RestoreHealth`（从 Windows Update 修复组件存储本身）。
- **为什么 Windows 更新总要重启**：Windows 上正被作为 image 映射的 exe/DLL 不能被删除或覆盖写（文件系统发现存在 image section 会拒绝；不过通常允许重命名），而 Linux 可以 unlink 旧文件、放入新文件，旧进程继续用旧 inode。Windows 只能用 `MoveFileEx(..., MOVEFILE_DELAY_UNTIL_REBOOT)`（写入 `PendingFileRenameOperations`，由 smss 在下次启动早期执行）或在 "更新中，请勿关机" 阶段由 CBS 完成 pending 操作。（POSIX 删除语义 `FILE_DISPOSITION_POSIX_SEMANTICS` 在 Windows 10 1709+ 的 NTFS 上部分缓解了这个问题，见 [文件系统与缓存](08-filesystem-cache.md)。）
- Hotpatch（Windows Server 2022 Azure Edition、Windows 11 企业版部分场景）可在不重启的情况下打部分补丁 ≈ livepatch/kpatch。
- 日志：`%SystemRoot%\Logs\CBS\CBS.log`、`Get-WindowsUpdateLog`（把 ETW 日志转为文本）。


## 机制总览对照表

| 机制 | Linux | Windows | 观察工具 |
|---|---|---|---|
| 服务管理 | systemd | SCM | `sc`、`Get-Service`、`tasklist /svc` |
| 定时任务 | cron、systemd timer | Task Scheduler | `schtasks`、`Get-ScheduledTask` |
| 日志 | journald、syslog | Event Log | `Get-WinEvent`、`wevtutil` |
| 追踪 | perf、ftrace、eBPF | ETW（+ DTrace） | WPR/WPA、xperf、logman、PerfView |
| 用户态崩溃 | core dump | WER + minidump | ProcDump、LocalDumps |
| 内核崩溃 | oops/panic + kdump | bugcheck + crash dump | WinDbg `!analyze -v` |
| 包/组件管理 | dpkg/rpm | CBS/WinSxS | DISM、sfc |

## 延伸阅读

- Windows Internals 7th Part 2, Ch.10 Management, diagnostics, and tracing（services、Task Scheduler、ETW、Event Log、WER、DTrace）
- Windows Internals 7th Part 2, Ch.8 System mechanisms（exception dispatching → WER、Kernel Patch Protection）
- Windows Internals 7th Part 2, Ch.12 Startup and shutdown（crash dump 生成；启动/关机流程见 [01 章](01-architecture.md#启动与关机)）
- Windows Internals 7th Part 2, Ch.9 Virtualization technologies（HyperGuard、Secure Kernel，见 [18-virtualization-containers.md](18-virtualization-containers.md)）
- 本书相关章节：[架构](01-architecture.md)、[内核机制](12-kernel-mechanisms.md)、[安全](11-security.md)、[文件系统与缓存](08-filesystem-cache.md)、[目录布局与软件部署](19-layout-deployment.md)、[COM/RPC/WMI](16-com-rpc-wmi.md)、[工具与调试](20-tools-debugging.md)
