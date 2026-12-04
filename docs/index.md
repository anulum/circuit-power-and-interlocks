<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

# Circuit Power And Interlocks

Circuit Power And Interlocks is being built to specify and check the circuits where a fault can hurt people or destroy equipment: hardwired fail-closed interlocks with single-fault proofs, high-voltage drivers, cryogenic and RF chains, isolated bio-signal front ends and an observed interlock state, all deterministically. Its current executable surface is repository validation tooling. It has no installed interlock verifier, single-fault analyser, driver specification checker or qualified record schema.

Circuit Power And Interlocks is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/sc-neurocore/blob/main/docs/ecosystem.md) shows the whole programme and where this repository sits in it.

No software here can arm, trip, reset or bypass an interlock. The safety verdict and the reset authority belong to the plant's safety-case owner.

Read [Architecture](ARCHITECTURE.md), [validation tooling](validation-tooling.md), [data boundaries](THREAT_MODEL.md) and the [repository boundary decision](adr/0001-repository-boundary.md).
