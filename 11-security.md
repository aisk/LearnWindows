# 11 安全模型

Linux 的安全模型核心是 "cred 里的 uid/gid + inode 的 rwx 位 + capabilities + LSM"。Windows 则是一个统一的对象安全模型：**每个线程带一个 token，每个可保护对象带一个 security descriptor，内核里的 Security Reference Monitor (SRM) 在打开 handle 时比对二者**。

## 总体结构：谁参与安全

| 组件 | 位置 | 作用 | Linux 近似 |
|---|---|---|---|
| Security Reference Monitor (SRM) | ntoskrnl (`Se*` 函数) | 访问检查、特权检查、生成审计 | `security/` 下的 DAC 检查 + `capable()` + LSM hooks |
| LSASS (`lsass.exe`) | 用户态，SYSTEM | 认证、本地安全策略、生成 token、管理 logon session | `sshd`/`login` + PAM + `/etc/shadow` 访问者 |
| LSAISO (`LsaIso.exe`) | VTL1 (IUM) | Credential Guard：隔离保存凭据秘密 | 无直接对应 |
| SAM 数据库 | 注册表 `HKLM\SAM` | 本地账户与密码 hash | `/etc/passwd` + `/etc/shadow` |
| AD (Active Directory) | 域控制器 | 域账户、组、Kerberos KDC | LDAP + Kerberos (FreeIPA/sssd) |
| Winlogon / LogonUI | 用户态 | 交互式登录、SAS (Ctrl+Alt+Del) | getty/login、display manager |
| Event Log 服务 | 用户态 | 写 Security 日志 | auditd |

关键差异先说在前面：

- **文件这一点两者相同**：Linux 在 `open` 时检查一次，之后 `chmod` 不影响已打开的 fd。**但 Windows 把它推广到所有对象**：只在打开 handle 时做一次访问检查，结果是一个 granted access mask，存进 handle table 项（见 [对象与句柄](03-objects-handles-registry.md)）；之后 `ReadFile`/`WriteFile`/`SetEvent`/`TerminateProcess` 等只比对 handle 的 access mask，不再看 ACL。Linux 里 `kill`、`ptrace` 这类针对进程的操作则是每次调用时现场检查。
- **Windows 的安全模型覆盖所有命名/可共享内核对象**：文件、注册表键、进程、线程、事件、section、job、服务、窗口站/桌面……都有 security descriptor。Linux 里进程间的 "访问" 是靠 ptrace 规则、signal 规则、各自 ad-hoc 地检查。
- 没有 "uid 0 绕过一切" 的概念。管理员也是靠特权（privilege）和 ACL 里写了 Administrators 组才能干事；SYSTEM 也会被 ACL 拒绝（例如 protected process、TrustedInstaller 拥有的文件）。

## Access Token vs `struct cred`

Token 是一个内核对象（`TOKEN`，类型对象名 `Token`），可以有 handle、可以被复制、可以传给别的进程。它包含：

- User SID（谁）
- Group SIDs（属于哪些组，每个带属性：`SE_GROUP_ENABLED`、`SE_GROUP_USE_FOR_DENY_ONLY`、`SE_GROUP_INTEGRITY`、`SE_GROUP_LOGON_ID` 等）
- Privileges 列表（每个可 enabled/disabled）
- Owner SID 默认值、Primary group、默认 DACL（新建对象没给 SD 时用）
- Integrity level（mandatory label）与 mandatory policy
- Logon session ID（LUID）、Token 类型（primary / impersonation）、impersonation level
- Restricted SIDs、AppContainer SID 与 capabilities、session ID、elevation 信息、linked token

| 概念 | Linux | Windows |
|---|---|---|
| 进程身份 | `task->cred`（real/effective/saved/fs uid/gid、supplementary groups、caps、LSM blob） | 进程的 primary token |
| 线程临时换身份 | `setfsuid()`、或者线程级 `setresuid`（glibc 会同步到所有线程） | 线程的 impersonation token（每个线程独立） |
| 身份共享 | cred 是 COW 引用计数结构，不能直接传给别的进程 | token 是对象，可 `DuplicateTokenEx` 后用 `CreateProcessAsUser` 起进程 |
| 改变身份 | `setuid()` 等需要 `CAP_SETUID` | 不能 "改" token 的 user SID；只能拿一个新 token（`LogonUser`、S4U、复制他人 token 需相应权限） |
| 登录会话 | 无内核概念（有 audit loginuid/sessionid、systemd-logind） | Logon session（LUID），token 引用它；网络驱动器映射、凭据缓存挂在 logon session 上 |

**Primary token vs Impersonation token**：进程有一个 primary token；线程默认用进程的 token，但可以临时挂一个 impersonation token（服务器线程代表客户端干活）。Impersonation token 有四个级别：`SecurityAnonymous`、`SecurityIdentification`（只能查询身份，不能拿去访问对象）、`SecurityImpersonation`（本机可用）、`SecurityDelegation`（可转发到远程，Kerberos 委派）。

```c
// Query current process token: user, elevation, integrity level.
HANDLE hTok;
OpenProcessToken(GetCurrentProcess(), TOKEN_QUERY, &hTok);

TOKEN_ELEVATION elev; DWORD len;
GetTokenInformation(hTok, TokenElevation, &elev, sizeof(elev), &len);

ULONG_PTR buf[16];  // pointer-aligned buffer for TOKEN_MANDATORY_LABEL + SID
GetTokenInformation(hTok, TokenIntegrityLevel, buf, sizeof(buf), &len);
PTOKEN_MANDATORY_LABEL tml = (PTOKEN_MANDATORY_LABEL)buf;
DWORD rid = *GetSidSubAuthority(tml->Label.Sid,
                *GetSidSubAuthorityCount(tml->Label.Sid) - 1);
// rid: 0x1000 low, 0x2000 medium, 0x3000 high, 0x4000 system
printf("elevated=%lu il=0x%lx\n", elev.TokenIsElevated, rid);
CloseHandle(hTok);
```

