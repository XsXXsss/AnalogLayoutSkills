# Differential pair routing

Identify both inputs, actual drain destinations and the common tail from the schematic. Reserve space for both inputs together. With a single-ended mirror load, the reference and output serve different functions. Do not force equal drain lengths.

## Exchange gate tracks in facing rows

Read both rows in the same physical direction after applying the placement transforms. For example:

```text
Upper   A | B   B | A
Lower   B | A   A | B
```

If each gate taps the track nearest its row, the tracks exchange positions at the two marked boundaries. Ownership does not change between the middle columns. No center crossover is needed. For outer gate access, derive transitions from the actual access order.

Check the complete entry, crossing and exit for both routes. Cross the two nets on distinct conductive layers. Place vias only where each net changes layers. At the second exchange, consider reversing the layer assignments to balance lengths and via counts. Allow room for source/drain access and substrate taps. A crossover that fits an empty channel may not fit between devices.

If the gate bridges occupy the symmetry axis, try keeping each local bend on one allowed metal and passing the other net straight across it on a different layer. Alternate the inner and outer connections between facing pairs. Do not join the two inputs at the crossing. Check the extra parallel coupling and compare via counts and lengths per layer.

## Connect drains and the common tail

Prefer feeding the common tail on the pair's symmetry axis. Compare left and right source-to-tap distances row by row. If the current-source array has another axis, consider shifting between the arrays so each has a centered feed.

Try routing both drains toward one side and the tail toward the other. Connect every finger in each row. Compare resistance from each side's sources to the common node. Check any narrow section carrying the combined current. Trace every drain through its branch, trunk and final connection to the correct output pin.

With an explicit pairing, compare corresponding terminals by layer length, width, transitions, parallel exposure and shielding. Otherwise sort each side by transition count, then path length, both ascending. Compare equal ranks only with equal endpoint counts and consistent measurements. Sorting does not establish device pairs.

## A shorter route can increase imbalance

In a comparison with 16 drain endpoints per side, device positions, row wiring and output pins stayed fixed. Only drain trunks and transfers changed.

| Planned metric | Option 1 | Option 2 |
| --- | ---: | ---: |
| Longest drain-to-pin path (µm) | 42.142 | 36.324 |
| Largest length difference at equal rank (µm) | 8.916 | 9.214 |

Option 2 shortened the longest path but increased the largest equal-rank difference by 0.298 µm. Keep option 1 if that metric must not increase. These are geometric comparisons. Evaluate electrical mismatch with extracted resistance, capacitance and coupling.
