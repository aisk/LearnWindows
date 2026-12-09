# 02 对象、句柄与注册表

Linux 说"一切皆文件"，Windows 说"一切皆对象"。本章讲 Object Manager、HANDLE 与 fd 的异同、对象命名空间，以及取代 `/etc`、`/proc`、`/sys` 的注册表和各种查询接口。

## 一切皆对象 vs 一切皆文件

Linux 把内核资源都包装成 `struct file`（socket、eventfd、timerfd、pidfd、epoll……），统一的操作是 `read`/`write`/`ioctl`/`poll`/`close`，统一的命名空间是 VFS 路径。

Windows 由执行体的 **Object Manager**（`Ob*`）统一管理内核资源。进程、线程、文件、事件、互斥体、信号量、section（内存映射）、注册表键、令牌、Job、ALPC 端口、定时器、I/O 完成端口……都是对象。统一的部分是：

- 命名（对象命名空间，独立于文件系统）
- 安全（每个对象有安全描述符，打开时做访问检查）
- 生命周期（引用计数 + 句柄计数）
- 句柄（每进程句柄表）
- 等待（许多对象是 dispatcher 对象，可以 `WaitForSingleObject`，见 [04 章](04-sync-ipc.md)）

**不**统一的部分是操作：没有一个"对所有对象都能 `read`"的接口。事件用 `SetEvent`，进程用 `TerminateProcess`，文件用 `ReadFile`。这与 Linux 正好相反：Linux 的统一点是 I/O 操作，Windows 的统一点是命名/安全/生命周期。

| 维度 | Linux | Windows |
|---|---|---|
| 统一抽象 | `struct file` + `file_operations` | 对象头 (`OBJECT_HEADER`) + 对象类型 (`OBJECT_TYPE`) |
| 统一命名空间 | VFS（挂载在 `/`） | 对象管理器命名空间（根 `\`），文件系统只是其中 `\Device\HarddiskVolumeN` 下的一个"子树" |
| 统一操作 | read/write/poll/ioctl/close | close/duplicate/wait/查询/设置安全 |
| 权限检查 | 路径解析时 + 部分 ioctl 时检查 | **打开时**一次性检查，结果（granted access mask）存在句柄里 |
| 匿名对象 | `eventfd()` 等返回 fd | `CreateEvent(NULL, ..., NULL)` 名字为 NULL |

## 对象类型

查看系统中所有对象类型：WinObj 的 `\ObjectTypes` 目录，或 WinDbg `!object \ObjectTypes`。Windows 10/11 上大约 70 个（随版本增减）。常见的：

| 对象类型 | 创建 API | Linux 近似 |
|---|---|---|
| Process / Thread | `CreateProcess` / `CreateThread` | pidfd、task |
| Job | `CreateJobObject` | cgroup |
| File | `CreateFile` | 普通 fd（文件、设备、管道、socket 底层也是 File 对象：AFD 驱动） |
| Section | `CreateFileMapping` | `mmap` 的映射对象 / memfd |
| Event | `CreateEvent` | eventfd |
| Mutant (Mutex) | `CreateMutex` | robust pthread mutex（进程共享） |
| Semaphore | `CreateSemaphore` | POSIX 命名信号量 |
| Timer (WaitableTimer) | `CreateWaitableTimer` | timerfd |
| IoCompletion | `CreateIoCompletionPort` | epoll fd / io_uring 实例 |
| Key | `RegCreateKeyEx` | sysctl/配置文件（注册表键是对象） |
| Token | `OpenProcessToken` | 进程的 `cred` |
| ALPC Port | （Native API） | UNIX domain socket |
| SymbolicLink / Directory | `NtCreateSymbolicLinkObject` / `NtCreateDirectoryObject` | 对象命名空间里的符号链接/目录 |
| Desktop / WindowStation | `CreateDesktop` / `CreateWindowStation` | 无 |

对象体（如 `EPROCESS`、`KEVENT`、`FILE_OBJECT`）前面是 `OBJECT_HEADER`，记录类型索引、PointerCount、HandleCount、安全描述符指针、可选头（名字、配额等）。WinDbg：

```
kd> !object \BaseNamedObjects        ; 查看目录对象
kd> !process 0 0 notepad.exe         ; 找到 EPROCESS
kd> !handle 0 3 <EPROCESS>           ; 列出该进程所有句柄
kd> dt nt!_OBJECT_HEADER
```

## 三类"对象"：内核对象、USER 对象、GDI 对象

Windows 文档中"对象"一词指三种不同东西，HANDLE 的语义各不相同：

| 类别 | 例子 | 管理者 | 句柄作用域 | 关闭 |
|---|---|---|---|---|
| 内核对象 | 进程、文件、事件、section | Object Manager | **每进程**句柄表，跨进程需 duplicate/继承 | `CloseHandle` |
| USER 对象 | 窗口 (`HWND`)、菜单、钩子、光标 | win32k | **会话内全局**：一个 HWND 值在同会话所有进程有效 | `DestroyWindow` 等 |
| GDI 对象 | 位图、画刷、字体、DC (`HDC`) | win32k | 每进程 | `DeleteObject` / `ReleaseDC` |

USER/GDI 对象不走 Object Manager，没有安全描述符，有每进程配额（默认 10000，可在注册表 `GDIProcessHandleQuota`/`USERProcessHandleQuota` 调整）。Task Manager 详细信息页可加列"GDI 对象"/"USER 对象"排查泄漏。本章以下只讨论内核对象。

## HANDLE vs fd

### 基本对比

| | Linux fd | Windows HANDLE |
|---|---|---|
| 类型 | `int` | `void*`（实际是句柄表索引，值是 4 的倍数） |
| 分配 | 最小可用数字（POSIX 要求） | 不保证；不要假设顺序 |
| 无效值 | `-1` | **两种**：`CreateFile` 失败返回 `INVALID_HANDLE_VALUE` (-1)，大多数 `Create*`/`Open*` 失败返回 `NULL` |
| 伪句柄 | — | `GetCurrentProcess()` = -1，`GetCurrentThread()` = -2，无需关闭 |
| 存储位置 | 每进程 `files_struct` → `struct file*` | 每进程句柄表（三级表），表项 = 对象指针 + granted access + 属性位 |
| 权限 | 主要是 `O_RDONLY/O_WRONLY` 等 open flags | **access mask**（32 位：通用权限、标准权限、对象特定权限） |
| 关闭 | `close` | `CloseHandle`（非内核对象有各自的关闭函数） |
| 跨进程传递 | `SCM_RIGHTS`、`pidfd_getfd`、fork 继承 | 继承、`DuplicateHandle`、按名字打开 |
| 进程退出 | 自动关闭 | 自动关闭 |
| 上限 | `RLIMIT_NOFILE` | 每进程约 16M（2^24）个句柄 |

### Access mask：打开时一次性授权

```c
// Ask only for what you need. Access check happens HERE, once.
HANDLE hProc = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, pid);
if (!hProc) {
    printf("OpenProcess failed: %lu\n", GetLastError()); // e.g. 5 = ERROR_ACCESS_DENIED
    return 1;
}
DWORD exitCode;
GetExitCodeProcess(hProc, &exitCode);       // OK: needs QUERY_(LIMITED_)INFORMATION
TerminateProcess(hProc, 1);                 // FAILS with ERROR_ACCESS_DENIED:
                                            // handle lacks PROCESS_TERMINATE
