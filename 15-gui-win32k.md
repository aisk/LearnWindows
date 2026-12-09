# 15 GUI 子系统：win32k、窗口与消息循环

就算你从不写界面，也绕不开窗口和消息：COM STA 靠隐藏窗口编组调用，托盘程序、设备/电源通知、"程序未响应"、钩子注入、UIPI 都是这套机制的副作用。本章站在系统程序员角度讲 Windows GUI 栈的骨架，不讲控件和绘图细节。

## 整体分层：GUI 为什么在内核里

分层（上层调用下层）：框架（Win32 / WinForms / WPF / WinUI / Qt）→ `user32.dll` / `gdi32.dll` → `win32u.dll`（syscall 存根）→ `win32k.sys` → `win32kbase.sys` + `win32kfull.sys`（会话空间）→ `dxgkrnl.sys` → WDDM 显卡驱动；旁边是每会话的 `csrss.exe`（托管 RIT 等内核线程）和 `dwm.exe`（合成器）。整体架构图见 [架构](01-architecture.md)。

- **user32.dll**（窗口管理器 API：`CreateWindowEx`、`GetMessage`、`SendMessage`...）和 **gdi32.dll**（GDI 绘图）是用户态入口；Win10 起真正的 syscall 存根被拆进 **win32u.dll**（导出 `NtUserXxx` / `NtGdiXxx`，未文档化）。
- **win32k.sys**：内核里的窗口管理器 + GDI。Win10 起拆分为薄的 `win32k.sys` + `win32kbase.sys`（大致是输入、USER 对象、消息等基础部分）+ `win32kfull.sys`（完整桌面功能）；手机/IoT SKU 只加载其中一部分（Win10 Mobile 时代曾有 `win32kmin.sys`）。拆分的目的之一是缩小攻击面。
- **为什么在内核**：NT 3.x 时窗口管理器和 GDI 在 csrss 进程里，每次 GUI 调用都是一次 LPC 往返；NT 4.0 为了性能把它们搬进内核（见 [架构](01-architecture.md)）。代价是：一个巨大的、历史悠久的、带大量回调的内核组件——win32k 长期是本地提权漏洞的重灾区。
- **Shadow SSDT**：GUI 线程的 `KTHREAD` 指向 `KeServiceDescriptorTableShadow`，它比普通表多一张 win32k 服务表；syscall 号的 bit 12 选表（`NtUser*`/`NtGdi*` 编号在 `0x1000` 以上）。细节见 [架构](01-architecture.md) 的 syscall 一节。
- **会话空间（session space）**：win32k 的数据结构（窗口、桌面堆、GDI 对象）放在每会话独立的内核地址范围里，不同会话的同一虚拟地址映射到不同物理页。所以 RDP 会话、Session 0 各有一套独立的窗口世界。
- **csrss.exe**：仍然每会话一个；win32k 的若干系统线程（**raw input thread (RIT)**、desktop thread）以 csrss 为宿主进程运行（代码在内核，借 csrss 的进程上下文）。所以晃鼠标时会看到 csrss 有内核态 CPU 时间。
- **dxgkrnl.sys + WDDM 驱动**：现代图形的实际路径；GDI 自 Vista（WDDM）起基本变成软件渲染到内存表面，再交给 DWM 合成（Win7 恢复了少量 GDI 操作的硬件加速）。

### win32k 锁定（沙箱）

既然 win32k 是巨大攻击面，浏览器渲染进程等沙箱干脆整个禁用它：

- 进程缓解策略 `ProcessSystemCallDisablePolicy`（`PROCESS_MITIGATION_SYSTEM_CALL_DISABLE_POLICY.DisallowWin32kSystemCalls`），也可在 `CreateProcess` 时用 `PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY` 设置。开启后任何 win32k syscall 都失败——连 `user32.dll` 都不能正常加载初始化。Chrome/Edge/Firefox 的渲染（内容）进程等使用。
- 另有基于过滤表的 "win32k syscall filtering"，只允许白名单内的 win32k 调用（用于部分 AppContainer 场景；细节未公开，以官方文档为准）。
- Linux 类比：seccomp 掉"所有和图形相关的 syscall"——但 Linux 根本没有这类 syscall，GUI 协议走普通 socket。这正是两边架构差异的缩影。

## Window Station 与 Desktop（回顾）

