# Capacitor plate access

For each plate identify the terminal, external net, accessible layers and permitted via regions. Transform terminals, plates and internal cuts with the instance. Track shield and substrate terminals separately. Their names do not establish a connection to the bottom plate.

## MIM: identify the electrode each cut reaches

The two plates normally overlap in projection. In some processes the same cut layer connects different conductors inside and outside a dedicated electrode region. Check the device and process connectivity rules before treating a cut as an ordinary routing via.

For example, a native cut above the bottom plate may connect a wire to a dedicated upper electrode without touching the bottom plate. Adding a cut in the same electrode region for a bottom-plate route could short the plates. Use the designated bottom-plate extension and change layers only in its legal window. Do not infer the destination of a new cut without the device rules.

## MOM: trace the fingers layer by layer

Interleaved fingers on the same layer may belong to opposite plates. Trace each pin through its fingers, buses and native vias to accessible metal. Check each cut and both enclosures. Reuse existing access at the target layer. Do not bridge adjacent fingers or insert cuts in apparent gaps.

For new external vias, use the tool's default automatic placement only within confirmed terminal access windows. Never select the entire capacitor. If the tool cannot distinguish the internal electrodes, use the process-approved access structure.

## Recheck after routing

- Expand the opposite plate's conductors by applicable spacing on every layer. Check new wires, pins and both via enclosures. Check cuts separately for intrusion into restricted electrode regions.
- Trace each external route back to its native terminal. Verify continuity within each plate and isolation between the plates before and after routing. Check any intentional schematic short specifically at its designated location.
- Record the minimum clearance, layer and limiting shape. If no via fits, try a different exit or move the device. Do not edit internal fingers or cuts.
