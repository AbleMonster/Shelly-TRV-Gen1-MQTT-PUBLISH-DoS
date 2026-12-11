# Security Advisory: MQTT PUBLISH Length Validation Vulnerability in Shelly TRV Gen1

**Advisory type:** Coordinated Vulnerability Disclosure  
**Researcher:** Hans-Peter Klein  
**Vendor:** Shelly Europe Ltd.  
**Vendor tracking reference:** FW-3674  
**Vendor advisory identifier:** SHEL-2026-006  
**Coordinated disclosure date:** December 11, 2026  
**Coordinated disclosure time:** 12:00 CET (11:00 UTC)  
**CVE identifier:** Not assigned as of the latest vendor confirmation

---

## 1. Vulnerability Summary

A denial-of-service vulnerability has been identified in the MQTT PUBLISH message decoder of the original Shelly TRV Gen1 (`SHTRV-01`).

The affected firmware insufficiently validates the consistency of MQTT message-length information before performing unsigned arithmetic.

Under malformed input conditions, this can produce an integer underflow and propagate invalid length information into subsequent memory-processing operations.

Static firmware analysis identified an incorrect effective dynamic stack allocation and potentially unsafe memory-copy processing associated with the affected code path.

Controlled testing on physical hardware confirmed that the vulnerability can disrupt normal firmware operation and device availability.

Observed consequences included firmware assertions, automatic restarts, temporary unavailability, and one persistent unresponsive condition requiring physical recovery.

Shelly's firmware and security teams reviewed the vulnerability report and confirmed that the finding constitutes a security issue.

According to the manufacturer, the vulnerability had not been known to Shelly before receiving the researcher's report.

## 2. Affected Product

| Field | Verified information |
|---|---|
| Manufacturer | Shelly |
| Product | Shelly TRV Gen1 |
| Model | SHTRV-01 |
| Confirmed affected firmware | 2.2.4 |
| Firmware build | `20240619-130912/v2.2.4@ee290818` |
| Affected component | MQTT PUBLISH message decoder |
| Primary weakness classification | CWE-191 – Integer Underflow |
| Confirmed security impact | Denial of Service (DoS) |
| Vendor reference | FW-3674 |
| Vendor security advisory | SHEL-2026-006 |

The vulnerability was confirmed on the official firmware version and build identified above.

### Precautionary Scope of the Vendor Advisory

Shelly has confirmed that Security Advisory **SHEL-2026-006** precautionarily covers all Shelly Gen1 devices with MQTT enabled, as well as Shelly TRV Gen1 firmware 2.2.4 and earlier.

This broader scope is a precautionary measure by the manufacturer and does not mean that the vulnerability has been experimentally confirmed on all these devices or firmware versions.

**The independent research confirmed the vulnerability only on Shelly TRV Gen1 firmware 2.2.4**, build `20240619-130912/v2.2.4@ee290818`.

Other Shelly Gen1 devices and earlier TRV firmware versions were not independently tested during this investigation.

Other firmware versions and other Shelly products have not been comprehensively evaluated for this vulnerability.

The CWE classification represents the researcher's technical assessment and is not presented as an officially assigned classification by the manufacturer.

## 3. Security Impact

Controlled hardware tests demonstrated the following outcomes:

- Temporary loss of device availability.
- FreeRTOS assertion failures.
- Automatic firmware restarts.
- Recovery of Wi-Fi and MQTT connectivity following some failures.
- One persistent unresponsive condition requiring physical recovery.

A total of five stock-firmware test attempts were documented using one physical Shelly TRV Gen1.

The original three attempts produced one persistent unresponsive condition and two prolonged disruptions followed by recovery.

Two additional controlled tests performed on November 3, 2026, reproduced the same FreeRTOS assertion location, followed by automatic firmware restarts and subsequent network recovery.

Static firmware analysis independently identified the corresponding stack-integrity verification, assertion-handling, and system-reset paths.

However, the exact memory modification responsible for the recorded assertions was not conclusively established.

The internal mechanism responsible for the original persistent failure also remains unresolved.

The confirmed security impact is **Denial of Service (DoS)**.

The investigation did not demonstrate:

- Remote code execution.
- Privilege escalation.
- Controlled arbitrary memory writes.
- Deterministic persistent failure on every attempt.

The available evidence does not establish that all malformed inputs produce identical outcomes.

## 4. Attack Prerequisites

The vulnerable processing path is associated with MQTT messages received through the TRV's configured outbound MQTT client connection.

The demonstrated scenario requires the ability to control or manipulate the relevant broker-to-device data.

Potential threat scenarios include:

- A compromised or attacker-controlled MQTT broker endpoint.
- An attacker capable of manipulating the corresponding plaintext network traffic.
- A compromised network component with sufficient access to interfere with the MQTT communication path.

The investigation does **not** demonstrate that an ordinary MQTT publisher, without additional control over the received data, can exploit the vulnerability through a properly functioning broker.

No unauthenticated public-internet attack path was demonstrated.

No attack path through Shelly Cloud was established.

The vulnerability concerns the device firmware's MQTT implementation rather than the MQTT protocol itself.

## 5. Technical Classification

**Primary weakness:** CWE-191 – Integer Underflow

Static firmware analysis identified insufficient validation of MQTT PUBLISH message-length consistency before an unsigned arithmetic operation.

Under invalid input conditions, the calculation can underflow, resulting in an incorrect length value.

The invalid length state can subsequently influence dynamic stack allocation and memory-copy processing.

Additional reverse engineering established that:

- The affected processing path contains dynamic stack-related memory operations.
- The resulting stack allocation can become inconsistent with the intended memory reservation.
- Subsequent memory-copy processing can operate under invalid bounds assumptions.
- The firmware implements FreeRTOS stack-integrity verification and an assertion-handling mechanism.
- The assertion-handling path requests a system reset.

The physical hardware tests independently confirmed assertion-and-restart behavior consistent with the identified firmware mechanisms.

However, the precise runtime memory-corruption sequence preceding the recorded assertions was not reconstructed.

Potential corruption of specific task-control structures, stack locations, or heap metadata remains unconfirmed.

The investigation therefore does not claim a verified arbitrary-write primitive or remote code execution capability.

Further technical details and evidence limitations are documented in [TECHNICAL_ANALYSIS.md](TECHNICAL_ANALYSIS.md).

## 6. Verification Summary

The vulnerability was investigated through static firmware analysis, offline verification, and controlled physical hardware testing.

| Verification category | Result |
|---|---|
| Static MQTT PUBLISH parser analysis | Length-validation defect verified |
| Unsigned arithmetic underflow | Verified |
| Unsafe stack-related processing path | Statically identified |
| MQTT guard offline qualification | **258/258 tests passed** |
| Independent MQTT corruption controls | **11/11 rejected as expected** |
| Original stock-firmware hardware tests | 3 attempts |
| Additional controlled stock-firmware tests | 2 attempts |
| Total stock-firmware hardware tests | **5 attempts** |
| Reproducible assertion-and-restart behavior | Confirmed in 2 controlled tests |
| Persistent unresponsive condition | Observed in 1 original attempt |
| Remote code execution | Not demonstrated |

The offline verification tests and physical hardware attempts represent different evidence categories and must not be combined into a single test count.

A separate comparison using experimental firmware containing an MQTT validation guard showed continued device responsiveness and eventual MQTT recovery.

Because that experimental firmware also contained unrelated modifications, the comparison does not isolate the guard as the sole cause of the different recovery behavior.

Detailed results are documented in [TEST_RESULTS.md](TEST_RESULTS.md).

## 7. Remediation Status

Shelly confirmed that the original TRV Gen1 has been discontinued and that no official corrective firmware release is planned for this vulnerability.

Consequently, affected users must rely on configuration and network-level mitigations to reduce exposure.

### Manufacturer-recommended mitigations

Shelly recommends:

1. Operate the TRV and its MQTT broker within a trusted local network.
2. Avoid routing MQTT communication over untrusted networks.
3. Disable MQTT functionality when it is not required.

Appropriate network segmentation, broker access controls, and secure network infrastructure can provide additional defense in depth.

Disabling unused MQTT functionality removes exposure through the affected MQTT communication path while the feature remains disabled.

**These mitigations do not correct the underlying firmware vulnerability.**

Additional guidance is available in [MITIGATIONS.md](MITIGATIONS.md).

## 8. Vendor Coordination and Disclosure

The vulnerability was privately reported to Shelly Europe Ltd. under reference **FW-3674**.

Shelly's firmware and security teams reviewed the submitted technical findings and acknowledged the security relevance of the reported issue.

Shelly explicitly confirmed that the vulnerability had not been known to the company before receiving the report.

The manufacturer assigned Security Advisory identifier **SHEL-2026-006**.

Shelly also confirmed that no corrective firmware release is planned for the discontinued TRV Gen1.

The researcher and Shelly agreed to coordinate their public disclosures.

**Confirmed publication date:** Friday, December 11, 2026  
**Confirmed publication time:** 12:00 CET (11:00 UTC)

Shelly confirmed that its official security advisory would be published at the same time.

The manufacturer indicated that a CVE identifier would not be available at the time of the initial publication.

A later CVE assignment may be considered. This advisory will be updated if an identifier is officially assigned.

## 9. Disclosure Boundaries and Research Ethics

The vulnerability was investigated using owned hardware within a controlled testing environment.

This public advisory intentionally excludes:

- Functional exploitation tools.
- MQTT manipulation proxies.
- Exact vulnerability-triggering parameters.
- Malformed MQTT packet samples.
- Vulnerable instruction addresses and offsets.
- Exploitation-oriented memory layouts.
- Step-by-step exploitation instructions.
- Confidential vendor correspondence.

The decision to exclude operational reproduction details was coordinated with Shelly.

Because no official firmware correction is planned, the publication focuses on the confirmed vulnerability, its security impact, evidence limitations, and defensive measures.

The objective is to inform affected users without providing a practical procedure for disrupting deployed devices.

## 10. References

### Official resources

- [Shelly Security Portal](https://security.shelly.com/)
- [Shelly Vulnerability Disclosure Policy](https://security.shelly.com/legal/vulnerability-disclosure-policy/)
- [CWE-191 – Integer Underflow](https://cwe.mitre.org/data/definitions/191.html)
- [MQTT Version 3.1.1 – OASIS Specification](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html)

### Vendor identifiers

- Security Advisory: `SHEL-2026-006`
- Vendor case reference: `FW-3674`

### Independent research documentation

- [Technical Analysis](TECHNICAL_ANALYSIS.md)
- [Test Results](TEST_RESULTS.md)
- [Mitigation Guidance](MITIGATIONS.md)
- [References and Research Sources](REFERENCES.md)

The direct link to the official Shelly Security Advisory may be added after publication.

## 11. Researcher Credit

**Hans-Peter Klein**

Independent vulnerability discovery, firmware reverse engineering, physical hardware validation, technical documentation, and coordinated vulnerability disclosure.

The findings were independently investigated using static analysis, controlled offline verification, and physical hardware tests.

---

*This document is an independent security research advisory and is not an official security advisory or technical publication issued by Shelly Europe Ltd.*