层次是 **Session → Window Station → Desktop → 窗口**，详见 [架构](01-architecture.md)。要点：

- 只有 `WinSta0` 是交互式的（连着显示器、键盘鼠标）。其下常见桌面：`Default`（用户桌面）、`Winlogon`（安全桌面：登录、UAC 提示）。
- 窗口、菜单、钩子属于**桌面**；剪贴板、全局原子表属于**窗口站**。窗口消息不能跨桌面发送，`FindWindow` 也只在当前桌面找。
- 线程第一次调用 USER 时被绑定到进程的窗口站/桌面（由 `STARTUPINFO.lpDesktop` 或继承决定），之后可用 `SetThreadDesktop` 切换（前提是该线程还没有窗口/钩子）。
- 窗口站和桌面是**真正的内核对象**（有 ACL，可以 `OpenDesktop`），但桌面里的窗口不是——见下一节。

## 窗口属于线程，HWND 不是内核句柄

| 概念 | Windows | Linux 对照 | 差别 |
|---|---|---|---|
| 窗口 | `HWND`，由 win32k 管理 | X11 `Window` XID / Wayland `wl_surface` | XID 由 X server 分配，HWND 由内核分配 |
| 归属 | **创建它的线程**拥有它 | 归属 client 连接 | Windows 是线程粒度，不是进程粒度 |
| 句柄空间 | 会话级 **USER 句柄表**，同会话所有进程看到同一个 HWND 值 | XID 在整个 display 全局 | 都不是 fd；不需要 `DuplicateHandle` |
| 生命周期 | 线程退出 → 其窗口全部销毁 | 连接断开 → 资源释放 | |
| 事件队列 | **每线程**一个消息队列 | 每连接一个事件队列 | |

- **HWND 不是内核对象句柄**：不在进程句柄表里，不能 `CloseHandle`、`WaitForSingleObject`，没有 ACL（保护靠桌面边界 + UIPI）。它是 win32k USER 句柄表的索引加一个复用计数，值在 64 位系统上也只用低 32 位，因此 32/64 位进程之间可以互传 HWND。GDI 对象（`HDC`、`HBITMAP`、`HFONT`）在另一张 GDI 句柄表里，按进程隔离。对象分类见 [对象与句柄](03-objects-handles-registry.md)。
- 配额：每进程 USER 对象和 GDI 对象默认上限各约 10,000（注册表 `USERProcessHandleQuota` / `GDIProcessHandleQuota`），会话总量也有上限。泄漏 GDI 对象会让界面出现"画不出来"的诡异故障；任务管理器"详细信息"页可加 "USER 对象" / "GDI 对象" 列。
- `DestroyWindow` 只能在拥有该窗口的线程调用；跨线程关窗口应 `PostMessage(hwnd, WM_CLOSE, 0, 0)`。

### GUI 线程转换与消息队列的惰性创建

新线程起初是普通线程，没有消息队列。**第一次发起 win32k syscall**（几乎任何 USER/GDI 调用）时，内核把它"转换为 GUI 线程"：切换到 shadow 服务表、换更大的内核栈、在 win32k 里分配 per-thread 结构（`THREADINFO`，含消息队列与输入状态）；进程首次转换时也会分配 per-process 结构。参见 [进程与线程](04-process-thread.md) 里的 `W32THREAD`/`W32PROCESS`。

实际后果：

- `PostThreadMessage` 发给一个还没调用过 USER 的线程会失败（`ERROR_INVALID_THREAD_ID`）。官方文档给的惯用法：目标线程先调用一次 `PeekMessage(&msg, NULL, WM_USER, WM_USER, PM_NOREMOVE)` 强制建队列，再 `SetEvent` 通知发送方"可以投递了"。
- 只加载 `user32.dll` 也会触发进程级 GUI 初始化（`DllMain` 里会调用 win32k），这就是 win32k 锁定的进程不能链接 user32 的原因；纯后台服务最好别无谓地依赖 user32。

## 消息循环

```mermaid
flowchart LR
    HW["键盘 / 鼠标<br/>HID 驱动"] --> RIT["Raw Input Thread<br/>win32k, 宿主 csrss"]
    RIT -->|"按焦点/捕获/命中测试<br/>路由到窗口所属线程"| Q["目标线程的<br/>输入队列 + 投递队列"]
    Post["其他线程 PostMessage"] --> Q
    Send["其他线程 SendMessage"] -->|"发送消息队列<br/>优先处理"| Loop
    Q --> Loop["消息循环<br/>GetMessage / PeekMessage"]
    Loop --> TM["TranslateMessage<br/>WM_KEYDOWN → WM_CHAR"]
    TM --> DM["DispatchMessage"]
    DM --> WP["WndProc<br/>窗口类注册的回调"]
```

