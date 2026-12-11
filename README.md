# Shelly TRV Gen1 – MQTT PUBLISH Denial-of-Service Vulnerability

**Independent Security Research | Coordinated Vulnerability Disclosure**

This repository documents a manufacturer-confirmed MQTT PUBLISH length-validation vulnerability affecting the original Shelly TRV Gen1 (`SHTRV-01`).

The vulnerability was identified through independent firmware reverse engineering. Its denial-of-service impact was demonstrated through controlled testing on physical hardware.

The research was responsibly disclosed to Shelly under reference **FW-3674**. The manufacturer confirmed the security relevance of the finding and coordinated the public disclosure through Security Advisory **SHEL-2026-006**.

## Vulnerability Information

| Field | Details |
|---|---|
| Product | Shelly TRV Gen1 |
| Model | SHTRV-01 |
| Verified affected firmware | 2.2.4 |
| Firmware build | `20240619-130912/v2.2.4@ee290818` |
| Affected component | MQTT PUBLISH message decoder |
| Vulnerability class | Integer underflow / improper length validation |
| Relevant CWE | CWE-191 – Integer Underflow |
| Confirmed security impact | Denial of Service (DoS) |
| Vendor tracking reference | FW-3674 |
| Vendor advisory | SHEL-2026-006 |
| CVE identifier | Not assigned at the time of preparation |
| Researcher | Hans-Peter Klein |
| Coordinated disclosure date | December 11, 2026 |
| Coordinated disclosure time | 12:00 CET (11:00 UTC) |

The vulnerability classification reflects the independently verified firmware behavior. The CWE designation is not presented as an officially assigned classification by Shelly.

## Executive Summary

The Shelly TRV Gen1 firmware 2.2.4 contains a length-consistency validation defect in its MQTT PUBLISH message decoder.

Firmware reverse engineering established that inconsistent message-length information can reach an unsigned arithmetic operation without sufficient validation.

The resulting integer underflow can propagate an invalid length state into subsequent memory-processing operations.

Additional static analysis identified an incorrect effective dynamic stack allocation and potentially unsafe payload-copy processing associated with this path.

Controlled hardware testing demonstrated that the vulnerability can disrupt normal firmware operation and cause denial of service.

Observed outcomes included:

- Temporary device unavailability.
- FreeRTOS assertion failures.
- Automatic firmware restarts.
- Recovery of Wi-Fi and MQTT connectivity following some failures.
- One persistent unresponsive condition requiring physical recovery.

Two additional controlled hardware tests reproduced the same FreeRTOS assertion, followed by automatic firmware restarts.

Static analysis independently identified the corresponding assertion-handling and system-reset path.

However, the exact memory modification responsible for the recorded assertions and the internal cause of the original persistent failure were not conclusively established.

Shelly's firmware and security teams reviewed the finding, confirmed its security relevance, and stated that the issue had not been known to the company before the report.

## Affected Scope and Attack Prerequisites

The vulnerability was confirmed on the original Shelly TRV Gen1 running official firmware 2.2.4.

### Vendor Advisory Scope

Shelly has stated that Security Advisory SHEL-2026-006 precautionarily covers all Shelly Gen1 devices with MQTT enabled, as well as the Shelly TRV Gen1 running firmware 2.2.4 and earlier.

**This broader advisory scope is precautionary and must not be interpreted as confirmation that the vulnerability has been reproduced on all listed devices or firmware versions.

The independent research documented in this repository confirmed the vulnerability only on the Shelly TRV Gen1 running official firmware 2.2.4, build 20240619-130912/v2.2.4@ee290818.

Other Gen1 devices and earliert TRV firmeware versions were not independently tested as part of this investigation.


The demonstrated attack path requires control over data received by the TRV through its configured MQTT client connection.

A compromised or attacker-controlled MQTT broker endpoint is one possible threat scenario. Another involves an attacker capable of manipulating the relevant plaintext network traffic.

The research does **not** establish that the vulnerability can be exploited merely by publishing an ordinary MQTT message through a correctly functioning broker.

It also does not establish:

- Unauthenticated exploitation directly from the public internet.
- A vulnerability in the MQTT protocol itself.
- A Shelly Cloud attack path.
- Remote code execution.
- Controlled arbitrary memory writes.

Other Shelly products and firmware versions were not comprehensively tested for this particular vulnerability.

## Confirmed Research Findings

### Static firmware analysis

Reverse engineering of the official firmware established:

- Insufficient length-consistency validation in MQTT PUBLISH processing.
- A reachable unsigned integer underflow condition.
- Propagation of invalid length information into downstream processing.
- An incorrect effective dynamic stack allocation.
- A subsequent memory-copy operation with potentially unsafe bounds.
- A FreeRTOS stack-integrity verification mechanism.
- An assertion-handling path that requests a system reset.

The reconstructed MQTT read task configuration specifies a stack allocation of 4,096 bytes.

Static analysis identified memory-safety conditions that could affect stack-related processing.

However, no particular runtime memory corruption, task-control-block modification, or heap-metadata corruption was conclusively demonstrated during the hardware failures.

These findings are documented in greater detail in [TECHNICAL_ANALYSIS.md](TECHNICAL_ANALYSIS.md).

### Physical hardware validation

Five stock-firmware test attempts were documented using one physical Shelly TRV Gen1 device.

| Test group | Attempts | Observed outcome |
|---|---:|---|
| Initial hardware investigation | 3 | One persistent unresponsive condition; two prolonged disruptions followed by recovery |
| Additional controlled validation, November 3, 2026 | 2 | Reproducible FreeRTOS assertions, automatic firmware restarts, and subsequent network recovery |
| **Total** | **5** | **Denial-of-service impact demonstrated** |

The two additional controlled tests recorded the same FreeRTOS assertion location.

The reboot counter advanced from 1 to 2 during the first controlled test and from 2 to 3 during the second.

The static firmware analysis identified a corresponding assertion-to-reset path.

The test groups had different levels of instrumentation and must not be interpreted as five identical experiments.

The precise internal mechanism responsible for the original persistent failure has not been conclusively established.

### Offline verification

An experimental MQTT PUBLISH length-validation guard was evaluated through deterministic offline testing.

The documented qualification results included:

| Verification category | Result |
|---|---|
| MQTT emitted-code parser, boundary, and worker tests | **258/258 PASS** |
| Independent MQTT corruption controls | **11/11 rejected as expected** |
| Independent byte-level verification | Passed |
| Preservation of valid-message behavior | Verified within tested cases |
| Rejection of malformed-message conditions | Verified within tested cases |

These tests exercised the relevant emitted firmware behavior within a controlled offline verification environment.

**The 258 offline tests were not physical hardware tests.**

The results support the technical analysis but do not independently establish complete physical-device safety or long-term stability.

### Experimental firmware comparison

A separate physical test was performed using experimental firmware containing an MQTT PUBLISH length-validation guard.

During this comparison:

- MQTT connectivity was interrupted.
- The device remained responsive.
- HTTP, UI, and API access remained available.
- MQTT connectivity subsequently recovered.
- A persistent device failure was not observed.

Because this experimental firmware also included unrelated research modifications, the result must not be interpreted as isolated proof that the MQTT guard alone caused the improved behavior.

The experimental firmware is not presented as an officially supported security update.

Detailed test results and limitations are provided in [TEST_RESULTS.md](TEST_RESULTS.md).

## Evidence Classification

| Finding | Evidence status |
|---|---|
| MQTT PUBLISH length-validation defect | Statically verified |
| Unsigned integer underflow | Statically verified |
| Invalid length propagation | Statically verified |
| Incorrect effective dynamic stack allocation | Statically verified |
| Potentially out-of-bounds memory-copy processing | Statically verified, conditional |
| FreeRTOS stack-integrity verification path | Statically verified |
| Assertion handler requesting system reset | Statically verified |
| MQTT guard offline qualification | 258/258 passed |
| Denial-of-service impact on stock firmware 2.2.4 | Dynamically confirmed |
| Same FreeRTOS assertion in two controlled tests | Dynamically confirmed |
| Automatic firmware restarts | Dynamically confirmed |
| Persistent unresponsive condition requiring physical recovery | Observed in one original test |
| Exact runtime memory-corruption sequence | Not conclusively established |
| Task-control-block or heap-metadata corruption | Hypothetical |
| Controlled arbitrary memory writes | Not demonstrated |
| Remote code execution | Not demonstrated |

This distinction is maintained throughout the public documentation to avoid presenting analytical hypotheses as proven runtime behavior.

## Vendor Disclosure and Response

The vulnerability was reported privately to Shelly under case reference **FW-3674**.

Shelly's firmware and security teams reviewed the technical report and acknowledged that the finding constitutes a security issue.

Shelly also stated that the vulnerability had not been known to the company before receiving the report.

