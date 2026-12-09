# 07 文件系统与缓存

Windows 没有 VFS 层，也没有统一的 dentry/inode cache：文件系统驱动（NTFS、ReFS、FAT）直接处理 IRP，Cache Manager 和内存管理器负责缓存。本章从路径讲到 NTFS 内部，最后讲缓存和过滤驱动。I/O 管理器、IRP 和设备栈见 [I/O 模型](06-io.md)。

## 路径语法

Linux 只有一种路径：`/` 开头、`/` 分隔，内核原样解析。Windows 的 Win32 路径要先经过 ntdll（`RtlDosPathNameToNtPathName_U` 一族）**改写成 NT 路径**，再交给对象管理器（[对象与句柄](02-objects-handles-registry.md)）。

| 写法 | 含义 | 转换后的 NT 路径 |
|---|---|---|
| `C:\dir\f.txt` | 普通 DOS 路径，会被规范化（处理 `.`、`..`，去掉末尾的 `.` 和空格，`/`→`\`） | `\??\C:\dir\f.txt` |
| `C:f.txt` | 盘符相对路径：相对 **C 盘的当前目录**（每个盘有自己的 cwd，存在隐藏环境变量 `=C:` 里） | 取决于 cwd |
| `\dir\f.txt` | 相对当前盘的根目录 | |
| `\\server\share\f` | UNC，交给 MUP 和网络重定向器（SMB 客户端） | `\??\UNC\server\share\f` |
| `\\?\C:\very\long\...` | **跳过规范化**，也不受 MAX_PATH 限制；`/` 不再是分隔符，`..` 不会被处理 | `\??\C:\very\long\...` |
| `\\?\UNC\server\share\f` | 不做规范化的长 UNC 路径 | `\??\UNC\server\share\f` |
| `\\.\PhysicalDrive0`、`\\.\COM1`、`\\.\pipe\x` | Win32 设备命名空间（做规范化） | `\??\PhysicalDrive0` |
| `\\?\Volume{guid}\` | 卷 GUID 路径，不需要盘符 | `\??\Volume{guid}\` |
| `\\?\GLOBALROOT\Device\HarddiskVolume3\f` | 直接从对象管理器根目录开始 | `\??\GLOBALROOT\Device\...`（`GLOBALROOT` 是指向根的符号链接，最终即 `\Device\HarddiskVolume3\f`） |

- `\??` 是一个虚拟目录：先查当前登录会话的 DosDevices，再查 `\GLOBAL??`。`C:` 实际上是 `\GLOBAL??\C:` 这个**符号链接对象**，指向 `\Device\HarddiskVolume3`。可以用 WinObj 或 `QueryDosDevice` 查看。所以盘符可以按登录会话区分（`subst`、网络映射盘就是这样实现的），这一点和 Linux 的 mount namespace 有点像。
- Native API（`NtCreateFile`）接收的是 `OBJECT_ATTRIBUTES` 里的 NT 路径（`UNICODE_STRING`，长度不超过 32767 个字符，可以包含 NUL）。Win32 层多出来的限制和怪规则都来自转换这一步。

```mermaid
flowchart TB
    A["CreateFileW: C:\dir\f.txt"] --> B["ntdll RtlDosPathNameToNtPathName_U<br/>规范化为 \??\C:\dir\f.txt"]
    B --> C["NtCreateFile<br/>OBJECT_ATTRIBUTES"]
    C --> D["对象管理器: \?? 先查会话 DosDevices<br/>再查 \GLOBAL??"]
    D --> E["符号链接 C: 指向 \Device\HarddiskVolume3"]
    E --> F["I/O 管理器: 卷设备对象<br/>经 VPB 找到 NTFS 卷设备"]
    F --> G["NTFS 解析剩余路径 \dir\f.txt"]
