<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

# Roadmap

## Current foundation

**Being qualified:**

- repository identity and legal texts;
- architecture and governance;
- native documentation;
- dedicated validation tools.

**Domain capabilities and claims:** empty.

## Capability milestones

1. **The six planned v1 record schemas with golden fixtures** (`hardwired_veto_spec`, `fmeda_single_fault_proof`, `hv_pulsed_power_driver_spec`, `cryo_rf_chain_spec`, `bio_afe_isolation_spec`, `interlock_state`).
2. **Interlock and veto specification checks.** These cover dual channels, de-energise-to-trip behaviour, no software in the trip path, and witness outputs that cannot drive the trip.
3. **The single-fault analyser** on compiled netlists. It covers every component's failure modes, the safe failure fraction and the uncovered dangerous faults.
4. **Driver, chain and front-end specification checks** against the limits their owners set.

**Enrolled with every implementation change:**

- strict native typing and linting;
- native documentation;
- meaningful statement and branch coverage;
- affected boundary tests and benchmarks.

**Requires its own evidence and explicit approval:**

- the safety verdict, given by the plant's safety-case owner;
- an independent functional-safety assessment and accredited isolation testing;
- the first hardware design file, which brings the CERN-OHL-S-2.0 licence text and its REUSE annotations;
- public activation and release.

No availability date is promised. No performance, yield or productivity gain is promised either.
