# 17 目录布局、软件部署与 WOW64

Linux 有 FHS 和包管理器统一管"文件放哪、怎么装、怎么卸"；Windows 上这三件事分别由**约定的目录 + Known Folders API**、**多种安装技术（MSI / setup.exe / MSIX）并存**、以及**用户态的 32 位兼容层 WOW64**负责。本章把它们对到 Linux 的坐标系上。

## Windows 的 "FHS"

一个典型 x64 系统盘：

```
C:\
├── Windows\                  %SystemRoot% / %windir%
│   ├── System32\             64-bit 系统二进制（名字是历史包袱）
│   │   ├── drivers\          内核驱动 .sys；drivers\etc\hosts
│   │   ├── DriverStore\      驱动包仓库（FileRepository），INF + 二进制
│   │   ├── config\           注册表 hive 文件（SYSTEM、SOFTWARE、SAM ...）
│   │   ├── winevt\Logs\      事件日志 *.evtx
│   │   └── LogFiles\         部分组件的文本日志（如防火墙、HTTP.sys）
│   ├── SysWOW64\             32-bit x86 系统二进制
│   ├── WinSxS\               组件存储（System32 中多数文件是它的硬链接）
│   ├── Installer\            MSI 包与补丁的本地缓存（隐藏目录，别手删）
│   ├── Temp\                 系统级临时目录
│   ├── Logs\                 CBS、DISM 等日志
│   ├── INF\                  已安装驱动 INF；setupapi.dev.log
│   └── Fonts\
├── Program Files\            64-bit（原生）应用，只读给普通用户
├── Program Files (x86)\      32-bit 应用
├── ProgramData\              机器级应用数据/配置（隐藏），%ProgramData%
└── Users\
    ├── Public\
    └── <name>\               %USERPROFILE%
        ├── AppData\
        │   ├── Roaming\      %APPDATA%      随漫游配置文件同步
        │   ├── Local\        %LOCALAPPDATA% 仅本机
        │   │   └── Temp\     %TEMP% / %TMP%
        │   └── LocalLow\     Low 完整性进程可写
        ├── Documents\ Desktop\ Downloads\ ...
        └── NTUSER.DAT        HKCU 的 hive
```

几个反直觉点：

- **`System32` 在 64 位系统上放的是 64 位 DLL，`SysWOW64` 放的才是 32 位 DLL。** 为了不破坏大量硬编码 `System32` 的源码，微软保留了名字；32 位进程访问 `System32` 时被 WOW64 透明重定向到 `SysWOW64`（见下文）。Linux 的命名恰好相反：Fedora/RHEL 的 `/usr/lib64` 是 64 位、`/usr/lib` 是 32 位。
- **没有 `/usr` 与 `/etc` 的分离**：应用把二进制放 `Program Files\<Vendor>\<App>`，机器级配置放 `ProgramData` 或 `HKLM\SOFTWARE\<Vendor>`，用户级配置放 `AppData` 或 `HKCU\Software\<Vendor>`。注册表承担了 `/etc` 的大部分角色（见 [对象、句柄与注册表](02-objects-handles-registry.md)）。
- **"每个应用一个目录"**而不是"按文件类型分到 bin/lib/share"：这更像 `/opt/<app>`。没有全局 `/usr/lib`，应用自带的 DLL 放在自己 exe 旁边（app-local），加载器优先从 exe 所在目录找。
- `Program Files` 的 ACL 只允许管理员/TrustedInstaller 写，普通用户安装软件必须提权——或者改装到 `%LOCALAPPDATA%\Programs`（VS Code、Python 等的 "user installer" 就这样做，≈ `~/.local/bin` + `~/.local/share`）。
- `AppData` 三兄弟：**Roaming** 在域环境下随漫游配置文件在机器间同步（放小的、与机器无关的配置）；**Local** 留在本机（缓存、大文件、机器相关状态）；**LocalLow** 是给 Low 完整性级别进程（如旧 IE 保护模式、某些沙箱）的可写位置（见 [安全模型](09-security.md)）。

### FHS → Windows 对照

