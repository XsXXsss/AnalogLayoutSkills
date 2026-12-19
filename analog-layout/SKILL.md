---
name: analog-layout
description: "Design or review analog IC layouts from schematics, netlists or existing geometry. Use for floorplanning, matching, guard rings, signal and power routing, automatic via placement, compaction or physical connectivity checks."
---

# Analog IC layout

Work on the requested task only. For analysis or review, leave the design unchanged. For a layout change, preserve the schematic intent, project constraints and any geometry the user has fixed. Distinguish proposals from measured results.

## Choose the relevant guides

Read the guide for the decision at hand. Add other guides only when the task spans those decisions. Open a topic only for the indicated structure. The rows are not mandatory stages.

| Decision | Guide | Specific structures |
| --- | --- | --- |
| Identify critical nets, device counts and electrical constraints | [Circuit analysis](references/circuit-understanding.md) | |
| Place groups and reserve terminal access | [Floorplanning](references/floorplan.md) | [BJT arrays](references/topics/bjt-array.md) |
| Choose unit patterns, check centroids and edge conditions | [Device matching](references/device-matching.md) | [Current mirrors](references/topics/current-mirror-array.md), [resistor arrays](references/topics/resistor-array.md) |
| Define isolation, wells, taps and ring clearances | [Guard rings](references/guard-ring.md) | |
| Connect terminals, plan shielding and compare routes | [Routing](references/routing.md) | [Differential pairs](references/topics/differential-pair-routing.md), [multi-terminal nets](references/topics/multi-terminal-routing.md), [power and returns](references/topics/analog-power-routing.md) |
| Generate contacts and vias, check cuts and enclosures | [Via design](references/via-design.md) | [Capacitor plate access](references/topics/capacitor-access.md) |
| Reduce footprint or compare area and utilization | [Compaction](references/compaction.md) | |
| Check opens, shorts, geometry and design constraints | [Layout review](references/review.md) | [Module pin access](references/topics/module-pin-access.md) |

For example, a centroid check needs only the matching guide and actual unit positions and weights. Routing the same pair also requires the routing guide, its differential pair topic and the via guide for any layer changes.

## Shared design rules

- Use the active process rules and evaluated device geometry. Examples are comparisons, not design limits. If inputs are missing, identify the affected decision and give only what the available evidence supports.
- Prefer the layout tool's default automatic via placement within the intended same-net access region. Check the generated cuts, support on both sides and coverage. A successful command does not prove full fill or connectivity.
- Trace physical connections through actual terminals, conductors, contacts and vias. Net names and labels establish intent only. Recheck affected paths and neighboring clearances after a change.
- Reject violations of electrical, matching, isolation and manufacturing constraints before optimizing area or route count. State what was checked, what changed and what remains unverified. Never present a geometry review as signoff.
