# 05 内存管理

Windows 内存管理器（Mm）和 Linux mm 解决同样的问题，但核心记账模型不同：**Windows 没有 overcommit**，"保留/提交" 是 API 层面的一等概念。理解 commit charge 就理解了一大半。

## 地址空间布局（x64）

| 区域 | 范围 | Linux 对应 |
|---|---|---|
| NULL 保护区 | `0` ~ `0xFFFF`（前 64KB 永不可分配） | `vm.mmap_min_addr` |
| 用户空间 | `0x10000` ~ `0x7FFF'FFFE'FFFF`（128 TB，Win 8.1+；之前 8 TB） | 47-bit 用户空间 128 TB |
| `KUSER_SHARED_DATA` | 用户态固定 `0x7FFE0000`，只读 | vDSO / vvar（时间、系统信息） |
| 内核空间 | `0xFFFF8000'00000000` 起（128 TB），区域动态分配 + KASLR | 内核高半区 |

要点：

- 每个进程有 PEB（进程环境块，≈ 用户态可见的进程描述），每个线程有 TEB（x64 上 `gs` 段基址指向它，`gs:[0x30]` 是 TEB 自指针；≈ TLS 块 + `fs`/`gs` base）。
- 32 位程序跑在 [WOW64](17-layout-deployment-wow64.md) 下：带 `/LARGEADDRESSAWARE` 链接标志可用满 4 GB，否则 2 GB。
- **分配粒度 64 KB，页大小 4 KB**。`VirtualAlloc` 保留的起始地址按 64 KB 对齐，`MapViewOfFile` 的文件偏移必须是 64 KB 的倍数——Linux `mmap` 只要求页对齐，移植时常踩坑。用 `GetSystemInfo` 的 `dwAllocationGranularity` / `dwPageSize` 查询。
- 内核与用户态的 KVA Shadow（≈ KPTI）在 Meltdown 后引入，见 [系统机制](10-system-mechanisms.md)。

## 页面三态：free / reserved / committed

Linux 的 `mmap` 一步完成"占地址 + （名义上）给内存"；Windows 拆成两步：

```c
// Reserve 1 GB of address space: no commit charge, no physical pages, no page tables yet.
BYTE *base = VirtualAlloc(NULL, 1ull << 30, MEM_RESERVE, PAGE_NOACCESS);

// Commit the first 64 KB: charged against commit limit; physical pages still
// allocated lazily (demand-zero) on first touch.
VirtualAlloc(base, 64 * 1024, MEM_COMMIT, PAGE_READWRITE);

// Decommit (keep reservation) / release (drop everything; size must be 0).
VirtualFree(base, 64 * 1024, MEM_DECOMMIT);
VirtualFree(base, 0, MEM_RELEASE);
```

```mermaid
stateDiagram-v2
    Free --> Reserved: VirtualAlloc MEM_RESERVE
    Reserved --> Committed: VirtualAlloc MEM_COMMIT
    Free --> Committed: MEM_RESERVE 加 MEM_COMMIT
    Committed --> Reserved: VirtualFree MEM_DECOMMIT
    Reserved --> Free: VirtualFree MEM_RELEASE
    Committed --> Free: VirtualFree MEM_RELEASE
```

- **Reserved**：只占虚拟地址区间（建一个 VAD），访问即 access violation。≈ `mmap(PROT_NONE, MAP_NORESERVE)`。
- **Committed**：已向系统"预订"了后备存储（RAM 或 pagefile），保证将来访问一定能拿到页。物理页仍然按需（demand-zero）在首次访问时分配。
- 典型用法：保留一大段连续地址、按需提交（JIT、可增长数组、线程栈都是这样）。也可以 `VirtualAlloc(..., MEM_RESERVE | MEM_COMMIT, ...)` 一步到位。

相关 API 速查（Linux 对照）：

