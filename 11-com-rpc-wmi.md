# 11 COM / RPC / WMI

Linux 上的“组件化 + 进程间对象调用 + 系统管理接口”分散在 D-Bus、gRPC、`.so`、`/proc`/`/sys`、udev 里；Windows 把它们统一压在一条栈上：**MS-RPC → COM/DCOM → WMI**（以及 COM 的现代化版本 WinRT）。不懂 COM，你几乎读不懂任何 Windows 管理/Shell/多媒体/DirectX 代码。

```mermaid
flowchart TB
    Client["PowerShell Get-CimInstance / C++ client / VBScript"]
    WMI["WMI: winmgmt + wmiprvse.exe<br/>管理层：CIM 对象模型 + WQL"]
    COM["COM / DCOM: combase.dll, RPCSS, DcomLaunch<br/>对象模型：接口、引用计数、apartment、激活"]
    RPC["MS-RPC: rpcrt4.dll<br/>NDR 编组、端点映射"]
    Trans["传输层：ALPC / named pipe / TCP / HTTP<br/>ALPC 见 04-sync-ipc.md"]
    Client -->|"COM: IWbemServices ..."| WMI
    WMI --> COM
    COM --> RPC
    RPC --> Trans
```

## 1. MS-RPC：Windows 的“gRPC”，但早了 25 年

MS-RPC 是 DCE/RPC 的实现。整个系统里大量服务间通信（LSASS、SCM、Task Scheduler、Print Spooler、EventLog……）都是 RPC。

| 概念 | MS-RPC | gRPC | D-Bus |
|---|---|---|---|
| 接口描述 | IDL（MIDL 编译） | `.proto`（protoc） | introspection XML |
| 接口标识 | UUID + 版本号 | package.Service | bus name + object path + interface |
| 序列化 | NDR（Network Data Representation） | protobuf | D-Bus wire format |
| 生成代码 | client stub / server stub（`_c.c` / `_s.c`） | stub/servicer | 通常运行时反射 |
| 寻址/发现 | Endpoint Mapper（TCP 135）+ 协议序列 | DNS / 固定端口 | 总线守护进程 dbus-daemon / dbus-broker |
| 本机传输 | `ncalrpc`（ALPC） | UDS | UDS |
| 安全 | SSPI（NTLM/Kerberos/Negotiate），可在 ALPC 上做 impersonation | TLS/mTLS | SO_PEERCRED + polkit |

### 协议序列（protocol sequence）

| protseq | 传输 | Linux 类比 |
|---|---|---|
| `ncalrpc` | ALPC 端口（`\RPC Control\xxx`），仅本机，最快 | AF_UNIX |
| `ncacn_np` | SMB 命名管道（`\pipe\xxx`），本机或经 SMB 远程 | 无直接对应（UDS over SMB…） |
| `ncacn_ip_tcp` | TCP，端口通常动态（49152–65535），由 EPM 解析 | TCP + 端口发现服务 |
| `ncacn_http` | RPC over HTTP（Exchange/Outlook Anywhere） | — |

**Endpoint Mapper (EPM)**：RPCSS 服务在 TCP 135 / `\RPC Control\epmapper` 上监听。服务器用 `RpcEpRegister` 把“接口 UUID → 动态端点”登记进去；客户端只知道接口 UUID 时先问 EPM。概念上像 `rpcbind`（SunRPC 的 portmapper），**不是** D-Bus 那种消息转发总线——EPM 只做解析，调用本身直连。

### 最小示例

```idl
// hello.idl
[ uuid(6C3D3C4E-6F0B-4B6A-9E8B-2F7B5D1C0A11), version(1.0) ]
interface Hello {
    int Add([in] int a, [in] int b);
    void Greet([in, string] const wchar_t* name, [out, string] wchar_t** reply);
}
```

`midl hello.idl` 生成 `hello.h`、`hello_c.c`、`hello_s.c`。服务端：

```c
// server.c  (link rpcrt4.lib, compile with hello_s.c)
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>
#include "hello.h"

int Add(int a, int b) { return a + b; }
void Greet(const wchar_t* name, wchar_t** reply) {
    size_t n = wcslen(name) + 8;
    *reply = (wchar_t*)MIDL_user_allocate(n * sizeof(wchar_t)); // freed by stub after marshaling
    swprintf_s(*reply, n, L"Hello, %s", name);
}

int main(void) {
    RpcServerUseProtseqEpW((RPC_WSTR)L"ncalrpc", RPC_C_PROTSEQ_MAX_REQS_DEFAULT,
                           (RPC_WSTR)L"hello_ep", NULL);
    // In real code pass a security callback instead of NULL and
    // RPC_IF_ALLOW_SECURE_ONLY / RPC_IF_ALLOW_LOCAL_ONLY as appropriate.
    RpcServerRegisterIf2(Hello_v1_0_s_ifspec, NULL, NULL,
                         RPC_IF_ALLOW_LOCAL_ONLY, RPC_C_LISTEN_MAX_CALLS_DEFAULT,
                         (unsigned)-1, NULL);
    RpcServerListen(1, RPC_C_LISTEN_MAX_CALLS_DEFAULT, FALSE); // blocks
    return 0;
}
void* __RPC_USER MIDL_user_allocate(size_t n) { return malloc(n); }
void  __RPC_USER MIDL_user_free(void* p)      { free(p); }
```

