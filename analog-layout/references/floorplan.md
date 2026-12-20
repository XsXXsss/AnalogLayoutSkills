# Analog floorplanning and device spacing

Reserve room for terminal access as well as manufacturing clearance. When MOS rows face each other, place gate contacts, source/drain vias and substrate taps together in the channel plan. If the two inputs cannot escape independently, adjust row spacing or orientation.

## Place functional groups

Confirm device counts, body bias, matching and isolation for each group. Place terminals that need short connections close together, considering supplies, pins and heat sources. Reserve channels for high-impedance nodes, differential inputs and feedback first.

| Circuit | Placement options | Check |
| --- | --- | --- |
| Differential input stage | Compare a single interdigitated row with two facing rows. | Fit both gate tracks and any crossover. If a ring or tap blocks the vias, consider outer gate access. Keep exits for both drains and the common source. |
| Five-transistor OTA | Place the input pair between the tail and mirror load, or put two groups side by side. | Compare tail and mirror gate lengths and the height of separate guard rings. Distinguish the reference node from the single-ended output. |
| Two-stage amplifier | Face the relevant compensation plate toward the high-impedance interstage node. | Route the plates separately. Keep the large-swing output away from the inputs and the supply return out of matched routing channels. |
| Bandgap reference | Place the bias array along a long edge and startup devices near the injection point. Try the BJT array above or below the MOS rows. | Compare with a central placement for MOS row continuity, wire length, isolation and thermal gradients. |

For a 1:8 effective emitter-area ratio using identical units, try one BJT at the center and eight around it. Check heat sources, base and collector connections, resistor ratios and tap order. Compare separate devices with shared collector contacts using the horizontal and vertical checks in [BJT arrays](topics/bjt-array.md).

Keep units of each ordinary mirror branch together unless gradient or precision requirements justify interleaving. Use [small MOS end dummies](device-matching.md) only where needed. For poly resistors, try [short end strips](topics/resistor-array.md). Rotate the edge roles with the array. Track dummies used only to complete a shape separately. Reserve safe bias connections for both kinds.

When complementary groups share a channel, consider facing gates and drains inward and sources toward their supplies. Verify the actual transformed terminals. Do not swap source and drain. Adjust row order or access direction if a cascode blocks an exit. Keep unrelated precision groups in separate rings.

## Find the minimum placement pitch

Transform devices, terminals, contacts and wires into one coordinate system on the manufacturing grid. Use physical mask edges, not markers or device bounding boxes.

For a horizontal pair of rectangles with overlapping vertical projections that must remain separate:

`minimum horizontal pitch = right edge of the left device − left edge of the right device + required clearance`

Measure each edge relative to its own placement origin. Evaluate all relevant layers, including wires and via enclosures. Round the largest requirement up to the next legal grid point. Report the limiting layer, measured clearance and rule minimum.

- Merge like implants or equal-bias wells only when process and isolation rules permit. Implant merging does not authorize shared active. For facing drains on the same net, compare [MOS drain sharing](topics/mos-drain-sharing.md) with separate placement.
- Allow room for gate contacts, source/drain escapes, both via enclosures and body taps. Do not accidentally join gates across rows.
- Include the widest ring material and any well or implant fill. Check corners, diagonal edges, line ends, wide wires, long parallel runs and mask coloring separately.

## Check shared and aligned devices layer by layer

Before accepting a placement and after reading it back, expand each affected occurrence through all child cells, evaluated devices and via masters. Apply array offsets, mirrors and rotations on the manufacturing grid. Inspect actual polygons at every horizontal and vertical seam, end and four-way corner. Matching outlines or a continuous net do not prove alignment.

- **Shared or aligned:** Identify the intended edges and allowed sharing for each layer. Measure both edge offsets and overlap along the seam. Full coincidence requires matching outlines in the shared region; a partial overlap is not alignment.
- **Separate:** Measure the nearest edge gap against the applicable rule, including ends, corners, wells, implants, gates, isolation and device recognition layers. Check unrelated terminals even when the adjacent material may merge.
- **Contact stack:** Check active (OD), every contact cut (CT), first metal (M1) and any higher connections independently. Compare cut size, row and column positions, pitch, spacing and enclosure on both sides. Identify duplicate cuts before unioning shapes. Accept coincident cuts only if the process explicitly allows them and the resulting mask is verified. Reject partially overlapping cuts.

Record each instance pair, layer, intended relationship, measured offset or gap, rule and worst location. Recheck after changing pitch, orientation or parameters. If geometry or rules are unavailable, leave the seam unverified.

## Size routing channels

Measure the clear width across the route at each bottleneck. Add both side clearances, all wire widths and the gaps between wires. Recompute locally at gate contacts and layer changes using the actual metal enclosures. The two sides may require different clearances.

For a single gate bus of local width `w` in a gap `g` with required clearances `s_left` and `s_right`, the shortfall is `max(0, w + s_left + s_right − g)`. Use the width including contact or via support at the limiting section. If the channel can be widened by shifting a row, round the required shift up to the placement grid and include its end dummies and isolation strip.

A row shift widens one channel and narrows the other. If the opposite side lacks margin, compare reversing the access direction, reordering rows or refolding devices. Recheck both sides, not the average width.

## Compare alternatives

Keep a baseline. For permitted changes to parallel units or fingers, verify total width, channel length, model, bias and matching ratios per device. Reject hard violations before comparing footprint, useful area, reserved space, longest critical route and expected via count.

Report group members, coordinates, orientations, ring extents, exits and remaining channel capacity. Recalculate after moving anything. Without measured geometry, give relative positions and estimates only. Mark unrouted nets as “logical only, physically unconnected.” For partial routes identify the missing segments or vias.
