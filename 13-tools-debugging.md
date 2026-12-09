# 13 工具与调试速查

一张 “Linux 工具 → Windows 工具” 对照表，加上 WinDbg 常用命令、符号、PE 格式、PowerShell 运维等价物，以及开始写 Win32 C 代码前必须知道的几件事。

## 1. 工具映射总表

| Linux | Windows | 备注 |
|---|---|---|
| `strace` | **Process Monitor**（ProcMon：文件/注册表/进程/网络/映像加载）；**ETW**（`wpr`/`xperf`/`logman`、`pktmon`） | ProcMon 不是 syscall 级，是 filter/回调级；真正的 syscall 追踪可用 ETW `SystemTraceProvider` 的 syscall 事件（xperf `-on SYSCALL`）或 WinDbg `wt` |
| `strace -c` | WPA 中的 syscall 统计（xperf `SYSCALL` + `SampledProfile`）；ProcMon “Tools → Count Occurrences/Summary” | 无一行命令的完美等价物 |
| `ltrace` | **API Monitor**（rohitab，第三方，按 DLL 导出 hook）、WinDbg 断点脚本、Detours/Frida | |
| `ps` / `top` / `htop` | Task Manager、**Process Explorer**、`Get-Process`、`tasklist`、`pslist`、`Get-Counter` | Process Explorer 可看句柄、DLL、线程栈、token、GPU、.NET 等 |
| `pstree` | Process Explorer 树视图；`Get-CimInstance Win32_Process` 的 ParentProcessId | Windows 父进程关系不维持，父退出后无 reparent |
| `lsof` | **`handle.exe`**（Sysinternals）、Process Explorer 下方句柄窗格、Resource Monitor（`resmon`）“Associated Handles” | `handle -p 1234`，`handle C:\foo.txt` 找谁占用文件 |
| `lsof -i` / `ss -tlnp` / `netstat` | `netstat -abno`、`Get-NetTCPConnection`、**TCPView**、`resmon` 网络页 | |
| `/proc/PID/maps`, `pmap` | **VMMap**（Sysinternals）、WinDbg `!address`、`!vadump` | |
| `free` / `/proc/meminfo` / `vmstat` | **RAMMap**、Task Manager 性能页、`Get-Counter '\Memory\*'`、`perfmon` | RAMMap 展示 standby/modified list、文件缓存（见 [内存](05-memory.md)） |
| `iostat` / `iotop` | `resmon` 磁盘页、`perfmon` PhysicalDisk 计数器、WPA Disk I/O | |
| `perf record/report`, `perf top` | **WPR** 录制 + **WPA** 分析（Windows Performance Toolkit）；`xperf`（旧 CLI） | ETW 是 perf + ftrace + tracepoints 的统一体（见 [系统机制](10-system-mechanisms.md)） |
| `ftrace` / `bpftrace` / eBPF | ETW + TraceLogging；**eBPF for Windows**（实验性，微软开源项目）；DTrace for Windows（`dtrace.exe`，Win10 1903 引入、当前版本要求 2004+（以官方文档为准），需单独安装并 `bcdedit /set dtrace on`） | |
| `gdb` | **WinDbg**（新版即原 “WinDbg Preview”）、`cdb`（控制台）、`ntsd`、Visual Studio 调试器、`lldb`/`gdb`（MinGW 程序） | |
| `kgdb` / `kdump` / `crash` | 内核调试 **KDNET**（网络）/ 串口 / USB / 1394；**local kd**（`windbg -kl`，只读本机内核）；**LiveKd**（Sysinternals，基于快照的本机内核调试） | 崩溃转储：`MEMORY.DMP` + `!analyze -v` |
| `dmesg` / `journalctl` | **Event Viewer**（`eventvwr`）、`Get-WinEvent`、`wevtutil`；**DebugView**（捕获 `OutputDebugString`/`DbgPrint`） | 驱动 `DbgPrint` 需开启 Debug Print Filter |
| `ldd` | `dumpbin /dependents`、**Dependencies**（lucasg，Dependency Walker 的现代替代） | 运行时实际加载：ProcMon “Load Image”、`listdlls`、WinDbg `lm` |
| `LD_DEBUG=libs` | **loader snaps**：`gflags /i app.exe +sls` 后在调试器里看输出 | |
| `objdump -d` | `dumpbin /disasm`、WinDbg `u`/`uf`、Ghidra/IDA | |
| `readelf -h -l -S` | `dumpbin /headers`、PE-bear、CFF Explorer | |
| `nm` / `objdump -T` | `dumpbin /symbols`（obj/lib）、`dumpbin /exports`（DLL 导出） | 链接后的 PE 内没有符号表，符号在 PDB |
| `strings` | `strings.exe`（Sysinternals，同时识别 ASCII 与 UTF-16） | |
| `file` | `sigcheck`（版本、签名、熵）、`dumpbin /headers` | |
| `valgrind` / ASan | MSVC `/fsanitize=address`、Application Verifier（`appverif`）、PageHeap（`gflags /p /enable app.exe /full`） | |
| `core dump` / `gcore` | `procdump -ma <pid>`、Task Manager “Create dump file”、WER LocalDumps 注册表键 | |
| `kill -9` | `taskkill /F /PID`、`Stop-Process -Force` | |
| `ulimit` / cgroup | Job object（无内建 CLI；Process Explorer 可看 job） | |
| `sysctl` | 注册表、`bcdedit`、`Set-*` cmdlets | |
| `systemctl` | `sc.exe`、`Get-Service`/`Set-Service`、`services.msc` | |
| `crontab` | Task Scheduler：`schtasks`、`Register-ScheduledTask` | |
| `getfacl` / `ls -l` | `icacls`、`Get-Acl`、AccessChk（`accesschk`） | |
| `capsh` / `id` | `whoami /all`（SID、组、特权、完整性级别） | |

