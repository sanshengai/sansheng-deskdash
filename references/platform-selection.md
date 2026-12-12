# 确认平台与命令

命令和行内路径均相对 Skill 根目录。文档链接相对本页。

## 路由:先认平台,再认意图

### 第 0 步 · 认平台(每次都做,别猜)

```
python scripts/doctor.py     # JSON 里的 checks.platform 就是判据
```

| 平台 | 渲染层 | 部署 | 定时 |
|---|---|---|---|
| **Windows** | Rainmeter 皮肤(`.ini` + band.inc,UTF-16) | `scripts/deploy_skin.ps1` | 计划任务 `install_task.ps1` |
| **macOS** | 原生 SwiftUI 面板(`templates/macos-panel/Panel.swift`) | `scripts/deploy_macos.sh` | `launchd`(**不是 cron**,见下) |

**采集层两平台完全一样**:模块的 `collector.py` 不动、`orchestrator.py` 不动。
orchestrator 每轮同时写 `data.inc`(UTF-16,给 Rainmeter)和 `data.json`(UTF-8,给 macOS 面板),
**两份出自同一份 outputs** —— 不会出现两个平台上的数不一样。

所以「换平台」换的只是渲染与部署两步,§2 现场造模块、§4 排障、§6 三审阅点、§7 禁止项**全部照旧**。

macOS 的形态选择(原生面板 / 系统小组件 / 网页贴壁纸)、平台硬限制与全部踩坑见
`references/macos.md` —— **动手前必读那一篇**,里面每条都是真机实测,不是推演。

> 🔴 **macOS 上最容易白干的三件事**(细节在 `references/macos.md`):
> ① 窗口钉在**桌面层就永远收不到鼠标**(平台硬限制),要可拖可点必须用桌面图标层;
> ② **无边框窗口默认不能成为 key 窗口**,不重写 `canBecomeKey` 照样点不动;
> ③ 只有 Command Line Tools 时**用不了 `@State` 等 SwiftUI 宏**(实现插件只随 Xcode 提供),
>    状态要放进 `ObservableObject`。

### 第 1 步 · 认意图

| 用户意图信号 | 工作流 | 跳到 |
|---|---|---|
| 帮我搭个看板 / 从零开始 / 桌面空的 | ① 初装 | §1 |
| 加一块 X / 我想看 Y / 库里有没有 Z | ② 加模块 / 现场造 | §2 |
| 换个位置 / 调顺序 / 太挤了 / 换风格档 | ③ 改布局 | §3 |
| 看板坏了 / 不更新了 / X 显示不对 / 灰了 | ④ 排障 | §4 |
| 有新版吗 / 升级 / 卸载 / 删掉 | ⑤ 升级与卸载 | §5 |

**贯穿全程的三审阅点(§6)、禁止项(§7)、禁术语规则(§8)对所有工作流生效,动手前先扫一眼。**

### 通用速查(所有命令的真实签名)

- **board(板)** = 一个工作目录 `<board>`,里面每个子目录是一个模块(从本 skill 的 `modules/<id>/` 拷入),外加装配/运行生成的 `modules.lock.json`、`data.inc`、`health.json`、`state/`、`logs/`。**你新建它、把选中的模块拷进去**;它是用户数据,不在本仓内。
- `<board>` **默认建在 `%USERPROFILE%\Deskdash`**(用户没指定就用它,别每次即兴选路径);用绝对路径传给脚本。
- 脚本路径相对 skill 根目录;示例板名 `Deskdash`、示例主机 `example.com`、GitHub 用户 `octocat`。
- ps1 一律 `powershell -ExecutionPolicy Bypass -File <ps1> ...` 调用(不改系统策略、不下载);macOS 侧对应的是 `bash scripts/deploy_macos.sh`。
- 🔴 macOS 定时用 **`launchd`,不要 `cron`**:笔记本合盖睡眠时 cron 会**直接跳过**错过的时间点,
  launchd 的 `StartInterval` 会在**唤醒后补跑** —— 这是「醒来就是新数据」和「醒来还是昨晚的数据」的区别。
- 仓内源文件 UTF-8;皮肤部署副本与 `data.inc`/`todos.inc` 的 UTF-16 由脚本自动转,**你不手动碰编码**。

| 命令 | 签名 | 干什么 |
|---|---|---|
| 体检 | `python scripts/doctor.py [--board <board>] [--task-name <name>]` | 输出 JSON(`ok`/`height_budget`/`checks{python,platform,rainmeter,screen,gh,pillow,tzdata,scheduled_task,board}`)。退出码恒 0,**判定看 JSON 的 `ok`**。 |
| 装配 | `python scripts/assemble.py --board <board> --size M [--budget <N>] [--modules a,b,c] [--out <path>] [--skin-name <name>] [--task-name <name>]` | band.inc 累加拼整板 .ini,回写 `modules.lock.json`(含 `skin_name`/`task_name`,供部署与任务脚本缺省读取)。缺 `--out` 打到 stdout;超预算 → 报错(含"哪个模块可裁")。 |
| 采集 | `python scripts/orchestrator.py --board <board> [--net-only] [--only a,b]` | 跑各模块采集器,写 `data.inc`/`health.json`。`--only` 强制跑指定模块(绕节流)。 |
| 部署 | `powershell -ExecutionPolicy Bypass -File scripts/deploy_skin.ps1 -Board <board> -SkinName Deskdash [-SourceIni <path>] [-RainmeterExe <path>] [-BackupCount 5] [-NoRefresh]` | UTF-8→UTF-16 部署到 `Documents\Rainmeter\Skins\`,轮换 5 份备份,`!RefreshApp`。 |
| 注册常驻 | `powershell -ExecutionPolicy Bypass -File scripts/install_task.ps1 -Board <board> [-TaskName <name>] [-Python <path>]` | 计划任务:登录后 5 分钟 + 每 2 小时跑 orchestrator。幂等(同板重装放行)。`-TaskName` 缺省读 lock 的 `task_name`。**同名任务若指向别的板 → 拒绝覆盖并报错**(防覆盖栏)。 |
| 卸载 | `powershell -ExecutionPolicy Bypass -File scripts/uninstall.ps1 -Board <board> [-SkinName <name>] [-TaskName <name>] [-KeepData] [-Force]` | 反注册任务 + 删皮肤副本 + 删/留数据。`-SkinName`/`-TaskName` 均缺省读 lock。**非交互无 `-Force` 只打印不删**。 |
| 平移 | `python scripts/shift_band.py <ini> <from_y> <dy> [--dry]` | 对成品补偿平移(只动数字字面量 Y=)。**Windows 专用**。 |
| 上墙(macOS) | `bash scripts/deploy_macos.sh --board <board> [--level icon\|desktop\|back] [--source <Panel.swift>]` | 编译 + 本机自签 + 上墙。**不需要 Xcode、不需要 Apple 账号**。拖不动就换 `--level back`。停掉:`--stop`。 |
| 校验/造件 | `python scripts/validate_module.py <module_dir>` · `python scripts/new_module.py <id>` | VALIDATE 门 / 生成模块骨架(见 §2)。 |

**首次激活新皮肤**:deploy 只写文件 + `!RefreshApp`;**新皮肤第一次上墙必须先 `!ActivateConfig`**(否则文件在但看板不出现):
```
& "<Rainmeter.exe>" !ActivateConfig "Deskdash" "Deskdash.ini"
```
`<Rainmeter.exe>` 取自 doctor 的 `checks.rainmeter.path`(独立字段,直接用;不必从中文 `detail` 里截路径)。已激活过的皮肤后续改动只需 deploy 的 `!RefreshApp`。

---