The manufacturer assigned Security Advisory identifier **SHEL-2026-006**.

Shelly confirmed that the original TRV Gen1 is discontinued and that no corrective firmware release is planned.

The public research disclosure has been coordinated with the manufacturer.

**Confirmed coordinated publication:** December 11, 2026, at 12:00 CET (11:00 UTC).

Shelly has confirmed that its security advisory will be published at the same time.

**Vendor security portal:** https://security.shelly.com/

## Mitigation Recommendations

In the absence of an official firmware correction, users should reduce exposure through network configuration and access controls.

The manufacturer recommends:

1. Keeping the TRV and its MQTT broker within a trusted local network.
2. Avoiding MQTT communication over untrusted networks.
3. Disabling MQTT when it is not required.

Network isolation and appropriate broker access controls can reduce the attack surface but do not eliminate the underlying firmware defect.

Additional defensive guidance, including practical considerations for MQTT brokers and local automation environments, is available in [MITIGATIONS.md](MITIGATIONS.md).

## Responsible Publication

This repository is intended to provide transparent, evidence-based technical documentation without enabling direct exploitation of deployed devices.

The public release intentionally excludes:

- Functional exploitation scripts and manipulation proxies.
- Exact triggering field values and malformed packet samples.
- Operational exploitation instructions.
- Vulnerable instruction offsets and exploitation-oriented memory layouts.
- Private research artifacts containing reproduction-specific inputs.
- Confidential vendor correspondence.

The technical findings, observed consequences, evidence limitations, and defensive recommendations remain publicly documented.

These disclosure boundaries were established in coordination with Shelly, particularly because no official corrective firmware update is planned.

## Repository Documentation

The repository contains the following public research documents:

| Document | Description |
|---|---|
| [SECURITY_ADVISORY.md](SECURITY_ADVISORY.md) | Vulnerability summary, affected scope, security impact, vendor response, and mitigation status |
| [TECHNICAL_ANALYSIS.md](TECHNICAL_ANALYSIS.md) | Firmware reverse engineering, root-cause analysis, memory-safety findings, and evidence limitations |
| [TEST_RESULTS.md](TEST_RESULTS.md) | Static verification, offline qualification, physical hardware observations, and reproducibility |
| [MITIGATIONS.md](MITIGATIONS.md) | Manufacturer recommendations and additional defensive security guidance |
| [REFERENCES.md](REFERENCES.md) | External technical references, firmware identification, and research documentation sources |

The repository does not include exploit code, firmware binaries, or operational attack material.

## Research Context

This investigation originated from an independent firmware-analysis project examining excessive battery consumption in the Shelly TRV Gen1.

During that work, the MQTT message-handling implementation was investigated separately, resulting in the identification and validation of this security vulnerability.

The MQTT security issue has not been established as a cause of the battery-drain problem.

## Researcher and Acknowledgements

**Security Researcher:** Hans-Peter Klein

Independent vulnerability discovery, firmware reverse engineering, physical hardware validation, technical documentation, and coordinated vulnerability disclosure.

### Acknowledgements

I would like to express my sincere appreciation to the **Shelly Security Team and Shelly Firmware Development Team** for their excellent cooperation throughout the responsible disclosure process.

Their professional communication, thorough technical review, transparency, and constructive approach to coordinating the disclosure have been greatly appreciated.

I particularly appreciate Shelly's commitment to openly acknowledging the security issue and informing affected users through an official security advisory.

The investigation used Ghidra, REA, custom analysis and testing utilities, and AI-assisted research tools. Technical conclusions were evaluated through firmware analysis and controlled hardware testing.

## References

- [Shelly Security Portal](https://security.shelly.com/)
- [Shelly Vulnerability Disclosure Policy](https://security.shelly.com/legal/vulnerability-disclosure-policy/)
- [CWE-191 – Integer Underflow](https://cwe.mitre.org/data/definitions/191.html)
- [MQTT Version 3.1.1 – OASIS Specification](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html)
- Shelly Security Advisory: `SHEL-2026-006`
- Vendor disclosure reference: `FW-3674`

For additional references and source classifications, see [REFERENCES.md](REFERENCES.md).

---

**Security notice:** This repository documents a manufacturer-confirmed vulnerability for defensive awareness and independent technical research. It does not contain an exploit or instructions for attacking devices.

*This repository is an independent security research publication and is not an official technical report issued by Shelly Europe Ltd.*