| Windows | Linux | 备注 |
|---|---|---|
| `VirtualAlloc(Ex/2)` / `VirtualFree` | `mmap(MAP_ANONYMOUS)` / `munmap` | `Ex` 版本可操作**其他进程**（需句柄权限），Linux 无直接对应 |
| `VirtualProtect(Ex)` | `mprotect` | |
| `VirtualQuery(Ex)` | `/proc/self/maps` | 逐区域查询 `MEMORY_BASIC_INFORMATION` |
| `VirtualLock` | `mlock` | 锁在**工作集**里，受工作集最小值限制 |
| `MEM_RESET` / `DiscardVirtualMemory` | `madvise(MADV_FREE/DONTNEED)` | `MEM_RESET` 后内容不保证保留 |
| `OfferVirtualMemory` / `ReclaimVirtualMemory` | `MADV_FREE` 的"可回收缓存"语义 | Win 8.1+ |
| `PrefetchVirtualMemory` | `madvise(MADV_WILLNEED)` | Win 8+ |
| `ReadProcessMemory` / `WriteProcessMemory` | `process_vm_readv/writev` | 调试器、注入常用 |
| `VirtualAlloc2` + `MEM_RESERVE_PLACEHOLDER`, `MapViewOfFile3` | `mmap(MAP_FIXED)` 覆盖已保留区间 | Win10 1803+ "placeholder"，终于可以安全地在保留区里拆分/替换映射（做环形缓冲区的标准手法） |

## Commit charge 与 commit limit：没有 overcommit

这是与 Linux 最大的差异。

- **Commit charge**（系统已提交量）= 所有进程的私有已提交内存 + pagefile-backed section + 可写的 copy-on-write 视图 + 分页池等内核分配。
- **Commit limit** ≈ 物理内存 + 所有 pagefile 大小（减去少量保留）。pagefile 设为"系统管理"时会自动扩展，limit 随之增长。
- `MEM_COMMIT` 时如果 charge 会超过 limit，**分配当场失败**：`VirtualAlloc` 返回 NULL，`GetLastError() == ERROR_COMMITMENT_LIMIT`（1455，"页面文件太小"），`HeapAlloc`/`malloc` 返回 NULL，C++ `new` 抛 `bad_alloc`。
- **没有 OOM killer**。不会有进程被系统挑出来杀掉；失败发生在分配点，由程序自己处理（多数程序处理不了，于是崩溃——但崩的是申请者自己）。系统会弹"内存不足"提示建议用户关程序。
- 结果：Windows 上"已提交"必须真有后备存储，所以**关掉 pagefile 是坏主意**——commit limit 缩到 RAM 大小，大量"提交了但从未碰过"的内存会让分配提前失败，哪怕物理内存还很空。

| | Linux | Windows |
|---|---|---|
| 记账单位 | 默认启发式 overcommit（`vm.overcommit_memory=0`） | 严格 commit 记账，相当于永远 `overcommit_memory=2` |
| 上限 | `CommitLimit = swap + RAM * overcommit_ratio`（仅模式 2 强制） | Commit limit = RAM + pagefile，始终强制 |
| 内存耗尽时 | page fault 时才发现 → OOM killer 杀进程 | 分配（commit）时失败，返回错误 |
| 只保留地址 | `PROT_NONE` + `MAP_NORESERVE` | `MEM_RESERVE`，不计 commit |
| 观察 | `/proc/meminfo` `Committed_AS` / `CommitLimit` | 任务管理器"已提交 X/Y GB"；计数器 `\Memory\Committed Bytes`、`\Memory\Commit Limit` |
| 容器/组限制 | cgroup `memory.max`（限 RSS + page cache） | Job object `JOB_OBJECT_LIMIT_PROCESS_MEMORY` / `JOB_MEMORY`（限的是 **commit**，不是常驻） |

注意 commit ≠ 物理占用：commit 是"承诺"，物理内存不足时系统仍然会换页、抖动，只是不会杀进程。低内存通知可用 `CreateMemoryResourceNotification`（≈ PSI / `memory.pressure` 的粗粒度版本）。

## 页保护与 guard page

| Windows | Linux `PROT_*` |
|---|---|
| `PAGE_NOACCESS` | `PROT_NONE` |
| `PAGE_READONLY` / `PAGE_READWRITE` | `PROT_READ` / `PROT_READ\|PROT_WRITE` |
| `PAGE_EXECUTE_READ` / `PAGE_EXECUTE_READWRITE` | `PROT_READ\|PROT_EXEC` / RWX |
| `PAGE_WRITECOPY` / `PAGE_EXECUTE_WRITECOPY` | 无独立标志（`MAP_PRIVATE` 隐含 COW） |
| 修饰符 `PAGE_GUARD` | 无 |
| 修饰符 `PAGE_NOCACHE` / `PAGE_WRITECOMBINE` | 驱动/`/dev/mem` 层面的缓存属性 |

