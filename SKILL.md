---
name: windows-disk-cleanup
description: 排查/清理 Windows 上的安装包残留、自动更新器 installer.exe、过期备份、旧版本目录、pip/conda/npm 缓存等磁盘垃圾。用户说"占了多少硬盘怎么这么大/为什么占 3G/看看别的软件是不是也有没删的安装包和旧版本"时使用。核心纪律：只删"已安装完成、原件不再需要"的文件；删除前先核实在用版本与运行进程；删除方式先问用户（本用户偏好直接删，移除回收站亦可选）；删后验证不影响使用。
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [windows]
metadata:
  hermes:
    tags: [disk-cleanup, storage, cache, installer, updater, appdata]
    category: software-development
    related_skills: [windows-app-package-install]
---

# Windows 磁盘清理（安装包残留 / updater / 旧版本 / 缓存）

用户报"这个东西占了多少 GB""安装完怎么这么大""其他软件是不是也有安装包没删、过期备份、旧版本"时，用本技能系统性排查。目标：**安全释放磁盘**，绝不误删仍在用的东西。

## 铁律（用户硬要求："保证清理后不影响使用"）
1. **只删"已安装完成、原件不再需要"的文件**——安装包、自动更新残留、过期备份、旧版本目录、纯缓存。
2. **先核实在用版本，不删它**：读运行进程的 `CommandLine` 找到实际在跑的可执行文件路径，只删其它旧版本。
3. **删除方式先问用户**：默认**直接删除**（`Remove-Item -LiteralPath $p -Recurse -Force -ErrorAction Stop`），因为本用户已明确要求过"不要移入回收站，直接删除"（回收站会继续占磁盘、要额外清空才真正归还）。如遇其它用户/场景拿不准，才问一句"回收站还是直接删"。
4. **删后验证**：运行进程存活、当前版本目录完好、用户数据目录完好、总占用下降。
5. **拿不准的（可能还要当安装源/镜像）先列出问用户，不擅动**（如 CUDA 安装包、VMware、Office 镜像）。

## 排查：哪几类垃圾 + 在哪里
用 `Get-CimInstance Win32_Process` + `Get-ChildItem ... | Measure-Object Length` 实测，别凭记忆。

