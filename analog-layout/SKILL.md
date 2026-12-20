---
name: analog-layout
description: "Draft a layout request, design an analog IC layout or review one using schematics, netlists or existing geometry. Use for floorplanning, matching, guard rings, signal and power routing, automatic via placement, compaction or physical connectivity checks. Covers bandgaps, differential pairs, current mirrors, OTA and op-amp circuits, Schmitt triggers, comparators, LDOs, charge pumps and converter subcircuits."
---

# Analog IC layout

Work on the requested task only. For analysis or review, leave the design unchanged. For a layout change, preserve the schematic intent, project constraints and any geometry the user has fixed. Distinguish proposals from measured results.

## Capture a request

Accept plain language. When asked for a form or help drafting a request, use the [layout request template](templates/layout-request.md) in the user's language. For a blank form, return just the copyable fields. Drafting a request does not authorize opening or changing a design.

For an actual task, use the supplied design and stopping point. Keep fixed items and requirements separate from permitted changes and preferences. Do not require the form or ask for facts already available in the project. Clarify only missing or conflicting details that affect the work. Blank fields do not grant permission to overwrite a view or extend the task.

For a local change, use the current revision. Freeze unrelated placements, pins and manual edits. Trace dependencies across the edit boundary, including returns and isolation. If fixing the issue requires moving a protected object, ask before expanding scope. Recheck the changed region and its neighbors and show the before/after measurements.

## Find the circuit or symptom

For a circuit-level decision, open the matching guide. For a known symptom go straight to the linked case. For a single generic check, skip to the design guides below. Cases distinguish observed failures, rejected options and planning comparisons. Netlists suggest checks, not physical results. Re-evaluate each dimension and device option for the active process.

| Circuit and design decisions | Case or source |
| --- | --- |
| [Bandgap references](circuits/bandgap.md) | [Shared collectors and short via ends](cases/bandgap.md) |
| [Differential pairs](circuits/differential-pair.md) | [Shared drains, slot width, gate spacing and open ring bars](cases/differential-pair.md) |
| [Current mirrors and bias](circuits/current-mirror.md) | [Splitting high-ratio outputs](cases/current-mirror.md) |
| [Operational transconductance amplifiers (OTA)](circuits/ota.md) | [Missing body pickups and misleading density](cases/ota.md) |
| [Two-stage and compensated amplifiers](circuits/opamp.md) | [Drain shorts and stacked via counts](cases/opamp.md) |
| [Schmitt triggers](circuits/schmitt-trigger.md) | [LVS match with spacing failures](cases/schmitt-trigger.md) |
| [Dynamic comparators](circuits/comparator.md) | Netlist only: Reset, regeneration and output polarity |
| [Low-dropout regulators (LDO)](circuits/ldo.md) | Netlist only: Feedback point and pass-gate ports |
| [ADC and DAC building blocks](circuits/data-converters.md) | Netlist only: Sampling feedback and current selection |
| [PLL charge pumps](circuits/charge-pump.md) | Netlist only: Steering switches and alternate loads |

## Choose the relevant guides

Read the guide for the decision at hand. Add other guides only when the task spans those decisions. Open a topic only for the indicated structure. The rows are not mandatory stages.

| Decision | Guide | Specific structures |
| --- | --- | --- |
| Identify critical nets, device counts and electrical constraints | [Circuit analysis](references/circuit-understanding.md) | |
| Place groups and reserve terminal access | [Floorplanning](references/floorplan.md) | [MOS drain sharing](references/topics/mos-drain-sharing.md), [BJT arrays](references/topics/bjt-array.md) |
| Choose unit patterns, check centroids and edge conditions | [Device matching](references/device-matching.md) | [Current mirrors](references/topics/current-mirror-array.md), [resistor arrays](references/topics/resistor-array.md) |
| Define isolation, wells, taps and ring clearances | [Guard rings](references/guard-ring.md) | |
| Connect terminals, plan shielding and compare routes | [Routing](references/routing.md) | [Differential pairs](references/topics/differential-pair-routing.md), [multi-terminal nets](references/topics/multi-terminal-routing.md), [power and returns](references/topics/analog-power-routing.md) |
| Generate contacts and vias, check cuts and enclosures | [Via design](references/via-design.md) | [Hierarchical vias](references/topics/hierarchical-vias.md), [capacitor plate access](references/topics/capacitor-access.md) |
| Reduce footprint or compare area and utilization | [Compaction](references/compaction.md) | |
| Check opens, shorts, geometry and design constraints | [Layout review](references/review.md) | [Module pin access](references/topics/module-pin-access.md) |

For example, a centroid check needs only the matching guide and actual unit positions and weights. Routing the same pair also requires the routing guide, its differential pair topic and the via guide for any layer changes.

## Shared design rules

- Use the active process rules and evaluated device geometry. Examples are comparisons, not design limits. If inputs are missing, identify the affected decision and give only what the available evidence supports.
- Use only necessary dummies. For [MOS row ends](references/device-matching.md), keep the core finger geometry and vary the legal finger count against a process- or project-specific width target. No universal width applies. For [poly resistor ends](references/topics/resistor-array.md), try short symmetric dummy lengths. Preserve active units, mandatory edge conditions and bias. These are starting choices, not process limits.
- For [hierarchical vias](references/topics/hierarchical-vias.md), resolve the net and geometry per occurrence, then choose the authorized cell that owns the connection. Never edit a shared master for a single occurrence.
- Prefer default automatic via placement in the intended same-net window. For [wire-to-via width matching](references/via-design.md), each wire must equal the width of the via metal on its own layer, measured across that wire. Check physical continuity, cut enclosure, centering, end alignment and fill separately.
- Trace physical connections through actual terminals, conductors, contacts and vias. Net names and labels establish intent only. Recheck affected paths and neighboring clearances after a change.
- Honor hard electrical, physical, matching, outline and utilization limits first. Compare eligible designs by minimum **whole-block area**, then higher useful utilization at equal area, then critical routing quality and simplicity. Do not enlarge a block for a higher percentage. State what was checked, what changed and what remains unverified. Never present a geometry review as signoff.
