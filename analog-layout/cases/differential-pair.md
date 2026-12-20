# Differential pairs — cases

## Shared outer drains on two-finger devices — measured

In `ABBA / BAAB / BAAB / ABBA`, only the middle pair of each row [shared its facing drains](../references/topics/mos-drain-sharing.md). Each output had two shared regions. The four gate fingers at each join remained intact, with one contact column instead of two. The active, gate, implant, contact and first-metal masks matched a native four-finger reference at all four joins.

Compared with the same two-finger units placed separately, local pitch fell **18.52%**, but the routed block area fell **2.91%**. Both branches retained a common centroid and the outputs stayed separate in the geometry check. These are measurements from one layout, not target values. Current capacity, extracted matching, full DRC and LVS were not verified.

## Less area, too wide for the original slot — measured

Sixteen active units changed from four rows of four to two rows of eight. Area fell 23.7%, but width rose 64.5%. Both branches retained the same centroid. Select the smaller layout in an unconstrained outline; reject it if the old width is fixed.

## Gate contact clearance — corrected

Two opposing end contacts missed the spacing requirement. Moving each inward by half the shortfall kept both cuts and avoided widening two column pitches. Check legal gate overlap, both enclosures and mirrored conditions. This does not authorize moving source/drain vias off axis.

## Ring divider stopped short — observed

A completed run left gaps at both ends of a substrate bar. Reconstruct the rendered active edges from the template and actual cap style. For this required butt joint, the corrected edges met without overlap. Check metal, implant and cuts independently.

[Design guide](../circuits/differential-pair.md)
