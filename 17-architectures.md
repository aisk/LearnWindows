# 17 多架构：x86 / x64 / ARM64 与兼容层

Linux 把多架构当成发行版的事：同一套源码按架构出包，32 位程序靠内核 compat 层 + multilib，跨架构靠 qemu-user。Windows 则在一个系统里同时运行多种架构的用户态代码：x64 上用 **WOW64** 跑 x86 程序，ARM64 上还要用 JIT 翻译跑 x86/x64 程序，并引入 ARM64EC/ARM64X 这类混合二进制。ARM64 本身也是一等平台，但 ABI 是微软自己的（x18、varargs、`long` 宽度都和 AAPCS64/Linux 不同）。本章讲移植和排查时会碰到的差异。

## 架构概览

| 架构 | Windows 中的名字 | 数据模型 | 现状 | Linux 对应 |
|---|---|---|---|---|
| x86（IA-32） | x86、i386 | ILP32 | 没有 32 位 Windows 11；在 64 位系统上通过 WOW64 运行 | i386，ILP32 |
| x64（AMD64） | x64、AMD64 | **LLP64** | 主流平台 | x86_64，**LP64** |
| ARM64（AArch64） | ARM64 | **LLP64** | 一等平台，客户端以 Qualcomm 为主 | aarch64，LP64 |
| ARM32（Thumb-2） | ARM、ARMNT | ILP32 | 只作为 ARM64 上的 WOW64 guest，24H2 起移除 | armhf |

