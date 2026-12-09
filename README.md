# Windows 机制速通 for Linux 开发者

面向已经熟悉 Linux 系统编程（系统调用、fork/exec、futex、epoll/io_uring、`/proc` `/sys`、VFS/page cache、namespace/cgroup、网络协议栈、perf/strace/gdb）的人，用 Linux 的概念当坐标系，快速建立对 Windows NT 内核与 Win32 系统编程的心智模型。

主要参考：

- *Windows Internals, 7th Edition, Part 1 & Part 2*（Yosifovich, Ionescu, Russinovich, Solomon / Allievi et al.）
- *Windows 10 System Programming, Part 1*（Pavel Yosifovich）
- 以及作者自身知识补充（尤其是网络、COM、IoRing 等书中覆盖较少的部分）

## 目录

| # | 章节 | 一句话 |
|---|------|--------|
| 01 | [整体架构](01-architecture.md) | 内核 / Executive / HAL、ntdll 与 Native API、syscall 路径、系统进程、启动 |
| 02 | [对象、句柄与注册表](02-objects-handles-registry.md) | “一切皆对象”、HANDLE vs fd、对象命名空间、注册表、`/proc` `/sys` 的替代 |
| 03 | [进程、线程、Job、Fiber](03-process-thread.md) | 没有 fork、没有信号、DLL 加载器、调度、Job ≈ cgroup、Fiber |
| 04 | [同步与 IPC](04-sync-ipc.md) | SRWLock / WaitOnAddress ≈ futex、可等待对象、管道、共享内存、ALPC |
| 05 | [内存管理](05-memory.md) | Reserve/Commit、没有 overcommit、工作集、Section ≈ mmap、堆 |
| 06 | [I/O 系统与异步 I/O](06-io.md) | IRP、驱动栈、Overlapped、IOCP、线程池、IoRing vs epoll/io_uring |
| 07 | [文件系统与缓存](07-filesystem-cache.md) | 路径语法、共享模式、NTFS、Reparse Point、Cache Manager |
| 08 | [网络](08-networking.md) | Winsock → AFD → tcpip.sys → NDIS、AcceptEx、RIO、WFP |
| 09 | [安全模型](09-security.md) | Token、SID、ACL、特权、UAC、完整性级别、AppContainer |
| 10 | [系统机制](10-system-mechanisms.md) | IRQL/DPC/APC、SEH、服务、ETW、崩溃转储 |
| 11 | [COM / RPC / WMI](11-com-rpc-wmi.md) | IUnknown、Apartment、DCOM、WinRT、WMI/WQL |
| 12 | [虚拟化与容器](12-virtualization-containers.md) | Hyper-V、VBS、Windows 容器、WSL1/WSL2 |
| 13 | [工具与调试](13-tools-debugging.md) | strace/gdb/perf 的对应物、WinDbg、PE、编程上手须知 |

## 推荐阅读顺序

- **最快路径**：01 → 02 → 03 → 06 → 13，读完就能写/调试常见的 Win32 程序。
- **做服务端 / 高性能 I/O**：01 → 02 → 04 → 06 → 08 → 07。
- **做安全 / 逆向**：01 → 02 → 03 → 09 → 10 → 13。

## 最重要的几条思维转换

1. **一切皆对象，而不是一切皆文件。** 进程、线程、事件、Section、Token 都是内核对象，通过 `HANDLE` 访问；访问权限在打开时就确定，并记录在句柄里。
2. **稳定 ABI 在 DLL 层，而不在 syscall 层。** syscall 编号每个版本都会变；稳定接口是 `kernel32`/`kernelbase`/`ntdll` 导出的函数。
3. **没有 fork，也没有信号。** 用 `CreateProcess` 创建进程；异步通知靠 APC、事件和控制台控制处理器；同步异常靠 SEH。
4. **I/O 天生是异步的（proactor）。** 内核里一切 I/O 都是 IRP；推荐的高性能模型是“提交 → 完成通知”（IOCP），不是“就绪 → 再读”（epoll）。
5. **没有 overcommit。** `commit` 就是承诺，内存不够时分配直接失败，不会有 OOM killer 事后收拾。
6. **配置在注册表里，观测靠 API/ETW/WMI。** 没有 `/proc` 那样可以直接 `cat` 的文本文件系统。