最小循环：

```c
MSG msg;
BOOL r;
while ((r = GetMessageW(&msg, NULL, 0, 0)) != 0) {
    if (r == -1) break;             /* error, e.g. invalid hwnd filter */
    TranslateMessage(&msg);         /* synthesize WM_CHAR from key messages */
    DispatchMessageW(&msg);         /* calls the target window's WndProc */
}
/* msg.wParam holds the exit code passed to PostQuitMessage */
```

- `GetMessage` 阻塞直到有消息，收到 `WM_QUIT` 返回 0。`PeekMessage(..., PM_REMOVE)` 非阻塞，游戏循环常用。
- `DispatchMessage` 只是根据 `msg.hwnd` 找到窗口类的 `WndProc` 并调用——**WndProc 总是在拥有窗口的线程上执行**。这就是 STA 的基础：只要对象的调用都变成发往某个窗口的消息，它就天然串行在一个线程上（见 [COM](16-com-rpc-wmi.md)）。
- `GetMessage` 取消息的大致优先级：**先处理所有挂起的 sent 消息（直接调 WndProc，不经循环返回）** → posted 消息 → 输入消息 → `WM_PAINT` → `WM_TIMER`（`WM_QUIT` 也是"标志位"式的，在投递队列取空后才返回）。`WM_PAINT`、`WM_TIMER` 不是真的排在队列里，而是队列上的状态位，在队列空时"合成"出来，因此天然合并、天然低优先级。
- 消息有两个指针宽度的参数 `WPARAM`/`LPARAM`。系统定义消息在 `WM_USER` 以下；私有消息用 `WM_APP` 起的范围（`WM_USER` 范围会和控件自定义消息冲突）；跨进程约定用 `RegisterWindowMessage`。
- 投递队列有上限（默认每队列约 10,000 条，注册表 `USERPostMessageLimit`），满了 `PostMessage` 返回失败——别拿它当无界队列。

### SendMessage vs PostMessage

| | `PostMessage` | `SendMessage` |
|---|---|---|
| 语义 | 入队后立即返回 | 同步调用，等 WndProc 返回值 |
| 同线程 | 入队 | **直接调用 WndProc**（就是个函数调用） |
| 跨线程/进程 | 入投递队列 | 进入目标线程的 sent 队列，发送方阻塞 |
| 接收方何时处理 | 循环取到时 | 接收方下次调用 `GetMessage`/`PeekMessage`/`WaitMessage`/`SendMessage` 等时 |
| 变体 | `PostThreadMessage`（无窗口，`hwnd=NULL`） | `SendMessageTimeout`、`SendNotifyMessage`（跨线程时不等）、`SendMessageCallback` |
| 传指针 | 跨进程无意义 | 系统定义的部分消息会被 win32k 跨进程编组（如 `WM_SETTEXT`、`WM_COPYDATA`） |

跨线程 `SendMessage` 是**可重入的阻塞**：发送方在等回复期间，如果有别的线程 send 给它，它会先去处理那条 sent 消息（否则 A→B、B→A 互相 send 就死锁）。但它**不处理** posted 消息和输入。

```mermaid
sequenceDiagram
    participant A as Thread A
    participant W as win32k
    participant B as Thread B UI
    A->>W: SendMessage hwndB
    W->>B: 放入 B 的 sent 队列, 唤醒 B
    Note over A: A 阻塞, 但仍会处理发给 A 的 sent 消息
    B->>W: GetMessage 时先处理 sent 队列
    W->>B: 调用 WndProc
    B->>W: WndProc 返回 LRESULT
    W->>A: 返回结果, A 继续
```

常见坑：

