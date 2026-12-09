# 09 存储栈（文件系统以下）

[I/O 系统](07-io.md) 讲了 IRP 和设备栈，[文件系统与缓存](08-filesystem-cache.md) 讲了 NTFS 和 Cache Manager。本章往下走：从卷到分区、磁盘、storport 和硬件，再讲快照、加密、虚拟磁盘这些挂在栈中间的组件。Linux 这边对应的是 block layer、device mapper、md 和 nvme/sd 驱动。

## 分层总览

Linux 的块设备栈以 `struct bio` + blk-mq 为中心：文件系统提交 bio，dm/md 这些"堆叠块设备"重映射后再提交，最后进入 blk-mq 的软件队列、调度器和硬件队列。Windows 没有一个叫"块层"的统一子系统，**每一层都是一个设备栈，层与层之间传的是 IRP**：卷栈的底部把 IRP 转给磁盘栈，磁盘类驱动把 IRP 转成 SCSI 请求块（SRB）交给 port 驱动。

```mermaid
flowchart TB
    subgraph WIN["Windows"]
        W1["ntfs.sys / refs.sys<br/>上面还有 fltmgr minifilter"]
        W2["卷栈：volsnap / iorate / rdyboost / fvevol<br/>功能驱动 volume.sys，PDO 由 volmgr 或 volmgrx 创建"]
        W3["partmgr.sys 分区管理<br/>可选 spaceport.sys Storage Spaces"]
        W4["disk.sys + classpnp.sys<br/>磁盘类驱动，IRP 转 SRB"]
        W5["storport.sys 端口驱动"]
        W6["miniport：stornvme / storahci / 厂商驱动"]
        W1 --> W2 --> W3 --> W4 --> W5 --> W6
    end
    subgraph LNX["Linux"]
        L1["VFS + ext4 / xfs / btrfs"]
        L2["dm：dm-crypt / dm-snapshot / LVM<br/>md RAID"]
        L3["分区：block/partitions，sda1"]
        L4["blk-mq：软件队列 + I/O 调度器 + 硬件队列"]
        L5["sd + SCSI 中间层 + libata ahci<br/>或 nvme 驱动直连 blk-mq"]
        L1 --> L2 --> L3 --> L4 --> L5
    end
    W6 --> HW["SSD / HDD / NVMe"]
    L5 --> HW
```

| 层 | Windows | Linux | 说明 |
|---|---|---|---|
| 文件系统 | ntfs.sys、refs.sys、fastfat、exfat | ext4、xfs、btrfs | 见 [08](08-filesystem-cache.md) |
| 卷快照 | volsnap.sys（卷过滤） | dm-snapshot / LVM thin snapshot；btrfs/ZFS 在 FS 层做 | |
| 卷加密 | fvevol.sys（BitLocker，卷过滤） | dm-crypt | |
| 卷 | volmgr.sys（基本盘）、volmgrx.sys（动态盘）、volume.sys | 分区块设备本身、dm-linear、md | Windows 里"卷"是独立的设备对象，不等于分区 |
| 池 / 虚拟盘 | spaceport.sys（Storage Spaces） | md、LVM、ZFS | |
| 分区 | partmgr.sys（磁盘栈的上层过滤） | 内核 `block/partitions/` 解析分区表 | |
| 磁盘类 | disk.sys + classpnp.sys | sd.c（`sd_mod`）、nvme 的 namespace gendisk | |
| 端口 | storport.sys（旧：scsiport、ataport） | SCSI 中间层 + blk-mq | |
| 微端口 | stornvme.sys、storahci.sys、厂商 miniport | `nvme`、`ahci`（libata）、`mpt3sas` 等 | |
| 文件型虚拟盘 | vhdmp.sys | loop | |
| 多路径 | mpio.sys + DSM（msdsm.sys） | dm-multipath | |

WI7 Part 1 Ch.6 的 `!irp` 实验里能看到一次 NTFS 写入在 Win10 上经过的完整栈（自上而下）：`NTFS → volsnap → iorate → rdyboost → fvevol → volmgr → partmgr → disk`，最后到 port/miniport。自己机器上可以用 WinDbg（本地内核调试或 LiveKD）验证：

```
!drvobj \Driver\disk          ; list disk class device objects
!devstack <devobj>            ; show the whole stack for one disk
!devobj \Device\HarddiskVolume3
```

或者在设备管理器里"按连接查看设备"，打开磁盘和"存储卷"节点，看"驱动程序详细信息"和 `UpperFilters`（注册表 `HKLM\SYSTEM\CurrentControlSet\Control\Class\{GUID}\UpperFilters`）。

### port / miniport：Windows 的存储驱动模型

- **类驱动**（disk.sys，公共代码在 classpnp.sys 里）负责"磁盘"这种设备的通用语义：读写、分区相关的 IOCTL、电源、I/O 优先级的 idle 策略。它把 IRP 翻译成 **SRB**（SCSI Request Block，新版是 `STORAGE_REQUEST_BLOCK`）。
- **端口驱动** storport.sys 由微软提供：请求队列、超时、重置、错误恢复、DMA/中断框架。
- **微端口**由硬件厂商写，只负责把 SRB 变成具体控制器的命令。它是被 storport 调用的"内核 DLL"，自己不处理 IRP。