客户端：`RpcStringBindingComposeW(NULL, L"ncalrpc", NULL, L"hello_ep", NULL, &str)` → `RpcBindingFromStringBindingW` → 直接调用 `Add(...)`（显式 binding handle 需在 IDL/ACF 里声明，或用 `implicit_handle`），调用异常用 `RpcTryExcept`/`RpcExcept` 捕获。

**要点**：
- 服务端是**线程池模型**：rpcrt4 自己开线程分发调用，你的函数必须线程安全。像 gRPC sync server，而非 D-Bus 那种单线程 main loop。
- 默认的 security callback 为空 = 任何能连上的人都能调。很多本地提权漏洞（PrintNightmare、各种 “Potato”）就出在 RPC 接口访问控制上。
- 观察工具：**RpcView**（枚举进程里注册的 RPC 接口、端点、过程地址，可反编 IDL）、`rpcdump.py`（impacket）、NtObjectManager 的 `Get-RpcServer`、ETW `Microsoft-Windows-RPC` provider。

## 2. COM 基础：一个二进制 ABI 标准

COM（Component Object Model）**不是语言特性，而是一个二进制约定**：只要你能产生“指向一个函数指针表（vtable）的指针”，并遵守调用约定（x86 上 `__stdcall`，x64 上就是标准 Microsoft x64 ABI），任何语言都能实现或调用 COM 对象。这就是 C、C++、VB、.NET、Python（comtypes）、Rust（windows-rs）能互操作的原因。

Linux 没有对应物。最接近的是“C++ 纯虚类 + `extern "C"` 工厂函数 + dlopen”这种插件惯用法——COM 就是把这个惯用法标准化，并加上了引用计数、运行时类型查询、跨进程透明代理和全局注册。GObject 在概念上也接近（类型系统 + 引用计数 + 接口），但没有 ABI 级的跨进程透明性。

### IUnknown：一切接口的根

```c
// What the C++ "interface" really is at the ABI level (C view, as in <unknwn.h>)
typedef struct IUnknown IUnknown;
typedef struct IUnknownVtbl {
    HRESULT (STDMETHODCALLTYPE *QueryInterface)(IUnknown* This, REFIID riid, void** ppv);
    ULONG   (STDMETHODCALLTYPE *AddRef)(IUnknown* This);
    ULONG   (STDMETHODCALLTYPE *Release)(IUnknown* This);
} IUnknownVtbl;
struct IUnknown { const IUnknownVtbl* lpVtbl; };

// Calling from C:
//   p->lpVtbl->QueryInterface(p, &IID_IStream, (void**)&stream);
// From C++ the compiler emits the same thing for: p->QueryInterface(IID_IStream, (void**)&stream);
```

- **QueryInterface**：运行时问“你支持接口 X 吗？”，成功则返回该接口指针并 AddRef。规则：对称、传递、自反；对 `IID_IUnknown` 的 QI 必须总是返回同一个指针（对象身份判断靠它）。
- **AddRef/Release**：侵入式引用计数（像 `kref`，或手写的 `std::shared_ptr`）。Release 到 0 时对象自删。C++ 里用 `Microsoft::WRL::ComPtr<T>`、`CComPtr<T>`、`winrt::com_ptr<T>`、`_com_ptr_t` 这些智能指针，永远不要手工配对。
- **接口不可变**：发布后的接口 IID 对应的 vtable 布局永远不能改，要加方法就定义 `IFoo2 : IFoo`（新 IID）。所以你会看到 `IFileDialog`/`IFileDialog2`、`ID3D12Device`…`ID3D12Device10`。这是用版本化接口代替 soname 版本。

### HRESULT

32 位错误码：最高位 = 失败（`FAILED(hr)` 就是 `hr < 0`），中间是 facility，低 16 位是代码。`S_OK=0`，`S_FALSE=1`（成功但“否”，常见于枚举结束），`E_NOINTERFACE`、`E_POINTER`、`E_OUTOFMEMORY`、`E_ACCESSDENIED=0x80070005`。`0x8007xxxx` = `HRESULT_FROM_WIN32(xxxx)`，即包了一层的 Win32 错误码（像 `-errno`）。RPC 失败常见 `0x800706BA`（RPC server unavailable）。查码：`certutil /error 0x80070005`、`err.exe`（Microsoft Error Lookup Tool）、WinDbg `!error`。