```

- **MAX_PATH = 260**：这是 Win32 层的限制。Windows 10 1607 起可以放宽，但要同时满足两个条件：注册表 `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled=1`，且程序清单里写了 `<longPathAware>true</longPathAware>`。两个条件缺一个，就只能用 `\\?\` 前缀。Explorer 和很多老程序到现在仍然不支持长路径。
- **不区分大小写，但保留大小写**：NTFS 按 `$UpCase` 表比较文件名，系统默认用不区分大小写的方式打开。Windows 10 1803 起支持**按目录开启大小写敏感**，主要给 WSL 用：`fsutil file setCaseSensitiveInfo D:\src enable`（API 是 `SetFileInformationByHandle(FileCaseSensitiveInfo)`）。这个标志不会被已有子目录继承，新建子目录时才继承。在这样的目录里放 `Makefile` 和 `makefile` 两个文件，不认识这个标志的 Win32 程序会出问题。
- **保留名**：`CON PRN AUX NUL COM1–9 LPT1–9` 在**任何目录**下都指向设备，传统规则下带扩展名也一样（`nul.txt` 仍然是 NUL 设备）。Windows 11 对带扩展名的情况放宽了一部分（具体规则未核实）。另外，文件名不能以空格或 `.` 结尾（规范化会去掉），不能包含 `<>:"|?*`。`:` 用来表示 ADS，见下文。`\\?\` 前缀可以绕过这些限制建出"怪名字"文件，之后普通工具删不掉。
- `/dev/null` ≈ `NUL`，`/dev/tty` ≈ `CONIN$`/`CONOUT$`，`/proc/self/fd/N` 没有对应的东西。要从句柄拿到路径，用 `GetFinalPathNameByHandle`（可以选择返回 DOS 路径、卷 GUID 路径或 NT 路径）。

## 卷、盘符与挂载点

| Linux | Windows |
|---|---|
| `/dev/sda1` 块设备 | `\Device\HarddiskVolumeN`（卷设备对象，由 volmgr 创建）；物理盘是 `\Device\Harddisk0\DR0`，也就是 `\\.\PhysicalDrive0` |
| `mount /dev/sda1 /mnt` | 默认由 Mount Manager（mountmgr.sys）**自动**分配盘符；文件系统在第一次打开时才挂载（I/O 管理器通过 VPB 把卷和 FS 驱动关联起来） |
| 单一根 `/` | 每个卷一个根，盘符只是 `\GLOBAL??` 里的符号链接；"整个系统的根"只存在于对象管理器层面 |
| 挂到任意目录 | **卷挂载点**：在一个 NTFS 空目录上放一个 mount-point 重解析点（`mountvol D:\mnt \\?\Volume{...}\`、`SetVolumeMountPoint`） |
| `/etc/fstab` | 注册表 `HKLM\SYSTEM\MountedDevices` 保存 卷签名→盘符 的映射 |
| `blkid`/`lsblk` | `mountvol`、`Get-Volume`、`Get-Partition`、`diskpart`、`fsutil fsinfo volumeinfo C:` |
| bind mount | 没有直接对应的东西：目录 junction 最接近；容器用 bindflt.sys 过滤驱动实现（[虚拟化与容器](12-virtualization-containers.md)） |
| `umount` / `umount -f` | 先 `FSCTL_LOCK_VOLUME`（卷上有其他打开的句柄时失败），再 `FSCTL_DISMOUNT_VOLUME`；不加锁直接 dismount 是强制卸载，其他句柄随之失效 |

## 共享模式：强制锁才是默认行为

`CreateFile(path, access, shareMode, ...)` 的第三个参数 `dwShareMode` 声明"**在我打开期间，允许别人做什么**"：`FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE`。之后每次打开文件，系统都会拿新请求的访问权限和已有打开者的共享模式互相核对（`IoCheckShareAccess`）。冲突就返回 `ERROR_SHARING_VIOLATION`（32）。

这就是 Windows 上"文件正在使用，无法删除"的来源：
- 很多程序传 `dwShareMode=0`，或者不带 `FILE_SHARE_DELETE`。这样一来，删除和重命名（都需要 `DELETE` 访问权限）就会失败。C 运行时的 `fopen` 默认只给读写共享，不给删除共享。
- 正在运行的 EXE/DLL 被映射成 image section，**不能写也不能删，但可以重命名**。升级正在运行的程序的老办法是：先把旧文件改名，再放入新文件，或者用 `MoveFileEx(..., MOVEFILE_DELAY_UNTIL_REBOOT)` 让 smss 在重启时替换。
- **传统删除语义**：`DeleteFile` 只是给文件打一个 delete-on-close 标记，名字要等**最后一个句柄关闭**才消失。在这段时间里，同名文件不能新建（返回 `ERROR_ACCESS_DENIED` / `STATUS_DELETE_PENDING`），这导致了"删完马上重建却失败"的经典问题。
- **POSIX 删除语义**（Windows 10，给 WSL 加的）：`SetFileInformationByHandle(FileDispositionInfoEx)` 传 `FILE_DISPOSITION_FLAG_DELETE | FILE_DISPOSITION_FLAG_POSIX_SEMANTICS`。NTFS 会立即把文件移到隐藏目录 `\$Extend\$Deleted`，名字马上就能重用，已经打开的句柄还能继续用，效果等同于 `unlink`。按 WI7 的说法，**从 19H1 开始 `DeleteFile` 默认就用 POSIX 删除**（NTFS 上）。但要注意，前提是其他打开者给了 `FILE_SHARE_DELETE`，否则打开 `DELETE` 权限这一步就会先失败。重命名也有对应的 `FileRenameInfoEx` + `FILE_RENAME_FLAG_POSIX_SEMANTICS | FILE_RENAME_FLAG_REPLACE_IF_EXISTS`，相当于 `rename(2)` 原子覆盖一个仍被打开的目标文件。
```c
// unlink()-like delete: name disappears now, existing handles keep working
HANDLE h = CreateFileW(L"C:\\tmp\\x.dat", DELETE,
                       FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE,
                       NULL, OPEN_EXISTING, FILE_FLAG_OPEN_REPARSE_POINT, NULL);