**Guard page**：带 `PAGE_GUARD` 的页第一次被访问时抛 `STATUS_GUARD_PAGE_VIOLATION`（一次性异常），同时 guard 属性被清除。这是 Windows 线程栈增长的机制（见下文"栈"）。用户代码也可自用它实现"按需增长"的缓冲区，在 SEH/VEH 里接住异常再提交下一页。

## VAD 树 vs vm_area_struct

- 每个进程的 EPROCESS 里有一棵 **VAD（Virtual Address Descriptor）树**（自平衡 AVL 树），每个节点描述一段保留区间：类型（私有 / mapped / image）、保护、是否已提交、指向的 section 等。≈ Linux 的 `mm_struct` 中 `vm_area_struct`（maple tree / 旧的 rb-tree）。
- 区别：Windows 的保留/提交语义让 VAD 只记"保留"，提交状态和保护可能细化到每页，存在 PTE 里；`VirtualQuery` 遍历结果比 `/proc/pid/maps` 碎得多。
- 页表本身也是按需建的：只保留不提交不会消耗页表。
- 观察：WinDbg `!vad`、`!address`；Sysinternals **VMMap**（≈ `pmap -X` + `/proc/pid/smaps` 的图形版）。

## 工作集 vs RSS

- **工作集（working set）** = 进程当前常驻物理内存的页集合，≈ RSS。但 Windows 是**每进程一个工作集**，并按进程独立裁剪（trim），而不是像 Linux 那样主要靠全局 active/inactive LRU。
- 每个工作集有最小/最大值（默认软限制），`SetProcessWorkingSetSizeEx` 可设硬限制；Job object 也能限制。
- **工作集管理器**（balance set manager 线程中运行）在可用内存低时裁剪各进程工作集，选择策略基于页面老化（访问位）。被裁掉的页**并不立即丢弃**：干净页进 standby 列表，脏页进 modified 列表——之后再访问就是 **soft fault**（无磁盘 I/O，直接挂回工作集）。≈ Linux 从 page cache / swap cache 命中的 minor fault。
- 系统也有自己的工作集：系统缓存（文件缓存视图）、分页池、可分页驱动代码。
- `EmptyWorkingSet`（psapi）能把进程工作集清空到 standby——很多"内存优化工具"就做这个，效果是假的（只是把页挪到 standby）。

任务管理器/Process Explorer 列含义（常被误读）：

| 列 | 含义 | Linux 近似 |
|---|---|---|
| 工作集（Working Set） | 常驻物理页，含共享页（DLL、映射文件） | RSS |
| 专用工作集（Private WS，任务管理器默认"内存"列） | 工作集中私有部分 | RSS - RssFile - RssShmem ≈ RssAnon |
| 提交大小 / Private Bytes | 进程私有 commit charge（无论在 RAM 还是 pagefile） | 进程的 `Committed_AS` 贡献，近似 VmData |
| 虚拟大小（Virtual Size） | 保留 + 提交的总地址空间 | VmSize |

排查泄漏看 **Private Bytes**（commit），不是工作集。API：`GetProcessMemoryInfo` → `PROCESS_MEMORY_COUNTERS_EX`（`WorkingSetSize`、`PrivateUsage`），`QueryWorkingSetEx` 逐页查询（≈ `/proc/pid/pagemap`）。

## 物理页列表（PFN 数据库）

每个物理页在 **PFN 数据库**中有一个条目（≈ `struct page` 数组）。不在任何工作集里的页挂在以下列表之一：

| 列表 | 内容 | Linux 近似 |
|---|---|---|
| Zeroed | 已清零、可直接给 demand-zero 用 | 空闲页（Linux 不预清零，分配时清） |
| Free | 空闲但未清零；**zero page thread**（优先级 0）在后台把它清零转入 zeroed | buddy allocator 空闲页 |
| Standby | 干净的缓存页：被裁剪的进程页 + 文件缓存页，按 8 个优先级分子列表 | inactive page cache / clean 匿名页的 swap cache |
| Modified | 脏页，等待写回 pagefile 或映射文件 | dirty page cache + 待 swap 的匿名页 |
| Modified no-write | 暂不允许写回的脏页（文件系统日志等使用） | — |
| Bad | 检测到 ECC 等错误的坏页 | `HWPoison` |

