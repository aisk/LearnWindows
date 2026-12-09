# Windows 机制速通 for Linux 开发者

面向已经熟悉 Linux 系统编程（系统调用、fork/exec、futex、epoll/io_uring、`/proc` `/sys`、VFS/page cache、namespace/cgroup、网络协议栈、perf/strace/gdb）的人，用 Linux 的概念当坐标系，快速建立对 Windows NT 内核与 Win32 系统编程的心智模型。

主要参考：

- *Windows Internals, 7th Edition, Part 1 & Part 2*（Yosifovich, Ionescu, Russinovich, Solomon / Allievi et al.）
- *Windows 10 System Programming, Part 1*（Pavel Yosifovich）
- 以及作者自身知识补充（尤其是网络、COM、IoRing 等书中覆盖较少的部分）

## 目录

### 一、基础

| # | 章节 | 一句话 |
|---|------|--------|
| 01 | [整体架构](01-architecture.md) | 内核 / Executive / HAL、ntdll 与 Native API、syscall 路径、系统进程、启动与关机 |
| 02 | [Win32 API 约定与编程须知](02-api-conventions.md) | 类型别名、匈牙利命名、A/W 与 Ex 后缀、SAL、错误码家族、工具链与 UTF-16 |
| 03 | [对象、句柄与注册表](03-objects-handles-registry.md) | “一切皆对象”、HANDLE vs fd、对象命名空间、注册表、`/proc` `/sys` 的替代 |

### 二、核心子系统

| # | 章节 | 一句话 |
|---|------|--------|
| 04 | [进程、线程、Job、Fiber](04-process-thread.md) | 没有 fork、没有信号、DLL 加载器、调度、Job ≈ cgroup、Fiber |
| 05 | [同步与 IPC](05-sync-ipc.md) | SRWLock / WaitOnAddress ≈ futex、可等待对象、管道、共享内存、ALPC |
| 06 | [内存管理](06-memory.md) | Reserve/Commit、没有 overcommit、工作集、Section ≈ mmap、堆 |
| 07 | [I/O 系统与异步 I/O](07-io.md) | IRP、驱动栈、Overlapped、IOCP、线程池、IoRing vs epoll/io_uring |
| 08 | [文件系统与缓存](08-filesystem-cache.md) | 路径语法、共享模式、NTFS、Reparse Point、Cache Manager |
| 09 | [存储栈](09-storage-stack.md) | 卷/分区/磁盘/storport vs block layer、VSS、BitLocker、VHDX |
| 10 | [网络](10-networking.md) | Winsock → AFD → tcpip.sys → NDIS、AcceptEx、RIO、WFP |
| 11 | [安全模型](11-security.md) | Token、SID、ACL、特权、UAC、完整性级别、AppContainer |
| 12 | [内核机制](12-kernel-mechanisms.md) | IRQL、DPC/APC、计时器、内核锁、SEH、WNF |

### 三、用户态框架与运维

| # | 章节 | 一句话 |
|---|------|--------|
| 13 | [服务、日志与诊断](13-services-diagnostics.md) | SCM vs systemd、任务计划、ETW/事件日志、WER 与崩溃转储、蓝屏 |
| 14 | [控制台与终端](14-console-terminal.md) | conhost、ConPTY ≈ pty、Console API vs termios、Ctrl+C 传播 |
| 15 | [GUI 子系统：win32k 与消息循环](15-gui-win32k.md) | 窗口属于线程、消息队列、SendMessage/PostMessage、DWM |
| 16 | [COM / RPC / WMI](16-com-rpc-wmi.md) | IUnknown、Apartment、DCOM、WinRT、WMI/WQL |

### 四、平台与环境

| # | 章节 | 一句话 |
|---|------|--------|
| 17 | [多架构：x86 / x64 / ARM64 与兼容层](17-architectures.md) | WOW64、ARM64 平台与 ABI、弱内存模型、x64 仿真、ARM64EC/ARM64X |
| 18 | [虚拟化与容器](18-virtualization-containers.md) | Hyper-V、VBS、Windows 容器、WSL1/WSL2 |
| 19 | [目录布局与软件部署](19-layout-deployment.md) | Windows 版 FHS、Known Folders、环境变量、MSI/MSIX/winget、运行库 |
| 20 | [工具与调试速查](20-tools-debugging.md) | strace/gdb/perf 的对应物、WinDbg、PE、符号、Sysinternals |

## 全景图

括号里是对应章节：

```mermaid
flowchart TB
    subgraph UM["用户态"]
        App["应用 / 服务 / 控制台 / GUI / COM<br/>04 进程线程 · 13 服务 · 14 控制台 · 15 GUI · 16 COM"]
        Win32["Win32 API: kernel32 / kernelbase / ws2_32 ...<br/>02 API 约定 · 05 同步 IPC · 10 网络"]
        Ntdll["ntdll.dll: Native API、加载器、堆、线程池<br/>01 架构"]
    end
    subgraph KM["内核态 ntoskrnl"]
        Ob["Object Manager、句柄、注册表<br/>03"]
        Mm["内存管理器<br/>06"]
        Io["I/O 管理器、驱动栈、Cache Manager、NTFS、存储栈<br/>07 · 08 · 09"]
        Se["安全引用监视器: Token、ACL<br/>11"]
        Ke["Kernel: 调度、IRQL、DPC/APC、ETW<br/>04 · 12 · 13"]
    end
    Hv["Hyper-V、VBS、容器、WSL<br/>18；多架构 17"]
    App --> Win32 --> Ntdll -->|"syscall"| Ob
    Ob --> Mm
    Ob --> Io
    Ob --> Se
    Ob --> Ke
    KM -.-> Hv
```

工具与调试贯穿所有层，见 [20 章](20-tools-debugging.md)；目录布局与部署见 [19 章](19-layout-deployment.md)。

## 推荐阅读顺序

- **最快路径**：01 → 02 → 03 → 04 → 07 → 20，读完就能写/调试常见的 Win32 程序。
- **做服务端 / 高性能 I/O**：01 → 02 → 03 → 05 → 07 → 10 → 08。
- **做安全 / 逆向**：01 → 02 → 03 → 04 → 11 → 12 → 17 → 20。
- **运维 / 部署**：01 → 19 → 13 → 09 → 08 → 14。

## 最重要的几条思维转换

1. **一切皆对象，而不是一切皆文件。** 进程、线程、事件、Section、Token 都是内核对象，通过 `HANDLE` 访问；访问权限在打开时就确定，并记录在句柄里。
2. **稳定 ABI 在 DLL 层，而不在 syscall 层。** syscall 编号每个版本都会变；稳定接口是 `kernel32`/`kernelbase` 等 DLL 导出的文档化 Win32 函数；`ntdll` 的 Native API 实际上很少变，但大多未文档化、不作保证。
3. **没有 fork，也没有信号。** 用 `CreateProcess` 创建进程；异步通知靠 APC、事件和控制台控制处理器；同步异常靠 SEH。
4. **I/O 天生是异步的（proactor）。** 内核里一切 I/O 都是 IRP；推荐的高性能模型是“提交 → 完成通知”（IOCP），不是“就绪 → 再读”（epoll）。
5. **没有 overcommit。** `commit` 就是承诺，内存不够时分配直接失败，不会有 OOM killer 事后收拾。
6. **配置在注册表里，观测靠 API/ETW/WMI。** 没有 `/proc` 那样可以直接 `cat` 的文本文件系统。
