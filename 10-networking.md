# 10 网络

Windows 的网络栈是分层的驱动栈：Winsock（用户态）→ AFD → TCPIP.sys → NDIS → 网卡驱动。BSD socket 的 API 表面基本都在，但高性能编程的范式是 **overlapped + IOCP**，没有 epoll。WI7 对网络着墨不多，本章主要依据官方文档和实践经验；不确定的地方会标注出来。

## 架构：从 `send()` 到网卡

```mermaid
flowchart TB
    subgraph UM["用户态"]
        App["应用"] --> WS2["ws2_32.dll<br/>Winsock 2 API, provider 分派"]
        WS2 --> MSW["mswsock.dll<br/>base provider: AcceptEx/ConnectEx/RIO"]
    end
    subgraph KM["内核态"]
        AFD["afd.sys<br/>socket 端点, 缓冲, select/poll"]
        TCPIP["tcpip.sys + netio.sys<br/>Vista 起的新一代 TCP/IP 双栈<br/>WFP, NSI"]
        TDX["tdx.sys<br/>旧 TDI 客户端转换"]
        NDIS["ndis.sys<br/>protocol / LWF filter / miniport"]
        NIC["网卡 miniport<br/>如 e1000, mlx5, netvsc"]
        AFD --> TCPIP
        TDX --> TCPIP
        TCPIP --> NDIS --> NIC
    end
    MSW -->|"NtDeviceIoControlFile on \Device\Afd handle"| AFD
```

| Linux | Windows |
|---|---|
| glibc 的 socket 包装函数 | ws2_32.dll + mswsock.dll |
| 系统调用 `socket/sendmsg`（socket 层，`struct socket`） | 对 `\Device\Afd` 的 `NtCreateFile`、`NtDeviceIoControlFile`。**没有专门的网络系统调用** |
| `inet` 协议族（`net/ipv4`） | tcpip.sys |
| netfilter 钩子 | **WFP**（netio.sys / tcpip.sys 里的分类点） |
| `net_device` + qdisc/tc | NDIS + LWF（轻量过滤驱动） |
| 网卡驱动 | NDIS miniport |
| 内核态 socket（`sock_create_kern`） | **WSK**（Winsock Kernel）：http.sys、SMB 等内核组件和第三方驱动用它收发数据 |
| kTLS / khttpd | **http.sys**：内核态 HTTP 服务器（HTTP Server API，IIS 和 .NET HttpSys 都基于它），支持端口共享（`netsh http show urlacl`） |

- **LSP**（Layered Service Provider，在 ws2_32 层插入的 DLL）曾经被广泛滥用，Windows 8 / Server 2012 起已经弃用，现在应该改用 WFP。只有存在 LSP 时，`SOCKET` 才可能不是真正的内核句柄。
- QUIC：msquic（用户态和内核态都有），http.sys 用它支持 HTTP/3，SMB over QUIC 也用它。

## Winsock 与 BSD socket 的差异

```c
#include <winsock2.h>
#include <ws2tcpip.h>
#pragma comment(lib, "ws2_32.lib")

WSADATA wsa;
if (WSAStartup(MAKEWORD(2, 2), &wsa) != 0) return 1;   // must be first; pair with WSACleanup
SOCKET s = socket(AF_INET6, SOCK_STREAM, IPPROTO_TCP);
if (s == INVALID_SOCKET) printf("err %d\n", WSAGetLastError());
...
closesocket(s);                                         // NOT close()
```