关键差异：**Windows 没有统一的 "page cache" 结构**。文件数据的缓存 = 系统缓存工作集中的页（cache manager 映射的视图）+ standby 列表中的页。"可用内存"（Available）= zeroed + free + standby，≈ Linux 的 `MemAvailable`。所以 standby 很大、"可用"很高、"空闲"接近 0 是正常的。

页在各列表之间的主要流转（简化）：

```mermaid
stateDiagram-v2
    Zeroed --> Active: demand-zero 缺页
    Free --> Zeroed: zero page thread 清零
    Free --> Active: 将被整页覆盖的分配，如读盘
    Active --> Standby: 裁剪干净页
    Active --> Modified: 裁剪脏页
    Modified --> Standby: modified / mapped page writer 写回
    Standby --> Active: soft fault 挂回工作集
    Modified --> Active: soft fault 挂回工作集
    Standby --> Free: 所属进程释放该页
    Active --> Free: 进程释放私有页
```

（Active = 在某个工作集里、PTE 有效；standby 页被挪作他用时也是直接转为新主人的 Active。Modified no-write、Bad 等列表从略。）

- **Modified page writer** 线程把 modified 列表的页写到 pagefile（匿名页）；**mapped page writer** 写回映射文件的脏页。写完转入 standby。≈ Linux 的 writeback（flusher 线程）+ kswapd 换出。
- 页的内存优先级 0–7（默认 5）决定其在 standby 中的去留：低优先级先被复用。`SetProcessInformation(ProcessMemoryPriority)` / `SetThreadInformation(ThreadMemoryPriority)` 设置（`MEMORY_PRIORITY_VERY_LOW`…`MEMORY_PRIORITY_NORMAL`）；后台模式 `PROCESS_MODE_BACKGROUND_BEGIN` 会同时降低 CPU、I/O 和内存优先级。Linux 无直接对应（最接近的是 cgroup `memory.low` 之类的保护）。
- 观察：Sysinternals **RAMMap**（按列表、按用途、按文件看物理内存，≈ `/proc/meminfo` + `/proc/kpageflags` 的图形版），WinDbg `!memusage`、`!pfn`、`!vm`。

## 内存压缩

Windows 10 起，被裁剪的私有页在写入 pagefile 之前先**压缩**到内存中的 store：

- Store 放在名为 **Memory Compression** 的 minimal process 的用户地址空间里（该进程没有 PE 映像、不跑用户代码），其工作集大小 = 压缩数据量。任务管理器默认隐藏它，Process Explorer 能看到。
- 流程：页被裁剪 → modified 列表 → store manager 压缩进 store → 原物理页释放。再访问时解压（仍算 soft-ish fault，比读盘快得多）。store 本身的页也可能被换到 pagefile。
- ≈ Linux 的 **zswap**（压缩后作 swap 前端），也类似 zram，但完全由系统管理。
- 查看/开关：PowerShell `Get-MMAgent`、`Enable-MMAgent -MemoryCompression` / `Disable-MMAgent -MemoryCompression`。
- 同属 MMAgent 的还有 **page combining**（Win 8+，周期性合并内容相同的私有页并 COW 共享）≈ Linux 的 **KSM**。

## Pagefile

- `C:\pagefile.sys`（可多个，最多 16 个），存放被换出的私有页和 pagefile-backed section 的页。`swapfile.sys` 用于 UWP 应用的整体换出。
- 只有**私有页**（和 pagefile-backed section）进 pagefile；映射文件、映像的干净页直接丢弃，下次从原文件读回——与 Linux 匿名页走 swap、文件页走 page cache 回收一致。
- 设置：系统属性 → 高级 → 性能 → 虚拟内存；或 `Win32_PageFileSetting`（WMI）。计数器 `\Paging File(*)\% Usage`。
- 崩溃转储依赖 pagefile（或专用 dump file）存放 kernel dump，见 [工具与调试](13-tools-debugging.md)。

## Section 对象：CreateFileMapping / MapViewOfFile vs mmap

