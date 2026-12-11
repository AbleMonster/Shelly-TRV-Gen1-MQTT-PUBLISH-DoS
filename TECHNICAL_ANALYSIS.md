# Technical Analysis – MQTT PUBLISH Length Validation Vulnerability

**Product:** Shelly TRV Gen1 (SHTRV-01)  
**Firmware:** 2.2.4  
**Firmware build:** `20240619-130912/v2.2.4@ee290818`  
**Finding:** MQTT PUBLISH length-validation defect  
**Vendor reference:** FW-3674  
**Security advisory:** SHEL-2026-006  
**Researcher:** Hans-Peter Klein

---

## 1. Purpose and Scope

This document presents the technical findings from an independent reverse-engineering investigation of the MQTT PUBLISH message-processing implementation in the Shelly TRV Gen1.

The analysis focuses on:

- The affected MQTT processing component.
- The underlying length-validation defect.
- The unsigned arithmetic underflow identified in the firmware.
- The relationship between the malformed length state and subsequent stack allocation and memory processing.
- The FreeRTOS task-stack organization and stack-sentinel verification mechanism.
- The firmware assertion and system-reset paths.
- Evidence obtained through static analysis and physical hardware testing.
- Limitations of the available evidence.

The investigation combines the original security research with additional technical findings from the supplementary analysis submitted to Shelly under reference FW-3674.

This document deliberately excludes exploit construction details, exact triggering values, vulnerable instruction addresses, operational packet structures, and attack procedures.

## 2. Firmware and Runtime Environment

The verified target was the official Shelly TRV Gen1 firmware:

`20240619-130912/v2.2.4@ee290818`

The device uses an ARM Cortex-M4 microcontroller and an embedded real-time operating environment based on FreeRTOS.

The MQTT client establishes an outbound connection to the configured MQTT broker.

Received MQTT data is processed through the firmware's network-receive, message-framing, and MQTT decoding components.

The affected processing path is associated specifically with incoming MQTT PUBLISH messages.

The investigation additionally examined the MQTT read task, its stack allocation, related FreeRTOS task-control structures, and the firmware's assertion-handling mechanism.

The research did not establish equivalent vulnerable behavior in other Shelly device generations.

## 3. Analysis Methodology

The investigation combined several complementary approaches.

### 3.1 Static firmware analysis

The official firmware image was examined using Ghidra and supporting reverse-engineering tools.

The analysis focused on reconstructing the MQTT input-processing path and understanding how message-length information influences subsequent firmware operations.

Relevant operations included:

- MQTT message framing.
- PUBLISH decoding.
- Length extraction and validation.
- Unsigned arithmetic.
- Dynamic stack allocation.
- Stack-based memory operations.
- Payload-copy handling.
- FreeRTOS task-stack allocation.
- Task-control structures and scheduler checks.
- Firmware assertion handling and system reset.

Individual findings were cross-checked against disassembly, control flow, emitted machine instructions, and available static evidence.

### 3.2 Offline verification

A separate offline verification environment was used to evaluate the identified parser conditions and the behavior of an experimental validation guard.

The verification included malformed-input boundaries, rejection of inconsistent length states, and preservation of valid-message processing.

The MQTT guard qualification completed 258 deterministic offline tests successfully.

These tests exercised the relevant emitted firmware behavior within the verification environment.

They were not physical hardware tests.

The offline results support the static analysis but are not substitutes for complete physical runtime validation.

Detailed test information is provided in [TEST_RESULTS.md](TEST_RESULTS.md).

### 3.3 Physical runtime validation

Selected findings were tested on an actual Shelly TRV Gen1 running official firmware 2.2.4.

The test environment was controlled and used equipment under the researcher's control.

The investigation recorded:

- Device availability.
- HTTP and API responsiveness.
- MQTT connectivity and recovery.
- Firmware assertion messages.
- Automatic restart behavior.
- Reboot-counter changes.
- Diagnostic output where available.

Testing was not performed against third-party devices or public infrastructure.

Five stock-firmware test attempts were documented using one physical Shelly TRV Gen1.

## 4. MQTT Input Processing

The affected firmware receives MQTT messages through its configured client connection.

The processing sequence can be described at a high level as:

1. Network data is received through the MQTT client connection.
2. MQTT framing determines the available message representation.
3. The PUBLISH decoder interprets message structure and associated length information.
4. Message metadata and payload information are passed to subsequent processing.
5. The firmware performs memory-allocation and payload-processing operations associated with the decoded message.
6. Subsequent firmware processing depends on the validity of the derived lengths and memory state.

The vulnerability exists at the boundary between interpreting length information and using the resulting values in arithmetic and memory operations.

The critical issue is not the MQTT protocol itself, but the device firmware's handling of inconsistent message-length information.

The vulnerable processing path is reachable through data received from the configured MQTT broker connection.

The demonstrated test arrangement involved controlled manipulation of this communication stream.

## 5. Root Cause: Insufficient Length Validation

### 5.1 Missing consistency check

Static analysis identified a missing validation condition involving the relationship between the available message length and the length of the decoded PUBLISH metadata.

The firmware performs unsigned arithmetic using values derived from the received message.

A required consistency relationship is not adequately enforced before the calculation.

Under an invalid input condition, this allows an arithmetic underflow.

The decoder does not consistently reject the invalid length state before it reaches subsequent processing.

### 5.2 Unsigned integer underflow

Unsigned integer arithmetic wraps according to the width of the underlying integer type.

When a subtraction produces a mathematically negative result, an unsigned representation may instead contain a large positive value.

In the affected code path, this invalid result can be propagated into subsequent processing rather than being rejected as an error.

This behavior is classified as:

**CWE-191 – Integer Underflow**

The classification describes the demonstrated arithmetic weakness.

It should not be interpreted as an independently verified vendor-assigned CWE classification.

### 5.3 Downstream processing

The supplementary firmware analysis established that the invalid length state affects more than the logical interpretation of the MQTT payload.

The affected path includes a variable-length stack allocation followed by memory-copy processing.

The allocation is derived from length information influenced by the MQTT decoder.

When the unsigned calculation underflows, the emitted stack-allocation arithmetic no longer reserves memory according to the intended allocation size.

Instead, the resulting stack-pointer adjustment can move in the opposite direction from the intended reservation.

The subsequent memory-copy operation relies on assumptions that are no longer valid.

Static instruction-level analysis identified a forward-copy operation whose effective bounds are not independently constrained by a validated received-message length and a valid stack allocation.

Consequently, the affected processing path can cross intended stack-memory boundaries if the relevant memory accesses complete.

This establishes a more specific memory-safety concern than an isolated arithmetic underflow.

However, the static findings do not establish that every theoretically possible memory-corruption outcome occurred during the observed hardware failures.

The distinction between unsafe dataflow, a potentially out-of-bounds operation, and dynamically confirmed memory corruption remains essential.

## 6. Memory-Safety Investigation

The reverse-engineering work examined the relationship between MQTT input processing, dynamic stack allocation, and the firmware's FreeRTOS memory organization.

Areas of investigation included:

- Temporary stack allocation.
- Payload-copy behavior.
- MQTT read task stack configuration.
- FreeRTOS task-control structures.
- Heap allocation behavior.
- Stack-sentinel verification.
- Runtime assertions and reset handling.

### 6.1 Stack and buffer handling

The firmware analysis identified dynamic stack-related memory operations in the MQTT message-processing path.

The reconstructed MQTT read task configuration specifies a stack allocation of **4,096 bytes**.

This stack size was established from the task-creation configuration and the corresponding stack-element size.

It corrects an earlier interpretation of the task-stack configuration that underestimated the allocated stack size.

Static analysis established that length information derived from incoming MQTT PUBLISH messages can influence subsequent stack allocation and payload-processing operations.

When malformed length information causes an unsigned arithmetic underflow, the resulting invalid value can violate the assumptions underlying these operations.

The emitted instructions implement an effective stack-pointer adjustment inconsistent with the intended memory reservation.

The investigation additionally identified a forward-copy operation capable of reaching beyond the intended stack-processing region if execution proceeds through the relevant accesses.

Potentially affected areas include callback-local data, saved execution context, and memory beyond the allocated task-stack boundary.

However, the exact runtime memory state and the specific memory locations affected during the physical hardware failures were not captured.

Therefore, the static findings establish a memory-safety weakness but do not independently prove corruption of a particular stack location, task-control structure, or adjacent allocation during the observed failures.

### 6.2 FreeRTOS task structures and allocation layout

A separate analysis examined possible relationships between the MQTT read task's stack allocation and its FreeRTOS Task Control Block (TCB).