观察工具：`whoami /all`（用户、组及属性、特权、integrity level）；Process Explorer → 进程属性 → Security 页（组、特权、integrity、虚拟化状态）；WinDbg `!token`、`dt nt!_TOKEN`、`!process 0 1` 中的 Token 字段。

## SID vs uid/gid

SID（Security Identifier）是变长结构：`S-1-<IdentifierAuthority>-<SubAuthority1>-...-<RID>`。

- 本地/域账户：`S-1-5-21-<机器或域的三段随机数>-<RID>`。RID 500 = Administrator，501 = Guest，普通用户从 1000 起（和 Linux uid 从 1000 起巧合地相似）。
- **SID 设计上全局（跨机器/域）唯一**（克隆系统镜像可能导致机器 SID 重复，但域账户 SID 由域分配，不受影响），而 uid 只在一台机器（或一个 NSS 域）内有意义。所以 Windows 没有 "两台机器 uid 不一致导致 NFS 权限错乱" 这类问题，但也意味着 "用户名相同 ≠ 同一用户"。
- **用户和组在同一个 SID 命名空间里**，ACE 里放用户还是组没有区别；Linux 的 uid 与 gid 是两套命名空间。

常用 well-known SID：

| SID | 名称 | 说明 | SDDL 缩写 |
|---|---|---|---|
| `S-1-1-0` | Everyone | 所有人（默认不含匿名） | `WD` |
| `S-1-5-18` | LOCAL SYSTEM | 内核和核心服务的身份 | `SY` |
| `S-1-5-19` / `S-1-5-20` | LOCAL SERVICE / NETWORK SERVICE | 低权限服务账户 | `LS` / `NS` |
| `S-1-5-32-544` | BUILTIN\Administrators | 本地管理员组 | `BA` |
| `S-1-5-32-545` | BUILTIN\Users | 本地用户组 | `BU` |
| `S-1-5-11` | Authenticated Users | 所有已认证用户 | `AU` |
| `S-1-5-4` / `S-1-5-2` | INTERACTIVE / NETWORK | 登录类型派生的组 | `IU` / `NU` |
| `S-1-3-0` / `S-1-3-4` | CREATOR OWNER / OWNER RIGHTS | 继承占位 / 限制所有者隐式权限 | `CO` / `OW` |
| `S-1-5-5-X-Y` | Logon SID | 每个 logon session 唯一，用于保护窗口站/桌面 | — |
| `S-1-5-80-<hash>` | NT SERVICE\\<name> | 服务 SID，由服务名哈希得到 | — |
| `S-1-15-2-...` | AppContainer SID | 每个包一个 | — |
| `S-1-16-<rid>` | Mandatory Label | Integrity level | `LW`/`ME`/`HI`/`SI` |

`TrustedInstaller` 是服务 SID `NT SERVICE\TrustedInstaller`（`S-1-5-80-956008885-...`），系统文件的 owner 通常就是它，所以连 Administrators 默认也只有读/执行。

## Security Descriptor 与 ACL

Security descriptor (SD) 包含：

- **Owner SID**：所有者，隐式拥有 `READ_CONTROL | WRITE_DAC`（可以改 DACL，即使 DACL 不给它任何权限）。可以用 `OWNER RIGHTS` ACE 覆盖这一隐式权限。
- **Group SID**：主组，仅为 POSIX 子系统兼容，基本无用。
- **DACL**（Discretionary ACL）：决定谁能做什么。
- **SACL**（System ACL）：审计 ACE（成功/失败时写审计日志）、mandatory label ACE、resource attribute、scoped policy ID。读写 SACL 需要 `ACCESS_SYSTEM_SECURITY`，进而需要 `SeSecurityPrivilege`。
- Control flags：`SE_DACL_PRESENT`、`SE_DACL_PROTECTED`（阻断继承）、`SE_SELF_RELATIVE` 等。

注意两个经典坑：

- **NULL DACL**（`SE_DACL_PRESENT` 但 DACL 指针为 NULL）= 所有人完全访问。
- **空 DACL**（存在但没有 ACE）= 所有人都被拒（owner 仍可改 DACL）。

### ACE

| ACE 类型 | 作用 |
|---|---|
| `ACCESS_ALLOWED_ACE` / `ACCESS_DENIED_ACE` | 基本允许/拒绝 |
| `*_OBJECT_ACE` | 带对象类型 GUID（AD 用，针对属性/子对象类） |
| `*_CALLBACK_ACE` | 条件表达式（Dynamic Access Control, claims） |
| `SYSTEM_AUDIT_ACE` | SACL 中的审计 |
| `SYSTEM_MANDATORY_LABEL_ACE` | SACL 中的 integrity label |
| `SYSTEM_PROCESS_TRUST_LABEL_ACE` | 保护进程的 trust label |

每个 ACE = 类型 + 继承标志 + access mask + SID。继承标志：`OBJECT_INHERIT_ACE`（OI，文件继承）、`CONTAINER_INHERIT_ACE`（CI，子目录继承）、`INHERIT_ONLY_ACE`（IO，本对象不生效）、`NO_PROPAGATE_INHERIT_ACE`（NP，只传一层）、`INHERITED_ACE`（ID，标记来自继承）。

