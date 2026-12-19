---
name: circuit-understanding
description: "Analyze analog schematics or CDL/SPICE netlists for layout. Identify matched groups and critical nets; reconcile MOS widths, fingers, parallel units and mirror output ratios."
---

# Circuit analysis and layout constraints

Trace current paths in each operating mode. Identify devices that belong together, connections to keep short and devices whose position or orientation can change.

## Identify circuit groups

Confirm the top cell, netlist revision, units, subcircuit pin order and supply domains. Keep full instance paths. Distinguish local names, ground aliases and intentional shorts. For MOS subcircuits, read the declared pin order instead of assuming D, G, S, B.

- **Differential pair:** Trace both inputs to their common tail branch. Identify the load on each drain. Symmetric placement alone does not establish a differential pair.
- **Current mirror:** Separate reference and output branches. In a simple MOS mirror the reference drain connects to the common gate. Each output has its own drain. A shared gate alone does not establish a mirror.
- **Bandgap reference:** Check the effective emitter-area ratio, base and collector paths, resistor taps, amplifier input polarity, startup injection point and high-impedance control nodes.

For each mirror output, list its reference, ratio, parallel count and output net in schematic port order. In complementary mirrors, check the two bias networks separately. Match outputs by connectivity, not by their left-to-right order.

Check cascode, shutdown, feedback and compensation paths in each operating mode. Distinguish both capacitor terminals, the bottom plate and any shield reference.

## Reconcile MOS widths

Check how the model defines `W`. Here `nf` is the finger count per device and `m` is the parallel multiplier. For `W = 16 µm, nf = 4, m = 2`:

| Meaning of W | Total channel width | Result |
| --- | --- | ---: |
| Width of one whole device | `m × W` | 32 µm |
| Width per finger | `m × nf × W` | 128 µm |

In the first case each finger is 4 µm wide. The schematic parameter `m = 2` does not prove that two devices exist in the layout.

Expand arrays and hierarchy. Map every placed unit to its schematic device and sum the widths of its actual fingers, excluding dummies. Do not multiply the sum by `nf` or `m` again. An extra finger in one branch cannot compensate for a missing finger in another.

For planar MOS processes that define channels by gate and active overlap, union each mask separately and intersect the results. For rectangular channels, measure length along current flow and width across it. The longer edge is not necessarily the width. For corrected widths, nonrectangular channels or fin devices, use the model and extraction rules. Distinguish drawn and effective dimensions.

Change finger count or parallel decomposition only when permitted. Refold matched branches together, preserving model, length, terminal mapping and ratios. Equal total width does not preserve junction capacitance, gate resistance, noise or offset.

## Report

List each device's model, voltage rating, terminals, dimensions, target and actual counts, and the source of each value. For each group, give the ratio, symmetry axis, allowed orientations, isolation and adjacency requirements. Explain which connections a proposed placement shortens.

For each critical net, list endpoints, permitted layers, operating current and conditions, return path, shield reference and parasitic limits. Separate schematic facts, requirements and inferences. Flag missing values and defer conflicting decisions. Without process data, give relative guidance only. An analysis request does not authorize creating libraries or drawing layout.