The firmware allocates the MQTT read task's stack and TCB separately.

The reconstructed allocation process uses a heap allocator that maintains allocation metadata and serves requests according to available free-memory regions.

Under certain heap layouts, separately allocated task structures may occupy adjacent memory regions.

The analysis identified a layout-dependent possibility that malformed memory processing could affect task-control information beyond the allocated stack.

One candidate mechanism involves corruption of a stack-base reference subsequently used by the scheduler.

This possibility is relevant because the scheduler relies on task-control information when performing stack-integrity checks.

However, the following conditions were not confirmed during the physical tests:

- The exact heap allocation layout.
- Whether the MQTT task stack and its TCB were adjacent.
- Whether any stack-base reference was modified.
- Which task-control structure was involved in the observed assertion.
- The actual memory values inspected when the assertion occurred.

The proposed TCB-corruption mechanism therefore remains a technically supported hypothesis, not a dynamically demonstrated root cause.

### 6.3 Stack-sentinel verification

The supplementary analysis identified a FreeRTOS stack-integrity verification mechanism within the firmware.

The MQTT read task's stack is initialized using a recognizable memory-fill pattern.

A small sentinel region at the stack boundary is used to detect certain forms of stack corruption.

The scheduler obtains task-stack information from the corresponding task-control structure and checks the expected sentinel contents.

If the checked values do not match the expected pattern, the firmware enters an assertion path.

Static analysis traced this verification mechanism to the assertion location subsequently observed during the additional hardware tests.

An important limitation was also established.

The malformed forward-copy direction does not, by itself, demonstrate a direct overwrite of the MQTT read task's own low-address stack sentinel.

The analysis instead identified possible indirect explanations, including corruption of task-control information used to locate or evaluate a sentinel.

Such explanations depend on runtime memory placement and actual memory modifications.

The available evidence does not establish that any particular sentinel or task-control field was corrupted.

### 6.4 Heap behavior

The investigation also examined the FreeRTOS heap implementation and relevant allocation sequences.

Potential consequences of invalid memory processing were analyzed against the reconstructed heap behavior.

The allocator's placement decisions depend on the available free regions and the allocation sequence at runtime.

An adjacent layout could expose additional memory structures to an out-of-bounds operation.

However, the exact live allocation layout was not captured during the failing hardware tests.

These findings describe possible mechanisms, not confirmed causes of the persistent device failure or the later assertion events.

No controlled arbitrary-memory-write capability was demonstrated.

## 7. Physical Hardware Observations

Five stock-firmware test attempts were documented using one physical Shelly TRV Gen1.

The tests can be divided into two evidence groups.

### 7.1 Original investigation

The original three test attempts produced differing availability outcomes.

One test resulted in a persistent unresponsive condition.

During that failure:

- The normal HTTP interface was unavailable.
- The API could not be accessed.
- The device did not respond through its normal local control functions.
- No automatic recovery was observed during the recorded monitoring period.
- Physical intervention was required to restore operation.

Two other attempts resulted in prolonged disruption followed by eventual recovery.

The original test group had limited diagnostic instrumentation, and not every internal runtime state could be reconstructed.

In particular, no complete live memory snapshot was available from the persistent failure.

The exact internal mechanism of that failure remains unresolved.

### 7.2 Additional controlled validation

Two additional stock-firmware tests were performed on November 3, 2026.

Both tests used the same official firmware baseline.

Both produced the same observable FreeRTOS assertion:

`vAssertCalled ../../devices/shelly-valve/src/main.c, 1185`

The assertion was followed by an automatic firmware restart.

The reboot counter advanced from 1 to 2 during the first controlled test and from 2 to 3 during the second.

Following the restarts, Wi-Fi and MQTT connectivity were restored.

These results demonstrate repeatable assertion-and-restart behavior under the tested conditions.

The repeated assertion is consistent with the stack-sentinel verification path identified during static analysis.

However, the hardware tests did not capture the live task stack, the failing TCB, the evaluated sentinel values, or the exact memory modification responsible for the assertion.

During the second test, an MQTT disconnect and reconnect were also recorded before the assertion in the available logs.

Because the proxy and device timestamps were not independently synchronized, the precise ordering and causal relationship of these intermediate events cannot be established solely from their recorded timestamps.

The tests therefore confirm the firmware assertion and restart outcome without proving the complete intermediate memory-corruption sequence.

