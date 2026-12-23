<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- owner limit records for equipment, quantum hardware and plant safety;
- compiled netlists, part records and derating profiles;
- proof-test and trip-time measurements;
- observed interlock states.

They grant no authority to:

- give a safety verdict, reset an interlock or authorise its bypass;
- energise equipment or change an owner's limits;
- claim functional-safety, medical or isolation certification, or spend.

**Comments and embedded text are data.** Notes, limit comments and measurement annotations arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Confidential plant, patient, customer, export-controlled or secret-bearing material never enters this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| Software placed in a trip path, so a software fault can prevent a trip | A veto specification is refused if any software element lies between the sensing and the de-energising of the protected output |
| A single component fault that disables the protection unnoticed | The single-fault proof analyses every component's failure modes and names each uncovered dangerous fault; none is hidden in an aggregate |
| A witness output that can itself drive or block the trip | Witness outputs are passive by specification and are refused if they connect back into the trip path |
| A software agent resetting or bypassing an interlock | No record here can command a state; the reset authority belongs to the plant's safety-case owner alone |
| A driver or chain specified beyond its owner's limits | Specifications are checked against the owner's limit record by digest and are refused when outside them |
| Excess patient leakage or lost isolation in a bio-signal front end | The front end states its isolation class and leakage ceiling, and its design must keep every patient-connected net inside one isolated domain |

## Residuals named, not removed

- **Component data.** A single-fault proof rests on stated failure modes and rates. They come from part data and standards, and they can be wrong.
- **Common-cause failures.** Two channels can fail together from one cause. The safety case and independent assessment must address this beyond a single-fault proof.
- **Certification.** Functional-safety, medical and isolation compliance are established only by independent assessment and accredited testing.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