| Linux FHS | Windows | 说明 |
|---|---|---|
| `/bin`、`/usr/bin`、`/sbin` | `%SystemRoot%\System32` | 系统命令；第三方命令没有统一位置，靠各自加 PATH |
| `/usr/lib`、`/lib64` | `System32`（64 位）、`SysWOW64`（32 位） | 只放系统 DLL；第三方 DLL 应 app-local |
| `/usr/lib/i386-linux-gnu`、`/usr/lib32` | `SysWOW64` | 32 位兼容库 |
| `/lib/modules/$(uname -r)` | `System32\drivers` + `System32\DriverStore` | 驱动不按内核版本分目录（DDI 稳定） |
| `/opt/<app>`、`/usr/local` | `Program Files\<Vendor>\<App>` | 一个应用一个目录 |
| `/etc`（系统级配置） | `HKLM\SOFTWARE`、`HKLM\SYSTEM`、`%ProgramData%` | |
| `/var/lib/<app>` | `%ProgramData%\<Vendor>` | 服务的状态数据 |
| `/var/log` | `System32\winevt\Logs`（Event Log）、`%SystemRoot%\Logs`、各应用自定 | 主流是 ETW/Event Log 而非文本 |
| `/var/cache` | `%ProgramData%` 或 `%LOCALAPPDATA%` 下的应用目录 | 无统一约定 |
| `/tmp`、`/var/tmp` | `%TEMP%`（每用户：`%LOCALAPPDATA%\Temp`）、`C:\Windows\Temp`（系统/服务） | 默认就是每用户隔离的临时目录 |
| `/home/<name>` | `C:\Users\<name>`（`%USERPROFILE%`） | |
| `~/.config`（`$XDG_CONFIG_HOME`） | `%APPDATA%`（Roaming） | |
| `~/.local/share`（`$XDG_DATA_HOME`） | `%LOCALAPPDATA%` / `%APPDATA%` | 视是否需要漫游 |
| `~/.cache`（`$XDG_CACHE_HOME`） | `%LOCALAPPDATA%` | |
| `~/.local/bin` | `%LOCALAPPDATA%\Programs`、`%LOCALAPPDATA%\Microsoft\WindowsApps`（执行别名） | |
| `/usr/share/applications`（.desktop） | `%ProgramData%\Microsoft\Windows\Start Menu\Programs`（.lnk）及用户级对应目录 | |
| `/boot` | EFI 系统分区 `\EFI\Microsoft\Boot` + `System32\winload.efi` | 见 [存储栈](16-storage-stack.md) |
| `/dev`、`/proc`、`/sys` | 无文件系统形式；对象命名空间 `\Device`、`\??` | 见 [02](02-objects-handles-registry.md) |

## Known Folders：别硬编码路径

用户可以把 Documents 移到 D 盘，系统盘不一定是 C:，`Program Files` 在本地化系统上显示名可能不同（磁盘上仍是英文，显示名来自 `desktop.ini`），漫游/重定向策略也可能把 AppData 指向网络共享。所以**永远通过 API 拿路径**——相当于 Linux 上读 `$XDG_*` 环境变量并带默认值，但 Windows 这边是权威 API 而非约定。

```c
#include <windows.h>
#include <shlobj.h>          // SHGetKnownFolderPath, KF_FLAG_*
#include <knownfolders.h>    // FOLDERID_*
#pragma comment(lib, "shell32.lib")
#pragma comment(lib, "ole32.lib")

int wmain(void)
{
    PWSTR path = NULL;
    HRESULT hr = SHGetKnownFolderPath(&FOLDERID_LocalAppData, KF_FLAG_DEFAULT, NULL, &path);
    if (SUCCEEDED(hr)) {
        wprintf(L"%s\n", path);           // e.g. C:\Users\me\AppData\Local
    }
    CoTaskMemFree(path);                  // free even on failure (NULL-safe)
    return SUCCEEDED(hr) ? 0 : 1;
}
```

- 常用 ID：`FOLDERID_RoamingAppData`、`FOLDERID_LocalAppData`、`FOLDERID_LocalAppDataLow`、`FOLDERID_ProgramData`、`FOLDERID_ProgramFiles`、`FOLDERID_ProgramFilesX86`、`FOLDERID_System`、`FOLDERID_SystemX86`、`FOLDERID_Windows`、`FOLDERID_Profile`、`FOLDERID_Documents`、`FOLDERID_Downloads`。C++ 里传 `FOLDERID_X` 而非 `&FOLDERID_X`（`REFKNOWNFOLDERID` 是引用）。
- `hToken` 传 `NULL` 表示当前用户；服务里可传模拟 token 查别的用户的路径。
- `KF_FLAG_CREATE` 在目录不存在时创建。旧 API `SHGetFolderPathW(CSIDL_*)` 仍可用，是新 API 的包装。
- .NET：`Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData)`；PowerShell：`[Environment]::GetFolderPath('LocalApplicationData')`。
- 临时目录：`GetTempPath2W`（较新的 Windows 10/11 更新引入，以 SYSTEM 身份运行时返回 `C:\Windows\SystemTemp` 这类受 ACL 保护的目录，以官方文档为准），老代码用 `GetTempPathW`。系统目录：`GetSystemDirectoryW`、`GetWindowsDirectoryW`、`GetSystemWow64DirectoryW`。

## 环境变量

| 变量 | 典型值 | 说明 |
|---|---|---|
| `%SystemRoot%` / `%windir%` | `C:\Windows` | |
| `%SystemDrive%` | `C:` | |
| `%ProgramFiles%` | `C:\Program Files`；**32 位进程里**是 `C:\Program Files (x86)` | WOW64 为 32 位进程改写了这个变量 |
| `%ProgramFiles(x86)%` | `C:\Program Files (x86)` | 变量名里就带括号 |
| `%ProgramW6432%` | `C:\Program Files` | 32 位进程拿 64 位 Program Files 的办法 |
| `%CommonProgramFiles%` 等 | `...\Common Files` | 同样被 WOW64 改写 |
| `%ProgramData%` | `C:\ProgramData` | `%ALLUSERSPROFILE%` 也指向它 |
| `%USERPROFILE%` | `C:\Users\me` | ≈ `$HOME`（`%HOME%` 默认**不存在**；`%HOMEDRIVE%%HOMEPATH%` 是旧式写法） |
| `%APPDATA%` / `%LOCALAPPDATA%` | `...\AppData\Roaming` / `...\AppData\Local` | |
| `%TEMP%` / `%TMP%` | `%LOCALAPPDATA%\Temp` | |
| `%PATH%` | 系统 PATH + 用户 PATH | 分隔符 `;` |
| `%PATHEXT%` | `.COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS;.JSE;.WSF;.WSH;.MSC` | 命令解释器按此补全扩展名 |
| `%COMSPEC%` | `C:\Windows\system32\cmd.exe` | ≈ `$SHELL` |
| `%PROCESSOR_ARCHITECTURE%` | `AMD64`；32 位进程里 `x86`（另有 `%PROCESSOR_ARCHITEW6432%`=`AMD64`） | 简陋的位数探测法 |