**类比在哪里不成立**：整条栈默认以 SCSI 为中心。stornvme 收到的是 SCSI CDB，要先翻译成 NVMe 命令（SCSI-to-NVMe translation）；Linux 的 nvme 驱动是原生的 blk-mq 驱动，不经过 SCSI。Linux 上只有 SATA 盘才走 libata 的 SAT 翻译，这一点和 Windows 相似。据报道微软在 2025 年给 Windows Server 2025 加入了可选的"原生 NVMe"路径，用来绕过 SCSI 翻译（细节和适用版本以官方文档为准）。

## 没有可插拔的 I/O 调度器

Linux 每个块设备都可以选调度器：`/sys/block/nvme0n1/queue/scheduler` 里有 `none`、`mq-deadline`、`kyber`、`bfq`，cgroup v2 还有 `io.weight`/`io.max`/`io.latency`。**Windows 没有对应的东西**，没有电梯算法可以换，也没有通用的按组限速。

- 请求按 FIFO 进入 storport 的队列，排序和合并基本交给硬件（NCQ、NVMe 多队列）。
- 能调的只有 **I/O 优先级**（详见 [07 I/O 优先级](07-io.md#io-优先级)）：Very Low 的 idle 退让策略由 classpnp 实现，所以对所有磁盘都有效。按 WI7 的说法，分层优先级策略只有 ataport 和 usbstor 实现，storport/scsiport 不实现。所有 port 驱动都会把 Critical（内存管理器分页 I/O）插到队首。
- 存储 QoS：Hyper-V / Storage Spaces Direct 有 Storage QoS 策略（`New-StorageQosPolicy`），作用范围是 VM 虚拟盘，不是通用的进程级控制。前面栈里的 iorate.sys 看名字是 I/O 速率控制过滤驱动，公开资料很少（不确定）。

## 分区表：MBR 与 GPT

| | MBR | GPT |
|---|---|---|
| 容量 | 32 位 LBA，512 字节扇区时最大 2 TiB | 64 位 LBA |
| 分区数 | 4 个主分区（或 3 主 + 扩展分区里的逻辑分区） | Windows 默认 128 项 |
| 标识 | 4 字节磁盘签名 + 分区偏移 | 磁盘 GUID + 每分区 GUID + 类型 GUID |
| 启动 | BIOS/CSM | UEFI。Windows 11 要求 UEFI，系统盘就得是 GPT |

Windows 系统盘的典型 GPT 布局（类型 GUID 可以在 `diskpart` 的 `detail partition` 或 `Get-Partition | fl GptType` 里看到）：

| 分区 | 类型 GUID | 作用 | Linux 对照 |
|---|---|---|---|
| EFI System Partition（FAT32，约 100–260 MB） | `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` | `\EFI\Microsoft\Boot\bootmgfw.efi` + BCD | 同一个 ESP，`/boot/efi` |
| MSR（Microsoft Reserved，16 MB，无文件系统） | `E3C9E316-0B5C-4DB8-817D-F92DF00215AE` | 给分区操作预留的空间 | 无 |
| Basic data（NTFS，C:） | `EBD0A0A2-B9E5-4433-87C0-68B6B72699C7` | 系统卷 | Linux 原本也共用这个 GUID，后来有了自己的 `0FC63DAF-...` |
| Recovery（WinRE） | `DE94BBA4-06D1-4D40-A16A-BFD50179D6AC` | `Winre.wim`，不分配盘符 | 救援分区 |

GPT 分区属性里有 `GPT_BASIC_DATA_ATTRIBUTE_NO_DRIVE_LETTER`、`..._HIDDEN`、`..._READ_ONLY` 等标志，mount manager 会遵守。启动流程和这些分区的用途见 [启动与关机](01-architecture.md#启动与关机)。

## 基本盘与动态盘

- **基本盘**（basic disk）：一个分区对应一个卷。partmgr 解析分区表，volmgr 给每个分区创建一个卷 PDO（`\Device\HarddiskVolumeN`）。这是绝大多数机器的情况。
- **动态盘**（dynamic disk）：由 LDM（Logical Disk Manager，volmgrx.sys）管理。磁盘末尾有约 1 MB 的 LDM 数据库，描述 simple、spanned、striped、mirrored、RAID-5（RAID-5 只在 Server 上有）卷，一个卷可以跨多块盘。≈ **md + LVM 的合体，但元数据格式私有**。
- 动态盘已被微软标为弃用，官方建议改用基本盘或 **Storage Spaces**（要镜像启动卷时建议用硬件 RAID）。两者的区别（WI7 Part 2 Ch.11）：动态盘在**卷**层合成虚拟卷，原始磁盘仍然可见；Storage Spaces 在**磁盘**层合成虚拟磁盘，spaceport.sys 夹在 partmgr 和 disk 类驱动之间，上层看到的是一块普通的"磁盘"，可以再分区。
- 基本盘 → 动态盘可以无损转换，反过来要先删光卷（`diskpart convert basic`）。

设备名速查：

| 对象 | NT 名 | Win32 名 | Linux |
|---|---|---|---|
| 物理盘 | `\Device\Harddisk0\DR0`（`\Device\Harddisk0\Partition0` 是指向它的链接） | `\\.\PhysicalDrive0` | `/dev/sda`、`/dev/nvme0n1` |
| 卷 | `\Device\HarddiskVolume3` | `\\.\C:`、`\\?\Volume{GUID}`（**不带**结尾反斜杠） | `/dev/sda3` |
| 卷的根目录 | — | `C:\`、`\\?\Volume{GUID}\`（**带**结尾反斜杠） | 挂载点 `/` |
| 快照 | `\Device\HarddiskVolumeShadowCopy1` | `\\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\` | `/dev/mapper/vg-snap` |
| 光驱 | `\Device\CdRom0` | `\\.\CdRom0`、`\\.\D:` | `/dev/sr0` |

结尾反斜杠的区别很重要：`CreateFile("\\\\.\\C:")` 打开的是**卷设备**（≈ 打开 `/dev/sda3`，可以发 `IOCTL_VOLUME_*`、读原始扇区），`C:\` 是文件系统里的根目录。

## Mount Manager、盘符与卷 GUID

mountmgr.sys 相当于内核里的 udev + `/etc/fstab`：

1. 卷设备到达时（PnP 设备接口通知），mountmgr 向卷设备查询它的**唯一 ID**（`IOCTL_MOUNTDEV_QUERY_UNIQUE_ID`，由 volmgr 应答）。MBR 盘上是磁盘签名 + 分区偏移，GPT 盘上基于分区 GUID，具体编码以实测为准。
2. mountmgr 为卷创建持久的 **卷 GUID 名**：`\GLOBAL??\Volume{xxxxxxxx-...}`，链接到 `\Device\HarddiskVolumeN`，并记进 `MountedDevices`。MBR 盘上这个 GUID 由 mountmgr 生成；GPT 基本盘上实测它通常就等于分区的 unique partition GUID（可以对比 `Get-Partition` 的 `Guid` 和 `AccessPaths`），但不要依赖这一点。它和文件系统的卷序列号/UUID 无关。
3. 查 `HKLM\SYSTEM\MountedDevices`：如果这个唯一 ID 以前分配过盘符（值名 `\DosDevices\C:`），就沿用；否则（自动挂载开启、分区不是隐藏或 no-drive-letter）分配下一个空闲盘符，并写回注册表。
4. 盘符本身只是 `\GLOBAL??\C:` 符号链接（见 [对象与句柄](03-objects-handles-registry.md)）。卷 GUID 路径和目录挂载点（NTFS 重解析点）见 [08](08-filesystem-cache.md#卷盘符与挂载点)。

| 需求 | Windows | Linux |
|---|---|---|
| 列出卷和挂载点 | `mountvol`、`Get-Volume`、`GetLogicalDriveStrings`、`FindFirstVolume`/`FindNextVolume` | `lsblk`、`findmnt` |
| 改盘符 | 磁盘管理、`Set-Partition -NewDriveLetter`、`diskpart assign letter=X` | 改挂载点 |
| 禁止新卷自动分配盘符 | `mountvol /N`、`diskpart automount disable` | 关掉 udisks 自动挂载 |
| 清掉旧盘符记录 | `mountvol /R` | 编辑 `/etc/fstab` |
| 卷 → 盘号 | `IOCTL_VOLUME_GET_VOLUME_DISK_EXTENTS` | `/sys/class/block/sda3/..` |
| 稳定标识 | `\\?\Volume{GUID}\` | `/dev/disk/by-uuid`、`by-partuuid` |

## 文件系统如何挂载：VPB 与 file system recognizer

Linux 只在有人调用 `mount(2)` 时才挂载，文件系统类型由调用方指定（`mount(8)` 或 blkid 在用户态探测）。Windows 是**按需、自动**的：

```mermaid
sequenceDiagram
    participant A as 应用
    participant IO as I/O manager
    participant V as 卷设备 VPB
    participant FS as 已注册的文件系统
    A->>IO: CreateFile C:\x，首次访问该卷
    IO->>V: 检查 VPB，尚未挂载
    IO->>FS: 依次发 IRP_MJ_FILE_SYSTEM_CONTROL / IRP_MN_MOUNT_VOLUME
    FS->>FS: 读引导扇区，判断是不是自己的格式
    FS-->>IO: NTFS 认领，创建自己的卷设备对象 VDO
    IO->>V: VPB 指向 FS 的 VDO，标记已挂载
    IO->>FS: 之后发往该卷的文件 IRP 都转给 FS 的 VDO
```

- 文件系统驱动启动时调用 `IoRegisterFileSystem` 登记自己，按类型（磁盘、光盘、网络）分到不同的列表。这些列表相当于 `/proc/filesystems`。
- **VPB**（Volume Parameter Block）把存储栈的卷设备对象和文件系统创建的卷设备对象连起来（见 [08](08-filesystem-cache.md) 路径解析图的最后一步）。文件系统的设备对象**不挂**在卷设备栈上，是另起的一个栈，minifilter 挂在它上面。
- **File system recognizer**（fs_rec.sys）是一个小驱动，代 FAT/exFAT/UDF/CDFS 等不常用的文件系统注册。它只识别格式，认出来后让 I/O 管理器加载真正的驱动，再重试挂载。这样不常用的文件系统驱动就不必常驻内存。
- 没人认领时由 **RAW** 文件系统接管：卷仍然可以按原始扇区访问，资源管理器会提示格式化。卷开头如果有 `FILE_SYSTEM_RECOGNITION_STRUCTURE`，系统就知道这是"合法但不认识"的文件系统，不再提示格式化（`FSCTL_QUERY_FILE_SYSTEM_RECOGNITION`）。
- 卸载：`FSCTL_LOCK_VOLUME` + `FSCTL_DISMOUNT_VOLUME`，或 `fsutil volume dismount C:`、`mountvol X: /P`。被卸载的卷下次被访问时会**重新走挂载流程**，所以"卸载"在 Windows 上往往只是暂时的，要彻底不挂载需要移除盘符或让卷离线（`Set-Disk -IsOffline $true`）。

## Storage Spaces 与 Storage Spaces Direct

从存储栈视角看：

- **结构**：物理盘 → **存储池**（pool）→ **虚拟磁盘**（Storage Spaces 称 virtual disk 或 space）→ 分区 → 卷。spaceport.sys 把虚拟磁盘作为真正的磁盘设备暴露出来（`Get-Disk` 里 BusType 显示为 `Spaces`），上面照常跑 partmgr/volmgr。
- **弹性**（resiliency）：Simple（条带，≈ RAID-0）、Mirror（双向或三向，≈ RAID-1/10）、Parity（单或双奇偶，≈ RAID-5/6）。数据按 **slab**（默认 256 MB）分配，所以支持**精简配置**（thin provisioning），加盘后可以重新平衡（`Optimize-StoragePool`）。
- **分层与缓存**：SSD/NVMe 可以做快层（tier，NTFS/ReFS 感知冷热数据并在层间搬移），也可以做文件系统看不见的缓存。
- **元数据在池里的每块盘上**，池可以整体迁移到另一台机器。启动管理器也能解析 Spaces（WI7 提到 Spaces 核心库有 UEFI 版实现）。

```powershell
Get-PhysicalDisk -CanPool $true
New-StoragePool -FriendlyName pool1 -StorageSubSystemFriendlyName "Windows Storage*" `
    -PhysicalDisks (Get-PhysicalDisk -CanPool $true)
New-VirtualDisk -StoragePoolFriendlyName pool1 -FriendlyName vd1 `
    -ResiliencySettingName Mirror -ProvisioningType Thin -Size 2TB
# Creating ReFS on client SKUs is limited (Pro for Workstations / Enterprise / Dev Drive); use NTFS otherwise
Get-VirtualDisk vd1 | Get-Disk | Initialize-Disk -PassThru |
    New-Partition -AssignDriveLetter -UseMaximumSize | Format-Volume -FileSystem ReFS
```

| | Storage Spaces | mdadm | LVM | ZFS |
|---|---|---|---|---|
| 所在层 | 磁盘以下（虚拟磁盘） | 块设备 | 块设备（基于 dm） | 池 + 文件系统一体 |
| 精简配置 | 有（slab） | 无 | thin pool | 天然 |
| 数据校验自愈 | 要配合 ReFS integrity streams | 无（只有 RAID 一致性） | 无 | 有 |
| 快照 | 不在这一层（用 VSS） | 无 | 有 | 有 |

**Storage Spaces Direct（S2D）**：Windows Server Datacenter 的超融合方案。集群里每个节点的本地盘通过 Software Storage Bus（基于 SMB3）组成一个共享池，上面建 ReFS + CSV（Cluster Shared Volume）。≈ Ceph RBD 或 vSAN 的定位。Azure Local（前 Azure Stack HCI）就基于它。

## VSS：卷影复制

VSS（Volume Shadow Copy Service）提供**时间点一致的卷快照**，备份、系统还原、"以前的版本"、`chkdsk` 的在线扫描都依赖它。它和 LVM 快照的本质区别是**多了一套应用协调协议**：

| 角色 | 是什么 | 例子 |
|---|---|---|
| Requestor | 发起快照的程序 | 备份软件、`wbadmin`、Windows Server Backup、`diskshadow`（Server） |
| Writer | 应用侧组件，快照前把自己的数据刷到一致状态并暂停写入 | SQL Server、Exchange、Hyper-V、Registry、System Writer |
| Provider | 真正做快照的组件 | 系统 provider（volsnap.sys 写时复制）、SAN 硬件 provider |
| 协调者 | `VSSVC.exe`（Volume Shadow Copy 服务） | |

```mermaid
sequenceDiagram
    participant R as Requestor
    participant S as VSS 服务
    participant W as Writers
    participant P as Provider volsnap
    R->>S: 建快照集，加入卷，DoSnapshotSet
    S->>W: PrepareForSnapshot
    S->>W: Freeze，应用落盘并暂停写入
    S->>P: 文件系统 flush，暂存卷写入，提交快照
    P-->>S: 快照设备创建完成
    S->>W: Thaw，恢复写入
    S-->>R: 返回 HarddiskVolumeShadowCopyN
    Note over P: 之后原卷上某块第一次被覆写时，先把旧数据拷入差异区
```

- **写时复制在卷层**：volsnap.sys 是卷的上层过滤。快照后，原卷上某个块第一次被覆写时，先把旧内容复制到**差异区**（diff area，即该卷 `System Volume Information` 里的文件），再放行写入。读快照时，没变过的块从原卷读，变过的从差异区读（volsnap 会为此拆分 IRP）。这和 dm-snapshot 的 COW 方式相同，和 btrfs/ZFS 的文件系统内 COW 不同。
- freeze 到 thaw 的时间窗口有限制（写入暂停约 10 秒，writer 冻结约 60 秒，以官方文档为准），超时快照就失败。Linux 只有 `fsfreeze`（`FIFREEZE`），只冻结文件系统，没有通知应用的 writer 框架，应用一致性要靠备份工具自己写 pre/post 脚本。
- 快照设备可以直接访问：`mklink /d C:\snap \\?\GLOBALROOT\Device\HarddiskVolumeShadowCopy1\`（结尾的反斜杠不能省）。

```text
vssadmin list shadows                 # list snapshots
vssadmin list writers                 # writer state; failed writers break backups
vssadmin list providers
vssadmin list shadowstorage           # diff area size
vssadmin resize shadowstorage /for=C: /on=C: /maxsize=10%
vssadmin create shadow /for=C:        # Server SKUs only; on client use backup tools or WMI Win32_ShadowCopy
```

勒索软件第一件事往往就是 `vssadmin delete shadows /all /quiet`，EDR 会重点监控这条命令。

## BitLocker：卷加密

| | BitLocker | dm-crypt + LUKS |
|---|---|---|
| 位置 | fvevol.sys，卷栈上的过滤驱动，按扇区加解密，不认识文件 | dm-crypt target，在分区或 LV 之上 |
| 算法 | 默认 XTS-AES-128（Win10 1511 起，可以配成 256） | 默认 aes-xts-plain64 |
| 密钥层次 | FVEK（数据密钥）被 VMK 加密，VMK 再被一个或多个 **protector** 加密 | master key 被多个 keyslot 加密 |
| Protector / keyslot | TPM、TPM+PIN、TPM+启动 USB 密钥、48 位**恢复密码**、恢复密钥文件（.bek）、密码（数据盘）、AD 账户/组 SID（数据盘） | 口令、keyfile、`systemd-cryptenroll --tpm2-device`、FIDO2 |
| 元数据 | 卷内的 FVE 元数据块（多份冗余） | LUKS 头（分区开头） |
| 启动 | 引导管理器在未加密的 ESP 上，TPM 用 PCR（Secure Boot 状态等）**封存** VMK，测量值变了就要求恢复密钥 | `/boot` 或 UKI 不加密，initramfs 解锁 |

- **测量启动**是关键：固件、引导配置（比如 `bcdedit /debug on`，见 [20](20-tools-debugging.md)）、Secure Boot 策略一变，PCR 就对不上，开机时会要求输入恢复密钥。BIOS/固件升级前要先 `Suspend-BitLocker` 或 `manage-bde -protectors -disable C:`。暂停期间 VMK 用一个**明文的 clear key** 保护，数据仍然是加密的，但等于没有锁。TPM 与 Secure Boot 见 [安全](11-security.md)。
- 新盘可以选"仅加密已用空间"（设备加密默认就是这样），转换在后台在线进行（`manage-bde -status` 能看到进度）。家庭版没有完整的 BitLocker 管理界面，只有"设备加密"（Device Encryption）：硬件条件满足、登录 Microsoft 账户（或加入 Entra/AD）后自动开启，恢复密钥备份到账户里。恢复密钥也可以备份到 AD DS / Entra ID（这是备份，不是 protector）。
- 自加密硬盘（eDrive，把加密交给 SSD 硬件）：2018 年多款 SSD 的硬件加密曝出漏洞，2019 年的更新起 BitLocker 默认改为软件加密。
- WI7 Part 2 Ch.11 提到的 **encryption offload**：BitLocker 存在时，NTFS 可以把 EFS 的文件加密也交给 fvevol 去做（通过 IRP extension 传递文件偏移）。

```text
manage-bde -status
manage-bde -protectors -get C:        # show recovery password ID and value
manage-bde -on D: -RecoveryPassword -UsedSpaceOnly
manage-bde -unlock E: -RecoveryPassword <48-digit>
```

PowerShell：`Get-BitLockerVolume`、`Enable-BitLocker`、`Add-BitLockerKeyProtector`、`Backup-BitLockerKeyProtector`。**BitLocker To Go** 用于可移动盘。Linux 可以用 `dislocker` 或 cryptsetup 的 `bitlk` 支持（`cryptsetup open --type bitlk`）读取。

## VHD / VHDX 虚拟磁盘

| | VHD / VHDX | Linux |
|---|---|---|
| 驱动 | vhdmp.sys（虚拟磁盘微端口），把文件呈现为一块磁盘（BusType = `FileBackedVirtual`） | loop（只支持 raw）；qcow2/vhdx 用 `qemu-nbd` |
| 格式 | VHD：上限 2 TB；VHDX：上限 64 TB，元数据日志防断电损坏，支持 4K 逻辑扇区 | raw、qcow2 |
| 类型 | fixed、dynamic（按需增长）、differencing（父子链） | qcow2 backing file |
| 挂载 | 双击 / 磁盘管理"附加 VHD"、`Mount-DiskImage`、`Mount-VHD`（Hyper-V 模块）、`diskpart attach vdisk` | `losetup -fP`、`qemu-nbd -c` |
| API | `virtdisk.h`：`OpenVirtualDisk`、`AttachVirtualDisk`、`CreateVirtualDisk`、`GetVirtualDiskPhysicalPath` | `ioctl(LOOP_CONFIGURE)` |

```text
diskpart
  create vdisk file=C:\vm\data.vhdx maximum=20480 type=expandable
  select vdisk file=C:\vm\data.vhdx
  attach vdisk
  create partition primary
  format fs=ntfs quick
  assign letter=V
```

- 附加后 VHDX 就是一块真正的磁盘：有 `\\.\PhysicalDriveN`，走完整的 partmgr/volmgr/mountmgr 流程。所以 VHDX 里还能再开 BitLocker。ISO 用 `Mount-DiskImage` 挂成光驱。
- **Native boot**：Windows 可以直接从 VHDX 启动（BCD 指向 `vhd=` 设备）。
- Hyper-V 虚拟机、WSL2 的 `ext4.vhdx`、Windows 容器的 scratch 层都用 VHDX，Dev Drive 也常建在 VHDX 上（见 [虚拟化与容器](18-virtualization-containers.md)）。

## iSCSI、MPIO、TRIM

- **iSCSI initiator**：内置的 `MSiSCSI` 服务 + iscsi miniport。GUI 是 `iscsicpl.exe`，PowerShell 有 `New-IscsiTargetPortal`、`Connect-IscsiTarget -IsPersistent $true`，老命令行是 `iscsicli`。≈ open-iscsi 的 `iscsiadm`。Server 上还有 iSCSI Target Server 角色（≈ LIO/targetcli）。
- **MPIO**：mpio.sys + DSM（Device Specific Module，默认 msdsm.sys）把多条路径上看到的同一个 LUN 合并成一块盘，负责故障切换和负载均衡策略。`Enable-MSDSMAutomaticClaim -BusType iSCSI`、`mpclaim -s -d`。≈ dm-multipath + `multipath -ll`。
- **TRIM / UNMAP**：NTFS/ReFS 释放簇时会向下发 trim（存储栈内部是 `IOCTL_STORAGE_MANAGE_DATA_SET_ATTRIBUTES`，DSM 动作 `DeviceDsmAction_Trim`），port/miniport 再翻译成 ATA TRIM、SCSI UNMAP 或 NVMe Deallocate。精简配置的 Storage Spaces / VHDX / SAN 也靠它回收空间。

| | Windows | Linux |
|---|---|---|
| 在线 discard | 默认开启；`fsutil behavior query DisableDeleteNotify`（0 = 开启） | `mount -o discard` |
| 批量 trim | `Optimize-Volume -DriveLetter C -ReTrim`、`defrag C: /L`；"优化驱动器"计划任务每周跑一次 | `fstrim`、`fstrim.timer` |
| 整盘 discard | `diskpart clean`（对 SSD 会发 trim，细节以实测为准） | `blkdiscard` |

## 工具速查

| 目的 | Windows | Linux |
|---|---|---|
| 图形界面 | 磁盘管理 `diskmgmt.msc`；设置 → 系统 → 存储 → 磁盘和卷 | GParted、GNOME Disks |
| 交互式分区 | `diskpart`（`list disk`、`select disk 1`、`clean`、`convert gpt`、`create partition`、`format`、`assign`） | `fdisk`、`gdisk`、`parted` |
| 脚本化 | `Get-Disk`、`Initialize-Disk -PartitionStyle GPT`、`New-Partition`、`Format-Volume`、`Resize-Partition`、`Get-Volume` | `sfdisk`、`sgdisk`、`mkfs.*`、`resize2fs` |
| 物理盘信息与健康 | `Get-PhysicalDisk`（MediaType、BusType、HealthStatus）、`Get-StorageReliabilityCounter` | `lsblk -o +ROTA,TRAN`、`smartctl`、`nvme smart-log` |
| 文件系统信息 | `fsutil fsinfo ntfsinfo C:`、`fsutil fsinfo sectorinfo C:`、`fsutil fsinfo volumeinfo C:` | `dumpe2fs`、`xfs_info` |
| 检查修复 | `chkdsk C: /scan`（在线，借助 VSS 快照）、`/spotfix`、`/f`、`/r`；`Repair-Volume`；`fsutil dirty query C:` | `fsck`（通常要卸载）、`xfs_repair`、`btrfs scrub` |
| 性能 | `diskspd`、`Get-Counter '\PhysicalDisk(*)\Avg. Disk sec/Read'`、WPR 的 DiskIO | `fio`、`iostat -x` |

NTFS 有**自愈**机制（Vista 起）：在线检测到元数据损坏时，在后台修复单个文件记录，修不了的问题记录下来（`fsutil repair enumerate C: $Corrupt`、`chkdsk /scan` 可查看；`fsutil repair query C:` 只看自愈开关），等下次 `chkdsk /spotfix` 时离线处理。Windows 8 起的 chkdsk 拆成"在线扫描 + 短暂离线修复"两段，大卷的停机时间从小时级降到秒级。Linux 的 fsck 大多要求卸载，xfs/btrfs 则更依赖日志和在线 scrub。

## 用户态直接访问磁盘：DeviceIoControl

`\\.\PhysicalDrive0` ≈ `/dev/sda`，`IOCTL_DISK_*` / `IOCTL_STORAGE_*` ≈ `BLKGETSIZE64`、`BLKSSZGET`、`HDIO_GETGEO` 加上 sysfs 里的那些属性。查询类 IOCTL 大多定义为 `FILE_ANY_ACCESS`，所以 `dwDesiredAccess = 0` 打开就够了，**不需要管理员权限**；读写原始扇区则需要管理员和 `GENERIC_READ/WRITE`。

```c
#include <windows.h>
#include <winioctl.h>
#include <stdio.h>
#include <stdlib.h>

int wmain(void)
{
    /* Access 0: enough for query IOCTLs, no admin needed. */
    HANDLE h = CreateFileW(L"\\\\.\\PhysicalDrive0", 0,
                           FILE_SHARE_READ | FILE_SHARE_WRITE, NULL, OPEN_EXISTING, 0, NULL);
    if (h == INVALID_HANDLE_VALUE) { printf("open failed: %lu\n", GetLastError()); return 1; }

    /* 1. Storage device descriptor: first ask for the header to learn the full size. */
    STORAGE_PROPERTY_QUERY q = { 0 };
    q.PropertyId = StorageDeviceProperty;
    q.QueryType  = PropertyStandardQuery;
    STORAGE_DESCRIPTOR_HEADER hdr = { 0 };
    DWORD ret;
    if (DeviceIoControl(h, IOCTL_STORAGE_QUERY_PROPERTY, &q, sizeof q,
                        &hdr, sizeof hdr, &ret, NULL) && hdr.Size >= sizeof(STORAGE_DEVICE_DESCRIPTOR)) {
        STORAGE_DEVICE_DESCRIPTOR *d = malloc(hdr.Size);
        if (d && DeviceIoControl(h, IOCTL_STORAGE_QUERY_PROPERTY, &q, sizeof q,
                                 d, hdr.Size, &ret, NULL)) {
            const char *base = (const char *)d;   /* offsets are relative to the descriptor; 0 = absent */
            printf("vendor : %s\n", d->VendorIdOffset  ? base + d->VendorIdOffset  : "");
            printf("product: %s\n", d->ProductIdOffset ? base + d->ProductIdOffset : "");
            printf("bus    : %d  (BusTypeNvme=%d, BusTypeSata=%d)  removable=%d\n",
                   d->BusType, BusTypeNvme, BusTypeSata, d->RemovableMedia);
        }
        free(d);
    }

    /* 2. Rotational or not (like /sys/block/sda/queue/rotational). */
    q.PropertyId = StorageDeviceSeekPenaltyProperty;
    DEVICE_SEEK_PENALTY_DESCRIPTOR sp = { 0 };
    if (DeviceIoControl(h, IOCTL_STORAGE_QUERY_PROPERTY, &q, sizeof q, &sp, sizeof sp, &ret, NULL))
        printf("seek penalty (HDD): %d\n", sp.IncursSeekPenalty);

    /* 3. Size and sector size (like BLKGETSIZE64 + BLKSSZGET). */
    DISK_GEOMETRY_EX g;
    if (DeviceIoControl(h, IOCTL_DISK_GET_DRIVE_GEOMETRY_EX, NULL, 0, &g, sizeof g, &ret, NULL))
        printf("size   : %lld bytes, %lu bytes/sector\n",
               g.DiskSize.QuadPart, g.Geometry.BytesPerSector);

    CloseHandle(h);
    return 0;
}
```

其他常用控制码：

| IOCTL | 作用 | Linux |
|---|---|---|
| `IOCTL_DISK_GET_DRIVE_LAYOUT_EX` | 分区表（`DRIVE_LAYOUT_INFORMATION_EX`，MBR/GPT 统一） | 读 `/sys/block/sda/sda*`、`BLKPG` |
| `IOCTL_DISK_GET_LENGTH_INFO` | 磁盘或卷的字节长度 | `BLKGETSIZE64` |
| `IOCTL_STORAGE_GET_DEVICE_NUMBER` | 设备号与分区号（卷句柄上可以用来反查它在哪块盘） | `major:minor` |
| `IOCTL_VOLUME_GET_VOLUME_DISK_EXTENTS` | 卷 → (盘号, 偏移, 长度) 列表；跨盘卷会返回多段 | `dmsetup table` |
| `IOCTL_STORAGE_QUERY_PROPERTY` + `StorageAccessAlignmentProperty` | 逻辑/物理扇区大小（512e 检测，见 [07](07-io.md#deviceiocontrol--ioctl)） | `BLKPBSZGET` |
| `IOCTL_STORAGE_QUERY_PROPERTY` + `StorageDeviceProtocolSpecificProperty` | NVMe Identify / SMART 日志页透传 | `nvme id-ctrl`、`NVME_IOCTL_ADMIN_CMD` |
| `IOCTL_SCSI_PASS_THROUGH_DIRECT` | 发原始 SCSI CDB | `SG_IO` |

写原始扇区的限制：从 Vista 起，如果某段扇区属于一个**已挂载文件系统的卷**，直接写 `\\.\PhysicalDriveN` 的这段会被拒绝（防 bootkit/误操作）。要先锁定并卸载卷（`FSCTL_LOCK_VOLUME` / `FSCTL_DISMOUNT_VOLUME`），或者让磁盘离线。具体例外规则以官方文档为准。工具 `dd for Windows`、Rufus、`Win32DiskImager` 都按这个流程操作。

## 速查：Linux → Windows

| Linux | Windows |
|---|---|
| `/dev/sda`、`/dev/nvme0n1` | `\\.\PhysicalDrive0` |
| `/dev/sda1` | `\Device\HarddiskVolumeN`（Win32 用 `\\.\C:` 或 `\\?\Volume{GUID}`） |
| `lsblk` / `blkid` | `Get-Disk`、`Get-Partition`、`Get-Volume`、`mountvol` |
| `mount` / `umount` | 自动挂载 + 盘符；`mountvol`、`fsutil volume dismount` |
| `/etc/fstab` | `HKLM\SYSTEM\MountedDevices` |
| `parted` / `gdisk` / `mkfs` | `diskpart`、`New-Partition`、`Format-Volume` |
| mq-deadline / bfq / cgroup io | 无；只有 I/O 优先级提示 |
| md / LVM | 动态盘（弃用）/ Storage Spaces |
| LVM snapshot / `fsfreeze` | VSS（writer 协调 + volsnap COW） |
| dm-crypt / LUKS / `cryptsetup` | BitLocker / `manage-bde` |
| `losetup` / `qemu-nbd` | `Mount-DiskImage` / `diskpart attach vdisk` |
| `iscsiadm` / `multipath` | `Connect-IscsiTarget` / MPIO + `mpclaim` |
| `fstrim` | `Optimize-Volume -ReTrim` |
| `fsck` | `chkdsk` / `Repair-Volume` |
| `smartctl` | `Get-StorageReliabilityCounter`、IOCTL 透传 |

## 延伸阅读

- Windows Internals 7th Part 1, Ch.6 I/O system（驱动类型：class/port/miniport；设备栈与 `!irp` 实验中的卷/磁盘栈；I/O 优先级在 classpnp 和 port 驱动里的实现；PnP 与驱动加载）
- Windows Internals 7th Part 2, Ch.11 Caching and file systems（本地 FSD、VPB 与挂载、file system recognizer；BitLocker encryption offload 与 IRP extension；volsnap 的 IRP 拆分；DAX/PM 卷与存储栈对比图；Storage Spaces 内部结构、slab、分层与缓存）
- Windows Internals 7th Part 2, Ch.9 Virtualization technologies（Hyper-V 存储虚拟化、VHDX、vhdmp）
- Windows 10 System Programming Part 1, Ch.11 File and Device I/O（`CreateFile` 打开设备、`DeviceIoControl`）
- Microsoft Learn：Storage Spaces / Storage Spaces Direct 概述；Volume Shadow Copy Service（requestor/writer/provider）；BitLocker 概述与 `manage-bde` 参考；`virtdisk.h` 参考；`winioctl.h`（`IOCTL_STORAGE_QUERY_PROPERTY`）
- Linux 对照：内核文档 `Documentation/block/`（blk-mq、调度器）、`Documentation/admin-guide/device-mapper/`、cryptsetup/LUKS2 规范
