# AnalogLayoutSkills

8 个模拟 IC 版图设计技能 · Eight Codex skills for analog IC layout

| Skill | 用途 | What it does |
| --- | --- | --- |
| [circuit-understanding](circuit-understanding/SKILL.md) | 读原理图和网表，找出匹配器件和关键网络。 | Identifies matched devices and critical nets in schematics or netlists. |
| [analog-floorplan](analog-floorplan/SKILL.md) | 规划器件分组、位置、朝向和间距。 | Plans device groups, placement, orientation and spacing. |
| [device-matching](device-matching/SKILL.md) | 检查差分对、电流镜等器件的排列和匹配。 | Checks placement and matching in differential pairs and current mirrors. |
| [guard-ring](guard-ring/SKILL.md) | 规划保护环，检查井和衬底的连接。 | Plans guard rings and checks well and substrate connections. |
| [analog-routing](analog-routing/SKILL.md) | 规划信号线、电源线和屏蔽线的走法。 | Plans signal, power and shield routing. |
| [via-design](via-design/SKILL.md) | 按工艺规则确定过孔数量，检查金属包围。 | Checks via counts and metal enclosure against process rules. |
| [layout-compaction](layout-compaction/SKILL.md) | 找出多余留白，缩小版图面积。 | Finds unused space and ways to shrink the layout. |
| [layout-review](layout-review/SKILL.md) | 审查版图，排查开路、短路、间距和匹配问题。 | Reviews the layout for opens, shorts, spacing and matching issues. |

## 在 Codex 中安装 / Install in Codex

将下面任意一段发到 Codex 对话框即可。 / Paste either prompt into Codex chat.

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
