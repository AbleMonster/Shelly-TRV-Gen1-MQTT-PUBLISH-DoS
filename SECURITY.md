# Security Policy

## Scope

This repository publishes independent security research concerning a confirmed MQTT PUBLISH denial-of-service vulnerability in the Shelly TRV Gen1.

It is a documentation repository, not a maintained firmware distribution or a security patch project.

## Reporting security vulnerabilities

If you identify a new or previously undisclosed vulnerability affecting a Shelly product, please report it confidentially through the manufacturer's official security reporting process:

https://security.shelly.com/

Do not publish undisclosed vulnerabilities, functional exploits, triggering payloads, or confidential technical details in this repository's public issues, discussions, or pull requests.

For concerns involving the repository itself, use GitHub's private vulnerability reporting feature if available.

## Supported versions

No firmware versions are maintained or supported by this repository.

The research confirmed the vulnerability in official Shelly TRV Gen1 firmware 2.2.4, build `20240619-130912/v2.2.4@ee290818`.

## Firmware fixes

Shelly has confirmed that no official corrective firmware update is planned for this discontinued product.

This repository does not distribute patched firmware or claim to provide an officially supported security solution.

See [MITIGATIONS.md](MITIGATIONS.md) for defensive guidance.

## Responsible disclosure

The documented finding was reported to Shelly under case FW-3674 and coordinated with Security Advisory SHEL-2026-006.

The publication intentionally excludes operational exploitation details.
