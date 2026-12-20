# Dynamic comparators

**Netlist example, not a measured failure.** In the archived latch the inputs discharge two internal nodes. A second pair of nodes regenerates. Both pairs have clocked reset paths. Separate output inverters are driven by opposite-named latch nodes.

- Draw the reset and evaluation paths separately. Pair the clock load to each reset device, including the path to the farthest gate. Verify the clocked tail independently.
- Keep the input pair close to its first internal loads. Match the two regenerative paths by device orientation, contacts, route length, neighboring metal and output gate loading.
- Trace output polarity through the inverters before assigning pins. Keep clock and output transitions away from the inputs. Verify kickback, regeneration time and offset by simulation, not equal wire lengths.
