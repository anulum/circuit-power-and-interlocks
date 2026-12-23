<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-POWER-AND-INTERLOCKS — repository foundation
-->

<p align="center">
  <img src="docs/assets/circuit-power-and-interlocks_header.png" width="1280" alt="Circuit Power and Interlocks: Specifying and checking the circuits where a fault can hurt people or destroy equipment">
</p>

# Circuit Power And Interlocks

[![Repository correctness](https://github.com/anulum/circuit-power-and-interlocks/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/circuit-power-and-interlocks/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/circuit-power-and-interlocks)](https://api.reuse.software/info/github.com/anulum/circuit-power-and-interlocks)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17590/badge)](https://www.bestpractices.dev/projects/17590)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24985303.svg)](https://doi.org/10.5281/zenodo.24985303)

Circuit Power And Interlocks is being built to specify and check the circuits where a fault can hurt people or destroy equipment, deterministically and without machine learning in any decision. It covers:

- hardwired, fail-closed interlock and veto circuits with no software in their trip path;
- component-by-component single-fault analyses of those circuits;
- high-voltage pulsed-power drivers;
- cryogenic and RF signal chains;
- isolated bio-signal front ends;
- a typed record of each interlock's observed state.

Circuit Power And Interlocks is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

This checkout contains repository validation tooling and documentation only. Full foundation qualification is in progress. There is no installed interlock verifier, single-fault analyser, driver specification checker or qualified record schema.

**What does not exist yet:**

- an interlock or veto specification checker;
- a single-fault or failure-mode analyser;
- a high-voltage, cryogenic, RF or bio-signal specification checker;
- a registered runtime record schema;
- any circuit design.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Hardwired veto specification | A dual-channel, de-energise-to-trip interlock or veto circuit with no software in its trip path, and its passive witness outputs. The safety verdict and the reset authority stay with the plant's safety-case owner |
| Single-fault proof | Failure modes, effects and diagnostics, component by component, showing that any single fault leaves the circuit in its safe state; the safe failure fraction and every uncovered dangerous fault are stated |
| High-voltage pulsed-power driver specification | Isolated gate drive, snubbers, voltage-slew immunity, surge current and fault clamps, bound to the limits the equipment owner sets |
| Cryogenic and RF chain specification | Bias filtering, attenuation and thermalisation per temperature stage, noise figure and phase noise, bound to the limits the quantum hardware owner sets |
| Bio-signal front-end isolation specification | Isolation class, patient leakage ceiling, common-mode rejection, input-referred noise and electrostatic-discharge protection |
| Interlock state | The typed, observed state of each interlock (armed, tripped or faulted), with its time and the channel that reported it; a record of observation, never a command |

**Static imports:** only Circuit Core and Circuit Technology.

**Records read without importing domain code:**

| Source | Records consumed |
|---|---|
| Circuit Core and Circuit Technology | entity references, design views, approvals, technology profiles and board profiles |
| Circuit Components | part records and derating profiles |
| Circuit Schematics | the compiled netlist of each analysed circuit |
| Circuit Lab | proof-test and trip-time measurements |

**Capability registration and handoffs:**

- It registers its tool-profile manifest with Circuit Core.
- It feeds:
  - circuit specifications to Circuit Schematics, which instantiates them;
  - clearance, creepage and separation demands to Circuit PCB;
  - single-fault proofs to Neuro Safety Case and to the plant's safety-case owner;
  - interlock state records to the plant's integration and control layer, which observes and never commands through them.

**Explicit non-claims and operating boundaries:**

- Every specification and analysis check is deterministic and uses no machine learning.
- **No software here can arm, trip, reset or bypass an interlock, or energise equipment.** The interlock state record only observes.
- A specification or a single-fault proof is design evidence, not a functional-safety certification; that assessment belongs to a competent independent body.
- Nothing here is a medical device. Bio-signal isolation compliance requires accredited testing.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every future domain artefact will carry:

- the platform's common provenance envelope;
- its source and environment digests;
- its confidentiality compartment;
- its explicit verification boundary.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

**Not claimed:**

- a hosted service or released package;
- a safety verdict, a functional-safety or medical certification, or a built circuit.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). Hardware design files, such as interlock and driver schematics and layouts, will be licensed under CERN-OHL-S-2.0 when the first of them is added. A commercial licence is available for both through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-03. Requests for permission: contact the
rightsholder through the contact listed in this repository.
