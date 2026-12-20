# Module pins and parent routing

Locate the child's formal terminal and physical pin by instance path. Confirm the parent net mapping. For repeated cells, apply each instance's rotations, reflections, translations and array offsets, not just those of the first occurrence.

For a layer change, follow [hierarchical via placement](hierarchical-vias.md) before choosing where to write the via.

## Check the contact region

Where pin markers are separate from manufacturing metal, transform the real pin and conductors into parent coordinates. Any specified access window must lie within the designated pin. Use the applicable layer and purpose mapping to find the common area at the interface:

`contact region = legal pin window ∩ child conductor ∩ parent metal on the same layer`

Require positive area and all applicable minimum contact conditions. For a direct parent via, check the actual enclosure on the interface side and trace the cuts to the other side.

For example, the child wire may cover only the left end of a pin marker and the parent wire only the right end. A gap between the two wires remains open even though both touch the marker. Enlarging the marker or moving the label does not bridge the gap.

## Check edge pins

Compare allowed edges from the existing trunk. Consider parent routing direction, pin spacing, via access and the surroundings of both differential branches. If a ring or supply blocks the nearest edge, compare other legal exits.

For a fixed boundary, approach it from inside with both conductor and pin. Include line-end extensions and via enclosures. Do not extend metal outside the intended boundary and then claim edge access against the enlarged outline. Internal interfaces need only meet their specified access window.

For each pin, report instance path, terminal, parent net, access layer, contact region and any disconnected side. Without actual child metal, only the logical mapping can be confirmed. Physical continuity remains unverified.
