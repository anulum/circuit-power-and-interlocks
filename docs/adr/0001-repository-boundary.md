<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

# Decision: keep hazardous-energy, interlock and isolation circuit design in Circuit Power And Interlocks

## Context

Interlocks, high-voltage drivers, cryogenic and RF chains and bio-signal front ends are where a design fault can hurt a person or destroy equipment. The rules for them differ from ordinary circuits:

- no software in a trip path;
- an analysis of every single fault;
- limits that belong to the owners of the equipment and the plant;
- a safety verdict that no designer gives alone.

Spreading them across general repositories would let those rules erode.

## Decision

**What Circuit Power And Interlocks owns:**

- hardwired veto specification;
- single-fault proof;
- high-voltage pulsed-power driver specification;
- cryogenic and RF chain specification;
- bio-signal front-end isolation specification;
- interlock state.

**What it imports:** only Circuit Core and Circuit Technology.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| the safety verdict, the reset authority and the plant-level interlock topology | the plant's safety-case owner and its integration and control layer |
| safety-case arguments | Neuro Safety Case and the plant's safety-case owner |
| schematics and the compiled netlist | Circuit Schematics |
| board layout and clearance checks | Circuit PCB |
| proof tests and trip-time measurements | Circuit Lab |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, analysers, circuit designs, built circuits or any safety verdict.

**Architectural consequences:**

- Design evidence flows to the safety-case owner, and the safety verdict and the reset never flow back into software.
- The interlock state record observes and never commands.
- Circuit designs take the CERN-OHL-S-2.0 licence when they are added.
