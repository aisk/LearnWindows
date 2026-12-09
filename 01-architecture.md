# 01 整体架构

从 Linux 视角快速建立 Windows 的整体心智模型：分层、系统调用路径、子系统、关键进程、会话、启动与关机。后续章节都建立在这张"地图"上。

## 用户态 / 内核态：相同的硬件，不同的分层

和 Linux 一样，Windows 只用 x86 的 ring 0 和 ring 3（ARM64 上是 EL1/EL0，见 [17](17-architectures.md#异常级别el与-windows-组件)）。差别在于 ring 0 内部的组织方式：

```mermaid
flowchart TB
    subgraph UM["用户态 ring 3"]
        App["应用程序 .exe / 服务进程"]
        Sys["系统进程<br/>smss / csrss / lsass / services"]
        SubDll["子系统 DLL<br/>kernel32 / kernelbase / user32 / gdi32 / advapi32 / ws2_32"]
        Ntdll["ntdll.dll<br/>Nt*/Zw* 存根、Rtl*、Ldr* 加载器、Heap、Tp* 线程池"]
        W32u["win32u.dll<br/>GUI syscall 存根"]
    end
    subgraph KM["内核态 ring 0"]
        Exec["ntoskrnl.exe: Executive<br/>Ob / Mm / Ps / Io / Se / Cm / Alpc / Po / Ex"]
        Kern["ntoskrnl.exe: Kernel<br/>Ke / Ki: 调度、同步原语、中断/DPC/APC"]
        Win32k["win32k.sys + win32kbase / win32kfull<br/>窗口管理器 + GDI"]
        Drv["驱动 .sys<br/>文件系统、tcpip.sys、设备驱动、过滤驱动"]
        Hal["HAL<br/>中断控制器、计时器、多处理器细节"]
    end
    App --> SubDll
    Sys --> SubDll
    SubDll --> Ntdll
    SubDll --> W32u
    Ntdll -->|"syscall"| Exec
    W32u -->|"syscall"| Win32k
    Exec --> Kern
    Exec --> Drv
    Kern --> Hal
    Drv --> Hal
```

开启 VBS 时，其下还有 Hyper-V 与 VTL1 Secure Kernel，见 [18 章](18-virtualization-containers.md)。

### ntoskrnl 的两层：Executive 与 Kernel

Linux 是一个大的单体内核，子系统之间没有正式分层。Windows 也是单体内核（所有组件共享同一个地址空间、ring 0，一个驱动崩溃就蓝屏），但在 `ntoskrnl.exe` 内部有一个约定俗成的分层：

| 层 | 函数前缀 | 职责 | Linux 大致对应 |
|---|---|---|---|
| Kernel (微内核层) | `Ke` / `Ki` | 线程调度、上下文切换、中断/异常分发、DPC/APC、dispatcher 对象（event、mutex、semaphore 的底层） | `kernel/sched/`、`arch/x86/entry/`、softirq |
| Executive | `Ob` 对象管理器、`Mm` 内存、`Ps` 进程/线程、`Io` I/O 管理器、`Se` 安全引用监视器、`Cm` 配置管理器(注册表)、`Alpc`、`Po` 电源、`Ex` 执行体支持(pool、push lock、worker) | 策略与资源管理 | `mm/`、`fs/`(VFS)、`kernel/fork.c`、`security/` 等 |
| HAL | `Hal` | 屏蔽平台差异（APIC、计时器、PCI 配置访问部分） | `arch/*` 下的平台代码 + ACPI 部分 |

注意：
- 这些前缀在 `ntoskrnl.exe` 的导出符号里随处可见（`KeWaitForSingleObject`、`ObReferenceObjectByHandle`、`MmMapLockedPagesSpecifyCache`），驱动开发者直接调用它们，相当于 Linux 的 `EXPORT_SYMBOL` 接口。
- "微内核"只是设计历史上的说法；Windows 从来不是 Mach 那种 IPC 型微内核。
- 现代 Windows 中 HAL 已经很薄，`ntoskrnl.exe` 与 `hal.dll` 互相导入、紧密耦合；较新的 Windows 10/11 版本中 HAL 的大部分代码已直接并入内核映像，`hal.dll` 基本只剩转发（具体从哪个版本开始以官方资料为准）。
- 图形（窗口管理、GDI）在内核里：`win32k.sys`。这是 NT 4.0 为了性能从 csrss 挪进内核的，Linux 没有对应物（Linux 的显示服务器 X/Wayland compositor 都在用户态，只有 DRM/KMS 在内核）。详见 [GUI 子系统](15-gui-win32k.md)。

## API 分层：Win32 API vs Native API vs syscall

Linux 程序员的直觉是：libc 是对 syscall 的薄封装，syscall ABI 稳定，可以直接 `syscall(SYS_xxx, ...)`。Windows 的情况完全不同：

| Linux | Windows | 说明 |
|---|---|---|
| syscall 指令 + 稳定的 syscall 号 | `syscall` 指令 + **不稳定**的 syscall 号 | 每个 build 都可能变，只有 ntdll 知道当前编号 |
| glibc 的 syscall 包装 (`read`, `mmap`) | `ntdll.dll` 的 `Nt*` 存根 (`NtReadFile`, `NtAllocateVirtualMemory`) | Native API，大多未完整文档化，不保证兼容，但实际上很少变动 |
| glibc 的高层（stdio、pthread） | `kernel32.dll` / `kernelbase.dll`（`ReadFile`、`VirtualAlloc`、`CreateThread`） | **Win32 API，这才是官方稳定 ABI** |
| — (X11/Wayland 客户端库) | `user32.dll`、`gdi32.dll` → `win32u.dll` → `win32k.sys` | GUI syscall 走另一张表 |
| libc（C 运行时） | UCRT (`ucrtbase.dll`) + `vcruntime140.dll` | C 运行时只是 Win32 之上的一层，不是系统接口（部署见 [目录布局与软件部署](19-layout-deployment.md)） |

关键结论：**Windows 的稳定 ABI 边界在 DLL 导出函数（以 kernel32/kernelbase 等文档化的 Win32 API 为准；ntdll 导出只是事实上较稳定），而不在 syscall 指令**。Go 在 Linux 上直接发 syscall、不依赖 libc；在 Windows 上 Go 也必须通过 `kernel32.dll` 调用。"不依赖任何 DLL"的静态程序在 Windows 上没有实用价值：ntdll 总会被映射进每个进程，任何系统调用都要经它中转（自己硬编码 syscall 号理论上可行，但换个 build 就坏）。

### 一个调用的完整路径

以 `ReadFile` 为例：

```
ReadFile (kernel32.dll, 转发到 kernelbase.dll)
  -> 参数转换 (Win32 语义 -> NT 语义，例如 OVERLAPPED -> IO_STATUS_BLOCK)
  -> NtReadFile (ntdll.dll 存根)
       mov r10, rcx
       mov eax, <syscall number>     ; 每个 build 不同
       test byte ptr [SharedUserData+0x308], 1   ; 是否需要走 int 2e (旧路径/某些虚拟化配置)
       jne  use_int2e
       syscall
       ret
  ==== ring 0 ====
  KiSystemCall64 (MSR_LSTAR 指向这里; 开启 KVA shadow 时为 KiSystemCall64Shadow)
    -> 保存 trap frame，切到内核栈
    -> 用 eax 低 12 位索引 SSDT (KeServiceDescriptorTable)，
       bit 12 选择第二张表 (KeServiceDescriptorTableShadow 的 win32k 表)
    -> 从用户栈拷贝额外参数 (超过 4 个寄存器参数的部分)
    -> 调用 nt!NtReadFile
         -> ObReferenceObjectByHandle (句柄 -> FILE_OBJECT，校验访问权限)
         -> 构造 IRP，IoCallDriver 下发给驱动栈 (见 07 章)
  <- KiSystemServiceExit / sysret
```

和 Linux 的对照：

| Linux x86-64 | Windows x64 |
|---|---|
| `MSR_LSTAR` → `entry_SYSCALL_64` | `MSR_LSTAR` → `KiSystemCall64` |
| `sys_call_table[rax]` | `KiServiceTable`（SSDT，存的是相对偏移而非绝对地址） |
| 参数在 rdi, rsi, rdx, r10, r8, r9 | 参数在 rcx(→r10), rdx, r8, r9 + 用户栈 |
| 返回 `-errno` | 返回 `NTSTATUS`（32 位，最高两位表示严重级别，`STATUS_SUCCESS = 0`） |
| 错误由 glibc 写入 `errno` | Win32 层把 `NTSTATUS` 转成 Win32 error code，写入 TEB 的 `LastErrorValue`，通过 `GetLastError()` 读取 |
| `Documentation/ABI` 保证 syscall 不变 | 只保证 Win32/文档化的 ntdll 导出不变 |

### Nt* vs Zw*

`ntdll.dll` 中 `NtXxx` 和 `ZwXxx` 是同一个存根的两个名字，在用户态没有区别。区别在内核态：

- 驱动调用 `nt!NtXxx`：直接调用实现，`PreviousMode` 保持调用前的值（若来自用户态线程就是 `UserMode`），会对指针参数做探测和访问检查。
- 驱动调用 `nt!ZwXxx`：经过一个小的系统调用分发桩，把 `PreviousMode` 设为 `KernelMode`，跳过用户指针验证和（部分）访问检查。

所以驱动开发规则：在内核里打开对象用 `ZwCreateFile`，并对内核句柄加上 `OBJ_KERNEL_HANDLE`。Linux 里没有这种区分，内核代码直接调用 `vfs_read`/`filp_open` 等内部函数，而不是走 syscall 入口。

### 为什么 syscall 号不稳定，以及影响

- 微软只把 ntdll 导出视为契约，内核和 ntdll 同版本一起发布，所以 syscall 号可以按字母序或新增函数随意重排。
- 实际影响：
  - 不存在 Windows 版 `strace` 那种"按号解码"的工具，必须按 build 建立符号表（如 Process Monitor 是基于驱动/minifilter 观察 I/O 而非 syscall；真正的 syscall 跟踪用 ETW、`NtTrace`、WinDbg 或 DTrace for Windows）。
  - 安全软件、恶意软件里常见的"direct syscall"技术要在运行时从 ntdll 解析编号（例如读存根里的 `mov eax, imm32`）。
  - x64 上 **PatchGuard (Kernel Patch Protection)** 禁止修改 SSDT、IDT、GDT 和内核代码，所以 Linux 上那种"hook sys_call_table"的 rootkit/监控方式在 Windows x64 上会触发 0x109 蓝屏。合法的监控通道是 callback（`PsSetCreateProcessNotifyRoutineEx`、`ObRegisterCallbacks`、`CmRegisterCallbackEx`、minifilter）和 ETW。

用 WinDbg 观察（本地内核调试或 LiveKd）：

```
kd> rdmsr c0000082           ; LSTAR
kd> ln <value>               ; -> nt!KiSystemCall64 或 KiSystemCall64Shadow
kd> dd nt!KiServiceTable L4  ; 相对偏移表 (offset << 4 | 参数栈个数)
kd> u ntdll!NtReadFile        ; 用户态存根中的 syscall 号
```

## 环境子系统：Win32、POSIX、WSL

NT 的原始设计是一个"人格中立"的内核，上面挂多个**环境子系统**，每个子系统提供一套 API 人格：

| 子系统 | 状态 | 说明 |
|---|---|---|
| Windows (Win32) | 唯一必需的子系统 | 用户态服务进程 `csrss.exe` + 子系统 DLL（kernel32/user32/gdi32...）+ 内核 `win32k.sys` |
| OS/2 | 早已移除 | NT 3.x/4 时代 |
| POSIX → Interix / SUA (Subsystem for UNIX-based Applications) | Windows 8.1/Server 2012 R2 之后移除 | 一个用户态子系统，用 `psxss.exe` 实现 `fork` 等语义 |
| WSL1 | 现存，但新部署主推 WSL2 | **Pico process**：内核驱动 `lxss.sys`/`lxcore.sys` 作为 Pico provider，直接接收 Linux syscall 并在 NT 内核上翻译实现。没有 ntdll、没有 PEB 的最小进程 |
| WSL2 | 主流 | 不是子系统，而是 Hyper-V 轻量虚拟机里跑的真实 Linux 内核（见 [18 章](18-virtualization-containers.md)） |

每个 PE 映像头有 `Subsystem` 字段（`IMAGE_SUBSYSTEM_WINDOWS_GUI` / `_CUI` / `_NATIVE`）。`NATIVE` 映像只链接 ntdll，例如 `smss.exe`、`autochk.exe`——它们在 Win32 子系统还没起来时运行。可以用 `dumpbin /headers x.exe | findstr subsystem` 查看。GUI 和 CUI 的区别只在于启动时是否自动分配控制台，二者都是 Win32 程序（这与 Linux 不同：Linux 上"是否有终端"跟可执行格式无关）。控制台的分配与附着见 [控制台与终端](14-console-terminal.md)。

### csrss.exe：子系统进程

`csrss.exe` (Client/Server Runtime SubSystem) 是 Win32 子系统的用户态部分，每个会话一个。今天它的职责已很少：

- 被通知进程/线程的创建（`CreateProcess` 会通过 ALPC 告知 csrss，见 [04 章](04-process-thread.md)）；
- 部分控制台支持（Windows 7 起控制台窗口宿主移到 `conhost.exe`）；
- 关机时向 GUI 进程发送关闭消息、SxS（side-by-side）相关等。

csrss 是**关键进程**（critical process），被杀会立即蓝屏（`CRITICAL_PROCESS_DIED`）。Linux 上没有一个"杀了就 panic"的用户进程，最接近的是 PID 1 退出导致 `Attempted to kill init!` panic。

## 关键系统进程

在 Process Explorer（Sysinternals）中以树状查看。典型的 Windows 11 进程树：

```
System Idle Process (PID 0)       每个 CPU 一个 idle 线程
System (PID 4)                    内核线程的宿主
 ├─ Secure System                 (VBS 开启时) VTL1 安全内核地址空间
 ├─ Registry                      注册表 hive 的映射内存
 ├─ Memory Compression            压缩页存储
 └─ smss.exe                      会话管理器 (master)
smss.exe (会话 0 的子实例, 已退出) -> csrss.exe (会话 0), wininit.exe
 wininit.exe
  ├─ services.exe                 SCM，服务控制管理器
  │   └─ svchost.exe × N、其他服务进程
  ├─ lsass.exe                    本地安全机构 (认证、令牌)
  │   (Credential Guard 时还有 LsaIso.exe trustlet)
  └─ (fontdrvhost.exe 等)
smss.exe (会话 1 的子实例, 已退出) -> csrss.exe (会话 1), winlogon.exe
 winlogon.exe
  ├─ LogonUI.exe                  登录界面 (按需)
  ├─ dwm.exe                      桌面窗口管理器 (合成器)
  └─ userinit.exe (已退出) -> explorer.exe   用户 shell
```

与 Linux 的映射：

| Windows 进程 | 作用 | Linux 近似 | 差异 |
|---|---|---|---|
| System (PID 4) | 所有内核线程（system threads）都属于它；也承载内核模式句柄表 | `kthreadd` (PID 2) 及其子线程 | Linux 每个 kthread 是独立的 task/PID；Windows 只是 System 进程里的线程 |
| Idle (PID 0) | 每 CPU 的 idle 线程 | swapper/0 (PID 0) | 一致 |
| Registry | 存放注册表 hive 数据的最小进程（Windows 10 1803 起），以减少内核分页池占用 | 无 | Minimal process：无 PEB、无 ntdll |
| Memory Compression | 存放压缩页的最小进程（Win10 1607 起独立成进程，此前压缩页记在 System 进程名下） | zram/zswap | Linux 的压缩池在内核内存，Windows 放在一个进程的用户态地址空间，可以被换出 |
| smss.exe | 第一个用户态进程；创建分页文件、加载注册表剩余部分、为每个会话创建 csrss/wininit/winlogon | PID 1 (systemd/init) 的早期部分 | 它为每个会话用 `RtlCreateUserProcess` 启动一个自身的新实例（不是 fork），该实例完成会话初始化后退出 |
| csrss.exe | Win32 子系统用户态部分，每会话一个 | 无（有些像 X server 的一部分） | 关键进程 |
| wininit.exe | 会话 0 的初始化：启动 services、lsass | systemd 的系统部分 | 关键进程 |
| services.exe | SCM，启动并管理服务 | systemd (服务管理部分) | 服务配置在注册表 `HKLM\SYSTEM\CurrentControlSet\Services`，见 [13 章](13-services-diagnostics.md) |
| svchost.exe | 共享服务宿主，一个进程可承载多个 DLL 形式的服务 | 无直接对应；有点像多个 daemon 合并进一个进程 | Win10 1703 起内存 > 3.5GB 时基本一服务一进程 |
| lsass.exe | 认证、生成访问令牌、安全策略 | PAM + sssd + polkit 的混合 | 被攻击者最爱 dump 的进程，可开启 PPL / Credential Guard |
| winlogon.exe | 交互式登录、SAS (Ctrl+Alt+Del)、锁屏 | login/getty + 显示管理器 (gdm) | Ctrl+Alt+Del 由 win32k 在内核里识别并只通知 winlogon，普通程序无法拦截或伪造 |
| dwm.exe | 合成窗口管理器 | Wayland compositor | Windows 8 起不可关闭 |
| explorer.exe | 桌面 shell | GNOME Shell/桌面环境 | 普通用户进程，杀掉可重启 |

观察手段：`tasklist /svc`、Process Explorer、PowerShell `Get-Process -IncludeUserName`、`Get-CimInstance Win32_Process | select ProcessId,ParentProcessId,Name`。注意 Windows 的父 PID 只是创建时的记录，父进程退出后**不会**重新挂到某个 init 上（不存在 reparent 到 PID 1、也不存在僵尸进程收割的概念，见 [04 章](04-process-thread.md)）。

## 会话、窗口站与桌面

这是 Linux 没有直接对应物的三层容器：

```
Session (会话)          \Sessions\N，有自己的 csrss、win32k 会话空间、命名对象目录
 └─ Window Station      WinSta0 (唯一可交互的)、Service-0x0-3e7$ 等；含剪贴板、原子表
     └─ Desktop         Default、Winlogon (安全桌面)、Screen-saver；窗口、菜单、钩子属于桌面
```

- **Session**：大致相当于"一个登录/终端会话 + 它的图形栈实例"。远程桌面、快速用户切换都会创建新会话。`query session` 或 `qwinsta` 查看。
- **Session 0 隔离**（Vista 起）：服务和系统进程跑在 Session 0，第一个交互用户在 Session 1。服务不能再弹窗给用户（旧的"交互式服务"已失效），也不能直接和用户桌面窗口通信。动机是防止 shatter attack（低权限进程给高权限服务的窗口发消息）。Linux 类比：systemd 系统服务与用户的图形会话天然隔离，没有共享"桌面"。
- **Window Station**：剪贴板、全局原子表、桌面集合的安全边界。只有 `WinSta0` 能接收用户输入和显示。
- **Desktop**：窗口消息只能在同一桌面内发送；UAC 提示和 Ctrl+Alt+Del 在**安全桌面** (`Winlogon` desktop) 上显示，普通程序无法向其注入输入或截图。`SetThreadDesktop`、`CreateDesktop`；Sysinternals `Desktops` 工具就是用多个桌面实现"虚拟桌面"（注意：Windows 10/11 的任务视图虚拟桌面**不是**这个机制，只是 explorer 的窗口可见性管理）。

此外，会话还决定命名对象命名空间（`Global\` vs `Local\`），见 [03 章](03-objects-handles-registry.md)。

## 驱动：内核模块的对应物

| Linux | Windows |
|---|---|
| `.ko` 内核模块 | `.sys` 驱动（PE 格式，链接 `ntoskrnl.exe`、`hal.dll` 等导出） |
| `insmod`/`modprobe` | 由 SCM 或 I/O 管理器按注册表 `HKLM\SYSTEM\CurrentControlSet\Services\<name>` 加载；手动可用 `sc create x type= kernel binPath= ...` + `sc start x` |
| `module_init` | `DriverEntry(PDRIVER_OBJECT, PUNICODE_STRING RegistryPath)` |
| `file_operations` | `DriverObject->MajorFunction[IRP_MJ_*]` 分发表 |
| `MODULE_LICENSE`、可选签名 | x64 上**强制驱动签名**（Win10 1607 起新驱动需通过微软 portal 签名）；开发用 test signing (`bcdedit /set testsigning on`) |
| 内核 API 不稳定，模块要与内核版本匹配 | **内核 DDI 稳定**，一个驱动二进制可跨多个 Windows 版本运行 |
| udev / modalias 匹配设备 | PnP 管理器 + INF 文件匹配硬件 ID |
| `lsmod` | `driverquery`、`fltmc`（文件系统过滤）、WinDbg `lm`、Sysinternals `Autoruns`(Drivers 页) |

"内核 API 稳定、syscall 不稳定"与 Linux"syscall 稳定、内核内部 API 不稳定"恰好相反，这是两者工程文化差异最集中的体现。驱动模型（WDM、KMDF、UMDF、minifilter）见 [07 章](07-io.md)。

## 启动与关机

```mermaid
flowchart TB
    Fw["UEFI 固件<br/>Secure Boot"] --> Bm["bootmgfw.efi<br/>Windows Boot Manager，读 BCD"]
    Bm --> Wl["winload.efi<br/>加载 ntoskrnl、HAL、SYSTEM hive、boot-start 驱动 Start=0<br/>Secure Boot 验签、Measured Boot；VBS 时经 hvloader 启动 Hyper-V"]
    Wl --> Kr["ntoskrnl: KiSystemStartup<br/>Phase 0 / Phase 1 初始化 Mm Ob Se Ps Io<br/>PnP 枚举、system-start 驱动 Start=1"]
    Kr --> Smss["smss.exe<br/>分页文件、环境变量、KnownDLLs、其余 hive"]
    Smss --> S0["会话 0 子 smss"]
    Smss --> S1["会话 1 子 smss"]
    S0 --> Csrss0["csrss.exe"]
    S0 --> Wininit["wininit.exe"]
    Wininit --> Svc["services.exe<br/>auto-start 服务 Start=2"]
    Wininit --> Lsass["lsass.exe"]
    S1 --> Csrss1["csrss.exe"]
    S1 --> Winlogon["winlogon.exe"]
    Winlogon --> Logon["LogonUI → 用户登录 → userinit → explorer"]
```

| 阶段 | Windows | Linux |
|---|---|---|
| 固件 | UEFI（Secure Boot 校验 bootmgr 签名） | UEFI + shim/GRUB |
| 引导管理器 | `bootmgfw.efi` 读取 **BCD**（用 `bcdedit` 编辑），选择启动项 | GRUB + `grub.cfg` |
| 启动参数 | BCD 选项（`bcdedit /set debug on`、`/set nx`、`/set hypervisorlaunchtype`） | 内核命令行（`console=`、`init=`） |
| OS loader | `winload.efi`：加载 `ntoskrnl.exe`、`hal.dll`、SYSTEM 注册表 hive、**boot-start 驱动**（`Start=0`，如存储、文件系统、ELAM）；Measured Boot 写 TPM。没有 initramfs，boot-start 驱动由 loader 预加载，相当于"内置模块列表" | GRUB 加载 vmlinuz + initramfs（存放早期驱动） |
| 内核初始化 | `KiSystemStartup` → Phase 0（单 CPU，内存管理、对象管理器等）→ Phase 1（其他 CPU、I/O 管理器加载 system-start 驱动 `Start=1`） | `start_kernel` → `rest_init` |
| 第一个用户态进程 | **`smss.exe`**（Session Manager）：pagefile、环境变量、`BootExecute`（如 autochk ≈ fsck）、`PendingFileRenameOperations`、为 session 0 启动 `csrss.exe` + `wininit.exe`，为 session 1 启动 `csrss.exe` + `winlogon.exe`。但它不是所有进程的父进程、也不需要常驻负责收割 | `/sbin/init` = systemd (PID 1) |
| 服务 | `wininit` → `services.exe`（SCM 按启动类型 `Boot`/`System`/`Automatic`/`Delayed`/`Manual`/`Disabled` + `Group`/`DependOnService` 启动 auto-start 服务与驱动，见 [13 章](13-services-diagnostics.md#服务与-scm-vs-systemd)）、`lsass.exe` | systemd unit 依赖图 |
| 登录 | `winlogon` → LogonUI → `userinit.exe` → `explorer.exe` | getty / display manager → session |

驱动的 `Start` 值：0=boot（winload 加载）、1=system（内核初始化时加载）、2=auto（SCM 启动时）、3=demand、4=disabled。

- **关机**：`ExitWindowsEx`/`InitiateShutdown` → csrss 向每个 GUI 进程发 `WM_QUERYENDSESSION`/`WM_ENDSESSION`、向控制台进程发 `CTRL_SHUTDOWN_EVENT`（超时后强杀）→ winlogon → SCM 发 `SERVICE_CONTROL_PRESHUTDOWN`/`SHUTDOWN` → 内核 `NtShutdownSystem`（刷缓存、通知驱动 `IRP_MJ_SHUTDOWN`、关电源）。
- **快速启动 (Fast Startup，混合关机)** 默认开启：关机时注销用户会话，然后对会话 0 与内核做 **hibernate**（写入 `hiberfil.sys`），下次"开机"实际是恢复——这就是为什么"关机再开机"不等于"重启"，驱动更新或驱动问题排查要用 Restart 才真正生效。
- **安全模式 / WinRE**（Last Known Good 自 Windows 8 起默认不再提供）：`bcdedit /set {current} safeboot minimal`；WinRE（恢复环境）位于恢复分区，相当于 Linux 的 rescue initramfs。
- **启动诊断**：`bcdedit /set bootlog yes`（`ntbtlog.txt`）、WPR 的 boot trace（`wpr -start GeneralProfile -onoffscenario boot`；旧工具 `xbootmgr`）+ WPA 分析、Event Log `Microsoft-Windows-Diagnostics-Performance/Operational`（≈ `systemd-analyze`）。

## 版本与 build 号

| 名字 | 内核版本 (`RtlGetVersion`) | 代表 build |
|---|---|---|
| Windows 7 / Server 2008 R2 | 6.1 | 7601 |
| Windows 8.1 / Server 2012 R2 | 6.3 | 9600 |
| Windows 10 | 10.0 | 10240 (1507) … 19045 (22H2) |
| Windows Server 2019 / 2022 | 10.0 | 17763 / 20348 |
| Windows 11 | 10.0 | 22000 (21H2), 22621/22631 (22H2/23H2), 26100 (24H2) |
| Windows Server 2025 | 10.0 | 26100 |

要点：
- Windows 10/11 主版本号都是 10.0，区分靠 build 号。用 `winver`、`ver`、`[Environment]::OSVersion`、或注册表 `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` 的 `CurrentBuild`/`DisplayVersion`/`UBR`。
- `GetVersionEx` 在 Windows 8.1 起会"撒谎"：程序 manifest 没有声明支持新版本时返回 6.2。要真实版本用 `RtlGetVersion`（ntdll）。这和 Linux `uname -r` 永远诚实不同。
- 客户端和服务器版共享同一内核源码，区别在于许可/注册表中的产品类型（`ProductType`）和策略调优（如调度时间片、服务器默认更长 quantum）。
- 版本号以外的维度：SKU（Home/Pro/Enterprise/Server）、Insider channel（Canary 通道 build 号可以比正式版高很多）、`ntoskrnl` 的 checked/free build（checked build 已在 Win10 后停止公开发布）。

## Linux 概念 → Windows 对应物 速查表

| Linux | Windows | 备注 / 类比失效的地方 |
|---|---|---|
| 内核 `vmlinux` | `ntoskrnl.exe` + `hal.dll` | |
| 内核模块 `.ko` | 驱动 `.sys` | 强制签名；内核 DDI 稳定 |
| syscall ABI | Win32 API (kernel32/kernelbase) | syscall 号不稳定 |
| glibc | kernelbase.dll + ntdll.dll；C 运行时是 UCRT | |
| `syscall(2)` 直接调用 | `Nt*` (ntdll) | 部分未文档化，`winternl.h` 只给出一小部分 |
| `errno` | `GetLastError()` / `NTSTATUS` / `HRESULT` | 三套错误码体系 |
| PID 1 (systemd) | smss.exe + wininit.exe + services.exe | 没有 reparent/僵尸收割 |
| `kthreadd` | System 进程 (PID 4) | |
| systemd 服务 | Windows 服务 (SCM) | [13 章](13-services-diagnostics.md) |
| `fork()` | 无（`CreateProcess` = spawn） | [04 章](04-process-thread.md) |
| ELF / `ld.so` | PE/COFF / ntdll 中的 `Ldr*` 加载器 | |
| `.so` | `.dll` | 导出表按名/序号；没有 PLT 延迟绑定（有 delay-load） |
| `LD_LIBRARY_PATH` | DLL 搜索顺序（应用目录、System32、PATH...）、KnownDLLs | DLL 劫持问题 |
| 文件描述符 | HANDLE | [03 章](03-objects-handles-registry.md) |
| "一切皆文件" | "一切皆对象" (Object Manager) | [03 章](03-objects-handles-registry.md) |
| `/dev` | `\Device`（对象命名空间） | 用户态通过 `\\.\` 路径访问 |
| `/etc`、`/proc/sys`、sysfs 配置 | 注册表 | [03 章](03-objects-handles-registry.md) |
| `/proc`、sysfs 查询 | `NtQuerySystemInformation`、ToolHelp、PSAPI、性能计数器、WMI、ETW | [03 章](03-objects-handles-registry.md) |
| futex | `WaitOnAddress` / keyed event | [05 章](05-sync-ipc.md) |
| epoll / io_uring | IOCP / IoRing | [07 章](07-io.md) |
| 页缓存 | Cache Manager（基于文件映射，按 view 缓存） | [08 章](08-filesystem-cache.md) |
| ext4 / VFS | NTFS/ReFS + I/O 管理器 + 文件系统过滤驱动 | [08 章](08-filesystem-cache.md) |
| UID/GID + capabilities | SID + Access Token + 特权 (privileges) | [11 章](11-security.md) |
| DAC 权限位 | ACL (DACL/SACL)，基于安全描述符 | [11 章](11-security.md) |
| SELinux/AppArmor | Mandatory Integrity Control、AppContainer | [11 章](11-security.md) |
| namespaces + cgroups | Silo（Server Silo）+ Job 对象 | [18 章](18-virtualization-containers.md) |
| cgroups 资源限制 | Job 对象 | [04 章](04-process-thread.md) |
| D-Bus / UNIX socket RPC | ALPC、COM/RPC | [16 章](16-com-rpc-wmi.md) |
| softirq / tasklet | DPC | [12 章](12-kernel-mechanisms.md) |
| 中断优先级/关抢占 | IRQL | [12 章](12-kernel-mechanisms.md) |
| signal | 无直接对应：APC、控制台 Ctrl 事件、窗口消息、`TerminateProcess` | [04 章](04-process-thread.md) |
| tty / pty | Console (conhost) / ConPTY | 见 [14](14-console-terminal.md) |
| X/Wayland compositor | win32k.sys + dwm.exe | 窗口管理在内核 |
| strace | ETW、Process Monitor、WinDbg | [20 章](20-tools-debugging.md) |
| perf / ftrace | ETW + WPR/WPA | [13 章](13-services-diagnostics.md)、[20 章](20-tools-debugging.md) |
| kdump / crash | 内存转储 (`MEMORY.DMP`) + WinDbg | [13 章](13-services-diagnostics.md)、[20 章](20-tools-debugging.md) |
| GRUB + kernel cmdline | bootmgr + BCD (`bcdedit`) | |
| initramfs | boot-start 驱动由 winload 预加载 | |
| KVM | Hyper-V（type 1，宿主 OS 也在一个分区里） | [18 章](18-virtualization-containers.md) |
| PAM/sssd | lsass.exe + 认证包 (Kerberos/NTLM) | [11 章](11-security.md) |
| login/gdm | winlogon + LogonUI | |
| tty 会话 / logind session | Session（`\Sessions\N`）+ Window Station + Desktop | |
| `uname -r` | `RtlGetVersion`、`winver`、build 号 | |

## 延伸阅读

- Windows Internals 7th ed. Part 1, Ch.1 Concepts and tools；Ch.2 System architecture（分层、子系统、关键系统进程、Pico 进程）。
- Windows Internals 7th ed. Part 2, Ch.8 System mechanisms（Trap dispatching、System service handling、SSDT、KiSystemCall64）；Ch.12 Startup and shutdown（UEFI、bootmgr、winload、smss、会话启动、关机、Fast Startup）。
- Windows 10 System Programming Part 1, Ch.1 Foundations（Windows 架构、API 分层、Native API、Sessions）。
