# 14 控制台与终端

Linux 的终端栈是"内核 tty 层 + line discipline + pty 主从端 + 用户态终端模拟器"，协议是字节流里的转义序列。Windows 的控制台则长期是**一个带结构化 API 的字符网格服务**（读按键记录、写字符格、移动光标），直到 Windows 10 才补上 VT 序列和 ConPTY，两种模型从此并存。理解这一点，大部分"为什么我的程序在 Windows 终端里表现怪异"都能解释。

## 演进史：csrss → conhost → condrv

| 时期 | 控制台窗口由谁实现 | 客户端如何通信 | 控制台句柄性质 |
|---|---|---|---|
| NT 3.1 – Vista | `csrss.exe`（Win32 子系统进程）里的控制台代码 | LPC/ALPC 调到 csrss | **伪句柄**：不是内核对象句柄，值的低两位为 `11`（3、7、11…），kernel32 识别后转成 csrss 调用 |
| Windows 7 | 每个控制台一个 `conhost.exe`，仍由 csrss 拉起（父进程看起来是 csrss） | ALPC，csrss 仍参与转发（如键盘输入经 csrss → conhost → 客户端） | 仍是伪句柄 |
| Windows 8 起 | `conhost.exe` 由**控制台驱动 `condrv.sys`** 协助创建，表现为控制台进程的子进程 | 客户端对 `\Device\ConDrv` 发 read/write/IOCTL，conhost 作为服务端从同一设备取请求 | **真正的内核文件句柄**（`File` 类型对象） |
| Windows 10 1809 起 | 另有 ConPTY：conhost 以无窗口模式运行，把屏幕变化翻译成 VT 序列写进管道 | 同上（客户端无感） | 同上 |

Windows 8 的改动意义很大：控制台句柄变成普通文件句柄后，`DuplicateHandle`、继承、`GetFileType`、`WaitForSingleObject(hConIn)` 都按正常对象语义工作（此前靠 kernel32 对伪句柄逐个特判），`CONIN$` / `CONOUT$` 只是对象管理器里指向 `\Device\ConDrv\CurrentIn` / `CurrentOut` 的符号链接（可用 Sysinternals WinObj 或 `QueryDosDevice` 看到）。键盘输入也不必再"win32k → csrss → ALPC → 客户端"绕一圈。

`conhost.exe` 只是个壳，主要逻辑在 `ConhostV2.dll`（旧版还有 `ConhostV1.dll`，"使用旧版控制台"选项即切回 V1；以实际系统为准）。conhost 的源码已随 Windows Terminal 仓库（microsoft/terminal）开源，名为 **OpenConsole**。

观察：Process Explorer 里 `cmd.exe` 下挂着 `conhost.exe` 子进程；在 conhost 的句柄表中能看到打开的 `\Device\ConDrv`。WinDbg 里 `!handle 0 f File` 也能看到客户端持有的 ConDrv 文件对象。

## 控制台是挂在进程上的对象

Linux 的"控制终端"是 session 的属性（`setsid` + 打开 tty 获得），进程通过 fd 0/1/2 使用它，但 fd 和控制终端是两件事。Windows 的模型是：**每个进程至多附着（attach）一个控制台**，多个进程可以共享同一个控制台；标准句柄是另一回事（下一节）。

| 操作 | 含义 | Linux 近似 |
|---|---|---|
| PE 头 `Subsystem = IMAGE_SUBSYSTEM_WINDOWS_CUI`（链接选项 `/SUBSYSTEM:CONSOLE`） | 加载器启动时若父进程有控制台就继承附着，否则新建一个 | 无对应：Linux 可执行文件不声明是否需要终端 |
| `IMAGE_SUBSYSTEM_WINDOWS_GUI`（`/SUBSYSTEM:WINDOWS`） | 默认不附着任何控制台 | — |
| `AllocConsole()` | 为当前进程新建控制台（起一个新 conhost） | `posix_openpt` + 起个终端模拟器，差别很大 |
| `AttachConsole(pid)` / `AttachConsole(ATTACH_PARENT_PROCESS)` | 附着到别的进程的控制台（GUI 程序想往启动它的命令行打印时常用） | 打开 `/proc/<pid>/fd/0` 指向的 tty，勉强类比 |
| `FreeConsole()` | 脱离控制台；最后一个进程脱离时 conhost 退出、窗口关闭 | `setsid` 后丢掉控制终端 |
| `GetConsoleProcessList()` | 列出附着到同一控制台的所有 PID | 同一 tty 上的前台/后台进程，`ps -t` |
| `GetConsoleWindow()` | 返回控制台窗口的 `HWND`（窗口属于 conhost，不属于你的进程） | — |