- **死锁**：B 卡在 `WaitForSingleObject`（不泵消息）等 A，而 A 正 `SendMessage` 给 B。修复：B 用 `MsgWaitForMultipleObjectsEx`；A 改用 `PostMessage` 或 `SendMessageTimeout(..., SMTO_ABORTIFHUNG, ...)`。
- **重入**：WndProc 在处理消息 X 时调用了任何会泵 sent 消息的 API（跨线程 `SendMessage`、`MessageBox`、模态对话框、COM 跨套间调用），就可能在**同一线程的同一调用栈**里再次进入 WndProc 处理消息 Y。状态机必须对重入安全。`InSendMessageEx` 可判断当前是否在处理别人 send 来的消息，`ReplyMessage` 可提前给发送方返回值。
- **广播**：`SendMessage(HWND_BROADCAST, ...)` 会被任何一个挂住的顶层窗口卡死，用 `SendMessageTimeout` + `SMTO_ABORTIFHUNG`。

### 把内核对象等待并进消息循环

Linux 的事件循环把一切都变成 fd 丢进 `epoll`；Windows GUI 线程的"万能等待"是 **`MsgWaitForMultipleObjectsEx`**：同时等最多 `MAXIMUM_WAIT_OBJECTS - 1`（63）个内核对象 **和** 本线程消息队列。返回 `WAIT_OBJECT_0 + nCount` 表示有消息。

- 务必带 `MWMO_INPUTAVAILABLE`：否则它只对**上次检查以来新到达**的消息唤醒；如果你上一轮 `PeekMessage` 没取干净，剩下的消息不会唤醒你，循环就"卡住"了。
- `MWMO_ALERTABLE` 让它也执行 APC（配合 `ReadFileEx` 之类的完成例程，见 [I/O](07-io.md)）。
- 需要等 I/O 时，更常见的做法是：I/O 在线程池/IOCP 上完成，完成回调 `PostMessage` 回 UI 线程——即"后台线程干活，UI 线程只泵消息"。
- COM STA 线程里阻塞等待应使用 `CoWaitForMultipleHandles`（内部泵消息并处理 COM 重入规则）。

## 示例：消息专用窗口 + 事件等待

消息专用窗口（message-only window，父窗口传 `HWND_MESSAGE`）不可见、不参与 Z 序、不能被 `EnumWindows` 枚举、**收不到广播消息**，但可以收 `PostMessage`/`SendMessage`/`WM_TIMER`。它是"我只想要一个线程亲和的消息端点"时的标准做法：后台线程把结果投递回某个线程、实现 STA 风格的串行化、接收 `RegisterDeviceNotification`/`WTSRegisterSessionNotification` 之类以 HWND 为目标的通知。

```c
#include <windows.h>
#include <stdio.h>

#define WM_APP_RESULT (WM_APP + 1)

static HWND   g_hwnd;
static HANDLE g_stop;   /* manual-reset event: "shut down" */

static LRESULT CALLBACK WndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    switch (msg) {
    case WM_APP_RESULT:              /* runs on the owning (main) thread */
        printf("result %llu from worker\n", (unsigned long long)wp);
        return 0;
    case WM_TIMER:
        printf("tick\n");
        return 0;
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    }
    return DefWindowProcW(hwnd, msg, wp, lp);
}

static DWORD WINAPI Worker(void *arg)
{
    (void)arg;
    for (ULONG_PTR i = 0; i < 3; i++) {
        Sleep(700);
        PostMessageW(g_hwnd, WM_APP_RESULT, (WPARAM)i, 0);  /* hand result to owner thread */
    }
    SetEvent(g_stop);
    return 0;
}

int main(void)
{
    WNDCLASSEXW wc = { sizeof(wc) };
    wc.lpfnWndProc   = WndProc;
    wc.hInstance     = GetModuleHandleW(NULL);
    wc.lpszClassName = L"DemoMessageOnly";
    if (!RegisterClassExW(&wc)) return 1;

    g_hwnd = CreateWindowExW(0, wc.lpszClassName, NULL, 0, 0, 0, 0, 0,
                             HWND_MESSAGE, NULL, wc.hInstance, NULL);
    g_stop = CreateEventW(NULL, TRUE, FALSE, NULL);
    if (!g_hwnd || !g_stop) return 1;

    SetTimer(g_hwnd, 1, 500, NULL);
    HANDLE th = CreateThread(NULL, 0, Worker, NULL, 0, NULL);
    if (!th) return 1;

    BOOL stopping = FALSE;
    for (;;) {
        DWORD r = MsgWaitForMultipleObjectsEx(1, &g_stop, INFINITE,
                                              QS_ALLINPUT, MWMO_INPUTAVAILABLE);
        if (r == WAIT_FAILED) break;

        MSG msg;                     /* drain first: results posted before SetEvent */
        while (PeekMessageW(&msg, NULL, 0, 0, PM_REMOVE)) {
            if (msg.message == WM_QUIT) goto done;
            TranslateMessage(&msg);
            DispatchMessageW(&msg);
        }

        if (r == WAIT_OBJECT_0 && !stopping) {
            stopping = TRUE;
            DestroyWindow(g_hwnd);   /* WM_DESTROY -> PostQuitMessage; next pass sees WM_QUIT */
        }
    }
done:
    WaitForSingleObject(th, INFINITE);
    CloseHandle(th);
    CloseHandle(g_stop);
    return 0;
}
```

