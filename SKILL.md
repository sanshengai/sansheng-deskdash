---
name: sansheng-deskdash
description: 搭建、修改、修复或卸载 Windows（Rainmeter）或 macOS（原生 SwiftUI）常驻桌面看板（天气/待办/服务器/GitHub）。触发词：桌面看板、Mac 看板。
---

# sansheng-deskdash

**一句话**:你说想看什么,我把它变成常驻桌面的一块——原生贴壁纸,不占浏览器,数据自己刷新,坏了自己会喊修。**Windows 和 macOS 都能上墙,采集层同一套。**

## 路由

用 `python3 scripts/doctor.py` 核实平台。Windows 用 Rainmeter，macOS 用原生 SwiftUI，部署前读 [macOS 限制](references/macos.md)。采集器只读，排障不自动改码。按环境与目标选择操作，跨阶段时沿用下方三处审阅。

- [确认平台与命令](references/platform-selection.md)
- §1 [初装](references/install-guide.md)
- §2 [接入只读模块](references/new-module.md)
- §3 [改布局](references/layout-guide.md)
- §4 [排障](references/diagnose-guide.md)
- §5 [升级与卸载](references/upgrade-guide.md)

## §6 三审阅点(半自动的信任闸,不可跳)

1. **装模块前**:朗读该模块 privacy 三元组——**访问哪些域名 / 读写哪些本地路径 / 要哪些密钥名**(取自 `widget.json` 的 `privacy` + `config.secrets`),用户同意才装。速查:

   | 模块 | 网络 | 本地读写 | 密钥名 |
   |---|---|---|---|
   | clock-calendar | 无 | 写自身 `assets/calendar.png` | 无 |
   | weather | open-meteo / caiyunapp / ip-api / geocoding-api | 无 | `caiyun_token`(可选,免密可用) |
   | net-latency | `<用户配置的目标>` | 无 | 无 |
   | todo | 无 | 读写 `todos.json`/`todos.inc`/`.clicks` | 无 |
   | github | `api.github.com` | 无 | 无(可选配 gh/token 提限流) |
   | server-status | `<用户配置的目标>` | 无 | 无 |

本人账号官方网页会话接线前还要展示：实际访问的官方域名、每个请求的目标 origin 与当前页面 origin 相同；专用浏览器资料夹和业务数据的本地读写路径；是否可能需要用户扫码、验证码或确认；并明确声明不读取日常浏览器凭据、不读取或输出任何 Cookie、Token、Bearer token、sessionStorage、密码、验证码或完整请求头。用户确认后才接线。计划任务不得自动启动登录浏览器；只读本地结果的日常刷新可以继续运行。

2. **现场写/改采集器后**:`validate_module.py` 展示**代码要点 + 实际网络目标 + 输出预览**,用户看过才接线(§2.2)。
3. **注册/改计划任务前**:说清"会加一个开机后 5 分钟 + 每 2 小时的后台刷新任务",用户确认再 `install_task.ps1`。

---

## §7 禁止项清单(硬红线,现场造与审模块都据此)

- collector **只读外部、只写自身/board 目录**;禁写系统目录、别人的目录。
- 禁 `eval` / `exec` / `shell=True` / `iwr|iex` / `Invoke-Expression`;`subprocess` 只用 list 参数。
- 禁读取、复制或离线解密日常 Chrome/Edge 的 Cookie 数据库、密码库或凭据目录；禁读取、复制、导出、打印、记录、上传或跨进程传递 Cookie、Token、Bearer token、sessionStorage、密码、验证码和完整请求头。
- 本人账号自动化只走 §2.5：让独立专用浏览器在每个请求目标 origin 与当前官方页面 origin 相同的前提下携带自己的会话执行严格只读操作（不创建、修改、删除数据，不发布内容，不触发业务动作）。会话失效时停下来交给用户完成平台要求的登录步骤。
- 禁访问 `privacy.network` **未声明**的域名(声明与实际必须一致,VALIDATE 会 AST 扫)。
- 皮肤禁 `!Execute` 任意命令、禁远程加载。
- **依赖 `deps ⊆ [requests, Pillow]`,stdlib-only 为默认**;禁 collector 内 `pip install`;白名单外的包一律不许。
- 密钥只进 gitignore 的 `config.json`,**绝不进代码 / 日志 / 错误消息**。
- **部署与测试不许替用户操作界面**:装配/采集/部署链路上的任何一步都不许 `!ActivateConfig` 一个弹层;测试根必须有 autouse 全局桩挡住向 Rainmeter 发命令。理由与写法见 `references/popups.md §1 / §4`——这条一破,用户桌面上会多出一个**他关不掉**的窗。

---

## §8 禁术语规则(面向用户的话)

对用户**说人话**,不吐内部术语。翻译对照:

| 别说(内部) | 要说(用户) |
|---|---|
| exit code / 退出码非零 | (直接说结果,不提这个) |
| schema 校验失败 | "这块数据的格式对不上" |
| UTF-16 / 编码 / BOM | (完全不提,自动处理) |
| fail_streak≥3 / Stale=1 | "这块连着几次没取到,先灰掉了" |
| height_budget 超了 | "屏幕装不下这么多,得挑一块拿掉,或者字号调小" |
| collector / orchestrator / assemble | "采集这块的小程序 / 后台刷新 / 拼版" |
| widget.json / privacy 三元组 | "这块的说明书 / 它要连哪、读什么" |

给方案给**单一推荐**,不列 A/B/C 菜单让用户挑技术细节;需要用户拍板的只留"要不要 / 选风格"这类人话选择。

---

## references 索引(细节都在这)

`references/encoding.md`(GBK 桥/UTF-16/中文 bat) · `references/rainmeter-drawing.md`(贝塞尔/InlineSetting/锚点) · `references/layout.md`(带区/原点锚定/平移/高度预算) · `references/interaction.md`(InputText 只认 Enter/双击防抖) · `references/data-sources.md`(彩云 3 天上限/代理 fake-IP 定位漂移/TLS 测延迟) · `references/security.md`(禁止项 + 审阅点全表) · `references/contribution.md`(回流 PR 流程) · `references/troubleshoot.md`(排障决策树) · `references/backends.md`(多后端概念稿) · `references/popups.md`(可选二级弹层:要不要做的判据、激活态持久化、层级三条、测试不碰真机) · `references/macos.md`(**macOS 必读**:三种形态取舍、不装 Xcode 的能力边界、窗口层级与鼠标事件、拖动移交、可点提示、launchd、实测内存)。
