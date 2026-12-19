---
name: device-matching
description: "Design or review matching in differential pairs, current mirrors, resistor, capacitor and BJT arrays. Check centroids, interdigitation, taps, edge dummies and paired routes."
---

# Device matching and common-centroid layout

Check the weighted centroids of the actual devices. An ABBA sequence specifies order, not a common centroid.

## Calculate the centroids

Expand each instance and array with its actual translation, rotation and reflection. Compute the x and y coordinates for each branch separately, excluding dummies.

`centroid coordinate = Σ(unit coordinate × weight) / Σ(weight)`

Use equal weights for identical units. For unequal devices, choose a weight appropriate to the matching objective, such as effective channel width for MOS devices of equal length or effective emitter area for BJTs.

Consider four equally weighted units in one row, with A and B denoting the two branches:

| Left to right | A | B | B | A |
| --- | ---: | ---: | ---: | ---: |
| Center x (µm) | 0 | 2 | 5 | 8 |

The x centroids are `(0 + 8) / 2 = 4 µm` for A and `(2 + 5) / 2 = 3.5 µm` for B. They differ by 0.5 µm despite the ABBA order.

Report total weight per branch, the x and y differences, and the unit farthest from each centroid. A common centroid can reduce sensitivity to first-order gradients. It does not predict electrical offset.

## Choose an arrangement

Identify the devices and tolerances that matter for current ratio, input offset or temperature drift.

- **Differential pairs:** Compare one row of `ABBA`, two rows of `AB/BA` or four rows of `AB/BA/BA/AB`. Check pitch, orientation, access and row ends. Verify process support for reflections. Never swap source and drain for visual symmetry.
- **Current mirrors:** A 1:2:4 ratio can use 1, 2 and 4 identical units. Keep each branch contiguous initially and verify the placed counts. For ratios, row splits and output ordering, see [current mirror arrays](references/current-mirror-array.md).
- **Resistors:** Compare orientation, end contacts, series and parallel nodes, and heating. Check the centroid pattern separately from electrical order. See [resistor arrays and taps](references/resistor-array.md).
- **Capacitors:** Compare plate orientation, fringe coupling, nearby wires and dummy bias.
- **BJTs:** Compare effective emitter area and thermal environment. Do not use the device bounding box to infer the ratio.

## Match edge conditions

Check models, channel dimensions, wells and body contacts. Compare distances to well edges, guard rings and heat sources, and compare overlying metal and nearby fill.

Locate the first and last active device along each row. Measure gate pitch, diffusion spacing and orientation relative to the adjacent dummy. A control device between the dummy and the active device on one side breaks equivalence. Identify the neighbors again after refolding or flipping a row.

Where edge protection is needed, start with matching dummies at both ends. Ordinary controls need not have dummies. Connect gate, source, drain and required body contacts to safe potentials in the correct domain. If source and drain are already at the same safe supply, collect the gate fingers locally and use a short, uniform-width tie to a supplied terminal. Leave no floating gates.

When reducing a dummy from four fingers to two, keep the baseline. Compare nearest gate spacing, edge diffusion, well distance, stress and contact environment. Do not reduce fingers without approval if identical dummies are required. Removing one end or replacing it with fill does not establish matching.

## Compare paired routes

Compare corresponding terminals to collection points, then collection points to pins. For each segment check layer, length and width per layer, bends, via locations and cuts, and parallel exposure to neighboring wires. Identify the largest differences.

Do not pair a single-ended output with a mirror reference solely by position. Without a one-to-one mapping, report the two distributions separately. If dimensions or tolerances are missing, report measurable differences only. Electrical matching requires extracted resistance and capacitance differences, coupling and simulation under the relevant operating conditions.
