# 02 Win32 API 约定与编程须知

Linux 程序员第一次看 `BOOL WINAPI ReadFile(_In_ HANDLE hFile, _Out_writes_bytes_to_opt_(...) LPVOID lpBuffer, ...)` 往往一头雾水。其实 Win32/NT/COM 的签名高度规则化：类型别名、匈牙利前缀、函数前后缀、SAL 注解、错误约定各有一套固定写法，掌握后任何签名都能"逐词解码"。前 7 节讲**怎么读**，第 8 节讲动手前的工具链（MSVC/SDK/WDK、MinGW ABI）与 UTF-8/UTF-16 实践。

## 1. 类型别名体系

### 1.1 整数与指针宽度：LLP64 是第一大坑

Windows x64 是 **LLP64**：`int`、`long` 都是 32 位，只有 `long long` 和指针是 64 位。Linux x86-64 是 **LP64**：`long` 与指针同为 64 位。所以 Windows 的 `LONG`/`ULONG`/`DWORD` **永远是 32 位**，凡是"要装下指针"的整数都必须用 `_PTR` 系列。

| Windows 类型 | 定义（x64） | stdint / POSIX 对应 | 备注 |
|---|---|---|---|
| `BYTE` / `UCHAR` | `unsigned char` | `uint8_t` | |
| `WORD` / `USHORT` | `unsigned short` | `uint16_t` | |
| `DWORD` / `ULONG` | `unsigned long` | `uint32_t` | 是 `unsigned long` 不是 `unsigned int`：`printf` 用 `%lu`/`%lx` |
| `LONG` / `INT` | `long` / `int` | `int32_t` | Linux 移植代码里的 `long` 在这里只有 32 位 |
| `ULONGLONG` / `DWORD64` / `LONGLONG` | `unsigned __int64` / `__int64` | `uint64_t` / `int64_t` | `QWORD` 只在少数头文件出现 |
| `INT_PTR` / `LONG_PTR` | 指针宽度有符号 | `intptr_t` | |
| `UINT_PTR` / `ULONG_PTR` / `DWORD_PTR` | 指针宽度无符号 | `uintptr_t` | `DWORD_PTR` 名字里有 DWORD 但是 64 位 |
| `SIZE_T` / `SSIZE_T` | `ULONG_PTR` / `LONG_PTR` | `size_t` / `ssize_t` | |
| `WPARAM` / `LPARAM` / `LRESULT` | `UINT_PTR` / `LONG_PTR` / `LONG_PTR` | — | 窗口消息参数，常被塞指针 |
| `HRESULT` / `NTSTATUS` / `LSTATUS` | `long`（32 位有符号） | `int` 错误码 | 见第 5 节 |

### 1.2 三种"布尔"

| 类型 | 底层 | 出处 | 坑 |
|---|---|---|---|
| `BOOL` | `int`（4 字节） | Win32 | 成功时可能返回**任意非零值**，不要写 `== TRUE` |
| `BOOLEAN` | `UCHAR`（1 字节） | NT API、内核、`RtlXxx` | 结构体里和 `BOOL` 混用会错位 |
| `bool` / `_Bool` | 1 字节 | C/C++ 语言 | 和上面两者都不是一个类型 |

经典反例：`GetMessage` 返回 `BOOL`，但出错时返回 **-1**，`while (GetMessage(&msg, NULL, 0, 0))` 遇错会死循环处理垃圾消息，正确写法是判断 `> 0`。规则：BOOL 只和 0 比较（`if (!f)`），个别"三态 BOOL"按文档处理。

### 1.3 字符与字符串指针：逐字母解码

`LPCWSTR` = **LP**（long pointer，16 位分段内存时代的远指针，今天就是普通指针）+ **C**（const）+ **W**（wide，`WCHAR`=`wchar_t`=16 位 UTF-16）+ **STR**（NUL 结尾字符串）。按这个规则：

| 类型 | 展开 | 说明 |
|---|---|---|
| `CHAR` / `WCHAR` | `char` / `wchar_t` | Windows 的 `wchar_t` 是 16 位（Linux 32 位） |
| `TCHAR` | `UNICODE` 定义时为 `WCHAR`，否则 `CHAR` | Win9x 兼容遗产 |
| `LPSTR` / `PSTR` | `char *` | `LP` 与 `P` 今天完全等价 |
| `LPCSTR` / `PCSTR` | `const char *` | |
| `LPWSTR` / `PWSTR` | `wchar_t *` | |
| `LPCWSTR` / `PCWSTR` | `const wchar_t *` | 最常见的输入字符串参数 |
| `LPTSTR` / `LPCTSTR` | 随 `UNICODE` 在上面两者间切换 | |
| `PWCHAR` / `PWCH` | `wchar_t *` | 指向字符而非字符串：**不暗示 NUL 结尾** |
| `PVOID` / `LPVOID` / `LPCVOID` | `void *` / `const void *` | |

NT API 不用 NUL 结尾字符串，而用**计数字符串**：

```c
typedef struct _UNICODE_STRING {
    USHORT Length;         // bytes, NOT including any terminating NUL
    USHORT MaximumLength;  // bytes, size of Buffer
    PWSTR  Buffer;         // not guaranteed to be NUL-terminated
} UNICODE_STRING, *PUNICODE_STRING;
```

三个要点：长度单位是**字节**（`wcslen(s) * sizeof(WCHAR)`）；`Buffer` 不保证 NUL 结尾，不能直接 `%ls` 打印（用 `%.*ls` 配合 `Length / 2`，或调试器里 `dS`/`dt`）；`USHORT` 意味着上限 65534 字节 ≈ 32767 个字符，这也是 NT 路径最长约 32K 字符的来源。`ANSI_STRING`/`STRING` 结构相同但 `Buffer` 是 `PCHAR`。初始化用 `RtlInitUnicodeString`（只指向，不拷贝）。COM 的 `BSTR` 是另一种带长度前缀的字符串，见 [COM](16-com-rpc-wmi.md)。

### 1.4 句柄家族

`HANDLE` 就是 `void *`，代表**内核对象句柄**（进程句柄表的索引，≈ fd，见 [对象与句柄](03-objects-handles-registry.md)）。在 `STRICT`（现为默认）下，其它句柄用 `DECLARE_HANDLE(HWND)` 定义成互不兼容的指针类型（`struct HWND__ *`），编译器能拦住把 `HWND` 当 `HKEY` 传的错误。

| 类型 | 是什么 | 关闭方式 |
|---|---|---|
| `HANDLE` | 内核对象（文件、进程、事件、section…） | `CloseHandle` |
| `HMODULE` == `HINSTANCE` | 已加载模块的基址（**不是**内核句柄） | `FreeLibrary`（仅 `LoadLibrary` 得到的） |
| `HKEY` | 注册表键 | `RegCloseKey` |
| `HWND` / `HMENU` | USER 对象（窗口、菜单），会话级 | `DestroyWindow` / `DestroyMenu` |
| `HDC` / `HBRUSH` / `HBITMAP` / `HFONT` | GDI 对象，进程级 | `ReleaseDC`/`DeleteDC` / `DeleteObject` |
| `SOCKET` | `UINT_PTR`，失败值 `INVALID_SOCKET` | `closesocket` |
| `SC_HANDLE`、`HINTERNET`、`HCRYPTPROV`… | 各子系统自己的句柄 | 各自的 `CloseXxx` |

