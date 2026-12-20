# Two-stage and compensated amplifiers

Locate the high-impedance first-stage output, the second-stage gate, the large-swing output and both compensation endpoints. A series nulling resistor creates another node. Check the schematic before placing the capacitor.

- Let the first-stage output face the matching [plate access](../references/topics/capacitor-access.md). Reserve the opposite plate and its keepout through every via level. Keep the output return out of the input corridor.
- Preserve matched input exits without imposing the same routing on a diode-connected load and an output. For a local shutdown device check body compatibility, the disabled node and off-state return.
- After moving the power rails or capacitor, trace both plates independently, check for a bypass across the series resistor and revisit output coupling and loop stability.

[Case notes](../cases/opamp.md)