Windows 的"共享内存"和"内存映射文件"统一为 **section 对象**（Win32 叫 file mapping object），是有名字、有 ACL 的内核对象（见 [对象与句柄](02-objects-handles-registry.md)）。

```c
// File-backed mapping (≈ mmap(fd, MAP_SHARED))
HANDLE hFile = CreateFileW(L"data.bin", GENERIC_READ | GENERIC_WRITE, 0, NULL,
                           OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, NULL);
HANDLE hMap  = CreateFileMappingW(hFile, NULL, PAGE_READWRITE, 0, 0, NULL); // size = file size
void  *view  = MapViewOfFile(hMap, FILE_MAP_READ | FILE_MAP_WRITE, 0, 0, 0); // offset must be 64KB-aligned
// ... use view ...
FlushViewOfFile(view, 0);   // ≈ msync(MS_ASYNC); follow with FlushFileBuffers(hFile) for durability
UnmapViewOfFile(view);
CloseHandle(hMap);
CloseHandle(hFile);

// Pagefile-backed named shared memory (≈ shm_open + ftruncate + mmap, or memfd)
HANDLE hShm = CreateFileMappingW(INVALID_HANDLE_VALUE, NULL, PAGE_READWRITE,
                                 0, 1 << 20, L"Local\\MySharedRegion");
void *p = MapViewOfFile(hShm, FILE_MAP_ALL_ACCESS, 0, 0, 0);
// Another process: OpenFileMappingW(FILE_MAP_ALL_ACCESS, FALSE, L"Local\\MySharedRegion")
```

