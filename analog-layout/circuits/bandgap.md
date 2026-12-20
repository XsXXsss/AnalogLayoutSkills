# Bandgap references

Trace each emitter to its bias current and sense path. Record effective areas, branch currents, amplifier polarity, startup injection and the resistor nodes in electrical order. Equal unit area does not imply equal current density.

- **Bipolar core.** For one small and eight equal parallel units, try the small unit in the center. Check routing resistance and thermal exposure of the perimeter. When asked for a shared collector, inspect [native collector bands](../references/topics/bjt-array.md) without external metal. A common return is insufficient. If the process does not support sharing, keep separate devices and state the limitation.
- **Resistors.** Two historical cores used the same emitter-area ratio. One had fourteen and two series sections, each with two parallel units. The other used two eight-section feedback paths and a separate emitter-difference resistor. Recover the actual [tap sequence](../references/topics/resistor-array.md) before folding rows; do not reuse a frame by ratio alone.
- **Loop and startup.** Separate sense connections from current-carrying returns. Keep the error amplifier close to its inputs. Protect the control node from startup and output coupling. After compaction, trace the startup path and normal feedback separately.

Report the native collector topology, the routed path to the return, and each emitter group separately. Check startup, drift and offset with the appropriate simulations before claiming performance.

[Cases: shared collectors, via ends and rejected array shapes](../cases/bandgap.md)
