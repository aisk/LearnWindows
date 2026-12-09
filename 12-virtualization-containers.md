# 12 虚拟化与容器

Windows 的虚拟化不只是“跑 VM”：现代 Windows 10/11 默认开启 VBS 后，**你的宿主 Windows 本身就运行在 Hyper-V 之上**。本章从 Hyper-V 架构讲起，到 VBS/安全内核、Windows 容器，再到 WSL1/WSL2。

## 1. Hyper-V 架构：更像 Xen，而不是 KVM

先给结论：**Hyper-V ≈ Xen**（type-1 微内核式 hypervisor + 特权管理域），**不是 KVM**（宿主内核即 hypervisor）。

```mermaid
flowchart TB
    subgraph Root["Root partition: host Windows"]
        RU["user: vmms.exe VM Management Service<br/>vmwp.exe ×N, one per VM, device emulation ≈ QEMU<br/>vmcompute.exe HCS"]
        RK["kernel: vid.sys, WinHvr.sys, vmbusr.sys<br/>VSPs: storvsp, vmswitch/netvsp ..."]
        RU --> RK
    end
    subgraph Child["Child partition: guest"]
        CU["apps"]
        CK["kernel: vmbus.sys / hv_vmbus<br/>VSCs: storvsc, netvsc ..."]
        CU --> CK
    end
    RK <-->|"VMBus: shared memory rings + SynIC interrupts"| CK
    HV["Hypervisor: hvix64.exe Intel / hvax64.exe AMD / hvaa64.exe ARM64<br/>loaded by hvloader at boot, before the NT kernel<br/>owns VMX/SVM root mode, SLAT EPT/NPT, VP scheduling"]
    RK -->|"hypercalls"| HV
    CK -->|"hypercalls"| HV
```

| 概念 | Hyper-V | Xen | KVM/QEMU |
|---|---|---|---|
| Hypervisor 类型 | Type-1，独立二进制 | Type-1 | 宿主 Linux 内核 + kvm.ko |
| 特权管理域 | **root partition**（宿主 Windows 也是一个分区） | dom0 | 宿主本身 |
| 客户机 | child partition | domU | 普通进程（QEMU）里的 vCPU 线程 |
| 每 VM 用户态设备模型 | `vmwp.exe` | qemu-dm / 设备模型 | `qemu-system-x86_64` |
| 内核侧 VM 管理驱动 | VID（Virtualization Infrastructure Driver，`vid.sys`） + WinHvr | privcmd | `/dev/kvm` |
| 半虚拟化 I/O 总线 | **VMBus**：VSP（后端，root）/VSC（前端，guest） | split drivers: netback/netfront, blkback/blkfront | **virtio**（virtqueue） |
| 超调用 | hypercall（hypercall page 上的 `vmcall`/`vmmcall`），规范 = **Hyper-V TLFS**（公开） | hypercall | 很少用（`kvm_hypercall`），多走 MMIO/PIO |
| 半虚拟化“开悟” | enlightenments（synthetic timers、SynIC、APIC assist、TLB flush hypercall…） | PV ops | kvmclock、PV EOI 等 |

**关键差别（类比失效处）**：
- KVM 中宿主内核**就是** hypervisor，能随意读写客户机内存。Hyper-V 中宿主 Windows 只是一个特权更高的分区，它看到的“物理内存”是经过 SLAT 的 GPA；hypervisor 可以把某些内存（VTL1、受保护 VM）对 root **藏起来**。这是 VBS 的基础。
- Hyper-V 启用后，宿主 Windows 的 NT 内核运行在 VMX non-root 模式下，所以**所有**宿主代码都有少许虚拟化开销，也会影响其它需要 VT-x 的软件（老版 VirtualBox/VMware 曾因此无法工作，现在它们改用下面的 WHP API）。
- Linux 作为 Hyper-V 客户机时，主线内核自带 `hv_vmbus`、`hv_netvsc`、`hv_storvsc`、`hv_balloon`、`hv_utils`（KVP、时间同步、关机）等，对应 Windows 客户机里的 VSC/Integration Services。Linux 也实现了 Hyper-V enlightenments（`arch/x86/hyperv/`），KVM 也能**模拟** Hyper-V 接口（`hv_*` CPU flags）来加速 Windows 客户机。

### VMBus

