# References and Research Sources

**Project:** Shelly TRV Gen1 – MQTT PUBLISH Denial-of-Service Vulnerability  
**Researcher:** Hans-Peter Klein  
**Vendor Reference:** FW-3674  
**Vendor Security Advisory:** SHEL-2026-006  
**Coordinated Disclosure:** December 11, 2026, at 12:00 CET (11:00 UTC)

---

## 1. Purpose

This document provides references and source information supporting the independent security research documented in this repository.

The references are organized into the following categories:

- Official vendor security resources.
- MQTT protocol specifications.
- Vulnerability classification references.
- Verified firmware identification.
- Independent research documentation.
- Research evidence and verification methods.
- Vendor disclosure and acknowledgement.
- Research tools and publication references.

External technical specifications, vendor statements, and independently obtained research evidence are identified separately.

The public repository intentionally excludes confidential vendor correspondence, exploitation tools, exact triggering inputs, and private research artifacts containing operational reproduction information.

## 2. Official Shelly Security Resources

### 2.1 Shelly Security Portal

**Publisher:** Shelly Europe Ltd.  
**URL:** https://security.shelly.com/

The official Shelly Security Portal provides information about product security, vulnerability reporting, and published security advisories.

The vulnerability documented in this repository was privately reported to Shelly under case reference **FW-3674**.

The manufacturer subsequently assigned Security Advisory identifier **SHEL-2026-006**.

### 2.2 Shelly Vulnerability Disclosure Policy

**Publisher:** Shelly Europe Ltd.  
**URL:** https://security.shelly.com/legal/vulnerability-disclosure-policy/

The policy describes Shelly's vulnerability reporting and coordinated disclosure process.

This research was submitted privately to Shelly, and the public disclosure was coordinated with the manufacturer.

### 2.3 Shelly Security Advisories

**Publisher:** Shelly Europe Ltd.  
**URL:** https://security.shelly.com/advisories/

**Related advisory identifier:** `SHEL-2026-006`

The identifier was communicated by Shelly during the coordinated disclosure process.

The manufacturer confirmed the coordinated publication date of **December 11, 2026, at 12:00 CET (11:00 UTC)**.

The definitive public advisory reference should be taken from the manufacturer's published advisory.

A direct link to `SHEL-2026-006` may be added once the official advisory is publicly available.

## 3. MQTT Protocol Specification

### 3.1 MQTT Version 3.1.1

**Standards organization:** OASIS  
**Document:** MQTT Version 3.1.1 Plus Errata 01  
**URL:** https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html

The MQTT specification defines the protocol's control packet structure, message framing, PUBLISH packet processing, and associated length information.

Relevant general topics include:

- MQTT Control Packet structure.
- PUBLISH packet format.
- Fixed-header and variable-header processing.
- Remaining Length representation.
- Topic and payload handling.
- Quality-of-Service-dependent message structure.

This specification is provided as protocol background.

The vulnerability documented in this repository concerns the Shelly TRV Gen1 firmware implementation, not a vulnerability in the MQTT protocol specification.

The research does not establish that the identified defect can be triggered by an ordinary MQTT publisher communicating through a correctly functioning broker.

## 4. Vulnerability Classification

### 4.1 CWE-191 – Integer Underflow

**Maintainer:** MITRE  
**Classification:** CWE-191 – Integer Underflow (Wrap or Wraparound)  
**URL:** https://cwe.mitre.org/data/definitions/191.html

CWE-191 describes integer underflow conditions in which arithmetic produces a result outside the intended valid range.

The firmware investigation identified an unsigned arithmetic underflow associated with insufficient MQTT PUBLISH length validation.

The affected length state can influence subsequent dynamic stack allocation and memory-copy processing.

**Classification note:** CWE-191 is the researcher's technical classification of the observed arithmetic weakness. It is not presented as a vendor-assigned classification.

The presence of an integer underflow does not, by itself, establish remote code execution or an arbitrary-memory-write capability.

### 4.2 Common Vulnerabilities and Exposures

**Program:** CVE  
**URL:** https://www.cve.org/

CVE provides a system of identifiers for publicly disclosed cybersecurity vulnerabilities.

No CVE identifier had been assigned to this finding as of the latest vendor confirmation available during preparation of this document.

Shelly indicated that a CVE identifier might be assigned at a later stage.

The vendor advisory reference `SHEL-2026-006` is not a CVE identifier.

Any future CVE identifier should be added only after confirmation through an official CVE record or manufacturer advisory.

## 5. Verified Firmware Identification

The following firmware build was used as the verified stock-firmware baseline for the investigation.

