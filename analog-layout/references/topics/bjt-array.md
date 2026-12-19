# BJT arrays and collector contacts

List each group's effective emitter area, operating current, base net and collector net. Map the terminals to the native contact rings, wells and substrate taps. Do not infer potential from color or device type.

## Placement and temperature gradients

For a 1:8 effective emitter-area ratio using identical units, try the smaller branch at the center of a 3 × 3 array and the larger branch around it. Weight centroids by effective emitter area. Recalculate the ratio for different unit sizes or parallel counts. Current density also depends on bias: divide each branch current by its effective area.

Compare positions near the top, bottom and amplifier. Check distances from each unit to heat sources such as power and startup devices. Compare base and emitter wiring resistance. Even with coincident centroids, the center and perimeter may cool differently. Without thermal analysis, report only placement and environmental differences.

## Check abutment on each axis

Keep a baseline with separate devices and externally connected collectors. Consider sharing only when the collectors (C) are on one net, wells and biases are compatible and the process permits abutting these contacts.

1. Preserve every native ring and recognition layer. Find the collector bands on horizontally and vertically adjacent devices after orientation transforms. The permitted pitches may differ.
2. Inspect active, implants, cuts and metal at each seam and where four devices meet. Permission to merge material does not permit duplicate cuts. Reject a pitch that overlaps cuts, violates spacing or changes device recognition.
3. Trace every collector through the common region to its bias. Check bases (B) and emitters (E) separately. Exclude unintended C-to-B or C-to-E connections and premature merging of separate terminals. An outer isolation ring cannot replace the native rings.

In a nine-device bandgap example, the collector active and metal each formed one connected region. Base and emitter metal each retained nine separate regions. Other devices still set the module boundary after the array shrank. This was a local geometry check. Verify the path to the power pin, legal cuts at seams and extracted device count and area ratio separately.