要点：`PostMessage` 是线程安全的、可以从任何线程调用，WndProc 只在主线程执行——这就是 Linux 上"`eventfd` + 回调派发到事件循环线程"的 Windows 原生版本。`g_stop` 是 manual-reset 事件，置位后会一直让等待立即返回，所以用 `stopping` 防止重复 `DestroyWindow`。事件和消息同时就绪时返回值是 `WAIT_OBJECT_0`（句柄优先于消息），因此每轮先把消息取空再处理停止：worker 在 `SetEvent` 之前投递的结果都已入队，若先销毁窗口，这些发给已销毁 HWND 的消息会被丢弃。

注意：托盘程序（`Shell_NotifyIcon`）需要接收 Explorer 重启时广播的 `RegisterWindowMessage(L"TaskbarCreated")`，以及 `WM_QUERYENDSESSION`/`WM_SETTINGCHANGE` 这类广播，这时应使用**隐藏的顶层窗口**而不是 message-only 窗口。

### WM_TIMER

`SetTimer` 的计时器不是内核定时器对象：到期时只是在队列上置一个位，由 `GetMessage` 在没有其他消息时合成 `WM_TIMER`。所以它低优先级、会合并（多次到期只给一条）、最小间隔被钳到 `USER_TIMER_MINIMUM`（10 ms）、精度受系统时钟分辨率影响。`SetCoalescableTimer`（Win8+）允许系统为省电合并唤醒。要精确定时或无窗口线程，用 waitable timer / 线程池定时器（见 [同步与 IPC](05-sync-ipc.md)）。

## "未响应"：挂起窗口检测与 ghost 窗口

UI 线程只要不回到消息循环，窗口就不重绘、不响应输入。系统的判定：如果窗口所属线程约 **5 秒**没有调用 `GetMessage`/`PeekMessage` 等取消息（且不是在启动阶段、也不是正在等待输入空闲），就认为它挂起（`IsHungAppWindow` 返回 TRUE）。此时：

- 系统（win32k 配合 DWM，具体由哪个组件实现以官方文档为准）会用一个 **ghost 窗口**替换它：同位置、显示最后一帧画面（变白/变灰），标题加 "(未响应)"，可以被移动、最小化、关闭；关闭会触发 WER 的"等待/结束程序"流程。进程可用 `DisableProcessWindowsGhosting` 关闭此行为。
- `SendMessageTimeout(SMTO_ABORTIFHUNG)` 对这样的窗口立即失败；Explorer、任务栏广播都靠它避免被拖死。
- 排查：任务管理器 "分析等待链"（Wait Chain Traversal）、Process Explorer 看 UI 线程栈、WinDbg `~0k`；ETW/WPA 有 UI Delay 分析（`Microsoft-Windows-Win32k` provider）。

规则只有一条：**UI 线程永不阻塞**——网络、磁盘、跨进程调用都丢到后台线程，结果 `PostMessage` 回来。这同样适用于 STA 线程（[COM](16-com-rpc-wmi.md)）：一个不泵消息的 STA 会让所有跨套间调用挂住。

## 输入模型、焦点与前台锁

