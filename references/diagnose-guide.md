# 排障

命令和行内路径均相对 Skill 根目录。文档链接相对本页。

## §4 工作流④:排障(自愈半自动)

模块连挂 ≥ 3 次(`fail_streak≥3`)→ 看板该块自动灰化(`Stale=1`)。用户随口"看板坏了"即触发本流。

### 4.1 读诊断
读 `<board>/health.json`:顶层 `done_date`/`generated_at`,`modules{<id>{last_ok, fail_streak, last_err{kind,retryable,hint_for_agent}, last_run, last_heavy_date}}`;必要时看 `<board>/logs/orchestrator.log`。

### 4.2 按 `err.kind` 分诊(五类)

| kind | 症状(说人话) | 处置 |
|---|---|---|
| `auth` | "钥匙不对,取不回来了" | 引导用户换/补 key,重写 `config.json` 对应字段(只报字段名,不回显值) |
| `rate_limit` | "问得太勤,被限流了" | 拉长 `refresh.interval_s` 或让用户提额;github 无 gh 时提示装 gh CLI 提限流 |
| `network` | "网络没通" | 查代理:**fake-IP 模式会让定位/域名解析漂移**(见 `references/data-sources.md`);测延迟用 **TLS 握手**而非 ping;必要时让用户临时关代理复测 |
| `provider` | "对方服务抽风了" | 多为可重试:手跑一次看是否自愈;超时类查 collector 有无无超时的网络调用 |
| `bug` | "这块的代码有问题" | 改 collector(输出不合 schema / 无法拍平 / 解析失败),改完走 VALIDATE |

### 4.3 手跑取现场 → 改 → VALIDATE → 部署
```
python <board>/<id>/collector.py --config <board>/<id>/config.json   # 拿 stderr/hint,看真实失败
# ...改 collector...
python scripts/validate_module.py <board>/<id>
python scripts/orchestrator.py --board <board> --only <id>            # 单模块重采集验证恢复
powershell -ExecutionPolicy Bypass -File scripts/deploy_skin.ps1 -Board <board> -SkinName Deskdash
```
修好后给用户结论:"<某块>数据取回来了,已经恢复。" 若修的是**社区模块通病**,提议回流 PR(§2.3)。决策树全表见 `references/troubleshoot.md`。

---
