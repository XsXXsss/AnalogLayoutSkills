# Bandgap: three different meanings of “connected”

## Common net, separate collectors — measured before and after

In a nine-unit array all collectors already reached the same return. Excluding top-level wiring revealed **nine** separate collector active regions and **nine** collector metal regions. Copying the pitch from an older trial put contacts from neighboring devices on top of each other.

Keep the center unit fixed. Compare horizontal and vertical pitches using the current master, including diagonal neighbors. In the revised layout the native collector bands overlapped without coincident cuts. All 12 shared sides and all 36 device pairs were examined. Collector active and metal each formed **one** region. Bases and emitters each retained nine native regions on both layers. Base and collector joined the return only through intended routing. The two emitter nets stayed distinct.

This is geometry evidence. Check device recognition, isolation, allowable abutment and the extracted ratio separately. Other arrays still set the boundary. Sharing the material reduced the union of active and gate masks without changing the footprint.

## Legal support, short wire ends — measured before and after

The original vertical branches stopped at the via metal, inside wider horizontal rails. All 1,425 sites had support on both faces, yet **61 of 196** upper-level orthogonal junctions fell short of the far edge.

Use the full rail width to set each branch end. Keep every through wire, the original via types and the cut arrays. Rechecking the saved geometry found no short ends or off-center arrays at the 196 junctions. This is a [route finish check](../references/via-design.md), not a DRC result.

**Width recheck.** Only 20 of those 196 junctions matched wire and via-metal widths on both layers. At one emitter tap the lower wire was wider than the via's lower metal while the upper widths matched. Extending the end did not change either width. The script selected the layer pair and tried columns then rows in one orientation using the overall via bounds. The process generator drew the standard vias; this was not default automatic placement.

## A top-only search misses 27 access sites — measured

Of 761 vias between the first two routing metals, 600 had both a top-level wire and a device terminal underneath, 134 had only top-level wiring and **27 relied solely on child terminal metal**. These counts exclude the via's own metal. The last group included 18 return and nine emitter access sites. A top-only search would incorrectly report no lower conductor there.

Follow [hierarchical via placement](../references/topics/hierarchical-vias.md) to inspect actual conductors and bindings per occurrence. The same drain terminal name on one device type mapped to ten different parent nets. Do not batch connections by terminal name. This checks saved geometry, not the automatic generator.

## Smaller array, larger block — rejected alternatives

A two-row load conserved active and dummy counts but made the block wider. A taller resistor frame preserved the ratio and coincident centroids but increased the height. Compare complete outlines with routing access before selecting either. For a different trial that shortened both bottom-row edges, see [compaction](../references/compaction.md).

[Bandgap design](../circuits/bandgap.md)