CloseHandle(hProc);
```

- 之后每次通过句柄操作时，内核只比较"所需权限 ⊆ 句柄中的 granted access"，不再查 ACL。这与 Linux fd 打开后权限固定的语义相似，但粒度细得多（如进程句柄有 `PROCESS_VM_READ`、`PROCESS_CREATE_THREAD`、`PROCESS_DUP_HANDLE` 等十几位）。
- 改对象 ACL 不影响已打开的句柄（Linux 同理，`chmod` 不影响已打开 fd）。
- 通用权限 `GENERIC_READ/WRITE/EXECUTE/ALL` 由每个对象类型的 GenericMapping 映射到具体位。
- `MAXIMUM_ALLOWED` 请求调用者能获得的所有权限，适合探测用。
- 习惯：永远只请求最小权限，否则在 UAC 受限令牌、受保护进程（PPL）面前会无谓失败。

### 句柄继承

Linux：fork 后子进程继承所有未设 `O_CLOEXEC`/`FD_CLOEXEC` 的 fd，且 fd 编号不变。
Windows：没有 fork；`CreateProcess(..., bInheritHandles=TRUE, ...)` 时，父进程中**被标记为可继承**的句柄会被复制到子进程句柄表的**相同数值**位置。默认是不可继承（相当于默认 `O_CLOEXEC`）。

```c
SECURITY_ATTRIBUTES sa = { sizeof(sa), NULL, TRUE };   // bInheritHandle = TRUE
HANDLE hRead, hWrite;
CreatePipe(&hRead, &hWrite, &sa, 0);
SetHandleInformation(hRead, HANDLE_FLAG_INHERIT, 0);   // keep read end private