### 标识符：CLSID / IID / ProgID / AppID

| 名称 | 是什么 | 例 |
|---|---|---|
| IID | 接口的 GUID | `IID_IUnknown = {00000000-0000-0000-C000-000000000046}` |
| CLSID | 具体实现类（coclass）的 GUID | `CLSID_WbemLocator = {4590F811-1D3A-11D0-891F-00AA004B2E24}` |
| ProgID | 人类可读别名 → CLSID | `Shell.Application`、`Excel.Application` |
| AppID | 一组 COM 类所属“应用”，承载安全/宿主配置 | `HKCR\AppID\{...}` |
| TypeLib (LIBID) | 类型库（`.tlb`）描述接口，用于自动化和通用 marshaler | |

### 激活：CoCreateInstance 背后发生了什么

```
CoCreateInstance(CLSID, NULL, CLSCTX_xxx, IID, &p)
  = CoGetClassObject(CLSID, ctx, IID_IClassFactory, &cf)
    + cf->CreateInstance(NULL, IID, &p)
```

注册表（`HKCR` 是 `HKLM\Software\Classes` 与 `HKCU\Software\Classes` 的合并视图，见 [对象/句柄/注册表](02-objects-handles-registry.md)）：

```
HKCR\CLSID\{clsid}\
    InprocServer32   (Default) = C:\path\foo.dll     ThreadingModel = Apartment|Free|Both|Neutral
    LocalServer32    (Default) = C:\path\foo.exe -Embedding
    AppID            = {appid}
    ProgID           = Foo.Bar.1
HKCR\AppID\{appid}\
    DllSurrogate = ""            → host the DLL in dllhost.exe
    LocalService = ServiceName   → server is a Windows service
    LaunchPermission / AccessPermission (binary SD), RunAs
```

| 类型 | 宿主 | 调用开销 | Linux 类比 |
|---|---|---|---|
| In-proc | `InprocServer32` DLL，`LoadLibrary` 后调 `DllGetClassObject` 拿 class factory | 一次间接调用（同 apartment 时） | `dlopen` + 工厂函数 |
| Out-of-proc（local server） | EXE，启动后 `CoRegisterClassObject` 注册 class factory | ALPC RPC + 编组 | D-Bus activatable service |
| Surrogate | DLL 被装进 `dllhost.exe /Processid:{AppID}` | 同上 | 把 `.so` 放进一个通用宿主进程 |
| DCOM | 远程机器，`CoCreateInstanceEx` + `COSERVERINFO` | 网络 RPC（`ncacn_ip_tcp`） | 无（gRPC 是最近的） |

In-proc DLL 必须导出：`DllGetClassObject`、`DllCanUnloadNow`，通常还有 `DllRegisterServer`/`DllUnregisterServer`（`regsvr32 foo.dll` 调用它们写注册表）。也可以用 **Registration-Free COM**：把 `<comClass>` 写进 application manifest，免注册表——推荐用于自己的私有组件。

**系统服务**：
- **RPCSS**（Remote Procedure Call，svchost）：Endpoint Mapper + COM 的 SCM（Service Control Manager for COM，负责 OXID 解析、对象导出、远程激活、跨进程引用的 ping/垃圾回收）。它不能停，停了系统基本不可用。
- **DcomLaunch**（DCOM Server Process Launcher）：真正以正确身份 `CreateProcess` 出 COM 服务器进程（包括 `dllhost.exe`、`wmiprvse.exe`、各种 broker）。在 Process Explorer 里看 `svchost.exe -k DcomLaunch` 的子进程就是一棵“COM 激活树”。

Out-of-proc 激活的大致流程（简化）：

```mermaid
sequenceDiagram
    participant C as Client
    participant S as RPCSS
    participant L as DcomLaunch
    participant E as Server EXE
    C->>S: CoCreateInstance with CLSCTX_LOCAL_SERVER
    S->>S: 查注册表 CLSID / AppID，检查 LaunchPermission
    S->>L: 需要启动服务器进程
    L->>E: CreateProcess foo.exe -Embedding，按 RunAs 身份
    E->>S: CoRegisterClassObject 登记 class factory
    S-->>C: 返回编组后的 class factory 引用
    C->>E: IClassFactory CreateInstance，经 proxy/stub 走 ALPC RPC
    E-->>C: 新对象的接口指针，客户端拿到 proxy
```

### Apartment：COM 最难的部分

COM 用 **apartment** 描述“对象期望被哪些线程调用”。线程必须先 `CoInitializeEx` 进入一个 apartment：