`CreateProcess` 的 `dwCreationFlags` 决定子进程的控制台：

| 标志 | 效果 |
|---|---|
| （默认） | CUI 子进程继承父进程的控制台；父进程没有控制台则新建一个 |
| `CREATE_NEW_CONSOLE` | 子进程拿到一个新控制台（新窗口） |
| `CREATE_NO_WINDOW` | 新控制台但**不显示窗口**（conhost 仍在）；后台跑命令行工具常用 |
| `DETACHED_PROCESS` | 子进程**完全没有控制台**；之后它可以自己 `AllocConsole`。与 `CREATE_NEW_CONSOLE` 互斥 |
| `CREATE_NEW_PROCESS_GROUP` | 新的控制台进程组（与 Ctrl+C 投递有关，见后文） |

几个反直觉之处：

- 一个 CUI 程序从资源管理器双击启动会弹出黑窗口，因为"父进程没有控制台 → 新建"；这是 PE 头决定的，代码里无法在启动前阻止（只能启动后 `FreeConsole`，窗口会闪一下）。较新的 Windows 11 引入了在清单里声明控制台分配策略的机制和 `AllocConsoleWithOptions`，用来解决"既想当 CLI 又想当 GUI"的老问题（可用版本以官方文档为准）。
- 窗口的拥有者是 conhost：`GetWindowThreadProcessId(GetConsoleWindow())` 返回的是 conhost 的 PID（Windows 7 之前是 csrss）。
- 控制台没有 "session leader"：最后一个附着进程退出，控制台才销毁；关闭窗口时所有附着进程收到 `CTRL_CLOSE_EVENT`（类似 `SIGHUP`）。

PE 子系统字段见 [架构](01-architecture.md)，进程创建参数见 [进程与线程](04-process-thread.md)。

## 标准句柄：stdin/stdout/stderr

Windows 没有"fd 0/1/2 是约定俗成的整数"这回事。每个进程在 PEB 的 `RTL_USER_PROCESS_PARAMETERS` 里存了三个句柄值，`GetStdHandle(STD_INPUT_HANDLE / STD_OUTPUT_HANDLE / STD_ERROR_HANDLE)` 读出、`SetStdHandle` 修改。CRT 在启动时把它们包装成 `stdin/stdout/stderr` 和 fd 0/1/2。

来源有三种：

1. **控制台附着时**：系统为新控制台打开输入/输出句柄并填进去（或从父进程继承控制台时复用）。
2. **`STARTF_USESTDHANDLES`**：父进程在 `STARTUPINFO.hStdInput/hStdOutput/hStdError` 里指定。句柄必须可继承，且 `bInheritHandles = TRUE`（或配合 `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` 精确限定继承集，见 [对象与句柄](03-objects-handles-registry.md)）。
3. 什么都没有（`DETACHED_PROCESS` 的 GUI/服务进程）：`GetStdHandle` 返回 `NULL`，CRT 的 `printf` 静默失败。

重定向到管道的标准写法（≈ `pipe` + `dup2` + `fork/exec`）：

```c
SECURITY_ATTRIBUTES sa = { sizeof sa, NULL, TRUE };     // inheritable
HANDLE rd, wr;
CreatePipe(&rd, &wr, &sa, 0);
SetHandleInformation(rd, HANDLE_FLAG_INHERIT, 0);        // parent's end must NOT be inherited

STARTUPINFOW si = { sizeof si };
si.dwFlags    = STARTF_USESTDHANDLES;
si.hStdInput  = NULL;                                     // no stdin; parent's console handle would be invalid in the child's new console
si.hStdOutput = wr;
si.hStdError  = wr;
PROCESS_INFORMATION pi;
WCHAR cmd[] = L"cmd.exe /c dir";                          // must be writable
if (CreateProcessW(NULL, cmd, NULL, NULL, TRUE, CREATE_NO_WINDOW, NULL, NULL, &si, &pi)) {
    CloseHandle(wr);                                      // else ReadFile never sees EOF
    char buf[4096]; DWORD n;
    while (ReadFile(rd, buf, sizeof buf, &n, NULL) && n)  // bytes in the child's code page
        fwrite(buf, 1, n, stdout);
    CloseHandle(pi.hThread); CloseHandle(pi.hProcess);
}
CloseHandle(rd);
```