// Better (Vista+): restrict inheritance to an explicit list, avoids leaking
// unrelated inheritable handles created concurrently by other threads.
SIZE_T size = 0;
InitializeProcThreadAttributeList(NULL, 1, 0, &size);
LPPROC_THREAD_ATTRIBUTE_LIST attrs = HeapAlloc(GetProcessHeap(), 0, size);
InitializeProcThreadAttributeList(attrs, 1, 0, &size);
UpdateProcThreadAttribute(attrs, 0, PROC_THREAD_ATTRIBUTE_HANDLE_LIST,
                          &hWrite, sizeof(hWrite), NULL, NULL);

STARTUPINFOEXW si = { 0 };
si.StartupInfo.cb = sizeof(si);
si.StartupInfo.dwFlags = STARTF_USESTDHANDLES;
si.StartupInfo.hStdOutput = hWrite;
si.StartupInfo.hStdError  = hWrite;
si.StartupInfo.hStdInput  = NULL;   // only handles in the list are inherited
si.lpAttributeList = attrs;

PROCESS_INFORMATION pi;
WCHAR cmd[] = L"cmd.exe /c dir";   // must be writable
BOOL ok = CreateProcessW(NULL, cmd, NULL, NULL, TRUE, EXTENDED_STARTUPINFO_PRESENT,
                         NULL, NULL, &si.StartupInfo, &pi);
CloseHandle(hWrite);   // parent must drop the write end, or ReadFile(hRead) never sees EOF
DeleteProcThreadAttributeList(attrs);
HeapFree(GetProcessHeap(), 0, attrs);
if (ok) { CloseHandle(pi.hThread); /* read hRead until EOF, then wait on pi.hProcess */ }
```

子进程怎么知道继承来的句柄值？Linux 里约定 fd 0/1/2 或用 `LISTEN_FDS` 环境变量；Windows 里只有标准句柄通过 `STARTUPINFO` 有约定位置，其他句柄值必须通过命令行参数、环境变量或其他 IPC 告诉子进程。

注意 `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` 里的句柄仍必须是可继承的。

### DuplicateHandle：跨进程传句柄

```c
// Copy hLocal (in our process) into hTargetProcess's handle table.
HANDLE hRemote;
DuplicateHandle(GetCurrentProcess(), hLocal,
                hTargetProcess,               // needs PROCESS_DUP_HANDLE
                &hRemote,                     // value valid ONLY in target process
                0, FALSE, DUPLICATE_SAME_ACCESS);
