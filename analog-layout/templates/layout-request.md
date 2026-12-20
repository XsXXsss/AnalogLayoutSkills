# Analog layout request

Copy the form into Codex. Start with the design and the task. Leave the rest blank or delete unused lines. A sentence is enough when the scope is clear.

```text
$analog-layout
Design and source:
Task and stopping point:
Must meet:
Keep fixed:
May change:
Priorities, in order:
Deliverable and destination:
```

Name the schematic, netlist or existing layout and the block in scope. For an edit, distinguish what must stay fixed from what may move. Put preferences under priorities, not requirements. Refer to the project's device and process data instead of retyping it. A blank field does not authorize overwriting a design or running extra checks.

## Quick request

```text
$analog-layout Show two placement options for the input pair in the current OTA schematic. Keep the pair common-centroid and favor a narrow footprint. Stop at the preview. Do not route or save.
```

## Example: revise an existing layout

```text
$analog-layout
Design and source: Current bandgap layout, right-hand blocks and bottom MOS array.
Task and stopping point: Reduce the width and reconnect only the affected nets.
Must meet: Preserve the circuit and the matching environment at both row ends.
Keep fixed: Left-hand BJT array, external pin positions, device parameters and dummy counts.
May change: Move the right-hand blocks left and rearrange the bottom row.
Priorities, in order: Smaller overall footprint, then fewer detours.
Deliverable and destination: Show before/after dimensions and a preview. Save only to a new candidate view; keep the original untouched.
```