VSP/VSC 之间通过 VMBus **channel** 通信：每个 channel = 客户机与 root 之间共享的一对环形缓冲（ring buffer） + 通过 SynIC（synthetic interrupt controller）发出的信号。数据路径上的大块缓冲用 GPADL（guest physical address descriptor list）描述并共享。概念上与 virtqueue 一样（共享内存描述符环 + 通知），区别是 VMBus 的 channel 由 root 的 vmbusr 统一 offer、客户机枚举，类似一个“总线”而非 PCI 设备集合。

模拟设备（老式 IDE、i8042、VGA、legacy NIC）由 vmwp.exe 在用户态处理 intercept（I/O port / MMIO 访问）——就像 QEMU。Generation 2 VM（UEFI）几乎全部走 synthetic 设备，模拟设备极少。

### 观察

- `Get-VM`、`Get-VMHost`、`Get-VMNetworkAdapter`（Hyper-V PowerShell 模块，背后是 WMI `root\virtualization\v2`）
- `bcdedit /enum {current}` 里的 `hypervisorlaunchtype`；`systeminfo` 末尾 “A hypervisor has been detected”
- `msinfo32` → “Virtualization-based security” 一行；Process Explorer 中的 `vmmem`/`vmmemWSL` 进程（代表 VM 内存的 minimal process）
- `Microsoft-Windows-Hyper-V-*` ETW providers / 事件日志；WinDbg 可同时调 hypervisor（需要特殊启动配置）

## 2. WHP：Windows 上的“KVM ioctl 接口”

Windows Hypervisor Platform（WHP，可选功能 “Windows Hypervisor Platform”）让第三方 VMM 在 Hyper-V 之上运行自己的设备模型：QEMU（`-accel whpx`）、VirtualBox 6+、VMware Workstation 15.5+（“Host VBS mode”）、Android Emulator 等都在用。实现上在 `WinHvPlatform.dll`（以及做 MMIO 指令模拟的 `WinHvEmulation.dll`），通过 IOCTL 发给 VID 的 `\Device\VidExo`，创建的分区称为 **EXO partition**。

| KVM | WHP |
|---|---|
| `open("/dev/kvm")`, `KVM_CREATE_VM` | `WHvCreatePartition` |
| `KVM_SET_*` / `KVM_ENABLE_CAP` | `WHvSetPartitionProperty`，然后 `WHvSetupPartition` |
| `KVM_CREATE_VCPU` | `WHvCreateVirtualProcessor` |
| `KVM_SET_USER_MEMORY_REGION` | `WHvMapGpaRange`（宿主 VA → GPA） |
| `KVM_SET_REGS/SREGS` | `WHvSetVirtualProcessorRegisters` |
| `KVM_RUN` + `kvm_run->exit_reason` | `WHvRunVirtualProcessor` + `WHV_RUN_VP_EXIT_CONTEXT.ExitReason` |
| `KVM_CHECK_EXTENSION` | `WHvGetCapability` |

```c
// Minimal skeleton (error handling elided). Link WinHvPlatform.lib.
#include <windows.h>
#include <WinHvPlatform.h>

void run_guest(void* guestMem, UINT64 memSize) {
    WHV_PARTITION_HANDLE part;
    WHvCreatePartition(&part);

    WHV_PARTITION_PROPERTY prop = {0};
    prop.ProcessorCount = 1;
    WHvSetPartitionProperty(part, WHvPartitionPropertyCodeProcessorCount, &prop, sizeof(prop));
    WHvSetupPartition(part);

    // guestMem: page-aligned, e.g. from VirtualAlloc; becomes GPA 0..memSize
    WHvMapGpaRange(part, guestMem, 0, memSize,
                   WHvMapGpaRangeFlagRead | WHvMapGpaRangeFlagWrite | WHvMapGpaRangeFlagExecute);
    WHvCreateVirtualProcessor(part, 0, 0);
    // ... WHvSetVirtualProcessorRegisters(part, 0, names, count, values) to set RIP/CS/CR0...

    for (;;) {
        WHV_RUN_VP_EXIT_CONTEXT ctx;
        WHvRunVirtualProcessor(part, 0, &ctx, sizeof(ctx));   // blocks, like ioctl(KVM_RUN)
        if (ctx.ExitReason == WHvRunVpExitReasonX64Halt) break;
        if (ctx.ExitReason == WHvRunVpExitReasonX64IoPortAccess) {
            /* emulate ctx.IoPortAccess.PortNumber, then advance RIP */
        }
    }
    WHvDeleteVirtualProcessor(part, 0);
    WHvDeletePartition(part);
}
```