和 Linux 一样，"忘了关父进程里的写端 → 读端永远等不到 EOF"是第一大坑；第二大坑是继承面太广（其他线程并发 `CreateProcess` 时会把这对管道也继承走），用 `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` 解决。

### 判断"是不是控制台"

`isatty(fd)` 的 Windows 对应物是：

```c
DWORD mode;
BOOL isConsole = GetConsoleMode(h, &mode);   // succeeds only for console handles
```

`GetFileType(h) == FILE_TYPE_CHAR` 也会对 `NUL` 和串口返回真，不够精确。注意 MSYS2/Cygwin 的 mintty 在没用 ConPTY 时用**命名管道**冒充终端，于是 Windows 原生程序会认为自己"被重定向了"（不行缓冲、不显示颜色、不交互）——这正是 ConPTY 要解决的问题之一。

### ReadConsole/WriteConsole vs ReadFile/WriteFile

| | `ReadConsoleW` / `WriteConsoleW` | `ReadFile` / `WriteFile` |
|---|---|---|
| 适用句柄 | **只能是控制台**；对管道/文件直接失败 | 任意句柄（控制台、管道、文件、socket） |
| 数据单位 | UTF-16 字符 | 字节，按控制台**代码页**解释 |
| 编码问题 | 无（宽字符直达） | 写：输出字节按 `GetConsoleOutputCP()` 解码；读：输入按 `GetConsoleCP()` 编码 |
| 额外能力 | `CONSOLE_READCONSOLE_CONTROL`（cmd 用它做 Tab 补全的"提前返回"） | 无 |

所以一个"正确打印 Unicode"的程序要分两条路：`GetConsoleMode` 成功则 `WriteConsoleW`，否则把 UTF-16 转成 UTF-8（或约定的编码）用 `WriteFile` 写。Python 3.6+（PEP 528）、Rust 标准库都是这么做的。

### 代码页与 UTF-8