**规范顺序（canonical order）**：显式 deny → 显式 allow → 继承的 deny → 继承的 allow（继承来的按 "离得近的父目录先" 排）。GUI 和 `SetEntriesInAcl` 会按这个顺序写，但内核不强制 —— 手工构造的非规范 ACL 也会被按实际顺序执行。

**继承是静态的**：创建文件时把父目录可继承 ACE 复制进新对象的 SD（标为 `INHERITED_ACE`）。修改父目录 ACL 时，是**用户态工具**（Explorer、`icacls`、`SetNamedSecurityInfo`）遍历整棵子树重写子对象的 ACL，不是内核动态计算。所以大目录树改权限会很慢，且中途失败会留下不一致状态。Linux POSIX ACL 的 default ACL 也是创建时复制，这点相同。

### Access mask：generic / standard / specific

32 位 access mask 分层：

| 位 | 类别 | 例子 |
|---|---|---|
| 0–15 | Specific rights（对象类型相关） | 文件：`FILE_READ_DATA` (1)、`FILE_WRITE_DATA` (2)、`FILE_APPEND_DATA` (4)、`FILE_EXECUTE` (0x20)…；进程：`PROCESS_VM_READ`、`PROCESS_TERMINATE`… |
| 16–20 | Standard rights | `DELETE`、`READ_CONTROL`、`WRITE_DAC`、`WRITE_OWNER`、`SYNCHRONIZE` |
| 24 | `ACCESS_SYSTEM_SECURITY` | 访问 SACL |
| 25 | `MAXIMUM_ALLOWED` | "给我能给的最大权限" |
| 28–31 | Generic rights | `GENERIC_READ/WRITE/EXECUTE/ALL` |

Generic rights 通过每种对象类型的 `GENERIC_MAPPING` 映射到具体位，例如文件的 `GENERIC_READ` → `FILE_GENERIC_READ` (`0x120089` = `READ_CONTROL|SYNCHRONIZE|FILE_READ_DATA|FILE_READ_EA|FILE_READ_ATTRIBUTES`)。

和 rwx 的区别：Windows 的文件权限粒度细得多（读数据 vs 读属性 vs 读扩展属性 vs 读 ACL 分开；写数据 vs 追加分开；删除是**文件自身**的 `DELETE` 权限或**父目录**的 `FILE_DELETE_CHILD`，而 Linux 删除只看父目录的 w+x）。目录的 "x" 对应 `FILE_TRAVERSE`，但 Windows 默认给所有用户 `SeChangeNotifyPrivilege`（"Bypass traverse checking"），**路径中间目录的遍历权限实际上不检查**。

### 访问检查算法（`SeAccessCheck` 简化版）

1. **Mandatory integrity check**：比较 token 的 integrity level 和对象的 mandatory label（见后文）。不满足的写/读/执行位直接剔除。
2. **特权快捷通道**：请求 `ACCESS_SYSTEM_SECURITY` 需要 `SeSecurityPrivilege`；请求 `WRITE_OWNER` 时有 `SeTakeOwnershipPrivilege` 直接给予；以 backup/restore 语义打开文件（`FILE_FLAG_BACKUP_SEMANTICS`）且有 `SeBackupPrivilege`/`SeRestorePrivilege` 时给予读/写。
3. DACL 为 NULL → 授予全部；owner → 隐式授予 `READ_CONTROL|WRITE_DAC`（除非有 OWNER RIGHTS ACE）。
4. **按顺序遍历 DACL ACE**：跳过 inherit-only ACE；ACE 的 SID 与 token 的 user 或某个**enabled**组匹配时：deny ACE 若命中任何尚未授予的请求位 → 立即拒绝；allow ACE → 把对应位加入 granted。所有请求位都已授予 → 提前成功。deny-only 组只匹配 deny ACE。
5. 遍历完仍有未授予的位 → `ACCESS_DENIED`。
6. 如果 token 是 **restricted token**（有 restricting SIDs），用 restricting SIDs 再做一遍，结果取交集。AppContainer token 也是类似的二次检查（包 SID + capability SIDs）。

```mermaid
flowchart TB
    A["OpenXxx / NtCreateFile<br/>desired access"] --> B["Mandatory integrity check<br/>剔除违反 IL 策略的位"]
    B --> C["特权快捷通道<br/>SeTakeOwnership / SeSecurity 等"]
    C --> D{"DACL 为 NULL?"}
    D -->|"是"| G["授予全部"]
    D -->|"否"| E["按顺序扫描 ACE<br/>deny 命中即拒绝, allow 累积"]
    E --> F{"所有请求位已授予?"}
    F -->|"否"| X["ACCESS_DENIED"]
    F -->|"是"| H{"restricted / AppContainer token?"}
    H -->|"是"| I["用 restricting SIDs 或包 SID 再扫一遍<br/>结果取交集"]
    H -->|"否"| J["granted access 写入 handle 表项"]
    I --> J
    G --> J
```

`MAXIMUM_ALLOWED` 时不提前停止，遍历整个 DACL 累积所有可授予位（deny 只剔除尚未授予的位）。

和 Linux 的对比：Linux 是 "owner/group/other 选**一个**类别再看 rwx"（POSIX ACL 是 owner → named user → group 类取并集 → other，再受 mask 限制）；Windows 是**有序扫描、多组累积、deny 可在任意位置**。

### SDDL

SDDL 是 SD 的文本序列化，到处可见（`sc sdshow`、`icacls /save`、`Get-Acl | % Sddl`、`ConvertStringSecurityDescriptorToSecurityDescriptorW`）。

```
O:BAG:SYD:PAI(D;;WD;;;S-1-5-21-1-2-3-1001)(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)(A;OICI;0x1200a9;;;BU)S:(ML;OICI;NW;;;LW)
```