| Apartment | 进入方式 | 语义 | 要求 |
|---|---|---|---|
| STA（单线程套间） | `COINIT_APARTMENTTHREADED`（`OleInitialize` 也会） | 对象只在创建它的那个线程上执行；别的线程调用会被编组成**窗口消息**投递到该线程 | 该线程**必须泵消息**（`GetMessage/DispatchMessage` 或 `CoWaitForMultipleHandles`），否则跨套间调用死锁（消息循环与重入见 [15](15-gui-win32k.md)） |
| MTA（多线程套间） | `COINIT_MULTITHREADED` | 进程内只有一个 MTA，任何 MTA 线程可直接调用，对象自己负责加锁 | 无消息泵要求 |
| NA（中立套间） | 不能“进入”，对象通过 `ThreadingModel=Neutral` 声明 | 调用在调用者线程执行，但只做轻量切换 | — |
| Main STA | 进程里第一个 STA 线程 | `ThreadingModel` 缺省（legacy）的对象都塞进这里 | — |

- 跨 apartment 的指针**不能直接传**。要么 `CoMarshalInterThreadInterfaceInStream` / `CoGetInterfaceAndReleaseStream`，要么放进 `IGlobalInterfaceTable`，或者 WinRT 时代的 `RoGetAgileReference`。直接把 STA 对象指针丢给别的线程，是 COM 程序崩溃/死锁的头号原因。
- 跨 apartment/跨进程时，调用方拿到的是 **proxy**，被调方有 **stub**；它们由 MIDL 从 IDL 生成（proxy/stub DLL，注册在 `HKCR\Interface\{iid}\ProxyStubClsid32`），或者由 oleaut32 的**类型库编组器**（universal marshaler）根据 `.tlb` 在运行时生成。没有 proxy/stub 的接口跨 apartment 时 QI 会返回 `E_NOINTERFACE`——经典坑。
- 类比：Qt 的 `QObject` 线程亲和性 + `Qt::QueuedConnection`，或 GLib 的 `GMainContext`。STA 就是“对象绑定在一个跑事件循环的线程上，其他线程的调用变成投递事件”。区别是 COM 把这件事做到了 ABI 层，调用者完全看不出是同步直调还是被编组。
- UI 线程（Shell、剪贴板、拖放、`IFileOpenDialog`）都需要 STA；后台工作线程一般用 MTA。
- 观察：WinDbg 的 `!rpcexts.*` 扩展（较老，可用性以文档为准）、Process Explorer 里能看到隐藏窗口 `OleMainThreadWndClass`；`CoGetApartmentType` 查询当前线程。

### 自动化类型：BSTR / VARIANT / SAFEARRAY / IDispatch

为脚本语言（VBScript、JScript、早期 VB）设计的“动态类型”层，至今 WMI、Office、Shell 自动化接口都在用：

- **BSTR**：`wchar_t*`，前面 4 字节存**字节**长度，可含 `\0`，结尾仍有 `\0`。必须用 `SysAllocString`/`SysFreeString`（由 COM 任务分配器管理），C++ 包装 `_bstr_t`、`CComBSTR`。不能拿字面量 `L"..."` 冒充 BSTR 传给会读长度前缀的接口。
- **VARIANT**：带标签的 union（`vt` = `VT_I4`、`VT_BSTR`、`VT_DISPATCH`、`VT_ARRAY|VT_UI1`…）。用完 `VariantClear`。
- **SAFEARRAY**：带维度/边界描述的数组。
- **IDispatch**：`GetIDsOfNames`（名字 → DISPID）+ `Invoke`（按 DISPID 调用、参数是 VARIANT 数组）。即“晚绑定”，PowerShell/VBScript 调 COM 对象就是走这里。实现了 vtable 接口又实现 IDispatch 的叫 **dual interface**。
- 内存约定：跨 COM 边界的 `[out]` 内存用 `CoTaskMemAlloc`/`CoTaskMemFree`。

### COM 安全

- **进程级**：`CoInitializeSecurity` 设定该进程作为客户端/服务器的默认认证级别（`RPC_C_AUTHN_LEVEL_*`）、模拟级别（`RPC_C_IMP_LEVEL_IDENTIFY/IMPERSONATE/DELEGATE`）和访问 SD。只能调用一次、要在任何编组发生之前；不调用的话第一次需要时 COM 会用注册表/默认值自动调用。
- **代理级**：`CoSetProxyBlanket` 对单个 proxy 覆盖设置（WMI 客户端常需要）。
- **激活/启动权限**：`HKCR\AppID\{..}\LaunchPermission`、`AccessPermission`，以及机器级默认（`HKLM\SOFTWARE\Microsoft\Ole`）。图形化工具 `dcomcnfg`（Component Services）。`RunAs` 值决定服务器以谁的身份运行（“Interactive User”、指定账号、或服务的身份）。
- **攻防视角**：COM 劫持（在 `HKCU\Software\Classes\CLSID` 下覆盖 HKLM 的注册实现持久化，因为 HKCR 中 HKCU 优先）、DCOM 横向移动（`MMC20.Application`、`ShellWindows`）、Potato 系列（诱导 SYSTEM 级 COM/RPC 服务器向攻击者认证以获取 token）。对应的硬化是 DCOM 认证级别强化（KB5004442，2022–2023 逐步强制）。

