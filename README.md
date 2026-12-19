# AnalogLayoutSkills

English · [简体中文](README.zh-CN.md)

Eight Codex skills for analog IC layout. Each skill is a standalone English Markdown guide. The [Chinese manual](README.zh-CN.md) is for readers and is not part of the installation.

Use the active design rules for layer choices, dimensions and via generation. Example measurements are not process limits.

| Skill | What it does |
| --- | --- |
| [circuit-understanding](circuit-understanding/SKILL.md) | Read a schematic or netlist, check device dimensions and identify critical nets. |
| [analog-floorplan](analog-floorplan/SKILL.md) | Plan placement, spacing, routing channels and [BJT arrays](analog-floorplan/references/bjt-array.md). |
| [device-matching](device-matching/SKILL.md) | Check matching in differential pairs, [current mirrors](device-matching/references/current-mirror-array.md) and [resistor arrays](device-matching/references/resistor-array.md). |
| [guard-ring](guard-ring/SKILL.md) | Plan guard rings, shared wells and substrate contacts. |
| [analog-routing](analog-routing/SKILL.md) | Route [differential pairs](analog-routing/references/differential-pair-routing.md), [multi-terminal nets](analog-routing/references/multi-terminal-routing.md), shields and [power and return paths](analog-routing/references/analog-power-routing.md). |
| [via-design](via-design/SKILL.md) | Use automatic via placement, check enclosures and review [capacitor plate access](via-design/references/capacitor-access.md). |
| [layout-compaction](layout-compaction/SKILL.md) | Identify what sets the layout boundary and compare area and utilization. |
| [layout-review](layout-review/SKILL.md) | Review opens, shorts, spacing, matching and [module pin access](layout-review/references/module-pin-access.md). |

## Install in Codex

Paste this into Codex:

```text
$skill-installer Install the eight skill folders listed in the README at https://github.com/XsXXsss/AnalogLayoutSkills. Skip docs/ and any skills already installed.
```

For a manual install or update, copy the complete skill folders, including any `references/` subfolders.

Try it: `$device-matching Check whether this differential pair shares a common centroid.`

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