拆开读：

- `O:BA` owner = Administrators；`G:SY` group = SYSTEM
- `D:PAI` DACL，flags：`P` = protected（不从父继承），`AI` = auto-inherited
- `(A;OICI;FA;;;SY)` Allow，对象+容器继承，`FILE_ALL_ACCESS`，给 SYSTEM
- `(A;OICI;0x1200a9;;;BU)` Allow，读+执行（`FILE_GENERIC_READ|FILE_GENERIC_EXECUTE`），给 Users
- `(D;;WD;;;S-1-5-21-...-1001)` Deny 某个用户 `WRITE_DAC`（rights 位置的 `WD` 是 `WRITE_DAC`，SID 位置的 `WD` 才是 Everyone；显式 deny 按规范顺序放在最前）
- `S:(ML;OICI;NW;;;LW)` SACL 中的 mandatory label：Low integrity，策略 No-Write-Up

ACE 格式：`(type;flags;rights;object_guid;inherit_object_guid;sid)`（条件 ACE 等还可带额外字段）。

```c
// Create a directory with an explicit SD from SDDL.
#include <sddl.h>
PSECURITY_DESCRIPTOR sd;
if (ConvertStringSecurityDescriptorToSecurityDescriptorW(
        L"D:P(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)(A;OICI;0x1200a9;;;AU)",
        SDDL_REVISION_1, &sd, NULL)) {
    SECURITY_ATTRIBUTES sa = { sizeof(sa), sd, FALSE };
    CreateDirectoryW(L"C:\\data\\locked", &sa);
    LocalFree(sd);
}
```

### 对照：rwx + POSIX ACL vs Windows DACL

| 维度 | Linux | Windows |
|---|---|---|
| 主体 | uid、gid（两套命名空间） | SID（用户/组统一） |
| 默认模型 | 9 位 mode + 可选 POSIX ACL | 总是 ACL |
| deny | 无（只能通过 "other 无权限而 group 有" 之类的技巧） | 一等公民，位置敏感 |
| 权限粒度 | r/w/x | 十几种文件特定位 + 标准位 |
| 删除 | 父目录 w+x（及 sticky） | 对象 `DELETE` 或父目录 `FILE_DELETE_CHILD` |
| 继承 | 目录 default ACL、setgid 目录 | OI/CI/IO/NP 标志 + 自动继承，静态复制 |
| 所有者特权 | 可 chmod | 隐式 `READ_CONTROL \| WRITE_DAC` |
| 审计 | auditd 规则（独立于文件） | 写在对象 SACL 里 |
| 适用范围 | 文件系统为主 | 所有内核对象、服务、注册表、AD 对象 |

工具：`icacls path`（查看/修改，`/grant`、`/deny`、`/inheritance:r`、`/setintegritylevel`、`/save`/`/restore`）；PowerShell `Get-Acl path | Format-List`、`(Get-Acl path).Sddl`、`Set-Acl`；Sysinternals **AccessChk**（`accesschk -s -w Users C:\Windows` 找可写目录，`accesschk -p <pid>` 看进程对象权限，`accesschk -c *` 看服务，`accesschk -k hklm\software`）；`sc sdshow <svc>`；WinDbg `!sd`、`!acl`。

## Privileges vs Linux Capabilities

特权是 token 里的一个 LUID 列表，**和对象无关的系统级操作**授权。大多数特权在 token 中存在但默认 **disabled**，用前要 `AdjustTokenPrivileges` 打开（这是防止误用的保险丝，不是安全边界：存在就能自己打开）。

| Privilege | 作用 | Linux 近似 |
|---|---|---|
| `SeDebugPrivilege` | 打开任意进程/线程（绕过其 DACL，但不绕过 protected process） | `CAP_SYS_PTRACE` |
| `SeBackupPrivilege` / `SeRestorePrivilege` | 绕过 ACL 读/写任何文件 | `CAP_DAC_READ_SEARCH` / `CAP_DAC_OVERRIDE`（+`CAP_CHOWN`） |
| `SeTakeOwnershipPrivilege` | 取得任何对象所有权 | `CAP_CHOWN`/`CAP_FOWNER` |
| `SeLoadDriverPrivilege` | 加载/卸载驱动 | `CAP_SYS_MODULE` |
| `SeImpersonatePrivilege` | 模拟拿到的 token（服务账户默认有） | 无直接对应 |
| `SeAssignPrimaryTokenPrivilege` | 给新进程指定 primary token | 部分 `CAP_SETUID` |
| `SeTcbPrivilege` | "Act as part of the OS"，几乎等同 SYSTEM | 接近 root |
| `SeCreateTokenPrivilege` | 凭空造 token | 无 |
| `SeSecurityPrivilege` | 管理审计和 SACL | `CAP_AUDIT_CONTROL` |
| `SeShutdownPrivilege` | 关机 | `CAP_SYS_BOOT` |
| `SeIncreaseBasePriorityPrivilege` | 提高调度优先级 | `CAP_SYS_NICE` |
| `SeLockMemoryPrivilege` | AWE 锁定物理页、大页（`VirtualLock` 不需要它） | `CAP_IPC_LOCK` |
| `SeManageVolumePrivilege` | 卷维护，`SetFileValidData` | 部分 `CAP_SYS_ADMIN` |
| `SeChangeNotifyPrivilege` | 绕过遍历检查（所有人都有，默认 enabled） | — |

