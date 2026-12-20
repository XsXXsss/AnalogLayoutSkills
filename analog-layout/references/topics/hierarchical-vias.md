# Automatic via placement across hierarchy

[Via design](../via-design.md) · [Module pin access](module-pin-access.md)

**Read geometry across the hierarchy. Write only to the cell responsible for this connection.** Keep the design hierarchical. Display depth, the active window and edit-in-place mode do not determine which cell receives a via.

## Choose the owning cell

| Connection | Where to place the via |
| --- | --- |
| Two local wires | Route in their cell. Still check nearby geometry and existing vias above and below it. |
| Parent route to a child or deeper port | Place in the routing parent. Require a legal interface at every boundary. Do not reach through an intermediate cell to internal metal. |
| Siblings, separate branches or array elements | Use the nearest permitted common ancestor with legal access to both endpoints through their ports. |
| Internal to one child | Edit the child only if it is in scope and the change is intended for every use of that cell. |
| Parameterized device, guard ring, read-only block or fixed IP | Reuse native contacts. Add external vias in the caller only at permitted access regions. Preserve the master. |

**Check reuse before writing.** The owning cell may itself be instantiated multiple times. For a change limited to one occurrence, look farther up the path for an exposed interface that permits that connection without affecting the rest. If none exists, stop and identify the interface change or separately authorized variant needed. Do not reach into private metal from the top to work around sharing.

## Before placement

1. **Resolve the net.** Identify both endpoints by full instance path, array indices or bus bit, terminal and local net. Follow port bindings, global or inherited connections and voltage domains at every level. Check every required subterminal. Equal local names can map to different parent nets and different names to the same net. Connect only intended junctions.
2. **Use one coordinate system.** Compose array offsets, rotations, reflections, translations and any applicable scale along each path. Normalize database units. Transform actual conductors, access windows, existing vias and obstructions together. Measure width across each transformed wire. Instance bounds, labels and pin markers cannot substitute for conductors.
3. **Find usable regions.** Intersect the real conductors with their allowed access windows. Search beyond each site by the applicable rule clearances. Include parents, neighbors, inaccessible internal metal, hidden layers, blockages and existing cuts. Check each disjoint region. Same-layer connections need no via. For a stack, check each transition, reuse qualifying levels and add only missing ones. Different layer pairs at the same point are distinct.

## Generate and check

Transform the site and its allowed region back to the owner's local coordinates. Check grid and orientation. Prefer default automatic placement within that region. If the tool cannot see nested conductors or obstacles, trial the transformed geometry in an isolated copy and reproduce the result with an approved process generator in the owner. Do not copy temporary conductors into the design. If net, access, geometry or write scope cannot be established, withhold placement and name the affected instance and reason.

Read back added, changed and removed objects. For each affected occurrence check the net, position, wire-to-via width on each face, cut enclosure, spacing and physical path. Confirm unrelated occurrences are unchanged. Record both endpoint paths, owning cell and view, local and top coordinates, layer pair and the reason for each addition, reuse or omission. Running the same check again should not add duplicate vias.

**Example:** Two instances of one cell expose `OUT`, mapped to `OUTP` and `OUTN`. To connect only `OUTP`, place a via in the parent at the first instance's actual port. Do not repeat it on the mirrored second instance merely because another wire crosses there.