### PATH 与 PATHEXT 的真实语义

- **PATHEXT 只被 shell 使用**（cmd、PowerShell、`ShellExecute`），`CreateProcess` 不看它：`CreateProcess` 只会在文件名无扩展名时补 `.exe`，所以不能 `CreateProcess("build")` 来跑 `build.cmd`——要显式调 `cmd.exe /c build.cmd`。≈ Linux 上 `execvp` 只认可执行位和 shebang，但 Windows 用**扩展名**决定"可执行性"，没有 x 位。
- `CreateProcess` 在 `lpApplicationName == NULL` 时的搜索顺序：父进程 exe 所在目录 → **当前目录** → 32 位 System 目录（`System32`）→ 16 位 System 目录 → Windows 目录 → PATH。当前目录排在 PATH 前（cmd 也是）是常见的劫持点；cmd/`SearchPath` 可通过设置环境变量 `NoDefaultCurrentDirectoryInExePath` 关闭（以官方文档为准）。PowerShell 不搜当前目录（要 `.\x.exe`），更像 Unix。
- **App Paths**（`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\<name>.exe`）让 Win+R / `ShellExecute` 找到不在 PATH 中的程序——`CreateProcess` 和 cmd 不认。
- **执行别名**：Store/MSIX 应用在 `%LOCALAPPDATA%\Microsoft\WindowsApps` 放 `IO_REPARSE_TAG_APPEXECLINK` 类型的 0 字节"exe"（见 [文件系统与缓存](07-filesystem-cache.md)），这就是新装系统上敲 `python` 会跳出 Store 的原因。

### 持久化与传播

```mermaid
flowchart LR
    HKLM["HKLM\SYSTEM\CurrentControlSet<br/>\Control\Session Manager\Environment<br/>系统变量"] --> Explorer
    HKCU["HKCU\Environment<br/>用户变量"] --> Explorer
    Setter["setx / 系统属性对话框<br/>SetEnvironmentVariable User/Machine"] -->|"写注册表"| HKCU
    Setter -->|"广播 WM_SETTINGCHANGE<br/>lParam = Environment"| Explorer["explorer.exe<br/>重建自己的环境块"]
    Explorer -->|"CreateProcess 继承"| NewProc["之后从开始菜单启动的新进程"]
    Old["已运行的终端、IDE、服务"] -.->|"不会自动更新"| Old
```

- 进程环境块是启动时从父进程**复制**的（见 [进程与线程](03-process-thread.md)），这一点和 Linux 一致；区别是 Windows 有一个"全局默认环境"存在注册表里，登录时由 userenv/winlogon 组合成 Explorer 的环境。值类型常为 `REG_EXPAND_SZ`，内含 `%SystemRoot%` 之类引用，在组装时展开。
- 进程的 `Path` = 系统 `Path` + `;` + 用户 `Path`（拼接，不是覆盖）。
- 修改后只有**收到广播并主动重读的程序**（主要是 Explorer）会更新，所以"改了 PATH 要重开终端"；从旧终端里启动的子进程拿到的仍是旧值。服务进程的环境来自 services.exe，通常要重启服务甚至重启机器才生效。
- `setx` 有把值截断到 1024 字符的历史坑；常见写法 `setx PATH "%PATH%;C:\x"` 更糟——`%PATH%` 在当前 shell 里已被展开成"系统 + 用户"的合并值，于是系统 PATH 被复制进用户 PATH，`%VAR%` 引用也丢了。改 PATH 优先用"系统属性 → 环境变量"对话框，或 PowerShell 先读 `[Environment]::GetEnvironmentVariable('Path', 'User')` 再写回同一作用域。

用 C 修改用户变量并广播：

```c
#include <windows.h>
#include <wchar.h>

BOOL SetUserEnv(LPCWSTR name, LPCWSTR value)
{
    HKEY k;
    if (RegOpenKeyExW(HKEY_CURRENT_USER, L"Environment", 0, KEY_SET_VALUE, &k) != ERROR_SUCCESS)
        return FALSE;
    LSTATUS st = RegSetValueExW(k, name, 0, REG_EXPAND_SZ, (const BYTE *)value,
                                (DWORD)((wcslen(value) + 1) * sizeof(WCHAR)));
    RegCloseKey(k);
    if (st != ERROR_SUCCESS) return FALSE;

    DWORD_PTR result;
    // Tell top-level windows (Explorer) to reload; time out on hung windows.
    SendMessageTimeoutW(HWND_BROADCAST, WM_SETTINGCHANGE, 0, (LPARAM)L"Environment",
                        SMTO_ABORTIFHUNG, 5000, &result);
    return TRUE;
}
```

