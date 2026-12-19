# Multi-output current mirror arrays

Map each output to its actual units before placing branches. An array can have the correct total width while two outputs are swapped or an entire parallel group is missing from a branch.

## Calculate unit counts per branch

Choose identical units of the same model and channel length under comparable bias conditions. Divide each branch's total target width, including all parallel devices, by the width of one unit. If the result is not an integer, change the unit or confirm an allowed decomposition. Never round a single branch independently. Count different models, cascodes and switches separately.

In one 14-output mirror, the reference used two units. Every branch had two parallel groups:

| Branch | Units per group | Total for both groups | Drain destination |
| --- | ---: | ---: | --- |
| Reference | 1 | 2 | Reference node, tied to the common gate as specified |
| Each 2× output | 2 | 4 | Its own output |
| Each 4× output | 4 | 8 | Its own output |
| Each 8× output | 8 | 16 | Its own output |

The example used 98 active units in 7 rows of 14. One dummy at each row end brought the placed count to 112. Exclude dummies from ratios. Unit counts establish geometric ratios, not current accuracy. Operating points and voltage drop still matter.

## Place the reference and outputs

- Compare a reference near the bias entry with one near the center. The first can shorten the sensitive reference connection. The second can shorten the longest gate path. Compare gate lengths, coupling and source return drops.
- Keep each parallel group contiguous and neighboring groups of one output together. A 16-unit branch does not fit in one row of 14. Try two aligned blocks of 8 in adjacent rows, with a dedicated drain channel for that output.
- Compare interleaving if gradient requirements justify it. Recalculate centroids from actual active unit coordinates. Include the cost of extra cross-row wiring and layer changes.

## Trace each output

In schematic port order, list: output name → schematic device → parallel group and row/column → drain bus → pin. Trace backward from each pin. Include every required unit and exclude other outputs. Tie drains to gates only where specified. In complementary arrays verify both bias networks and source returns before checking which outputs should join.