| 方面 | POSIX | Winsock |
|---|---|---|
| 初始化 | 无 | `WSAStartup` / `WSACleanup` |
| 句柄类型 | `int` fd，和文件共用同一张 fd 表 | `SOCKET`（`UINT_PTR`）。对于微软 base provider，它**就是一个内核文件句柄**（IFS handle），但不是 CRT 的 fd：不能传给 `_read`/`close`，也不能被 `dup2` 到 stdin |
| 无效值和错误 | `-1`、`errno` | `INVALID_SOCKET`、`SOCKET_ERROR`，`WSAGetLastError()`（线程局部），错误码是 `WSAEWOULDBLOCK`、`WSAECONNRESET` 等 |
| 关闭 | `close` | `closesocket`。调用 `CloseHandle` 会绕过 ws2_32 和 provider（尤其是 LSP）的清理逻辑，官方不支持 |
| 读写 | `read/write` 可用于 socket | 用 `recv/send/WSARecv/WSASend`。`ReadFile/WriteFile` 在 IFS 句柄上可以用，但不推荐 |
| 非阻塞 | `fcntl(O_NONBLOCK)` | `u_long one = 1; ioctlsocket(s, FIONBIO, &one);`。注意：`WSAEventSelect`/`WSAAsyncSelect` 会自动把 socket 设为非阻塞 |
| 进行中的连接 | `EINPROGRESS` | `WSAEWOULDBLOCK` |
| `select` | 位图，上限 `FD_SETSIZE`=1024 | `fd_set` 是 **SOCKET 数组**，默认 `FD_SETSIZE`=64（可以在 include 之前 `#define` 改大），O(n)，**只能用于 socket**；第一个参数 `nfds` 被忽略 |
| `poll` | `poll` | `WSAPoll`（Vista 起）。早期版本有一个缺陷：连接失败时不报告 `POLLERR`/`POLLHUP`，据说 Windows 10 2004 前后才修复（版本号未核实）。可移植代码最好避开 |
| fork 继承 | 自动 | 没有 fork。跨进程传递用 `WSADuplicateSocket` 加 `WSAPROTOCOL_INFO` |
| 异步通知 | 信号驱动 I/O（`O_ASYNC`），很少用 | `WSAAsyncSelect`（投递窗口消息，GUI 时代的方案）、`WSAEventSelect`（关联事件对象，受 `WaitForMultipleObjects` 的 64 个对象上限限制） |
| `SO_REUSEADDR` | 允许 TIME_WAIT 状态下重新 bind | **语义不同**：允许**抢占**一个正在监听的端口（有安全风险；Server 2003 起，跨用户账户的抢占受到限制）。要独占端口用 `SO_EXCLUSIVEADDRUSE`。TIME_WAIT 连接通常不阻止新的监听 socket bind（以官方文档 *Using SO_REUSEADDR and SO_EXCLUSIVEADDRUSE* 为准） |
| `SIGPIPE` | 默认会触发 | 不存在，直接返回 `WSAECONNRESET`/`WSAESHUTDOWN` |
| `sendfile`/`splice` | `sendfile` | `TransmitFile`、`TransmitPackets` |

## 异步模型：overlapped I/O + IOCP

Linux 的思路是**就绪通知**（epoll 告诉你"现在可读了"，你自己去 `read`）。Windows 的思路是**完成通知**：先把缓冲区交给内核（`WSARecv`），数据到了内核直接拷进去，然后往 IOCP 里投递一个"完成包"。这和 io_uring 的模型一致，但 IOCP 早在 NT 3.5（1994）就有了，比 io_uring（2019）早 20 多年。IOCP 的基本原理见 [I/O 模型](07-io.md)。

要点：
- 一个 socket 只需要关联一次：`CreateIoCompletionPort((HANDLE)s, iocp, key, 0)`。
- 每个未完成的操作需要一个**生命周期覆盖整个操作**的 `OVERLAPPED`。通常把它嵌进一个"每次 I/O 一份"的上下文结构体，完成后用 `CONTAINING_RECORD` 取回外层结构。
- 工作线程用 `GetQueuedCompletionStatus(Ex)` 取完成包。IOCP 的并发数参数控制同时运行的工作线程数，阻塞的线程不计入（这是内核调度器层面的配合，epoll 没有这个能力）。
- `SetFileCompletionNotificationModes(h, FILE_SKIP_COMPLETION_PORT_ON_SUCCESS)`：设置后，同步立即成功的操作不再投递完成包，可以省掉一次队列往返。
- 取消：`CancelIoEx(h, &ov)`。被取消的操作仍然会投递一个完成包（错误码 `ERROR_OPERATION_ABORTED`），**收到这个包之前不能释放缓冲区**。
- 内存代价：每个挂起的 `WSARecv` 都要占住一块缓冲区。如果有 10 万个空闲连接，常见技巧是投递 **0 字节的 `WSARecv`**，用它当作"可读通知"，等它完成后再用非阻塞 `recv` 把数据读出来。

### 扩展函数：AcceptEx / ConnectEx / DisconnectEx / TransmitFile