64 位 Windows 统一用 LLP64：`long` 是 32 位，只有 `long long` 和指针是 64 位。这是从 Linux 移植时的第一大坑，详见 [02 API 约定](02-api-conventions.md#11-整数与指针宽度llp64-是第一大坑)。

PE 文件头 `IMAGE_FILE_HEADER.Machine` 标识映像的架构（≈ ELF 的 `e_machine`）。常量定义在 `winnt.h`：

| 常量 | 值 | 出现在哪 |
|---|---|---|
| `IMAGE_FILE_MACHINE_I386` | `0x014C` | x86 映像 |
| `IMAGE_FILE_MACHINE_AMD64` | `0x8664` | x64 映像；ARM64EC 映像的文件头也写这个值（见下） |
| `IMAGE_FILE_MACHINE_ARM64` | `0xAA64` | 原生 ARM64 PE；ARM64X 文件头上也是这个值 |
| `IMAGE_FILE_MACHINE_ARM64EC` | `0xA641` | 主要出现在 ARM64EC 的 **COFF 目标文件**中。链接后的 ARM64EC **映像**文件头写的是 `0x8664`（AMD64），这样 x64 进程和工具会把它当作 x64 映像（以官方文档为准） |
| `IMAGE_FILE_MACHINE_ARM64X` | `0xA64E` | 用于 ARM64X 的目标文件和库，映像本身的标识方式见下文 |
| `IMAGE_FILE_MACHINE_ARMNT` | `0x01C4` | 32 位 ARM（Thumb-2），24H2 起已无法运行 |

查看：`dumpbin /headers`、`sigcheck`（≈ `file`、`readelf -h`）。哪种主机能跑哪种代码：

| 主机 | 原生 | 兼容层 |
|---|---|---|
| x64 | x64 | x86：WOW64（硬件直接执行） |
| ARM64 | ARM64、ARM64EC | x64：仿真（不是 WOW64）；x86：WOW64 + JIT 翻译；ARM32：WOW64（24H2 前） |

内核态没有任何兼容层：驱动必须是主机的原生架构。

## WOW64：64 位系统上的 32 位程序

Linux 跑 32 位程序靠**内核** compat 层（`CONFIG_IA32_EMULATION`，`int 0x80`/`sysenter` 进入后由 `compat_sys_*` 处理 32 位结构布局）+ 用户态装一套 i386 库。Windows 的做法几乎反过来：**内核只认 64 位系统调用**，32 位→64 位的转换完全在**用户态**由几个 DLL 完成，内核仅在进程创建（映射两个 ntdll、建立 32 位 PEB/TEB）和 32 位线程上下文读写上帮一点忙。

### 组件

| 组件 | 作用 |
|---|---|
| `SysWOW64\ntdll.dll`（32 位 ntdll） | 32 位进程看到的 ntdll。其 `Nt*` stub 不执行 `syscall`，而是跳到 `Wow64Transition` 指向的入口 |
| `System32\ntdll.dll`（64 位） | 同一进程中同时映射着的原生 ntdll，真正发起系统调用 |
| `wow64.dll` | WOW64 核心：初始化、系统调用表与参数 thunk（`whNtCreateFile` 这类 `wh` 前缀函数）、异常/APC 的 32↔64 位帧转换、文件系统和注册表重定向 |
| `wow64win.dll` | win32k（GUI/USER/GDI）系统调用的 thunk |
| `wow64cpu.dll` | x64 上的"CPU 模拟器"：管理每线程的 32 位上下文，在 32 位与 64 位代码段之间切换（x86 在 x64 上是硬件直接执行，不是模拟） |
| `wowarmhw.dll` / `xtajit.dll` | ARM64 上分别对应 ARM32 和 x86 的执行引擎；后者是 x86→ARM64 的 JIT 二进制翻译器（见 [仿真与混合二进制](#仿真与混合二进制)） |
| 32 位系统 DLL | `SysWOW64\kernel32.dll`、`user32.dll` ……，一整套 32 位用户态 |

### 一次系统调用的路径

```mermaid
flowchart TB
    App["32 位 app 代码<br/>CreateFileW"] --> K32["SysWOW64 kernelbase.dll<br/>32 位"]
    K32 --> N32["32 位 ntdll<br/>NtCreateFile stub"]
    N32 -->|"call Wow64Transition"| Cpu["wow64cpu.dll<br/>far jump 切到 64 位代码段"]
    Cpu --> Turbo["参数简单?"]
    Turbo -->|"是：turbo thunk"| N64
    Turbo -->|"否"| W64["wow64.dll / wow64win.dll<br/>whNtCreateFile：<br/>32 位结构转 64 位，路径重定向"]
    W64 --> N64["64 位 ntdll<br/>syscall"]
    N64 --> Kernel["ntoskrnl / win32k.sys<br/>只认识 64 位 ABI"]
    Kernel -->|"返回值、输出参数再 thunk 回 32 位"| Cpu
    Cpu -->|"回到 32 位模式继续执行"| App
```

- 在 x64 上，32 位代码与 64 位代码的切换靠**段选择子**：32 位代码运行在兼容模式代码段（CS=0x23），64 位在 0x33，`wow64cpu` 用 far jump 在两者间切换——安全圈俗称 "Heaven's Gate"，恶意软件借它在 32 位进程里直接发 64 位 syscall 以绕过 32 位 hook。
- thunk 要处理的典型问题：指针 4→8 字节、`HANDLE`/`SIZE_T`/`ULONG_PTR` 宽度、结构对齐、`UNICODE_STRING`/`OBJECT_ATTRIBUTES` 等嵌套结构的重排。这和 Linux 内核 `compat_*` 里做的是同一件事，只是位置在用户态。
- 每个 WOW64 线程有**两个栈**（32 位 + 64 位）和两个 TEB；Process Explorer/WinDbg 能同时看到。WinDbg 里用 `!wow64exts.sw`（或 `.effmach x86`）在两种视图间切换。
- 异常和 APC 都先到达 64 位 ntdll（`KiUserExceptionDispatcher`），再由 wow64.dll 把 64 位上下文转换成 32 位帧，交给 32 位 ntdll 的同名分发函数。

**限制**（都源于"内核只有一种位数"）：

- 没有 32 位内核驱动；32 位进程不能加载 64 位 DLL，反之亦然（包括 shell 扩展、COM 进程内服务器、打印驱动的用户态部分）——跨位数只能走进程外 COM / IPC。
- 16 位（DOS/Win16）程序在 64 位 Windows 上完全不能运行（NTVDM 只存在于 32 位 Windows）。
- 32 位进程默认 2 GB 用户地址空间，带 `/LARGEADDRESSAWARE` 时在 WOW64 下可得 4 GB（见 [内存管理](06-memory.md)）。
- 32 位调试器/工具看 64 位进程能力受限（`EnumProcessModules`、`ReadProcessMemory` 高地址等）；诊断工具要用 64 位版本。

### 文件系统重定向

`System32` 在 64 位系统上放的是 64 位 DLL，`SysWOW64` 放的才是 32 位 DLL（目录布局见 [19](19-layout-deployment.md)）。WOW64 在 thunk 路径相关的系统调用时改写路径：

| 32 位进程访问 | 实际去向 |
|---|---|
| `%windir%\System32` | `%windir%\SysWOW64` |
| `%windir%\lastgood\System32` | `%windir%\lastgood\SysWOW64` |
| `%windir%\regedit.exe` | `%windir%\SysWOW64\regedit.exe` |
| `%windir%\Sysnative` | **真正的** `System32`（虚拟别名，只对 32 位进程可见，目录列表中看不到） |
| `System32\catroot`、`catroot2`、`drivers\etc`、`LogFiles`、`spool`、`DriverStore` | 不重定向（豁免目录；具体列表随版本略有变化，以官方文档为准） |

- 32 位安装程序想往 64 位 `System32` 放文件或启动 64 位 `cmd.exe`/`powershell.exe`，应使用 `%windir%\Sysnative\...`。
- `Wow64DisableWow64FsRedirection(&old)` / `Wow64RevertWow64FsRedirection(old)` 可在**当前线程**关闭重定向。危险：关闭期间该线程上所有路径都不重定向，包括加载器加载 32 位 DLL 时——在中间调用任何可能 `LoadLibrary` 的 API 都可能加载到 64 位 DLL 而失败。范围要尽量小，优先用 `Sysnative`。
- `Program Files` **不是**由文件系统重定向实现的，而是 32 位进程里的 `%ProgramFiles%` 和 `FOLDERID_ProgramFiles` 返回 `(x86)` 路径（见 [19 环境变量](19-layout-deployment.md#环境变量)）。硬编码 `C:\Program Files` 的 32 位程序会真的写进 64 位目录。

### 注册表重定向

| 32 位进程打开 | 实际看到 |
|---|---|
| `HKLM\SOFTWARE\...` | `HKLM\SOFTWARE\WOW6432Node\...`（部分子键是"共享键"，32/64 共用一份） |
| `HKCU\Software\Classes`、`HKLM\SOFTWARE\Classes`（即 `HKCR`）中的 CLSID 等 | 各自的 `WOW6432Node` |
| `HKLM\SYSTEM`、`HKCU\Software`（Classes 以外）等 | 不重定向，共享 |

- 显式选择视图：`RegOpenKeyExW`/`RegCreateKeyExW`/`RegDeleteKeyExW` 的 `samDesired` 加 `KEY_WOW64_64KEY` 或 `KEY_WOW64_32KEY`（两者互斥）。64 位程序要读 32 位软件写的配置，也得用 `KEY_WOW64_32KEY`。
- 早期 64 位 Windows（XP x64 到 Vista / Server 2008）还有**注册表反射**（在两个视图间自动同步部分键），Windows 7 / Server 2008 R2 起已移除。
- `reg.exe query ... /reg:64`、PowerShell 的 `[Microsoft.Win32.RegistryKey]::OpenBaseKey('LocalMachine', 'Registry64')` 可在命令行选择视图。
- ARM64 上 ARM32 进程的对应键名是 `WowAA32Node`。

### 判断是不是 WOW64

- `IsWow64Process2(h, &procMachine, &nativeMachine)`（Windows 10 1511+）：`procMachine` 为 `IMAGE_FILE_MACHINE_UNKNOWN` 表示不是 WOW64 进程，否则是 guest 架构；`nativeMachine` 是主机架构。完整示例见 [运行时检测](#运行时检测我在什么机器什么进程里)。
- 老 API `IsWow64Process(h, &bool)` 只回答"是/否"，在 ARM64 上无法区分 x86 与 ARM32 guest。
- ARM64 上被仿真的 **x64 进程不是 WOW64 进程**（它是 64 位进程），`IsWow64Process2` 对它返回 `UNKNOWN`。
- 编译期：`_WIN64` 宏；看文件则读 PE 头 `IMAGE_FILE_HEADER.Machine`。

### 对照：Linux multilib/multiarch vs WOW64

| | Linux | Windows WOW64 |
|---|---|---|
| 32 位系统调用转换 | 内核 compat 层（`compat_sys_*`） | 用户态 `wow64.dll` thunk，内核只有 64 位系统调用表 |
| 32 位库位置 | `/usr/lib32`、`/usr/lib/i386-linux-gnu`（Debian multiarch）、`/usr/lib`（RHEL multilib） | `SysWOW64` |
| 安装 32 位运行库 | `dpkg --add-architecture i386 && apt install libc6:i386` | 默认随系统提供（Server Core 可选移除 WOW64） |
| 路径区分 | 动态链接器按 ELF class 搜不同目录，无重定向 | 同一路径 `System32` 被按进程位数重定向 |
| 配置区分 | 无 | 注册表 `WOW6432Node` 分视图 |
| 跨架构 | qemu-user + binfmt_misc | xtajit（x86）、x64 仿真 + ARM64EC |
| 内核模块 | 必须与内核同位数 | 驱动必须是原生位数 |

## ARM64 平台：硬件、固件与特权级

### SoC 与机器

| 类别 | 代表 | 备注 |
|---|---|---|
| 客户端 | Qualcomm Snapdragon 8cx 系列、Microsoft SQ1/SQ2（Surface Pro X）、Snapdragon X Elite/Plus（2024 Copilot+ PC，Oryon 核心）及后续型号 | 目前 Windows ARM 客户端基本都是 Qualcomm |
| 云/服务器 | Ampere Altra（Azure Dpsv5/Epsv5 等 Arm VM）、Azure Cobalt 100（Neoverse N2） | Azure Arm VM 能跑 Windows 11 ARM64；Windows Server ARM64 有没有正式出售以官方说明为准 |
| 开发机 | Windows Dev Kit 2023（"Project Volterra"）、Snapdragon X 开发套件 | 社区项目也能在树莓派等板子上跑，但需要第三方 UEFI 固件，微软不支持 |

### 固件：只认 UEFI + ACPI，不支持 Device Tree

Linux arm64 有两套硬件描述：嵌入式和 SoC 一般用 **Device Tree**（`.dtb`，bootloader 传进来），服务器则按 Arm SystemReady（以前叫 SBSA/SBBR，现在叫 BSA/BBR）走 **UEFI + ACPI**。**Windows 只支持后一种**。它没有 DT 解析器，要求固件提供 UEFI 运行时服务和一套 ACPI 表：

| ACPI 表 | 描述 | Linux arm64（ACPI 模式）同样使用 |
|---|---|---|
| MADT | GIC distributor/redistributor、每个 CPU 的 GICC 条目 | 是 |
| GTDT | Generic Timer（含看门狗） | 是 |
| IORT | SMMU 及设备流 ID 的映射 | 是 |
| DBG2 / SPCR | 内核调试端口 / 串口控制台 | 是（SPCR 用作 earlycon） |
| DSDT/SSDT | 设备命名空间、`_HID`、电源方法 | 是 |

所以，一块"只有 DT 的 ARM 板子"在 Linux 上能直接用，在 Windows 上就不行。另外，Windows 驱动靠 ACPI `_HID`/`_CID` 匹配 INF，相当于 Linux ACPI 驱动的 `acpi_device_id`，不会去匹配 DT 的 `compatible` 字符串。SoC 专有外设（GPIO、I2C、SPI 控制器）由 Qualcomm 等厂商的驱动包提供，大致类似 Linux 下厂商 BSP 的处境。区别是 Windows 没有"mainline 合并"这条路，驱动只能跟着 OEM 镜像或 Windows Update 分发。

### 中断、计时器、IOMMU

- **GIC**（Generic Interrupt Controller，v3 及以上）相当于 x86 的 APIC。HAL 把 IRQL 映射到 GIC 的优先级机制上（具体实现以 Windows Internals 为准）。IRQL、DPC、ISR 的概念和 x64 一样，见 [内核机制](12-kernel-mechanisms.md)。
- **Generic Timer**：每个核都有一个按固定频率递增的计数器（`CNTVCT_EL0`，EL0 可读），作用类似 x86 的 invariant TSC。HAL 选时钟源时，ARM64 上会优先用它而不是 HPET/RTC。`QueryPerformanceCounter` 基于它实现，`QueryPerformanceFrequency` 返回的值随平台而定，**不要写死**。Linux 上对应的是 `arch_timer` 和 vDSO `clock_gettime`。
- **SMMU**（v3）相当于 x86 的 VT-d/AMD-Vi：用于 DMA 重映射（Kernel DMA Protection），也作为 Hyper-V 给设备做 stage-2 隔离的基础。Linux 上对应 `arm-smmu-v3` 驱动加 IOMMU 子系统。
- **异构核心**：部分 Snapdragon 采用大小核设计。调度器通过 `EfficiencyClass` 区分核心类型，可以用 `GetSystemCpuSetInformation` 查到（`SYSTEM_CPU_SET_INFORMATION.CpuSet.EfficiencyClass`）。它的作用大致相当于 Linux 的 EAS 加 `cpu_capacity`。

### 异常级别（EL）与 Windows 组件

```mermaid
flowchart TB
    subgraph NS["Non-secure world"]
        EL0["EL0<br/>用户进程：ARM64 原生 / 仿真 x64 / WOW64 x86<br/>VTL1 trustlet 也在 EL0"]
        EL1["EL1<br/>ntoskrnl + 驱动 = VTL0<br/>securekernel.exe = VTL1"]
        EL2["EL2<br/>hvaa64.exe Hyper-V hypervisor<br/>stage-2 翻译 = SLAT，切分 VTL"]
    end
    subgraph SW["Secure world"]
        TZ["TrustZone 固件 / TEE<br/>Windows 通常不使用"]
    end
    EL3["EL3<br/>Secure monitor 固件"]
    EL0 -->|"svc 系统调用"| EL1
    EL1 -->|"hvc hypercall"| EL2
    EL1 -->|"smc"| EL3
    EL3 --- TZ
```

- **内核在 EL1，用户态在 EL0**，对应 x86 的 ring 0 和 ring 3。系统调用指令是 `svc`（Linux arm64 也是 `svc #0`，调用号放在 `x8`）。Windows 系统调用号同样不稳定，只能通过 `ntdll` 调用。
- **Hyper-V 的 hypervisor 跑在 EL2**（`hvaa64.exe`）。ARM 从设计上就带虚拟化支持，UEFI 和 boot manager 本来就在 EL2 启动，所以 hvloader 可以先把 hypervisor 装在 EL2，再用 `ERET` 降到 EL1 启动 NT 内核。这一点和 x64 不同：x64 是先进 ring 0，再执行 `VMXON` 打开虚拟化。
- **VHE 的对比**：Linux KVM 在支持 VHE（ARMv8.1）的 CPU 上会把**宿主内核整个放到 EL2**，宿主内核本身就是 hypervisor。Hyper-V 是 type-1 架构，root 分区里的 Windows 本身也是一个 guest，跑在 EL1，归 EL2 的 hypervisor 管，所以不需要"宿主内核进 EL2"这种安排。hvaa64 内部有没有使用 VHE 相关特性，公开资料不足，以官方为准。
- **Qualcomm 客户端的特殊情况**（据 WI 第 2 卷第 9 章）：EL2 原本被 Qualcomm 自己的 hypervisor（QHEE）占着，用来隔离 TrustZone 资源。启用 Hyper-V/VBS 时，需要在 Secure Launch 流程里让 QHEE 让出 EL2，交给 Windows hypervisor。
- **VBS 在 ARM64 上同样可用**：HVCI、Credential Guard 和 VTL0/VTL1 的工作方式与 x64 一致，见 [虚拟化与容器](18-virtualization-containers.md) 和 [安全](11-security.md)。注意 VTL 是 hypervisor 用 stage-2 页表做出来的"软件安全世界"，**和 TrustZone 的 Secure world 没有关系**。

### 地址空间与页大小

| | Windows ARM64 | Linux arm64 |
|---|---|---|
| 基本页大小 | **固定 4 KB** | 编译期选择 4K / 16K / 64K（`CONFIG_ARM64_*_PAGES`），各发行版选择不同，例如 RHEL 曾用 64K，Asahi 用 16K |
| 大页 | 2 MB（`MEM_LARGE_PAGES`）及 1 GB 大页 | 取决于 granule：4K 下是 2M/1G，64K 下是 512M |
| VA 宽度 | 48 位；用户空间与 x64 同为 128 TB 量级（以官方文档为准） | 默认 48 位（用户 256 TB），可选 52 位（LVA/LPA） |
| 分配粒度 | `VirtualAlloc` 的分配粒度仍是 64 KB | `mmap` 按页大小对齐 |

只在 Linux 4K 页上测过的代码搬到 Windows 一般不会出问题。反过来，在 Linux 16K/64K 页上能跑的代码，通常也没有对 4K 做特殊假设。页大小请用 `GetSystemInfo().dwPageSize` 查询，不要写死。

## ARM64 ABI：Windows vs AAPCS64（Linux）

Windows ARM64 ABI 以 AAPCS64 为基础，但在几个关键点上改了规则。移植时最容易出错的是 **x18**、**varargs** 和**数据模型**这三处。

| 项 | Windows ARM64 | Linux aarch64（AAPCS64 + LP64） |
|---|---|---|
| 数据模型 | **LLP64**：`long` = 32 位，`long long`/指针 = 64 位 | **LP64**：`long` = 64 位 |
| `wchar_t` | 16 位（UTF-16） | 32 位 |
| `char` 符号 | **signed**（MSVC 在所有平台上都是 signed，`/J` 可以改） | **unsigned**（AAPCS 规定） |
| `long double` | 等同 `double`（64 位） | 128 位 IEEE quad（软件实现） |
| x18 | **保留**：用户态固定指向 **TEB**，内核态指向 **KPCR**。代码绝不能改写它 | AAPCS 称之为 "platform register"。Linux 用户态的 GCC/Clang 默认把它当普通临时寄存器用；内核开启 Shadow Call Stack 后，内核用 `-ffixed-x18` 拿它当 SCS 指针。Android 用户态会保留它 |
| x29 / x30 | FP / LR。ABI 要求维持 frame record 链（`x29` 始终指向 `{saved x29, saved x30}`），快速栈回溯依赖它 | 同样是 FP/LR。是否省略帧指针取决于编译选项，内核开了 `CONFIG_FRAME_POINTER` 就会保留 |
| x8 | 间接返回值地址（大结构体返回） | 相同 |
| x16/x17 | IP0/IP1，链接器 veneer 和 `__chkstk` 会用到 | 相同（PLT 也用） |
| 参数寄存器 | x0–x7、v0–v7 | 相同 |
| **varargs** | `va_list` 就是 `char*`。可变参数函数**完全不用** SIMD/浮点寄存器（MS 文档的规则针对整个函数，固定参数也一样）：浮点值和 HFA 都按整数规则经 x0–x7 和栈传递，便于 `va_arg` 线性遍历 | `va_list` 是一个结构体（含 `__gr_top`/`__vr_top` 等），浮点可变参数放在 v0–v7 |
| 栈对齐 | 16 字节 | 16 字节 |
| red zone | 按 MS 文档，SP 以下 16 字节留给分析/动态打补丁使用，异常和中断不会覆盖它；普通代码**不能**把它当暂存区（以官方文档为准） | AAPCS64 没有 red zone，Linux arm64 也不提供（macOS arm64 有 128 字节） |
| 栈探测 | 分配超过一页时，prolog 调用 `__chkstk`（在 **x15** 里传 "字节数/16"）逐页触碰 guard page | 不靠 guard page 自动扩栈；GCC 的 `-fstack-clash-protection` 只做探测 |
| 展开信息 | PE 的 `.pdata`（`RUNTIME_FUNCTION`）+ `.xdata`。`.pdata` 条目可以直接带 **packed unwind data**（简单函数不需要 `.xdata`）；复杂函数在 `.xdata` 里写 ARM64 专用的 unwind code（如 `save_fplr_x`、`save_regp`、`alloc_s`） | `.eh_frame` / `.debug_frame`，DWARF CFI 字节码 |
| 异常 | SEH，表驱动，和 x64 原理一样（见 [内核机制](12-kernel-mechanisms.md)）。C++ 异常也建立在 SEH 之上 | Itanium C++ ABI（`libgcc_s`/`libunwind`） |

移植时要注意的几点：

- **x18**：自己写的汇编、JIT、协程库（boost.context 之类）、从 Linux 搬过来的 "把 x18 当临时寄存器" 的代码，在 Windows 上都会**破坏 TEB 指针**。之后 `GetLastError`、TLS、SEH 都会出错，表现为随机崩溃。手写汇编时只用 x0–x17、x19–x28。
- **varargs**：给可变参数函数手写汇编 thunk，或者用 `va_arg` 读 `double` 的 FFI 库（libffi、语言运行时），都必须按 Windows 的规则实现。在 Linux 上验证过的代码不能直接搬。
- **`char` 符号和 `long` 宽度**：在 Linux arm64 上测试通过的代码，到 Windows ARM64 上可能同时遇到"`char` 变成有符号"和"`long` 变成 32 位"两个问题，`(long)ptr` 会截断指针。请用 `intptr_t`、`int64_t`、`uint8_t`。
- **JIT 生成的代码**要用 `RtlAddFunctionTable` 注册 ARM64 格式的 `RUNTIME_FUNCTION`，否则异常无法跨过 JIT 帧展开。

## 内存模型：从 x86 TSO 到 ARM 弱序

x86/x64 是 TSO，只有 store→load 可能被重排。ARM64 是**弱序**模型，load/load、load/store、store/store 都可能被重排，只有依赖关系和显式屏障能保证顺序。"在 x64 上一直没出过问题"的无锁代码，到 ARM64 上可能偶发崩溃，原因通常是代码本来就有 data race，只是 TSO 把它掩盖了。

### MSVC 特有的坑：`volatile`

| 开关 | 语义 | 默认 |
|---|---|---|
| `/volatile:ms` | volatile 读 = acquire，volatile 写 = release（编译器会插屏障） | x86/x64 的默认值，**ARM64EC 也是**（为了与 x64 代码语义一致） |
| `/volatile:iso` | 只保证不被编译器优化掉，**不带任何硬件顺序** | **ARM/ARM64（ARM64EC 除外）的默认值** |

x86 上很多老代码靠 `volatile` 做 "flag + 数据" 的发布，在 ARM64 上会直接失效。临时可以加 `/volatile:ms` 挽救，但这会让所有 volatile 访问都带上屏障，影响性能。正确做法是改用 C++ `std::atomic`、C11 `<stdatomic.h>`（MSVC 从 VS 2022 17.5 起作为实验特性提供，以官方文档为准），或者下面的 Win32 helper。（[同步与 IPC](05-sync-ipc.md) 已简单提过这一点。）

### Windows 原语与 Linux 对照

| 语义 | Windows（用户态/内核态） | Linux 内核 | C11/C++ |
|---|---|---|---|
| 全屏障 RMW | `InterlockedIncrement`、`InterlockedCompareExchange`…（ARM64 上是完整屏障语义，生成代码通常带 `dmb ish`） | `atomic_inc_return()`、`cmpxchg()`（fully ordered） | `memory_order_seq_cst` |
| acquire / release RMW | `InterlockedIncrementAcquire`/`...Release`，或者编译器内建 `_InterlockedIncrement_acq`/`_rel` | `atomic_*_acquire`/`_release` | `memory_order_acquire/release` |
| 无屏障 RMW | `InterlockedIncrementNoFence`、`_InterlockedIncrement_nf` | `atomic_*_relaxed` | `memory_order_relaxed` |
| acquire 读 / release 写 | `ReadAcquire`、`WriteRelease`（还有 `ReadNoFence`/`WriteNoFence`，以及 64 位和指针版本，定义在 `winnt.h`） | `smp_load_acquire`、`smp_store_release` | `atomic_load_explicit(..., acquire)` |
| 只防编译器重排 + 单次访问 | `ReadNoFence`/`WriteNoFence`、`__iso_volatile_load32` 等 | `READ_ONCE`/`WRITE_ONCE` | relaxed atomic |
| 全屏障 | `MemoryBarrier()`（ARM64 上是 `dmb ish`）；内核用 `KeMemoryBarrier()` | `smp_mb()` | `atomic_thread_fence(seq_cst)` |
| 原始指令 | `__dmb(_ARM64_BARRIER_ISH)`、`__dsb(_ARM64_BARRIER_SY)`、`__isb(_ARM64_BARRIER_SY)` | `dmb(ish)`、`dsb(sy)`、`isb()` | 无 |
| 编译器屏障 | `_ReadWriteBarrier()`（已弃用，推荐用 atomic） | `barrier()` | `atomic_signal_fence` |

正确的发布/订阅写法：

```c
#include <windows.h>

static int g_payload;
static LONG g_ready;          // published flag

void Producer(void)
{
    g_payload = 42;                      // plain store
    WriteRelease(&g_ready, 1);           // release store (stlr in recent SDKs): payload visible before flag
}

int Consumer(void)
{
    while (ReadAcquire(&g_ready) == 0)   // acquire load (ldar): later loads stay after this
        YieldProcessor();                // 'yield' hint on ARM64
    return g_payload;                    // guaranteed to see 42
}
```

### LSE 原子指令

- ARMv8.0 只有 LL/SC（`ldaxr`/`stlxr` 循环）。ARMv8.1 加入了 **LSE**（`cas`、`ldadd`、`swp` 等），在高争用下比 LL/SC 快得多。
- Linux 的做法是运行时检测：内核用 alternatives 打补丁，用户态 GCC 10+ 默认 `-moutline-atomics`，通过 helper 函数在运行时选择 LSE 或 LL/SC。
- MSVC 默认生成 ARMv8.0 代码，用 `/arch:armv8.1`（及更高）可以让 `Interlocked*` 直接生成 LSE 指令。Windows 11 24H2 被广泛报道为**要求 CPU 支持 ARMv8.1 原子指令**，导致一些老的 v8.0 SoC 无法升级，具体以微软的硬件要求为准。所以面向新版 Windows 的二进制，可以评估直接开启 `/arch:armv8.1`。

### 自修改代码与 I-cache

x86 的 I-cache 和 D-cache 对自修改代码是一致的。ARM64 **不是**：写完代码以后必须调用 `FlushInstructionCache(GetCurrentProcess(), addr, size)` 才能执行，相当于 Linux 的 `__builtin___clear_cache`。JIT 或 hook 库从 x64 移植过来时，经常漏掉这一步。

## 仿真与混合二进制

| 在 ARM64 Windows 上运行 | 机制 | 目录 |
|---|---|---|
| ARM64 原生 | 直接执行 | `System32`（Win11 上系统 DLL 多为 ARM64X，见下） |
| ARM32（Thumb-2） | WOW64 + `wowarmhw.dll`，硬件直接执行 AArch32 | `SysArm32`（Win11 24H2 起已移除 ARM32 支持，以官方说明为准） |
| x86 32 位 | WOW64 + `xtajit.dll` JIT 翻译，翻译结果由 XtaCache 服务持久缓存 | `SysWOW64`；另有存放 CHPE DLL 的 `SyChpe32`（Win10 on ARM 引入） |
| x64 | **不是 WOW64**：Windows 11 起在原生 64 位进程里做 x64→ARM64 动态翻译（24H2 起官方称该仿真器为 Prism） | 使用 `System32` 中 ARM64X 二进制的 ARM64EC 部分 |

- **CHPE**（Compiled Hybrid PE）：Win10 on ARM 为加速 x86 仿真，把一部分 32 位系统 DLL 预编译成"x86 外壳 + ARM64 内部代码"的混合 PE，放在 `SyChpe32`。仿真器遇到 CHPE 页面直接原生执行。
- **ARM64EC**（Emulation Compatible）：Win11 引入的 ABI，ARM64 代码遵循与 x64 兼容的调用约定和寄存器映射，因此**同一进程中** x64 代码（被仿真）和 ARM64EC 代码（原生）可以互相调用。应用可以逐个模块迁移到 ARM64。
- 对照 Linux：`qemu-user` + `binfmt_misc` 是"整个进程跑在翻译器里、系统调用转发给宿主内核"，和 xtajit / x64 仿真的思路一样；但 Linux 需要一整套目标架构的 sysroot（`/usr/x86_64-linux-gnu` 或 chroot），而 Windows 让被仿真代码直接调用系统提供的混合/EC 二进制，跨架构边界在系统 DLL 内部就落地到原生代码。FEX-Emu、box64 的"thunk 到宿主原生库"思路与 ARM64EC 更接近。

### ARM64X 与加载规则

**ARM64X** 指一个 PE 文件里同时包含两套代码和元数据：一套给原生 ARM64 进程用，一套是 ARM64EC 加 x64 视图，给仿真的 x64 进程用。加载器根据进程类型，用一张 "dynamic value relocation table" 把文件头和导入导出表切换到对应视图。系统 `System32` 下的大多数 DLL 就是靠这个机制做到"只放一份"的。

```mermaid
flowchart LR
    subgraph PA64["原生 ARM64 进程"]
        A1["ARM64 EXE"]
    end
    subgraph PEC["x64 / ARM64EC 进程"]
        E1["x64 EXE（仿真）或 ARM64EC EXE"]
    end
    subgraph PX86["WOW64 x86 进程"]
        X1["x86 EXE（xtajit）"]
    end
    D64["ARM64 DLL"]
    DX["ARM64X DLL<br/>ARM64 视图 + EC/x64 视图"]
    DEC["ARM64EC DLL"]
    D8664["x64 DLL"]
    D86["x86 DLL / CHPE"]
    A1 --> D64
    A1 --> DX
    E1 --> DX
    E1 --> DEC
    E1 --> D8664
    X1 --> D86
```

规则：**原生 ARM64 进程不能加载 x64 DLL**，x64/EC 进程也不能加载纯 ARM64 DLL。插件宿主必须和插件的架构一致。如果一个 DLL 需要同时服务两类进程，就编成 ARM64X。

构建方式（MSVC）：

```bat
:: ARM64EC object files
cl /c /arm64EC foo.c /Fo:foo_ec.obj
:: native ARM64 object files (from an x64_arm64 or arm64 dev prompt)
cl /c foo.c /Fo:foo_a64.obj
:: link both into one ARM64X DLL
link /dll /machine:arm64x foo_a64.obj foo_ec.obj /out:foo.dll
```

另外还有 "ARM64X pure forwarder"：一个很小的 DLL，按进程类型把导出转发给一个 ARM64 DLL 或一个 x64/EC DLL，适合已经各自编好两份二进制的项目（细节以 MS Learn "Build ARM64X binaries" 为准）。

**和 Linux/macOS 对比**：Linux 没有 fat binary。ELF 只有一个 `e_machine`，多架构共存靠 multiarch 目录（`/usr/lib/aarch64-linux-gnu`）加 qemu-user/binfmt_misc。macOS 的 universal binary（Mach-O fat，`lipo`）把几份完整映像拼在一起，比较接近 ARM64X 的用途，但 ARM64X 不止于此：它的 EC 部分和 x64 代码**可以在同一个进程里互相调用**，这是 Rosetta 2 做不到的（Rosetta 进程只能全部是 x86_64）。

## 安全特性

| 特性 | Windows ARM64 | Linux arm64 |
|---|---|---|
| CFG | 支持（`/guard:cf`），原理与 x64 相同：间接调用前查 bitmap | 无直接对应，最接近的是 BTI 加 Clang CFI |
| XFG | 曾在 x64 上预览，ARM64 上的状态未见公开说明，基本可以视为未启用 | 无 |
| **PAC**（指针认证，v8.3） | MSVC 有 `/guard:signret`，用 `pacibsp`/`autibsp` 签名返回地址（以官方文档为准）。系统组件是否全面启用、内核是否使用 PAC，公开资料有限 | 用户态从 5.0 起支持（`-mbranch-protection=pac-ret`），内核 PAC 从 5.7 起；各发行版普遍启用 |
| **BTI**（v8.5） | 未见 Windows 正式支持 BTI 的公开说明（以官方为准） | 5.8 起支持；ELF 用 `GNU_PROPERTY_AARCH64_FEATURE_1_BTI` 标记，`PROT_BTI` |
| MTE（v8.5 内存标签） | 未见支持 | 5.10 起支持用户态 MTE（`PROT_MTE`，`prctl`），Android 也在使用 |
| 影子栈 | x64 用 Intel CET 实现硬件影子栈（"Hardware-enforced Stack Protection"），ARM64 **没有 CET**。ARM 的对应物是 v9.4 的 GCS（Guarded Control Stack），Windows 是否支持未见公开说明 | Linux 6.13 起支持 arm64 GCS 用户态影子栈 |
| HVCI / VBS | 支持，和 x64 一样（见上文） | 无主流等价物 |

总结：Linux arm64 在 PAC/BTI/MTE/GCS 这些"ARM 架构原生"的防护上进展更快。Windows ARM64 更依赖平台无关的机制，例如 CFG、ACG/CIG（见 [安全](11-security.md)）和 hypervisor 强制的 HVCI。

## 开发实践与检测

### 工具链

- **MSVC**：从 x64 主机交叉编译，用 `vcvarsall.bat x64_arm64`；在 ARM64 机器上原生编译，用 `vcvarsall.bat arm64`（VS 2022 17.4 起提供原生 ARM64 版本的工具链）。CMake 用 `-A ARM64` 或 `-A ARM64EC`。目标平台名是 `ARM64` 和 `ARM64EC`。
- **clang-cl / LLVM**：`--target=aarch64-pc-windows-msvc`，较新的版本也支持 `arm64ec-pc-windows-msvc`。MinGW-w64 的 LLVM 工具链（llvm-mingw）也能编译 `aarch64-w64-mingw32`，GCC 对 Windows ARM64 的支持还在推进中（以上游状态为准）。
- **预定义宏**（最容易出错的地方）：

| 目标 | 定义的宏 |
|---|---|
| x86 | `_M_IX86`、`_WIN32`（不定义 `_WIN64`） |
| x64 | `_M_X64`、`_M_AMD64`、`_WIN64` |
| ARM64 | `_M_ARM64`、`_WIN64` |
| ARM64EC | `_M_ARM64EC`、**`_M_X64`、`_M_AMD64`**、`_WIN64`，但**不定义** `_M_ARM64` |
| Linux aarch64（GCC/Clang） | `__aarch64__`；Clang 编 Windows 目标时也会定义 `__aarch64__` |

因为 ARM64EC 会定义 `_M_X64`，`#ifdef _M_X64` 分支里的 SSE/AVX 内联汇编和内建函数在 EC 构建下也会被选中。正确写法是先判断 `_M_ARM64EC`，或者用 `#if defined(_M_ARM64) || defined(_M_ARM64EC)` 选择 NEON 路径。MSVC 为 EC 提供了部分 x64 内建函数的软件实现（"softintrin"），能编译通过，但性能较差（以官方文档为准）。

### SIMD：NEON

- 头文件：MSVC 是 `<arm64_neon.h>`，也可以直接用 `<arm_neon.h>`，函数名基本遵循 ACLE（`vaddq_f32`、`vld1q_u8`…），因此和 Linux 的 NEON 代码大部分能共用。MSVC 内部的向量类型基于 `__n128`，个别写法（如用花括号初始化向量）和 GCC 不同。
- 从 SSE 移植：可以用 `sse2neon`（单头文件，把 `_mm_*` 映射到 NEON）先跑通，热点再手工改写。注意 NEON 没有 `movemask`，常见替代方案是 `vshrn` 窄化或逐位与再水平加。
- SVE/SVE2：Windows 的支持状态以官方为准。目前的客户端 Snapdragon X（Oryon）**不支持 SVE**，所以别把在 Graviton/Neoverse 上验证过的 SVE 代码路径直接搬过来。

### 运行时检测：我在什么机器、什么进程里？

被仿真的 x64 进程里，`GetNativeSystemInfo` 等 API 可能会"配合仿真"，报告 x64（以官方文档为准）；`%PROCESSOR_ARCHITECTURE%` 在 WOW64 进程里是 `x86`，在仿真 x64 进程里是 `AMD64`。获取真实主机架构的推荐方式是用 `IsWow64Process2` 的 `nativeMachine` 输出：

```c
#define _WIN32_WINNT 0x0A00
#include <windows.h>
#include <stdio.h>

int main(void)
{
    USHORT procMachine = 0, nativeMachine = 0;
    // Windows 10 1511+; works on any process handle with PROCESS_QUERY_LIMITED_INFORMATION.
    if (!IsWow64Process2(GetCurrentProcess(), &procMachine, &nativeMachine)) {
        printf("IsWow64Process2 failed: %lu\n", GetLastError());
        return 1;
    }
    // procMachine is IMAGE_FILE_MACHINE_UNKNOWN unless this is a WOW64 (32-bit) process, e.g.
    //   0x014c (I386) on 0x8664 (AMD64)   -> x86 under WOW64 on x64
    //   0x0000 (not WOW64) on 0xAA64      -> ARM64 or emulated x64 on ARM64
    printf("native=0x%04x wow64-guest=0x%04x\n", nativeMachine, procMachine);

    // Windows 11+: the machine this process actually runs as
    // (AMD64 for an emulated x64 / ARM64EC process on an ARM64 host).
    PROCESS_MACHINE_INFORMATION pmi = { 0 };
    if (GetProcessInformation(GetCurrentProcess(), ProcessMachineTypeInfo,
                              &pmi, sizeof(pmi)))
        printf("process machine=0x%04x\n", pmi.ProcessMachine);

    // Windows 11+: can this host run x64 user-mode code?
    MACHINE_ATTRIBUTES attrs = 0;
    if (SUCCEEDED(GetMachineTypeAttributes(IMAGE_FILE_MACHINE_AMD64, &attrs)))
        printf("x64: user=%d kernel=%d wow64=%d\n",
               !!(attrs & UserEnabled), !!(attrs & KernelEnabled),
               !!(attrs & Wow64Container));
    return 0;
}
```

在 ARM64 主机上，x64 的结果通常是 `user=1 kernel=0`：可以跑 x64 用户态程序，但**不能加载 x64 驱动**。在 Linux 上做同样的判断，一般用 `uname -m` 或 `getauxval(AT_HWCAP)`（检测 `HWCAP_ATOMICS` 等特性）。Windows 上检测 CPU 特性用 `IsProcessorFeaturePresent(PF_ARM_V81_ATOMIC_INSTRUCTIONS_AVAILABLE)` 之类的常量（具体常量名以 `winnt.h` 为准）。看别的进程是什么架构：任务管理器"详细信息"页加"平台"列，或 Process Explorer（≈ `file /proc/<pid>/exe`）。

### 驱动、虚拟化与生态

- **驱动必须是原生架构**。内核态没有任何仿真，x64 的 `.sys` 无法在 ARM64 上加载，32 位驱动也无法在 64 位系统上加载。WDK 支持 ARM64（KMDF/UMDF），ARM64 驱动同样要求签名，HVCI 默认开启时还必须兼容 HVCI。实际上，打印机/扫描仪驱动、VPN 客户端、杀毒软件和游戏反作弊的内核组件，是 Windows on ARM 最常见的兼容障碍。用户态 UMDF 驱动和 IPP 无驱动打印可以绕过一部分问题。Linux 也一样，内核模块必须和内核同架构，只是 Linux 驱动大多随源码进主线，这个问题很少显现。
- **WSL2** 在 ARM64 上运行的是 **aarch64 Linux 内核**和 arm64 发行版。想在里面跑 x86_64 Linux 程序，需要自己配置 `qemu-user-static` + binfmt_misc，Windows 的 x64 仿真**不会**介入 Linux 进程。
- **Hyper-V on ARM64** 只能运行 **ARM64 客户机**（第 2 代 / UEFI VM），没有跨架构的整机仿真，跑 x64 VM 需要用 QEMU TCG 之类的软件仿真。容器方面，Linux arm64 容器通过 WSL2 运行（Docker Desktop 已提供 Windows ARM64 版本，以官方说明为准）；Windows 容器在 ARM64 上的支持很有限。
- **语言运行时**：.NET 6+ 原生支持 ARM64；Python 官方提供 ARM64 安装包（3.11 起），但很多第三方包缺少 `win_arm64` wheel；Node.js 提供 `win-arm64` 构建；Rust 的 `aarch64-pc-windows-msvc` 是 Tier 1（以各项目当前状态为准）。Electron、Chromium 和 VS Code 都有原生 ARM64 版本。

### 调试

- WinDbg 有原生 ARM64 版本，可以调试 ARM64、ARM64EC、仿真的 x64 和 WOW64 x86 进程。寄存器为 `x0`–`x28`、`fp`（x29）、`lr`（x30）、`sp`、`pc`、`cpsr`，可以用 `r x18` 看到 TEB 地址，和 `!teb` 的结果一致。
- `k` 系列命令依靠 `.pdata`/`.xdata` 展开调用栈，没有展开信息时退回到 x29 帧链。如果代码改写过 x29，或者 JIT 代码没有注册函数表，调用栈就会断。
- WOW64 x86 进程用 `.effmach x86` / `!wow64exts.sw` 切换视图（ARM64 主机上也一样）；仿真 x64 代码的视图切换方式以 WinDbg 文档为准。重定向后的实际文件/注册表路径用 ProcMon 看（≈ `strace -e trace=file`）。
- 硬件断点和观察点由 ARM 调试寄存器提供（数量随 SoC 不同）。`perf` 的替代品是 WPR/WPA，Arm 的 PMU 计数器可以通过 ETW 的 PMC 采样获取（支持程度取决于平台），见 [工具与调试](20-tools-debugging.md)。

## 性能与常见坑

### 仿真开销集中在哪里

| 场景 | 原因 | 对策 |
|---|---|---|
| 启动后第一次执行 | 需要 JIT 翻译。x86 的翻译结果由 XtaCache 缓存到磁盘，x64 仿真也有类似缓存 | 二次启动会快很多，评测时要区分冷启动和热启动 |
| 运行在仿真器里的 JIT（如 x64 版 Java、JS 引擎） | 生成 x64 代码后还要再翻译一次；自修改代码会让已翻译的块失效 | 换用原生 ARM64 运行时（JDK、Node、.NET 都有） |
| 内存序 | x86 的 TSO 语义需要在 ARM 上用屏障或 `ldar`/`stlr` 模拟。仿真器默认会用启发式方法省掉一部分屏障 | 应用属性 → 兼容性 → "Windows 仿真设置"中可以调多核模式（Fast / Strict / Very strict / 强制单核），在严格程度和速度之间取舍；出现偶发数据错乱时可以先调严格排查 |
| x64 ↔ ARM64EC 边界 | 每次跨越都要经过 thunk（exit/entry thunk）转换调用约定 | 把频繁互调的模块放在同一侧；热点模块优先迁移到 EC |
| SIMD | 仿真器长期只支持到 SSE4.2 左右。微软在 2024–2025 年为 Prism 加上了 AVX/AVX2（以及 BMI/FMA 等）仿真，最初只对部分应用或在设置中开放，具体范围以官方说明为准 | 程序要按 CPUID 动态选择代码路径，不要假设有 AVX；最好直接提供 NEON 原生路径 |

### 混合进程的陷阱

- **插件架构**：宿主进程是哪种架构，插件就必须是哪种架构（见上面的加载矩阵；WOW64 下的 32/64 位同理）。典型例子：原生 ARM64 版 Office/Photoshop/DAW 无法加载只有 x64 版本的插件，所以有些应用会选择保留 x64/EC 版本。ARM64EC 的设计目的之一就是让宿主逐步迁移，同时保留加载 x64 插件的能力。
- **注入和 hook**：x64 hook 库对 EC 进程中的 ARM64EC 函数打 x64 风格的 inline patch 会出问题。EC 函数有专门的 "fast-forward sequence"，用来让 x64 hook 工具也能工作，但不要依赖这类细节。
- **ARM64EC 的寄存器限制**：EC 代码要和 x64 上下文互相映射，所以部分 ARM64 寄存器（如 x13、x14、x23、x24、x28 和 v16–v31）在 EC 代码中不可用，手写汇编要遵守 EC 的规则（以 MS Learn "ARM64EC ABI" 为准）。
- **安装路径**：同一台机器上 `Program Files` 和 `Program Files (x86)` 之外还有 `Program Files (Arm)`（存放 ARM32 程序，已逐渐废弃）。安装程序按架构判断安装路径时，要用上面的运行时检测，不要依赖 `PROCESSOR_ARCHITECTURE` 环境变量。

## 速查：Linux → Windows

| Linux | Windows |
|---|---|
| `CONFIG_IA32_EMULATION` + `compat_sys_*` | WOW64：用户态 `wow64.dll` thunk |
| i386 multiarch / multilib（`/usr/lib32`） | `SysWOW64` + 注册表 `WOW6432Node` + 文件系统重定向 |
| `file`、`readelf -h`（`e_machine`） | `dumpbin /headers`（`IMAGE_FILE_HEADER.Machine`） |
| DT 或 ACPI | 只支持 ACPI（+ UEFI） |
| KVM（VHE 下宿主内核在 EL2） | Hyper-V `hvaa64` 在 EL2，root 分区在 EL1 |
| 4K/16K/64K 页 | 只支持 4K |
| LP64、`char` unsigned、x18 可用 | LLP64、`char` signed、x18 = TEB |
| `.eh_frame` | `.pdata`/`.xdata`（packed unwind） |
| `-moutline-atomics` | `/arch:armv8.1` 或默认 LL/SC |
| `smp_load_acquire` / `READ_ONCE` | `ReadAcquire` / `ReadNoFence` |
| `__builtin___clear_cache` | `FlushInstructionCache` |
| `uname -m`、`getauxval(AT_HWCAP)` | `IsWow64Process2`、`IsProcessorFeaturePresent` |
| qemu-user + binfmt_misc | xtajit（x86）/ Prism（x64）+ ARM64EC |
| macOS universal binary（最接近的类比） | ARM64X |
| PAC/BTI/MTE/GCS | CFG、HVCI；PAC 部分支持 |

## 延伸阅读

如果你只是要把一个 x64 应用跑在 ARM64 上：先用 Prism 直接运行，然后逐个处理阻碍迁移的组件（驱动、插件），把热点模块迁移到 ARM64EC，最后再整体切换到原生 ARM64。

- Windows Internals 7th Part 2, Ch.8 System mechanisms — "WoW64 (Windows-on-Windows)"：WoW64 core、文件系统与注册表重定向、x86 on AMD64 模拟、系统调用与异常分发、"ARM32 simulation on ARM64" 与 "X86 simulation on ARM64"（xtajit、XtaCache、CHPE）；以及 Hardware side-channel / memory models、时钟源选择（Generic Timer）
- Windows Internals 7th Part 2, Ch.9 Virtualization technologies：The Windows hypervisor on ARM64（EL0–EL3、TrustZone、QHEE 与 Secure Launch）
- Windows Internals 7th Part 1, Ch.2/Ch.4：系统调用分发、ARM64 上的异构调度（EfficiencyClass）；Ch.3：进程创建中 WOW64 相关步骤、KnownDLLs/KnownDlls32
- Microsoft Learn："File System Redirector"、"Registry Redirector"、"Overview of ARM64 ABI conventions"、"ARM64 exception handling"（packed unwind、unwind codes）、"Understanding Arm64EC ABI and assembly code"、"Build Arm64X binaries"、"/volatile (volatile Keyword Interpretation)"、"How emulation works on Arm"、`IsWow64Process2`、`GetMachineTypeAttributes`、"Windows on Arm" 驱动开发文档
- Arm：AAPCS64、Arm SystemReady（BSA/BBR）规范、Arm ARM（内存模型、PAC/BTI/MTE/GCS）
- Linux：`Documentation/arm64/`（`booting.rst`、`acpi_object_usage.rst`、`memory.rst`、`pointer-authentication.rst`）、`Documentation/memory-barriers.txt`
- 本书相关章节：[02 API 约定](02-api-conventions.md)（LLP64）、[进程与线程](04-process-thread.md)（DLL 加载器）、[目录布局与软件部署](19-layout-deployment.md)（`System32`/`SysWOW64`、`Program Files (x86)`）
