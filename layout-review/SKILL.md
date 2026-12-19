---
name: layout-review
description: "Independently review analog layouts for opens, shorts, spacing, matching, shielding, supplies and hierarchical pin access. Separate observations from unverified claims. Read-only by default."
---

# Analog layout review

Check continuity and isolation separately. Every required endpoint of a net must be reachable, and distinct nets must remain isolated. For a differential input, verify the path to each gate and check for accidental connections between the inputs.

## Verify revisions and devices

Record the top cell, netlist and layout revisions, active rule set and design constraints. After a change, read the updated geometry. Old screenshots and reports cannot qualify a new revision. With screenshots alone, identify suspect areas and the measurements needed.

For each device check model, channel length, width convention, actual fingers, parallel units, orientation and terminal mapping. Include symmetric positions, child instances, dummies, body bias and power domains.

## Find opens and shorts

Identify each contact by hierarchy path, instance, terminal and site. Reconcile the endpoint list before tracing. Note intentional partitions and shorts.

Expand child cells, arrays, rings and vias. Trace actual conductors using the applicable connectivity rules. Check terminal overlap, cuts and both enclosures at each transition. Matching labels do not prove continuity. Do not treat resistive bodies, transistor channels or capacitor dielectrics as shorts. Check wells, substrate and body contacts separately.

| Finding | Evidence | Localization |
| --- | --- | --- |
| Open | Required endpoints of one net occupy disconnected conductors. | Pick a representative endpoint from each component and locate the missing wire, contact or via. |
| Short | One continuous conductor joins nets that should be isolated. | Trace the path to the first unintended contact. |

List floating metal without terminals separately. For [module pins](references/module-pin-access.md), check the transformed pin, child conductor and parent connection at the same location. Verify that edge pins reach the required boundary.

If a net has only logical assignments and a confirmed missing connection, report “logical only, physically unconnected” and locate the gap. If the export is incomplete, report “physical connectivity unverified” rather than declaring an open.

## Check geometry, matching and supplies

- Check width, spacing, corners, line ends, routing direction and grid by layer. Include well and implant edges, guard-ring seams and conditional spacing between via arrays and nearby wires.
- Compare device surroundings and paired routes. Verify the shield reference and longest gap. State whether parasitics and coupling were extracted.
- Find the narrowest sections of supply and return paths. Check current and voltage drop at worst-case operating conditions and temperature. Width alone cannot establish electromigration or voltage-drop compliance.

## Define what was measured

In a five-transistor OTA example, six external pins reached the boundary. Top-level routing contained 111 standard via sites with 3156 cuts. Count guard-ring contacts separately. Individual cuts are not routing transitions.

The example used a derived guard-ring template in an isolated test library. A metal path from ring to supply pin establishes only that path. Conduction through the well and substrate requires the appropriate extraction rules. Document the template's scope without claiming process signoff.

## Report findings

For each issue give net, endpoint, layer, coordinates, rule source, requirement, measurement, deviation and proposed fix. Mark it in an overview and detail view of the same revision. Include export time, visible layers and extent. Review groups, rings, gaps and duplicate trunks in the overview.

Separate passed, failed, unverified and inapplicable checks. State the tools and scope. Visual and geometric checks cannot replace design rule checking (DRC), layout versus schematic (LVS), parasitic extraction (PEX), post-layout simulation or EM/IR analysis. Do not run signoff for a preview request.

Compare candidates only under the same rules and constraints after hard requirements are met. Report footprint, gate and active utilization, routed shape count, length by layer, via sites and cuts. Explain the effect of compaction on critical routes.