## 2. PE/COFF 速览（vs ELF）

| | ELF | PE/COFF |
|---|---|---|
| 头部 | ELF header → program headers（segments）+ section headers | `MZ` DOS stub → `PE\0\0` → COFF File Header → Optional Header（含 **Data Directories**）→ Section Table |
| 加载单位 | `PT_LOAD` segment | section（`.text`、`.rdata`、`.data`、`.pdata`、`.rsrc`、`.reloc`），按 `SectionAlignment` 映射为 image section（见 [内存](05-memory.md)） |
| 动态链接 | `.dynamic`、`DT_NEEDED`、PLT/GOT，**按符号名全局搜索** | Import Directory：**每个导入都绑定到具体 DLL 名**（两级命名空间），IAT；导出表按名字或序号（ordinal） |
| 延迟绑定 | lazy PLT | delay-load imports（`/DELAYLOAD`） |
| 位置无关 | PIC/PIE，GOT 间接 | 首选基址 + `.reloc` 基址重定位；ASLR 时 loader 打补丁（x64 代码大量 RIP 相对，重定位少） |
| 符号/调试信息 | `.symtab`、DWARF（可 strip 或分离 `.debug`） | 不在映像内；**PDB** 文件，映像中仅有 Debug Directory 的 CodeView 记录（PDB 路径 + GUID + age） |
| 异常展开 | `.eh_frame` | x64：`.pdata` / `.xdata`（RUNTIME_FUNCTION + UNWIND_INFO），SEH 与 C++ 异常共用 |
| TLS | `PT_TLS` | TLS Directory（含 TLS callbacks——会在 `main` 前执行，恶意软件爱用） |
| 资源 | 无标准 | `.rsrc`（图标、版本信息、manifest、字符串表） |
| 签名 | 无标准（IMA/fs-verity 等外部机制） | Authenticode（Security Directory），`signtool verify /pa`、`sigcheck` |
| 静态库 / 目标文件 | `.a` / `.o` | `.lib` / `.obj`（COFF）；`.lib` 也可能只是 DLL 的 **import library** |
| 符号可见性 | 默认全部导出（除非 `-fvisibility=hidden`） | 默认不导出；需 `__declspec(dllexport)` 或 `.def` 文件 |

`dumpbin` 在 VS “Developer Command Prompt” 里可用（MSVC 工具集的一部分）：

```
dumpbin /headers foo.exe        :: ≈ readelf -h -l -S
dumpbin /dependents foo.exe     :: ≈ ldd (static view only, no recursion)
dumpbin /imports foo.exe        :: per-DLL imported functions
dumpbin /exports kernel32.dll   :: ≈ nm -D --defined-only
dumpbin /symbols foo.obj        :: ≈ nm foo.o
dumpbin /disasm foo.exe         :: ≈ objdump -d
dumpbin /pdbpath foo.exe        :: where its PDB is expected
```

## 3. 符号与符号服务器

