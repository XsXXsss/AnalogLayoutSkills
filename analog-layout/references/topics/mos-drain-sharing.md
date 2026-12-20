# Sharing an outer MOS drain

When two adjacent MOS units have facing drains on the **same schematic net**, compare a shared drain diffusion with separate diffusions joined by metal. A common source, equal voltage or matching device names do not establish a common drain.

## Two fingers per unit

Read the actual terminal order after placement. With drains on both outside edges, two units can share the facing pair:

```text
Separate    D G S G D  |  D G S G D
Shared      D G S G   [D]   G S G D
```

`[D]` is one drain region serving both units. Keep all four gate fingers and both source regions. If the outer terminals are sources, mirroring a symmetric two-finger unit will not turn them into drains. Use a supported drain-out option and check its terminal mapping, or keep the devices separate. Never relabel source and drain.

## Decide whether to abut

1. Resolve the nets through hierarchy. Check that the device variants, body bias, well, implants and isolation permit a common active region. Preserve each schematic device's total width, length, gate connections and multiplicity.
2. Use a qualified abutment or shared-diffusion option for the actual device. Derive pitch from the evaluated edges and contact pattern on the legal grid. Do not overlap ordinary device boxes, delete contacts by hand or assume zero active spacing permits sharing.
3. Check how the shared contact is generated. For example, one edge can supply the contacts and local metal while the other omits them. Leave room for the actual combined current, contact redundancy, vias and gate exits. If support is unknown or a required check fails, retain separate active regions at legal spacing.

## Verify the result

Apply the [layer-by-layer checks](../floorplan.md#check-shared-and-aligned-devices-layer-by-layer) before and after readback. Verify continuous drain active, distinct channels and source regions, and the intended contact pattern without duplicate or offset cuts. Trace both drain edges through the shared contact and local metal to the intended net. Check every remaining terminal for opens and unintended joins.

When a native four-finger device has the same geometry and terminal order, compare the corresponding masks after alignment. A matching outline alone does not prove correct device extraction. Compare the [complete footprint](../compaction.md), junction area and perimeter, and access resistance on both branches. Report unverified current capacity, extraction or parasitics separately.

See the [differential pair example](../../cases/differential-pair.md) for a layout that shares drains within each branch without joining the two outputs.
