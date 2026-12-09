# 19 目录布局与软件部署

Linux 有 FHS 和包管理器统一管"文件放哪、怎么装、怎么卸"；Windows 上则是**约定的目录 + Known Folders API** 管"放哪"，**多种安装技术（MSI / setup.exe / MSIX）并存**管"怎么装、怎么卸"。本章把它们对到 Linux 的坐标系上。32 位程序的兼容层 WOW64 见 [17 多架构](17-architectures.md#wow6464-位系统上的-32-位程序)。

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

- **`System32` 在 64 位系统上放的是 64 位 DLL，`SysWOW64` 放的才是 32 位 DLL。** 为了不破坏大量硬编码 `System32` 的源码，微软保留了名字；32 位进程访问 `System32` 时被 WOW64 透明重定向到 `SysWOW64`（见 [17 WOW64](17-architectures.md#文件系统重定向)）。Linux 的命名恰好相反：Fedora/RHEL 的 `/usr/lib64` 是 64 位、`/usr/lib` 是 32 位。
- **没有 `/usr` 与 `/etc` 的分离**：应用把二进制放 `Program Files\<Vendor>\<App>`，机器级配置放 `ProgramData` 或 `HKLM\SOFTWARE\<Vendor>`，用户级配置放 `AppData` 或 `HKCU\Software\<Vendor>`。注册表承担了 `/etc` 的大部分角色（见 [对象、句柄与注册表](03-objects-handles-registry.md)）。
- **"每个应用一个目录"**而不是"按文件类型分到 bin/lib/share"：这更像 `/opt/<app>`。没有全局 `/usr/lib`，应用自带的 DLL 放在自己 exe 旁边（app-local），加载器优先从 exe 所在目录找。
- `Program Files` 的 ACL 只允许管理员/TrustedInstaller 写，普通用户安装软件必须提权——或者改装到 `%LOCALAPPDATA%\Programs`（VS Code、Python 等的 "user installer" 就这样做，≈ `~/.local/bin` + `~/.local/share`）。
- `AppData` 三兄弟：**Roaming** 在域环境下随漫游配置文件在机器间同步（放小的、与机器无关的配置）；**Local** 留在本机（缓存、大文件、机器相关状态）；**LocalLow** 是给 Low 完整性级别进程（如旧 IE 保护模式、某些沙箱）的可写位置（见 [安全模型](11-security.md)）。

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
| `/boot` | EFI 系统分区 `\EFI\Microsoft\Boot` + `System32\winload.efi` | 见 [存储栈](09-storage-stack.md) |
| `/dev`、`/proc`、`/sys` | 无文件系统形式；对象命名空间 `\Device`、`\??` | 见 [03](03-objects-handles-registry.md) |

## Known Folders：别硬编码路径

用户可以把 Documents 移到 D 盘，系统盘不一定是 C:，`Program Files` 在本地化系统上显示名可能不同（磁盘上仍是英文，显示名来自 `desktop.ini`），漫游/重定向策略也可能把 AppData 指向网络共享。所以**永远通过 API 拿路径**——相当于 Linux 上读 `$XDG_*` 环境变量并带默认值，但 Windows 这边是权威 API 而非约定。

```c
#include <windows.h>
#include <stdio.h>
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
| `%PATHEXT%` | `.COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS;.JSE;.WSF;.WSH;.MSC`（较新的 Windows 11 末尾还有 `.CPL`） | 命令解释器按此补全扩展名 |
| `%COMSPEC%` | `C:\Windows\system32\cmd.exe` | ≈ `$SHELL` |
| `%PROCESSOR_ARCHITECTURE%` | `AMD64`；32 位进程里 `x86`（另有 `%PROCESSOR_ARCHITEW6432%`=`AMD64`） | 简陋的位数探测法 |

### PATH 与 PATHEXT 的真实语义

- **PATHEXT 主要由 shell 使用**（cmd、PowerShell），`CreateProcess` 不看它：`CreateProcess` 只会在文件名无扩展名时补 `.exe`，所以不能 `CreateProcess("build")` 来跑 `build.cmd`——要显式调 `cmd.exe /c build.cmd`。≈ Linux 上 `execvp` 只认可执行位和 shebang，但 Windows 用**扩展名**决定"可执行性"，没有 x 位。
- `CreateProcess` 在 `lpApplicationName == NULL` 时的搜索顺序：父进程 exe 所在目录 → **当前目录** → 32 位 System 目录（`System32`）→ 16 位 System 目录 → Windows 目录 → PATH。当前目录排在 PATH 前（cmd 也是）是常见的劫持点；cmd/`SearchPath` 可通过设置环境变量 `NoDefaultCurrentDirectoryInExePath` 关闭（以官方文档为准）。PowerShell 不搜当前目录（要 `.\x.exe`），更像 Unix。
- **App Paths**（`HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\<name>.exe`）让 Win+R / `ShellExecute` 找到不在 PATH 中的程序——`CreateProcess` 和 cmd 不认。
- **执行别名**：Store/MSIX 应用在 `%LOCALAPPDATA%\Microsoft\WindowsApps` 放 `IO_REPARSE_TAG_APPEXECLINK` 类型的 0 字节"exe"（见 [文件系统与缓存](08-filesystem-cache.md)），这就是新装系统上敲 `python` 会跳出 Store 的原因。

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

- 进程环境块是启动时从父进程**复制**的（见 [进程与线程](04-process-thread.md)），这一点和 Linux 一致；区别是 Windows 有一个"全局默认环境"存在注册表里，登录时由 userenv/winlogon 组合成 Explorer 的环境。值类型常为 `REG_EXPAND_SZ`，内含 `%SystemRoot%` 之类引用，在组装时展开。
- 进程的 `Path` = 系统 `Path` + `;` + 用户 `Path`（拼接，不是覆盖）。
- 修改后只有**收到广播并主动重读的程序**（主要是 Explorer）会更新，所以"改了 PATH 要重开终端"；从旧终端里启动的子进程拿到的仍是旧值。服务进程的环境来自 services.exe，而 services.exe 自己的环境块不随广播更新，所以只重启服务往往不够，一般要重启机器才生效（以实测为准）。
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
| 系统/应用/安全日志 | `System32\winevt\Logs\*.evtx`；`Get-WinEvent`、Event Viewer（见 [服务、日志与诊断](13-services-diagnostics.md#事件日志与-etw)） |
| Windows Update / 组件服务 | `%SystemRoot%\Logs\CBS\CBS.log`、`%SystemRoot%\Logs\DISM\dism.log`、`Get-WindowsUpdateLog` |
| 驱动安装 | `%SystemRoot%\INF\setupapi.dev.log`（≈ 内核 dmesg 中的 probe 信息 + udev 日志）；`pnputil /enum-drivers` |
| 系统安装/升级 | `%SystemRoot%\Panther\`（setupact.log、setuperr.log） |
| MSI 安装 | 默认不记日志；`msiexec /l*v` 或策略开启后在 `%TEMP%\MSI*.log` |
| 崩溃转储 | `%SystemRoot%\MEMORY.DMP`、`%SystemRoot%\Minidump\`、`%LOCALAPPDATA%\CrashDumps`（WER LocalDumps） |
| 驱动二进制 | `System32\drivers\*.sys`；驱动包原件在 `System32\DriverStore\FileRepository\<inf>_<hash>\` |
| 临时文件 | `%TEMP%`、`C:\Windows\Temp`；清理：磁盘清理 / 存储感知 |

## 软件安装技术

Windows 没有"一个包管理器 + 一种包格式"：系统组件走 CBS/WinSxS（见 [服务、日志与诊断](13-services-diagnostics.md#windows-update-与组件服务简述)），应用有以下几条路，互相并不知情。

| 技术 | 本质 | 卸载干净吗 | Linux 近似 |
|---|---|---|---|
| **MSI**（Windows Installer） | 关系型数据库格式的声明式包（表：File、Component、Registry、CustomAction ...），由 `msiserver` 服务执行，带事务回滚 | 较好（按 Component 引用计数） | `.deb`/`.rpm` + dpkg/rpm |
| **setup.exe**（NSIS、Inno Setup、InstallShield、WiX Burn 等） | 任意程序，做什么都可以 | 取决于厂商的卸载程序 | `curl \| sh`、`make install` |
| **MSIX / AppX** | 签名的 zip 容器 + 清单，系统负责部署，文件与注册表写入被虚拟化 | 是（系统保证） | Flatpak / Snap |
| **portable / xcopy** | 解压即用 | 删目录 | tarball 到 `/opt` |

### MSI

- 包内是一个 COM 结构化存储的数据库；`ProductCode`（GUID，标识一个产品；小版本更新可以不换，major upgrade 必须换）、`UpgradeCode`（产品家族，用于大版本升级时找到旧版）、`PackageCode`（标识这个 .msi 文件本身）。
- 执行分两阶段：**immediate** 阶段计算要做的操作生成脚本，**deferred** 阶段执行脚本（per-machine 安装时由 msiserver 以 LocalSystem 执行；deferred 自定义动作默认仍模拟用户，要标 `NoImpersonate` 才以 SYSTEM 运行，且只能通过 `CustomActionData` 拿参数）；任何一步失败则执行**回滚脚本**恢复——这是 MSI 相对 setup.exe 最大的优点，≈ dpkg 的 unpack/configure 但更彻底。自定义动作（Custom Action，嵌入的 DLL/脚本）是破坏这些保证的常见源头。
- 原始 .msi 被缓存在 `C:\Windows\Installer`（重命名为随机名），修复（`msiexec /f`）、卸载、打补丁（`.msp`）都依赖它——手动清理这个目录会导致软件无法卸载/更新。
- 安装上下文：per-machine（`ALLUSERS=1`）或 per-user。

```
msiexec /i app.msi /qn /norestart /l*v install.log   # 静默安装 + 详细日志
msiexec /x {PRODUCT-CODE-GUID} /qn                   # 按 ProductCode 卸载
```

工具：WiX Toolset（以 XML 编写 MSI，≈ 写 spec/debian 目录）、Orca（查看/编辑 MSI 表）、`lessmsi`（解包）。

### setup.exe 与静默安装

没有统一参数：NSIS 常用 `/S`，Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES`，InstallShield `/s /v"/qn"`，很多 setup.exe 只是解出并调用内嵌 MSI 的 bootstrapper。UAC 的"安装程序检测"会对**没有清单声明执行级别**的 32 位 exe，按文件名（含 setup/install/update 等）等启发式自动请求提权（见 [安全模型](11-security.md)）。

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
  - 实现依赖文件系统 minifilter 和注册表虚拟化，和 Windows 容器用的技术同源（见 [虚拟化与容器](18-virtualization-containers.md)）。
- ≈ Flatpak/Snap，但桌面应用默认没有真正的沙箱。工具：`Get-AppxPackage`、`Add-AppxPackage`、`Remove-AppxPackage`、`MakeAppx.exe`、`SignTool.exe`、MSIX Packaging Tool；App Installer（`.appinstaller` 文件支持自动更新）。Win10 2004 起（含 Win11）也支持给未打包应用 "sparse package / package with external location" 只为获取身份。

### winget、Chocolatey、Scoop

- **winget**（Windows Package Manager，随 App Installer 分发，支持 Win10 1809+；Win11 和较新的 Win10 默认就有）：社区仓库 `microsoft/winget-pkgs` 中是 YAML 清单，每个清单记录**厂商原始安装包的 URL + SHA256 + 静默参数**。winget 下载、校验、然后**运行厂商的 MSI/EXE/MSIX**——它是"apt 的前端"，但没有自己的包格式，也不掌握文件归属；"已安装"是靠匹配 ARP（Uninstall 键）和 AppX 包得出的。
  - `winget search/install/upgrade --all/uninstall/list`，`winget export`/`import`（≈ `dpkg --get-selections`），`winget configure`（基于 DSC 的声明式配置）。还有 `msstore` 源。
- **Chocolatey**：NuGet 包 + PowerShell 安装脚本，通常需管理员，装在 `C:\ProgramData\chocolatey`，用 shim exe 放进 PATH。
- **Scoop**：用户级、无需管理员，装到 `~\scoop\apps\<app>\<version>`，`current` 是指向当前版本的 junction，shim 进 `~\scoop\shims`；JSON 清单放在 git "bucket" 中——最接近 Homebrew / `~/.local` 风格。
- 系统组件与可选功能不归它们管：`DISM /Online /Enable-Feature`、`Add-WindowsCapability`、`Enable-WindowsOptionalFeature`（≈ `apt install` 系统包），Windows Update 负责系统更新（见 [服务、日志与诊断](13-services-diagnostics.md#windows-update-与组件服务简述)）。

## DLL 部署与运行库版本

### 放在哪里

1. **app-local**：DLL 放在 exe 同目录——推荐做法，exe 目录在搜索顺序中排在 System32 之前（除 KnownDLLs 与 API Set 外，见 [进程与线程](04-process-thread.md) 的 DLL 搜索顺序）。代价是每个应用一份、安全更新靠应用自己。
2. **System32 / SysWOW64**：只应由微软或 redistributable 安装程序写入。往 System32 扔自己的 DLL 是 "DLL Hell" 的来源（被别的安装程序用旧版覆盖）；Windows File Protection / WRP（Windows Resource Protection）现在用 ACL 保护系统文件。
3. **Side-by-side（SxS）程序集**：通过清单（manifest）按名称 + 版本 + 公钥 + 架构绑定共享组件，可同时安装多个版本到 `WinSxS`，由 **activation context** 在加载时决定用哪一版。今天它主要用于：
   - `Microsoft.Windows.Common-Controls` 6.0（不声明依赖就拿到 Win2000 风格的旧控件）；
   - 免注册 COM（registration-free COM，在清单里声明 `comClass`）；
   - 历史上 VC++ 2005/2008 的 CRT（`msvcr80/90.dll`）用过 SxS，因部署痛苦在 VS2010 起被放弃。
   
   应用清单（嵌入为 `RT_MANIFEST` 资源 ID 1）还承载 `requestedExecutionLevel`（UAC）、`supportedOS`（兼容性 shim 判断）、`dpiAware`、`longPathAware`、`activeCodePage`（UTF-8）等，是"程序给加载器的元数据"。查看：`mt.exe -inputresource:app.exe;#1 -out:con`，或 sigcheck `-m`。
4. **API Set**：`api-ms-win-core-*.dll` 不是真实文件，而是加载器按 `apisetschema` 映射到实际宿主 DLL 的虚拟名，让微软可以在 DLL 之间搬迁实现而不破坏导入表（见 [进程与线程](04-process-thread.md)）。

### C/C++ 运行库：和 glibc 很不一样

| | Linux | Windows |
|---|---|---|
| C 运行时 | glibc 是系统的一部分，也是系统调用接口 | **UCRT**（`ucrtbase.dll`）自 Windows 10 起是 OS 组件，随 Windows Update 更新；系统接口是 kernel32/ntdll，与 CRT 无关 |
| 编译器运行时 | libgcc_s | `vcruntime140.dll`（异常、`memcpy` 等编译器支持） |
| C++ 标准库 | libstdc++.so.6 | `msvcp140.dll`（及 `msvcp140_1/_2` 等） |
| 分发 | 发行版包管理器 | **VC++ Redistributable**（`vc_redist.x64.exe`），装到 System32；或 app-local 拷贝；或 `/MT` 静态链接 |
| 版本兼容 | 符号版本（`GLIBC_2.34`），向后兼容；要支持老系统就在老系统上构建 | VS2015 起（到 VS2022，以及 VS2026，以官方文档为准）共用 v14 ABI，装最新的一个 redist 即可覆盖；要求**已安装的 redist 不低于构建所用工具集**。老系统兼容性由 `_WIN32_WINNT`/调用的 API 决定，与 CRT 无关 |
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
| i386 multiarch | WOW64（`SysWOW64` + `WOW6432Node`，见 [17](17-architectures.md#wow6464-位系统上的-32-位程序)） |
| soname 版本 | SxS 清单 / app-local / API Set |

## 延伸阅读

- Windows Internals 7th Part 1, Ch.3 Processes and jobs（映像加载器与 DLL 搜索、KnownDLLs）
- Windows Internals 7th Part 2, Ch.10（注册表）与 [服务、日志与诊断](13-services-diagnostics.md) 中 CBS/WinSxS 一节
- Microsoft Learn："Known Folders"、"What is MSIX?"、Windows Installer、winget 文档
- 本书相关章节：[进程与线程](04-process-thread.md)（DLL 加载器与搜索顺序）、[对象、句柄与注册表](03-objects-handles-registry.md)（注册表结构）、[安全模型](11-security.md)（UAC、完整性级别、AppContainer）、[虚拟化与容器](18-virtualization-containers.md)（容器文件系统/注册表虚拟化）、[多架构](17-architectures.md)（WOW64、文件系统与注册表重定向、ARM64 仿真）
