# 升级与卸载

命令和行内路径均相对 Skill 根目录。文档链接相对本页。

## §5 工作流⑤:升级与卸载

### 5.1 升级
开场比对 `<board>/installed.json`(host 版本 + 各模块版本)与仓内版本,有新版**列 changelog 摘要征得同意**再动。
- **模块升级 = 必重走 VALIDATE 再审**(§2.2)——升级不是首装豁免;**owner 变更 / 被摘牌**要明示用户。
- **底座升级**:覆盖 `scripts/`;**用户数据(config/todos/state/health)永不覆盖**;破坏性变更附 `migrate` 脚本,先说清再跑。

### 5.2 卸载
```
# 先干看要删什么(非交互无 -Force 只打印不删,安全)
powershell -ExecutionPolicy Bypass -File scripts/uninstall.ps1 -Board <board> -SkinName Deskdash
# 确认后执行;-KeepData 保留待办/配置等用户数据只删任务与皮肤副本
powershell -ExecutionPolicy Bypass -File scripts/uninstall.ps1 -Board <board> -SkinName Deskdash -Force
```
向用户说清:"会取消开机自动刷新、从桌面移除这块皮肤;你的待办和配置<删掉 / 保留(加了 -KeepData)>。"

macOS 侧:`bash scripts/deploy_macos.sh --board <board> --stop` 停掉面板,再删 `<board>/<名>.app`
与 `~/Library/LaunchAgents/` 下的 plist(`launchctl bootout gui/$(id -u)/<label>` 先卸载)。
用户数据(config/todos/state/health/data.json)同样默认保留,删之前问一句。

---