这些函数不在 ws2_32 的导出表里，需要通过 `WSAIoctl(SIO_GET_EXTENSION_FUNCTION_POINTER, &GUID)` 获取函数指针（GUID 分别是 `WSAID_ACCEPTEX`、`WSAID_CONNECTEX`、`WSAID_DISCONNECTEX`、`WSAID_TRANSMITFILE`、`WSAID_GETACCEPTEXSOCKADDRS`）。

- **AcceptEx**：**接受连接用的 socket 要预先创建好**，不是由内核返回新 fd。它还可以在接受连接的同时收下第一块数据。完成后必须执行 `setsockopt(accepted, SOL_SOCKET, SO_UPDATE_ACCEPT_CONTEXT, (char*)&listen, sizeof listen)`，否则 `getpeername`、`shutdown` 等调用会失败。每个地址缓冲区至少要比协议最大地址长度多 16 字节，常用 `sizeof(sockaddr_storage)+16`。
- **ConnectEx**：异步 connect，**socket 必须先 bind**（绑到通配地址、端口 0 即可）。完成后同样需要 `setsockopt(s, SOL_SOCKET, SO_UPDATE_CONNECT_CONTEXT, NULL, 0)`。
- **DisconnectEx(TF_REUSE_SOCKET)**：断开连接后保留 socket，可以再交给 AcceptEx 或 ConnectEx 复用，省掉创建 socket 的开销。
- **TransmitFile**：内核直接把文件（经过 Cache Manager）发到 socket，相当于 `sendfile`，还能附带头部和尾部缓冲区。

### 示例：IOCP + AcceptEx + WSARecv（回显服务器骨架）

```c
#include <winsock2.h>
#include <mswsock.h>
#include <ws2tcpip.h>
#include <stdlib.h>
#pragma comment(lib, "ws2_32.lib")

enum { OP_ACCEPT, OP_RECV, OP_SEND };
#define ADDRLEN (sizeof(struct sockaddr_storage) + 16)

typedef struct {
    OVERLAPPED ov;          // must stay valid until the completion is dequeued
    int op;
    SOCKET s;
    WSABUF wb;
    char buf[4096];
} IoCtx;

static LPFN_ACCEPTEX pAcceptEx;
static HANDLE iocp;
static SOCKET ls;

static void post_accept(void) {
    IoCtx *c = calloc(1, sizeof *c);
    c->op = OP_ACCEPT;
    c->s = WSASocketW(AF_INET6, SOCK_STREAM, IPPROTO_TCP, NULL, 0, WSA_FLAG_OVERLAPPED);
    DWORD n;
    // dwReceiveDataLength = 0: complete as soon as a connection arrives
    if (!pAcceptEx(ls, c->s, c->buf, 0, ADDRLEN, ADDRLEN, &n, &c->ov)
        && WSAGetLastError() != ERROR_IO_PENDING) { /* handle error */ }
}

static void post_recv(IoCtx *c) {
    DWORD flags = 0;
    c->op = OP_RECV;
    c->wb.buf = c->buf; c->wb.len = sizeof c->buf;
    ZeroMemory(&c->ov, sizeof c->ov);
    if (WSARecv(c->s, &c->wb, 1, NULL, &flags, &c->ov, NULL) == SOCKET_ERROR
        && WSAGetLastError() != WSA_IO_PENDING) { closesocket(c->s); free(c); }
}

int main(void) {
    WSADATA w; WSAStartup(MAKEWORD(2, 2), &w);
    iocp = CreateIoCompletionPort(INVALID_HANDLE_VALUE, NULL, 0, 0);

    ls = WSASocketW(AF_INET6, SOCK_STREAM, IPPROTO_TCP, NULL, 0, WSA_FLAG_OVERLAPPED);
    DWORD off = 0;
    setsockopt(ls, IPPROTO_IPV6, IPV6_V6ONLY, (char *)&off, sizeof off); // dual-stack
    struct sockaddr_in6 a = { .sin6_family = AF_INET6, .sin6_port = htons(8080) };
    bind(ls, (struct sockaddr *)&a, sizeof a);
    listen(ls, SOMAXCONN);
    CreateIoCompletionPort((HANDLE)ls, iocp, 0, 0);

    GUID g = WSAID_ACCEPTEX; DWORD n;
    WSAIoctl(ls, SIO_GET_EXTENSION_FUNCTION_POINTER, &g, sizeof g,
             &pAcceptEx, sizeof pAcceptEx, &n, NULL, NULL);

    for (int i = 0; i < 16; i++) post_accept();   // keep a pool of pending accepts

    for (;;) {                                     // usually run by N worker threads
        DWORD bytes; ULONG_PTR key; OVERLAPPED *ov;
        BOOL ok = GetQueuedCompletionStatus(iocp, &bytes, &key, &ov, INFINITE);
        if (!ov) continue;                         // port-level failure
        IoCtx *c = CONTAINING_RECORD(ov, IoCtx, ov);
        if (!ok || (bytes == 0 && c->op != OP_ACCEPT)) { // error or peer closed
            closesocket(c->s); free(c); continue;
        }
        switch (c->op) {
        case OP_ACCEPT:
            setsockopt(c->s, SOL_SOCKET, SO_UPDATE_ACCEPT_CONTEXT, (char *)&ls, sizeof ls);
            CreateIoCompletionPort((HANDLE)c->s, iocp, 0, 0);
            post_accept();                         // replenish
            post_recv(c);
            break;
        case OP_RECV:                              // echo back (partial sends ignored for brevity)
            c->op = OP_SEND;
            c->wb.len = bytes;
            ZeroMemory(&c->ov, sizeof c->ov);
            if (WSASend(c->s, &c->wb, 1, NULL, 0, &c->ov, NULL) == SOCKET_ERROR
                && WSAGetLastError() != WSA_IO_PENDING) { closesocket(c->s); free(c); }
            break;
        case OP_SEND:
            post_recv(c);
            break;
        }
    }
}
```

