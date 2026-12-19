# AnalogLayoutSkills

8 个模拟 IC 版图设计技能 · Eight Codex skills for analog IC layout

| Skill | 用途 | What it does |
| --- | --- | --- |
| [circuit-understanding](circuit-understanding/SKILL.md) | 读网表，核对器件尺寸、镜像比例和关键网络。 | Checks device sizing, mirror ratios and critical nets against the schematic. |
| [analog-floorplan](analog-floorplan/SKILL.md) | 规划器件位置、朝向、间距和[双极管阵列](analog-floorplan/references/bjt-array.md)。 | Plans placement, spacing and BJT arrays. |
| [device-matching](device-matching/SKILL.md) | 检查差分对、[电流镜阵列](device-matching/references/current-mirror-array.md)和[电阻阵列](device-matching/references/resistor-array.md)的匹配。 | Checks matching in differential pairs, current mirrors and resistor arrays. |
| [guard-ring](guard-ring/SKILL.md) | 规划保护环，检查共井条件和衬底连接。 | Plans guard rings and checks shared wells and substrate contacts. |
| [analog-routing](analog-routing/SKILL.md) | 规划[差分布线](analog-routing/references/differential-pair-routing.md)、[多端汇线](analog-routing/references/multi-terminal-routing.md)、屏蔽及[电源与回流](analog-routing/references/analog-power-routing.md)。 | Routes differential pairs, multi-terminal nets, shields, supplies and returns. |
| [via-design](via-design/SKILL.md) | 检查孔阵列、金属包围和[电容极板接出](via-design/references/capacitor-access.md)。 | Checks via arrays, metal enclosures and capacitor plate access. |
| [layout-compaction](layout-compaction/SKILL.md) | 找出限制外框的器件和走线，比较面积与利用率。 | Identifies what limits compaction and compares area and utilization. |
| [layout-review](layout-review/SKILL.md) | 排查开短路、间距、匹配和[模块引脚](layout-review/references/module-pin-access.md)接线问题。 | Reviews opens, shorts, spacing, matching and module pin connections. |

## 在 Codex 中安装 / Install in Codex

将下面任意一段发到 Codex。手动安装或更新时，请复制完整目录，保留 `references/`。

Paste either prompt into Codex. For manual installs or updates, copy each full skill folder, including `references/` when present.

```text
$skill-installer 请安装以下仓库根目录下的 8 个 Skill，跳过已安装的。
https://github.com/XsXXsss/AnalogLayoutSkills
```

```text
$skill-installer Install the 8 skills in this repo’s root folders. Skip existing skills.
https://github.com/XsXXsss/AnalogLayoutSkills
```

安装后，试试：`$device-matching 帮我检查这对差分管是否共心。`

Try it: `$device-matching Check whether this differential pair shares a common centroid.`

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