if (h == INVALID_HANDLE_VALUE) return GetLastError();   // e.g. ERROR_SHARING_VIOLATION
FILE_DISPOSITION_INFO_EX di = { FILE_DISPOSITION_FLAG_DELETE |
                                FILE_DISPOSITION_FLAG_POSIX_SEMANTICS };
if (!SetFileInformationByHandle(h, FileDispositionInfoEx, &di, sizeof di))
    printf("err %lu\n", GetLastError());   // e.g. not NTFS -> fall back to FileDispositionInfo
CloseHandle(h);
```

- 排查"谁占着这个文件"：`handle.exe -a path`（Sysinternals）、Process Explorer 的 Find Handle、资源监视器的"关联的句柄"，以及 `openfiles /query`（需要先开启全局标志）。

### 字节范围锁

| | Linux | Windows |
|---|---|---|
| API | `flock`（整个文件）、`fcntl(F_SETLK)`（字节范围，属于进程）、OFD locks | `LockFileEx(h, LOCKFILE_EXCLUSIVE_LOCK \| LOCKFILE_FAIL_IMMEDIATELY, 0, lenLo, lenHi, &ov)`、`UnlockFileEx` |
| 强制性 | **建议锁**：不加锁的 `read`/`write` 照常成功 | **强制锁**：其他句柄对加锁区域的 `ReadFile`/`WriteFile` 会返回 `ERROR_LOCK_VIOLATION`。不过通过内存映射访问时不检查锁 |
| 归属 | POSIX 锁属于进程，关闭任意一个 fd 就会丢锁（著名的坑） | 属于（文件对象, 进程）这一对，句柄关闭时释放 |
| 超出 EOF | 可以 | 可以，常用来对一个很大的偏移加锁，当作互斥用 |
| 异步 | 无 | 加锁也可以走 overlapped/IOCP 异步完成 |

整个文件的互斥，Windows 上的惯用做法是直接用共享模式 0 打开，比加锁更常见。

## NTFS 内部结构

### MFT 与文件记录

- **在 NTFS 里一切都是文件**，元数据也一样：`$MFT`（主文件表）、`$MFTMirr`、`$LogFile`（元数据重做/撤销日志，作用类似 ext4 的 jbd2，**只记录元数据**）、`$Volume`、`$AttrDef`、`$Bitmap`（簇分配位图）、`$Boot`、`$BadClus`、`$Secure`（共享的安全描述符库）、`$UpCase`、`$Extend\{$ObjId,$Quota,$Reparse,$UsnJrnl,$RmMetadata}`。这些元数据文件不能像普通文件那样打开，要用 `fsutil`、nfi 或直接读卷的工具查看。
- MFT 是一个数组，每项是一条 **文件记录**（file record），大小 1 KB（4Kn 磁盘上是 4 KB）。**文件引用号**（file reference）= 48 位记录号 + 16 位序列号。记录被复用时序列号加 1，这样旧引用会自动失效。Linux 的 inode 号没有这个代号机制。
- 一个文件 = 一组 **属性**：`$STANDARD_INFORMATION`（时间戳、属性位）、`$FILE_NAME`（**可以有多个**：硬链接各占一个，8.3 短名也占一个；每个都带父目录引用）、`$DATA`、`$INDEX_ROOT/$INDEX_ALLOCATION`（目录的 B+ 树，以文件名为键）、`$REPARSE_POINT`、`$OBJECT_ID`、`$EA` 等。
- **驻留（resident）属性**：数据直接存在 MFT 记录里。小文件（大约几百字节以内）的内容整个放在 MFT 里，不占用数据簇，和 ext4 的 inline data 类似。属性变大后改为**非驻留**，用 run list（VCN→LCN 的区段映射，等同于 ext4 的 extent）描述。
- 目录索引里还冗余保存了文件大小和时间戳，所以 `FindFirstFile` 列目录时不用逐个读文件记录，这比 `readdir` 加 `stat` 快很多。但缓存的大小可能过时，代价是这个数字不总是准确。

### 备用数据流（ADS）

`$DATA` 属性可以有名字，于是一个文件能有多个数据流：`file.txt:stream`，完整写法是 `file.txt:stream:$DATA`。未命名的那个流就是普通内容。

```
echo secret > a.txt:hidden          # cmd
Get-Item a.txt -Stream *            # PowerShell: list streams
Get-Content a.txt -Stream Zone.Identifier
dir /r                              # cmd: show streams
```

- 最常见的用途是 `Zone.Identifier`，也就是"网络标记"（MOTW）：浏览器给下载的文件加上这个流，SmartScreen 和 Office 受保护视图根据它判断来源。`Unblock-File` 的作用就是删掉这个流。
- 和 Linux xattr 的对比：xattr 是小块键值对，ADS 是**完整的流**，可以随机读写、可以很大、可以用 `CreateFile` 打开。NTFS 也有 EA（扩展属性，WSL 用它保存 Unix 权限位），那个才和 xattr 对应。
- ADS 复制到 FAT 或 ZIP 时会丢失。它也常被恶意软件用来藏数据。

### 硬链接、重解析点、符号链接

- **硬链接**：`CreateHardLink` / `mklink /H`，只能在同一个卷内，**不能给目录建**，每个文件最多 1024 个链接。`fsutil hardlink list f` 可以列出所有名字。
- **重解析点**（reparse point）：带有 `$REPARSE_POINT` 属性（tag 加数据）的文件或目录。打开时 NTFS 返回 `STATUS_REPARSE`，由 I/O 管理器或某个过滤驱动处理后重新发起打开。它是一个**通用的扩展点**，Linux 里没有对应机制。可以把它理解成"符号链接 + FUSE 的钩子"。

| tag | 用途 |
|---|---|
| `IO_REPARSE_TAG_SYMLINK` | 符号链接（文件或目录、相对或绝对路径，可以指向远程）。`mklink`、`CreateSymbolicLink` |
| `IO_REPARSE_TAG_MOUNT_POINT` | **Junction**（`mklink /J`，只用于目录，必须是绝对的本地路径）以及**卷挂载点** |
| `IO_REPARSE_TAG_APPEXECLINK` | Store 应用的执行别名（`%LOCALAPPDATA%\Microsoft\WindowsApps\python.exe` 这类） |
| `IO_REPARSE_TAG_CLOUD_*` | OneDrive 等云文件占位符（cldflt.sys，Cloud Files API） |
| `IO_REPARSE_TAG_WOF` | WOF 透明压缩（`compact /exe`） |
| `IO_REPARSE_TAG_DEDUP` | 数据去重 |
| `IO_REPARSE_TAG_LX_SYMLINK`、`IO_REPARSE_TAG_AF_UNIX`、`LX_FIFO/CHR/BLK` | WSL1 的 Unix 特殊文件；AF_UNIX socket 文件 |
| `IO_REPARSE_TAG_WCI_*` | 容器的分层文件系统（wcifs.sys） |
| `IO_REPARSE_TAG_PROJFS` | Projected File System（相当于"用户态提供内容"的 FUSE，VFS for Git 用过） |

- **创建符号链接需要 `SeCreateSymbolicLinkPrivilege`**，默认只有管理员有。Windows 10 1703 起，打开**开发者模式**后，可以加 `SYMBOLIC_LINK_FLAG_ALLOW_UNPRIVILEGED_CREATE` 以普通用户身份创建。Git for Windows 的 `core.symlinks` 依赖这个功能。Junction 不需要特权，所以很多工具改用 junction。
- 符号链接分**文件**和**目录**两种（`mklink` 和 `mklink /D`），创建时就要确定，指向的目标类型不对就打不开。Linux 没有这个区分。
- 远程符号链接的解析策略由 `fsutil behavior query SymlinkEvaluation`（L2L/L2R/R2L/R2R）控制，默认只开启 L2L 和 L2R，R2L（远程链接指向本地）和 R2R 默认禁用，这是出于安全考虑。
- `lstat` 的对应做法是 `CreateFile(..., FILE_FLAG_OPEN_REPARSE_POINT | FILE_FLAG_BACKUP_SEMANTICS)` 打开链接本身，再用 `FSCTL_GET_REPARSE_POINT` 读出目标。查看：`fsutil reparsepoint query p`，`dir /AL`。

### 文件 ID、对象 ID

- `GetFileInformationByHandle` 返回 `nFileIndexHigh/Low`（64 位 MFT 引用）加卷序列号，组合起来等同于 Linux 的 `(st_dev, st_ino)`，可以用来判断两个路径是不是同一个文件。ReFS 用的是 128 位的 `FILE_ID_INFO`（`GetFileInformationByHandleEx(FileIdInfo)`）。
- `OpenFileById` ≈ `open_by_handle_at`：不经过路径，直接按 ID 打开。
- **对象 ID**（`$OBJECT_ID`，由 `$Extend\$ObjId` 索引）：一个 GUID，用于分布式链接跟踪，让快捷方式在目标文件被移动后还能找到它。`fsutil objectid query`。

## 变更通知：USN 日志 与 ReadDirectoryChangesW

| | Linux | Windows |
|---|---|---|
| 监视目录 | inotify：每个目录一个 watch，**不能递归** | `ReadDirectoryChangesW(Ex)`：一个目录句柄、`bWatchSubtree=TRUE` 即可**递归**，支持 overlapped/IOCP 完成 |
| 溢出 | `IN_Q_OVERFLOW` | 缓冲区不够时返回 0 字节 / `ERROR_NOTIFY_ENUM_DIR`，必须重新扫描 |
| 全卷/全系统监视 | fanotify（`FAN_MARK_FILESYSTEM`） | **USN change journal**：卷级、**持久化**（重启后仍在）的变更日志 |
| 拦截或否决操作 | fanotify 权限事件 | minifilter（内核驱动） |

- USN 日志保存在 `$Extend\$UsnJrnl:$J`，这是一个稀疏的 ADS，按 USN（实际上是文件内偏移）不断追加，旧记录会被截掉。每条记录包含文件引用号、父目录引用号、原因位（`USN_REASON_DATA_EXTEND`、`USN_REASON_RENAME_NEW_NAME` 等）和文件名。
- API：打开卷句柄（`\\.\C:`，需要管理员权限），然后用 `FSCTL_QUERY_USN_JOURNAL`、`FSCTL_READ_USN_JOURNAL`（可以阻塞等待新记录）、`FSCTL_ENUM_USN_DATA`（直接枚举 MFT，Everything 搜索工具就是靠这个做到秒级建索引）。
- 命令行：`fsutil usn queryjournal C:`、`fsutil usn readjournal C: csv`、`fsutil usn readdata file`。
- 备份软件、索引服务、DFSR 都用 USN 日志做"自上次以来的增量"。Linux 上没有通用的对应物，btrfs 的 `find-new` 勉强算一个。

## 其他 NTFS 特性

- **事务（TxF）**：`CreateFileTransacted` 等 API 基于 KTM，**已经弃用**，微软明确建议不要使用。原子更新的替代方案是"写临时文件 → `ReplaceFile` 或 POSIX rename"。
- **压缩**：NTFS 原生的 LZNT1 按文件压缩（`compact /c`，`FILE_ATTRIBUTE_COMPRESSED`，以 16 个簇为一个压缩单元，会影响随机写性能）。Windows 10 新增的 **WOF**（`compact /c /exe:lzx|xpress16k`）面向只读文件，写入后自动解压，系统的 CompactOS 用的就是它。
- **稀疏文件**：先 `FSCTL_SET_SPARSE`，再用 `FSCTL_SET_ZERO_DATA` 打洞（≈ `fallocate(PUNCH_HOLE)`），`FSCTL_QUERY_ALLOCATED_RANGES` ≈ `SEEK_DATA/SEEK_HOLE`。**和 Linux 不同**：Linux 上 seek 越过 EOF 后写入自动产生洞，Windows 上的文件必须先被标记为 sparse，否则中间部分会真的分配并清零。
- **预分配**：`SetFileInformationByHandle(FileAllocationInfo)` ≈ `fallocate`；`SetFileValidData` 能跳过清零（需要 `SE_MANAGE_VOLUME_NAME` 权限，会暴露磁盘上的旧数据）。
- **EFS**：按文件加密，密钥和用户证书绑定（`cipher /e`），对应 Linux 的 fscrypt。整卷加密用 **BitLocker**（≈ LUKS/dm-crypt，可以配合 TPM）。
- **配额**：`$Quota`，按用户（SID）计。

## ReFS、FAT/exFAT

| 文件系统 | 定位与特点 |
|---|---|
| NTFS | 通用默认文件系统，特性最全（ADS、EFS、硬链接、压缩、事务、USN） |
| ReFS | **写时复制**的 B+ 树文件系统（内部叫 Minstore），特性：integrity streams（数据校验和）、配合 Storage Spaces 自动修复、**块克隆** `FSCTL_DUPLICATE_EXTENTS_TO_FILE`（≈ `FICLONERANGE`/reflink，Hyper-V 合并检查点时用）。没有 EFS、没有 NTFS 压缩、没有短文件名；硬链接直到较新的 ReFS 版本才支持（具体版本未核实）。Windows 11 的 **Dev Drive** 就是 ReFS 加上"性能模式"的 Defender 策略。 |
| FAT32 | 单个文件不超过 4 GB，没有 ACL、日志和链接；时间戳精度 2 秒。用于 ESP 分区 |
| exFAT | 面向闪存卡/U 盘的大文件 FAT，同样没有 ACL 和日志 |

查看文件系统能力：`fsutil fsinfo volumeinfo C:`（会列出 "Supports Case-sensitive filenames"、"Supports Named Streams" 等）。

## Cache Manager vs Linux page cache

Linux 的 page cache 以**物理页**为单位，挂在 inode 的 `address_space` 上。`read()` 会查 xarray，缺页时调用 `->readpage(s)`，`mmap` 和 `read` 共享同一组页。

Windows 的 Cache Manager（`Cc*`）是**虚拟块缓存**：

1. 第一次对文件做缓存 I/O 时，文件系统调用 `CcInitializeCacheMap`。Cache Manager 为这个流创建（或复用）一个 **section object**（和 `CreateFileMapping` 同一种机制，见 [内存管理](05-memory.md)）。
2. 每次 `ReadFile` 都会走到文件系统，再到 `CcCopyRead`。Cache Manager 按 **256 KB 的视图（VACB）** 把文件映射到系统地址空间，然后简单地 `memcpy` 给用户缓冲区。
3. memcpy 触发缺页，缺页由**内存管理器**处理：通过页错误发出 **paging I/O** 读盘。这个 IRP 带有 `IRP_PAGING_IO | IRP_NOCACHE` 标志，会回到文件系统，再往下发到磁盘。也就是说，同一个文件系统驱动会被调用两次：一次是缓存 I/O，一次是非缓存的分页 I/O。写驱动的人必须处理这种递归。
4. 物理页留在哪里、何时被回收，**完全由内存管理器决定**（working set、standby list、modified list）。Cache Manager 只管"哪些虚拟视图映射着"。系统缓存本身也有一个 working set。

```mermaid
sequenceDiagram
    participant App as App
    participant FS as NTFS
    participant Cc as CacheManager
    participant Mm as MemoryManager
    participant Disk as DiskStack
    App->>FS: ReadFile cached IRP_MJ_READ
    FS->>Cc: CcCopyRead
    Cc->>Cc: map 256 KB VACB view, memcpy
    Cc->>Mm: page fault on view
    Mm->>FS: paging I/O IRP_PAGING_IO and IRP_NOCACHE
    FS->>Disk: noncached read
    Disk-->>Mm: pages in, PTE valid
    Mm-->>Cc: fault resolved, memcpy continues
    Cc-->>App: data copied to user buffer
