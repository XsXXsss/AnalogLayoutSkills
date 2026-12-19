# Multi-terminal routing

When parallel units of one schematic device span several rows, pairwise routes can duplicate wiring on the middle rows. Group access points by device and terminal before comparing routes for the group.

| Endpoint pattern | Candidate | What can rule it out |
| --- | --- | --- |
| One row with an existing same-net bus | Connect along the bus and exit near the destination. | A break or insufficient width for combined current. |
| Multiple rows with a common access column | One short branch per row to a continuous trunk. | No legal via on a middle row, a foreign net or a corridor reserved for another group. |
| Endpoints on opposite sides | Compare a single trunk with two symmetric trunks. | No legal merge point or worse parasitic imbalance. |

Mark each row's legal tap regions after accounting for clearance and both via enclosures. Intersect the available columns across rows, then check continuity between them. If there is no common column, move the exit or merge in stages. A legal tap on each row alone does not establish a through route.

Trace from the proposed exit to every parallel unit, including middle rows and extra mandatory pins. Check each intended layer transition. Test local collection without relying on other devices' wiring. A later same-net detour can mask a missing local tap.

## Four-row comparison

One bandgap example compared 47 local groups:

| Measure | Pairwise links | Shared trunk |
| --- | ---: | ---: |
| Path records | 423 | 235 |
| Via records | 282 | 188 |
| Via sites, deduplicated within each group by layer pair and position | 200 | 188 |
| Total centerline length (µm) | 1362.72 | 1198.72 |

The old plan recorded some sites more than once. The new plan removed 94 via records but only 12 distinct candidate sites. These are local routing comparisons, not measurements of overall area or parasitic reduction.