## 3. VBS：VTL0 / VTL1、安全内核、HVCI、trustlet

Virtualization-Based Security 利用 hypervisor 在**同一个分区内**再切出不同的“虚拟信任级别”（Virtual Trust Level）。每个 VTL 有自己的 SLAT 视图、自己的 VP 寄存器状态和中断状态；高 VTL 可以限制低 VTL 对内存的访问权限（读/写/执行），而低 VTL（包括 ring 0 的 NT 内核！）无法反过来访问高 VTL。

```mermaid
flowchart TB
    subgraph V0["VTL0: Normal world"]
        U0["ring 3: normal processes"]
        K0["ring 0: ntoskrnl.exe + drivers"]
    end
    subgraph V1["VTL1: Secure world"]
        U1["ring 3: Isolated User Mode IUM trustlets<br/>LsaIso.exe Credential Guard, BioIso.exe<br/>vmsp.exe shielded VM, VBS enclaves ..."]
        K1["ring 0: securekernel.exe + skci.dll"]
    end
    K0 -->|"secure call, VTL switch"| K1
    HV["hypervisor: per-VTL SLAT views"]
    V0 --> HV
    V1 --> HV
```

- **Secure Kernel**（`securekernel.exe`）：精简内核，不跑驱动，只提供 VTL1 的内存管理、调度协助（实际线程调度还是借 NT 的线程，见 “secure threads”）、为 trustlet 提供少量系统调用。VTL0 通过 “secure call”（经 hypervisor 的 VTL 切换）请求它的服务。
- **HVCI（Hypervisor-protected Code Integrity，UI 名“内存完整性 / Memory integrity”）**：内核代码页的签名校验由 VTL1 的 SKCI 完成，并通过 SLAT 强制 **内核 W^X**：可执行的内核页在 EPT 中不可写，可写的不可执行。结果：即使攻击者拿到 VTL0 的任意内核读写，也不能注入/修改内核代码。副作用：不兼容 HVCI 的驱动（例如运行时生成代码的驱动）加载失败。
- **Credential Guard**：NTLM hash、Kerberos TGT 等秘密只存在 `LsaIso.exe`（trustlet）里，`lsass.exe` 只拿到句柄式的引用。mimikatz 对 lsass 的直接 dump 拿不到这些。
- **KDP（Kernel Data Protection）**、**System Guard 运行时证明**、**VBS enclaves**（`CreateEnclave(... ENCLAVE_TYPE_VBS ...)`，Windows 版的“软件 SGX”）、**Hotpatch**（安全内核参与内核热补丁）也建立在 VTL1 之上。
- 观察：`msinfo32` 的 “Virtualization-based security Services Running”；`Get-CimInstance -Namespace root/Microsoft/Windows/DeviceGuard -ClassName Win32_DeviceGuard`；Process Explorer 中 trustlet 显示为 “Secure System” / `LsaIso.exe`，无法读其内存。

**Linux 对照**：主线 Linux 没有完全等价的东西。最接近的是 Android 的 **pKVM**（protected KVM，hypervisor 保护客户机内存不被宿主访问）、以及仍在讨论中的 **Heki / LVBS** 补丁集（用 hypervisor 锁住内核页表权限，思路与 HVCI 相同）；enclave 方面对应 SGX/TDX/SEV。传统的 `CONFIG_STRICT_KERNEL_RWX` 只在内核自身页表层面做 W^X，ring 0 攻击者可以改回去——HVCI 的差别正在于此。

## 4. Windows 容器

### Server silo = job object++

Linux 容器 = namespaces + cgroups + overlayfs + seccomp；Windows 容器的核心原语是 **silo**：一个带额外隔离属性的 **job object**（见 [进程与线程](03-process-thread.md)）。job 本身已提供 cgroup 式的资源限制（CPU rate、内存上限、进程数、I/O 速率），silo 再加上命名空间隔离。silo 的创建是通过 `SetInformationJobObject` 的未公开 information class 完成的；对外只通过 HCS 暴露。