## 日志、临时文件、驱动都在哪

| 想找 | 位置 / 工具 |
|---|---|
| 系统/应用/安全日志 | `System32\winevt\Logs\*.evtx`；`Get-WinEvent`、Event Viewer（见 [系统机制](10-system-mechanisms.md)） |
| Windows Update / 组件服务 | `%SystemRoot%\Logs\CBS\CBS.log`、`%SystemRoot%\Logs\DISM\dism.log`、`Get-WindowsUpdateLog` |
| 驱动安装 | `%SystemRoot%\INF\setupapi.dev.log`（≈ 内核 dmesg 中的 probe 信息 + udev 日志）；`pnputil /enum-drivers` |
| 系统安装/升级 | `%SystemRoot%\Panther\`（setupact.log、setuperr.log） |
| MSI 安装 | 默认不记日志；`msiexec /l*v` 或策略开启后在 `%TEMP%\MSI*.log` |
| 崩溃转储 | `%SystemRoot%\MEMORY.DMP`、`%SystemRoot%\Minidump\`、`%LOCALAPPDATA%\CrashDumps`（WER LocalDumps） |
| 驱动二进制 | `System32\drivers\*.sys`；驱动包原件在 `System32\DriverStore\FileRepository\<inf>_<hash>\` |
| 临时文件 | `%TEMP%`、`C:\Windows\Temp`；清理：磁盘清理 / 存储感知 |

## WOW64：用户态的 32 位兼容层

Linux 跑 32 位程序靠**内核** compat 层（`CONFIG_IA32_EMULATION`，`int 0x80`/`sysenter` 进入后由 `compat_sys_*` 处理 32 位结构布局）+ 用户态装一套 i386 库。Windows 的做法几乎反过来：**内核只认 64 位系统调用**，32 位→64 位的转换完全在**用户态**由几个 DLL 完成，内核仅在进程创建（映射两个 ntdll、建立 32 位 PEB/TEB）和 32 位线程上下文读写上帮一点忙。

### 组件

| 组件 | 作用 |
|---|---|
| `SysWOW64\ntdll.dll`（32 位 ntdll） | 32 位进程看到的 ntdll。其 `Nt*` stub 不执行 `syscall`，而是跳到 `Wow64Transition` 指向的入口 |
| `System32\ntdll.dll`（64 位） | 同一进程中同时映射着的原生 ntdll，真正发起系统调用 |
| `wow64.dll` | WOW64 核心：初始化、系统调用表与参数 thunk（`whNtCreateFile` 这类 `wh` 前缀函数）、异常/APC 的 32↔64 位帧转换、文件系统和注册表重定向 |
| `wow64win.dll` | win32k（GUI/USER/GDI）系统调用的 thunk |
| `wow64cpu.dll` | x64 上的"CPU 模拟器"：管理每线程的 32 位上下文，在 32 位与 64 位代码段之间切换（x86 在 x64 上是硬件直接执行，不是模拟） |
| `wowarmhw.dll` / `xtajit.dll` | ARM64 上分别对应 ARM32 和 x86 的执行引擎；后者是 x86→ARM64 的 JIT 二进制翻译器 |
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
- 32 位进程默认 2 GB 用户地址空间，带 `/LARGEADDRESSAWARE` 时在 WOW64 下可得 4 GB（见 [内存管理](05-memory.md)）。
- 32 位调试器/工具看 64 位进程能力受限（`EnumProcessModules`、`ReadProcessMemory` 高地址等）；诊断工具要用 64 位版本。

### 文件系统重定向

WOW64 在 thunk 路径相关的系统调用时改写路径：

| 32 位进程访问 | 实际去向 |
|---|---|
| `%windir%\System32` | `%windir%\SysWOW64` |
| `%windir%\lastgood\System32` | `%windir%\lastgood\SysWOW64` |
| `%windir%\regedit.exe` | `%windir%\SysWOW64\regedit.exe` |
| `%windir%\Sysnative` | **真正的** `System32`（虚拟别名，只对 32 位进程可见，目录列表中看不到） |
| `System32\catroot`、`catroot2`、`drivers\etc`、`LogFiles`、`spool`、`DriverStore` | 不重定向（豁免目录；具体列表随版本略有变化，以官方文档为准） |

- 32 位安装程序想往 64 位 `System32` 放文件或启动 64 位 `cmd.exe`/`powershell.exe`，应使用 `%windir%\Sysnative\...`。
- `Wow64DisableWow64FsRedirection(&old)` / `Wow64RevertWow64FsRedirection(old)` 可在**当前线程**关闭重定向。危险：关闭期间该线程上所有路径都不重定向，包括加载器加载 32 位 DLL 时——在中间调用任何可能 `LoadLibrary` 的 API 都可能加载到 64 位 DLL 而失败。范围要尽量小，优先用 `Sysnative`。
- `Program Files` **不是**由文件系统重定向实现的，而是 32 位进程里的 `%ProgramFiles%` 和 `FOLDERID_ProgramFiles` 返回 `(x86)` 路径。硬编码 `C:\Program Files` 的 32 位程序会真的写进 64 位目录。

### 注册表重定向

| 32 位进程打开 | 实际看到 |
|---|---|
| `HKLM\SOFTWARE\...` | `HKLM\SOFTWARE\WOW6432Node\...`（部分子键是"共享键"，32/64 共用一份） |
| `HKCU\Software\Classes`、`HKLM\SOFTWARE\Classes`（即 `HKCR`）中的 CLSID 等 | 各自的 `WOW6432Node` |
| `HKLM\SYSTEM`、`HKCU\Software`（Classes 以外）等 | 不重定向，共享 |

- 显式选择视图：`RegOpenKeyExW`/`RegCreateKeyExW`/`RegDeleteKeyExW` 的 `samDesired` 加 `KEY_WOW64_64KEY` 或 `KEY_WOW64_32KEY`（两者互斥）。64 位程序要读 32 位软件写的配置，也得用 `KEY_WOW64_32KEY`。
- Vista 之前还有**注册表反射**（在两个视图间自动同步部分键），Windows 7 起已移除。
- `reg.exe query ... /reg:64`、PowerShell 的 `[Microsoft.Win32.RegistryKey]::OpenBaseKey('LocalMachine', 'Registry64')` 可在命令行选择视图。
- ARM64 上 ARM32 进程的对应键名是 `WowAA32Node`。

### 判断自己/别人是不是 WOW64

```c
#include <windows.h>
#include <stdio.h>

