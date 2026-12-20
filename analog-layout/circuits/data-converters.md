# ADC and DAC building blocks

**Transfer from two related netlists.** Neither example establishes a finished converter layout. Apply a lesson only if the corresponding structure exists.

- **Sampling feedback.** A differential amplifier senses both outputs with matched resistor and capacitor paths into one common-mode sense node. Match both paths up to that node. Do not join the two outputs or confuse the sense node with the common-mode control. If actual sampling switches exist, tabulate plate connections for sample, hold and transfer before sharing metal. Check settling and coupling in each phase.
- **Programmable currents.** In the example two control bits and their complements select one of four pre-summed reference currents through series switches. They do not simply add two independent binary currents. Trace the four states from each reference through the selected switches to the summing node. Compare compliance and path resistance. Keep toggling lines off that node.

Confirm actual switch phases, code map, reference returns and load before using these checks for an ADC or DAC. Do not infer converter linearity from a matched array.
