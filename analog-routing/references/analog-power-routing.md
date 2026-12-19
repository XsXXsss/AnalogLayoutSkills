# Power and return paths

For each domain, identify the supply input, operating current, return terminal and physical taps on each row. Count supply and ground rows separately. A continuous row split into several drawing objects counts once. Collinear segments separated by a gap are not one conductor.

## Choose a topology

- **Local connection:** If every row feed overlaps its target rail sufficiently, connect through the intervening layers within that overlap. If a row falls short, compare moving its exit with repositioning the rail.
- **Distributed grid:** For rows beyond direct reach or excessive drop on a single path, compare multiple vertical straps and horizontal rails. Check each row for one-sided feeds that leave a narrow wire carrying most of the remote load.

Check any required project topology first. Row count helps screen options but cannot replace current and voltage-drop analysis.

## Inspect the entire overlap

For a lower feed and an upper rail separated by a transition layer, check the full overlap. For a larger stack, repeat the clearance and via checks on each intervening layer.

1. Intersect the lower feed with the upper rail using their actual shapes. Starting with existing transition metal would hide regions where the transition is missing.
2. On the transition layer, expand other nets' wires, via enclosures and obstacles by their required clearances. Subtract these regions. Inspect each remaining connected window and record slivers too narrow for a legal array.
3. Place transition metal where direct stacking is allowed. Prefer the tool's default automatic via placement. Generate and check the arrays below and above the transition metal separately. The tiers may fit different cut counts. Where stacking is restricted, check space for staggered vias.
4. Compare all required regions with the actual transition metal and via sites at each tier. For a grid, verify every required same-net crossing. Never connect a supply to a crossing ground line.

If a foreign vertical wire divides an overlap into two windows, a maximum array in the left window may establish continuity while leaving the right one empty. When both must be filled, verify local cut count and overall coverage separately.

## Find current bottlenecks

Trace the path from supply entry through branch points and loads to the return. Identify shared narrow sections, weak via arrays and the most distant loads. Check current and voltage drop under worst-case operating, temperature and derating conditions. Do not split current equally across unequal parallel resistances. Without loads or process limits, report geometry only.