| 方面 | Linux | Windows |
|---|---|---|
| 两步 vs 一步 | `mmap(fd)` 一步 | 先建 section（`CreateFileMapping`），再映射视图（`MapViewOfFile`） |
| 匿名共享内存 | `MAP_ANONYMOUS\|MAP_SHARED`（仅 fork 继承）、`shm_open`、`memfd_create` | `CreateFileMapping(INVALID_HANDLE_VALUE, ...)`：pagefile-backed section，可命名、可继承句柄、可 `DuplicateHandle` |
| 命名空间 | `/dev/shm` 文件 | 对象管理器 `\Sessions\N\BaseNamedObjects`（`Local\`）或 `Global\` |
| 私有 COW 映射 | `MAP_PRIVATE` | `FILE_MAP_COPY`（commit 按整个视图预先计费） |
| 偏移对齐 | 页大小 | 64 KB 分配粒度 |
| 映射期间截断文件 | 允许，越界访问得 `SIGBUS` | `SetEndOfFile` 失败（`ERROR_USER_MAPPED_FILE`） |
| 映射扩展文件 | 需先 `ftruncate` | `CreateFileMapping` 指定更大的 size 会**自动扩展文件** |
| 访问错误 | `SIGBUS`/`SIGSEGV` | `EXCEPTION_IN_PAGE_ERROR`（读盘失败）/ access violation，用 SEH 捕获 |
| 预留后再提交 | — | `SEC_RESERVE` + `VirtualAlloc(MEM_COMMIT)` 逐步提交 |

Section 的共享通过 **prototype PTE** 实现：多个进程的 PTE 指向 section 的原型 PTE，原型 PTE 再指向物理页/pagefile/文件位置。≈ Linux 的 `address_space` + 反向映射，但方向相反（Linux 走 rmap 找所有 PTE，Windows 用一层间接）。

## Image section、copy-on-write

- 加载 EXE/DLL 时，loader 以 `SEC_IMAGE` 创建 **image section**：按 PE 节对齐映射，代码节只读共享，数据节 `PAGE_WRITECOPY`（写时复制）。同一 DLL 在所有进程间共享物理页。
- **ASLR 是每次启动（per-boot）随机**：一个 DLL 本次开机在所有进程里通常位于同一地址，以便重定位后的页仍能共享。Linux 是每进程随机（PIC 代码无需重定位页）。
- Windows 没有 `fork`，所以 COW 的主要用途是映像数据节和 `FILE_MAP_COPY`，而不是进程复制。
- 映像文件被映射期间不能被删除或写入（可以重命名）——这就是 Windows "文件正在使用" 问题的一大来源（更新程序要重启）。Linux 上 unlink 正在运行的二进制没问题。

## 大页与 AWE

- **Large pages**：x64 上 2 MB（部分系统支持 1 GB）。`VirtualAlloc(..., MEM_RESERVE | MEM_COMMIT | MEM_LARGE_PAGES, PAGE_READWRITE)`，大小须为 `GetLargePageMinimum()` 的倍数。
  - 需要 **`SeLockMemoryPrivilege`**（"锁定内存页"用户权限）并在令牌中启用；大页**不可换出**，且需要连续物理内存，开机久了可能分配失败。
  - Linux 对照：hugetlbfs / `MAP_HUGETLB`（需预留）；Windows **没有 THP**（透明大页）等价物，大页必须显式申请。
  - 1 GB 页：`VirtualAlloc2` + `MEM_EXTENDED_PARAMETER`（`MEM_EXTENDED_PARAMETER_NONPAGED_HUGE`），`VirtualAlloc2` 本身要求 Win10 1803+。细节以 SDK 文档为准。
- **AWE（Address Windowing Extensions）**：`AllocateUserPhysicalPages` + `MapUserPhysicalPages`，应用直接管理物理页并在保留窗口中切换映射。源自 32 位时代访问 >4 GB 内存，64 位上主要用于 SQL Server 一类需要锁住大量内存的程序。同样需要 `SeLockMemoryPrivilege`。

## 堆：NT heap / LFH / segment heap vs malloc

层次：`malloc`/`new` → **UCRT** → `HeapAlloc(GetProcessHeap(), ...)` → ntdll 的 `RtlAllocateHeap` → `NtAllocateVirtualMemory`。Windows 没有 `brk`/`sbrk`，堆完全建立在 `VirtualAlloc` 之上。

- **进程默认堆**：`GetProcessHeap()`，每进程一个，内部有锁。
- **私有堆**：`HeapCreate(flags, initial, max)`；`HEAP_NO_SERIALIZE` 去掉锁（单线程用）。`HeapDestroy` 一次性释放整个堆——相当于 arena/region allocator，很适合按请求分配、整批释放。
- **NT heap**：后端（back-end）管理大块；前端是 **LFH（Low Fragmentation Heap）**，按大小分桶（≈ slab / tcmalloc size class），对某个大小的分配次数超过阈值后自动启用。
- **Segment heap**（Win10）：新实现，元数据与数据分离（更安全）、内存占用更小，有时略慢。默认用于 UWP 应用和 `csrss.exe`、`lsass.exe`、`svchost.exe` 等系统进程。普通桌面程序可通过 manifest `<heapType>SegmentHeap</heapType>`（Win10 2004+）或 IFEO `FrontEndHeapDebugOptions` 开启。
- 其他：`HeapSetInformation(HeapEnableTerminationOnCorruption)`；`HeapWalk` / `HeapSummary` 遍历。

| Linux | Windows |
|---|---|
| glibc ptmalloc arena（每线程 arena 降低竞争） | LFH 内部按 CPU/亲和性分散；或者显式 `HeapCreate` 多堆 |
| jemalloc/tcmalloc/mimalloc | 都有 Windows 版，常用于替换 UCRT malloc |
| `mallopt`/`malloc_trim` | `HeapSetInformation` / `HeapCompact` |
| ASan、Valgrind、Electric Fence | MSVC `/fsanitize=address`；**PageHeap**（`gflags /p /enable app.exe /full`）把每个分配放在页尾 + guard 页；Application Verifier |
| 跨 so 的 malloc/free 通常无问题 | **跨 DLL 释放是经典坑**：不同 CRT（静态链接 CRT 的 DLL）各有自己的堆，A 分配 B 释放会破坏堆 |

调试：WinDbg `!heap -s`、`!heap -p -a <addr>`（PageHeap 下给出分配栈）。

## 线程栈与 guard page

- 栈大小来自 PE 头（`SizeOfStackReserve` 默认 1 MB，`SizeOfStackCommit` 通常一页；链接器 `/STACK:reserve,commit`）或 `CreateThread` 的参数（配 `STACK_SIZE_PARAM_IS_A_RESERVATION` 表示保留大小）。Linux 默认 8 MB 且由 `ulimit -s` / pthread attr 决定。
- 栈布局：保留整个区域，顶部提交少量页，下方紧邻一个 **`PAGE_GUARD` 页**。栈向下增长触及 guard 页 → 内存管理器在缺页处理中识别出这是栈的 guard 页：清除其 guard 属性（该页本来就已提交），再把下面一页提交为新的 guard 页，线程无感知继续执行。≈ Linux 内核对 `VM_GROWSDOWN` 栈 VMA 的自动扩展，但 Windows 用的是显式 guard page。
- 因为 guard 只有一页，局部变量超过一页的函数必须**按页顺序探测**：编译器插入 `__chkstk`（≈ GCC `-fstack-clash-protection` 的 probe）。
- 栈耗尽 → `STATUS_STACK_OVERFLOW` 异常（是 SEH 异常，可被捕获，但处理器本身可用栈很少）。`SetThreadStackGuarantee` 预留处理溢出所需的栈空间；CRT 的 `_resetstkoflw` 恢复 guard 页。
- 栈也是 commit：1000 个线程 × 1 MB 保留并不耗 commit，只有实际提交的部分计入。

## 安全缓解：ASLR / DEP / CFG

简述，详见 [安全](09-security.md)：

- **ASLR**：映像 per-boot 随机；堆、栈、PEB/TEB per-process 随机。`/DYNAMICBASE`、`/HIGHENTROPYVA`（64 位高熵）。
- **DEP** = NX：x64 进程总是开启；`/NXCOMPAT`。
- **CFG（Control Flow Guard）**：`/guard:cf`，间接调用前查位图检查目标合法（≈ clang CFI 的粗粒度版）。
- **CET shadow stack**（硬件强制栈保护，Win10 20H1+，需 CPU 支持）≈ Linux user shadow stack。
- **ACG（Arbitrary Code Guard）**：禁止生成新的可执行页（≈ SELinux `execmem` 禁止 W+X），通过 `SetProcessMitigationPolicy` 开启。

## Prefetch 与 SysMain（SuperFetch）

- **Logical prefetcher**：记录程序启动最初约 10 秒内访问的文件/页，存成 `C:\Windows\Prefetch\*.pf`，下次启动时用大块顺序 I/O 预读。启动阶段同理。
- **SysMain 服务**（原 SuperFetch）：基于使用历史，把预计要用的页以合适的优先级预先读入 standby 列表，并在内存充裕时把被换出的页读回。Linux 无内建等价物（`preload` 守护进程、`readahead` 是近似）。
- 这也是 Windows 上"空闲内存很少"的另一个原因——standby 被主动填满。

## 观察工具汇总

| 目的 | 工具 |
|---|---|
| 系统级 commit / 可用 / 各列表 | 任务管理器"性能 → 内存"；RAMMap；`Get-Counter '\Memory\*'` |
| 单进程地址空间 | VMMap（类型：Image / Mapped File / Shareable / Heap / Private Data / Stack / Page Table）；WinDbg `!address -summary` |
| 进程 Private Bytes / WS 趋势 | Process Explorer、PerfMon `\Process(*)\Private Bytes`、`Working Set` |
| 物理页归属 | RAMMap "Physical Pages"、WinDbg `!pfn`、`!memusage` |
| 内核分页池/非分页池泄漏 | `poolmon`（WDK）、WinDbg `!poolused`（≈ `slabtop`） |
| 压力测试 | Sysinternals `testlimit`（耗尽 commit、句柄等） |
| 堆 | `!heap`、gflags PageHeap、UMDH（分配栈快照对比，≈ heaptrack） |
| 内核视角 | `!vm`、`!process 0 1`（显示 VadRoot、commit 等）、`!vad` |

Linux 心智模型迁移一句话：把 "RSS + overcommit + OOM killer + page cache LRU" 换成 "**commit 记账 + 每进程工作集 + standby/modified 页列表**"。

## 延伸阅读

- Windows Internals 7th Part 1, Ch.5 Memory management（地址空间布局、VAD、commit、工作集、页列表、内存压缩、page combining、堆）
- Windows Internals 7th Part 1, Ch.3（minimal process / Memory Compression 进程）
- Windows Internals 7th Part 2, Ch.11 Caching and file systems（系统缓存与 cache manager，对照 [文件系统与缓存](07-filesystem-cache.md)）
- Windows 10 System Programming Part 1, Ch.12 Memory fundamentals
