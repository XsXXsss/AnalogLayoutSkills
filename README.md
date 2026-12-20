# AnalogLayoutSkills

English · [简体中文](README.zh-CN.md)

One analog IC layout skill: [`$analog-layout`](analog-layout/SKILL.md). Look up a circuit or a specific design problem. The installed skill is in English; the [Chinese manual](README.zh-CN.md) is for reading.

## Install in Codex

Paste this into Codex:

```text
$skill-installer Install the analog-layout folder from https://github.com/XsXXsss/AnalogLayoutSkills
```

For manual installation, copy the entire `analog-layout/` folder, including all subdirectories. If upgrading from the eight standalone skills, keep a backup of any local edits and move the old skill folders outside the skills directory. Use `$analog-layout` for all tasks.

Use plain language. For example: `$analog-layout Review collector sharing and via ends on this bandgap. Leave the layout unchanged.`

Use the [request template](analog-layout/templates/layout-request.md) only if useful.

## Browse by circuit

Meet hard requirements first. **Minimize the whole footprint before comparing useful utilization at equal area.** Then compare critical routes and routing complexity. Cases distinguish measurements from planning and rejected options. Netlist examples are not verified layouts.

| Circuit and design decisions | Case or source |
| --- | --- |
| [Bandgap references](analog-layout/circuits/bandgap.md) | [Shared collectors and short via ends](analog-layout/cases/bandgap.md) |
| [Differential pairs](analog-layout/circuits/differential-pair.md) | [Shared drains, slot width, gate spacing and open ring bars](analog-layout/cases/differential-pair.md) |
| [Current mirrors and bias](analog-layout/circuits/current-mirror.md) | [Splitting high-ratio outputs](analog-layout/cases/current-mirror.md) |
| [Operational transconductance amplifiers (OTA)](analog-layout/circuits/ota.md) | [Missing body pickups and misleading density](analog-layout/cases/ota.md) |
| [Two-stage and compensated amplifiers](analog-layout/circuits/opamp.md) | [Drain shorts and stacked via counts](analog-layout/cases/opamp.md) |
| [Schmitt triggers](analog-layout/circuits/schmitt-trigger.md) | [LVS match with spacing failures](analog-layout/cases/schmitt-trigger.md) |
| [Dynamic comparators](analog-layout/circuits/comparator.md) | Netlist only: Reset, regeneration and output polarity |
| [Low-dropout regulators (LDO)](analog-layout/circuits/ldo.md) | Netlist only: Feedback point and pass-gate ports |
| [ADC and DAC building blocks](analog-layout/circuits/data-converters.md) | Netlist only: Sampling feedback and current selection |
| [PLL charge pumps](analog-layout/circuits/charge-pump.md) | Netlist only: Steering switches and alternate loads |

## Design guides

| Guide | When to use it |
| --- | --- |
| [Circuit analysis](analog-layout/references/circuit-understanding.md) | Read a schematic or netlist, check device dimensions and identify critical nets. |
| [Floorplanning](analog-layout/references/floorplan.md) | Plan placement, spacing, routing channels, [MOS drain sharing](analog-layout/references/topics/mos-drain-sharing.md) and [BJT arrays](analog-layout/references/topics/bjt-array.md). |
| [Device matching](analog-layout/references/device-matching.md) | Check matching in differential pairs, [current mirrors](analog-layout/references/topics/current-mirror-array.md) and [resistor arrays](analog-layout/references/topics/resistor-array.md). |
| [Guard rings](analog-layout/references/guard-ring.md) | Plan guard rings, shared wells and substrate contacts. |
| [Routing](analog-layout/references/routing.md) | Route [differential pairs](analog-layout/references/topics/differential-pair-routing.md), [multi-terminal nets](analog-layout/references/topics/multi-terminal-routing.md), shields and [power and return paths](analog-layout/references/topics/analog-power-routing.md). |
| [Via design](analog-layout/references/via-design.md) | Check [hierarchical via placement](analog-layout/references/topics/hierarchical-vias.md), wire-to-via widths and [capacitor plate access](analog-layout/references/topics/capacitor-access.md). |
| [Compaction](analog-layout/references/compaction.md) | Identify what sets the layout boundary and compare area and utilization. |
| [Layout review](analog-layout/references/review.md) | Review opens, shorts, spacing, matching and [module pin access](analog-layout/references/topics/module-pin-access.md). |

Use the active design rules for layer choices, dimensions and via generation. Example measurements are not process limits.

[Codex Skills](https://learn.chatgpt.com/docs/build-skills) · [MIT License](LICENSE)
