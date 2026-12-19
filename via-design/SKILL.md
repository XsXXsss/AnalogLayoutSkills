---
name: via-design
description: "Use the layout tool's default automatic via placement and verify generated contacts, via arrays, enclosures, stacks, metal necks and MIM or MOM capacitor access."
---

# Via selection and array placement

Prefer the layout tool's built-in automatic via placement (Auto Via) with its default settings for the active process design kit (PDK) and project rules. Specify the net, layer pair or stack, permitted region, current, redundancy and matching requirements. Let the tool generate the via type, cut size, spacing, rows, columns and enclosures. Do not hard-code arrays or draw individual cuts.

## Generate and inspect vias

1. Select only the same-net conductors that need a connection. Limit placement to their permitted overlap. Exclude other nets, device internals and existing vias. Leave intentional crossovers unconnected.
2. Generate with the defaults first. Inspect the actual nets, layers, cuts, enclosures and nearby spacing. When checking support, use the conductors as they were before placement. Do not count the via's own metal as existing wire width.
3. If the tool misses a connection, places too few cuts or creates a neck, adjust the access point or widen the continuous wire and regenerate. If automatic placement does not support that contact or still fails, use a PDK-approved standard via or contact generator. If no compliant option is available, identify the gap and leave it unconnected.

For example, if two wide parallel supply lines need full via coverage, select the entire legal overlap. A single array at its center may establish continuity without filling the usable length.

## Select the placement region

- **Ends and corners:** Include actual truncation and end extensions. An intersection of centerlines does not guarantee support for both enclosures.
- **Crossings and T junctions:** Check the centerline intersection first. At a T, preserve the through wire and adjust the branch end. Check margins in both directions on each layer.
- **Parallel wires:** Use the actual overlap. For offset wires, the shared width may be less than the narrower wire.
- **Device terminals:** Center source/drain vias on the long axis of a narrow terminal. Fill the legal gate-contact span. A single row may still fit multiple cuts.
- **Existing contacts:** Reuse qualified device metal contacts. Overlap on different layers alone is not a connection. Check the full length of stacked wires where full coverage is required.
- **Via stacks:** Intersect the outer conductors and exclude intervening obstacles with clearance. Check every remaining region for intermediate metal, cuts and stacking permissions. Do not skip required contact layers.

Capacitor contacts may share a cut layer with ordinary routing vias. Before placing them, check [capacitor plate access](references/capacitor-access.md).

## Verify maximum legal fill

1. Transform terminal and routing shapes into their placed orientation. Account for neighboring cuts, opposite plates, foreign nets, wide-wire and end rules on both sides. Exclude notches from the available area.
2. For full fill, inspect the automatic result over the requested region. If maximality is unclear, compare permitted positions, via types, orientations and arrays using the process generator. Read the generated cuts and enclosures. Larger arrays may require different spacing. Cached results must match the process revision, options, parameters and orientation.
3. Support each enclosure with continuous same-net metal or a legal terminal on that layer. Document any permitted terminal or aligned-stack exceptions and prove coverage and continuity at each level.
4. Check cut spacing, minimum area, duplicates, necks, current capacity, redundancy and matching. Evaluate competing arrays jointly. Choose the highest legal cut count when full coverage is required.

Report any search limits. A default result, one orientation or a capped search does not by itself prove maximum fill. Do not claim electromigration compliance without current and derating data.

## Resolve space limits

Try another legal orientation or access point. Widen the full segment or move devices if needed. Never shift source/drain vias off axis, reduce enclosure or add isolated pads to create a narrow-wide-narrow dogbone.

Read back the final geometry. Report net, coordinates, layers, via type, orientation, rows, columns, cuts, supporting conductors, minimum margin and why larger arrays were excluded. Count placement sites and individual cuts separately. Keep device and ring contacts separate.