- **RIT（raw input thread）**：win32k 中的线程（宿主 csrss），从键盘/鼠标类驱动读取输入，判断目标：键盘按**焦点窗口**，鼠标按**捕获窗口**或光标下的窗口；然后把消息放入目标窗口所属线程的输入队列。系统热键（Ctrl+Alt+Del 即 SAS）在这里截获，只通知 winlogon。
- **每线程输入状态**：焦点窗口、活动窗口、捕获、键盘状态（`GetKeyState`）都是**每线程**（更准确地说，每个"输入队列"）的。`GetKeyState` 返回的是"当前处理到的那条消息时刻"的状态，`GetAsyncKeyState` 才是实时的。`AttachThreadInput` 可以让两个线程共享输入状态——这是很多"抢焦点"黑魔法和莫名卡顿的来源，避免使用。
- **前台窗口**是全系统唯一的，它所在线程得到更高的调度量子增强（见 [进程与线程](04-process-thread.md)）。为了防止后台程序抢焦点，`SetForegroundWindow` 只有在满足条件时才生效，例如：调用进程本身就是前台进程、由前台进程启动、收到了最近一次输入事件、前台进程调用了 `AllowSetForegroundWindow` 授权、或处于调试中等（完整规则见官方文档）；否则只会让任务栏按钮闪烁。前台锁超时 `ForegroundLockTimeout` 可配置，`LockSetForegroundWindow` 可显式锁定。
- **Raw Input API**（`RegisterRawInputDevices` + `WM_INPUT`）给游戏、HID 设备读取未加工输入；低级钩子见下文。

### UIPI：完整性级别对消息的过滤

Vista 起 **UIPI**（User Interface Privilege Isolation）按发送方进程的完整性级别（IL，见 [安全](11-security.md)）过滤：低 IL 进程不能向高 IL 进程的窗口 `SendMessage`/`PostMessage` 大多数消息（只放行少数无害消息）、不能对其 `SetWindowsHookEx`、不能用 `SendInput` 驱动它（被静默过滤，返回值和 `GetLastError` 都不提示）。

- 接收方可以用 `ChangeWindowMessageFilterEx(hwnd, msg, MSGFLT_ALLOW, NULL)` 为特定消息开口子（例如管理员进程接收普通进程的 `WM_COPYDATA`、拖放相关消息）。
- 辅助技术（读屏、远程控制）需要 manifest 中 `uiAccess="true"`，且程序须签名并安装在 `Program Files`/`System32` 等受保护位置，才能绕过 UIPI。
- 这是 shatter attack（低权限进程向高权限窗口发 `WM_TIMER` 带回调地址等）的系统性修复；配合 Session 0 隔离，服务的窗口与用户桌面完全隔开。

### 钩子：`SetWindowsHookEx` 与 DLL 注入

`SetWindowsHookEx(idHook, proc, hMod, dwThreadId)`：

- `dwThreadId = 0` 表示**全局钩子**（同桌面的所有线程）。对 `WH_GETMESSAGE`、`WH_CBT`、`WH_KEYBOARD` 等，系统会把 `hMod` 指定的 DLL **加载进每个相关 GUI 进程**，在目标线程上下文调用钩子过程。这就是 Windows 上最古老的合法 DLL 注入手段，也是为什么很多安全软件/输入法 DLL 会出现在你的进程模块列表里。只能注入同位数进程；另一位数的进程，钩子会被转回安装线程执行（安装线程必须泵消息）。
- `WH_KEYBOARD_LL` / `WH_MOUSE_LL`（低级钩子）**不注入**：系统把事件发回安装钩子的线程，在 RIT 把输入交付之前同步调用。所以安装线程必须泵消息且处理极快；超时（注册表 `LowLevelHooksTimeout`，Win7 起超时后钩子可能被静默移除）会拖慢全系统输入。
- `SetWinEventHook`（Accessibility 事件）有 in-context（注入）和 out-of-context 两种模式。
- Linux 对照：X11 下任何客户端都能 `XGrabKey`/XRecord 监听全局键盘，Wayland 则直接禁止；Windows 处于两者之间——允许，但受桌面边界和 UIPI 约束。

## 绘制：GDI、Direct2D/DirectX 与 DWM 合成

- **GDI**（`gdi32` → win32k）：立即模式 2D API，`BeginPaint`/`EndPaint` 处理 `WM_PAINT`，DC、画笔、位图。WDDM 之后大部分 GDI 操作在 CPU 上渲染。仍然是控件、旧程序、打印的基础。
- **Direct2D / DirectWrite**：建立在 Direct3D 之上的硬件加速 2D 和文本；**Direct3D/DXGI** 通过 `dxgkrnl.sys` 和 WDDM 驱动（用户态 UMD + 内核 KMD）访问 GPU，基本不经过 win32k 的绘图代码。
- **DWM（`dwm.exe`，Desktop Window Manager）**：Vista 引入的合成器，每会话一个。Win7 及以前可以关闭（"经典主题"）；**Win8 起合成始终开启**。每个顶层窗口渲染到自己的离屏 redirection surface（或 DXGI swap chain），DWM 用 Direct3D 把它们合成到屏幕，并绘制窗口阴影、标题栏效果、缩略图、动画。

