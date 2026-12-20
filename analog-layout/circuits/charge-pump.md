# PLL charge pumps

**Netlist example, not a measured failure.** The source and sink paths each steer current between the output and a separate load. Those loads are functional, even if called dummy branches.

1. Trace both polarities through the control inverters and switches. For each logic state record the conducting path, alternate load and any floating internal node.
2. Keep output-switch drains close. Balance the exposure of the two paths to control edges. Keep current references and cascode biases away from switching lines.
3. Check the return of each load and the output path independently. Compare charge delivered by equal pulses over output voltage. Equal metal lengths alone do not prove matched current or feedthrough.
