# BJT arrays and collector contacts

List each group's effective emitter area, operating current, base net and collector net. Map the terminals to the native contact rings, wells and substrate taps. Do not infer potential from color or device type.

## Placement and temperature gradients

For a 1:8 effective emitter-area ratio using identical units, try the smaller branch at the center of a 3 × 3 array and the larger branch around it. Weight centroids by effective emitter area. Recalculate the ratio for different unit sizes or parallel counts. Current density also depends on bias: divide each branch current by its effective area.

Compare positions near the top, bottom and amplifier. Check distances from each unit to heat sources such as power and startup devices. Compare base and emitter wiring resistance. Even with coincident centroids, the center and perimeter may cool differently. Without thermal analysis, report only placement and environmental differences.

## Check abutment on each axis

A closed collector OD ring can have a C-shaped M1 contact. The open side may touch the next device only at its two ends. Measure the actual shared polygons and cut positions in both directions, not the overlap of their bounding boxes.

Keep a baseline with separate devices and externally connected collectors. Consider sharing only when the collectors (C) are on one net, wells and biases are compatible and the process permits abutting these contacts.

1. Preserve every native ring and recognition layer. Find the collector bands on horizontally and vertically adjacent devices after orientation transforms. The permitted pitches may differ.
2. For a shared collector strip, align both edges of the facing collector active (OD) bands. For identical symmetric rings, start with the outer OD span minus one band width, separately on each axis. A connected but offset strip is only partial overlap. Apply the [layer-by-layer checks](../floorplan.md#check-shared-and-aligned-devices-layer-by-layer) to CT, M1 and all other affected layers. If the pitch fails, use a supported shared structure or separate collectors with metal ties.
3. Trace every collector through the common region to its bias. Check bases (B) and emitters (E) separately. Exclude unintended C-to-B or C-to-E connections and premature merging of separate terminals. An outer isolation ring cannot replace the native rings.

In a nine-device bandgap example, the collector active and metal each formed one connected region. Base and emitter metal each retained nine separate regions. Other devices still set the module boundary after the array shrank. This was a local geometry check. Verify the path to the power pin, legal cuts at seams and extracted device count and area ratio separately.