- **PDB** 有两种：完整（private）PDB 含局部变量、类型、行号；微软公开的是 **public symbols**（函数名/全局变量 + 部分类型，如 `nt!_EPROCESS` 的类型信息对 ntoskrnl 是公开的）。
- 调试器用 PE 中的 **GUID + age** 精确匹配 PDB（不是按文件名/时间），类似 ELF 的 build-id + debuginfod。
- **Symbol server** ≈ **debuginfod**。微软公共服务器：`https://msdl.microsoft.com/download/symbols`。

```mermaid
flowchart LR
    PE["foo.exe / ntdll.dll<br/>Debug Directory: CodeView<br/>PDB 名 + GUID + age"]
    Dbg["调试器 / dbghelp"]
    Cache["本地缓存 C:\Symbols<br/>foo.pdb\GUIDage\foo.pdb"]
    Srv["symbol server<br/>msdl.microsoft.com 或自建 symstore"]
    PE --> Dbg
    Dbg -->|"1. 按 GUID+age 查缓存"| Cache
    Dbg -->|"2. 缓存未命中则下载"| Srv
    Srv -->|"写入缓存"| Cache
```
- 环境变量（WinDbg、VS、ProcMon、Process Explorer、WPA 都识别）：

```
set _NT_SYMBOL_PATH=srv*C:\Symbols*https://msdl.microsoft.com/download/symbols
:: multiple: srv*C:\Symbols*https://msdl.microsoft.com/download/symbols;C:\MyBuild\pdb
:: cache* prefix caches remote or UNC paths:  cache*C:\SymCache;\\fileshare\symbols
```

- WinDbg 中：`.symfix C:\Symbols`（设为微软服务器）、`.sympath+ C:\mybuild`、`.reload /f`、`!sym noisy`（排查为何加载失败）、`lm v m ntdll`（看 PDB 是否加载，“pdb symbols” vs “export symbols”）。
- 自己的程序：MSVC 编译用 `/Zi`（或 `/Z7` 嵌入 obj），链接 `/DEBUG`（Release 也应该开，PDB 单独存档）；`symstore add` 建立自己的符号服务器目录。源码索引（Source Link）可让调试器按 commit 拉源码。

## 4. WinDbg 必备命令

命令分三类：普通命令（`k`、`bp`）、元命令（`.` 开头，`.reload`）、扩展命令（`!` 开头，来自扩展 DLL，`!process`）。新版 WinDbg 还有 **`dx`**（基于 LINQ 的数据模型查询）和 JavaScript 脚本。

### 通用 / 用户态

| 命令 | 作用 | gdb 对应 |
|---|---|---|
| `.symfix; .reload` | 设置微软符号服务器并重载 | `set debuginfod enabled on` |
| `lm` / `lm m nt*` / `lmvm ntdll` | 列模块 / 过滤 / 详细信息 | `info sharedlibrary` |
| `x ntdll!*CreateFile*` | 符号通配查找 | `info functions` |
| `bp kernel32!CreateFileW` / `bu` / `bm` | 断点 / 延迟（未加载模块）/ 通配批量断点 | `break` / `rbreak` |
| `bp addr "k; g"` | 带命令的断点（≈ 日志点） | `commands` |
| `ba w4 addr` | 硬件写断点 | `watch` |
| `bl` / `bc *` / `bd 1` | 列/清/禁用断点 | `info b` / `delete` / `disable` |
| `g` / `p` / `t` / `gu` | 继续 / 单步跳过 / 单步进入 / 运行到返回 | `c` / `next` / `step` / `finish` |
| `k`, `kb`, `kp`, `kn` | 调用栈（带参数/带帧号） | `bt` |
| `~` / `~3s` / `~*k` | 列线程 / 切到线程 3 / 所有线程栈 | `info threads` / `thread 3` / `thread apply all bt` |
| `r` / `r rax=0` | 寄存器 | `info registers` |
| `dv` / `dt var` / `dx var` | 局部变量 / 按类型显示 / 数据模型展示 | `info locals` / `ptype` / `print` |
| `dt ntdll!_PEB @$peb` | 按结构显示内存 | `p *(struct x*)addr` |
| `db/dd/dq/du/da addr` | 按字节/DWORD/QWORD/UTF-16 串/ASCII 串 dump | `x/` |
| `u` / `uf func` | 反汇编 / 反汇编整个函数 | `disas` |
| `!peb` / `!teb` | 进程/线程环境块 | — |
| `!handle 0 f` / `!handle h 7` | 句柄表 | — |
| `!heap -s` / `!heap -p -a addr` | 堆概要 / 地址所属分配（需 PageHeap 才有分配栈） | — |
| `!address addr` / `!address -summary` | VAD 区域信息 | `info proc mappings` |
| `!error 0x80070005` / `!gle` | 解释错误码 / 显示 GetLastError | — |
| `sxe ld:foo.dll` / `sxe av` | 模块加载时中断 / 首轮访问违例中断 | `catch load` |
| `.dump /ma c:\x.dmp` | 写完整 dump | `gcore` |
| `.loadby sos coreclr` | .NET 调试扩展 SOS | — |
| `wt` | 跟踪函数调用树并统计 | — |

