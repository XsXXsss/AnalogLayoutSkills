# Via selection and array placement

Prefer the layout tool's built-in automatic via placement (Auto Via) with its default settings for the active process design kit (PDK) and project rules. Specify the net, layer pair or stack, permitted region, current, redundancy and matching requirements. Let the tool generate the via type, cut size, spacing, rows, columns and enclosures. Do not hard-code arrays or draw individual cuts.

## Match wire width to via metal

For a metal-to-metal via, the width check has exactly two conditions:

- Lower wire width = width of the via's lower metal.
- Upper wire width = width of the via's upper metal.

Measure each face perpendicular to its own wire after orientation: Y span for a horizontal wire, X span for a vertical wire. Compare in database units. Use the wire's width before merging it with the via metal. Do not use a cut, the cut array or the combined via bounding box. The two wires need not have the same width. A wider wire is still a mismatch on that face.

This check does not require matching lengths, coincident endpoints or full polygon containment. Check physical continuity, process enclosure of cuts, centering and end alignment separately. If a side has no wire, report that side as not applicable and check the actual terminal or intermediate landing separately.

## Acceptance checklist

Check the actual saved geometry in this order. A required check with missing data stays unverified. Report routing quality separately from manufacturing compliance.

| Check | Requirement |
| --- | --- |
| Electrical intent | Both faces must belong to the intended net, layer pair and domain. Trace the complete physical path. Leave intentional crossovers and the opposite capacitor plate untouched. |
| Native generation | Use the active process generator. Reuse device and ring contacts. Never make room by resizing cuts, weakening spacing or editing native masters. |
| Cuts and enclosures | Check every cut, pitch, array separation, edge rule, enclosure on both layers and clearance to other nets. Include existing cuts and adjacent stacks. |
| Wire-to-via width | Compare each wire only to the via metal on that same layer. Both width differences must be zero. |
| Current and redundancy | Meet the required cut count, current limit and return capacity at every level. Check the worst loaded branch; equal sharing is not guaranteed. |
| Full fill | Where specified, maximize legal cuts over each usable overlap, including long parallel runs. A filled center patch is insufficient. Verify the result after generation. |
| Position and finish | Center ordinary orthogonal arrays on the track intersection. Finish a branch at the far rail edge. Check both ends at a bend. Preserve the through wire. |
| Matching and stacks | Compare corresponding sites, layer sequence, array orientation, cut count and nearby metal. Check all intermediate landings and each layer transition separately. |

### Bind the project rules before routing

Look up the minimum cut count, allowed orientations and stack combinations, full-fill policy, edge tolerances and exceptions for each net class. Do not assume one process's array or line width.

For example, a project may require **at least two cuts** per ordinary analog transition and guard-ring pickup, plus full legal fill. When it also requires two cuts across the wire, size a horizontal wire for two cut rows and a vertical wire for two columns using the evaluated enclosures. Two cuts along the wire do not satisfy a transverse two-cut rule. A permitted local gate exception may use one row across the wire; still fill along its length. Single-cut use needs an explicit exception and evidence that no larger legal option fits.

Select wire widths and a legal via together. If they do not match, try another supported configuration or adjust the continuous wire within its design limits. Report any remaining mismatch. Do not compromise current or spacing requirements.

## Generate and inspect vias

For designs with instances, first follow [automatic via placement across hierarchy](topics/hierarchical-vias.md). Resolve each endpoint and existing via by instance path, including array indices. Verify the write scope before running the tool.

1. Select only the same-net conductors that need a connection. Limit placement to their permitted overlap. Exclude other nets, device internals and existing vias. Leave intentional crossovers unconnected.
2. Generate with the defaults first. Inspect the actual nets, layers, cuts, enclosures and nearby spacing. Read back the two generated metal widths independently.
3. If the tool misses a connection, places too few cuts or creates a neck, adjust the access point or widen the continuous wire and regenerate. If automatic placement does not support that contact or still fails, use a PDK-approved standard via or contact generator. If no compliant option is available, identify the gap and leave it unconnected.

For example, if two wide parallel supply lines need full via coverage, select the entire legal overlap. A single array at its center may establish continuity without filling the usable length.

## Select the placement region