// Now send the numeric value hRemote to the target via any IPC.
```

| Linux | Windows |
|---|---|
| `SCM_RIGHTS`（发送方推送，通过 socket 传递，接收方 `recvmsg` 时得到新 fd） | `DuplicateHandle` 把句柄**直接塞进**目标进程（需要对目标有 `PROCESS_DUP_HANDLE`），然后另行告知数值 |
| `pidfd_getfd`（从对方拉取，需 ptrace 权限） | `DuplicateHandle(hSource, h, GetCurrentProcess(), ...)` 从对方拉取 |
| `dup`/`dup3` | `DuplicateHandle` 源和目标都是自身；可以同时**降低**访问权限 |
| — | `DUPLICATE_CLOSE_SOURCE`：可以关闭**别的进程**里的句柄（Process Explorer 的"Close Handle"就是这样做的） |

推送模型的一个坑：目标进程不知道有个新句柄出现了，若消息丢失就泄漏。另外，ALPC 消息也可以携带句柄（内部机制，类似 `SCM_RIGHTS`）。

### 引用计数与对象生命周期

每个对象有两个计数：

- **HandleCount**：打开的句柄数。归零时对象从命名空间移除（命名对象变得不可再按名字打开），并调用类型的 close 回调（如文件对象发 `IRP_MJ_CLEANUP`）。
- **PointerCount**（引用计数）：句柄数 + 内核组件通过 `ObReferenceObject*` 持有的引用。归零时才真正释放内存（文件对象此时发 `IRP_MJ_CLOSE`）。

所以"对进程调用 `CloseHandle` 之后进程还在"是正常的：句柄只是引用；进程退出后，只要还有人持有进程句柄，`EPROCESS` 就保留（可以读退出码），这相当于 Linux 的僵尸状态，但由"持有句柄的人"而非父进程来决定何时回收。Task Manager 中大量"幽灵 PID"往往是某个进程泄漏了进程句柄。

命名对象默认是**临时的**：最后一个句柄关闭就消失（Linux 的 `shm_open`/`sem_open` 对象会一直留在 `/dev/shm` 直到 `unlink`，这里不同）。内核驱动可以用 `OBJ_PERMANENT` 创建永久对象。

### 观察句柄

- Process Explorer：下方面板 Handles 视图；Find → Find Handle or DLL（按名字搜谁打开了某文件，相当于 `lsof`/`fuser`）。
- Sysinternals `handle.exe`：`handle -p 1234`、`handle C:\foo.txt`、`handle -s`（按类型统计）。
- WinDbg：`!handle`（用户态）、`!handle 0 3 <EPROCESS>`（内核态）、`!object <addr>`。
- PowerShell：`(Get-Process x).HandleCount`。
- 泄漏检测：Application Verifier 的 Handles 检查；WinDbg `!htrace -enable` 记录句柄打开/关闭栈。

## 对象命名空间

对象管理器维护一个独立于文件系统的层次命名空间，根是 `\`。用 Sysinternals **WinObj** 浏览（以管理员运行才能看到更多目录）。

```mermaid
flowchart LR
    Root["\ 根目录"]
    Root --> Dev["Device<br/>HarddiskVolume3、Tcp、Afd、NamedPipe、Null ..."]
    Root --> Drv["Driver、FileSystem<br/>驱动对象"]
    Root --> Glob["GLOBAL??<br/>全局 DOS 设备符号链接<br/>C: → \Device\HarddiskVolume3、PhysicalDrive0、COM1、NUL<br/>Global → \GLOBAL??"]
    Root --> QQ["?? 伪目录<br/>先查登录会话本地 DosDevices，再回落到 GLOBAL??"]
    Root --> BNO["BaseNamedObjects<br/>会话 0 / Global 的命名对象"]
    Root --> Sess["Sessions"]
    Sess --> S1["1\BaseNamedObjects<br/>会话 1 的 Local 命名对象"]
    Sess --> Luid["0\DosDevices\LUID<br/>每个登录会话的盘符，如 net use 映射"]
    Root --> KD["KnownDlls<br/>预映射的系统 DLL section"]
    Root --> OT["ObjectTypes<br/>所有对象类型"]
    Root --> RPC["RPC Control<br/>ALPC 端口"]
    Root --> KO["Callback、KernelObjects<br/>回调对象、LowMemoryCondition 等"]
    Root --> Reg["REGISTRY<br/>Key 对象根，交给配置管理器解析"]
```

### 盘符只是符号链接

`C:\Windows\notepad.exe` 的解析过程：

1. Win32 层（ntdll 的 `RtlDosPathNameToNtPathName_U`）把 DOS 路径转为 NT 路径：`\??\C:\Windows\notepad.exe`。
2. 对象管理器解析 `\??` → 先查当前登录会话的 DosDevices 目录，再查 `\GLOBAL??`。
3. `C:` 是一个 SymbolicLink 对象，指向 `\Device\HarddiskVolume3`。
4. `\Device\HarddiskVolume3` 是设备对象，其类型有 **parse 过程**；对象管理器把剩余路径 `\Windows\notepad.exe` 交给 I/O 管理器 → 卷上挂载的文件系统驱动 (NTFS) 继续解析。

```mermaid
flowchart LR
    W["C:\Windows\notepad.exe"] -->|"ntdll 转换"| N["\??\C:\Windows\notepad.exe"]
    N -->|"Ob 解析 ??"| L["符号链接 C:<br/>→ \Device\HarddiskVolume3"]
    L --> D["设备对象<br/>类型带 parse 过程"]
    D -->|"剩余路径 \Windows\notepad.exe"| IO["I/O 管理器"]
    IO --> FS["NTFS 驱动继续解析"]
