# 改布局

命令和行内路径均相对 Skill 根目录。文档链接相对本页。

## §3 工作流③:改布局

### macOS(原生面板)

改 `templates/macos-panel/Panel.swift`,然后 `bash scripts/deploy_macos.sh --board <board>` 重新上墙。
不需要平移工具 —— SwiftUI 自己算布局,没有 Y 值要补偿。三个常改的地方:

- **块的顺序 / 标题** → 文件顶部的 `ORDER` 和 `TITLES` 两张表,不用动渲染代码。
- **某个模块要专属排版** → `customBlock()` 里加一个 `case <prefix>`,并把 prefix 加进 `hasCustom`;
  没有专属分支的模块自动走 `GenericBlock` 兜底(新装模块**不改代码就能上墙**)。
- **配色 / 宽度** → 文件上方的 `c*` 常量与 `PANEL_W`。

🔴 改完必须真机看一眼排版 —— 窗口在不在、在哪一层可以用 `CGWindowListCopyWindowInfo` 程序化验,
但**好不好看只能人眼判断**,别拿「进程在跑」当验收通过。

### Windows(Rainmeter 皮肤)

**铁律:禁止手改成品 .ini 的 Y 值。** 两条正道:

1. **改顺序 / 增删模块** → 改 `modules.lock.json` 的 `modules` 数组(或直接 `assemble --modules a,c,b`)重装配:
   ```
   python scripts/assemble.py --board <board> --size M --budget <height_budget> --modules clock-calendar,todo,weather --out <board>/Deskdash.ini
   ```
2. **对成品整体平移**(极少用) → `python scripts/shift_band.py <board>/Deskdash.ini <from_y> <dy> --dry` 先干看,再去掉 `--dry` 写盘。

改完**必跑四布局不变量**再部署:
```
python -m pytest tests/test_layout.py -q
powershell -ExecutionPolicy Bypass -File scripts/deploy_skin.ps1 -Board <board> -SkinName Deskdash
```
deploy 自动备份 5 份;用户说"恢复昨天的" → 从 `Documents\Rainmeter\Skins\Deskdash\Deskdash.ini.bak1..bak5` 取回。

---
