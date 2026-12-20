# Layout compaction and area utilization

The leftmost and rightmost physical shapes set the width. To shrink a layout from the right, bring every shape on the old right edge inward. Moving only the upper groups does not reduce width if the bottom row or a supply rail still sets that edge.

## Find the available movement

For analysis-only requests, leave the layout unchanged. Identify which devices, pins, rails and rings may move. Preserve matching, isolation, process and operating requirements. A screenshot can suggest areas to measure but cannot establish distances or physical connectivity.

1. Expand instances and arrays. Identify the devices, wells, rings, line ends, via enclosures and pins that set each boundary. Compare the lower-layer footprint with the all-layer boundary.
2. Reserve room for crossing wires, vias, return paths, heat sources and noise isolation. For opposed edges along the movement axis, `available movement = measured gap − required clearance`. A negative result means the gap is already insufficient.
3. Check all relevant same-layer and cross-layer rules and terminal access. Take the smallest allowed displacement and round down to a legal grid step. Consider intervening obstacles and rerouting needs, not just the final position.
4. Compare whole-group shifts, changes in row count or orientation and permitted refolding at constant total width. Regenerate device geometry after changes. Recheck terminals, vias, wells and rings. Follow modified routes to both ends, including stationary taps, and recheck spacing and matching.

## Measure area and utilization

- `area reduction = (original area − new area) / original area × 100%`. Use the same boundary definition and units for both versions.
- `utilization = area of the union of gate and active masks / layout bounding-box area`. Map process layers by function. Include rotations, reflections, array spacing and wire ends. Subtract holes in rings. Count overlaps once and use actual shapes rather than device bounding boxes.

State whether rings, dummies and passives are included and report their contributions. The denominator must be positive and utilization must not exceed 100%. If a process lacks corresponding layers, name a separate metric. With bounds alone, compare only area.

Reject hard violations first. Compare footprint, purpose of remaining gaps, routing shapes, critical paths and parasitic costs. Distinguish measurements from estimates and unverified items.

## Choose between legal layouts

Compare the same circuit, rules, required structures, interfaces and stage of completion. Follow the user's explicit constraints. A width limit, isolation requirement, matching tolerance, current budget or mandatory utilization floor is a pass/fail condition. Keep unverified candidates separate.

1. **Minimize the area of the complete layout.** Compare width × height on the physical grid, before rounding for display. A smaller block wins even if its utilization is lower, provided it still meets all limits. Moving a group inside the same outline is not an area reduction.
2. **At equal area, prefer higher useful utilization.** Use the same mask definitions. Explain changes from sharing, boundary devices or fill. Do not reward extra material with no electrical or manufacturing purpose. If the required structure has changed, compare against another candidate meeting that requirement.
3. **Break remaining ties by routing quality.** Compare the worst critical branch, then routed shapes, layer changes and length. Keep mandatory shielding and redundant cuts. Do not combine these in a weighted score that allows a larger block to win on density.

Illustration: with a required floor of 60%, a 96-area-unit block at 64% beats a 100-unit block at 72%. At equal area and comparable structure, 72% wins. A 95-unit block at 59% is ineligible. These numbers are examples, not default rules.

## More coverage without a smaller footprint

In one bandgap comparison, moving devices and adding symmetric load-array dummies increased the gate and active union by 253.452 µm². Utilization rose from 50.70% to 52.58%, but both footprints were 13473.888 µm². Area reduction was 0%.

Conversely, permitted contact sharing can reduce the union area while leaving the outer boundary unchanged. Report local width saved, total footprint change and working device count separately. Added fill does not count as compaction.

## Bandgap example with a smaller footprint

In a separate comparison, the two upper wells were 13.36 µm apart. The middle-row gap between the resistor and amplifier rings was 17.80 µm. Moving the upper-right load and right-hand differential pair left did not shrink the footprint because four bottom MOS rows and the rails still set the width.

Each bottom row held nine working devices and a four-finger dummy at each end. Removing one dummy column would save 10.86 µm but leave unequal edge environments.

The trial kept all eight dummies, changing each from four fingers to two at the same length and finger width. Each dummy shrank from 10.94 µm to 5.86 µm, saving 5.08 µm per end.

After checking active spacing, the two upper groups moved left by 10.16 µm with their wells and rings. The rails and differential buses were shortened. A ground line moved clear of the output. The startup circuit reused the load's supply trunk. Three right edges aligned at 110.70 µm, the upper well gap was 3.20 µm and the startup group retained space for crossings and return paths.

| Measured quantity | Original | Trial |
| --- | ---: | ---: |
| Bounding box (µm) | 120.86 × 95.79 | 110.70 × 95.79 |
| Area (µm²) | 11577.1794 | 10603.9530 |
| Gate and active union (µm²) | 7068.3976 | 6858.1976 |
| Utilization | 61.05% | 64.68% |

Area fell by 8.41%. Using unrounded areas, utilization increased by about 3.62 percentage points. The working device count was unchanged. Recheck edge stress, mirror error, parasitics and drift before accepting smaller dummies. This option is unsuitable where identical dummies are mandatory.