### 内核态（`kd`、local kd、LiveKd 或崩溃转储）

| 命令 | 作用 |
|---|---|
| `!process 0 0` | 列所有进程（EPROCESS 地址、PID、映像名），≈ `ps` |
| `!process 0 0 notepad.exe` / `!process <addr> 7` | 按名查找 / 显示进程及全部线程栈 |
| `.process /i <eprocess>; g` → `.reload /user` | 切换到某进程上下文（看其用户态；`/i` 仅限活动内核调试，转储里用 `.process /p /r <eprocess>`） |
| `!thread <addr>` | 线程状态、等待对象、栈 |
| `!handle 0 3 <eprocess>` | 指定进程的句柄 |
| `!object \BaseNamedObjects` / `!object <addr>` | 对象管理器命名空间 / 对象头（见 [对象与句柄](02-objects-handles-registry.md)） |
| `dt nt!_EPROCESS <addr>` / `dt nt!_EPROCESS -r1 ImageFileName` | 内核结构布局（字段名随版本变，**用 dt 看，不要硬编码偏移**） |
| `!pte <va>` / `!vtop` | 页表项 / 虚拟→物理 |
| `!irp <addr>` / `!devobj` / `!drvobj \Driver\Disk 2` / `!devstack` | I/O 管理器结构（见 [I/O](06-io.md)） |
| `!locks` / `!running -it` / `!ready` | 锁、各 CPU 正在运行/就绪的线程 |
| `!poolused` / `!pool <addr>` / `!vm` | 内核池按 tag 统计 / 地址属于哪个池块 / 内存概况 |
| `!analyze -v` | **崩溃分析第一步**：bugcheck 码、出错栈、疑似模块 |
| `!token` / `!sd` / `!acl` | 安全对象（见 [安全](09-security.md)） |
| `dx -g @$cursession.Processes.Select(p => new {Name=p.Name, Id=p.Id})` | 数据模型表格查询 |

### 内核调试配置

```
:: Target machine (elevated):
bcdedit /debug on
bcdedit /dbgsettings net hostip:192.168.1.10 port:50000      :: prints a key
:: Host:
windbg -k net:port=50000,key=<key>
```

- VM 中最省事：Hyper-V 用 KDNET；或 VM 串口（named pipe） `bcdedit /dbgsettings serial debugport:1 baudrate:115200`。
- **local kd**：`bcdedit /debug on` 后重启，`windbg -kl`，可读本机内核内存，不能下断点。
- **LiveKd**（Sysinternals）：无需 debug 模式，抓内存快照给 kd/WinDbg 分析；`livekd -ml` 生成 live dump。
- 注意 Secure Boot / BitLocker 与 `bcdedit /debug on` 的冲突（BitLocker 会要求恢复密钥）。

## 5. Time Travel Debugging（TTD）

WinDbg 的录制-回放调试：录制进程的完整执行轨迹（`.run` 文件），之后可**反向执行**。

- 在 WinDbg 中 “Launch executable (advanced) → Record with TTD”，或命令行 `TTD.exe -launch app.exe` / `TTD.exe -attach <pid>`（独立 TTD 命令行工具）。
- 回放中：`g-`（反向继续）、`t-` / `p-`（反向单步）、`!tt 50`（跳到轨迹 50% 处）、`!positions`。
- 用数据模型查询整个历史：`dx @$cursession.TTD.Calls("kernel32!CreateFileW")`，`dx @$cursession.TTD.Memory(addr, addr+8, "w")`（谁写过这块内存）。
- Linux 对应：**rr**（Mozilla）。TTD 开销约 10–20 倍减速，轨迹文件较大（按指令数增长）。