`HINSTANCE` 与 `HMODULE` 在 Win32 下是同一个东西（16 位 Windows 时代才有区别），`WinMain` 收到的 `hInstance` 就是 exe 的加载基址。

### 1.5 64 位值、时间与 GUID

- `LARGE_INTEGER`/`ULARGE_INTEGER`：`union { struct { DWORD LowPart; LONG HighPart; }; LONGLONG QuadPart; }`，诞生于编译器还没有可靠 64 位整数的年代。今天直接读写 `QuadPart`。`QueryPerformanceCounter`、`SetFilePointerEx`、`GetFileSizeEx` 都用它。
- `FILETIME`：两个 `DWORD`（`dwLowDateTime`/`dwHighDateTime`），表示自 **1601-01-01 UTC** 起的 **100ns** 单位数。它只有 4 字节对齐，**不要**把 `FILETIME *` 强转成 `ULONGLONG *`，应拷进 `ULARGE_INTEGER` 再取 `QuadPart`。转 Unix 时间：`(t - 116444736000000000ULL) / 10000000`。`SYSTEMTIME` 是拆分的年月日结构，≈ `struct tm`。
- NT 时间约定：`LARGE_INTEGER` 超时值**负数表示相对时间、正数表示绝对时间**（`NtWaitForSingleObject`、`KeDelayExecutionThread`），单位 100ns；Win32 超时则是 `DWORD` 毫秒，`INFINITE` = `0xFFFFFFFF`。
- `GUID`（= `CLSID` = `IID`）：`{ DWORD Data1; WORD Data2; WORD Data3; BYTE Data4[8]; }`，16 字节。`REFIID` 在 C++ 中是 `const IID &`，在 C 中是 `const IID *`，所以 C 代码要写 `&IID_IUnknown`。

## 2. 匈牙利命名法：参数名就是文档

Win32 的参数名和结构体字段名用前缀编码类型/语义。今天新代码一般不再用它（Yosifovich 的书也明确说视为过时），但**读 SDK 签名离不开它**：

| 前缀 | 含义 | 例 |
|---|---|---|
| `h` | handle | `hFile`, `hProcess`, `hwnd` |
| `dw` / `w` / `by` | DWORD / WORD / BYTE | `dwFlags`, `wParam` |
| `b` / `f` | BOOL（`f` = flag） | `bInheritHandle`, `fWinIni` |
| `n` / `i` | 整数计数/索引（单位看名字） | `nNumberOfBytesToRead`, `nIndex` |
| `u` / `ul` / `l` / `ll` | UINT / ULONG / LONG / LONGLONG | `uFlags`, `lDistanceToMove` |
| `cb` | **count of bytes** 字节数 | `cbSize`, `cbData` |
| `cch` | **count of characters** 字符数 | `cchMax`, `cchWideChar` |
| `p` / `lp` / `pp` | 指针 / 远指针 / 指针的指针 | `lpBuffer`, `ppv` |
| `pcb` / `lpcb` / `pcch` | 指向大小的指针（通常 in/out） | `lpcbData`, `pcchName` |
| `sz` / `psz` / `lpsz` | NUL 结尾字符串（string zero） | `lpszClassName`, `pszPath` |
| `pv` | `void *` | `pvReserved` |
| `pfn` / `lpfn` | 函数指针 | `lpfnWndProc` |
| `rg` | 数组（range） | `rgsabound`, `rgdispidNamedArgs` |
| `g_` / `m_` / `s_` | 全局 / 成员 / 静态（代码风格，非 API） | `g_hInst` |

**`cb` vs `cch` 是最大的实际坑**，因为 `WCHAR` 是 2 字节，同一 API 家族里两种单位混用：

| API | 大小参数单位 |
|---|---|
| `GetWindowTextW(hwnd, buf, nMaxCount)` | 字符（含 NUL） |
| `RegSetValueExW(..., lpData, cbData)` | 字节，`REG_SZ` 要含 NUL：`(wcslen(s)+1)*sizeof(WCHAR)` |
| `MultiByteToWideChar(..., cbMultiByte, ..., cchWideChar)` | 输入字节、输出字符 |
| `UNICODE_STRING.Length` | 字节 |
| `wcscpy_s(dst, n, src)`、`StringCchCopyW` / `StringCbCopyW` | 元素数 / 字节数（strsafe 用 `Cch`/`Cb` 区分两套函数） |

传 `sizeof(buf)` 给要求字符数的参数会导致缓冲区溢出一倍；用 `ARRAYSIZE(buf)`（或 CRT 的 `_countof`）得到元素数。

**Systems vs Apps Hungarian**：Charles Simonyi 最初的提法（Apps Hungarian，用在 Office 团队）编码的是**语义种类**，如 `cch`、`ich`（字符下标）、`rw`/`col`；Windows 头文件流行的是只编码 C 类型的"Systems Hungarian"（`dw`、`lp`），后者价值较低、改类型后名字会撒谎（`wParam` 早已不是 WORD）。它在 Win32 里保留至今，是因为 API 一旦发布签名和参数名就冻结，文档、示例、IntelliSense 全都依赖这些名字。注意：**NT 原生 API 不用匈牙利**，参数名是 PascalCase 完整单词（`FileHandle`、`DesiredAccess`、`ObjectAttributes`），类型也偏 `ULONG`/`PVOID`/`BOOLEAN` 而非 `DWORD`/`LPVOID`/`BOOL`。看一眼参数名风格就知道是哪一层的 API。

**结构体 typedef 模式**：`typedef struct _OVERLAPPED {...} OVERLAPPED, *LPOVERLAPPED;`（NT/内核风格 `_FOO`）与 `typedef struct tagPOINT {...} POINT, *PPOINT, *LPPOINT;`（USER/GDI 风格 `tagFOO`）。`_FOO`/`tagFOO` 是 struct tag（WinDbg `dt nt!_EPROCESS` 用的就是 tag 名），`FOO` 是类型，`PFOO`/`LPFOO` 是指针类型，`PCFOO` 是 const 指针。内核结构体的首字母还标明层次：`KPROCESS`/`KTHREAD`（K = 内核核心层 Ke）嵌在 `EPROCESS`/`ETHREAD`（E = 执行体）开头。

## 3. 函数与常量命名

### 3.1 Win32：动词 + 名词，PascalCase

`CreateXxx`（创建或打开，返回句柄）、`OpenXxx`（只打开已存在的命名对象）、`GetXxx`/`SetXxx`、`QueryXxx`（常带 information class 或大小查询）、`EnumXxx`（枚举，常带回调）、`ReleaseXxx`/`CloseXxx`/`DeleteXxx`/`DestroyXxx`/`FreeXxx`（释放，动词因子系统而异）。子系统用前缀区分：`Reg*`（注册表）、`WSA*`（Winsock 扩展）、`Crypt*`/`BCrypt*`/`NCrypt*`（加密）、`Net*`（网络管理）、`SetupDi*`、`Wts*`/`WTS*`、`Wlan*`、`Sh*`/`SH*`（Shell）、`Http*`、`Evt*`（事件日志）、`Etw*`/`Trace*`。