```

所以：
- **映射文件和 `ReadFile` 天然一致**：两者共享同一个 section 和同一批物理页（prototype PTE）。这一点和 Linux 统一的 page cache 效果相同，只是实现方式不同。唯一例外是**非缓存 I/O**（`FILE_FLAG_NO_BUFFERING`）和映射视图混用时，需要自己 flush 或 purge。
- "缓存有多大"这个问题在 Windows 上要看 **standby list**，不是看某个 cache 计数器。最好的观察工具是 Sysinternals **RAMMap**：它的 File Summary 页能看到每个文件有多少页在 active、standby、modified 状态，还能执行 Empty Standby List（≈ `echo 1 > /proc/sys/vm/drop_caches`）。

| 机制 | Linux | Windows |
|---|---|---|
| 写回 | 每设备的 flusher 线程（`dirty_expire_centisecs`、`dirty_ratio`） | **Lazy writer**：每秒扫描一次，每轮排队写出大约 **1/8 的脏页**，并根据脏页产生速度动态调整 |
| 写入限流 | `balance_dirty_pages` | **写节流** `CcCanIWrite`：脏页超过阈值时，写线程会被阻塞或延后（按卷分别计算） |
| 预读 | readahead 窗口（`ra_pages`），`posix_fadvise` | 按句柄的**智能预读**：自动识别顺序和固定步长的访问模式。`FILE_FLAG_SEQUENTIAL_SCAN`（更积极地预读，读过的页尽早回收）、`FILE_FLAG_RANDOM_ACCESS`（关闭预读） |
| 绕过缓存 | `O_DIRECT` | `FILE_FLAG_NO_BUFFERING`（偏移、长度、缓冲区地址都要按扇区对齐） |
| 写穿 | `O_DSYNC`/`O_SYNC` | `FILE_FLAG_WRITE_THROUGH` |
| fsync | `fsync(fd)` | `FlushFileBuffers(h)`：flush 缓存中的数据 + 元数据，并向磁盘发 FLUSH CACHE 命令 |
| fdatasync | `fdatasync` | `NtFlushBuffersFileEx(h, FLUSH_FLAGS_FILE_DATA_SYNC_ONLY, ...)`（Windows 10 起，ntdll 导出） |
| msync | `msync` | `FlushViewOfFile`（只发起写出，**不等**元数据），之后再 `FlushFileBuffers` |
| 临时文件 | tmpfs | `FILE_ATTRIBUTE_TEMPORARY`（尽量不写回磁盘）+ `FILE_FLAG_DELETE_ON_CLOSE` |
| 调试 | `/proc/meminfo`、`vmtouch`、`fincore` | RAMMap、perfmon 的 `\Cache\*` 计数器、WinDbg `!filecache`、`!defwrites`、`!vm`；ProcMon 能看到 Paging I/O |

注意：`FlushFileBuffers` 在卷上有很多脏数据时会很慢，而且它也会 flush 整块磁盘的写缓存。数据库通常更倾向于用 `FILE_FLAG_WRITE_THROUGH | FILE_FLAG_NO_BUFFERING`，再在关键点上 flush。

## 文件系统过滤驱动

Linux 没有"在任意文件系统上叠加一层可拦截的驱动"这种通用机制，只有 LSM、fanotify、overlayfs、FUSE 各自做一部分。Windows 的 I/O 是分层的设备栈，所以可以在文件系统上方挂**过滤驱动**：

- 旧式（legacy）过滤驱动直接 attach 到设备栈上，难写、容易出错。现在都写成 **minifilter**，由 Filter Manager（fltmgr.sys）托管。每个 minifilter 有一个 **altitude**（高度号，由微软分配），决定在栈里的顺序。minifilter 注册 pre/post 回调，比如 `IRP_MJ_CREATE`、`IRP_MJ_WRITE`。
- 典型用户：杀毒软件（Defender 的 WdFilter）、EDR、Sysmon、OneDrive（cldflt）、容器（wcifs、bindflt）、ProjFS（prjflt）、加密和 DLP、Process Monitor（它自己装了一个 minifilter）。
- 查看：`fltmc`（列出 filter）、`fltmc instances`、`fltmc volumes`。性能问题经常出在这里："打开文件很慢"多数时候是 AV 的 minifilter 在扫描。可以用 WPR/WPA 的 Minifilter 延迟分析来确认。
- 用户态能写的"文件系统"有：**ProjFS**（按需提供目录和文件内容）、**Cloud Files API**（同步盘占位符）。真正接近 FUSE 的方案是第三方的 **WinFsp**、Dokan。

## Oplocks 与 leases

- Oplock（机会锁）是**缓存一致性协议**：持有者可以在本地缓存读和写。其他人打开同一文件时，文件系统先**打破**（break）oplock，通知持有者 flush 缓存或放弃 oplock，然后才让新的打开继续。它源自 SMB，但 NTFS 本地也支持（`FSCTL_REQUEST_OPLOCK`，实现在 FsRtl 里）。
- 类型：Level 1（独占）、Level 2（共享读）、Batch（跨多次 close/open 保持）、Filter；SMB 2.1 起改用 **lease**（R/RW/RH/RWH，同一客户端的多个句柄共享一个 lease，还可以升级）。
- 对应 Linux 的 `fcntl(F_SETLEASE)` 和 NFSv4 的 delegation。本地常见用途：索引器和 AV 用 Filter oplock 在"有人要用这个文件"时及时让开，避免造成共享冲突。

## Storage Spaces 简述

- **Storage Spaces** ≈ LVM + mdraid：把一组物理盘组成存储池，在池上划分虚拟磁盘（simple、mirror、parity），支持精简配置和分层（SSD+HDD）。PowerShell 命令：`Get-StoragePool`、`New-VirtualDisk`。
- **Storage Spaces Direct（S2D）**：多台服务器的本地盘组成集群共享存储（≈ Ceph 的超融合用法），通常搭配 ReFS 和 CSV。
- **VSS（卷影复制）** ≈ LVM/btrfs 快照，由 writer 协调应用，在快照前把数据刷到一致状态。`vssadmin list shadows`。

卷以下的分区、磁盘、storport 以及 Storage Spaces、VSS、BitLocker 的细节见 [存储栈](16-storage-stack.md)。

## 安全与 ACL

NTFS 的每个文件都有安全描述符（owner、DACL、SACL），按 ID 去重后存在 `$Secure` 里，文件记录只保存 ID。权限模型（ACE、继承、`icacls`）和 POSIX mode bits 区别很大，详见 [安全](09-security.md)。

## 延伸阅读

- Windows Internals 7th Part 2, Ch.11 Caching and file systems（Cache Manager、NTFS、POSIX delete、USN、ReFS、Storage Spaces、oplocks）
- Windows Internals 7th Part 1, Ch.6 I/O system（IRP、设备栈、过滤驱动）
- Windows 10 System Programming Part 1, Ch.11 File and Device I/O
- Microsoft Docs：*Naming Files, Paths, and Namespaces*；*Maximum Path Length Limitation*；*Change Journals*；*Filter Manager concepts*
- Sysinternals：RAMMap、Handle、Process Monitor、WinObj
