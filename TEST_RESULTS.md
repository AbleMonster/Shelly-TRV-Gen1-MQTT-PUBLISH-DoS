# Test Results – MQTT PUBLISH Denial-of-Service Vulnerability

**Project:** Shelly TRV Gen1 – MQTT PUBLISH DoS  
**Researcher:** Hans-Peter Klein  
**Vendor reference:** FW-3674  
**Security advisory:** SHEL-2026-006  
**Verified affected firmware:** 2.2.4  
**Firmware build:** `20240619-130912/v2.2.4@ee290818`

---

## 1. Purpose

This document summarizes the verification and testing performed during the investigation of the MQTT PUBLISH length-validation vulnerability affecting the original Shelly TRV Gen1.

It provides a consolidated account of:

- Static firmware verification.
- Deterministic offline qualification.
- Physical hardware reproduction.
- Device availability and recovery observations.
- Firmware assertion and reset evidence.
- Experimental firmware comparison.
- Evidence limitations and unresolved questions.

The results are separated by evidence type to avoid confusing static verification, offline execution, historical observations, and physical hardware testing.

The additional firmware analysis submitted to Shelly under reference FW-3674 is incorporated where relevant.

Exact triggering inputs, manipulation tools, memory offsets, and exploitation procedures are intentionally excluded.

## 2. Test Environment

### 2.1 Target device

| Component | Configuration |
|---|---|
| Device | Shelly TRV Gen1 |
| Model | SHTRV-01 |
| Processor architecture | ARM Cortex-M4 |
| Official firmware | 2.2.4 |
| Firmware build | `20240619-130912/v2.2.4@ee290818` |
| MQTT connectivity | Configured MQTT client connection |
| Test environment | Controlled local network |
| Physical ownership | Researcher's own device |

The physical stock-firmware tests were documented using one Shelly TRV Gen1.

The environment allowed observation of device connectivity, management interfaces, firmware behavior, and diagnostic output where available.

The controlled investigation involved manipulation of the relevant MQTT communication stream within a local test environment.

No tests were conducted against third-party devices or public infrastructure.

### 2.2 Analysis and verification tools

The research used:

- Ghidra for firmware reverse engineering.
- REA-assisted binary analysis.
- Custom static-verification utilities.
- Deterministic offline execution tests.
- Controlled local network-testing infrastructure.
- Device diagnostics and runtime observations.

Static findings were evaluated using disassembly, control-flow reconstruction, and available instruction-level evidence.

## 3. Evidence Categories

The investigation uses the following classifications.

| Classification | Meaning |
|---|---|
| **Statically verified** | Established through firmware disassembly, control-flow analysis, or binary verification |
| **Offline verified** | Confirmed through deterministic tests outside the physical target device |
| **Dynamically confirmed** | Observed during controlled execution on physical hardware |
| **Historical physical observation** | Documented during earlier hardware tests, with incomplete retained instrumentation |
| **Inferred / hypothetical** | Technically plausible but dependent on unverified assumptions |
| **Not demonstrated** | Not established by the available experimental evidence |

These categories apply to individual findings rather than entire test reports.

A successful static verification does not automatically establish a corresponding physical runtime outcome.

Similarly, an observed runtime failure does not, by itself, identify every preceding internal memory operation.

## 4. Static Firmware Verification

Reverse engineering of the official firmware identified insufficient validation of MQTT PUBLISH message-length consistency.

The investigation verified:

- The affected MQTT PUBLISH decoding path.
- An insufficient length-consistency check.
- An unsigned arithmetic underflow condition.
- Propagation of invalid length information into downstream processing.
- Dynamic stack-allocation operations influenced by the invalid length state.
- A subsequent memory-copy operation dependent on valid allocation and length assumptions.

**Result: VERIFIED**

The identified arithmetic weakness is consistent with **CWE-191 – Integer Underflow**.

### 4.1 Additional stack-processing findings

The supplementary analysis established that the affected processing path contains dynamic stack allocation followed by payload-copy handling.

The generated stack-pointer adjustment can become inconsistent with the intended memory reservation when the preceding unsigned calculation underflows.

The subsequent forward-copy operation may cross intended stack-memory boundaries if execution reaches and completes the relevant memory accesses.

These findings establish an unsafe memory-processing path.

They do not independently prove that a specific task-control structure, stack sentinel, or heap allocation was corrupted during a physical test.

### 4.2 FreeRTOS task and assertion analysis

The supplementary investigation reconstructed relevant FreeRTOS mechanisms, including:

- The MQTT read task's 4,096-byte stack configuration.
- Separate allocation of task-stack and task-control structures.
- Stack-sentinel integrity verification.
- Firmware assertion handling.
- An explicit system-reset request following the assertion path.

Static analysis associated the observed assertion location with a stack-integrity verification mechanism.

The assertion handler was traced to a reset routine that requests a system reset through the ARM Cortex-M System Control Block.

**Evidence classification:** Statically verified.

The precise memory modification preceding the observed assertion was not established.

## 5. Offline MQTT Guard Qualification

An experimental firmware validation guard was evaluated through deterministic offline testing.

The tests exercised emitted firmware instructions rather than relying solely on source-level expectations.

### 5.1 Qualification summary

| Test category | Result |
|---|---|
| MQTT emitted-code parser, boundary, and worker tests | **258/258 PASS** |
| Independent MQTT corruption controls | **11/11 rejected as expected** |
| Independent byte-level verification | Passed |
| Valid-message behavior preservation | Verified within tested cases |
| Malformed-message rejection | Verified within tested cases |

The 258 tests were executed in an offline target-execution environment.

**They were not 258 physical hardware tests.**

The independent corruption controls provide additional verification and are not counted as physical test attempts.

### 5.2 Test coverage

The qualification included:

- Valid MQTT PUBLISH message handling.
- Message-length consistency checks.
- Boundary and equality conditions.
- Rejection of inconsistent length states.
- Preservation of existing parser behavior.
- MQTT Quality-of-Service handling.
- Callback suppression for qualified malformed inputs.
- Register and processor-state preservation.
- Error-path continuation.
- Verification of emitted instruction sequences.

The tests also examined whether the experimental guard introduced unwanted changes to the surrounding parser behavior.

### 5.3 Qualification boundaries

The offline results establish that the emitted validation implementation behaved as expected within the verified test model.

They do not independently establish:

- Complete real-device timing behavior.
- All network transport conditions.
- Every possible FreeRTOS scheduling state.
- All physical heap-allocation arrangements.
- Long-term firmware stability.
- Equivalent behavior across different hardware or firmware versions.

**Conclusion:** The MQTT guard passed the documented offline qualification, but this result must not be interpreted as complete physical-device validation.

## 6. Stock Firmware – Physical Hardware Tests

A total of five stock-firmware test attempts were documented using one physical Shelly TRV Gen1.

The five attempts were divided into two groups with different levels of runtime instrumentation.

### 6.1 Original investigation – three attempts

The first three physical tests demonstrated differing device-availability outcomes.

| Observed outcome | Attempts |
|---|---:|
| Persistent unresponsive condition requiring physical recovery | 1 |
| Prolonged disruption followed by eventual recovery | 2 |
| **Total** | **3** |

#### Persistent unresponsive condition

During one original attempt, the device became persistently unresponsive.

The recorded observations included:

- The device display remained dark.
- Front-panel buttons produced no observable response.
- HTTP interface and API were unavailable.
- Normal remote control was unavailable.
- No automatic recovery was observed during the monitoring period.
- Physical intervention was required to restore operation.

The valve motor was not independently tested during this condition.

No complete processor-state or memory snapshot was available.

Therefore, the failure demonstrates an availability impact but does not conclusively identify the internal cause.

**Evidence classification:** Historical physical observation.

#### Delayed-recovery outcomes

Two other original attempts caused prolonged operational disruption.

The device subsequently regained availability and restored MQTT connectivity without physical intervention.

The retained evidence does not establish whether these recoveries involved complete MCU resets, task restarts, MQTT client recovery, or other internal mechanisms.

**Evidence classification:** Historical physical observations.

### 6.2 Additional controlled validation – November 3, 2026

Two additional tests were performed using official stock firmware 2.2.4.

Both produced observable firmware assertion failures followed by automatic restarts.

Both recorded the same FreeRTOS assertion:

`vAssertCalled ../../devices/shelly-valve/src/main.c, 1185`

| Observation | Controlled test 1 | Controlled test 2 |
|---|---|---|
| Official firmware 2.2.4 | Confirmed | Confirmed |
| Same FreeRTOS assertion location | Observed | Observed |
| Automatic restart | Observed | Observed |
| Reboot counter increased | 1 → 2 | 2 → 3 |
| Wi-Fi connectivity restored | Yes | Yes |
| MQTT connectivity restored | Yes | Yes |
| Persistent device freeze | Not observed | Not observed |
| Physical recovery required | No | No |

The repeated assertion and subsequent restart establish reproducibility of this failure outcome under the tested conditions.

