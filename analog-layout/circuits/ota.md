# Operational transconductance amplifiers (OTA)

For a five-transistor core, distinguish the tail bias generator from the tail device. Follow the differential inputs into the mirror. Mark its diode-connected side and the actual signal output; equal-looking drains have different loads.

1. Keep the input branches balanced and reserve the mirror link, output and tail return before choosing row height. Include edge dummies, every required [body pickup](../references/guard-ring.md) and its connection.
2. Compare folded variants at equal channel widths per owner. Re-evaluate actual terminal counts and corridor capacity. A smaller core requiring wider passages may lose on whole-block area.
3. Count external pins, transistor terminal components and body pickups separately. Follow the most remote body to the intended bias domain. Metal to a tap is not proof of conduction through silicon.

For a fully differential output, trace both feedback paths, the common-mode detector and actuator separately. Keep the two output loads balanced; do not force single-ended mirror routing onto this circuit.

[Case notes](../cases/ota.md)