```mermaid
flowchart LR
    A1["App 1: GDI<br/>WM_PAINT"] --> S1["redirection surface"]
    A2["App 2: Direct3D / D2D"] --> S2["DXGI swap chain<br/>flip model"]
    A3["App 3: WPF / WinUI"] --> S3["DirectX 表面"]
    S1 --> DWM["dwm.exe<br/>Direct3D 合成"]
    S2 --> DWM
    S3 --> DWM
    DWM --> DXG["dxgkrnl.sys<br/>调度 GPU, present"]
    DXG --> Scan["显示器<br/>VSync"]
    S2 -.->|"全屏或满足条件时<br/>independent flip 绕过合成"| DXG
```

与 Linux 的关键差异：**DWM 只做合成，不做窗口管理**。窗口的 Z 序、焦点、激活、命中测试、移动/缩放逻辑都还在 win32k（内核）里；而 Wayland compositor（Mutter、KWin、Sway）同时是显示服务器、窗口管理器和合成器，X11 则是 X server + 独立 WM + 可选 compositor 三件套。DWM 崩溃时会被自动重启，屏幕闪一下，应用不受影响。

### DPI 感知（简）

DPI 感知级别：unaware（DWM 位图拉伸，发糊）→ system aware → per-monitor → **per-monitor v2**（Win10 1703+，非客户区、对话框也随显示器缩放）。通过 manifest 的 `<dpiAwareness>` 或 `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)` 声明，也可按线程设置（`SetThreadDpiAwarenessContext`）。窗口跨显示器时收到 `WM_DPICHANGED`。系统工具（托盘程序、诊断 UI）如果截图坐标对不上，八成是 DPI 虚拟化。

## 上层框架一览

所有桌面框架最终都落在 HWND + 消息循环上：**Win32** 直接用 user32/gdi32；**WinForms** 是对 HWND 和 GDI+ 的 .NET 薄封装，每个控件都是一个 HWND；**WPF** 每个顶层窗口只有一个 HWND，内部是自己的保留模式可视树，用 DirectX（`milcore`）渲染，`Dispatcher` 封装消息循环；**UWP** 用 `CoreWindow` + `CoreDispatcher`，底层仍是 HWND，窗口框架由 `ApplicationFrameHost.exe` 提供；**WinUI 3**（Windows App SDK）面向普通桌面进程，`DispatcherQueue` 包装消息循环，UI 由 DirectComposition/Visual Layer 合成。Qt、GTK、Chromium/Electron、Flutter 也都在 Win32 消息循环之上实现自己的事件循环（通常就是 `MsgWaitForMultipleObjectsEx` 或类似机制 + 自定义唤醒）。

## 服务、Session 0 与"无界面"程序

