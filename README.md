# Menger governor

A resource governor for systems built from many small, unequal units: memory cards, compute cards, shelves, racks, or anything else that can hold a slice of work and report its own health.

The governor is software near the kernel. A driver talks to units; the governor owns policy. Firmware on units owns what must be close to hardware.

What it manages:
- Placement: which slice lives where, weighted by measured bandwidth and capacity, not nameplate numbers.
- Active balancing: move work to fast units instead of braking them to the slowest, like active BMS balancing instead of burning excess as heat.
- Resolution and quality dials: user asks for speed or exactness, governor translates to placement and precision.
- Roles: units are identical building blocks; governor assigns expert, cache, prefill, or other roles by firmware and load.
- Faults: heartbeat, temperature, current draw, error counters. A dead unit is an operating mode: parity covers, slices rebuild, capacity degrades gracefully.
- Sessions and agents: isolation, fair allocation, shared pools where sharing is safe.
- Hot-swap and rebalance: a bigger or faster unit joins, consistent hashing moves only affected slices, work continues during rebalance.
- Power budget: speculation, prefetch, and zoom only within budget.

Design principles:
- Fractal: same pattern unit to shelf to rack to ring. Managers per level, nobody holds the whole system in their head.
- Policy in software, mechanism in firmware. Change behavior without touching hardware.
- Measure, do not assume: trained speeds, real bandwidth, real temperature decide placement.
- The user sets intent, not topology. No choosing card types in advance.

First use is the Menger architecture for MoE inference: https://github.com/burk80/menger
Forum: https://github.com/burk80/menger/discussions

Status: design phase, no code yet. The governor is deliberately separable so it can serve similar projects beyond Menger: heterogeneous accelerators, home labs, small clusters of unequal machines.
