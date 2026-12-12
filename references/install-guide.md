# 初装

命令和行内路径均相对 Skill 根目录。文档链接相对本页。

## §1 工作流①:初装

**原则:先上墙再深聊——绝不让用户对着空白画布答一串问题。**

### 1.1 体检(读高度预算)
```
python scripts/doctor.py
```
读 JSON:`ok=false` 且 `checks.python/platform/rainmeter/screen` 有红 → 按各项 `hint` 处理(缺 Rainmeter 提示 `winget install Rainmeter.Rainmeter`)。**记下 `height_budget`**(逻辑像素,直接喂 assemble 的 `--budget`)。`pillow` 是可选项,缺失只影响日历配图,不挡上墙。

### 1.2 60 秒上墙(Wow #1,失败率设计为零)
先只装 **clock-calendar**(零网络、零密钥;缺 Pillow 也照样显示时钟日期,只是日历图不渲染):
```
# 建板 + 拷时钟模块
New-Item -ItemType Directory -Force <board>
Copy-Item -Recurse modules/clock-calendar <board>/

# 装配(--budget 用 doctor 的 height_budget)+ 先跑一轮生成 data.inc
python scripts/assemble.py --board <board> --size M --budget <height_budget> --modules clock-calendar --out <board>/Deskdash.ini
python scripts/orchestrator.py --board <board> --only clock-calendar

# 部署 + 首次激活
powershell -ExecutionPolicy Bypass -File scripts/deploy_skin.ps1 -Board <board> -SkinName Deskdash
& "<Rainmeter.exe>" !ActivateConfig "Deskdash" "Deskdash.ini"
```
对用户:"看右上角,时钟在了,这是地基。接下来问你几个问题把它填满。"

### 1.3 看货(三起步板)
给三张起步板让用户选起点(引用 `templates/starter-boards/`:`minimal.json`=时钟+天气+待办 / `dev.json` / `life.json`)。用户选了哪张就把对应模块列表作为默认清单带进五问。

### 1.4 批量五问(§1.6),用户已答的跳过,全留空=全默认。

### 1.5 装模块或现场造 → 重装配 → 部署 → 常驻
按五问结果确定模块清单(库里有的直接拷;库里没有的走 §2 现场造)。每个联网/带密钥模块**装前先朗读 privacy 三元组(§6 审阅点一)**。然后:
```
# 把选中的模块逐个拷进板;带密钥/带主机的模块写好 <board>/<id>/config.json(见各模块 README)
python scripts/assemble.py --board <board> --size M --budget <height_budget> --modules clock-calendar,weather,todo --out <board>/Deskdash.ini
python scripts/orchestrator.py --board <board>
powershell -ExecutionPolicy Bypass -File scripts/deploy_skin.ps1 -Board <board> -SkinName Deskdash
# 注册常驻(登录后5分钟 + 每2小时自动刷新)
powershell -ExecutionPolicy Bypass -File scripts/install_task.ps1 -Board <board>
```
超预算报错时:按报错里的"可裁模块"和用户商量删一个,或改 `--size S` 压缩间距重装配。**别手改 .ini 的 Y 值**(§3)。

### 1.6 五问话术(逐字·带默认推荐·带"若答X→倾向Y")

开场白:"给我三十秒答五个问题,或者直接说『全默认』我按最稳的来。留空的我替你选。"

| # | 问题(逐字) | 默认推荐 | 若答 X → 倾向 Y |
|---|---|---|---|
| 1 看什么 | "你最想每天瞥一眼的是什么?天气、待办、服务器、GitHub,还是别的?" | 天气 + 待办 + 日历 | 答"服务器/网站在不在"→server-status;"我的仓/star"→github;"网快不快"→net-latency;库里没有的专有源→进 §2 现场造 |
| 2 数据哪来 | "这些数据从哪取?有些要个密钥——**你只报名字,别贴值**,我告诉你写哪。" | 全走免密公开源(天气=open-meteo) | 答"我有彩云 token"→weather 填 `config.json` 的 `caiyun_token`;"看私有仓"→github 配 gh CLI 或 token;都没有→免密降级 |
| 3 多久更新 | "多久刷一次?桌面挂件一般不用太勤。" | 开机后 5 分钟 + 每 2 小时(计划任务) | 答"实时"→说明桌面挂件无实时、最密每几分钟(net-latency 默认 5 分钟);"一天一次就行"→照默认,重活模块本就每天一次 |
| 4 长什么样 | "三种风格:玻璃暗色 / 纸质浅色 / 极简,选一个?字号要大点吗?" | 玻璃暗色 + M 档字号 | 答"看不清/要大"→`--size L`;"太占地方/紧凑"→`--size S`;风格档随起步板模板 |
| 5 贴哪 | "贴主屏哪边?右侧竖条最不挡活。" | 主屏右侧竖条 | 答"左边/双屏"→部署后在 Rainmeter 拖到位(皮肤位置由 Rainmeter 记忆,不进装配) |

给方案要 **opinionated 单一推荐**,不甩选项菜单(§8 禁术语同理)。

---