| Field | Verified value |
|---|---|
| Manufacturer | Shelly |
| Product | Shelly TRV Gen1 |
| Model | SHTRV-01 |
| Processor architecture | ARM Cortex-M4 |
| Firmware version | 2.2.4 |
| Firmware build | `20240619-130912/v2.2.4@ee290818` |
| Firmware type | Official stock firmware |
| Confirmed vulnerability status | Affected |
| Confirmed security impact | Denial of Service |

This build identification distinguishes the verified research target from other firmware versions.

The investigation does not assert that every other firmware release or Shelly product is affected.

No general vulnerability status is claimed for versions or devices that were not comprehensively tested.

Firmware binaries and experimental firmware images are not distributed through this repository.

## 6. Independent Research Documentation

The following documents form the public technical record of the investigation.

### 6.1 Repository Overview

**Document:** [README.md](README.md)

Provides:

- The overall vulnerability summary.
- Verified affected product and firmware information.
- Manufacturer acknowledgement.
- Confirmed security impact.
- Test and evidence summaries.
- Coordinated disclosure details.
- Responsible-publication boundaries.

### 6.2 Security Advisory

**Document:** [SECURITY_ADVISORY.md](SECURITY_ADVISORY.md)

Summarizes:

- The confirmed vulnerability.
- The affected product and firmware.
- Security impact.
- Attack prerequisites.
- Technical classification.
- Verification results.
- Manufacturer response.
- Remediation and disclosure status.

This is an independent research advisory and is separate from Shelly's official Security Advisory `SHEL-2026-006`.

### 6.3 Technical Analysis

**Document:** [TECHNICAL_ANALYSIS.md](TECHNICAL_ANALYSIS.md)

Documents the independent firmware analysis, including:

- The MQTT PUBLISH processing path.
- Insufficient length validation.
- Unsigned integer underflow.
- Invalid length propagation.
- Dynamic stack-allocation behavior.
- Subsequent memory-copy processing.
- FreeRTOS task-stack organization.
- Stack-sentinel verification.
- Firmware assertion handling and system reset.
- Confirmed findings and unresolved memory-corruption hypotheses.

The document distinguishes statically verified firmware behavior from observed runtime effects.

It does not claim that a specific task-control-block or heap-metadata corruption mechanism was conclusively demonstrated.

### 6.4 Test Results

**Document:** [TEST_RESULTS.md](TEST_RESULTS.md)

Records the evidence supporting the investigation, including:

- Static firmware verification.
- Offline MQTT guard qualification.
- Independent corruption controls.
- Stock-firmware hardware tests.
- Observed firmware assertions and restarts.
- Persistent and recoverable availability failures.
- Experimental firmware comparison.
- Reproducibility limitations.

The documented results include:

| Verification category | Result |
|---|---|
| MQTT guard offline qualification | 258/258 tests passed |
| Independent MQTT corruption controls | 11/11 rejected as expected |
| Original stock-firmware hardware tests | 3 attempts |
| Additional controlled stock-firmware tests | 2 attempts |
| Total stock-firmware hardware tests | 5 attempts on one device |
| Reproduced FreeRTOS assertion and restart | 2 controlled tests |
| Persistent unresponsive condition | Observed once |

The offline verification tests and physical hardware attempts represent different evidence categories.

The two additional controlled stock-firmware tests were performed on November 3, 2026.

Both produced the same FreeRTOS assertion location, followed by automatic firmware restarts and subsequent network recovery.

The exact memory-corruption sequence responsible for the assertions was not conclusively reconstructed.

### 6.5 Mitigation Guidance

**Document:** [MITIGATIONS.md](MITIGATIONS.md)

Provides the manufacturer's recommended risk-reduction measures and additional defensive network-security guidance.

The document distinguishes vendor recommendations from supplementary independent guidance.

The manufacturer's primary recommendations are:

1. Keep the TRV and its MQTT broker within a trusted local network.
2. Avoid MQTT communication over untrusted networks.
3. Disable MQTT functionality when it is not required.

Network-level measures reduce exposure but do not repair the underlying firmware defect.

## 7. Research Evidence and Verification

The original private research project contains additional supporting evidence, including reverse-engineering records, verification outputs, runtime observations, and controlled test documentation.

These materials were used during the investigation and preparation of the public reports.

The research included:

- Static firmware disassembly and control-flow analysis.
- Instruction-level verification of binary behavior.
- Deterministic offline execution tests.
- Independent corruption controls.
- Physical hardware testing.
- MQTT communication observations.
- Runtime recovery and failure analysis.
- FreeRTOS task-stack and assertion-path investigation.
- Firmware reset-path reconstruction.

### 7.1 Static analysis evidence

The static investigation established:

- Insufficient MQTT PUBLISH length-consistency validation.
- An unsigned integer underflow condition.
- Propagation of invalid length information.
- An incorrect effective dynamic stack allocation.
- Potentially unsafe subsequent memory-copy processing.
- FreeRTOS stack-integrity verification and assertion handling.
- An explicit system-reset request along the analyzed assertion path.

