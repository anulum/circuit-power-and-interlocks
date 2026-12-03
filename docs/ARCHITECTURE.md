<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Hardwired veto specification | Dual-channel, de-energise-to-trip interlock or veto circuits with passive witness outputs | No software element in the trip path, independent channels, witness outputs that cannot drive the trip, and the named safety-case owner who holds the verdict and the reset |
| Single-fault proof | Failure modes, effects and diagnostics per component | Every component's failure modes analysed on the compiled netlist, the safe failure fraction, and every uncovered dangerous fault named |
| High-voltage pulsed-power driver specification | Isolated gate drive, snubbers, slew immunity, surge current and fault clamps | Ratings inside the equipment owner's limits, by the digest of the limit record |
| Cryogenic and RF chain specification | Bias filtering, attenuation and thermalisation per stage, noise figure and phase noise | Stage temperatures and budgets inside the quantum hardware owner's limits, by the digest of the limit record |
| Bio-signal front-end isolation specification | Isolation class, patient leakage, common-mode rejection, input noise and discharge protection | The isolation class and leakage ceiling stated against the applicable medical electrical standard, with test evidence still to come from an accredited laboratory |
| Interlock state | Observed state of each interlock, with time and reporting channel | Observation only: no field of the record can request or command a state change |

## Licence isolation

- **Separate-process tools.** Any `GPL` schematic or simulation tool runs strictly in a separate process. Permissive specification and analysis checkers run in-process.
- **Hardware design files.** Interlock, driver, chain and front-end designs will be licensed under CERN-OHL-S-2.0, with REUSE annotations, when the first of them is added.

## Planned record schemas

- `circuit_power_and_interlocks.hardwired_veto_spec.v1`
- `circuit_power_and_interlocks.fmeda_single_fault_proof.v1`
- `circuit_power_and_interlocks.hv_pulsed_power_driver_spec.v1`
- `circuit_power_and_interlocks.cryo_rf_chain_spec.v1`
- `circuit_power_and_interlocks.bio_afe_isolation_spec.v1`
- `circuit_power_and_interlocks.interlock_state.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