void PrintArch(HANDLE hProcess)
{
    USHORT procMachine = 0, nativeMachine = 0;
    // Windows 10 1511+. procMachine == IMAGE_FILE_MACHINE_UNKNOWN => not a WOW64 process.
    if (!IsWow64Process2(hProcess, &procMachine, &nativeMachine)) {
        printf("IsWow64Process2 failed: %lu\n", GetLastError());
        return;
    }
    printf("WOW64 guest: 0x%04x, native: 0x%04x\n", procMachine, nativeMachine);
    // e.g. 0x014c (IMAGE_FILE_MACHINE_I386) on 0x8664 (AMD64)
    //      0x0000 (not WOW64)              on 0xAA64 (ARM64)
}
```

- 老 API `IsWow64Process(h, &bool)` 只回答"是/否"，在 ARM64 上无法区分 x86 与 ARM32 guest。
- 注意：ARM64 上被模拟的 **x64 进程不是 WOW64 进程**（它是 64 位进程），`IsWow64Process2` 对它返回 `UNKNOWN`；Win11 上可用 `GetProcessInformation(..., ProcessMachineTypeInfo, ...)` 获取进程的实际机器类型（以官方文档为准）。
- 编译期：`_WIN64` 宏；运行期查进程映像位数也可读 PE 头 `IMAGE_FILE_HEADER.Machine`（`dumpbin /headers`）。

### ARM64：WOW64 之外的仿真

| 在 ARM64 Windows 上运行 | 机制 | 目录 |
|---|---|---|
| ARM64 原生 | 直接执行 | `System32`（Win11 上系统 DLL 多为 ARM64X，见下） |
| ARM32（Thumb-2） | WOW64 + `wowarmhw.dll`，硬件直接执行 AArch32 | `SysArm32`（Win11 24H2 起已移除 ARM32 支持，以官方说明为准） |
| x86 32 位 | WOW64 + `xtajit.dll` JIT 翻译，翻译结果由 XtaCache 服务持久缓存 | `SysWOW64`；Win10 ARM 上另有 `SyChpe32` |
| x64 | **不是 WOW64**：Windows 11 起在原生 64 位进程里做 x64→ARM64 动态翻译（24H2 起官方称该仿真器为 Prism） | 使用 `System32` 中 ARM64X 二进制的 ARM64EC 部分 |

- **CHPE**（Compiled Hybrid PE）：Win10 on ARM 为加速 x86 仿真，把一部分 32 位系统 DLL 预编译成"x86 外壳 + ARM64 内部代码"的混合 PE，放在 `SyChpe32`。仿真器遇到 CHPE 页面直接原生执行。
- **ARM64EC**（Emulation Compatible）：Win11 引入的 ABI，ARM64 代码遵循与 x64 兼容的调用约定和寄存器映射，因此**同一进程中** x64 代码（被仿真）和 ARM64EC 代码（原生）可以互相调用。应用可以逐个模块迁移到 ARM64；**ARM64X** PE 同时包含 ARM64 与 ARM64EC/x64 两份代码，供原生 ARM64 进程和 x64/EC 进程共用同一个文件（系统 DLL 就是这样只放一份的）。
- 对照 Linux：`qemu-user` + `binfmt_misc` 是"整个进程跑在翻译器里、系统调用转发给宿主内核"，和 xtajit / x64 仿真的思路一样；但 Linux 需要一整套目标架构的 sysroot（`/usr/x86_64-linux-gnu` 或 chroot），而 Windows 让被仿真代码直接调用系统提供的混合/EC 二进制，跨架构边界在系统 DLL 内部就落地到原生代码。FEX-Emu、box64 的"thunk 到宿主原生库"思路与 ARM64EC 更接近。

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

## 软件安装技术

Windows 没有"一个包管理器 + 一种包格式"：系统组件走 CBS/WinSxS（见 [系统机制](10-system-mechanisms.md)），应用有以下几条路，互相并不知情。

| 技术 | 本质 | 卸载干净吗 | Linux 近似 |
|---|---|---|---|
| **MSI**（Windows Installer） | 关系型数据库格式的声明式包（表：File、Component、Registry、CustomAction ...），由 `msiserver` 服务执行，带事务回滚 | 较好（按 Component 引用计数） | `.deb`/`.rpm` + dpkg/rpm |
| **setup.exe**（NSIS、Inno Setup、InstallShield、WiX Burn 等） | 任意程序，做什么都可以 | 取决于厂商的卸载程序 | `curl \| sh`、`make install` |
| **MSIX / AppX** | 签名的 zip 容器 + 清单，系统负责部署，文件与注册表写入被虚拟化 | 是（系统保证） | Flatpak / Snap |
| **portable / xcopy** | 解压即用 | 删目录 | tarball 到 `/opt` |

### MSI

- 包内是一个 COM 结构化存储的数据库；`ProductCode`（GUID，标识一个产品版本）、`UpgradeCode`（产品家族，用于大版本升级时找到旧版）、`PackageCode`（标识这个 .msi 文件本身）。
- 执行分两阶段：**immediate** 阶段计算要做的操作生成脚本，**deferred** 阶段（以 SYSTEM 运行）执行脚本；任何一步失败则执行**回滚脚本**恢复——这是 MSI 相对 setup.exe 最大的优点，≈ dpkg 的 unpack/configure 但更彻底。自定义动作（Custom Action，嵌入的 DLL/脚本）是破坏这些保证的常见源头。
- 原始 .msi 被缓存在 `C:\Windows\Installer`（重命名为随机名），修复（`msiexec /f`）、卸载、打补丁（`.msp`）都依赖它——手动清理这个目录会导致软件无法卸载/更新。
- 安装上下文：per-machine（`ALLUSERS=1`）或 per-user。

```
msiexec /i app.msi /qn /norestart /l*v install.log   # 静默安装 + 详细日志
msiexec /x {PRODUCT-CODE-GUID} /qn                   # 按 ProductCode 卸载
```

工具：WiX Toolset（以 XML 编写 MSI，≈ 写 spec/debian 目录）、Orca（查看/编辑 MSI 表）、`lessmsi`（解包）。

### setup.exe 与静默安装

没有统一参数：NSIS 常用 `/S`，Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES`，InstallShield `/s /v"/qn"`，很多 setup.exe 只是解出并调用内嵌 MSI 的 bootstrapper。UAC 的"安装程序检测"会对**没有清单声明执行级别**的 32 位 exe，按文件名（含 setup/install/update 等）等启发式自动请求提权（见 [安全模型](09-security.md)）。