说明：如果 AcceptEx 失败，失败的 accept 上下文也会走 `!ok` 分支被释放，生产代码还需要在这里补投一个 accept。.NET 的 `Socket`、Boost.Asio、libuv 在 Windows 上都是这种结构。

## Registered I/O（RIO）

Windows 8 / Server 2012 引入，面向高包率场景（例如 UDP 和高频交易）：

- socket 创建时加 `WSA_FLAG_REGISTERED_IO`；函数表通过 `WSAIoctl(SIO_GET_MULTIPLE_EXTENSION_FUNCTION_POINTER, WSAID_MULTIPLE_RIO)` 获取（`RIO_EXTENSION_FUNCTION_TABLE`）。
- `RIORegisterBuffer`：**预先注册并锁定缓冲区**，省掉每次 I/O 的探测、锁页和映射开销（类似 io_uring 的 fixed buffers）。
- `RIOCreateRequestQueue`（每个 socket 一个）、`RIOCreateCompletionQueue`（共享），然后 `RIOSend`/`RIOReceive` 入队，`RIODequeueCompletion` 批量收割。完成队列可以**轮询**（不进内核），也可以用 `RIONotify` 配合事件或 IOCP 等待。
- 对应关系：RIO ≈ "只用于 socket 的 io_uring"，有注册缓冲区和共享内存的完成队列。它不是 kernel bypass，数据仍然经过 tcpip.sys，所以和 AF_XDP/DPDK 不是一类东西。
- **IoRing**（Windows 11，`ioringapi.h`）是通用的 io_uring 式接口，但目前（据我所知）只支持文件读写等少数操作，**还不支持 socket**。

## 为什么没有 epoll，以及 wepoll / libuv 怎么模拟

Windows 选择了完成模型，没有提供公开的"就绪通知 + 大量句柄"接口：`select` 只能处理少量句柄，`WSAEventSelect` 有 64 个对象的上限。但 **AFD 内部有一个未公开的 `IOCTL_AFD_POLL`**：对 `\Device\Afd` 句柄发起一个 overlapped 的 poll 请求，指定要关心的 socket 和事件（`AFD_POLL_RECEIVE`、`AFD_POLL_SEND`、`AFD_POLL_DISCONNECT`、`AFD_POLL_ACCEPT` 等）。当某个 socket 就绪时，这个请求通过 IOCP 完成。

- **wepoll**（被 libzmq 等项目使用）：用 AFD_POLL 加 IOCP 实现完整的 `epoll_create/ctl/wait` 语义，复杂度 O(1)。
- **mio**（Rust/Tokio）、**libuv** 的 `uv_poll_t`、**c-ares** 也走 AFD poll 路径。libuv 的 TCP 主路径则直接使用 overlapped I/O + IOCP。
- 这是未公开的接口，但已经成了事实标准，微软为了兼容大概率会一直保留（这一点是推断）。

