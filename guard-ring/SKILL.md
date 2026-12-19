---
name: guard-ring
description: "Plan analog guard rings, well and substrate contacts. Check isolation domains, ring sharing, MPP templates, tap bars, clearance and well fill."
---

# Guard rings and substrate connections

Check ring closure and bias connectivity separately. A closed metal loop can hide missing contacts. Even a complete ring stack needs a continuous path from the contact region to the intended supply pin.

## Decide which devices may share a ring

Confirm body potential from the schematic. Check operating voltage, independent body bias, deep wells, noise isolation and latch-up requirements. Do not ground a body merely because a device is NMOS. Do not assume that body, source and shield share a net.

- Give independent precision groups separate complete rings by default. A shutdown device directly controlling the group may share its ring only with compatible body bias and isolation.
- Separate devices with different body potentials or isolation requirements. Share a low-resistance body and source return only when the schematic and process permit it.
- Check well and substrate taps even if the device has no explicit metal body pin. A native BJT base or collector ring does not prove substrate isolation. Follow target process rules for double rings, deep wells and silicon-on-insulator structures.

Only consider sharing collector contacts for BJTs on the same collector net with compatible wells and biases, where the process permits merging those regions. Preserve each device's native rings. Inspect seams for duplicate cuts and verify base and emitter isolation. Without process support, retain separate contacts and connect them externally.

## Set ring location and size

Evaluate a representative section of the current process's multipart path (MPP) template. Measure diffusion, implant, well and metal widths and offsets relative to the centerline. Asymmetric layers cannot all be approximated by half the ring width.

Include gate escapes, local wiring and via enclosures in the protected region. For each side, measure from the outer edge of the corresponding protected shape:

`required centerline setback = required layer clearance + distance from the ring's inner edge to its centerline`

Use the largest required setback on each side. Determine the footprint from the actual outer edges. Maintain continuous well coverage and spacing to other domains. Apply implants as required, not over the whole device bounding box by default.

## Complete a shared well

Two groups on the same supply can require isolated wells. Check the intended sharing boundary, well layer, body bias and complete tap ring. Resolve unassigned wells or unrelated active regions before merging.

Device active and tap active can require different well enclosures. Expand each by its own rule, combine the required regions and complete any required continuous well. Subtract compliant existing well shapes belonging to this domain. Add only the missing material. Recheck edges, notches, minimum width and clearance to neighboring devices.

## Place taps between rows

Measure the distance from the most remote device to a valid well or substrate tap using the process rule. A common bias domain may use an outer ring and internal tap bars. If taps block gate access, change row spacing or grouping without removing required taps.

Inspect both ends of each bar and all ring corners. Measure end-cut setbacks from active ends, not from extended well edges. Recheck spacing for the actual array size. If active must abut edge to edge, leave neither gaps nor overlap. Metal and implants may extend beyond active for enclosure. Check the combined ring and bar cut patterns for duplicates, minimum separation and the longest gap without a contact.

## Report

Inspect diffusion, wells, implants and metal separately. Distinguish a solid well fill from a ring. Trace every required contact level, checking cut spacing, both enclosures, the narrowest metal, current capacity and foreign-net spacing. Include required local interconnect; do not invent extra layers where direct access is allowed.

Record template revision, bias net, minimum clearance on each side, limiting layer, farthest tap distance and locations of missing cuts or breaks. Report ring closure, bias continuity, substrate isolation and latch-up checks separately.

Missing process values are not zero. Look for a supported alternative to a missing template. Derive a template only with explicit permission, in an isolated copy. Document the changes, preserve the original process and label the result as an engineering experiment.