| 隔离维度 | Linux | Windows server silo |
|---|---|---|
| 资源限制 | cgroups v2 | job object limits |
| 文件系统视图 | mount ns + overlayfs | `wcifs.sys`（Windows Container Isolation FS filter）分层 + `bindflt.sys`（bind filter）+ silo 自己的 `\Device`、DOS 设备映射 |
| 命名对象 | IPC ns（只管 SysV/mqueue） | silo 拥有**自己的对象管理器根目录 `\`**：事件、互斥量、ALPC 端口、Section 都隔离（对象可复制、符号链接到宿主或新建） |
| 注册表 | —（配置在文件里） | **VReg**：每个容器自己的一套临时 hive |
| 网络 | net ns + veth + bridge/iptables | 网络 compartment + vNIC，由 **HNS**（Host Networking Service）配置 vSwitch/NAT/WinNAT/overlay |
| 用户 | user ns | 容器内虚拟服务账户（ContainerAdministrator/ContainerUser），各自的 logon session |
| PID | pid ns | **无独立 PID 命名空间**：PID 全局唯一，宿主任务管理器能直接看到容器进程（据我所知如此，未见官方“PID ns”机制） |
| 系统调用过滤 | seccomp | 无对应；靠 silo-aware 的内核组件 |
| 会话/初始化 | PID 1 | Smss 为容器创建新 session，容器内有自己的 `smss/csrss/lsass/services`，`CExecSvc.exe` 负责在容器里执行命令 |
| 内核内的“每容器状态” | `struct net` / pernet ops | **silo context / silo-local storage**（`PsCreateSiloContext`），驱动可按 silo 存私有数据；宿主本身被视为 “host silo”（`PspHostSiloGlobals`） |
| 共享内核数据 | — | `SILO_USER_SHARED_DATA` 覆盖 `KUSER_SHARED_DATA` 中与 OS 镜像相关的字段 |

关键事实：
- **用户态必须是完整的一套 Windows**：容器镜像（`mcr.microsoft.com/windows/nanoserver`、`servercore`、`server`）带着 Windows 用户态，但 **`ntdll.dll` 来自宿主**，因为它和宿主内核的系统调用号绑定。这也是 Windows 容器镜像动辄几百 MB 到数 GB 的原因（对比 Linux 的 `scratch`/`alpine`）。
- **版本耦合**：process isolation 要求容器 OS 版本与宿主内核兼容。历史上必须 build 号完全一致；Windows Server 2022 / Windows 11 起对较新组合放宽（具体兼容矩阵以微软文档为准）。Linux 容器只依赖稳定的 syscall ABI，没有这个问题——Windows 的稳定 ABI 在 Win32/ntdll 层而非 syscall 层（见 [架构](01-architecture.md)）。

### 两种隔离模式

| | Process isolation | Hyper-V isolation |
|---|---|---|
| 内核 | 共享宿主内核（silo） | 每个容器一个轻量 **utility VM**，里面再跑 silo |
| 安全边界 | 微软不视为强安全边界（适合可信负载） | hypervisor 边界（可服务多租户） |
| 版本耦合 | 必须兼容 | 不需要，utility VM 自带匹配的内核 |
| 启动/开销 | 快 | 慢一些，多占内存 |
| Linux 类比 | runc | Kata Containers / gVisor-KVM / Firecracker 容器 |

### 管理栈

```mermaid
flowchart TB
    Top["docker / containerd / nerdctl / Kubernetes kubelet"]
    HCS["HCS: Host Compute Service<br/>vmcompute.exe"]
    HNS["HNS: Host Networking Service"]
    KC["job/silo kernel support<br/>wcifs, bindflt, VReg"]
    KN["vmswitch, WinNAT, WFP"]
    Top -->|"hcsshim Go library"| HCS
    Top -->|"hcsshim"| HNS
    HCS -->|"creates silos, utility VMs, layers"| KC
    HNS -->|"vSwitch, NAT, endpoints, policies"| KN