They also do not demonstrate that every triggering event necessarily produces a persistent device failure.

### 7.3 Consolidated findings

| Observed behavior | Evidence |
|---|---|
| Temporary device unavailability | Confirmed |
| Firmware assertion failures | Confirmed |
| Same assertion location in two controlled tests | Confirmed |
| Automatic firmware restarts | Confirmed |
| Reboot-counter increases | Confirmed |
| Subsequent network recovery | Confirmed in additional tests |
| Persistent unresponsive state | Observed in one original test |
| Persistent failure on every attempt | Not established |
| Exact runtime memory corruption | Not established |
| Remote code execution | Not demonstrated |

The confirmed security impact is a denial of service affecting device availability.

## 8. Assertion Handling, System Reset, and Persistent Failure

### 8.1 Statically verified assertion path

The supplementary reverse-engineering investigation traced the observed FreeRTOS assertion to a stack-sentinel verification routine.

The routine evaluates expected stack-boundary values using task-control information.

When the integrity check fails, the firmware invokes its assertion-handling path.

This corresponds to the assertion location observed in both additional controlled hardware tests.

The static reconstruction therefore establishes a direct relationship between the recorded assertion message and an implemented stack-integrity check.

It does not establish which memory operation caused that integrity check to fail.

### 8.2 System-reset mechanism

The assertion handler was also examined at the instruction level.

Static analysis established that the handler invokes a firmware reset routine.

The reset routine requests a system reset through the ARM Cortex-M System Control Block.

This provides a verified firmware-level explanation for the automatic restarts observed after the assertion messages.

The relevant evidence therefore consists of two complementary observations:

- Static analysis identified the assertion-handling and system-reset paths.
- Physical hardware tests recorded matching assertions followed by automatic restarts.

Together, these findings establish the assertion-to-reset relationship with substantially greater confidence than the unresolved memory-corruption mechanism preceding the assertion.

### 8.3 Persistent failure in the original investigation

The original investigation also included one persistent failure requiring physical recovery.

Several potential internal mechanisms were considered, including memory corruption affecting task state, heap metadata, or other runtime structures.

The available evidence does not conclusively establish which mechanism caused that specific failure.

In particular, the static reconstruction of potentially adjacent memory structures does not demonstrate that such adjacency existed during the failing test.

The original persistent failure cannot automatically be equated with the assertion-and-reset behavior observed in the later controlled tests.

The persistent failure should therefore be treated as an observed hardware outcome with an unresolved precise internal cause.

This limitation does not invalidate the independently reproduced denial-of-service behavior.

## 9. Experimental Firmware Comparison

The research also included testing with an experimental firmware variant containing an additional MQTT PUBLISH length-validation guard.

In the observed comparison, MQTT processing was interrupted, but the device remained responsive and later recovered.

HTTP, UI, and API access remained available during the observed interruption.

This provides useful comparative evidence.

However, the experimental firmware contained additional modifications unrelated to the MQTT vulnerability.

Consequently, the comparison does not isolate the MQTT guard as the sole explanation for the different recovery behavior.

The offline qualification of the MQTT guard supports its intended validation behavior within the test model.

It does not establish complete physical-device safety or long-term stability.

The investigation does not present this experimental firmware as an officially supported security update.


## 10. Attack-Surface Assessment

The vulnerable decoder processes data received through the TRV's configured MQTT connection.

The demonstrated test arrangement involved controlled manipulation of the relevant MQTT communication stream.

Potentially relevant attacker capabilities include:

- Control of the configured MQTT broker endpoint.
- Compromise of infrastructure handling broker-to-device communication.
- Sufficient network access to manipulate the plaintext MQTT stream.

The demonstrated evidence does not establish exploitation through ordinary MQTT publishing permissions alone.

It also does not establish an unauthenticated remote attack against a device directly exposed through the public internet.

No Shelly Cloud attack path was demonstrated.

These distinctions matter when assessing realistic deployment risk.

The vulnerability exists in the firmware's MQTT input handling, but practical exploitation depends on the attacker's ability to influence the relevant received data.

## 11. Evidence Classification