### 示例：C++ 调用一个 Shell 对象

```cpp
// Show the shell "Open" dialog. Needs an STA thread with a message pump (the dialog pumps itself).
#include <windows.h>
#include <shobjidl.h>
#include <wrl/client.h>
#include <cstdio>
using Microsoft::WRL::ComPtr;

int wmain() {
    HRESULT hr = CoInitializeEx(nullptr, COINIT_APARTMENTTHREADED | COINIT_DISABLE_OLE1DDE);
    if (FAILED(hr)) return 1;
    {
        ComPtr<IFileOpenDialog> dlg;
        hr = CoCreateInstance(CLSID_FileOpenDialog, nullptr, CLSCTX_INPROC_SERVER,
                              IID_PPV_ARGS(&dlg));           // IID_PPV_ARGS = __uuidof + void**
        if (SUCCEEDED(hr) && SUCCEEDED(dlg->Show(nullptr))) {
            ComPtr<IShellItem> item;
            if (SUCCEEDED(dlg->GetResult(&item))) {
                PWSTR path = nullptr;
                if (SUCCEEDED(item->GetDisplayName(SIGDN_FILESYSPATH, &path))) {
                    wprintf(L"%s\n", path);
                    CoTaskMemFree(path);                      // [out] string from COM allocator
                }
            }
        }
    }   // ComPtrs released here, BEFORE CoUninitialize
    CoUninitialize();
    return 0;
}
```

WMI 的 C++ 示例见下文第 4 节，它额外演示了 `CoInitializeSecurity`/`CoSetProxyBlanket`/`VARIANT`/`BSTR`。

## 3. WinRT：COM 的现代化

Windows 8 引入的 Windows Runtime 本质上**仍是 COM**（vtable ABI + IUnknown + 引用计数），只是修掉了老 COM 的痛点：

| 方面 | 经典 COM | WinRT |
|---|---|---|
| 基接口 | `IUnknown`（+ 可选 `IDispatch`） | `IInspectable : IUnknown`，增加 `GetIids`、`GetRuntimeClassName`、`GetTrustLevel` |
| 元数据 | IDL/typelib（`.tlb`），常常缺失 | `.winmd`（ECMA-335 / .NET 元数据格式），系统的在 `C:\Windows\System32\WinMetadata` |
| 类标识 | CLSID（GUID） | 字符串类名，如 `Windows.Data.Json.JsonObject` |
| 激活 | `CoCreateInstance` + 注册表 CLSID | `RoActivateInstance` / `RoGetActivationFactory` → **activation factory**（`IActivationFactory`），注册在 `HKLM\SOFTWARE\Microsoft\WindowsRuntime\ActivatableClassId`，或应用包清单 |
| 字符串 | BSTR | `HSTRING`（不可变、可引用计数，`WindowsCreateString`） |
| 初始化 | `CoInitializeEx` | `RoInitialize(RO_INIT_MULTITHREADED / RO_INIT_SINGLETHREADED)`；新增 ASTA（Application STA，禁止重入） |
| 异步 | 自己搞 | `IAsyncOperation<T>`，C++/WinRT 里可 `co_await` |
| 泛型 | 无 | 参数化接口（`IVector<T>`，GUID 由类型签名派生） |
| 线程 | 套间敏感 | 大多数类“agile”（实现 `IAgileObject`，可跨套间直接用） |

语言投影：**C++/WinRT**（纯头文件，`cppwinrt.exe` 从 `.winmd` 生成，现在的推荐方式；替代了 C++/CX 和 WRL）、C#/WinRT、Rust 的 `windows` crate（同样从 metadata 生成，经典 Win32 API 也被描述成 `.winmd`，即 win32metadata 项目）。

```cpp
// C++/WinRT: cl /std:c++20 /EHsc app.cpp  (link WindowsApp.lib)
#include <winrt/Windows.Foundation.h>
#include <winrt/Windows.Data.Json.h>
#include <cstdio>
using namespace winrt;
using namespace Windows::Data::Json;

int main() {
    init_apartment();                                   // RoInitialize(RO_INIT_MULTITHREADED)
    JsonObject o = JsonObject::Parse(L"{\"a\": 42}");   // RoGetActivationFactory under the hood
    printf("%f\n", o.GetNamedNumber(L"a"));
}
```

## 4. WMI：Windows 的“/proc + /sys + udev + D-Bus”合体

WMI（Windows Management Instrumentation）是 DMTF WBEM/CIM 标准的微软实现。它把系统里几乎一切可管理的东西（进程、服务、磁盘、网卡、事件日志、BIOS、Hyper-V 虚拟机、Defender、BitLocker…）表示成**带类型的对象**，统一用查询语言访问、可订阅事件、可调方法。

### 架构