```

HCS 同时也负责 Hyper-V 轻量 VM（WSL2、Windows Sandbox 的 VM 都是 HCS compute system）。`hcsdiag list`（部分 SKU 带）可列出所有 compute system。

### wcifs vs overlayfs

overlayfs 在 VFS 层把 lowerdir/upperdir 合成一个挂载点，copy-up 发生在写时。wcifs 是 **文件系统 minifilter**（见 [I/O](06-io.md)、[文件系统](07-filesystem-cache.md)）：容器 scratch 卷里放的是指向只读层文件的**占位符（reparse point / placeholder）**，打开时 filter 重定向到底层只读层，写时再展开成真实文件。层本身以目录或 VHD(X) 形式存放在 `C:\ProgramData\docker\windowsfilter\`。`bindflt.sys` 则提供类似 bind mount 的目录映射（卷挂载）。

### Windows Sandbox

Windows 10 1903+ Pro/Enterprise 的“一次性桌面”：基于 Hyper-V 的轻量 VM，但**不需要单独的 OS 镜像**——客户机的系统文件直接映射宿主的只读文件（“dynamic base image”），内存与宿主共享只读页（direct map），关闭即丢弃一切。配置文件 `.wsb`（XML）可设映射目录、网络、启动命令。适合运行不可信程序——相当于一次性的、带 GUI 的 Firecracker VM。

## 5. WSL1 vs WSL2

### WSL1：Pico process + 系统调用翻译

- 内核提供 **Pico provider** 接口（`PsRegisterPicoProvider`，只允许微软签名的指定驱动在早期注册）。Pico provider 可以创建 **Pico 进程**：没有 ntdll、没有 PEB 的“裸”进程，**该进程的所有系统调用、异常、退出都转交给 provider 处理**。
- WSL1 的 provider 是 `lxss.sys` + `lxcore.sys`：在 Windows 内核里**重新实现 Linux syscall ABI**（`fork`、`clone`、`execve` 加载 ELF、信号、`epoll`、ptys、`/proc`、`/sys` 的一部分……）。概念上和 FreeBSD 的 Linuxulator、或 gVisor 的 Sentry 相同，不同点是它在 NT 内核里，直接调用 NT 内部的内存管理/调度/I/O。
- 文件系统：**VolFs**（`/` 根文件系统，放在 NTFS 上，Linux 权限/inode 元数据存在扩展属性里）、**DrvFs**（`/mnt/c`，把 Windows 卷以 Linux 语义暴露）。
- 用户态管理：`LxssManager` 服务、`wsl.exe`、`init`（Pico 进程）。
- 缺点：syscall 覆盖不全（无法加载内核模块、无 Docker、某些 `ptrace`/cgroups/FUSE 行为缺失），大量小文件元数据操作慢（NTFS + filter 栈开销远高于 ext4 的 dentry cache 路径）。
- 观察：Process Explorer 中 Pico 进程没有映像路径/模块列表；内核调试器里 `dt nt!_EPROCESS <addr> PicoContext` 可看到 provider 挂的上下文（非 Pico 进程为 NULL）。

### WSL2：真正的 Linux 内核跑在轻量 VM 中

- 一个由 HCS 管理的 **utility VM**（可选功能 “Virtual Machine Platform”，即使在 Home 版也可用），运行微软构建的 **真正 Linux 内核**（源码 `microsoft/WSL2-Linux-Kernel`，可在 `.wslconfig` 中用 `kernel=` 替换为自己编译的）。所有发行版共享**同一个 VM 和内核**，各发行版是该 VM 中的独立 namespace/容器。
- 根文件系统是 **ext4 in VHDX**（`ext4.vhdx`），Linux 内的文件操作就是原生 ext4 速度（VHDX 机制见 [存储栈](16-storage-stack.md)）。
- 文件互访，两个方向都走 **9P（Plan 9 protocol）over Hyper-V socket（AF_HYPERV / vsock）**：
  - Windows → Linux：`\\wsl.localhost\<distro>\`（旧名 `\\wsl$`），Windows 端是一个网络重定向器，VM 内跑 9P 服务器。
  - Linux → Windows：`/mnt/c` 仍叫 **DrvFs**，但在 WSL2 中实际上是 9P 客户端挂载到宿主的 9P 服务器。跨边界 I/O 很慢——经验法则：**代码和构建放在 Linux 侧的 ext4 里**，不要在 `/mnt/c` 下 `git status`/`npm install`。
- 内存：VM 用 `vmmemWSL` 进程表示；Linux 内核有 Hyper-V balloon / free page reporting 把空闲内存还给宿主（`.wslconfig` 中 `autoMemoryReclaim`）。
- 网络：默认 NAT（VM 有独立 IP，Windows 自动转发 localhost 端口），Windows 11 22H2+ 可选 **mirrored** 模式（Linux 直接镜像宿主网卡，IPv6/VPN 兼容更好）。
- GPU / GUI：WSLg（Wayland/X11 经 RDP 显示到宿主），GPU 半虚拟化通过 `/dev/dxg`（DirectX 内核驱动 dxgkrnl 的 Linux 端）。
- WSL 已于 2025 年开源（`microsoft/WSL`，内核外的用户态组件；Pico 驱动不在其中——以官方仓库说明为准）。

### 互操作（interop）

- Linux → Windows：VM 内注册了 `binfmt_misc` 处理器 `WSLInterop`，执行 `.exe` 时通过 vsock 让宿主侧创建 Windows 进程，stdin/stdout 被桥接。所以 `notepad.exe foo.txt`、`explorer.exe .`、`clip.exe` 在 bash 里直接可用。
- Windows → Linux：`wsl.exe -d Ubuntu -- ls -la`，`wsl --exec`。
- 环境变量：`WSLENV` 决定哪些变量跨边界传递及路径转换（`/p` 等标志）；`wslpath -w/-u` 转换路径。
- Windows `PATH` 默认会追加到 Linux `PATH`（`/etc/wsl.conf` 的 `[interop] appendWindowsPath=false` 可关）。

### 对比

```mermaid
flowchart TB
    subgraph W1["WSL1"]
        E1["Linux ELF 进程 = Pico 进程"]
        P1["lxss.sys / lxcore.sys<br/>在 NT 内核里翻译 Linux syscall"]
        N1["NT 内核：Mm / Ps / Io / NTFS"]
        E1 -->|"syscall"| P1 --> N1
    end
    subgraph W2["WSL2"]
        E2["Linux ELF 进程"]
        LK["真 Linux 内核 + ext4.vhdx"]
        VM["utility VM，由 HCS 管理"]
        HV2["Hyper-V hypervisor"]
        E2 -->|"syscall"| LK --> VM --> HV2
        LK -->|"9P over hvsocket"| Host["宿主 Windows 文件 /mnt/c"]
    end