## 6. Sysinternals 必装清单

`winget install Microsoft.Sysinternals.Suite`，或直接 `\\live.sysinternals.com\tools\`。

| 工具 | 用途 |
|---|---|
| Process Explorer (`procexp`) | 增强版任务管理器：句柄、DLL、线程栈、token、VirusTotal |
| Process Monitor (`procmon`) | 文件/注册表/进程/网络实时事件；boot logging |
| Autoruns | 所有自启动位置（Run 键、服务、驱动、计划任务、WMI 订阅、COM 劫持点…） |
| TCPView | 实时 TCP/UDP 连接 |
| VMMap / RAMMap | 进程地址空间 / 系统物理内存使用 |
| handle / listdlls | 命令行句柄、DLL 查询 |
| ProcDump | 条件触发抓 dump（CPU 超阈值、异常、挂起） |
| PsExec / PsList / PsKill / PsService | 远程执行（`psexec -s` 以 SYSTEM 运行）、进程/服务管理 |
| Sysmon | 持久化的安全事件日志（进程创建含命令行与哈希、网络、注册表、WMI） |
| AccessChk / AccessEnum | 权限审计 |
| WinObj | 浏览对象管理器命名空间（≈ 浏览 `/dev` + `/proc` + `/sys` 的结合） |
| DebugView | 捕获 `OutputDebugString` / 内核 `DbgPrint` |
| LiveKd | 本机内核调试 |
| sigcheck / strings | 签名、版本信息 / 字符串提取 |
| Coreinfo | CPU 特性、拓扑、NUMA、缓存 |
| ZoomIt / BgInfo | 演示放大 / 桌面信息 |

## 7. PowerShell 对照：常见 Linux 运维操作

PowerShell 管道传的是 **.NET 对象**而非文本，所以 `grep/awk/cut` 大多被 `Where-Object`/`Select-Object` 取代。Windows 上也可以装 OpenSSH、Git Bash、或直接用 WSL。

| Linux | PowerShell |
|---|---|
| `ls -la` | `Get-ChildItem -Force`（`gci`、`ls`、`dir`） |
| `cat` / `head -n 20` / `tail -f` | `Get-Content f` / `gc f -TotalCount 20` / `gc f -Wait -Tail 10` |
| `grep -rn foo .` | `Select-String -Pattern foo -Path .\* -Recurse`（`sls`）；或装 `rg` |
| `find . -name '*.log' -mtime -1` | `gci -Recurse -Filter *.log \| ? LastWriteTime -gt (Get-Date).AddDays(-1)` |
| `wc -l` | `(gc f).Count` / `Measure-Object -Line` |
| `ps aux \| grep foo` | `Get-Process *foo*` |
| `ps -o pid,cmd` | `Get-CimInstance Win32_Process \| select ProcessId, CommandLine` |
| `kill -9 1234` | `Stop-Process -Id 1234 -Force` |
| `top` 按 CPU 排 | `Get-Process \| sort CPU -desc \| select -First 10` |
| `df -h` | `Get-Volume`、`Get-PSDrive -PSProvider FileSystem` |
| `du -sh dir` | `(gci dir -Recurse -File \| Measure-Object Length -Sum).Sum / 1MB` |
| `ip addr` / `ip route` | `Get-NetIPAddress` / `Get-NetRoute`（`ipconfig /all`、`route print`） |
| `ss -tlnp` | `Get-NetTCPConnection -State Listen \| select LocalPort, OwningProcess` |
| `ping` / `nc -zv host 443` / `traceroute` | `Test-Connection` / `Test-NetConnection host -Port 443` / `tracert` |
| `curl` | `Invoke-WebRequest`（`iwr`）、`Invoke-RestMethod`（自动解析 JSON）；系统也自带真 `curl.exe` |
| `dig` | `Resolve-DnsName` |
| `systemctl status/restart x` | `Get-Service x` / `Restart-Service x` |
| `journalctl -u x -n 50` | `Get-WinEvent -LogName System -MaxEvents 50`；`Get-WinEvent -FilterHashtable @{LogName='Application'; Level=2}` |
| `dmesg` | `Get-WinEvent -LogName System`（驱动/内核事件） |
| `env` / `export X=1` | `gci env:` / `$env:X = '1'`（持久：`[Environment]::SetEnvironmentVariable('X','1','User')`） |
| `which` | `Get-Command x`（`gcm`） |
| `chmod` / `chown` | `icacls` / `Set-Acl`、`takeown` |
| `sudo` | 以管理员启动终端；Windows 11 24H2+ 有内建 `sudo`（需在设置中启用） |
| `uname -a` | `Get-ComputerInfo`、`[Environment]::OSVersion`、`winver` |
| `lsmod` | `driverquery`、`Get-CimInstance Win32_SystemDriver` |
| `lspci` / `lsusb` | `Get-PnpDevice` |
| `uptime` | `(Get-CimInstance Win32_OperatingSystem).LastBootUpTime` |
| `sha256sum` | `Get-FileHash -Algorithm SHA256` |
| `tar` / `zip` | Windows 自带 `tar.exe`（bsdtar）；`Compress-Archive` / `Expand-Archive` |
| `apt install` | `winget install`（另有 Chocolatey、Scoop；见 [目录布局、部署与 WOW64](17-layout-deployment-wow64.md)） |
| `xargs` / for 循环 | `ForEach-Object`（`%`），PS 7: `ForEach-Object -Parallel` |
| `jq` | `ConvertFrom-Json` / `ConvertTo-Json` |

## 8. 上手编程必知

### 工具链

- **MSVC**：`cl.exe`（编译器）、`link.exe`、`lib.exe`、`dumpbin`、`nmake`；通过 Visual Studio 或 “Build Tools for Visual Studio” 安装。必须在 **Developer Command Prompt / Developer PowerShell** 中使用（或运行 `vcvars64.bat`），它设置 `INCLUDE`/`LIB`/`PATH`。CMake + Ninja 同样可用，VS Code 的 CMake Tools 会自动找环境。

```
cl /nologo /W4 /O2 /Zi /utf-8 hello.c /link /DEBUG user32.lib
:: /MD = dynamic CRT (ucrtbase.dll + vcruntime140.dll), /MT = static CRT
:: /utf-8 = source & execution charset UTF-8 (otherwise source is read in the system ANSI code page)
```

- **Windows SDK**：头文件（`windows.h` 等）、import libraries（`kernel32.lib`…）、`midl`、`signtool`、`mt.exe`（manifest 工具）、WinDbg/调试工具（可选组件）、Windows Performance Toolkit。
- **WDK**（Windows Driver Kit）：驱动开发头文件（`ntddk.h`、`wdm.h`、`wdf.h`）、KMDF/UMDF，与 VS 集成；也提供 `ntifs.h` 中不少 NT 内部声明。
- **phnt**（System Informer 项目维护的 NT 未公开头文件集）：调用 `Nt*` 原生 API 时比自己声明可靠。
- **vcpkg**：微软的 C/C++ 包管理器（≈ apt 的 `-dev` 包 + pkg-config），manifest 模式（`vcpkg.json`）+ CMake toolchain 文件集成。也可用 Conan。
- **Rust**：`windows` / `windows-sys` crate（由 win32metadata 自动生成全部 Win32/COM/WinRT 绑定）。

### MinGW vs MSVC：ABI 不兼容

| | MSVC | MinGW-w64 (GCC) | clang |
|---|---|---|---|
| C ABI（x64 调用约定） | Microsoft x64 | 相同 | `clang-cl` 兼容 MSVC；`x86_64-w64-mingw32` 目标兼容 MinGW |
| C++ ABI（name mangling、vtable、异常） | MSVC | Itanium（GCC 风格），**与 MSVC 不兼容** | 取决于 target |
| CRT | UCRT（`ucrtbase.dll`）+ vcruntime | 历史上 `msvcrt.dll`，新版可选 UCRT | |
| 调试信息 | PDB | DWARF（WinDbg 读不了，用 gdb） | 两者皆可 |
| 适用 | 官方工具链，驱动必须用 | 移植 POSIX 代码（配合 MSYS2） | 跨平台构建 |

规则：**跨编译器只用 C 接口**（或 COM）。C++ 类、STL 对象、跨 CRT 的 `malloc`/`free`、`FILE*` 都不能跨 DLL 边界混用（不同 CRT 有各自的堆）。另外 `long` 在 Windows x64 是 **32 位**（LLP64），Linux 是 64 位（LP64）——移植时第一大坑。

### 字符串：UTF-16、`wchar_t` 与 A/W 双 API

- NT 内核内部字符串是 **UTF-16LE**（`UNICODE_STRING`：长度 + 缓冲，**不保证** NUL 结尾）。Windows 上 `wchar_t` 是 **16 位**（Linux 是 32 位 UTF-32）。
- 几乎所有带字符串参数的 Win32 API 都有两个版本：`CreateFileA`（“ANSI”，即当前 **ACP 代码页**，如简体中文系统的 936/GBK）和 `CreateFileW`（UTF-16）。`CreateFile` 是宏，按是否定义 `UNICODE` 选择。`A` 版本内部只是转换后调用 `W` 版本。
- 推荐做法：**内部用 UTF-8，边界上用 `MultiByteToWideChar(CP_UTF8, ...)` / `WideCharToMultiByte` 转换后调 `W` API**；或者全程 `wchar_t` + `W` API；不要依赖 ACP（`TCHAR`/`_T()` 是 Win9x 时代遗物）。
- **UTF-8 代码页 manifest**（Windows 10 1903+）：在应用 manifest 中声明

```xml
<application xmlns="urn:schemas-microsoft-com:asm.v3">
  <windowsSettings>
    <activeCodePage xmlns="http://schemas.microsoft.com/SMI/2019/WindowsSettings">UTF-8</activeCodePage>
  </windowsSettings>