```c
BOOL EnablePrivilege(LPCWSTR name) {
    HANDLE hTok;
    if (!OpenProcessToken(GetCurrentProcess(),
                          TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY, &hTok))
        return FALSE;
    TOKEN_PRIVILEGES tp = { 1 };
    tp.Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;
    // AdjustTokenPrivileges returns TRUE even if the privilege is absent
    // from the token; then GetLastError() == ERROR_NOT_ALL_ASSIGNED.
    BOOL ok = LookupPrivilegeValueW(NULL, name, &tp.Privileges[0].Luid)
           && AdjustTokenPrivileges(hTok, FALSE, &tp, sizeof(tp), NULL, NULL)
           && GetLastError() == ERROR_SUCCESS;
    CloseHandle(hTok);
    return ok;
}
// EnablePrivilege(SE_DEBUG_NAME);
```

差异：Linux 的 capability 有 permitted/effective/inheritable/bounding/ambient 五个集合，exec 时按规则变换；Windows 的特权跟随 token，子进程默认继承父进程 token 的副本（包括 enabled 状态），没有 exec 时的变换规则。特权由本地安全策略（"User Rights Assignment"，`secpol.msc`）分配给账户/组，在登录生成 token 时一次性放进去 —— 改策略后需要重新登录。

很多特权等价于 "能拿到 SYSTEM"（Debug、TCB、CreateToken、LoadDriver、Restore、TakeOwnership、Impersonate 在某些条件下），这在安全社区被称为 "god privileges"。Linux 的 `CAP_SYS_ADMIN` 也是同理。

## Administrators vs SYSTEM vs root

| | root (uid 0) | Administrators 组成员 | LOCAL SYSTEM |
|---|---|---|---|
| 本质 | 内核里大量 `uid == 0`/`capable()` 短路 | 普通用户 + 组 SID `BA` + 一组特权 | 独立账户 `S-1-5-18`，token 含几乎所有特权 |
| 绕过文件权限 | 是（`CAP_DAC_OVERRIDE`） | 否，只有 ACL 给了 BA 才行（可用 Backup/TakeOwnership 特权绕过） | 否，同样看 ACL（只是大多数 ACL 给了 SY） |
| UAC 影响 | 无 | 默认拿过滤后的 token | 无 |
| 网络身份 | — | 用户自己的凭据 | 机器账户 `DOMAIN\MACHINE$` |
| 能否被拒 | 很难（除 LSM） | 能 | 能（protected process、TrustedInstaller 的文件需要先夺取所有权） |

此外还有 `TrustedInstaller`（Windows Modules Installer 服务的服务 SID）拥有系统文件；以及 Protected Process Light 的签名者层级，这些都在 SYSTEM 之上增加了限制。

## UAC：split token 与提升

Administrators 组的用户交互登录时，LSASS 生成**两个 linked token**：

- **Filtered token**（默认）：Administrators 组被标成 deny-only，除少数（`SeChangeNotify`、`SeShutdown`、`SeUndock`、`SeIncreaseWorkingSet`、`SeTimeZone`）外的特权被移除，integrity = Medium。Explorer 及其启动的进程都用它。
- **Elevated token**：完整组与特权，integrity = High。

提升流程：`ShellExecuteEx` 使用 `runas` verb 或 manifest 里 `requestedExecutionLevel level="requireAdministrator"` → Application Information 服务（Appinfo）→ 在 secure desktop 上显示 consent.exe → 用 linked token 以 `CreateProcessAsUser` 创建进程并把父进程改回调用者。**`CreateProcess` 本身不会触发提升**，遇到 requireAdministrator 的 exe 返回 `ERROR_ELEVATION_REQUIRED`。

```mermaid
sequenceDiagram
    participant E as Explorer filtered token
    participant A as Appinfo service
    participant C as consent.exe secure desktop
    participant L as LSASS
    participant P as New elevated process
    E->>A: ShellExecuteEx runas or requireAdministrator
    A->>L: fetch linked elevated token
    A->>C: show consent or credential prompt
    C-->>A: user approves
    A->>P: CreateProcessAsUser with elevated token
    A-->>E: parent set to caller, return handle
```

和 `sudo` 的区别：

- sudo 是 setuid 程序，凭配置文件授予 root；UAC 只是在**同一个用户的两个 token** 之间切换，"提升后" 依然是这个用户，不是 SYSTEM。
- UAC 官方定位**不是安全边界**（默认设置下有大量 auto-elevate 的 Windows 二进制，UAC bypass 不算漏洞）。真正的边界是 "标准用户 vs 管理员"。Windows 11 引入 **Administrator Protection**（用一个隐藏的系统管理影子账户来做提升，替代 linked token）以补强这一点 —— 截至写作时它仍在推广中，细节以官方文档为准。
- 还有 **UAC 虚拟化**：对没有 manifest 的老 32 位程序，写 `Program Files`、`HKLM\Software` 被重定向到用户的 VirtualStore。

查看：`whoami /groups` 看 `Mandatory Label\Medium Mandatory Level` 和 BA 组是否 "Group used for deny only"；Process Explorer 的 "Elevated" 列；`GetTokenInformation(TokenElevationType)` 返回 Default/Full/Limited；`TokenLinkedToken` 拿另一半。

## Integrity Levels 与 Mandatory Label

Mandatory Integrity Control (MIC) 是叠加在 DACL 之上的强制访问控制：

| Level | SID | 典型主体 |
|---|---|---|
| Untrusted | `S-1-16-0` | Anonymous |
| Low | `S-1-16-4096` | 旧版 IE Protected Mode、AppContainer（AppContainer 总是 Low） |
| Medium | `S-1-16-8192` | 普通用户进程（UAC 过滤后） |
| Medium Plus | `S-1-16-8448` | 少见（具体使用者以官方文档为准） |
| High | `S-1-16-12288` | 提升后的管理员进程 |
| System | `S-1-16-16384` | 服务、SYSTEM 进程 |
| Protected | `S-1-16-20480` | 保留，实际很少见 |

