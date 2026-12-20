# Differential pairs

Identify the two input gates, the common source node, the true body return and each load. The tail is not necessarily ground. Decide whether the next block needs two outputs or a mirror reference and a single-ended output.

1. Keep the same total channel width per owner. Compare one row, facing rows and a folded array under the actual width and height limits. In `ABBA` and `BAAB` rows, consider [sharing the outer drains](../references/topics/mos-drain-sharing.md) of the middle `BB` and `AA` units respectively. Verify the drain nets first. Keep the two outputs separate and balance shared edges, contact capacity and junction geometry across branches.
2. Calculate [weighted centroids](../references/device-matching.md) in both axes. Compare edge neighbors and orientation separately. A rotation that exchanges branches is not a symmetry of each branch.
3. Mark changes of gate ownership along each row before placing contacts. Use the [crossover guide](../references/topics/differential-pair-routing.md). Pair corresponding gate and drain paths from terminal to load; report the worst imbalance, not just total length.
4. If only the exit changes, keep the array fixed. Recheck the affected tail, ring joins and matched routes.

[Case notes](../cases/differential-pair.md)