The static firmware analysis identifies a corresponding assertion-handling and system-reset path.

However, no complete live memory snapshot was obtained during either event.

The tests therefore do not conclusively identify the precise memory modification responsible for the assertion.

During the second controlled test, MQTT disconnect and reconnect activity was also recorded before the assertion in the available logs.

Because the proxy and device timestamps were not independently synchronized, the precise timing relationship between these intermediate events cannot be established solely from their timestamps.

**Evidence classification:** Dynamically confirmed.

### 6.3 Interpretation of the assertion

The repeated assertion is consistent with the FreeRTOS stack-sentinel verification mechanism reconstructed during firmware analysis.

This relationship is supported by the assertion location and the independently analyzed control flow.

Nevertheless, the available evidence does not identify:

- The specific task-control structure evaluated at the time of failure.
- The actual sentinel contents.
- The precise memory location modified before the assertion.
- The complete runtime allocation layout.
- Whether a particular task-control field or adjacent allocation was corrupted.

The assertion and reset outcome is confirmed.

The preceding memory-corruption sequence remains unresolved.

## 7. Physical Hardware Test Summary

| Test group | Firmware | Attempts | Primary outcome |
|---|---|---:|---|
| Original investigation | Stock 2.2.4 | 3 | One persistent failure and two delayed recoveries |
| Additional controlled validation | Stock 2.2.4 | 2 | Two identical assertion-location events followed by restarts and network recovery |
| **Total stock testing** | **Stock 2.2.4** | **5** | **Denial-of-service effects demonstrated** |

The original and additional tests were not identical experiments.

The original test group had more limited diagnostic instrumentation.

The additional controlled tests provided stronger direct evidence of reproducible firmware assertion and restart behavior.

The available sample size is insufficient to estimate the probability of persistent failure in deployed devices.

## 8. Experimental Firmware Comparison

One separate physical comparison was conducted using experimental firmware containing an MQTT PUBLISH length-validation guard.

The experimental firmware was not a guard-only build.

It contained additional research modifications unrelated to the MQTT vulnerability.

### 8.1 Observed outcome

During the experimental test:

- MQTT connectivity was interrupted.
- The device remained responsive.
- HTTP, UI, and API access remained available.
- MQTT connectivity subsequently recovered.
- A persistent device failure was not observed.

**Evidence classification:** Dynamically confirmed.

### 8.2 Interpretation

The experimental firmware behaved differently from the persistent failure observed during the original stock tests.

However, because the firmware contained multiple modifications, the comparison cannot establish that the MQTT validation guard alone caused the different behavior.

The experimental build is not presented as an officially supported security update.

## 9. Comparison of Observed Recovery Behavior

| Observation | Original stock tests | Additional stock tests | Experimental firmware |
|---|---|---|---|
| Number of attempts | 3 | 2 | 1 |
| Persistent failure | 1 observed | Not observed | Not observed |
| Prolonged disruption | 2 observed | Not separately classified | Not observed |
| Firmware assertions | Not independently captured | Same assertion location twice | Not reported |
| Automatic MCU restart | Not independently established | Confirmed in both | Not established |
| Network recovery | Observed after recovery | Confirmed in both | Confirmed |
| Manual physical recovery | Required once | Not required | Not required |
| Isolated guard comparison | No | No | No |

This comparison documents the observed outcomes.

It does not establish the frequency or likelihood of any specific failure mode.

## 10. Investigation of the Assertion and Persistent Failure

The investigation produced two distinct categories of runtime failure:

1. A persistent unresponsive condition in the original hardware tests.
2. Repeatable firmware assertions followed by automatic resets in the additional controlled tests.

These outcomes must not be treated as identical internal failure mechanisms.

### 10.1 Assertion-to-reset path

Static firmware analysis traced the observed assertion location to FreeRTOS stack-integrity verification.

The reconstructed assertion-handling mechanism invokes a firmware routine that requests a system reset.

The controlled hardware tests recorded matching assertions followed by restarts.

Together, these results support the assertion-to-reset relationship.

### 10.2 Unresolved preceding memory state

Several possible internal mechanisms were investigated, including:

- Invalid stack-related processing.
- Potential corruption of task-related memory.
- Potential heap metadata corruption.
- Possible interference with internal runtime structures.

The available runtime data does not conclusively identify any of these mechanisms as the specific cause of the observed assertions.

The malformed forward-copy behavior does not, by itself, demonstrate a direct overwrite of the MQTT task's own stack sentinel.