```mermaid
flowchart TB
    App["Management app<br/>PowerShell / C++ / wmic / SCCM ..."]
    CIMOM["CIMOM = winmgmt 服务<br/>svchost, wmisvc.dll"]
    Repo[("CIM repository<br/>%SystemRoot%\System32\wbem\Repository")]
    Prv["wmiprvse.exe provider host<br/>cimwin32.dll, ntevt.dll, stdprov.dll, wmiprov.dll ..."]
    Src["kernel / drivers: WMI IRP IRP_MJ_SYSTEM_CONTROL<br/>registry, event log, perf counters ..."]
    App -->|"COM: IWbemLocator → IWbemServices"| CIMOM
    CIMOM --- Repo
    CIMOM -->|"COM: provider = COM server"| Prv
    Prv --> Src
```

- **CIM / 类模型**：面向对象 schema，带继承：`CIM_ManagedSystemElement → CIM_LogicalElement → CIM_Process → Win32_Process`。类有属性、方法（`Win32_Process.Create`、`Win32_Service.StopService`）、限定符（qualifier）。
- **命名空间**：像文件系统目录，各自有 ACL。常用：`root\cimv2`（默认，Win32_* 类）、`root\wmi`（驱动通过 WMI IRP 暴露的数据）、`root\subscription`（永久事件订阅）、`root\default`（注册表 provider `StdRegProv`）、`root\Microsoft\Windows\Defender`、`root\virtualization\v2`（Hyper-V）、`root\StandardCimv2`（现代网络 cmdlet 用的 `MSFT_*` 类）。
- **Provider**：实现类的 COM 服务器（instance/method/event/property provider 等分类），由 WMI 加载进 **`wmiprvse.exe`**。wmiprvse 由 DcomLaunch 拉起，按 provider 声明的宿主身份（LocalSystem / LocalService / NetworkService）分进程，运行在 job 对象里限制资源，闲置一段时间后退出。所以“wmiprvse.exe CPU 高”时要看它里面装了哪个 provider（Process Explorer → DLL 列表，或 `Microsoft-Windows-WMI-Activity/Operational` 日志里找 ClientProcessId 定位真正的调用者）。
- **MOF**（Managed Object Format）：描述类/实例的文本语言，`mofcomp.exe foo.mof` 编译进 repository。provider 的注册也是 MOF 里的 `__Win32Provider` 实例。`#pragma autorecover` 让 repository 重建时自动重新编译。
- **驱动侧**：内核驱动通过 `IoWMIRegistrationControl` + 处理 `IRP_MJ_SYSTEM_CONTROL`（WMILIB）暴露数据块，出现在 `root\wmi`。注意 ETW 最早也是从这套 “WMI tracing” 接口长出来的（所以 ETW API 里还残留 `WNODE_HEADER` 这类名字）。

### WQL

SQL 子集，只读查询：

```sql
SELECT Name, ProcessId, CommandLine FROM Win32_Process WHERE Name LIKE 'chrome%'
SELECT * FROM Win32_Service WHERE StartMode = 'Auto' AND State <> 'Running'
ASSOCIATORS OF {Win32_LogicalDisk.DeviceID='C:'} WHERE ResultClass = Win32_DiskPartition  -- relationship traversal
-- Events:
SELECT * FROM __InstanceCreationEvent WITHIN 2 WHERE TargetInstance ISA 'Win32_Process'  -- polling every 2s
SELECT * FROM Win32_ProcessStartTrace                                                   -- extrinsic, kernel-driven
```

- **内在事件**（intrinsic）：`__InstanceCreationEvent / Deletion / Modification`，对没有原生事件支持的类，WMI 以 `WITHIN n` 秒轮询对比——有开销。
- **外在事件**（extrinsic）：provider 主动发出，如 `Win32_ProcessStartTrace`（基于内核 ETW）、`Win32_VolumeChangeEvent`、`RegistryKeyChangeEvent`。

### 事件订阅：临时 vs 永久

- **临时订阅**：客户端 `ExecNotificationQuery(Async)` 或 PowerShell `Register-CimIndicationEvent`，进程退出即消失。≈ `udevadm monitor` / 订阅 D-Bus signal。
- **永久订阅**（`root\subscription`）：三个对象组成，由 winmgmt 自己托管，**重启后依然有效，触发时在 WMI 服务（SYSTEM）上下文里执行动作**：
  1. `__EventFilter`：一条 WQL 事件查询（“系统启动后 N 秒”“某进程启动时”）
  2. 消费者：`CommandLineEventConsumer`（跑命令）、`ActiveScriptEventConsumer`（跑 VBScript/JScript）、`LogFileEventConsumer`、`NTEventLogEventConsumer`、`SMTPEventConsumer`
  3. `__FilterToConsumerBinding`：把二者绑起来