### 1. 自动更新器残留（最常见、最像"装完不删"）
`%LOCALAPPDATA%\*-updater\` 下存着 `installer.exe`（常 100-500MB each）和 `pending\`：
```powershell
Get-ChildItem "$env:LOCALAPPDATA" -Directory | Where-Object { $_.Name -match '-updater' } | ForEach-Object {
  $sz = (Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum / 1MB
  "{0,8:N1}MB  {1}" -f $sz, $_.Name
}
```
仅当对应软件已正常安装运行时，内部 `installer.exe` 才是残留原件（obsidian/quark/apifox/5eclient/qq/vgn/perfectworldarena 等都中招）。

### 2. 下载/桌面堆积的安装包
`C:\Users\<u>\Downloads` 与 Desktop 的 `.exe/.msi/.zip/.rar/.img`。**前几个大件必须问用户**是否还要当安装源（实测：Visio .img 4.3G、CUDA 2.7G、OllamaSetup 2G、Anaconda/VMware/PyCharm 安装器都是典型）。已确认装好且不再需要的才删。

### 3. 软件专属数据目录里的旧版本 + 过期备份
- `AppData\Local\<app>\versions\`：多个版本共存，只留运行进程实际引用的那个。
- `<app>\*-backup-*`、`pre-*-update-backup-*`、`*-updater` 里的 `pending\`：升级前自动备份，版本稳定运行后即过期可清。
- `AppData\Local\Programs\`：**已安装程序本体，别当垃圾**；但注意区分"程序目录里的模型/数据"（如 Ollama 的模型就在 Programs\Ollama 下，删了模型就没了——不是垃圾）。

### 4. 开发缓存（官方命令可安全清）
| 缓存 | 位置/命令 | 量级 |
|---|---|---|
| pip | `python -m pip cache info` → `python -m pip cache purge` | 实测 10GB 级 |
| conda | `%USERPROFILE%\anaconda3\pkgs` → `conda clean -a` | 实测 7-8GB 级 |
| npm | `npm cache clean --force`（`%LOCALAPPDATA%\npm-cache`） | ~0.7GB |
删缓存不影响任何已装软件，只是下次装包要重下。**优先清这几个**，量大且零风险。

## 判定"哪个版本在用"（关键，避免删成运行中的程序）
```powershell
Get-CimInstance Win32_Process | Where-Object { $_.Name -match '<app>|<runtime>' } |
  Select-Object ProcessId, Name, CommandLine
```
命令行里的完整路径 = 当前实际在跑的版本/目录。删除清单里每项用同一方式核对：**有进程引用的路径一律保留**；确认无进程引用再删。

## 安全删除（方式二选一，先问用户）
**默认（本用户偏好）：直接删**——`Remove-Item -LiteralPath $path -Recurse -Force -ErrorAction Stop`，逐项 try/catch。
**可选：移回收站**（可反悔，但要另清空才真正归还空间）：
```powershell
Add-Type -AssemblyName Microsoft.VisualBasic
[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteDirectory($path, 'OnlyErrorDialogs', 'SendToRecycleBin')
# 文件用 DeleteFile($path, 'OnlyErrorDialogs', 'SendToRecycleBin')
```
始终：按目录逐个 `Test-Path` → **删除前打印大小** → 用选定方式删 → 删除后 `Test-Path = False` 验证，先小后大、逐项看输出。

## 删后验证清单（交付前必跑）
- [ ] 运行进程（所有相关 PID）存活，内存正常
- [ ] 当前版本目录 / 用户数据目录（hermes-home、AppData 工作数据）完好
- [ ] 磁盘总占用下降（`Measure-Object` 前后对比）
- [ ] 误放/临时的备份目录已清理，不残留伪 category
- [ ] 汇总表交付：删了什么（KB 表）、保留什么、删除方式（本用户=直接删，可如实说明不可反悔）

## Pitfalls
- **`pip cache` 路径在 `%LOCALAPPDATA%\pip` 不在 `~/.cache`**；`python -m pip cache info` 直接给官方数字。
- **AppData\Local 里一堆 `*-updater` 目录**总和往往 >2GB，是最容易被忽视的"体积大头"。
- **删除前先看是否有运行进程引用**：进程把自己所在版本目录的文件映射进内存，删了路径会出问题；一定要"无引用才删"。
- Downloads 里"不确定是否还要当安装源"的大镜像：**先问用户**，别默认删。
- 删除方式：本用户偏好**直接删**（曾明确"不要移入回收站，直接删除"）。若用 `Remove-Item`，每个目标加 `try/catch -ErrorAction Stop` 逐个报错，别让单个失败中断整批；删完后验证目标已不存在（`Test-Path = False`），防 PowerShell 管线截断静默少删。
- 先删除、后 `Get-Item` 报大小会有竞态（文件已不在 → "Cannot find path" 报错）：**记录大小要在删除前做**。删除后只做 `Test-Path` 验证。
- **`&` 调用 exe 被 Hermes 终端误判为后台拒绝**（`& $conda ...` 报 "Foreground command uses '&' backgrounding"，报错 2 次）：改用 `Start-Process -FilePath $exe -ArgumentList @(...) -NoNewWindow -Wait -RedirectStandardOutput $o -RedirectStandardError $e -PassThru`，用 `$p.ExitCode` 判断，再读 out/err 文件。
- 清理后如实告知额外影响：updater 目录删了，软件下次更新会重下安装包（多一次下载，不影响程序）；pip/conda/npm 缓存清了，下次装包要重下（慢一点，不影响已装环境）；被删的安装源（Visio/CUDA 等）若要重装需重新下载。

## References
- `references/hermes-cn-desktop-data-layout.md` — Hermes CN Desktop 的 data 目录/内存结构、可直接照抄的"安全清理清单"（当前版本目录/webview2 保留，versions 旧版+downloads+pre-*-backup 可清）。