| Linux | Windows |
|---|---|
| epoll（就绪通知，边沿或水平触发） | 无官方接口；AFD_POLL + IOCP（wepoll）；`WSAPoll` |
| io_uring（完成通知） | IOCP + overlapped（成熟）、RIO（socket）、IoRing（文件） |
| `accept4` | `AcceptEx`（需要预建 socket） |
| `SO_REUSEPORT` 多进程负载均衡 | 没有等价物。通常一个 IOCP 加多个线程，或者用 http.sys 做端口共享 |
| `sendfile` | `TransmitFile` |
| `MSG_ZEROCOPY` | 没有同名开关。overlapped send 时 AFD 可以不拷贝到自己的缓冲区，而是锁住用户缓冲区直到发送完成（例如 `SO_SNDBUF=0` 时）；下层是否还有拷贝取决于卸载能力（细节以官方文档为准） |

## WFP 与 Windows 防火墙

**WFP（Windows Filtering Platform）** ≈ netfilter + nftables + 一部分 cgroup-bpf：

- **Base Filtering Engine（BFE 服务）** 在用户态管理过滤规则；内核里的 shim 在各个 **layer** 做分类。layer 包括 IP 包层、传输层、流层，以及最重要的 **ALE（Application Layer Enforcement）** 层，例如 `FWPM_LAYER_ALE_AUTH_CONNECT_V4/V6`、`..._AUTH_RECV_ACCEPT_...`、`..._AUTH_LISTEN_...`。
- ALE 层的判断以**连接或进程**为粒度：能拿到应用路径、用户 SID、包标识。所以"按程序放行"在 Windows 上是原生能力，Linux 要靠 cgroup 匹配或 eBPF 才能做到。
- 规则由 filter + sublayer + weight + 仲裁规则（block 是否可以被覆盖、hard permit 等）组成。复杂的逻辑写成 **callout**（内核驱动），可以检查、修改、重定向流量（`ALE_CONNECT_REDIRECT`，相当于透明代理，类似 iptables 的 REDIRECT/TPROXY）。
- 使用 WFP 的有：Windows Defender Firewall（mpssvc 服务）、IPsec、Windows Sandbox 和容器的网络策略、VPN 客户端、各种 EDR。
- 工具：`netsh wfp show filters`（导出成 XML，内容很多）、`netsh wfp show state`、`netsh wfp capture start`。防火墙规则用 `Get-NetFirewallRule`、`New-NetFirewallRule -Program ... -Direction Inbound -Action Allow`，或 `wf.msc`。审核日志：`auditpol /set /subcategory:"Filtering Platform Connection" /success:enable`，之后查看安全日志里的 5156/5157 事件。

| Linux | Windows |
|---|---|
| iptables/nftables 表和链 | WFP layer + sublayer + filter（weight） |
| netfilter 内核模块（xt_*） | WFP callout 驱动 |
| conntrack | ALE 流状态（WFP 本身有状态） |
| `-m owner --uid-owner` | ALE 条件 `FWPM_CONDITION_ALE_APP_ID`、`ALE_USER_ID` |
| firewalld/ufw | Windows Defender Firewall（基于 WFP），区分 Domain/Private/Public 配置文件 |
| NAT（MASQUERADE） | WinNAT（`Get-NetNat`，主要给容器和 Hyper-V 用）；ICS |

## NDIS 过滤、XDP、eBPF for Windows

- **NDIS LWF（Lightweight Filter）**：插在协议驱动和 miniport 之间，能看到和修改所有以太网帧，作用相当于 tc ingress/egress 或者内核模块里的 `rx_handler`。Npcap（Wireshark 的抓包驱动）、Hyper-V vSwitch 扩展、很多 VPN 都是 LWF。`Get-NetAdapterBinding` 可以看到每块网卡上绑定的 filter。
- **XDP for Windows**（微软开源项目 `microsoft/xdp-for-windows`）：在 miniport 之上提供 XDP 风格的早期包处理和 AF_XDP 风格的用户态收发包接口。版本和功能还在演进中（未核实最新状态）。
- **eBPF for Windows**（`microsoft/ebpf-for-windows`）：
  - 复用 Linux 的工具链：clang 生成 BPF 字节码，用 **PREVAIL** 验证器（在用户态的受保护服务里运行，不在内核里），再由 uBPF 解释执行、JIT，或者**编译成原生 PE 驱动**（HVCI 开启时只能用这种方式）。
  - 钩子有限：XDP（经由 xdp-for-windows）、`bind`、`cgroup/sock_addr`（connect/recv_accept 时可以做重定向）、`sockops` 等。**没有** kprobe/tracepoint 这类通用跟踪钩子。map 类型和 helper 都是 Linux 的子集。
  - 现状：已有项目在尝试基于它做容器网络数据面，但完成度远不及 Linux，不能把它当成 bpftrace 的替代品（具体版本状态未核实）。Windows 上的跟踪还是用 ETW，见 [工具与调试](20-tools-debugging.md)。