- 控制台有独立的输入/输出代码页，默认是系统 **OEM 代码页**（英文系统 437，简中系统 936），**不是** ANSI 代码页，更不是 UTF-8。`chcp 65001` 或 `SetConsoleCP(CP_UTF8)` / `SetConsoleOutputCP(CP_UTF8)` 切换；这是**整个控制台**的属性，子进程退出后不会自动恢复。
- 用 `WriteFile` 输出 UTF-8 时，多字节字符可能被拆在两次写里；现代 conhost 会缓存不完整的序列，旧版本会输出乱码（以实际系统版本为准）。
- 早期 Windows 10 下，输入代码页设为 65001 时用 `ReadFile` 读非 ASCII 输入会得到空数据或截断；较新版本改善了但仍不建议依赖，交互输入优先用 `ReadConsoleW`。
- CRT 的 `printf` 在文本模式下还会做 `\n → \r\n` 转换；可以 `_setmode(_fileno(stdout), _O_U16TEXT)` 让 `wprintf` 直接走宽字符。
- 进程级 UTF-8（清单 `activeCodePage`）只改变 ACP，**不改变控制台代码页**，见 [API 约定与编程须知](02-api-conventions.md#83-字符串实践utf-8-还是-utf-16) 的 UTF-8 一节。

## Console API vs termios

### 结构化 API：屏幕缓冲区、光标、输入记录

经典 Console API 不是字节流，而是对一个二维字符网格的 RPC：

| 能力 | Console API | Linux 做法 |
|---|---|---|
| 查询窗口/缓冲区大小 | `GetConsoleScreenBufferInfo`（`dwSize` 缓冲区，`srWindow` 可见窗口） | `ioctl(fd, TIOCGWINSZ, &ws)` |
| 尺寸变化通知 | 输入队列里的 `WINDOW_BUFFER_SIZE_EVENT` 记录（需 `ENABLE_WINDOW_INPUT`） | `SIGWINCH` 信号 |
| 移动光标 | `SetConsoleCursorPosition` | 写 `ESC [ row ; col H` |
| 颜色 | `SetConsoleTextAttribute`（16 色属性位） | SGR 序列 `ESC [ 31 m` |
| 读整屏内容 | `ReadConsoleOutputW`（**可以读回**屏幕上的字符） | 做不到：pty 是单向字节流，屏幕状态只在终端模拟器里 |
| 多个屏幕 | `CreateConsoleScreenBuffer` + `SetConsoleActiveScreenBuffer` | 备用屏幕 `ESC [ ? 1049 h` |
| 读按键/鼠标 | `ReadConsoleInputW` 返回 `INPUT_RECORD`：`KEY_EVENT`（含虚拟键码、扫描码、按下/抬起、修饰键状态）、`MOUSE_EVENT`、`WINDOW_BUFFER_SIZE_EVENT`、`FOCUS_EVENT`、`MENU_EVENT` | 原始模式读字节，自己解析转义序列；按键抬起事件根本拿不到 |

`KEY_EVENT` 能区分 Ctrl+I 和 Tab、拿到按键抬起——这是字节流终端做不到的，也是很多 Windows TUI 程序难以移植到 VT 的原因。反过来，"能读回屏幕"使得控制台无法被简单地变成字节流（ConPTY 为此必须在 conhost 内维护完整的缓冲区副本）。

### 控制台模式 ≈ termios 标志

`GetConsoleMode` / `SetConsoleMode` 分别作用于输入句柄和输出句柄，位定义不同：

| 输入模式位 | 含义 | termios 近似 |
|---|---|---|
| `ENABLE_LINE_INPUT` | 行缓冲，回车才返回；由 conhost 做行编辑（退格、方向键、F7 历史） | `ICANON` |
| `ENABLE_ECHO_INPUT` | 回显（仅在 LINE_INPUT 下有效） | `ECHO` |
| `ENABLE_PROCESSED_INPUT` | Ctrl+C 由系统处理成控制事件，不进入输入流 | `ISIG` |
| `ENABLE_WINDOW_INPUT` / `ENABLE_MOUSE_INPUT` | 产生尺寸变化 / 鼠标输入记录 | 无（SIGWINCH / 鼠标上报序列） |
| `ENABLE_VIRTUAL_TERMINAL_INPUT` | 按键转换成 VT 输入序列送给 `ReadFile`/`ReadConsole` | pty 的默认行为 |
| `ENABLE_QUICK_EDIT_MODE`（需带 `ENABLE_EXTENDED_FLAGS`） | 鼠标直接选中文本；**选中时会暂停输出该控制台的程序的写入** | 无 |

| 输出模式位 | 含义 |
|---|---|
| `ENABLE_PROCESSED_OUTPUT` | 处理 `\b`、`\r`、`\n`、`\a` 等控制字符（≈ `OPOST`） |
| `ENABLE_WRAP_AT_EOL_OUTPUT` | 行尾自动换行 |
| `ENABLE_VIRTUAL_TERMINAL_PROCESSING` | 解析输出中的 VT/ANSI 转义序列（Windows 10 1511 起） |
| `DISABLE_NEWLINE_AUTO_RETURN` | `\n` 只换行不回车，更接近 xterm 行为 |

"raw mode" 的 Windows 写法：

```c
HANDLE in = GetStdHandle(STD_INPUT_HANDLE), out = GetStdHandle(STD_OUTPUT_HANDLE);
DWORD inMode, outMode;
GetConsoleMode(in, &inMode);
GetConsoleMode(out, &outMode);
SetConsoleMode(in, (inMode & ~(ENABLE_LINE_INPUT | ENABLE_ECHO_INPUT | ENABLE_PROCESSED_INPUT))
                   | ENABLE_VIRTUAL_TERMINAL_INPUT);                 // ~ cfmakeraw()
SetConsoleMode(out, outMode | ENABLE_VIRTUAL_TERMINAL_PROCESSING
                            | DISABLE_NEWLINE_AUTO_RETURN);
/* ... restore both modes on exit, like tcsetattr(TCSAFLUSH, &saved) */
```

微软官方文档现在明确建议新程序走 VT 序列路线，经典 API 中与"屏幕缓冲区读回、多缓冲区"等相关的部分标注为不再推荐（"Classic Console API" vs "Virtual Terminal"）。

与 Linux 的关键差别：**line discipline 不在内核**。Linux 的 `n_tty` 在内核里做行编辑和回显；Windows 的行编辑在 conhost（用户态）里，由 `ReadConsole` 的语义驱动。`doskey` 宏、F7 历史都是 conhost 功能，所以 PowerShell 用 PSReadLine 自己做行编辑时，必须关掉 `ENABLE_LINE_INPUT`。

另一个常见坑：控制台行输入模式下，**EOF 是行首的 Ctrl+Z 再回车**，Ctrl+D 只是普通字符 `0x04`。

## 两种架构：经典 conhost 与 ConPTY

```mermaid
flowchart LR
    subgraph Classic["经典：conhost 自己画窗口"]
        A1["cmd.exe / app.exe<br/>Console API 或 WriteFile"] -->|"read/write/IOCTL"| D1["condrv.sys<br/>ConDrv 设备对象"]
        D1 --> C1["conhost.exe<br/>缓冲区 + 行编辑 + GDI 渲染窗口"]
        K1["键盘鼠标<br/>win32k 窗口消息"] --> C1
    end
    subgraph Pty["ConPTY：conhost 无头运行"]
        A2["app.exe<br/>同样的 Console API"] -->|"read/write/IOCTL"| D2["condrv.sys"]
        D2 --> C2["conhost.exe 或 OpenConsole.exe<br/>headless，维护缓冲区<br/>渲染器输出 VT 序列"]
        C2 -->|"输出管道：UTF-8 + VT"| T2["终端程序<br/>Windows Terminal / VS Code / sshd"]
        T2 -->|"输入管道：UTF-8 + VT"| C2
    end
```

ConPTY（Pseudo Console，Windows 10 1809 / build 17763 起）的要点：

- 客户端程序**完全不用改**：它仍对 condrv 说"Console API"，conhost 把对网格的修改翻译成 VT 输出，把终端送来的 VT 输入翻译回 `INPUT_RECORD`。这和 Linux pty 的分工不同——Linux 的 pty 只搬字节，语义全在两端；ConPTY 中间的 conhost 是个**双向翻译器**，所以输出不一定逐字节等于程序所写（它会重绘、合并、优化），这点在做 "终端录制/回放" 时要注意。
- 对终端一侧，ConPTY 就像 pty master：一个读管道、一个写管道，加一个 resize 调用。

### ConPTY vs openpty/forkpty

| 步骤 | Linux | Windows ConPTY |
|---|---|---|
| 创建 | `openpty(&master, &slave, NULL, NULL, &ws)` / `posix_openpt` | `CreatePipe` ×2 + `CreatePseudoConsole(size, hInRead, hOutWrite, 0, &hpc)` |
| 把子进程接上 | `fork` → `setsid` → `ioctl(slave, TIOCSCTTY)` → `dup2` 到 0/1/2 → `exec`（`forkpty` 一步做完） | `STARTUPINFOEX` + `PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` + `EXTENDED_STARTUPINFO_PRESENT` |
| 读输出 / 写输入 | `read(master)` / `write(master)` | `ReadFile(outRead)` / `WriteFile(inWrite)` |
| 改尺寸 | `ioctl(master, TIOCSWINSZ, &ws)` → 内核给前台进程组发 `SIGWINCH` | `ResizePseudoConsole(hpc, size)` → conhost 往客户端输入队列放 `WINDOW_BUFFER_SIZE_EVENT` |
| 关闭 | `close(master)` → 会话首进程收 `SIGHUP` | `ClosePseudoConsole(hpc)` → 附着进程收 `CTRL_CLOSE_EVENT` |

代码草图（省略大部分错误处理）：

```c
#include <windows.h>

// Spawn `cmdline` attached to a new pseudo console.
// *toPty: write keystrokes (UTF-8/VT) here; *fromPty: read rendered output (UTF-8/VT) here.
HRESULT SpawnInPty(PWSTR cmdline, COORD size, HPCON *phpc,
                   HANDLE *toPty, HANDLE *fromPty, PROCESS_INFORMATION *pi)
{
    HANDLE inRead, inWrite, outRead, outWrite;
    if (!CreatePipe(&inRead, &inWrite, NULL, 0)) return HRESULT_FROM_WIN32(GetLastError());
    if (!CreatePipe(&outRead, &outWrite, NULL, 0)) return HRESULT_FROM_WIN32(GetLastError());

    HRESULT hr = CreatePseudoConsole(size, inRead, outWrite, 0, phpc);
    CloseHandle(inRead);            // conhost has its own copies now
    CloseHandle(outWrite);
    if (FAILED(hr)) { CloseHandle(inWrite); CloseHandle(outRead); return hr; }

    STARTUPINFOEXW si = { 0 };
    si.StartupInfo.cb = sizeof si;
    si.StartupInfo.dwFlags = STARTF_USESTDHANDLES;  // NULL std handles: don't leak ours to the child
    SIZE_T bytes = 0;
    InitializeProcThreadAttributeList(NULL, 1, 0, &bytes);
    si.lpAttributeList = HeapAlloc(GetProcessHeap(), 0, bytes);
    InitializeProcThreadAttributeList(si.lpAttributeList, 1, 0, &bytes);
    UpdateProcThreadAttribute(si.lpAttributeList, 0, PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE,
                              *phpc, sizeof(HPCON), NULL, NULL);   // the HPCON value itself

    BOOL ok = CreateProcessW(NULL, cmdline, NULL, NULL, FALSE,
                             EXTENDED_STARTUPINFO_PRESENT, NULL, NULL, &si.StartupInfo, pi);
    DeleteProcThreadAttributeList(si.lpAttributeList);
    HeapFree(GetProcessHeap(), 0, si.lpAttributeList);
    if (!ok) return HRESULT_FROM_WIN32(GetLastError());

    *toPty = inWrite;
    *fromPty = outRead;
    return S_OK;
}
// Later: ResizePseudoConsole(hpc, newSize) on window resize;
//        ClosePseudoConsole(hpc) while a reader thread keeps draining fromPty,
//        then close toPty/fromPty and the pi handles.
```

使用注意：

- **必须有线程持续读 `fromPty`**。管道满了 conhost 会阻塞，进而阻塞客户端的写；在一些版本上 `ClosePseudoConsole` 会等待输出被读走后才返回，若在同一线程里先关再读就会死锁（较新版本有改进，以文档为准）。
- `STARTF_USESTDHANDLES` 配空句柄的写法来自 Windows Terminal 的实践：若父进程自身的标准句柄被重定向过，不这么做子进程可能直接继承父进程的句柄而绕过伪控制台。
- `dwFlags` 可传 `PSEUDOCONSOLE_INHERIT_CURSOR`，让 conhost 先查询终端当前光标位置（终端要能回应 DSR 查询），否则 conhost 假设从左上角开始并可能清屏。
- 父进程本身也是控制台程序时，子进程依然附着到伪控制台而非父进程的控制台——`PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE` 优先。

## Windows Terminal 与 OpenConsole

```mermaid
flowchart TB
    WT["WindowsTerminal.exe<br/>标签页 / 窗格 / Atlas 渲染器 / VT 解析"]
    WT -->|"每个窗格一个 ConPTY"| OC["OpenConsole.exe<br/>随 WT 发布的 conhost 构建，headless"]
    OC <-->|"condrv.sys IOCTL"| SH["pwsh.exe / cmd.exe / wsl.exe / ssh.exe"]
    SH -->|"CreateProcess 继承控制台"| CH["子进程如 git.exe<br/>附着同一伪控制台"]
    Legacy["用户双击 app.exe<br/>系统 conhost.exe 启动"] -->|"默认终端设置：交接 handoff"| WT
```

- Windows Terminal 自带 `OpenConsole.exe`（与系统 `conhost.exe` 同源但版本更新），这样新的 ConPTY 修复不必等系统更新。
- **默认终端**（Windows 11 22H2 起可设为 Windows Terminal）：系统 conhost 启动后发现设置指向 WT，就通过 COM 把这个控制台会话"交接"出去，由 WT 包内的 OpenConsole 以 ConPTY 方式接手服务端、WT 负责显示（细节以 microsoft/terminal 文档为准）。所以在 Win11 上双击一个 CUI 程序，看到的窗口可能是 WT 而不是 conhost。
- VS Code 集成终端（node-pty）、Alacritty/WezTerm 的 Windows 版都走 ConPTY；Cygwin 3.1+/MSYS2 的 pty（mintty 底下）也可启用 ConPTY 支持。
- WSL 中的 Linux 进程有自己真正的 pty（在 WSL 内核或 WSL1 的 lxcore 中）；`wsl.exe` 在 Windows 一侧只是个控制台程序，负责把 VT 字节在 ConPTY 和 Linux pty 之间转发。

## Ctrl+C / Ctrl+Break 的传播

Linux：终端驱动看到 `VINTR` 字符，向 tty 的**前台进程组**发 `SIGINT`。进程组、会话、控制终端三者共同决定"谁收到"，shell 用 `tcsetpgrp` 切换前台组实现作业控制。

Windows：

1. 在 `ENABLE_PROCESSED_INPUT` 模式下，conhost 识别 Ctrl+C / Ctrl+Break。
2. 系统向**附着到该控制台的所有进程**投递 `CTRL_C_EVENT` / `CTRL_BREAK_EVENT`（不区分前后台）。
3. 每个进程内，系统**新建一个线程**执行 `kernelbase!CtrlRoutine`，按注册的逆序调用 `SetConsoleCtrlHandler` 的 handler；全部返回 `FALSE` 时默认动作是 `ExitProcess`。handler 示例见 [进程与线程](04-process-thread.md)。

| 概念 | Linux | Windows |
|---|---|---|
| 中断键 | `SIGINT` 发给前台进程组 | `CTRL_C_EVENT` 发给控制台上**所有**进程 |
| 进程组 | `setpgid`，任意划分 | `CREATE_NEW_PROCESS_GROUP`；组 ID = 组首进程 PID |
| 程序化发送 | `kill(-pgid, SIGINT)` | `GenerateConsoleCtrlEvent(CTRL_BREAK_EVENT, pgid)`；只能发给**与自己共享同一控制台**的进程 |
| 忽略 | `signal(SIGINT, SIG_IGN)` | `SetConsoleCtrlHandler(NULL, TRUE)`（可被子进程继承） |
| 挂断 | `SIGHUP` | `CTRL_CLOSE_EVENT`；handler 返回后进程仍会被结束，只有有限时间清理（约 5 秒量级，以文档为准） |
| 作业控制 | `SIGTSTP`/`SIGCONT`、`fg`/`bg`、`tcsetpgrp` | **没有**。Ctrl+Z 不是挂起；没有前后台进程组的概念 |
| 后台进程读终端 | `SIGTTIN` | 无保护，多个进程会争抢同一输入队列 |

`GenerateConsoleCtrlEvent` 的怪癖（几乎每个写进程管理器的人都会踩）：

- `CTRL_C_EVENT` **不能限定到某个进程组**：`dwProcessGroupId` 非 0 时调用成功，但该组进程收不到 Ctrl+C；传 0 则发给整个控制台（包括调用者自己）。
- 用 `CREATE_NEW_PROCESS_GROUP` 创建的进程，Ctrl+C 处理默认被禁用（相当于继承了 `SetConsoleCtrlHandler(NULL, TRUE)`），只响应 Ctrl+Break。
- 因此"优雅地中断一个子进程"的常见做法是：子进程放入新进程组，父进程发 `CTRL_BREAK_EVENT` 给该组；或者子进程在另一个控制台里，父进程临时 `FreeConsole` + `AttachConsole(childPid)` + `GenerateConsoleCtrlEvent(CTRL_C_EVENT, 0)`（自己先忽略 Ctrl+C），再切回。都很丑，这是 Windows 缺少 `kill(pid, SIGINT)` 的直接代价。
- GUI 进程和服务没有控制台，收不到这些事件；对它们只能用窗口消息、服务控制或自定义 IPC（参见 [服务、日志与诊断](13-services-diagnostics.md#服务与-scm-vs-systemd)）。

在 ConPTY 下，终端往输入管道写 `0x03`，conhost 在 processed 模式下照样转换成 `CTRL_C_EVENT`——与 Linux 终端写 `^C` 到 pty master 的效果一致。

## Shell：cmd 与 PowerShell

- **cmd.exe**：经典控制台 shell，管道 `a | b` 用匿名管道连接两个进程的标准句柄，传输的是**字节**（编码随各程序而定）。行编辑、历史都来自 conhost。
- **PowerShell**：管道里传的是 **.NET 对象**（`Get-Process | Where-Object CPU -gt 10 | Sort-Object WS`），没有 "解析 `ps` 文本输出" 这一步。只有在与外部程序交互时才转为文本：写给原生程序时按 `$OutputEncoding` 编码，读原生程序输出时按 `[Console]::OutputEncoding` 解码成字符串行。后果是早期版本中 `a.exe | b.exe` 或 `a.exe > file` 会把二进制数据弄坏；PowerShell 7.4 起原生程序之间的管道和重定向保留原始字节（以版本说明为准）。Windows PowerShell 5.1 的 `>` 默认写 UTF-16LE 文件，也是常见坑。
- 参数传递：Windows 的命令行是**一整个字符串**（`GetCommandLineW`），由每个程序自己（通常是 CRT）拆成 `argv`，没有 `execve` 的 `argv[]` 数组。不同程序的拆分规则不一，这是 shell 引号问题的根源（`CreateProcess` 参见 [进程与线程](04-process-thread.md)）。

## SSH 服务端

Windows 自带 OpenSSH（可选功能，`sshd` 服务）。交互会话时 sshd 为每个会话创建 ConPTY，把网络上收到的字节写入伪控制台输入、把 VT 输出发回客户端，相当于 Linux sshd 的 `openpty` 流程；在没有 ConPTY 的旧系统上使用自带的 `ssh-shellhost.exe` 模拟（细节以 Win32-OpenSSH 项目文档为准）。

- 默认 shell 是 `cmd.exe`，可通过注册表 `HKLM\SOFTWARE\OpenSSH` 下的 `DefaultShell` 改成 `pwsh.exe`（填完整路径）。
- 客户端发来的窗口大小变化（`window-change` 请求）对应 `ResizePseudoConsole`。
- 非交互的 `ssh host cmd` 不分配 pty 时，子进程的标准句柄是管道——此时 `GetConsoleMode` 失败，程序会进入"被重定向"分支。

## 概念对照表

| Linux | Windows | 备注 |
|---|---|---|
| tty 驱动 / `n_tty` line discipline（内核） | conhost（用户态）+ `condrv.sys`（只负责转发 I/O） | 行编辑和回显在用户态 |
| `/dev/ttyN`、`/dev/pts/N` | `\Device\ConDrv`，`CONIN$`/`CONOUT$` | 打开 `CONOUT$` 可绕过重定向直接写控制台 |
| pty master | ConPTY 的两根管道 + `HPCON` | |
| pty slave | 客户端看到的"控制台" | 客户端分不清是真控制台还是 ConPTY |
| 终端模拟器（xterm、gnome-terminal） | conhost 窗口 / Windows Terminal | |
| 控制终端（session 属性） | 进程附着的控制台（进程属性） | |
| `setsid`、`TIOCSCTTY` | `FreeConsole` / `AllocConsole` / `AttachConsole` | |
| `isatty` | `GetConsoleMode` 成功与否 | |
| `termios`（`ICANON`/`ECHO`/`ISIG`/`OPOST`） | `SetConsoleMode` 的输入/输出模式位 | |
| `TIOCGWINSZ` / `TIOCSWINSZ` | `GetConsoleScreenBufferInfo` / `ResizePseudoConsole` | |
| `SIGWINCH` | `WINDOW_BUFFER_SIZE_EVENT` 输入记录 | 不是异步通知，要从输入队列里读 |
| `SIGINT` / `SIGQUIT` | `CTRL_C_EVENT` / `CTRL_BREAK_EVENT` | 发给控制台所有进程 |
| `SIGHUP` | `CTRL_CLOSE_EVENT` | |
| 进程组 / 前台进程组 | 控制台进程组（仅用于 Ctrl 事件） | 无前后台之分 |
| `SIGTSTP` / 作业控制 | 无 | |
| terminfo / `TERM` | 无；VT 支持靠 `ENABLE_VIRTUAL_TERMINAL_PROCESSING` | WT 设置 `WT_SESSION` 环境变量可用于识别 |
| locale / `LANG=*.UTF-8` | 控制台代码页 `chcp 65001` + 进程 ACP | 两者独立 |
| `script` / `asciinema` | 基于 ConPTY 自己录；输出是 conhost 重绘后的流 | |

## 观察与调试工具

- Process Explorer：控制台进程的 conhost 子进程；句柄视图里的 `\Device\ConDrv`。
- `tasklist /v`、`Get-Process` 看 conhost/OpenConsole 实例；`GetConsoleProcessList` 编程获取。
- WinObj：`\GLOBAL??\CONIN$`、`CONOUT$`、`CON` 的符号链接目标。
- `mode con`：查看/设置缓冲区大小和代码页；`chcp`：查看/设置代码页。
- microsoft/terminal 仓库自带的测试工具和 VT 文档（"Console Virtual Terminal Sequences" 页）是理解 conhost 行为最直接的资料。

## 延伸阅读

- Windows Internals 7th Part 1, Ch.2 System architecture（Console window host 一节：csrss → conhost → ConDrv 的演进）；Ch.3 Processes and jobs（控制台进程与 conhost 在作业中的关系）
- Windows 10 System Programming Part 1, Ch.11 File and Device I/O（`QueryDosDevice` 查看 `CONIN$`/`CONOUT$` 等指向 `\Device\ConDrv` 的符号链接）；Ch.3 Processes（`CreateProcess` 标志、`STARTUPINFO`、句柄继承）
- Microsoft Learn："Consoles"文档集（Console API 参考、"Classic Console API vs Virtual Terminal"、"Console Virtual Terminal Sequences"、"Creating a Pseudoconsole session"、`GenerateConsoleCtrlEvent`、`SetConsoleCtrlHandler`）
- Windows Command Line 博客的 ConPTY 系列文章（Rich Turner 等，2018）
- microsoft/terminal（Windows Terminal + OpenConsole 源码）；PowerShell/Win32-OpenSSH 项目文档
- 本书相关章节：[架构](01-architecture.md)、[对象与句柄](03-objects-handles-registry.md)、[进程与线程](04-process-thread.md)、[I/O 系统](07-io.md)、[工具与调试](20-tools-debugging.md)