- **Ends and corners:** Include actual truncation and end extensions. An intersection of centerlines does not guarantee support for both enclosures.
- **Crossings and T junctions:** Check the centerline intersection first. At a T, preserve the through wire and adjust the branch end. Check margins in both directions on each layer.
- **Parallel wires:** Use the actual overlap. For offset wires, the shared width may be less than the narrower wire.
- **Device terminals:** Center source/drain vias on the long axis of a narrow terminal. Fill the legal gate-contact span. A single row may still fit multiple cuts.
- **Existing contacts:** Reuse qualified device metal contacts. Overlap on different layers alone is not a connection. Check the full length of stacked wires where full coverage is required.
- **Via stacks:** Intersect the outer conductors and exclude intervening obstacles with clearance. Check every remaining region for intermediate metal, cuts and stacking permissions. Do not skip required contact layers.

Capacitor contacts may share a cut layer with ordinary routing vias. Before placing them, check [capacitor plate access](topics/capacitor-access.md).

## Separate process enclosure from route finish

Neither check below establishes a width match.

1. **Cut enclosure.** Check every cut against the process requirements on each face, including directional and array-dependent rules. Use the actual generated faces, not a single bounding box around both.
2. **Route finish.** For two straight perpendicular routes, construct the full crossing rectangle from the vertical wire's left/right edges and the horizontal wire's bottom/top edges. Both wires should cover it. Center the cut-array envelope on the intersection of the track axes. At a T, terminate the branch flush with the far edge of the through wire. At an elbow, align both ends; leave through wires intact. Measure the rendered ends, including cap extensions. Never derive the target from an already shortened overlap.

**Wire ends at any metal pair.** If a wire ends at a via, its rendered end must be flush with the far edge of the connected metal on the other layer, measured along the incoming wire. For example, a horizontal M2 branch arriving from the left ends at the right edge of M1. Use the actual local conductor before including via metal, not the via center, enclosure or cell bounds. Apply the same test to every transition of a stack. At a ring, use the contacted strip; for a child terminal, use the transformed access conductor. For parallel runs align common terminating ends and retain through routes. Keep any independent continuation to a terminal, pin or required matching span.

Check for both shortfall and protrusion. If reaching the edge would violate clearance, move the access or conflicting track first. Re-evaluate automatic vias in the changed overlap and verify both widths and neighboring nets after readback.

For an upward branch, the signed shortfall is `horizontal top − branch top`. Positive means short, negative means protruding. Aim for zero shortfall and zero offset on both axes. Snap to the closest legal grid position and record unavoidable residuals. Compare opposite cut margins **on the same axis**, not all four margins on unequal-width wires.

Treat route finish as a separate design requirement, not a foundry rule. If a keepout, boundary, asymmetric enclosure or required extension conflicts, move the junction or replan the route. Report any unresolved exception. Do not remove required cuts or compromise spacing to improve symmetry. Do not extend frozen device fingers, rings, staggered stacks or parallel overlaps as though they were T junctions. See the [measured bandgap case](../cases/bandgap.md).

## Verify maximum legal fill

1. Transform terminal and routing shapes into their placed orientation. Account for neighboring cuts, opposite plates, foreign nets, wide-wire and end rules on both sides. Exclude notches from the available area.
2. For full fill, inspect the automatic result over the requested region. If maximality is unclear, compare permitted positions, via types, orientations and arrays using the process generator. Read the generated cuts and enclosures. Larger arrays may require different spacing. Cached results must match the process revision, options, parameters and orientation.
3. Check actual contact to the intended wire, terminal or intermediate landing on each layer. Do not count neighboring metal or a pin label as a connection.
4. Check cut spacing, minimum area, duplicates, necks, current capacity, redundancy and matching. Evaluate competing arrays jointly. Choose the highest legal cut count when full coverage is required.

Report any search limits. A default result, one orientation or a capped search does not by itself prove maximum fill. Do not claim electromigration compliance without current and derating data.

## Resolve space limits

Try another legal orientation or access point. Widen the full segment or move devices if needed. Never shift source/drain vias off axis, reduce enclosure or add isolated pads to create a narrow-wide-narrow dogbone.

Read back the final geometry. Report net, coordinates, layers, via type, orientation, rows, columns, cuts, wire and via-metal widths per layer, minimum process margin and why larger arrays were excluded. Count placement sites and individual cuts separately. Keep device and ring contacts separate.