## 性能相关：RSS、卸载、TCP 参数

- **RSS（Receive Side Scaling）**：Windows 最早推广的多队列 hash 分发，相当于 RSS/RPS。`Get-NetAdapterRss`、`Set-NetAdapterRss -BaseProcessorNumber ...`。还有 **RSC**（≈ GRO/LRO）、**LSO**（≈ TSO）、校验和卸载、Hyper-V 用的 **VMQ/VMMQ**（≈ macvlan offload / SR-IOV 之前的多队列分发）。`Get-NetAdapterAdvancedProperty` 可以看驱动的高级参数（相当于 `ethtool -k/-g/-l`）。
- TCP 全局参数：`netsh int tcp show global`、`Get-NetTCPSetting`（有 Internet、Datacenter 等模板）、`Set-NetTCPSetting`（拥塞控制算法、初始拥塞窗口、autotuning）。默认拥塞控制是 **CUBIC**（Windows 10 1709 起）。Windows 11 提供 BBR2，但是否默认以及稳定性有过反复（未核实）。接收窗口自动调优：`netsh int tcp set global autotuninglevel=normal`。
- 临时端口范围：`netsh int ipv4 show dynamicport tcp`，默认 49152–65535（≈ `ip_local_port_range`）。Hyper-V/WSL/Docker 会通过 `netsh int ipv4 show excludedportrange tcp` 预留一批端口，这常常是"端口被占用但查不到进程"的原因。
- 注册表 `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`（以及 `Tcpip6`、`AFD\Parameters`）：`TcpTimedWaitDelay`、`MaxUserPort`（新系统改用 netsh 的动态端口配置）等。这里**没有** sysctl 那样完整、文档齐全的命名空间，很多参数只能看社区经验。
- **Loopback Fast Path**（`SIO_LOOPBACK_FAST_PATH`，Windows 8）：让环回 TCP 绕过大部分协议处理。后来微软不再推荐使用（具体弃用版本未核实）。现在的环回性能本身已经优化过。

## AF_UNIX、命名管道与 SMB

- **AF_UNIX**：Windows 10 1803 起支持，头文件 `afunix.h`，`sockaddr_un` 和 Linux 一样。限制：**只支持 `SOCK_STREAM`**（不支持 `SOCK_DGRAM`/`SOCK_SEQPACKET`），**不能传递 fd**（`SCM_RIGHTS` 不可用），没有 `SO_PEERCRED`，但可以用 `SIO_AF_UNIX_GETPEERPID` 拿到对端 PID。是否支持抽象命名空间有不同说法（未核实）。socket 文件在 NTFS 上表现为 `IO_REPARSE_TAG_AF_UNIX` 重解析点。WSL 和 Windows 进程之间可以通过它通信（有一定限制）。
- **命名管道**才是 Windows 传统的本地 IPC 主力：`\\.\pipe\name`，带 ACL 和身份模拟（impersonation）。它**可以跨网络**：`\\server\pipe\name` 经由 SMB 传输，RPC 的 `ncacn_np` 走的就是这条路。细节见 [同步与 IPC](05-sync-ipc.md)。
- **SMB**：客户端是 RDBSS + mrxsmb（网络重定向器，挂在 MUP 下面），服务端是 srv2.sys（内核态，相当于 ksmbd）。SMB3 特性包括多通道、SMB Direct（RDMA）、加密、透明故障转移、SMB over QUIC。`Get-SmbConnection`、`Get-SmbSession`、`net use`。oplock 和 lease 见 [文件系统与缓存](08-filesystem-cache.md)。
- 跨网络的 RPC/DCOM（`ncacn_ip_tcp`、端点映射器 135 端口）见 [COM/RPC/WMI](16-com-rpc-wmi.md)。

