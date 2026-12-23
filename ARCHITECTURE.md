<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Circuit Power And Interlocks is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Specification.** Each interlock, veto, driver, chain or front end is specified with its limits. Each limit names the owner who set it: the plant's safety-case owner, the equipment owner or the quantum hardware owner.
2. **Instantiation.** Circuit Schematics instantiates the specified circuit, and its compiled netlist comes back here for analysis.
3. **Single-fault analysis.** Every component of an interlock or veto circuit is analysed for its failure modes. The analysis must show that each single fault leaves the circuit safe, or must name the dangerous fault it does not cover.
4. **Hand-over for judgement.** Proofs and specifications go to the plant's safety-case owner, who alone gives the safety verdict and holds the reset authority.
5. **Observation.** In operation, each interlock's state is recorded as observed. The record never commands the interlock.

## Ownership

**This project owns** the planned Circuit Power And Interlocks records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| the safety verdict, the reset authority and the plant-level interlock topology | the plant's safety-case owner and its integration and control layer |
| safety-case arguments | Neuro Safety Case and the plant's safety-case owner |
| part identity and derating | Circuit Components |
| schematics and the compiled netlist | Circuit Schematics |
| board layout and clearance checks | Circuit PCB |
| proof tests and trip-time measurements | Circuit Lab |

## Interpretation

- **Design evidence is not certification.** A specification and a single-fault proof support a safety case; they do not replace an independent functional-safety assessment.
- **Observation is not control.** The interlock state record describes what happened; no software reads it to act on an interlock.
- **Owner limits are binding inputs.** A driver or chain specification outside its owner's limits is refused, not adjusted.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
