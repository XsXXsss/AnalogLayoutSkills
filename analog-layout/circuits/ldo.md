# Low-dropout regulators (LDO)

**Two netlist examples, not routed results.** Trace the pass device's gate, source, drain and body, then separate the force and sense paths. Reserve current capacity across fingers, contacts, trunks and return. Sense from the specified regulation point, not the nearest point on a strap.

- **Divided feedback.** One design has a capacitor across the upper divider resistor and a different series capacitor–resistor path from the pass gate to the output. Keep the intermediate node distinct. Check the input pair's body bias before sharing a well with the pass device.
- **Direct feedback.** Another feeds the output straight to the amplifier, but exposes the amplifier output and pass gate as different ports. Do not short them inside the block. Confirm the parent connection.

Check worst drop, gate-drive distribution, temperature gradients and stability over load and output-capacitor conditions. Missing current or package data leaves the power design provisional.