## Hyper-V 虚拟交换机与 HNS（简述）

- **vmswitch.sys**：Hyper-V 的虚拟交换机（≈ Linux bridge/OVS），模式有 External、Internal、Private。可以挂扩展（基于 NDIS LWF）。VM 的网卡通过 VMBus 由 netvsc 驱动连接。
- **HNS（Host Networking Service）**：给容器和 WSL2 创建网络（NAT、透明、overlay、l2bridge）、端点和负载均衡策略，底层组合使用 vmswitch、WinNAT 和 VFP（Virtual Filtering Platform，Azure 主机上的可编程交换机）。`hnsdiag list all`。
- WSL2 默认走 NAT（虚拟交换机 + WinNAT），Windows 11 22H2 以后可以选择 **mirrored** 网络模式，让 WSL 和宿主共享网卡和地址。详见 [虚拟化与容器](18-virtualization-containers.md)。

## 观察工具对照

| 任务 | Linux | Windows |
|---|---|---|
| 列出连接和监听端口 | `ss -tulpn` | `netstat -abno`（`-b` 显示可执行文件名，需要管理员）；`Get-NetTCPConnection -State Listen \| select LocalPort,OwningProcess`；`Get-NetUDPEndpoint`；TCPView（Sysinternals） |
| 地址和路由 | `ip addr`、`ip route` | `ipconfig /all`、`Get-NetIPAddress`、`Get-NetRoute`、`route print` |
| 邻居表 | `ip neigh` | `Get-NetNeighbor`、`arp -a` |
| DNS | `dig`、`resolvectl` | `Resolve-DnsName`、`nslookup`、`ipconfig /displaydns /flushdns`（DNS 缓存由 Dnscache 服务维护） |
| 连通性 | `nc -zv`、`traceroute`、`mtr` | `Test-NetConnection host -Port 443`、`tracert`、`pathping` |
| 抓包 | `tcpdump` | **pktmon**（Windows 10 1809 起内置，2004 起加入实时显示和 pcapng 转换）：`pktmon start --capture --pkt-size 0`，`pktmon stop`，`pktmon etl2pcap PktMon.etl`；`netsh trace start capture=yes`（生成 .etl，可以用微软的 etl2pcapng 转换）；Wireshark + Npcap |
| 包在栈里被谁丢了 | `dropwatch`、`perf trace`、`nft trace` | pktmon 能显示包在各个组件（NDIS、WFP、vmswitch）之间的路径以及**丢包原因**；`netsh wfp capture` |
| 内核网络跟踪 | ftrace、bpftrace | ETW provider：`Microsoft-Windows-TCPIP`、`Microsoft-Windows-Winsock-AFD`、`Microsoft-Windows-NDIS-PacketCapture`、`Microsoft-Windows-WFP`；`netsh trace start provider=...`、`wpr -start Network`，再用 WPA 分析（Message Analyzer 已在 2019 年下线） |
| 统计 | `nstat`、`/proc/net/snmp` | `netstat -s`、`Get-NetAdapterStatistics`、perfmon 的 `\TCPv4\*`、`\Network Interface\*` |
| 进程网络流量 | `nethogs` | 资源监视器（resmon）的"网络"页 |
| 内核调试 | crash | WinDbg：`!handle` 查看 `\Device\Afd` 句柄；`!ndiskd.netadapter`、`!ndiskd.miniport`（NDIS 调试扩展） |

## 延伸阅读

- Windows Internals 7th Part 1, Ch.6 I/O system（IRP、IOCP 的内核实现；网络相关内容很少）
- Windows Internals 7th Part 2, Ch.11（SMB oplock/lease、网络重定向器），Ch.10（ETW）
- Windows 10 System Programming Part 1, Ch.11 File and Device I/O（overlapped、IOCP）
- Microsoft Docs：*Winsock Programmer's Reference*（*Porting Socket Applications to Winsock*）、*Registered I/O*、*Windows Filtering Platform*、*NDIS Filter Drivers*、*Winsock Kernel*、*Packet Monitor (pktmon)*
- 开源：`piscisaureus/wepoll`、`microsoft/ebpf-for-windows`、`microsoft/xdp-for-windows`、`microsoft/msquic`、libuv 的 `src/win/`