- 服务运行在 **Session 0**，非交互窗口站（如 `Service-0x0-3e7$`，即 LocalSystem 的 LUID），没有显示器、没有用户输入。服务仍然**可以**创建窗口和消息循环——隐藏窗口、message-only 窗口、STA 线程都正常工作——只是没人看得见。"交互式服务"（`SERVICE_INTERACTIVE_PROCESS`）在 Vista 后基本失效，Interactive Services Detection 服务也已在 Win10 中被移除（具体版本以官方文档为准）。
- 服务想给用户显示东西：在用户会话中启动一个代理进程（`WTSQueryUserToken` + `CreateProcessAsUser`，目标 `lpDesktop = L"winsta0\\default"`），两边用命名管道/RPC 通信；简单提示可用 `WTSSendMessage`。
- 服务接收通知的正确方式不需要窗口：`RegisterServiceCtrlHandlerEx` 的 handler 会收到 `SERVICE_CONTROL_DEVICEEVENT`、`SERVICE_CONTROL_POWEREVENT`、`SERVICE_CONTROL_SESSIONCHANGE`（配合 `RegisterDeviceNotification` 传服务状态句柄、`RegisterPowerSettingNotification`）。普通后台进程则可以用 `CM_Register_Notification`（Win8+）这种回调式 API 代替窗口。
- 见 [服务、日志与诊断](13-services-diagnostics.md#服务与-scm-vs-systemd) 的服务一节、[控制台与终端](14-console-terminal.md)（控制台程序的窗口其实属于 conhost / Windows Terminal，不属于你的进程）。

## 对照表：X11 / Wayland / 事件循环 → Windows

| Linux 概念 | Windows 对应 | 备注 |
|---|---|---|
| X server / Wayland compositor | win32k.sys（窗口管理、输入）+ dwm.exe（合成） | 一半在内核 |
| X11 协议 / `wl_display` socket | `user32`/`gdi32` → syscall | 没有网络透明性；远程靠 RDP |
| Xlib/XCB, libwayland-client | user32.dll, gdi32.dll | |
| XID / `wl_surface` | `HWND` | 会话级 USER 句柄，非 fd |
| 每连接事件队列 | 每线程消息队列 | 线程亲和是 Windows 的核心约束 |
| `XNextEvent` / `wl_display_dispatch` | `GetMessage` + `DispatchMessage` | |
| epoll + eventfd 事件循环 | `MsgWaitForMultipleObjectsEx` + `PostMessage` | 最多 63 个句柄 + 消息队列 |
| GLib `g_idle_add` / Qt `QueuedConnection` | `PostMessage` 到目标线程的窗口 | |
| `XSendEvent` / 同步 roundtrip | `PostMessage` / `SendMessage` | `SendMessage` 跨线程可重入阻塞 |
| `timerfd` | `SetTimer`（`WM_TIMER`，低精度）或 waitable timer | |
| 窗口管理器（Mutter、KWin、i3） | win32k 内置 + explorer.exe 的任务栏/shell | WM 不可替换（只能换 shell） |
| X11 compositor / Wayland 合成 | DWM | Win8 起不可关闭 |
| `XGrabKey`、XRecord；Wayland 禁止 | `RegisterHotKey`、`SetWindowsHookEx`、低级钩子 | 受桌面和 UIPI 限制 |
| evdev / libinput | HID 类驱动 → RIT；Raw Input API | |
| DRM/KMS + Mesa | dxgkrnl.sys + WDDM KMD/UMD | |
| `DISPLAY` / `WAYLAND_DISPLAY` 指向的会话 | Session + Window Station + Desktop | |
| logind seat | Session（console 或 RDP） | |
| `_NET_ACTIVE_WINDOW` / 焦点窃取防护 | 前台窗口 + 前台锁规则 | |
| Xvfb（无头 GUI） | 服务的非交互窗口站 / 隐藏窗口 | 窗口照样能创建 |

## 观察工具

- **Spy++**（Visual Studio 自带）：窗口树、类名、所属进程/线程、实时消息日志。
- **Process Explorer**：线程栈（看 UI 线程卡在哪）、"Window Title" 列；任务管理器的 USER/GDI 对象列。
- **WinDbg**：用户态 `~*k` 找 UI 线程；内核调试可配合 win32k 符号查看窗口结构（如 `tagWND`，公开符号中的可用性随版本变化）。
- **Accessibility Insights / Inspect.exe**：UI Automation 树。
- **WPR/WPA**：Window In Focus、UI Delays、DWM 帧分析；PerfView 也能看。
- PowerShell：`Get-Process | ? MainWindowHandle -ne 0` 列出有主窗口的进程。

## 延伸阅读

- Windows Internals 7th Part 1, Ch.2 System architecture（Windows 子系统组成、csrss、win32k 拆分、raw input thread）；Ch.1 中鼠标移动时 csrss 内核态时间的实验
- Windows Internals 7th Part 1, Ch.4 Threads（GUI 线程、前台进程的量子提升）；Ch.7 Security（完整性级别与 UIPI、AppContainer）
- Windows Internals 7th Part 2, Ch.8 System mechanisms（系统服务分派、shadow 服务表）
- Microsoft Learn："About Messages and Message Queues"、"Window Features"（message-only windows）、`MsgWaitForMultipleObjectsEx`、`SetForegroundWindow`、`SetWindowsHookEx`、"High DPI Desktop Application Development on Windows"
- 本书相关章节：[架构](01-architecture.md)、[同步与 IPC](05-sync-ipc.md)、[安全](11-security.md)、[COM/RPC/WMI](16-com-rpc-wmi.md)