- 对象的 label 存于 SACL 的 `SYSTEM_MANDATORY_LABEL_ACE`；**没有 label 的对象视为 Medium + No-Write-Up**。
- 策略位：`NO_WRITE_UP`（默认，低 IL 不能写高 IL 对象）、`NO_READ_UP`、`NO_EXECUTE_UP`。进程对象默认带 No-Read-Up，所以 Low 进程不能 `OpenProcess(PROCESS_VM_READ)` 一个 Medium 进程。
- Token 的 mandatory policy：`TOKEN_MANDATORY_POLICY_NO_WRITE_UP`、`NEW_PROCESS_MIN`（子进程 IL 取父进程 IL 与 exe 文件 label 的较小者）。
- 设置：`icacls file /setintegritylevel low`。Low IL 进程可写的位置约定为 `%USERPROFILE%\AppData\LocalLow`。
- 窗口消息也受 IL 约束：**UIPI**（User Interface Privilege Isolation）阻止低 IL 进程向高 IL 窗口发送大多数消息、注入钩子（见 [GUI 子系统](15-gui-win32k.md)）。

和 SELinux 比：MIC 只有一个有序维度、规则固定（Biba 模型的简化版），没有类型/域/策略语言；更接近于 "一个非常小的 Biba MLS"。SELinux/AppArmor 的可编程策略在 Windows 上没有直接等价物，最接近的是 AppContainer + capabilities（声明式）和 WDAC（代码执行策略）。

## AppContainer、LPAC 与沙箱

AppContainer 是 Windows 8 引入的沙箱模型（UWP/MSIX 应用默认运行其中，Win32 程序也可以用）：

- Token 中带 **AppContainer SID**（`S-1-15-2-...`，由包名哈希）与若干 **capability SID**（`S-1-15-3-...`，如 `internetClient`、`picturesLibrary`，也可由名字派生出自定义 capability）。
- IL 固定为 Low。
- 访问检查做两遍：普通用户 SID/组那一遍 **且** AppContainer SID/capability/`ALL APPLICATION PACKAGES` (`S-1-15-2-1`) 那一遍都要通过。系统里大量 ACL 都显式给了 `ALL APPLICATION PACKAGES` 读权限。
- **LPAC**（Less Privileged AppContainer）：设置 `PROC_THREAD_ATTRIBUTE_ALL_APPLICATION_PACKAGES_POLICY` 后不匹配 `ALL APPLICATION PACKAGES`，只匹配 `ALL RESTRICTED APPLICATION PACKAGES` (`S-1-15-2-2`) 和显式 capability，更严格。Chrome/Edge 的部分子进程用 LPAC。
- 对象命名空间隔离：每个 AppContainer 有自己的 `\Sessions\N\AppContainerNamedObjects\<SID>` 目录，命名对象默认落在那里（参见 [对象与句柄](03-objects-handles-registry.md)）。
- 网络：Windows 防火墙按 AppContainer SID 与 capability 过滤；默认禁止回环（`CheckNetIsolation LoopbackExempt` 可放开）。

```c
// Launch a process inside an AppContainer (error handling omitted).
PSID acSid;
HRESULT hr = CreateAppContainerProfile(L"my.sandbox", L"My Sandbox", L"demo",
                                       NULL, 0, &acSid);
if (hr == HRESULT_FROM_WIN32(ERROR_ALREADY_EXISTS))
    hr = DeriveAppContainerSidFromAppContainerName(L"my.sandbox", &acSid);
SECURITY_CAPABILITIES sc = { acSid, NULL, 0, 0 };

SIZE_T sz = 0;
InitializeProcThreadAttributeList(NULL, 1, 0, &sz);
LPPROC_THREAD_ATTRIBUTE_LIST al = HeapAlloc(GetProcessHeap(), 0, sz);
InitializeProcThreadAttributeList(al, 1, 0, &sz);
UpdateProcThreadAttribute(al, 0, PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES,
                          &sc, sizeof(sc), NULL, NULL);

STARTUPINFOEXW si = { { sizeof(si) } };
si.lpAttributeList = al;
PROCESS_INFORMATION pi;
// child.exe (and its directory) must grant read/execute to the AppContainer,
// e.g. via ALL APPLICATION PACKAGES (S-1-15-2-1), or the launch fails.
CreateProcessW(L"C:\\tools\\child.exe", NULL, NULL, NULL, FALSE,
               EXTENDED_STARTUPINFO_PRESENT, NULL, NULL, &si.StartupInfo, &pi);
DeleteProcThreadAttributeList(al);
FreeSid(acSid);  // SIDs from these APIs are freed with FreeSid
```

### Chrome 沙箱 vs seccomp/namespaces

Chromium 的 Windows 沙箱组合了多种机制，各自对应 Linux 的不同部分：

| 目的 | Windows 机制 | Linux 对应 |
|---|---|---|
| 降低身份 | Restricted token（deny-only SID、restricting SIDs `NULL SID`）、Untrusted/Low IL | 无特权 uid、`no_new_privs` |
| 对象隔离 | 独立的 Job、alternate desktop/window station、AppContainer/LPAC | user/mount/ipc/net namespace |
| 资源/行为限制 | Job object（禁止创建子进程、UI 限制、内存上限） | cgroups、`RLIMIT_NPROC` |
| 系统调用面 | **无通用 syscall 过滤**；只有 mitigation policy 如 `Win32kSystemCallDisable`（关闭整个 win32k syscall 表） | seccomp-bpf |
| 代码注入防御 | ACG、CIG、CFG 等 mitigation | 无直接对应（部分靠 SELinux `execmem`） |
| broker 代理 | 沙箱内的 API 拦截后通过 IPC 交给 broker 进程决策 | 同样思路（如 Chrome 在 Linux 上也有 broker） |