```

所以"盘符"大致相当于 Linux 中 `/dev/sda3` 与挂载点合二为一的符号链接。`subst X: C:\some\dir`、`DefineDosDevice` 就是在会话本地 DosDevices 中创建符号链接。用户态访问设备：`\\.\PhysicalDrive0`、`\\.\C:`、`\\.\pipe\name`（`\\.\` 映射到 `\??\`）。前缀 `\\?\` 则告诉 Win32 层不做路径规范化（并绕过 `MAX_PATH`），直接映射到 `\??\`。

| Linux | Windows |
|---|---|
| `/dev/sda`、`/dev/null` | `\Device\Harddisk0\DR0`、`\Device\Null`（Win32: `\\.\PhysicalDrive0`、`NUL`；磁盘栈见 [存储栈](16-storage-stack.md)） |
| `mount /dev/sda3 /mnt` | 卷挂载由挂载管理器分配盘符 (`\GLOBAL??\X:`) 或 NTFS 挂载点（reparse point） |
| `/dev/disk/by-uuid/...` | `\GLOBAL??\Volume{GUID}` |
| `/dev/shm/name` | `\Sessions\N\BaseNamedObjects\name`（section 对象） |
| `/run/user/<uid>` | `\Sessions\N\...` 与 `\Sessions\0\DosDevices\<LUID>` |
| abstract UNIX socket 名字 | `\RPC Control\name`（ALPC 端口） |

可以用 `NtQueryDirectoryObject`、`NtQuerySymbolicLinkObject` 编程枚举（未完整文档化），或 Win32 的 `QueryDosDevice`：

```c
WCHAR target[MAX_PATH];
QueryDosDeviceW(L"C:", target, MAX_PATH);   // -> L"\\Device\\HarddiskVolume3"
```

### 命名对象与 Global\ / Local\

```c
// Same name in two processes -> same kernel object (if access check passes).
HANDLE h = CreateEventW(NULL, TRUE, FALSE, L"Local\\MyApp.Ready");
if (h && GetLastError() == ERROR_ALREADY_EXISTS) {
    // Opened the existing object instead of creating; creation params ignored.
}
// Another process:
HANDLE h2 = OpenEventW(SYNCHRONIZE | EVENT_MODIFY_STATE, FALSE, L"Local\\MyApp.Ready");
```

- 不带前缀或带 `Local\`：放在**当前会话**的 `\Sessions\N\BaseNamedObjects`（会话 0 的就是 `\BaseNamedObjects`）。
- `Global\`：放在 `\BaseNamedObjects`，跨会话可见。服务（会话 0）与用户进程（会话 1+）通信必须用 `Global\`，且在非会话 0 中**创建** `Global\` 下的 section 需要 `SeCreateGlobalPrivilege`（普通用户默认没有，打开已存在的则可以）。
- 所有命名的内核对象类型共享同一个目录，名字冲突时会得到 `ERROR_INVALID_HANDLE`（例如已有同名 mutex 而你要创建 event）。
- AppContainer（UWP/沙箱）进程有自己的 `\Sessions\N\AppContainerNamedObjects\<SID>` 目录。
- 经典用法："单实例应用"用命名 mutex 检测，`CreateMutex` 后检查 `ERROR_ALREADY_EXISTS`。

**名字抢占（squatting）问题**：恶意进程可以先创建同名对象（且设置宽松或刁钻的 DACL）。缓解：
- 创建时给显式安全描述符；
- 使用**私有命名空间**（Vista+）：`CreateBoundaryDescriptor` + `AddSIDToBoundaryDescriptor` + `CreatePrivateNamespace` / `OpenPrivateNamespace`，名字只在满足边界描述符（如必须属于某个 SID/完整性级别）的进程间可见，并且这个命名空间在 WinObj 中不可见；
- 或者干脆不用名字：用匿名对象 + 继承/`DuplicateHandle`。

Linux 对比：POSIX 命名 IPC (`sem_open`、`shm_open`) 是文件系统中的文件，靠文件权限和 mount namespace 隔离；Windows 靠对象的 DACL + 会话/AppContainer/Silo 目录隔离。

## 注册表：/etc + /proc/sys + sysfs 的替代品

注册表是由**配置管理器**（`Cm*`，内核组件）实现的层次化键值数据库。Linux 上散落在 `/etc/*.conf`、`/proc/sys`、sysfs、`~/.config`、dconf/gsettings 里的东西，在 Windows 上大多集中在这里。

### 结构

- **键 (key)**：类似目录，是 Key 对象，有安全描述符，可以打开得到 `HKEY`。
- **值 (value)**：键下的名-值对。每个键有一个无名的"默认值"。
- **值类型**：

| 类型 | 含义 |
|---|---|
| `REG_SZ` | UTF-16 字符串 |
| `REG_EXPAND_SZ` | 含 `%VAR%` 的字符串，读取时可展开 |
| `REG_MULTI_SZ` | 字符串数组（以双 NUL 结尾） |
| `REG_DWORD` / `REG_QWORD` | 32/64 位整数 |
| `REG_BINARY` | 任意字节 |
| `REG_LINK` | 符号链接（指向另一个键，内部使用） |
| `REG_NONE` | 无类型 |

### 根键与 hive

| 根键 | 实际位置 | 内容 | Linux 类比 |
|---|---|---|---|
| `HKEY_LOCAL_MACHINE` (HKLM) | `\REGISTRY\MACHINE` | 全机配置 | `/etc`、`/proc/sys`、sysfs 设置 |
| `HKLM\SYSTEM` | hive 文件 `SYSTEM` | 启动所需：服务/驱动配置 (`CurrentControlSet\Services`)、设备、控制参数 | `/etc/systemd`、`/etc/modprobe.d`、内核参数 |
| `HKLM\SOFTWARE` | `SOFTWARE` | 软件全局配置 | `/etc/<app>` |
| `HKLM\SAM`、`HKLM\SECURITY` | `SAM`、`SECURITY` | 本地账户与密码哈希、LSA 机密（只有 SYSTEM 可读） | `/etc/shadow` |
| `HKLM\HARDWARE` | 无文件（**易失**，每次启动重建） | 启动时检测到的硬件 | sysfs |
| `HKLM\BCD00000000` | BCD 存储 | 启动配置 | `grub.cfg` |
| `HKEY_USERS` (HKU) | `\REGISTRY\USER` | 所有已加载用户配置，按 SID | 所有 `/home/*` |
| `HKEY_CURRENT_USER` (HKCU) | `HKU\<当前用户 SID>` 的链接 | 当前用户配置，hive 为 `%USERPROFILE%\NTUSER.DAT` | `~/.config`、dotfiles |
| `HKEY_CLASSES_ROOT` (HKCR) | `HKLM\SOFTWARE\Classes` 与 `HKCU\Software\Classes` 的合并视图（HKCU 优先） | 文件关联、COM 类注册 | `/usr/share/applications`、MIME 数据库 |
| `HKEY_CURRENT_CONFIG` | `HKLM\SYSTEM\CurrentControlSet\Hardware Profiles\Current` 的链接 | 当前硬件配置 | — |
| `HKEY_PERFORMANCE_DATA` | 不存储，读取时动态生成 | 性能计数器（旧接口） | `/proc` 的"虚拟文件"思想 |

Hive 文件在磁盘上：

- `%SystemRoot%\System32\config\`：`SYSTEM`、`SOFTWARE`、`SAM`、`SECURITY`、`DEFAULT`（以及 `.LOG1/.LOG2` 事务日志）
- `%USERPROFILE%\NTUSER.DAT`（HKCU）
- `%LOCALAPPDATA%\Microsoft\Windows\UsrClass.dat`（HKCU\Software\Classes）
- 应用 hive：`RegLoadAppKey` 可以加载一个私有 hive 文件（不出现在全局命名空间中），UWP/MSIX 应用用这种机制。

hive 被系统独占打开，不能直接复制；备份用 `reg save HKLM\SYSTEM sys.hiv`，离线编辑用 `reg load HKLM\Offline D:\...\SYSTEM`。

`CurrentControlSet` 是指向 `ControlSet001` 之类的符号链接；历史上用于"最后一次正确配置"回滚。

### 实现要点

- **Hive 格式**：基于 4KB "bin" 和 cell 的自定义格式，内存中通过 cell index 访问。Windows 10 1803 起 hive 数据映射在 **Registry 最小进程**的用户态地址空间中（而不是内核分页池），所以 Task Manager 中 Registry 进程的内存≈注册表大小。
- **持久化**：写操作先写内存 + 日志（`.LOG1/.LOG2`，增量日志，类似 WAL），周期性/关机时 lazy flush 到主文件。崩溃后启动时重放日志。`RegFlushKey` 可强制刷盘（昂贵，一般不要调用）。
- **事务**：`RegCreateKeyTransacted` / `RegOpenKeyTransacted` + KTM（`CreateTransaction`、`CommitTransaction`）可以把多个注册表修改原子化。注意：同属 KTM 的 TxF（事务 NTFS）已被微软标记为弃用，事务注册表本身仍可用，但用的人不多。
- **虚拟化**（UAC 引入的兼容机制）：没有 manifest 的 32 位旧程序写 `HKLM\SOFTWARE` 被拒时，会被透明地重定向到 `HKCU\Software\Classes\VirtualStore\MACHINE\SOFTWARE`。类似的还有文件系统虚拟化。
- **WOW64 重定向**：32 位进程访问 `HKLM\SOFTWARE` 实际看到 `HKLM\SOFTWARE\WOW6432Node`；用 `KEY_WOW64_64KEY` / `KEY_WOW64_32KEY` 显式选择视图（和 `System32`/`SysWOW64` 目录重定向同理，详见 [目录布局、部署与 WOW64](17-layout-deployment-wow64.md)）。
- **容器**：Windows 容器/MSIX 应用使用注册表差分 hive（differencing hive）做分层，类似 overlayfs（见 [12 章](12-virtualization-containers.md)）。

### 编程

```c
// Read a DWORD value. RegGetValue handles NUL termination & type checking.
DWORD value = 0, size = sizeof(value);
LSTATUS rc = RegGetValueW(HKEY_LOCAL_MACHINE,
                          L"SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Memory Management",
                          L"ClearPageFileAtShutdown",
                          RRF_RT_REG_DWORD, NULL, &value, &size);
if (rc != ERROR_SUCCESS) {           // Reg* APIs return the error code directly,
    printf("error %ld\n", rc);       // they do NOT use SetLastError
}

// Watch a key for changes (inotify-like, but key-level and one-shot).
HKEY hKey;
RegOpenKeyExW(HKEY_CURRENT_USER, L"Software\\MyApp", 0, KEY_NOTIFY | KEY_READ, &hKey);
HANDLE hEvt = CreateEventW(NULL, FALSE, FALSE, NULL);
for (;;) {
    RegNotifyChangeKeyValue(hKey, TRUE,                       // watch subtree
        REG_NOTIFY_CHANGE_NAME | REG_NOTIFY_CHANGE_LAST_SET,
        hEvt, TRUE);                                          // async: signal event
    WaitForSingleObject(hEvt, INFINITE);
    // Re-read the values you care about: notification does NOT say what changed.
}
```

`RegNotifyChangeKeyValue` vs inotify：

| | inotify | RegNotifyChangeKeyValue |
|---|---|---|
| 粒度 | 每个事件带文件名和事件类型 | 只告诉你"这个键（或子树）变了"，要自己重新读取比较 |
| 持续性 | watch 持续有效 | **一次性**，每次触发后需重新注册 |
| 线程约束 | 无 | 异步模式下，注册它的线程退出会导致通知被取消（文档要求注册线程存活；可加 `REG_NOTIFY_THREAD_AGNOSTIC`，Win8+） |
| 内核侧 | — | 驱动可用 `CmRegisterCallbackEx` 拦截所有注册表操作（相当于 LSM hook） |

命令行和工具：`reg query/add/delete/export/import`，`regedit`，PowerShell 的 `HKLM:`/`HKCU:` 驱动器（`Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion`）。观察谁在读写：Process Monitor（过滤 Operation 以 `Reg` 开头）。自启动项全景：Sysinternals **Autoruns**（相当于一次性看完所有 systemd unit、cron、`~/.bashrc`、xdg autostart）。

### 配置都在哪里

| 想找的东西 | Linux | Windows |
|---|---|---|
| 服务/驱动定义 | `/etc/systemd/system/*.service`、`/etc/modprobe.d` | `HKLM\SYSTEM\CurrentControlSet\Services\<name>` |
| 内核可调参数 | `/proc/sys`、`sysctl.conf` | `HKLM\SYSTEM\CurrentControlSet\Control\...`（如 `Session Manager\Memory Management`），多数需重启生效 |
| 环境变量 | `/etc/environment`、shell rc | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment`、`HKCU\Environment` |
| 开机自启 | systemd unit、xdg autostart | `HKLM/HKCU\Software\Microsoft\Windows\CurrentVersion\Run`、计划任务、服务 |
| 网络配置 | `/etc/netplan`、NetworkManager | `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`（但应通过 `netsh`/PowerShell 修改） |
| 文件关联 | `mimeapps.list` | `HKCR` |
| 组策略 / 管理策略 | — | `HKLM/HKCU\Software\Policies`（由组策略写入） |
| 程序数据文件 | `/var/lib/<app>` | `%ProgramData%`（`C:\ProgramData`） |
| 用户数据/配置文件 | `~/.local/share`、`~/.config` | `%APPDATA%`（Roaming）、`%LOCALAPPDATA%` |

并非所有配置都在注册表：现代应用和 .NET 程序越来越多用 JSON/XML 文件；hosts 文件仍在 `C:\Windows\System32\drivers\etc\hosts`。

## 谁取代了 /proc 和 /sys

Windows 没有"把内核状态挂成文件系统"的做法。查询接口分散在多处：

| 需求 | Linux | Windows |
|---|---|---|
| 进程列表 | `/proc/[pid]` 目录 | `CreateToolhelp32Snapshot` + `Process32First/Next`；`EnumProcesses` (PSAPI)；`NtQuerySystemInformation(SystemProcessInformation)` |
| 进程内存统计 | `/proc/pid/status`、`smaps` | `GetProcessMemoryInfo` (PSAPI)；`QueryWorkingSetEx` |
| 模块/映射 | `/proc/pid/maps` | `EnumProcessModules`、ToolHelp `Module32First`；`VirtualQueryEx` 遍历地址空间 |
| 线程 | `/proc/pid/task` | ToolHelp `Thread32First/Next` |
| 命令行、cwd | `/proc/pid/cmdline`、`cwd` | 存在目标进程 PEB 中：`NtQueryInformationProcess(ProcessCommandLineInformation)` (Win8.1+) 或 `ReadProcessMemory` 读 PEB；WMI `Win32_Process.CommandLine` |
| 打开的文件 | `/proc/pid/fd` | `NtQuerySystemInformation(SystemExtendedHandleInformation)` + 名字查询（Sysinternals handle 的做法；未文档化） |
| 系统级 CPU/内存 | `/proc/stat`、`/proc/meminfo` | `GetSystemTimes`、`GlobalMemoryStatusEx`、`GetPerformanceInfo`、`NtQuerySystemInformation` |
| CPU 拓扑 | `/sys/devices/system/cpu` | `GetLogicalProcessorInformationEx` |
| 时序指标 | `/proc` 轮询、`sar` | **性能计数器**（PDH API：`PdhOpenQuery`/`PdhAddEnglishCounter`；工具 `perfmon`、`typeperf`、PowerShell `Get-Counter`） |
| 设备树 | sysfs、`lsusb`/`lspci` | SetupAPI / CfgMgr32 (`CM_*`)、设备管理器、`pnputil /enum-devices` |
| 通用管理查询 | 各种 `/proc` 与命令 | **WMI/CIM**：`Get-CimInstance Win32_Process`、`Win32_Service`、`Win32_LogicalDisk`（见 [11 章](11-com-rpc-wmi.md)） |
| 事件跟踪 | ftrace、perf、tracepoints、eBPF | **ETW**（Event Tracing for Windows）：内核与用户态 provider，`logman`、`wpr`、`xperf`、`tracerpt`（见 [13 章](13-tools-debugging.md)） |
| 内核日志 | `dmesg`、journald | 事件日志（`Get-WinEvent`、`eventvwr`，本身基于 ETW channel） |

几点说明：

- `NtQuerySystemInformation` 是"万能 `/proc`"：一个系统信息类枚举（`SYSTEM_INFORMATION_CLASS`）对应一类信息，只有少数类在 `winternl.h` 中文档化。Process Explorer、Task Manager 背后大量依赖它。对应地还有 `NtQueryInformationProcess`/`NtQueryInformationThread`/`NtQueryObject`。
- ToolHelp 快照是一致性快照（拍一次），而 `/proc` 是每次读都实时。
- 性能计数器和 WMI 是"带 schema 的指标/管理接口"，比解析文本的 `/proc` 规范，但开销更大（WMI 走 COM 与 `WmiPrvSE.exe`）。
- ETW 是 Windows 观察性的核心：内核里几乎每个子系统都有 provider，代价低、可常开。它在功能上覆盖 tracepoint + perf + 部分 audit。

一个最小的进程枚举示例：

```c
#include <windows.h>
#include <tlhelp32.h>
#include <stdio.h>

int main(void) {
    HANDLE snap = CreateToolhelp32Snapshot(TH32CS_SNAPPROCESS, 0);
    if (snap == INVALID_HANDLE_VALUE) return 1;
    PROCESSENTRY32W pe = { .dwSize = sizeof(pe) };
    for (BOOL ok = Process32FirstW(snap, &pe); ok; ok = Process32NextW(snap, &pe)) {
        wprintf(L"%6lu %6lu %2lu %ls\n", pe.th32ProcessID, pe.th32ParentProcessID,
                pe.cntThreads, pe.szExeFile);
    }
    CloseHandle(snap);
    return 0;
}
```

## 延伸阅读

- Windows Internals 7th ed. Part 2, Ch.8 System mechanisms — Object Manager（对象头、类型对象、句柄表、对象命名空间、私有命名空间、符号链接、会话命名空间）。
- Windows Internals 7th ed. Part 2, Ch.10 Management, diagnostics, and tracing — The registry（hive、cell、Registry 进程、日志、虚拟化、注册表过滤）；性能计数器、WMI、ETW。
- Windows Internals 7th ed. Part 1, Ch.2 System architecture（Registry 与 Memory Compression 最小进程）。
- Windows 10 System Programming Part 1, Ch.2 Objects and Handles（句柄使用、命名对象、继承、DuplicateHandle、私有命名空间、USER/GDI 对象）；Ch.3 Processes（进程枚举）。