These results describe reconstructed firmware behavior.

They do not independently establish the precise memory modification occurring during the observed hardware failures.

### 7.2 Offline verification evidence

The offline qualification included 258 deterministic tests of the relevant emitted firmware behavior.

All 258 tests passed.

An additional set of 11 independent corruption controls was rejected as expected.

These tests support the static analysis and qualification of an experimental MQTT validation guard.

They are not physical hardware tests and do not establish complete long-term device stability.

### 7.3 Physical hardware evidence

Five stock-firmware attempts were documented using one physical Shelly TRV Gen1.

The original three attempts included one persistent unresponsive condition requiring physical recovery and two prolonged disruptions followed by eventual recovery.

Two additional controlled tests reproduced a FreeRTOS assertion followed by automatic firmware restarts.

The additional tests demonstrated subsequent recovery of Wi-Fi and MQTT connectivity.

A separate physical comparison was performed using experimental firmware containing an MQTT validation guard and other research modifications.

The comparison did not isolate the MQTT guard as the sole cause of the different recovery behavior.

### 7.4 Evidence classification

The public reports distinguish between:

| Evidence category | Interpretation |
|---|---|
| Static verification | Behavior established through firmware analysis |
| Offline verification | Behavior established in a controlled non-hardware test environment |
| Dynamic confirmation | Behavior observed on physical hardware |
| Historical observation | Recorded hardware behavior with limited retained instrumentation |
| Hypothesis | Possible explanation not conclusively established |
| Not demonstrated | Claim not supported by the available experimental evidence |

The detailed confidential research materials are not included in this repository because some contain operational reproduction information.

The public documents provide evidence summaries and limitations without publishing an exploitation procedure.

## 8. Vendor Disclosure References

The vulnerability was privately reported to Shelly Europe Ltd.

| Reference | Identifier |
|---|---|
| Vendor case | `FW-3674` |
| Vendor security advisory | `SHEL-2026-006` |
| Affected product | Shelly TRV Gen1 |
| Confirmed firmware | 2.2.4 |
| Confirmed security impact | Denial of Service |
| Researcher | Hans-Peter Klein |
| Coordinated publication | December 11, 2026, 12:00 CET |

Shelly's firmware and security teams reviewed the report and confirmed that the issue constitutes a security vulnerability.

Shelly also stated that the issue had not been known to the company before the researcher's report.

The manufacturer confirmed that the original TRV Gen1 is discontinued and that no official corrective firmware release is planned.

The public disclosure is coordinated with Shelly.

Private emails and related personal information are not reproduced in this repository.

The complete confidential research material remains separate from the public documentation.

## 9. Research Tools

The investigation used several tools and supporting utilities.

| Tool or technology | Research purpose |
|---|---|
| Ghidra | Firmware disassembly, decompilation, and control-flow analysis |
| REA | Reverse-engineering-assisted analysis |
| Python | Custom static checks, verification utilities, and test-result processing |
| Controlled MQTT testing infrastructure | Physical runtime observation and validation |
| Hardware diagnostics | Device behavior, restart, and availability observations |
| AI-assisted analysis tools | Research assistance and technical review |

The use of automated and AI-assisted tools does not independently establish the validity of a research claim.

Conclusions were assessed against firmware evidence, offline verification, and controlled physical hardware results.

## 10. Publication and Citation

When referencing this research, use the repository title:

**Shelly TRV Gen1 – MQTT PUBLISH Denial-of-Service Vulnerability**

**Researcher:** Hans-Peter Klein

**Vendor security advisory:** SHEL-2026-006

**Coordinated publication date:** December 11, 2026

**Coordinated publication time:** 12:00 CET (11:00 UTC)

The manufacturer's official security advisory and the independent research documentation should be treated as separate publications.

Where possible, references should identify the specific document supporting a technical claim.

A future CVE identifier, if assigned, may be added after confirmation through the official CVE record or vendor advisory.

## 11. Reference Maintenance

This document may be updated to reflect:

- Publication of the official Shelly Security Advisory.
- Assignment of a CVE identifier.
- Corrections to external references.
- Additional manufacturer clarifications.
- Verified changes to the documented vulnerability status.

Updates should preserve the distinction between independently verified research findings and information published by the manufacturer.

No exploit tools, exact trigger parameters, or operational reproduction instructions will be added to the public documentation.

---

**Researcher:** Hans-Peter Klein  
**Vendor Reference:** FW-3674  
**Security Advisory:** SHEL-2026-006

*This reference document accompanies an independent security investigation and is not an official publication by Shelly Europe Ltd.*