| Research conclusion | Classification |
|---|---|
| Missing MQTT PUBLISH length-consistency validation | Statically verified |
| Unsigned arithmetic underflow | Statically verified |
| Invalid length propagation into downstream processing | Statically verified |
| Incorrect effective dynamic stack allocation | Statically verified |
| Forward-copy operation capable of crossing intended stack boundaries | Statically verified, conditional on memory accesses completing |
| MQTT read task stack size of 4,096 bytes | Statically verified |
| Separate allocation of MQTT task stack and TCB | Statically verified |
| FreeRTOS stack-sentinel verification path | Statically verified |
| Assertion handler requesting a system reset | Statically verified |
| Denial of service on official firmware 2.2.4 | Runtime confirmed |
| Same FreeRTOS assertion in two controlled tests | Runtime confirmed |
| Automatic firmware restarts following those assertions | Runtime confirmed |
| Persistent device unavailability | Observed in one original test |
| Exact runtime memory-corruption sequence | Unconfirmed |
| Corruption of the MQTT task's TCB stack-base pointer | Hypothetical |
| Heap metadata corruption | Hypothetical |
| Specific sentinel corruption mechanism | Unconfirmed |
| Controlled arbitrary memory writes | Not demonstrated |
| Remote code execution | Not demonstrated |
| Effect of an isolated MQTT-only firmware fix | Not independently established |

This classification separates verified implementation behavior from observed consequences and unconfirmed explanatory hypotheses.

In particular, the static evidence supports a potentially out-of-bounds memory operation, while the hardware evidence confirms assertions and restarts.

The specific memory modification connecting those findings remains unverified.

## 12. Remediation Considerations

A robust correction should reject inconsistent MQTT PUBLISH length information before it is used in arithmetic, memory allocation, or downstream payload processing.

The implementation should enforce the relevant length relationships before performing unsigned subtraction.

Dynamic stack allocations must not rely on unvalidated network-derived lengths.

Memory-copy operations should remain bounded by validated input sizes and available destination capacity.

Error handling should preserve valid-message behavior while ensuring malformed messages do not result in unsafe memory operations.

The research evaluated an experimental validation guard using offline tests.

Shelly has confirmed that no official corrective firmware update is planned for the discontinued TRV Gen1.

Users should therefore follow the manufacturer's network-level mitigation guidance.

Additional defensive recommendations are documented in [MITIGATIONS.md](MITIGATIONS.md).

## 13. Disclosure Boundaries

This public document does not include:

- Exact malformed-message parameters.
- Operational packet structures for reproducing the vulnerability.
- Proxy scripts or exploitation tools.
- Vulnerable instruction offsets.
- Detailed exploit-oriented memory layouts.
- Specific corruption targets or exploitation procedures.
- Instructions for targeting deployed devices.

These exclusions are intentional because no official firmware correction is planned.

The underlying technical weakness, relevant firmware mechanisms, and observed security impact can be documented without distributing a practical exploitation procedure.

The complete confidential research material remains separate from this public documentation.

## 14. Conclusion

Independent reverse engineering identified an insufficient MQTT PUBLISH length-consistency check in Shelly TRV Gen1 firmware 2.2.4.

Static analysis verified an unsigned integer underflow and propagation of invalid length information into subsequent processing.

The supplementary analysis established that the invalid length state can affect dynamic stack allocation and a subsequent forward-copy operation.

The firmware's MQTT read task stack configuration, FreeRTOS stack-sentinel verification, assertion-handling mechanism, and explicit system-reset path were also reconstructed.

Controlled hardware tests independently confirmed denial-of-service effects, including firmware assertions, automatic restarts, temporary unavailability, and one persistent unresponsive condition.

The two additional controlled tests produced the same FreeRTOS assertion followed by automatic firmware restarts.

The assertion-to-reset path is supported by both static analysis and runtime observations.

However, the exact memory-corruption sequence responsible for the assertions and the internal cause of the original persistent failure remain unresolved.

No remote code execution or controlled arbitrary-write primitive was demonstrated.

Shelly reviewed and acknowledged the finding as a security issue under reference **FW-3674** and announced Security Advisory **SHEL-2026-006**.

The findings are disclosed to inform affected users and support defensive risk assessment without providing operational exploitation guidance.

---

**Researcher:** Hans-Peter Klein  
**Disclosure:** Coordinated with Shelly Europe Ltd.  
**Related documents:** [Security Advisory](SECURITY_ADVISORY.md) | [Test Results](TEST_RESULTS.md) | [Mitigations](MITIGATIONS.md)

*This document presents independent firmware security research and is not an official technical analysis issued by Shelly Europe Ltd.*