- **安全滥用**：这是经典的无文件持久化手段（MITRE ATT&CK T1546.003，APT29 等使用过）：管理员权限下写入三个对象，即可在任意事件时以 SYSTEM 执行代码，磁盘上只有 repository 数据库里的记录。检测：

```powershell
Get-CimInstance -Namespace root/subscription -ClassName __EventFilter
Get-CimInstance -Namespace root/subscription -ClassName CommandLineEventConsumer
Get-CimInstance -Namespace root/subscription -ClassName ActiveScriptEventConsumer
Get-CimInstance -Namespace root/subscription -ClassName __FilterToConsumerBinding
```

  Sysmon 事件 ID 19/20/21（WmiEvent filter/consumer/binding）、`Microsoft-Windows-WMI-Activity/Operational` 日志 5861 也会记录。另外 WMI 也是远程执行的常用通道（`Win32_Process.Create` over DCOM 或 WinRM），即横向移动“wmiexec”。

### C++：用 IWbemServices::ExecQuery 枚举进程

```cpp
// cl /EHsc /W4 wmiproc.cpp   (links wbemuuid.lib, ole32.lib, oleaut32.lib)
#include <windows.h>
#include <wbemidl.h>
#include <comdef.h>        // _bstr_t
#include <wrl/client.h>
#include <cstdio>
#pragma comment(lib, "wbemuuid.lib")
using Microsoft::WRL::ComPtr;

int wmain() {
    HRESULT hr = CoInitializeEx(nullptr, COINIT_MULTITHREADED);
    if (FAILED(hr)) return 1;

    // Process-wide default security; must happen before any marshaling.
    hr = CoInitializeSecurity(nullptr, -1, nullptr, nullptr,
                              RPC_C_AUTHN_LEVEL_DEFAULT, RPC_C_IMP_LEVEL_IMPERSONATE,
                              nullptr, EOAC_NONE, nullptr);
    {
        ComPtr<IWbemLocator> loc;
        hr = CoCreateInstance(CLSID_WbemLocator, nullptr, CLSCTX_INPROC_SERVER, IID_PPV_ARGS(&loc));
        if (FAILED(hr)) goto done;

        ComPtr<IWbemServices> svc;      // a proxy to winmgmt (out-of-proc)
        hr = loc->ConnectServer(_bstr_t(L"ROOT\\CIMV2"), nullptr, nullptr, nullptr,
                                0, nullptr, nullptr, &svc);
        if (FAILED(hr)) goto done;

        // Let WMI impersonate us when calling providers.
        hr = CoSetProxyBlanket(svc.Get(), RPC_C_AUTHN_WINNT, RPC_C_AUTHZ_NONE, nullptr,
                               RPC_C_AUTHN_LEVEL_CALL, RPC_C_IMP_LEVEL_IMPERSONATE,
                               nullptr, EOAC_NONE);
        if (FAILED(hr)) goto done;

        ComPtr<IEnumWbemClassObject> en;
        hr = svc->ExecQuery(_bstr_t(L"WQL"),
                            _bstr_t(L"SELECT ProcessId, Name FROM Win32_Process"),
                            WBEM_FLAG_FORWARD_ONLY | WBEM_FLAG_RETURN_IMMEDIATELY,
                            nullptr, &en);
        if (FAILED(hr)) goto done;

        for (;;) {
            ComPtr<IWbemClassObject> obj;
            ULONG got = 0;
            if (en->Next(WBEM_INFINITE, 1, &obj, &got) != WBEM_S_NO_ERROR || got == 0) break;
            VARIANT pid, name;
            VariantInit(&pid); VariantInit(&name);
            obj->Get(L"ProcessId", 0, &pid, nullptr, nullptr);   // CIM uint32 arrives as VT_I4
            obj->Get(L"Name", 0, &name, nullptr, nullptr);       // VT_BSTR
            if (pid.vt == VT_I4 && name.vt == VT_BSTR)
                wprintf(L"%6lu  %s\n", (unsigned long)pid.lVal, name.bstrVal);
            VariantClear(&pid); VariantClear(&name);
        }
    }
done:
    CoUninitialize();
    return FAILED(hr) ? 1 : 0;
}
```

（`goto` 若跳过带构造函数对象的初始化在 C++ 里是非法的；这里 `ComPtr` 都在 `{}` 内、`goto` 只向块外跳，析构会正常执行，保证在 `CoUninitialize` 之前 Release。实际代码更常用 WIL 的 `THROW_IF_FAILED` 或拆成函数。）

### PowerShell 等价物