**A/W 后缀**：带字符串的函数都有 `XxxA`（ANSI，当前 ACP 代码页）和 `XxxW`（UTF-16）两个导出，`Xxx` 是宏：`#ifdef UNICODE` 时 `#define CreateFile CreateFileW`，否则映射到 `CreateFileA`。`TEXT("x")` 随 `UNICODE` 展开为 `L"x"` 或 `"x"`；CRT 的 `_T()`/`_TCHAR`/`_tcslen` 随 `_UNICODE`（带下划线）切换，两者应同时定义。只有 `W` 版是"真实"实现，`A` 版转码后调 `W` 版；不接受字符串的函数（`ReadFile`、`CloseHandle`）没有 A/W 之分。实践建议见 [8.3 字符串实践](#83-字符串实践utf-8-还是-utf-16)。一次 `CreateFile` 调用沿下图向下：

```mermaid
flowchart TB
    Src["源码: CreateFile 宏"] -->|"定义了 UNICODE"| W["CreateFileW"]
    Src -->|"未定义 UNICODE"| A["CreateFileA"]
    A -->|"ACP 转 UTF-16"| W
    W --> KB["kernel32 导出 → kernelbase.dll 实现<br/>Win32 路径转 NT 路径, 标志转 NT 选项"]
    KB --> Ntdll["ntdll!NtCreateFile<br/>syscall 存根"]
    Ntdll -->|"syscall"| Kern["ntoskrnl!NtCreateFile<br/>Io* → Ob* 名字解析 → IRP_MJ_CREATE"]
    Kern -->|"返回 NTSTATUS"| KB
    KB -->|"失败: RtlNtStatusToDosError<br/>写入 TEB 的 LastErrorValue"| Ret["返回 INVALID_HANDLE_VALUE<br/>调用者 GetLastError"]
```

**Ex / 数字后缀**：新功能无法改旧签名时，就加一个新函数。`Ex` 不表示统一的语义，只表示"更多参数或不同行为"，必须读文档：

| 原函数 | 后继 | 增加了什么 |
|---|---|---|
| `ReadFile` / `WriteFile` | `ReadFileEx` / `WriteFileEx` | 完成例程（APC）回调 |
| `WaitForSingleObject` | `WaitForSingleObjectEx` | `bAlertable`，可执行 APC |
| `VirtualAlloc` | `VirtualAllocEx` → `VirtualAlloc2`（Win10 1803） | 目标进程 → 扩展参数数组（对齐、NUMA、placeholder） |
| `MapViewOfFile` | `MapViewOfFileEx` → `MapViewOfFile3` | 指定基址 → 跨进程 + 扩展参数 |
| `CreateFile` | `CreateFile2`（Win8） | 扩展参数结构 `CREATEFILE2_EXTENDED_PARAMETERS` |
| `QueueUserAPC` | `QueueUserAPC2`（Win11） | 特殊用户 APC 标志 |
| `CreateProcess` | `CreateProcessAsUser` / `CreateProcessWithTokenW` | 指定令牌；扩展属性则通过 `STARTUPINFOEX` + 属性列表 |

### 3.2 ntdll 与内核：前缀即模块

ntdll 中：`Nt*`/`Zw*`（系统调用存根，用户态两者等价，内核态区别见 [架构](01-architecture.md)）、`Rtl*`（运行时库：字符串、堆、位图、AVL…，内核里也有一份）、`Ldr*`（加载器）、`Tp*`（线程池）、`Csr*`（与 csrss 通信）、`Dbg*`、`Etw*`、`Ki*`（如 `KiUserExceptionDispatcher` 等内核回到用户态的入口）。kernelbase 内部辅助函数常见 `Base*` 前缀（如 `BaseSetLastNTError`）；`win32u.dll` 中是图形子系统的 `NtUser*`/`NtGdi*` 存根（见 [GUI 与 win32k](15-gui-win32k.md)）。

内核导出函数按组件前缀命名（WinDbg 里 `x nt!Mm*` 就能按组件列函数）：

| 前缀 | 组件 | 前缀 | 组件 |
|---|---|---|---|
| `Ke` | 内核核心（调度、同步、IRQL） | `Ex` | 执行体支持（池分配、推锁、工作项） |
| `Io` | I/O 管理器 | `Mm` | 内存管理器 |
| `Ob` | 对象管理器 | `Ps` | 进程/线程 |
| `Se` | 安全引用监视器 | `Cc` | 缓存管理器 |
| `Cm` | 配置管理器（注册表） | `Po` / `PoFx` | 电源管理 |
| `Pp` | PnP 管理器 | `Hal` | 硬件抽象层 |
| `FsRtl` / `Flt` | 文件系统运行时库 / Filter Manager | `Etw` / `Wmi` | 事件跟踪 / WMI |
| `Alpc` | 高级本地过程调用 | `Kd` / `Dbg` | 内核调试 |
| `Rtl` | 运行时库 | `Zw` / `Nt` | 系统服务 |

**内部（非导出）函数**的约定是在组件前缀后加 `i` 或 `p`：`Ki`（Ke 内部）、`Mi`（Mm 内部）、`Psp`、`Iop`、`Obp`、`Exp`、`Cmp` 等。看到 `nt!MiAllocateWsle`、`nt!IopParseDevice` 就知道是内部实现，没有 API 保证，只在调试/符号里出现。驱动 API 的常量和结构也带领域前缀：`IRP_MJ_*`、`IOCTL_*`/`FSCTL_*`、`OBJ_*`（对象属性）、`POOL_FLAG_*`。

### 3.3 COM 与 WinRT

- 接口以 `I` 开头（`IUnknown`、`IStream`、`IFileOpenDialog`），类以 `CLSID_` 常量标识，接口 ID 为 `IID_` 常量。版本演进靠数字后缀：`IShellItem2`、`ID3D12Device5`。
- 函数前缀：`Co*`（COM 运行时：`CoInitializeEx`、`CoCreateInstance`、`CoTaskMemAlloc`）、`Ole*`（OLE：`OleInitialize`）、`Sys*`（`BSTR`：`SysAllocString`/`SysFreeString`）、`Var*`/`Variant*`（VARIANT 运算）、`SafeArray*`。
- 方法签名宏：`STDMETHOD(Foo)(...)` ≈ `virtual HRESULT STDMETHODCALLTYPE Foo(...)`；`STDAPI` ≈ `extern "C" HRESULT STDAPICALLTYPE`。在 C 中调用方法要写 `p->lpVtbl->Release(p)`，定义 `COBJMACROS` 后可用 `IUnknown_Release(p)` 宏。
- WinRT 是命名空间风格（`Windows.Storage.StorageFile`），C++/WinRT 投影为 `winrt::Windows::Storage`，原始 ABI 层是 `ABI::Windows::Storage::IStorageFile`；字符串类型 `HSTRING`。详见 [COM/RPC/WMI](16-com-rpc-wmi.md)。

### 3.4 常量：全大写 + 领域前缀

| 前缀 | 领域 | 前缀 | 领域 |
|---|---|---|---|
| `GENERIC_*` / `FILE_*_DATA` / `PROCESS_*` | 访问权限 | `FILE_SHARE_*` | 共享模式 |
| `FILE_ATTRIBUTE_*` / `FILE_FLAG_*` | `CreateFile` 的属性/标志 | `CREATE_*` / `OPEN_*` / `TRUNCATE_*` | 创建处置（**互斥值**，不能 OR） |
| `MEM_*` / `PAGE_*` | 分配类型 / 页保护 | `WAIT_*` | 等待返回值 |
| `WM_*` / `WS_*` / `WS_EX_*` / `SW_*` / `MB_*` / `VK_*` | 窗口消息/样式/显示/消息框/虚拟键 | `CLSCTX_*` / `COINIT_*` | COM 激活上下文 |
| `ERROR_*` | Win32 错误码 | `STATUS_*` | NTSTATUS |
| `S_*` / `E_*` / `CO_E_*` / `RPC_E_*` | HRESULT | `SE_*_NAME` | 特权名**字符串**（`SE_DEBUG_NAME` = `TEXT("SeDebugPrivilege")`） |

**标志 vs 枚举**：大多数参数是 `#define` 的位掩码，用 `|` 组合（`MEM_COMMIT | MEM_RESERVE`）；但有些 `#define` 是互斥取值（`dwCreationDisposition`、`PAGE_*` 的基本保护只能选一个，再 OR 上 `PAGE_GUARD` 这类修饰位）。"信息类"则是真正的 `enum`：`XxxInformationClass` 配合 `NtQueryInformationXxx`/`GetXxxInformation` 使用（`TOKEN_INFORMATION_CLASS`、`FILE_INFO_BY_HANDLE_CLASS`、`PROCESSINFOCLASS`），一个函数 + 一个枚举 + 一组结构体，≈ Linux 的 `prctl`/`ioctl` 多路复用风格但类型更明确。

## 4. 参数与结构体约定

### 4.1 SAL 注解

SDK 头文件里的 `_In_`、`_Out_` 等是 **SAL（Source-code Annotation Language）**，正常编译时展开为空，`/analyze` 静态分析时才生效。它就是机器可读的参数文档。在线文档页面把它们简化为 `[in]`、`[out, optional]`。

| 注解 | 含义 |
|---|---|
| `_In_` / `_In_opt_` | 只读输入，不可/可以为 NULL |
| `_Out_` / `_Out_opt_` | 函数写入（调用者提供存储） |
| `_Inout_` / `_Inout_opt_` | 读并写，调用前须初始化（如 `lpcbData`） |
| `_In_reads_(n)` / `_In_reads_bytes_(n)` | 输入缓冲区含 n 个元素 / n 字节 |
| `_Out_writes_(n)` / `_Out_writes_bytes_(n)` | 输出缓冲区容量 n 个元素 / n 字节 |
| `_Out_writes_to_(cap, cnt)` / `_Out_writes_bytes_to_opt_(cap, cnt)` | 容量 cap，实际写入 cnt |
| `_Outptr_` / `_Outptr_result_maybenull_` | `T **` 输出：函数分配/返回一个指针给你 |
| `_Success_(expr)` | 何为成功（如 `_Success_(return != FALSE)`）；失败时 `_Out_` 参数内容未定义 |
| `_Ret_maybenull_` / `_Must_inspect_result_` | 返回值可能为 NULL / 必须检查返回值 |
| `_Reserved_` | 保留参数，必须传 0/NULL |

旧头文件和 WDK 里还能见到 SAL 1 的 `__in`、`__out_bcount(n)`、`__deref_out`，含义对应。驱动头文件额外有 `_IRQL_requires_max_(DISPATCH_LEVEL)` 这类 IRQL 注解。

### 4.2 结构体版本化：`cbSize` 放首字段

许多结构体第一个字段是自身大小，**调用前必须设置**，函数据此判断调用者是按哪个 SDK 版本编译的（≈ Linux `clone3`/`openat2` 传结构体 + `size` 的思路）：`STARTUPINFOW si = { sizeof(si) };`（字段名 `cb`）、`PROCESSENTRY32W.dwSize`、`WNDCLASSEXW.cbSize`、`SHELLEXECUTEINFOW.cbSize`。忘记设置的后果因 API 而异：常见是 `ERROR_INVALID_PARAMETER`（`Process32FirstW` 则是 `ERROR_BAD_LENGTH`），有的 API 不校验、只会行为异常。其它扩展机制：`Ex` 结构（`STARTUPINFOEX` 带 `PROC_THREAD_ATTRIBUTE_LIST`）、扩展参数数组（`VirtualAlloc2` 的 `MEM_EXTENDED_PARAMETER`）、`dwFlags` 预留位。

### 4.3 常见参数套路

- `Reserved` / `dwReserved` / `pvReserved`：必须传 0/NULL，否则可能现在或将来失败。
- `dwFlags`：传 0 得到默认行为。
- `lpSecurityAttributes`：NULL = 默认安全描述符（来自令牌的默认 DACL）且**句柄不可继承**；要继承需传 `bInheritHandle = TRUE` 的 `SECURITY_ATTRIBUTES`。
- `lpOverlapped`：NULL = 同步；非 NULL 且句柄用 `FILE_FLAG_OVERLAPPED` 打开 = 异步（见 [I/O](07-io.md)）。
- `lpName`：命名对象名，NULL = 匿名；可带 `Global\`/`Local\` 前缀（见 [对象与句柄](03-objects-handles-registry.md)）。
- NT API 的 `POBJECT_ATTRIBUTES` + `InitializeObjectAttributes`：名字（`UNICODE_STRING`）、根目录句柄、`OBJ_CASE_INSENSITIVE`/`OBJ_KERNEL_HANDLE` 等属性、安全描述符打包进一个结构；`PIO_STATUS_BLOCK` 返回 `Status` + `Information`（通常是传输字节数）。

### 4.4 缓冲区大小：两次调用模式

Windows 没有 "返回新 malloc 的缓冲区" 的统一约定，最常见的是**调用者分配 + 先问大小**：

| API 风格 | 第一次调用 | 太小时的信号 |
|---|---|---|
| `GetTokenInformation`、`GetFileVersionInfoSize`… | 缓冲区 NULL、大小 0 | 返回 FALSE，`ERROR_INSUFFICIENT_BUFFER`，out 参数给出所需字节 |
| `RegQueryValueExW`、`RegEnumValueW` | `lpData = NULL` | 返回 `ERROR_MORE_DATA`（直接作为返回值） |
| `GetCurrentDirectoryW`、`GetEnvironmentVariableW` | 大小 0 | 返回所需字符数（**含** NUL）；成功时返回已写字符数（**不含** NUL） |
| `WideCharToMultiByte` / `MultiByteToWideChar` | 输出大小 0 | 返回所需大小；输入长度传 -1 时结果**含** NUL |
| `GetModuleFileNameW` | 无"询问大小"模式 | 截断并返回 `nSize`，`ERROR_INSUFFICIENT_BUFFER`，只能循环加倍 |
| `NtQuerySystemInformation` | 任意 | `STATUS_INFO_LENGTH_MISMATCH`，`ReturnLength` 给出提示 |
| `NtQueryInformationXxx` | 视信息类 | `STATUS_BUFFER_TOO_SMALL`（无数据）或 `STATUS_BUFFER_OVERFLOW`（警告，部分数据） |
| `EnumProcesses` | 固定数组 | 不报告！若返回字节数 == 缓冲区大小，就加大重试 |

两个注意：大小在两次调用之间可能变化（进程列表、注册表值），应该循环重试而不是只调两次；**NUL 是否计入长度**各 API 不一致，`RegQueryValueExW` 读出的 `REG_SZ` 甚至可能没有 NUL 结尾（推荐用会保证 NUL 结尾的 `RegGetValueW`）。

枚举风格有三种：回调式（`EnumWindows(WNDENUMPROC, LPARAM)`，回调返回 TRUE 继续）、迭代器句柄式（`FindFirstFileW`/`FindNextFileW` 直到 `ERROR_NO_MORE_FILES`，再 `FindClose`；Toolhelp 的 `Process32FirstW`/`Process32NextW`）、索引式（`RegEnumKeyExW(hKey, i, ...)` 直到 `ERROR_NO_MORE_ITEMS`）。

### 4.5 回调与上下文

回调类型用 `CALLBACK`/`WINAPI` 声明（`DWORD WINAPI ThreadProc(LPVOID lpParameter)`，`LRESULT CALLBACK WndProc(HWND, UINT, WPARAM, LPARAM)`），上下文通过 `LPVOID`/`PVOID Context`/`LPARAM` 透传——与 `pthread_create` 的 `void *arg`、`qsort_r` 一致。x86 上调用约定不匹配会破坏栈，x64 上无所谓（见第 6 节）。

### 4.6 谁分配，谁释放

API 返回它分配的内存时，**释放函数是 API 契约的一部分**，用错分配器会破坏堆：

| 分配者 | 释放函数 |
|---|---|
| `FormatMessage(FORMAT_MESSAGE_ALLOCATE_BUFFER)`、`ConvertSidToStringSidW`、`ConvertStringSecurityDescriptorToSecurityDescriptorW`、`CommandLineToArgvW`、`CryptProtectData` 输出 | `LocalFree` |
| `StringFromCLSID`、`SHGetKnownFolderPath`、`IShellItem::GetDisplayName`、COM `[out]` 指针 | `CoTaskMemFree` |
| `SysAllocString`、COM 返回的 `BSTR` | `SysFreeString` |
| `HeapAlloc` / `AllocateAndInitializeSid` | `HeapFree` / `FreeSid` |
| `NetUserEnum`、`NetShareEnum`、`DsGetDcNameW` | `NetApiBufferFree` |
| `Lsa*` 输出 / `GetAddrInfoW` | `LsaFreeMemory` / `FreeAddrInfoW` |
| `RtlCreateUnicodeString` / `WindowsCreateString` | `RtlFreeUnicodeString` / `WindowsDeleteString` |
| CRT `malloc`/`_strdup` | 同一 CRT 的 `free`（跨 DLL 的 CRT 不能混用） |

## 5. 错误处理约定

Linux 的规则几乎统一：libc 返回 -1 并设 `errno`，内核返回 `-Exxx`。Windows 有**四套**错误体系，而且"失败值"因函数而异：

| 返回类型 | 失败判断 | 错误码来源 | 典型 API |
|---|---|---|---|
| `BOOL` | `== FALSE`（0） | `GetLastError()` | `ReadFile`、`CloseHandle`、`CreateProcessW` |
| `HANDLE`（NULL 失败） | `== NULL` | `GetLastError()` | `CreateEventW`、`CreateMutexW`、`OpenProcess`、`CreateThread`、`CreateFileMappingW`、`LoadLibraryW` |
| `HANDLE`（-1 失败） | `== INVALID_HANDLE_VALUE` | `GetLastError()` | `CreateFileW`、`FindFirstFileW`、`CreateToolhelp32Snapshot`、`CreateNamedPipeW` |
| `DWORD` 状态值 | 等于特定值 | 返回值或 `GetLastError()` | `WaitForSingleObject`：`WAIT_FAILED` 时查 `GetLastError`；`WAIT_TIMEOUT`/`WAIT_ABANDONED` 不是错误 |
| `LSTATUS`/`LONG`/`DWORD` 错误码 | `!= ERROR_SUCCESS` | **返回值本身**，不要调 `GetLastError` | `Reg*`、`Net*`（`NET_API_STATUS`）、`GetAdaptersAddresses` |
| `int` + `SOCKET_ERROR`/`INVALID_SOCKET` | `== SOCKET_ERROR` | `WSAGetLastError()`（`WSAE*`，10000 起） | Winsock |
| `HRESULT` | `FAILED(hr)`（< 0） | 返回值本身 | COM、Shell、DirectX、WinRT |
| `NTSTATUS` | `!NT_SUCCESS(st)`（< 0） | 返回值本身 | `Nt*`、`Rtl*`、驱动、**`BCrypt*`** |
| `int` + `errno` | 按 CRT 文档 | `errno`/`_doserrno` | 仅 CRT（`_open`、`fopen`） |

**`HANDLE` 的 NULL / -1 不一致**是历史遗留：`CreateFile` 继承了 16 位 `OpenFile` 返回 -1 的传统。另一个陷阱：`GetCurrentProcess()` 返回的伪句柄恰好就是 `(HANDLE)-1`，数值等于 `INVALID_HANDLE_VALUE`。

**`GetLastError` 的规则**：
- 它是线程局部的（存在 TEB 的 `LastErrorValue`，≈ `errno` 的 TLS 实现），只有在函数**报告失败时**才有意义；成功的调用多数不会清零它。
- 失败后**立刻**读取，中间任何 API（包括 `printf`）都可能覆盖它。
- 少数函数在**成功时**也设置它：`CreateEventW`/`CreateMutexW`/`CreateFileMappingW` 打开已存在的命名对象时返回有效句柄且 `GetLastError() == ERROR_ALREADY_EXISTS`；`CreateFileW` 用 `OPEN_ALWAYS`/`CREATE_ALWAYS` 时同理。
- "失败值"本身也可能是合法结果的函数，要靠 `GetLastError()` 区分：`GetWindowLongPtrW` 返回 0 可能是真值，需先 `SetLastError(0)` 再调用；`TlsGetValue` 成功时会自己把 last error 清零；`SetFilePointer` 带 `lpDistanceToMoveHigh` 时返回的 `INVALID_SET_FILE_POINTER`（0xFFFFFFFF）可能是合法的低 32 位，要再看 `GetLastError() != NO_ERROR`（所以推荐 `SetFilePointerEx`）。
- 调试器里 `!gle` 显示当前线程的最后错误（及最后 NTSTATUS），`!error <code>` 解码错误码；命令行 `net helpmsg 5`、`certutil -error 0x80070005` 也可解码。

**HRESULT 布局**：bit 31 = S（1 失败），bit 28 = N（由 NTSTATUS 映射），bit 16–26 = facility，低 16 位 = code。`HRESULT_FROM_WIN32(5)` = `0x80070005`（facility 7 = `FACILITY_WIN32`），所以看到 `0x8007xxxx` 就取低 16 位查 Win32 错误码。`S_OK` = 0，**`S_FALSE` = 1 也是成功**（"成功但答案是否"，如 `CoInitializeEx` 在已初始化的线程上返回 `S_FALSE`，仍需配对 `CoUninitialize`），所以永远用 `SUCCEEDED`/`FAILED` 而不是 `hr == S_OK`。常见值：`E_FAIL` 0x80004005、`E_NOINTERFACE` 0x80004002、`E_NOTIMPL` 0x80004001、`E_INVALIDARG` 0x80070057、`E_OUTOFMEMORY` 0x8007000E、`E_ACCESSDENIED` 0x80070005。

**NTSTATUS 布局**：高 2 位是严重性（00 成功、01 信息、10 警告、11 错误），所以 `0xC...` 是错误、`0x8...` 是警告、`0x4...` 是信息；`NT_SUCCESS(s)` 即 `s >= 0`，警告（如 `STATUS_BUFFER_OVERFLOW` 0x80000005）**不算**成功。常见值：`STATUS_SUCCESS` 0、`STATUS_PENDING` 0x103、`STATUS_ACCESS_DENIED` 0xC0000022、`STATUS_OBJECT_NAME_NOT_FOUND` 0xC0000034、`STATUS_INFO_LENGTH_MISMATCH` 0xC0000004。Win32 层把 NTSTATUS 用 `RtlNtStatusToDosError` 翻成 Win32 错误码再 `SetLastError`——这与 "Linux 内核返回 `-EACCES`、glibc 把它写进 `errno` 返回 -1" 是同构的，只是 Windows 的翻译是**有损**的（多个 STATUS 映射到同一 ERROR）。

```mermaid
flowchart LR
    NT["NTSTATUS<br/>Nt* / Rtl* / 驱动 / BCrypt*"] -->|"RtlNtStatusToDosError<br/>有损"| W32["Win32 错误码 DWORD<br/>GetLastError / Reg* 返回值"]
    W32 -->|"HRESULT_FROM_WIN32<br/>0x8007xxxx"| HR["HRESULT<br/>COM / Shell / WinRT"]
    NT -->|"HRESULT_FROM_NT<br/>置 N 位"| HR
    W32 -->|"CRT 内部映射"| ERRNO["errno<br/>仅 CRT 函数"]
    W32 -->|"FormatMessageW"| Msg["可读消息文本"]
    HR -->|"FormatMessageW<br/>系统消息表中有的才行"| Msg
```

NTSTATUS 的文本可以用 `FormatMessageW(FORMAT_MESSAGE_FROM_HMODULE, GetModuleHandleW(L"ntdll.dll"), ...)` 从 ntdll 的消息表取出。

### 5.1 正确的错误处理惯用法

```c
// cl /W4 demo.c advapi32.lib ole32.lib
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <sddl.h>      // ConvertSidToStringSidW
#include <objbase.h>   // CoInitializeEx, StringFromCLSID
#include <stdio.h>
#include <stdlib.h>

static void PrintError(const wchar_t *what, DWORD err)   // err captured by caller
{
    wchar_t *msg = NULL;
    DWORD n = FormatMessageW(FORMAT_MESSAGE_ALLOCATE_BUFFER | FORMAT_MESSAGE_FROM_SYSTEM |
                             FORMAT_MESSAGE_IGNORE_INSERTS,
                             NULL, err, 0, (LPWSTR)&msg, 0, NULL);  // note the cast
    fwprintf(stderr, L"%ls failed: %lu %ls\n", what, err, n ? msg : L"");
    LocalFree(msg);                                                // allocator: LocalAlloc
}

int wmain(void)
{
    // 1. HANDLE that fails with INVALID_HANDLE_VALUE
    HANDLE h = CreateFileW(L"C:\\Windows\\win.ini", GENERIC_READ, FILE_SHARE_READ, NULL,
                           OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
    if (h == INVALID_HANDLE_VALUE) { PrintError(L"CreateFileW", GetLastError()); return 1; }

    // 2. BOOL + GetLastError, read immediately
    char buf[64];
    DWORD got = 0;
    if (!ReadFile(h, buf, sizeof(buf), &got, NULL)) PrintError(L"ReadFile", GetLastError());
    CloseHandle(h);

    // 3. Two-call sizing
    HANDLE tok;
    if (OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &tok)) {
        DWORD cb = 0;
        if (!GetTokenInformation(tok, TokenUser, NULL, 0, &cb) &&
            GetLastError() == ERROR_INSUFFICIENT_BUFFER) {
            TOKEN_USER *tu = (TOKEN_USER *)malloc(cb);
            wchar_t *sid = NULL;
            if (tu && GetTokenInformation(tok, TokenUser, tu, cb, &cb) &&
                ConvertSidToStringSidW(tu->User.Sid, &sid)) {
                wprintf(L"user SID: %ls\n", sid);
                LocalFree(sid);
            }
            free(tu);
        }
        CloseHandle(tok);
    }

    // 4. HRESULT: S_FALSE is success; COM out-strings freed with CoTaskMemFree
    HRESULT hr = CoInitializeEx(NULL, COINIT_MULTITHREADED);
    if (FAILED(hr)) { fwprintf(stderr, L"CoInitializeEx: 0x%08lX\n", (unsigned long)hr); return 1; }
    GUID g;
    LPOLESTR str = NULL;
    if (SUCCEEDED(CoCreateGuid(&g)) && SUCCEEDED(StringFromCLSID(&g, &str))) {
        wprintf(L"new GUID: %ls\n", str);
        CoTaskMemFree(str);
    }
    CoUninitialize();          // paired even when hr == S_FALSE
    return 0;
}
```

用 NT API 时的头文件惯用法（`winnt.h` 与 `ntstatus.h` 都定义了部分 `STATUS_*`，需要先屏蔽）：

```c
#define WIN32_NO_STATUS
#include <windows.h>
#undef WIN32_NO_STATUS
#include <ntstatus.h>
#include <winternl.h>                 // partial NT declarations; link ntdll.lib
#ifndef NT_SUCCESS
#define NT_SUCCESS(Status) (((NTSTATUS)(Status)) >= 0)
#endif
```

## 6. 宏、调用约定与头文件

| 宏 | 展开 | 说明 |
|---|---|---|
| `WINAPI` / `APIENTRY` / `CALLBACK` / `NTAPI` / `STDMETHODCALLTYPE` | `__stdcall` | x86 上被调者清栈、名字修饰为 `_Func@N`；**x64/ARM64 上被忽略**（只有一种调用约定） |
| `WINAPIV` / `STDAPIVCALLTYPE` | `__cdecl` | 变参函数（`wsprintfW`） |
| `WINBASEAPI` / `NTSYSAPI` / `DECLSPEC_IMPORT` | `__declspec(dllimport)` | 通过 IAT 间接调用导入函数 |
| `WIN32_LEAN_AND_MEAN` | — | 少包含一批头文件（如 `winsock.h`，避免与 `winsock2.h` 冲突） |
| `NOMINMAX` | — | 不定义 `min`/`max` 宏（否则与 `std::min` 冲突） |
| `UNICODE` / `_UNICODE` | — | A/W 与 `TCHAR`、CRT `_t*` 选择 |
| `_WIN32_WINNT` / `WINVER` / `NTDDI_VERSION` | 如 `0x0A00`（Win10） | 目标最低版本，控制头文件暴露哪些声明 |

x64 的 Microsoft 调用约定（RCX/RDX/R8/R9 + 32 字节 shadow space）与 Linux 的 SysV ABI 不同，GCC/Clang 可用 `__attribute__((ms_abi))` 互调。

**版本宏 ≈ 特性测试宏**：`_WIN32_WINNT=0x0A00` 之于 Windows SDK，就像 `_GNU_SOURCE`/`_POSIX_C_SOURCE=200809L` 之于 glibc——决定头文件**声明**什么，但不改变运行时。用了高版本 API 的程序在旧系统上会在加载时因导入失败而无法启动；需要可选功能时用 `GetProcAddress` 运行时探测。常用值：`_WIN32_WINNT_WIN7` 0x0601、`_WIN32_WINNT_WIN8` 0x0602、`_WIN32_WINNT_WINBLUE` 0x0603、`_WIN32_WINNT_WIN10` 0x0A00；Win10 各版本用 `NTDDI_WIN10_RS4` 之类细分（以 `sdkddkver.h` 为准）。

**头文件分层**：
- `windows.h` 是伞形头，拉入 `winnt.h`（类型、`winnt` 常量）、`winbase.h`、`winuser.h`、`wingdi.h`、`winerror.h` 等；较新 SDK 把 kernel32 函数拆到 `fileapi.h`、`processthreadsapi.h`、`synchapi.h`、`memoryapi.h` 等小头文件，文档 "Header" 一栏写的就是它们，但通常仍只需 `#include <windows.h>`。
- `winternl.h`：SDK 中少量公开的 NT 声明（`NtQueryInformationProcess`、部分 `PEB`）；更完整的用户态 NT 声明可用 phnt（见 [8.1 工具链](#81-工具链)）。
- 内核态：`wdm.h`/`ntddk.h`/`ntifs.h`（WDK），与 `windows.h` **不能混用**。
- 导入库：`kernel32.lib`、`user32.lib`、`advapi32.lib`、`ole32.lib`、`ws2_32.lib`、`ntdll.lib`……可用 `#pragma comment(lib, "advapi32.lib")` 在源码中指定，≈ `-ladvapi32`。

## 7. 如何读一页 MSDN 文档：以 ReadFile 为例

SDK 头文件 `fileapi.h` 中的声明大致如下（注解以实际 SDK 为准）：

```c
WINBASEAPI
_Must_inspect_result_
BOOL
WINAPI
ReadFile(
    _In_ HANDLE hFile,
    _Out_writes_bytes_to_opt_(nNumberOfBytesToRead, *lpNumberOfBytesRead) LPVOID lpBuffer,
    _In_ DWORD nNumberOfBytesToRead,
    _Out_opt_ LPDWORD lpNumberOfBytesRead,
    _Inout_opt_ LPOVERLAPPED lpOverlapped
    );
```

逐词解码：
- `WINBASEAPI` → 从 DLL 导入；`WINAPI` → x86 上 `__stdcall`；返回 `BOOL` → 失败为 0，查 `GetLastError`；`_Must_inspect_result_` → 别忽略返回值。
- `hFile`：`h` = 句柄。没有 A/W 变体，因为没有字符串参数。
- `lpBuffer`：容量 `nNumberOfBytesToRead` **字节**，实际写入 `*lpNumberOfBytesRead` 字节（`_bytes_` = 单位字节，`_to_` = 给出实际写入量的表达式）；`_opt_` 只是说 SAL 层面允许 NULL，实际总应传有效缓冲区。`LPVOID` 而非 `LPSTR` 说明这是原始字节而不是字符串。
- `nNumberOfBytesToRead`：`n` + "Bytes" 说明单位是字节，`DWORD` 说明单次上限 4GB-1（≠ `read` 的 `size_t`）。
- `lpNumberOfBytesRead`：可选输出；文档规定**只有 `lpOverlapped` 非 NULL 时才可为 NULL**——这类参数间约束 SAL 表达不了，必须读正文。
- `lpOverlapped`：in/out；NULL 为同步。异步时返回 FALSE + `ERROR_IO_PENDING` 表示"已排队"而**不是失败**（见 [I/O](07-io.md)）。

文档页其余部分：
- **Return value**：明确失败值和是否设置 last error；也会列出特殊情况（如同步读到 EOF 时返回 TRUE 且读出字节数为 0，≈ `read` 返回 0）。
- **Remarks**：真正的语义、线程安全、与其它 API 的交互，往往最重要。
- **Requirements**：*Minimum supported client/server*（≈ man page 的 "VERSIONS"，决定 `_WIN32_WINNT`），*Header*（`fileapi.h (include Windows.h)`），*Library*（要链接的导入库 `Kernel32.lib`），*DLL*（实现所在 DLL）。部分页面还有 *API set* 一行（如 `api-ms-win-core-file-l1-1-0`），表示该函数的契约名，链接到 umbrella 库（`OneCore.lib` 等）时导入表里出现的就是这个名字，加载时由 API Set schema 映射到真实 DLL（见 [布局与部署](19-layout-deployment.md)）。
- **See also**：常是 `Ex`/`2` 版本的入口。

## 8. 工具链与上手须知

前面几节讲怎么**读**签名，这一节讲动手写第一个 Win32 C 程序前要装什么、怎么编、字符串怎么处理。

### 8.1 工具链

- **MSVC**：`cl.exe`（编译器）、`link.exe`、`lib.exe`、`dumpbin`、`nmake`；通过 Visual Studio 或 “Build Tools for Visual Studio” 安装。必须在 **Developer Command Prompt / Developer PowerShell** 中使用（或运行 `vcvars64.bat`），它设置 `INCLUDE`/`LIB`/`PATH`。CMake + Ninja 同样可用，VS Code 的 CMake Tools 会自动找环境。

```
cl /nologo /W4 /O2 /Zi /utf-8 hello.c /link /DEBUG user32.lib
:: /MD = dynamic CRT (ucrtbase.dll + vcruntime140.dll), /MT = static CRT
:: /utf-8 = source & execution charset UTF-8 (otherwise source is read in the system ANSI code page)
```

- **Windows SDK**：头文件（`windows.h` 等，分层见第 6 节）、import libraries（`kernel32.lib`…）、`midl`、`signtool`、`mt.exe`（manifest 工具）、WinDbg/调试工具（可选组件）、Windows Performance Toolkit。
- **WDK**（Windows Driver Kit）：驱动开发头文件（`ntddk.h`、`wdm.h`、`wdf.h`）、KMDF/UMDF，与 VS 集成；也提供 `ntifs.h` 中不少 NT 内部声明。
- **phnt**（System Informer 项目维护的 NT 未公开头文件集）：调用 `Nt*` 原生 API 时比自己声明可靠。
- **vcpkg**：微软的 C/C++ 包管理器（≈ apt 的 `-dev` 包 + pkg-config），manifest 模式（`vcpkg.json`）+ CMake toolchain 文件集成。也可用 Conan。
- **Rust**：`windows` / `windows-sys` crate（由 win32metadata 自动生成全部 Win32/COM/WinRT 绑定）。

### 8.2 MinGW vs MSVC：ABI 不兼容

| | MSVC | MinGW-w64 (GCC) | clang |
|---|---|---|---|
| C ABI（x64 调用约定） | Microsoft x64 | 相同 | `clang-cl` 兼容 MSVC；`x86_64-w64-mingw32` 目标兼容 MinGW |
| C++ ABI（name mangling、vtable、异常） | MSVC | Itanium（GCC 风格），**与 MSVC 不兼容** | 取决于 target |
| CRT | UCRT（`ucrtbase.dll`）+ vcruntime | 历史上 `msvcrt.dll`，新版可选 UCRT | |
| 调试信息 | PDB | DWARF（WinDbg 读不了，用 gdb） | 两者皆可 |
| 适用 | 官方工具链，驱动必须用 | 移植 POSIX 代码（配合 MSYS2） | 跨平台构建 |

规则：**跨编译器只用 C 接口**（或 COM）。C++ 类、STL 对象、跨 CRT 的 `malloc`/`free`、`FILE*` 都不能跨 DLL 边界混用（不同 CRT 有各自的堆）。移植时还要记住 LLP64 下 `long` 只有 32 位（见 1.1）。

### 8.3 字符串实践：UTF-8 还是 UTF-16

类型与 A/W 机制见 1.3 和 3.1；这里只讲怎么选。`A` 版 API 的“ANSI”是当前 **ACP 代码页**（如简体中文系统的 936/GBK），不是 UTF-8。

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
- 路径：`MAX_PATH`=260 的限制可通过 `\\?\` 前缀或 manifest `longPathAware` + 注册表 `LongPathsEnabled=1` 解除；路径大小写不敏感但保留大小写（NTFS 可按目录开启大小写敏感，见 [文件系统](08-filesystem-cache.md)）。

### 8.4 其它入门坑

- 错误处理：几套错误码与互转见第 5 节；最常见的错误是忘了 `CreateFile` 失败返回 `INVALID_HANDLE_VALUE` 而 `OpenProcess` 返回 `NULL`。
- 入口点：控制台程序 `main`/`wmain`（`/SUBSYSTEM:CONSOLE`），GUI 程序 `WinMain`/`wWinMain`（`/SUBSYSTEM:WINDOWS`，不分配控制台）。
- 没有 `fork`；用 `CreateProcess`，命令行是**一个字符串**，由被调程序自己解析（引号转义规则见 `CommandLineToArgvW`）。
- 各类句柄的关闭函数见 1.4；WIL（`wil::unique_handle` 等）提供 RAII。
- Winsock 需 `WSAStartup`；COM 需 `CoInitializeEx`（见 [COM](16-com-rpc-wmi.md)）。

## 9. 解码速查表

| 看到 | 意思 |
|---|---|
| `LP` / `P` 开头的类型 | 指针（`LP` = 历史上的远指针，今天等价） |
| 类型中的 `C` | const（`LPCWSTR`、`PCSTR`、`LPCVOID`） |
| 类型中的 `W` / `T` / 无 | UTF-16 / 随 `UNICODE` / 8 位 ANSI |
| `DWORD`、`LONG`、`ULONG` | **32 位**（即使在 x64） |
| `H` 开头的类型 | 句柄（只有 `HANDLE` 用 `CloseHandle`） |
| 函数名尾 `A` / `W` | ANSI / UTF-16 版本；无后缀的是宏 |
| 函数名尾 `Ex` / `2` / `3` | 扩展版，参数或行为不同 |
| `Nt` / `Zw` | 系统服务（ntdll 或内核） |
| `Ke Ex Io Mm Ob Ps Se Cc Cm Po Pp Hal Alpc Etw` | 内核组件导出函数 |
| 组件前缀 + `i`/`p`（`Ki Mi Psp Iop Obp`） | 内核内部函数 |
| `I` + PascalCase | COM 接口；`CLSID_`/`IID_` 是类/接口 GUID |
| 参数 `cb` / `cch` | 字节数 / 字符数 |
| 参数 `sz` / `psz` / `lpsz` | NUL 结尾字符串 |
| 参数 `pfn` / `rg` / `pv` | 函数指针 / 数组 / `void *` |
| `_In_` `_Out_` `_Inout_` `_opt_` | 方向 / 可否为 NULL |
| `_Outptr_` | API 给你一个指针，查文档看用什么释放 |
| `Reserved` | 传 0 / NULL |
| 结构首字段 `cb`/`cbSize`/`dwSize` | 调用前设为 `sizeof` |
| 返回 `BOOL` | 0 = 失败 → `GetLastError` |
| 返回 `HRESULT` | `FAILED()`；`0x8007xxxx` → 低 16 位是 Win32 错误 |
| 返回 `NTSTATUS` | `NT_SUCCESS()`；`0xC...` 错误、`0x8...` 警告 |
| `ERROR_` / `STATUS_` / `E_`/`S_` / `WSAE` | Win32 / NT / COM / Winsock 错误码 |

## 延伸阅读

- Windows 10 System Programming Part 1, Ch.1 "Foundations" — Windows API 类型与字符串、A/W、SAL、错误处理方式汇总、编码约定、工具链
- Windows Internals 7th Part 1, Ch.2 "System architecture" — 内核组件与函数前缀约定；Ch.1 "Concepts and tools" — 符号与调试器中的命名
- Microsoft Learn："Windows Data Types"、"Windows Coding Conventions"、"Using SAL Annotations to Reduce C/C++ Code Defects"、"Structure of COM Error Codes"、"NTSTATUS Values"、"System Error Codes"、"Using the Windows Headers"、"Use UTF-8 code pages in Windows apps"
- Joel Spolsky, "Making Wrong Code Look Wrong" — Apps vs Systems Hungarian 的来历
- 同系列：[工具与调试](20-tools-debugging.md)、[架构 · Nt vs Zw](01-architecture.md)、[COM/RPC/WMI](16-com-rpc-wmi.md)、[I/O](07-io.md)