```

| | WSL1 | WSL2 |
|---|---|---|
| 内核 | 无 Linux 内核；NT 内核中的 `lxcore.sys` 翻译 syscall | 真 Linux 内核（utility VM） |
| syscall 兼容性 | 部分 | 完全（就是 Linux） |
| Linux 侧文件 I/O | 慢（NTFS + VolFs） | 快（ext4 on VHDX） |
| 访问 Windows 文件 | 较快（DrvFs 直接在 NT I/O 栈） | 慢（9P 跨 VM） |
| 进程可见性 | Linux 进程是宿主上的 Pico 进程 | 在 VM 里，宿主只看到 `vmmemWSL` |
| Docker / systemd / 内核模块 | 不行 | 可以（`systemd=true` in `wsl.conf`） |
| 网络 | 共享宿主协议栈 | 虚拟 NIC（NAT 或 mirrored） |
| 依赖 Hyper-V | 否 | 是（Virtual Machine Platform） |

## 6. 工具速查

| 目的 | 工具/命令 |
|---|---|
| VM 管理 | Hyper-V Manager、`Get-VM`/`New-VM`/`Start-VM`、`vmconnect` |
| 是否运行在 hypervisor 上 / VBS 状态 | `systeminfo`、`msinfo32`、`Win32_DeviceGuard` |
| 容器 | `docker`（Windows containers 模式）、`hcsdiag`、`Get-HnsNetwork`/`Get-HnsEndpoint`（HNS PowerShell 模块） |
| WSL | `wsl -l -v`、`wsl --status`、`wsl --shutdown`、`%UserProfile%\.wslconfig`、`/etc/wsl.conf` |
| 内核调试 | WinDbg `!job <addr>`（silo 本质是 job，`dt nt!_EJOB` 可见 silo 相关字段）、`!process 0 0` 列出容器内进程 |

## 延伸阅读

- Windows Internals 7th Part 2, Ch.9 “Virtualization technologies” — The Windows hypervisor（partitions、hypercalls/TLFS、intercepts、SynIC、WHP & EXO partitions、nested virtualization）、The virtualization stack（VMMS/VMWP、VID、VMBus、VA-backed VMs）、VBS（VTLs/VSM）、The Secure Kernel（HVCI、VSM startup）、Isolated User Mode（trustlets、VBS enclaves）
- Windows Internals 7th Part 1, Ch.3 “Processes and jobs” — Pico processes & WSL、Job objects、Windows containers (server silos)
- 同系列：[架构](01-architecture.md)、[进程与线程（job）](03-process-thread.md)、[安全](09-security.md)、[文件系统（minifilter）](07-filesystem-cache.md)
- Microsoft Learn：“Hyper-V Top-Level Functional Specification”、“Windows Hypervisor Platform API”、“Isolation modes (Windows containers)”、“Comparing WSL 1 and WSL 2”
