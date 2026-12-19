# AnalogLayoutSkills

English · [简体中文](README.zh-CN.md)

One Codex skill for analog IC layout: [`$analog-layout`](analog-layout/SKILL.md). Its English entry point selects from eight design guides and eight specialist topics as needed. The [Chinese manual](README.zh-CN.md) is for readers and is not installed.

## Install in Codex

Paste this into Codex:

```text
$skill-installer Install the analog-layout folder from https://github.com/XsXXsss/AnalogLayoutSkills
```

For manual installation, copy the entire `analog-layout/` folder, including `references/topics/`. If upgrading from the eight standalone skills, keep a backup of any local edits and move the old skill folders outside the skills directory. Use `$analog-layout` for all tasks.

Try it: `$analog-layout Check the centroid and edge conditions of this differential pair.`

## Design guides

| Guide | When to use it |
| --- | --- |
| [Circuit analysis](analog-layout/references/circuit-understanding.md) | Read a schematic or netlist, check device dimensions and identify critical nets. |
| [Floorplanning](analog-layout/references/floorplan.md) | Plan placement, spacing, routing channels and [BJT arrays](analog-layout/references/topics/bjt-array.md). |
| [Device matching](analog-layout/references/device-matching.md) | Check matching in differential pairs, [current mirrors](analog-layout/references/topics/current-mirror-array.md) and [resistor arrays](analog-layout/references/topics/resistor-array.md). |
| [Guard rings](analog-layout/references/guard-ring.md) | Plan guard rings, shared wells and substrate contacts. |
| [Routing](analog-layout/references/routing.md) | Route [differential pairs](analog-layout/references/topics/differential-pair-routing.md), [multi-terminal nets](analog-layout/references/topics/multi-terminal-routing.md), shields and [power and return paths](analog-layout/references/topics/analog-power-routing.md). |
| [Via design](analog-layout/references/via-design.md) | Use automatic via placement, check enclosures and review [capacitor plate access](analog-layout/references/topics/capacitor-access.md). |
| [Compaction](analog-layout/references/compaction.md) | Identify what sets the layout boundary and compare area and utilization. |
| [Layout review](analog-layout/references/review.md) | Review opens, shorts, spacing, matching and [module pin access](analog-layout/references/topics/module-pin-access.md). |

Use the active design rules for layer choices, dimensions and via generation. Example measurements are not process limits.

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
