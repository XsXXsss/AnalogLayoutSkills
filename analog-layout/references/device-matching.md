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
- **Current mirrors:** A 1:2:4 ratio can use 1, 2 and 4 identical units. Keep each branch contiguous initially and verify the placed counts. For ratios, row splits and output ordering, see [current mirror arrays](topics/current-mirror-array.md).
- **Resistors:** Compare orientation, end contacts, series and parallel nodes, and heating. Check the centroid pattern separately from electrical order. See [resistor arrays and taps](topics/resistor-array.md).
- **Capacitors:** Compare plate orientation, fringe coupling, nearby wires and dummy bias.
- **BJTs:** Compare effective emitter area and thermal environment. Do not use the device bounding box to infer the ratio.

## Match edge conditions

Check models, channel dimensions, wells and body contacts. Compare distances to well edges, guard rings and heat sources, and compare overlying metal and nearby fill.

Locate the first and last active device along each row. Measure gate pitch, diffusion spacing and orientation relative to the adjacent dummy. A control device between the dummy and the active device on one side breaks equivalence. Identify the neighbors again after refolding or flipping a row.

Use the fewest dummy devices that protect the exposed edges. Do not add dummies to raise utilization. Ordinary control devices need none by default. For a matched row, try one small dummy at each exposed end, symmetric about the row. Do not add rows along the gate extension unless required.

### Choose the dummy finger count

Keep the core's model, **single-finger channel width** `W_f`, length, orientation and nearest gate pitch. Change only the dummy's legal integer finger count `nf` first. For one dummy at an end, `W_edge = nf × W_f`. With several required units, sum actual finger widths at that end. Exclude dummy fingers from the working device count. Never confuse effective channel width with footprint.

- `W_edge_target` is optional, local to the matched group, device option and process. Use the project target within the permitted process range, or an applicable process recommendation. A required minimum, finger parity or full replica is a constraint, not a preference. Flag conflicts.
- With a target, compare qualified counts near `W_edge_target / W_f`. Prefer the closest realized width; break equal-error ties with the smaller complete footprint, then fewer fingers. Without a target, start with the fewest legal fingers that protect the edge. There is no global width default.
- If the device parameter is total W, set that field to `nf × W_f` to preserve the core finger geometry. Read back the actual fingers; changing `nf` alone can silently change `W_f`. Recheck source/drain order and edge contacts after a parity change.

Example only: a local target of 1 µm and 0.5 µm fingers suggest two fingers. If one legal finger already exceeds the target, report the smallest qualified choice and its deviation. Do not narrow the finger or claim an exact match. Record target source, actual width, count and reason for any exception.

Evaluate both ends. Check gate coverage along the active edge, contact access, well proximity, stress, extraction and bias against a full-size control. If the small device cannot maintain the required environment, use the smallest qualified alternative, including a full replica when mandated. Preserve fixed dummies. Align both sides the same way; adding an unneeded column to fill a gap is not matching.

Connect gate, source, drain and required body contacts to safe potentials in the correct domain. If source and drain are already at the same safe supply, collect the gate fingers locally and use a short, uniform-width tie to a supplied terminal. Leave no floating gates.

When reducing a dummy from four fingers to two, keep the baseline. Compare nearest gate spacing, edge diffusion, well distance, stress and contact environment. Do not reduce fingers without approval if identical dummies are required. Removing one end or replacing it with fill does not establish matching.

## Compare paired routes

Compare corresponding terminals to collection points, then collection points to pins. For each segment check layer, length and width per layer, bends, via locations and cuts, and parallel exposure to neighboring wires. Identify the largest differences.

Do not pair a single-ended output with a mirror reference solely by position. Without a one-to-one mapping, report the two distributions separately. If dimensions or tolerances are missing, report measurable differences only. Electrical matching requires extracted resistance and capacitance differences, coupling and simulation under the relevant operating conditions.
