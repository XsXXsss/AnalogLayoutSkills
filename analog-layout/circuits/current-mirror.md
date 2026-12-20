# Current mirrors and bias

Start with a branch table: reference, ratio per output, parallel copies, gate bias, source return, body domain and destination pin. Keep bus indices even if the routing order changes.

- Begin with [adjacent branch blocks](../references/topics/current-mirror-array.md). Keep a high-weight output together until measured clearance or an explicit gradient requirement justifies splitting it.
- Collect each row locally. Join rows of the same output once, without joining different outputs. Check voltage drop along the common return and along the reference path separately.
- In complementary bias generators, trace each diode connection through the next stage. Keep output exits out of the opposite gate corridor. A shared bias name cannot establish a shared body domain.

[Case notes](../cases/current-mirror.md)