Possible indirect mechanisms depend on runtime memory placement and unobserved memory modifications.

### 10.3 Persistent failure

The original persistent failure required physical recovery.

The following information was not independently captured during that event:

- Complete processor fault state.
- Exact corrupted memory location.
- Live heap allocation layout.
- Task-control-block contents.
- Complete scheduler state.

Accordingly, the persistent failure is documented as an observed hardware outcome with an unresolved precise internal mechanism.

No evidence establishes that this failure followed the same assertion-and-reset sequence as the additional controlled tests.

## 11. Confirmed and Unconfirmed Findings

| Research finding | Evidence status |
|---|---|
| MQTT PUBLISH length-validation defect | Statically verified |
| Unsigned arithmetic underflow | Statically verified |
| Invalid length propagation | Statically verified |
| Incorrect effective dynamic stack allocation | Statically verified |
| Potential out-of-bounds forward-copy behavior | Statically verified, conditional |
| MQTT read task stack configuration | 4,096 bytes, statically verified |
| FreeRTOS stack-sentinel verification path | Statically verified |
| Assertion handler requesting system reset | Statically verified |
| MQTT guard offline qualification | 258/258 passed |
| Independent corruption controls | 11/11 rejected as expected |
| Stock firmware denial of service | Dynamically confirmed |
| Same FreeRTOS assertion in two controlled tests | Dynamically confirmed |
| Automatic firmware restarts | Dynamically confirmed |
| Persistent unresponsive condition | Historically observed once |
| Exact runtime memory-corruption sequence | Unconfirmed |
| Specific task-control-block corruption | Hypothetical |
| Specific heap metadata corruption | Hypothetical |
| Controlled arbitrary-memory writes | Not demonstrated |
| Remote code execution | Not demonstrated |
| Isolated physical effectiveness of MQTT guard | Not established |

## 12. Reproducibility and Limitations

The controlled stock-firmware tests demonstrate reproducible assertion-and-restart behavior under laboratory conditions.

However, the investigation does not establish:

- A deterministic persistent failure on every attempt.
- Identical outcomes across different devices.
- Identical behavior across other firmware versions.
- A particular runtime memory-corruption mechanism.
- An arbitrary-code-execution capability.
- Direct exploitation by an ordinary MQTT publisher through a correctly functioning broker.
- Default public-internet exposure.
- A Shelly Cloud attack path.

The original hardware observations and the additional controlled tests must remain separate evidence categories.

The offline guard qualification and physical runtime observations must likewise not be combined into a single test count.

The static reconstruction of the stack and reset paths strengthens the technical explanation but does not replace missing runtime memory evidence.

## 13. Responsible Disclosure and Test Material

All physical experiments were conducted in a controlled environment using equipment under the researcher's control.

The confidential research material was maintained separately from this public report.

This public document does not include:

- Exact malformed MQTT inputs.
- Exploit-triggering parameter values.
- Operational proxy configurations.
- Packet-level reproduction procedures.
- Vulnerable instruction addresses or offsets.
- Functional attack scripts.
- Detailed exploit instructions.

These restrictions are intentional because no official firmware correction is planned for the discontinued device.

## 14. Overall Assessment

The investigation established a statically verified MQTT PUBLISH length-validation defect in official Shelly TRV Gen1 firmware 2.2.4.

The associated unsigned integer underflow was verified through firmware analysis.

The supplementary analysis identified an incorrect effective dynamic stack allocation and potentially unsafe subsequent memory-copy processing.

The MQTT read task stack configuration, FreeRTOS stack-sentinel verification mechanism, assertion-handling path, and system-reset request were also reconstructed.

Physical testing confirmed denial-of-service consequences, including assertion failures, automatic restarts, temporary unavailability, and one historically observed persistent unresponsive condition.

The additional controlled tests reproduced the same FreeRTOS assertion and subsequent automatic restart.

Offline qualification of the experimental MQTT guard completed successfully with **258 of 258 tests passing**.

The results do not establish remote code execution, arbitrary controlled memory writes, the precise internal cause of the original persistent failure, or the complete memory-corruption sequence preceding the recorded assertions.

The demonstrated vulnerability was reported to Shelly under **FW-3674** and acknowledged by the manufacturer as a security issue.

---

**Researcher:** Hans-Peter Klein  
**Related documents:** [Technical Analysis](TECHNICAL_ANALYSIS.md) | [Security Advisory](SECURITY_ADVISORY.md)

*This document summarizes independently performed security research. It is not an official test report issued by Shelly Europe Ltd.*