**最大差异：Windows 没有 seccomp**。不能对 NT syscall 编号做白名单，只能靠 token/ACL 让 syscall "能调但打不开任何东西"，以及整体关闭 win32k。

## Impersonation

服务器线程临时以客户端身份访问资源：

- 命名管道：`ImpersonateNamedPipeClient(hPipe)`；RPC：`RpcImpersonateClient`；COM：`CoImpersonateClient`；ALPC 内部同理。完成后 `RevertToSelf()`。
- 直接拿 token：`LogonUserW` → `ImpersonateLoggedOnUser` 或 `SetThreadToken`。
- 客户端可以通过 SQOS（Security Quality of Service，如 `CreateFile` 打开管道时的 `SECURITY_SQOS_PRESENT | SECURITY_IDENTIFICATION`）限制服务器能拿到的 impersonation level。
- 要 impersonate 到 `SecurityImpersonation` 及以上，服务器需要 `SeImpersonatePrivilege`（或 token 是同一用户的）。否则会被降级到 Identification —— 这是 "Potato" 系列提权攻击的基础：服务账户默认有此特权，只要诱使 SYSTEM 连接过来就能拿 SYSTEM token。

和 Linux 对比：最接近的是 `setfsuid`/`setfsgid`（只改文件系统检查用的身份）和 NFS server 的身份切换。但 Linux 下 `setresuid` 是进程级（glibc 广播到所有线程），而 Windows impersonation 天然**线程级**且可以随时切换，所以一个服务进程的不同线程可以同时代表不同客户端。需要注意：**impersonation 中创建进程，默认使用的是进程的 primary token，而不是线程的 impersonation token**（要用 `CreateProcessAsUser`/`CreateProcessWithTokenW`）。

## LSASS、logon session 与认证

- 登录流程：Winlogon 收集凭据 → LsaLogonUser → **Authentication Package** 验证（`msv1_0.dll` = NTLM/本地 SAM，`kerberos.dll` = 域，`negotiate` 选择其一，另有 `pku2u`、`cloudap`（Azure AD/Microsoft 账户）等）→ 创建 logon session（LUID）→ 生成 token。
- SSP/AP 接口（SSPI：`AcquireCredentialsHandle`、`InitializeSecurityContext`、`AcceptSecurityContext`）≈ GSSAPI；Kerberos 与 MIT/Heimdal 互通。
- NTLM 是挑战-响应协议，hash 本身即可认证（pass-the-hash），正在逐步淘汰；Kerberos 用 ticket（TGT/service ticket）。
- 每次登录（交互、服务、网络、batch）都会产生一个 logon session；同一用户可以有多个。`klist sessions`、Sysinternals `LogonSessions -p` 可以查看。
- LSASS 进程内存里缓存凭据材料，因此是攻击（mimikatz）的首要目标。防护：
  - **LSA Protection**（`RunAsPPL`）：把 lsass 作为 PPL 运行，非 protected 进程即使 SYSTEM + SeDebug 也无法读其内存。
  - **Credential Guard**：开启 VBS 后，秘密保存在 VTL1 的 `LsaIso.exe`（IUM trustlet）中，VTL0 的 lsass 只拿到句柄式的引用；即使内核被攻破也读不到（参见 [虚拟化与容器](18-virtualization-containers.md)）。

## Protected Processes 与 PPL

- **Protected Process**（Vista 起，最初为 DRM）：其他进程（含 SYSTEM + SeDebug）只能获得有限的访问权（`PROCESS_QUERY_LIMITED_INFORMATION`、`PROCESS_SUSPEND_RESUME`、`PROCESS_TERMINATE`、`SYNCHRONIZE` 之类），不能读写内存、注入线程。只能加载特定签名的 DLL。
- **PPL**（Protected Process Light，8.1 起）：对某些签名者（如 `WinTcb`、`Antimalware`）连 `PROCESS_TERMINATE` 也不给；引入签名者层级（Signer 数值从高到低：`WinSystem` > `WinTcb` > `Windows` > `Lsa` > `Antimalware` > `CodeGen` > `Authenticode` ...），高等级的可以访问低等级的。反恶意软件服务用 `Antimalware` 级别（需要 ELAM 驱动认证）。
- 内核 `EPROCESS.Protection` 字段（`PS_PROTECTION`：Type + Signer）；Process Explorer 的 "Protection" 列可见；WinDbg `dt nt!_EPROCESS Protection`。
- 只是一个内核强制的策略，管理员加载一个恶意驱动就可以绕过 —— 这就是为什么要配合驱动签名和 HVCI。

Linux 没有对应物：root 总能 ptrace（除 Yama `ptrace_scope=3` 或 LSM 策略），也没有 "进程签名者等级"。

## Process Mitigation Policies

每进程可开启的漏洞缓解，可通过 `SetProcessMitigationPolicy`（自己设置，一般只能收紧）、`PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY`（创建子进程时）、IFEO 注册表或 "Exploit Protection" 设置（`Get-ProcessMitigation`/`Set-ProcessMitigation`）开启：

