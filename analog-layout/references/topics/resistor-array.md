# Resistor arrays and taps

Placement sets the environment of each segment. The netlist sets the connection order. Check them independently. A common centroid does not prove that the taps are correct.

## Ratio and placement

Use unit segments of the same model, dimensions and orientation. Compute resistance from each branch's actual series and parallel topology. Account separately for contacts and end effects. Segment count alone gives the nominal resistance ratio only for equivalent series arrangements of identical units.

One bandgap array uses 10 rows and 6 columns. D denotes perimeter dummies. A and B are active units:

```text
D D D D D D
D B B B B D
D B B B B D
D B B B B D
D B A A B D
D B A A B D
D B B B B D
D B B B B D
D B B B B D
D D D D D D
```

There are 28 B units, 4 A units and 28 excluded dummies. With uniform pitch, equal weights and the lower-left unit center as origin, both centroids are at `(2.5 × column pitch, 4.5 × row pitch)`. B reaches closer to the edges. Compare end conditions, heat sources and self-heating. Handle dummies according to the process and bias requirements.

## Short poly dummies at the two ends

For vertical poly strips, distinguish the top and bottom ends from the two side columns. Rotate these roles with the array.

- At each exposed end that needs protection, try one symmetric row of **short-L poly dummies**. Keep the strip width, column centers, orientation and required gap to the active end. Keep the inner edges in place and pull in the outer edges. Do not copy the full active length by default.
- Use the shortest qualified length that preserves end shape, minimum area, contacts, marking layers, required loading and extraction treatment. Use the process-supported dummy structure. A non-device poly strip and a contacted dummy resistor are not interchangeable. Preserve required terminal ties.
- Side protection follows the working length where needed. Check corners for double placement. Re-evaluate the actual end structures, adjacent taps, isolation and footprint; shorten the frame only if the surrounding routes still fit.

Never trim an active segment or move an electrical tap to absorb the change. The uniform-pitch example above describes an old arrangement, not a requirement for full-size end rows. After resizing, use actual active centers for centroid checks.

## Connect by node

1. Identify each segment's start, end and intermediate taps from the netlist. After rotation or reflection, locate terminals by identity, not by apparent top or bottom position.
2. Follow the series order from one end. Prefer short internal links between adjacent segments. Size wire widths and ends for the full tap windows. Check opposite terminals, neighboring columns and rings for accidental bypasses.
3. Join the two ends of parallel units separately. Use a closer equivalent exit only after the corresponding terminals are physically connected and no separate sensing requirement applies. Preserve designated voltage sense points.
4. For a blocked tap, compare alternate exits, same-layer detours and layer changes. Include both via enclosures and reserve space for longer branches that must pass through.

List the active series segments and parallel counts between consecutive taps. Even when total resistance is correct, a misplaced tap can give the wrong divider ratio.
