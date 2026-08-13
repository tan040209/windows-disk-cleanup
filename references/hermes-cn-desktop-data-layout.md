# Hermes CN Desktop — data 目录布局 & 安全清理清单

实测于 2026-08-13（0.19.0-cn.7 / desktop 0.7.0，Windows）。

## 数据根目录
```
%LOCALAPPDATA%\Hermes Agent CN Desktop\data\
├── versions\                       # 程序本体，每个版本一个完整子目录
│   ├── 0.18.2-cn.2 / 0.18.2-cn.2.pre-repair-backup-*   # 旧版本+临时修复备份 → 可清
│   ├── 0.19.0-cn.5 / ...           # 旧版本 → 可清
│   └── 0.19.0-cn.7\                # ← 当前在用版本，绝不可删（运行中 runtime 的路径）
│       └── hermes-agent-cn-runtime-win32-x64.exe
├── downloads\                      # 各版本安装包 zip + setup.exe + 0 字节残次 → 可清
├── hermes-home\                    # 用户工作数据（skills/sessions/memory/state.db）→ 保留
├── hermes-home.pre-runtime-update-backup-*  # 升级前自动备份，版本稳定后过期 → 可清
├── hermes-home.pre-desktop-update-backup-*  # 同上 → 可清
└── webview2\                       # 浏览器内核缓存 → 默认保留（重建成本低，非垃圾）
```

## 进程结构（内存～480MB 的总构成）
| 进程 | 内存 | 说明 |
|---|---|---|
| `hermes-agent-cn-desktop.exe` | ~57MB | Electron 外壳 / 窗口 |
| `hermes-agent-cn-runtime-win32-x64.exe` | **~420MB** | 由桌面拉起：`dashboard --host 127.0.0.1 --port 9120 --no-open`。**这是 agent 后端本体**（Python 3.9 + 全量依赖打包），不是可关的"后台仪表盘"。关掉=对话断连，**勿杀**。 |
| `msedgewebview2.exe` | ~155MB | UI 渲染内核 |

大头（runtime ~420MB）是 Python 运行时底噪，空载就是这个量级，非泄漏、重启也回不去；内存无可无痛压缩空间。

## 判定"当前在用版本"（关键步骤）
```powershell
Get-CimInstance Win32_Process | Where-Object Name -match 'hermes' |
  Select-Object ProcessId, Name, CommandLine   # 命令行里的完整路径=在用版本，只保留它
```
本机实例：runtime PID 路径 = `data\versions\0.19.0-cn.7\...` → versions 下其它目录均无进程引用，可清。

## 2026-08-13 实测清理结果（一次性释放 ~2.1GB，data 2984→811MB）
已安全移入回收站：
- `versions\0.18.2-cn.2` + `.pre-repair-backup`（613MB）
- `versions\0.19.0-cn.5`（261MB）
- `downloads\`（678MB，含 0 字节残次）
- 两个 `hermes-home.pre-*-update-backup-*`（621MB）
- `skills\.bk_slim_20260812`（0.4MB，教训：技能备份别放 skills/ 内，会成伪 category，见 skill-library-maintenance）

保留：`versions\0.19.0-cn.7`、`hermes-home\`、`webview2\`。

## 清理安全边界（必须核对的）
1. 删除前对清单每一项做"是否有进程引用"检查（`CommandLine` 含该路径=引用，跳过）。
2. 用 `Microsoft.VisualBasic.FileIO.FileSystem::DeleteDirectory($p,'OnlyErrorDialogs','SendToRecycleBin')` 移回收站而非永久删。
3. 删后验证：runtime/desktop 进程存活、当前版本目录存在、data 总占用下降、hermes-home 完好。
4. 移回收站≠立即归还磁盘；要彻底释放需清空回收站（告知用户）。
