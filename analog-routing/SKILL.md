---
name: analog-routing
description: "Plan analog terminal access, differential and multi-terminal routing, shielding, power and returns. Compare layouts for detours, duplicated trunks and unnecessary layer changes."
---

# Analog signal and power routing

Reuse existing same-net metal first. If a row of drains already shares a bus near its output pin, extend that bus directly. Change layers when obstacles, spacing, current or matching constraints rule out the simpler route.

Reserve space for supplies and returns, differential inputs, high-impedance feedback, shields and edge pins. A short ordinary connection should not force a critical net into a detour.

## Route device terminals

Transform the actual device geometry and identify every terminal shape and mandatory subterminal required by the device definition. Shapes with the same pin name may be physically separate inside the device. Connect fingers and parallel units of one device first, then other devices in the group, then other groups and pins.

- **Gates:** Use existing metal contacts when available. If only polysilicon is present, extend it out of this row at uniform width, support the contact enclosure and avoid adjacent gates. Collect fingers locally on low metal unless spacing to drains, sources or the ring prevents it.
- **Sources and drains:** Center vias on the long axis of the terminal. Escape away from the gate access area. If a terminal is too narrow, widen the continuous access segment as permitted, not just the metal under the via.
- **Current mirrors:** Collect all reference drains before tying them to the common gate. Route each output separately, preferably with one trunk per branch. Keep distinct outputs isolated and provide a complete source return.

For multiple access points, compare direct row connections, one trunk and symmetric dual trunks using [multi-terminal routing](references/multi-terminal-routing.md). Check opens, shorts, spacing and enclosure at each group. Local connections must not depend on later trunks to complete them.

## Route differential pairs

Gate crossovers depend on which branch owns each adjacent device. In `A B B A`, both middle units belong to B. Do not cross at the center merely for symmetry. Check the `A|B` and `B|A` boundaries. Route directly where possible and use permitted layers where a crossover is needed.

Compare layers, bends, via locations and cuts on both sides. Consider routing both drains toward one side and the tail in the opposite direction. Follow the actual circuit for single-ended mirror loads. See [differential pair routing](references/differential-pair-routing.md) for facing rows, drain fanout and tail connections.

Where equal metal coverage is required, derive a common span from the terminals and planned via sites of both branches. Identify matching extensions and their parasitic cost. Mark the cost unverified until extraction.

## Set widths, clearances and endpoints

Take the largest width required by process minima, via enclosure, current, matching and signal constraints. Round up to a legal width. Follow process direction, grid, spacing and contact rules. For layer changes, prefer the tool's default automatic via placement in the intended same-net overlap. Check both generated enclosures and the full region for maximum legal fill.

Use continuous paths for constant-width wiring and avoid acute angles. Derive endpoints from actual end extensions, outermost terminals, branches and via enclosures, including planned vias. Remove unused stubs. Prefer the lowest legal metal for local connections.

For parallel tracks:

`edge clearance = center spacing − (width 1 + width 2) / 2`

Meet via, spacing and current requirements before distributing extra width according to current. Keep matched tracks of equal current equally wide where possible. Mirror the entire gate, source and drain track set for facing matched rows.

To measure source/drain coverage, project the selected source/drain metal onto the actual source/drain terminals. Divide the intersection area by the union area of the terminals. Include end extensions, count overlaps once and exclude gate and unrelated wiring. Report the worst row and the overall ratio. This is not layout utilization. If the target cannot be met, explain the limit rather than shrinking via arrays.

## Special nets

- **Shields:** Identify the aggressor and protected span. Check reference potential, return, longest gap, symmetry and added capacitance. Track parallel exposure between clocks and high-impedance nets separately.
- **Resistor strings:** Map each tap to the netlist after any flip. Prefer short links between adjacent sections inside the array. Never use the resistive body as a short.
- **Capacitors:** Identify each plate's access. Expand the opposite plate on each layer by the required clearance. Keep external wires, pins and via enclosures out of this region. Plates may overlap in projection while remaining electrically separate.
- **Supplies and ground:** Compact blocks may use local overlap between row feeds and upper rails. Intersect the lower feed and upper rail, exclude obstacles and their clearances on each intervening layer, then place transition metal and connect each adjacent layer pair.

For large arrays, compare a distributed grid. Verify each row's supply and return in its own domain. Do not assume uniform current sharing between wires or cuts. See [power and return paths](references/analog-power-routing.md) for topology selection and missed via regions.

## Compare alternatives

Pins must overlap same-net metal on the correct layer. Where edge access is required, approach from inside without enlarging the boundary with upper metal.

Hold placement fixed and reject incomplete, shorted or noncompliant candidates. Compare routed shape count (`path + rect + polygon`), length per layer, bends and highest layer used. Count via sites and cuts separately. Account for native device metal, ring metal and pin markers separately.

Identify duplicate trunks and the largest differences between paired routes. Report the obstructing layer and clearance deficit for each detour. If an array does not fit, try moving the tap, changing the collector location or using another permitted layer. A blocked path does not prove the net is unroutable.

With incomplete data, provide a routing proposal without inventing dimensions or current margins.