### "添加/删除程序"的数据来源

设置 → 应用 列出的传统程序来自注册表 **Uninstall 键**，不是某个包数据库：

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\<KeyName>               64 位、机器级
HKLM\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\<KeyName>   32 位安装程序写的
HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\<KeyName>               每用户安装
```

值：`DisplayName`、`DisplayVersion`、`Publisher`、`InstallLocation`、`UninstallString`、`QuietUninstallString`、`EstimatedSize`、`SystemComponent`（=1 时隐藏）、`WindowsInstaller`（=1 表示 MSI，键名就是 ProductCode）。所谓"卸载"就是运行 `UninstallString`；setup.exe 安装的软件留下的残余全凭厂商自觉。≈ 在 Linux 上只能靠 `/var/lib/dpkg/info/*.list` 知道哪些文件属于谁——而 Windows 对非 MSI 软件连这个都没有。

列出已装软件（注意要同时读两个视图）：

```c
// Enumerate 64-bit and 32-bit views of the machine-wide Uninstall key.
static void ListUninstall(REGSAM view)
{
    HKEY root;
    if (RegOpenKeyExW(HKEY_LOCAL_MACHINE,
                      L"SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall",
                      0, KEY_READ | view, &root) != ERROR_SUCCESS)
        return;
    WCHAR sub[256];
    for (DWORD i = 0; ; i++) {
        DWORD cch = ARRAYSIZE(sub);
        if (RegEnumKeyExW(root, i, sub, &cch, NULL, NULL, NULL, NULL) != ERROR_SUCCESS)
            break;
        WCHAR name[512];
        DWORD cb = sizeof name;
        if (RegGetValueW(root, sub, L"DisplayName", RRF_RT_REG_SZ, NULL, name, &cb) == ERROR_SUCCESS)
            wprintf(L"%s\n", name);
    }
    RegCloseKey(root);
}
// ListUninstall(KEY_WOW64_64KEY); ListUninstall(KEY_WOW64_32KEY);
```

### MSIX / AppX

- **包身份（package identity）**：清单 `AppxManifest.xml` 中的 Name + Publisher（必须与签名证书主题一致）+ Version + 架构，组成 `PackageFullName`；去掉版本和架构得到 `PackageFamilyName`（PFN）。身份是一等公民：AppContainer SID、通知、后台任务、`ApplicationData` 存储都挂在它上面。必须签名才能安装（开发者可用自签证书 + 开发者模式）。
- **部署**：文件解到 `C:\Program Files\WindowsApps\<PackageFullName>\`（ACL 严格，管理员默认也无权列目录），**机器上只存一份**，按用户"注册"（`Add-AppxPackage` 是 per-user 操作）；数据在 `%LOCALAPPDATA%\Packages\<PFN>\`。更新是差量下载 + 原子切换，卸载由系统保证无残留。
- **桌面应用（Desktop Bridge / full trust）**：传统 Win32 程序打包成 MSIX 后不进 AppContainer，但运行在一层轻量的**文件系统和注册表虚拟化**中：
  - 包内的 `VFS\ProgramFilesX64`、`VFS\SystemX64`、`VFS\Windows` 等目录被合并进对应系统路径的视图（≈ overlayfs 的 lowerdir）；
  - 包内 `Registry.dat` 合并进 `HKLM\SOFTWARE` 的视图；
  - 应用对 `%APPDATA%` 等位置的写入被写时复制重定向到包的私有 `LocalCache`（具体规则随版本演进，以官方文档为准）；
  - 实现依赖文件系统 minifilter 和注册表虚拟化，和 Windows 容器用的技术同源（见 [虚拟化与容器](12-virtualization-containers.md)）。
- ≈ Flatpak/Snap，但桌面应用默认没有真正的沙箱。工具：`Get-AppxPackage`、`Add-AppxPackage`、`Remove-AppxPackage`、`MakeAppx.exe`、`SignTool.exe`、MSIX Packaging Tool；App Installer（`.appinstaller` 文件支持自动更新）。Win11 也支持给未打包应用 "sparse package / package with external location" 只为获取身份。

### winget、Chocolatey、Scoop

- **winget**（Windows Package Manager，随 App Installer 分发，Win10 1809+ / Win11 自带）：社区仓库 `microsoft/winget-pkgs` 中是 YAML 清单，每个清单记录**厂商原始安装包的 URL + SHA256 + 静默参数**。winget 下载、校验、然后**运行厂商的 MSI/EXE/MSIX**——它是"apt 的前端"，但没有自己的包格式，也不掌握文件归属；"已安装"是靠匹配 ARP（Uninstall 键）和 AppX 包得出的。
  - `winget search/install/upgrade --all/uninstall/list`，`winget export`/`import`（≈ `dpkg --get-selections`），`winget configure`（基于 DSC 的声明式配置）。还有 `msstore` 源。
- **Chocolatey**：NuGet 包 + PowerShell 安装脚本，通常需管理员，装在 `C:\ProgramData\chocolatey`，用 shim exe 放进 PATH。
- **Scoop**：用户级、无需管理员，装到 `~\scoop\apps\<app>\<version>`，`current` 是指向当前版本的 junction，shim 进 `~\scoop\shims`；JSON 清单放在 git "bucket" 中——最接近 Homebrew / `~/.local` 风格。
- 系统组件与可选功能不归它们管：`DISM /Online /Enable-Feature`、`Add-WindowsCapability`、`Enable-WindowsOptionalFeature`（≈ `apt install` 系统包），Windows Update 负责系统更新（见 [系统机制](10-system-mechanisms.md)）。

## DLL 部署与运行库版本

### 放在哪里

1. **app-local**：DLL 放在 exe 同目录——推荐做法，exe 目录在搜索顺序中排在 System32 之前（除 KnownDLLs 与 API Set 外，见 [进程与线程](03-process-thread.md) 的 DLL 搜索顺序）。代价是每个应用一份、安全更新靠应用自己。
2. **System32 / SysWOW64**：只应由微软或 redistributable 安装程序写入。往 System32 扔自己的 DLL 是 "DLL Hell" 的来源（被别的安装程序用旧版覆盖）；Windows File Protection / WRP（Windows Resource Protection）现在用 ACL 保护系统文件。
3. **Side-by-side（SxS）程序集**：通过清单（manifest）按名称 + 版本 + 公钥 + 架构绑定共享组件，可同时安装多个版本到 `WinSxS`，由 **activation context** 在加载时决定用哪一版。今天它主要用于：
   - `Microsoft.Windows.Common-Controls` 6.0（不声明依赖就拿到 Win2000 风格的旧控件）；
   - 免注册 COM（registration-free COM，在清单里声明 `comClass`）；
   - 历史上 VC++ 2005/2008 的 CRT（`msvcr80/90.dll`）用过 SxS，因部署痛苦在 VS2010 起被放弃。
   
   应用清单（嵌入为 `RT_MANIFEST` 资源 ID 1）还承载 `requestedExecutionLevel`（UAC）、`supportedOS`（兼容性 shim 判断）、`dpiAware`、`longPathAware`、`activeCodePage`（UTF-8）等，是"程序给加载器的元数据"。查看：`mt.exe -inputresource:app.exe;#1 -out:con`，或 sigcheck `-m`。
4. **API Set**：`api-ms-win-core-*.dll` 不是真实文件，而是加载器按 `apisetschema` 映射到实际宿主 DLL 的虚拟名，让微软可以在 DLL 之间搬迁实现而不破坏导入表（见 [进程与线程](03-process-thread.md)）。

### C/C++ 运行库：和 glibc 很不一样

| | Linux | Windows |
|---|---|---|
| C 运行时 | glibc 是系统的一部分，也是系统调用接口 | **UCRT**（`ucrtbase.dll`）自 Windows 10 起是 OS 组件，随 Windows Update 更新；系统接口是 kernel32/ntdll，与 CRT 无关 |
| 编译器运行时 | libgcc_s | `vcruntime140.dll`（异常、`memcpy` 等编译器支持） |
| C++ 标准库 | libstdc++.so.6 | `msvcp140.dll`（及 `msvcp140_1/_2` 等） |
| 分发 | 发行版包管理器 | **VC++ Redistributable**（`vc_redist.x64.exe`），装到 System32；或 app-local 拷贝；或 `/MT` 静态链接 |
| 版本兼容 | 符号版本（`GLIBC_2.34`），向后兼容；要支持老系统就在老系统上构建 | VS2015–2022 共用 v14 ABI，一个 redist 覆盖全部；要求**已安装的 redist 不低于构建所用工具集**。老系统兼容性由 `_WIN32_WINNT`/调用的 API 决定，与 CRT 无关 |
| 一个进程多份 | 几乎总是一份 glibc | 可能同时存在多个 CRT（`msvcrt.dll`、旧 `msvcr100.dll`、UCRT、静态 CRT 各一份）：跨 DLL 边界 `malloc`/`free`、传 `FILE*`、传 `std::string` 都是 bug |

实践规则：

- DLL 的导出接口不要跨 CRT 传递需要释放的内存或 C++ 标准库对象——提供配对的 `Xxx_Free`，或用 COM/纯 C ABI。这是 Linux 上不太需要考虑的约束。
- `/MD`（动态 CRT）+ 安装 redist 是默认；`/MT` 省掉依赖但每个模块一份 CRT 堆。
- 旧 Windows（7/8.1）上 UCRT 需单独更新包；现在基本只需关心 vcruntime/msvcp。
- `msvcrt.dll` 是系统私有的旧 CRT，MinGW 的老工具链链接它；新版 MinGW-w64/MSYS2 的 UCRT64 环境改为链接 UCRT。
- 检查依赖：`dumpbin /dependents app.exe`（≈ `readelf -d`/`ldd`），或开源 Dependencies（替代已过时的 Dependency Walker）；运行时用 ProcMon 过滤 `NAME NOT FOUND`，或 `gflags` loader snaps。

## 观察与排查工具

| 目的 | Windows | Linux 对照 |
|---|---|---|
| 某进程是 32 位还是 64 位 | 任务管理器"详细信息"加"平台"列；Process Explorer；`IsWow64Process2` | `file /proc/<pid>/exe` |
| 某文件的架构 | `dumpbin /headers`、`sigcheck` | `file`、`readelf -h` |
| 路径/注册表被重定向到哪 | ProcMon（显示重定向后的实际路径） | `strace -e trace=file` |
| 已安装软件 | 设置 → 应用、`winget list`、`Get-Package`、`Get-AppxPackage` | `dpkg -l`、`rpm -qa` |
| 文件属于哪个包 | 只有 MSI/MSIX 能查（MSI 组件表、`Get-AppxPackage` 的 InstallLocation） | `dpkg -S`、`rpm -qf` |

## 速查：Linux → Windows

| Linux | Windows |
|---|---|
| `$XDG_CONFIG_HOME` / `~/.config` | `SHGetKnownFolderPath(FOLDERID_RoamingAppData)` |
| `export` 到 `~/.profile` | `HKCU\Environment` + `WM_SETTINGCHANGE` |
| `apt install` | `winget install`（底层仍是厂商 MSI/EXE） |
| Flatpak / Snap | MSIX |
| `dpkg -l` | Uninstall 注册表键 + `Get-AppxPackage` |
| i386 multiarch | WOW64（`SysWOW64` + `WOW6432Node`） |
| qemu-user + binfmt_misc | Windows on ARM 的 x86/x64 仿真 |
| soname 版本 | SxS 清单 / app-local / API Set |

## 延伸阅读

- Windows Internals 7th Part 2, Ch.8 System mechanisms — "WoW64 (Windows-on-Windows)"：WoW64 core、文件系统与注册表重定向、x86 on AMD64 模拟、系统调用与异常分发、ARM32/x86 on ARM64、XTA cache、CHPE
- Windows Internals 7th Part 1, Ch.3 Processes and jobs（进程创建中 WOW64 相关步骤、映像加载器与 DLL 搜索、KnownDLLs/KnownDlls32）
- Windows Internals 7th Part 2, Ch.10（注册表）与 [系统机制](10-system-mechanisms.md) 中 CBS/WinSxS 一节
- Microsoft Learn："File System Redirector"、"Registry Redirector"、"Known Folders"、`IsWow64Process2`、"ARM64EC"、"What is MSIX?"、Windows Installer、winget 文档
- 本书相关章节：[进程与线程](03-process-thread.md)（DLL 加载器与搜索顺序）、[对象、句柄与注册表](02-objects-handles-registry.md)（注册表结构）、[安全模型](09-security.md)（UAC、完整性级别、AppContainer）、[虚拟化与容器](12-virtualization-containers.md)（容器文件系统/注册表虚拟化）