```powershell
Get-CimInstance Win32_Process | Select-Object ProcessId, Name, CommandLine
Get-CimInstance -Query "SELECT * FROM Win32_Process WHERE Name='notepad.exe'"
Get-CimInstance Win32_Process -Filter "Name='notepad.exe'" | Invoke-CimMethod -MethodName Terminate
Invoke-CimMethod Win32_Process -MethodName Create -Arguments @{ CommandLine = 'notepad.exe' }
Get-CimClass -Namespace root/cimv2 -ClassName Win32_Proc*          # schema discovery
Get-CimInstance -ComputerName srv01 Win32_OperatingSystem            # remote via WinRM (WS-Man)
$s = New-CimSession -ComputerName srv01 -SessionOption (New-CimSessionOption -Protocol Dcom)
Register-CimIndicationEvent -ClassName Win32_ProcessStartTrace -Action { $Event.SourceEventArgs.NewEvent.ProcessName }
```

- **CIM cmdlets**（`Get-CimInstance` 等，PowerShell 3+）默认远程走 **WinRM/WS-Management**（HTTP 5985/HTTPS 5986），防火墙友好，也是 PowerShell 7 唯一支持的。
- 老的 `Get-WmiObject` 走 DCOM，在 PowerShell 7 中已不存在。
- **`wmic.exe` 已弃用**：Windows 10 21H1 起标为 deprecated，之后在 Windows 11 中改为可选功能（FoD）且新装系统默认不启用，微软已宣布在后续版本（25H2 起）移除（具体时间表以微软公告为准）。脚本请迁移到 CIM cmdlets。
- 浏览工具：WMI Explorer（第三方）、`wbemtest.exe`（系统自带，丑但可用）、`winmgmt /verifyrepository`、`winmgmt /salvagerepository`。

### 与 Linux 的对照

| 需求 | Linux | Windows / WMI |
|---|---|---|
| 进程列表/属性 | `/proc/<pid>/*` 文本文件 | `Win32_Process` 对象（也可直接用 Toolhelp/NtQuerySystemInformation） |
| 硬件/设备属性 | `/sys`，`lspci`，`dmidecode` | `Win32_PnPEntity`、`Win32_BIOS`、`Win32_ComputerSystem`、`MSAcpi_*`（root\wmi） |
| 设备热插拔事件 | udev netlink（`udevadm monitor`） | `Win32_DeviceChangeEvent`、`__InstanceCreationEvent ... Win32_PnPEntity`；原生 API 是 `CM_Register_Notification` |
| 系统服务调用方法 | D-Bus method（`systemctl` → systemd） | WMI method（`Win32_Service.StartService`）或直接 SCM API |
| 远程管理 | ssh + shell | WinRM/CIM、DCOM（也有 OpenSSH） |
| schema | 无（各文件各自格式） | CIM 类强类型、可内省（`Get-CimClass`） |
| 触发式自动化 | systemd path/timer units, udev rules | WMI 永久订阅、Task Scheduler 事件触发 |

断点：`/proc` 是**同步、零开销的内核接口**；WMI 是用户态服务 + COM 编组 + provider 进程，**慢几个数量级**（一次 `Win32_Process` 全量查询可能几十到上百毫秒）。性能敏感的代码请直接用原生 API（`NtQuerySystemInformation`、Toolhelp、PDH、ETW），WMI 适合管理脚本与远程。

## 5. 观察与调试工具速查

| 目标 | 工具 |
|---|---|
| RPC 接口/端点 | RpcView、`Get-RpcServer`（NtObjectManager）、ETW `Microsoft-Windows-RPC` |
| COM 注册/类 | OleView.NET（James Forshaw，强烈推荐：枚举 CLSID/AppID/权限/proxy，能看进程里的 COM 对象）、`oleview.exe`（SDK） |
| COM 激活/宿主进程 | Process Explorer（看 DcomLaunch 子进程、`dllhost.exe` 的命令行 `/Processid:{AppID}`） |
| COM 注册表访问 | Process Monitor 过滤 `Path contains CLSID` |
| DCOM 权限 | `dcomcnfg` |
| WMI 活动 | 事件查看器 `Microsoft-Windows-WMI-Activity/Operational`、ETW `Microsoft-Windows-WMI-Activity` |
| WMI 浏览 | `wbemtest`、`Get-CimClass`、WMI Explorer |
| COM 错误码 | `certutil /error`、WinDbg `!error`、`err.exe` |

## 延伸阅读

- Windows Internals 7th Part 2, Ch.10 “Management, diagnostics, and tracing” — WMI architecture, providers, CIM/MOF, namespaces, class association, WMI implementation (Wmiprvse), WMI security
- Windows Internals 7th Part 2, Ch.8 “System mechanisms” — ALPC（RPC 的本地传输）
- Windows Internals 7th Part 1, Ch.3 — DcomLaunch、job 对象（wmiprvse 受其限制）
- 同系列：[对象/句柄/注册表](02-objects-handles-registry.md)、[同步与 IPC（ALPC）](04-sync-ipc.md)、[安全（token、impersonation）](09-security.md)、[系统机制（服务、ETW）](10-system-mechanisms.md)
- Don Box, *Essential COM*（COM 原理经典）；Microsoft Learn: “COM Fundamentals”、“WMI Reference”、“C++/WinRT”