| Mitigation | 含义 | Linux 近似 |
|---|---|---|
| DEP | 不可执行数据页 | NX |
| ASLR（含 ForceRelocate、HighEntropy、BottomUp） | 地址随机化 | ASLR/PIE |
| CFG (Control Flow Guard) | 编译器插桩，间接调用目标位图检查 | Clang CFI（粗粒度） |
| XFG | 带类型哈希的 CFG（推出状态不确定） | Clang CFI 精细模式 |
| CET Shadow Stack（"Hardware-enforced Stack Protection"） | 硬件影子栈保护返回地址 | Linux 6.6+ userspace shadow stack |
| ACG (Arbitrary Code Guard) | 禁止新建可执行页、禁止 RW→RX | SELinux `deny execmem`（部分） |
| CIG (Code Integrity Guard) | 只能加载微软/商店签名的 DLL | IMA appraisal / fs-verity（部分） |
| Win32k System Call Disable | 关掉 GUI syscall 表 | seccomp 掉一大类 syscall |
| Image Load: No Remote / No Low Label | 禁止从网络/低 IL 文件加载映像 | — |
| Child Process Policy | 禁止创建子进程 | seccomp 禁 `execve`/`clone` |
| Strict Handle Check | 使用无效 handle 时立即终止 | — |

## 代码完整性：驱动签名、HVCI、WDAC

- **Kernel-Mode Code Signing (KMCS)**：x64 Windows 只加载签名驱动；Windows 10 1607 起新驱动需要经 Microsoft 签名（WHQL 或 attestation 签名）。测试签名模式：`bcdedit /set testsigning on`。≈ Linux 的 `CONFIG_MODULE_SIG_FORCE` + Secure Boot lockdown。
- **ci.dll**（Code Integrity）在内核中做映像签名校验。
- **HVCI**（Hypervisor-protected Code Integrity，UI 名 "Memory Integrity"）：签名检查移到 VTL1 的 secure kernel，由 hypervisor 用 SLAT（EPT）保证内核页 W^X —— 即使内核被任意写也不能产生新的可执行内核代码。Linux 没有主流等价物（有 Heki/LVBS 之类的研究工作）。
- **WDAC / App Control for Business**（及较旧的 AppLocker）：按签名者/哈希/路径决定哪些用户态和内核态代码能运行 ≈ fapolicyd、IMA appraisal。
- **Vulnerable Driver Blocklist**：阻止已知可被利用的合法签名驱动（BYOVD 攻击）。

## 审计：SACL → Security Event Log

- 两层开关：**审计策略**（`auditpol /get /category:*`，"Object Access → File System" 等子类）必须开启；然后对象的 SACL 中有匹配的 `SYSTEM_AUDIT_ACE`（指定 SID、访问位、成功/失败）。
- SRM 生成审计事件 → 发给 LSASS → 写入 **Security** 日志（只有 LSASS 能写，`SeAuditPrivilege` 可以让其他服务通过 `AuthzReportSecurityEvent` 写）。
- 常见事件 ID：4624 登录成功、4625 登录失败、4634 注销、4648 显式凭据、4663 对象访问、4672 特殊特权分配、4688 进程创建（可选记录命令行）、4720 创建用户。
- 查看：`Get-WinEvent -LogName Security -MaxEvents 20`、`wevtutil qe Security /c:20 /f:text /rd:true`、事件查看器。
- 对比 auditd：auditd 的规则（`auditctl -w /etc/shadow -p wa`）存在内核规则表里；Windows 的文件审计规则跟随对象存储（SACL），所以随文件复制/备份而移动，但全局看 "审计了哪些东西" 比较难。进程创建、syscall 级的追踪在 Windows 上更常用 ETW（Sysmon 就是基于驱动 + ETW），见 [服务、日志与诊断](13-services-diagnostics.md#事件日志与-etw)。

## 工具速查

| 任务 | 命令 |
|---|---|
| 当前用户、组、特权、IL | `whoami /all`、`whoami /priv` |
| 文件 ACL | `icacls C:\path`、`Get-Acl C:\path \| fl`、`(Get-Acl .).Sddl` |
| 查找可写对象 | `accesschk -uwsq Users C:\Windows`、`accesschk -kwsu Users hklm\system` |
| 进程 token | Process Explorer → Properties → Security；`accesschk -p -f <pid>` |
| 服务 ACL | `sc sdshow <name>`、`sc sdset`、`accesschk -c <name>` |
| SID 转换 | `wmic useraccount get name,sid`（已弃用）、`Get-LocalUser \| select Name,SID`、`PsGetSid` |
| 登录会话 | `LogonSessions`、`klist`、`query user` |
| 审计策略 | `auditpol /get /category:*` |
| 特权分配 | `secpol.msc`、`secedit /export /cfg x.inf` |
| 内核调试 | `!token`、`!sd <addr> 1`、`!acl`、`!sid`、`dt nt!_TOKEN` |
| 缓解措施 | `Get-ProcessMitigation -Name app.exe` |

## 延伸阅读

- Windows Internals 7th Part 1, Ch.7 Security（SRM、token、SD/ACL、access check、privileges、UAC、integrity levels、AppContainers、logon、Credential Guard、auditing）
- Windows Internals 7th Part 1, Ch.3 Processes and jobs（Protected processes、PPL、process creation 中的 token 处理）
- Windows Internals 7th Part 2, Ch.9 Virtualization technologies（VBS、Secure Kernel、HVCI、Credential Guard）
- Windows Internals 7th Part 2, Ch.12 Startup and shutdown（Secure Boot、ELAM、启动期 Code Integrity）
- Windows 10 System Programming Part 1, Ch.3 Processes（进程属性、`PROC_THREAD_ATTRIBUTE_*`）
- 本书相关章节：[对象与句柄](03-objects-handles-registry.md)、[进程与线程](04-process-thread.md)、[虚拟化与容器](18-virtualization-containers.md)、[工具与调试](20-tools-debugging.md)