</application>
```

  则该进程的 ACP 变为 65001，`A` 版 API 与 CRT 的 `fopen` 等接受 UTF-8，大大简化 POSIX 代码移植（`mt.exe -manifest app.manifest -outputresource:app.exe;#1` 嵌入，或 CMake 直接把 `.manifest` 加入源文件列表）。控制台输出还需 `SetConsoleOutputCP(CP_UTF8)`（代码页细节见 [控制台与终端](14-console-terminal.md)）。系统级的 “Beta: 使用 Unicode UTF-8 提供全球语言支持” 开关会改变全部进程的 ACP，可能破坏老程序，不建议依赖。
- 路径：`MAX_PATH`=260 的限制可通过 `\\?\` 前缀或 manifest `longPathAware` + 注册表 `LongPathsEnabled=1` 解除；路径大小写不敏感但保留大小写（NTFS 可按目录开启大小写敏感，见 [文件系统](07-filesystem-cache.md)）。

### 其它入门坑

- 错误处理：Win32 API 返回 `BOOL`/`HANDLE`，失败后立即 `GetLastError()`（≈ `errno`）；注意 `CreateFile` 失败返回 `INVALID_HANDLE_VALUE`（-1）而 `CreateThread`/`OpenProcess` 失败返回 `NULL`。NT API 返回 `NTSTATUS`，COM 返回 `HRESULT`——三套错误码（`RtlNtStatusToDosError`、`HRESULT_FROM_WIN32` 互转）。格式化：`FormatMessageW(FORMAT_MESSAGE_FROM_SYSTEM ...)`。
- 入口点：控制台程序 `main`/`wmain`（`/SUBSYSTEM:CONSOLE`），GUI 程序 `WinMain`/`wWinMain`（`/SUBSYSTEM:WINDOWS`，不分配控制台）。
- 没有 `fork`；用 `CreateProcess`，命令行是**一个字符串**，由被调程序自己解析（引号转义规则见 `CommandLineToArgvW`）。
- 句柄要 `CloseHandle`；但 `HMODULE`（`FreeLibrary`）、`HKEY`（`RegCloseKey`）、GDI 对象、`FindFirstFile`（`FindClose`）、socket（`closesocket`）各有专门的关闭函数。WIL（`wil::unique_handle` 等）提供 RAII。
- Winsock 需 `WSAStartup`；COM 需 `CoInitializeEx`（见 [COM](11-com-rpc-wmi.md)）。

## 延伸阅读

- Windows Internals 7th Part 1, Ch.1 “Concepts and tools” — 调试工具、符号、内核调试、Sysinternals、WDK/SDK
- Windows Internals 7th Part 2, Ch.10 “Management, diagnostics, and tracing” — ETW、DTrace、WER、事件日志
- Windows 10 System Programming Part 1, Ch.1 “Foundations” — 字符串、A/W API、错误处理、工具链；Ch.2 “Objects and Handles”
- Microsoft Learn：“Debugging Tools for Windows”、“Time Travel Debugging overview”、“Use UTF-8 code pages in Windows apps”、“PE Format”
- 同系列：[架构](01-architecture.md)、[系统机制（ETW）](10-system-mechanisms.md)
