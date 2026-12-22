# Secure Campus Network with Real-Time IDS

![Status](https://img.shields.io/badge/Status-Development%20in%20progress-0e7490?style=flat-square) ![Project](https://img.shields.io/badge/Project-Cybersecurity-312e81?style=flat-square)

**Author:** Raghav Maharjan  
**Programme:** BSc (Hons) Cybersecurity  
**Module:** 6CS007 – Project and Professionalism

## Stage 01: Project overview and objectives

### Approved project title

Design and Implementation of a Secure Segmented Campus Network with Firewall Enforcement and Automated Intrusion Detection and Response.

### Problem statement

A campus network connects students, staff, guests, shared servers and administrators. These groups have different access requirements and trust levels. Without appropriate segmentation and access controls, a compromised endpoint may reach resources outside its intended zone. Firewalls alone also cannot identify every suspicious activity within permitted traffic.

This project investigates how segmentation, firewall enforcement, intrusion detection and centralised monitoring can work together in an isolated virtual campus network.

### Research question

How effective are zone-based firewall policies, real-time intrusion detection and prevention, and automated response in detecting and preventing common network attacks in a segmented campus network?

### Aim

Design, implement and evaluate a virtual campus network with least-privilege access policies, observable security events and a controlled response mechanism. Compare the value of detection-only monitoring with validated, auditable enforcement.

### Objectives

1. Research campus security, segmentation, firewall policy, intrusion detection and security automation.
2. Design separate security zones, routing and addressing.
3. Build a repeatable virtual lab using Proxmox VE and EVE-NG.
4. Configure and verify pfSense firewall policy between campus zones.
5. Investigate supported Layer 2 protection mechanisms.
6. Integrate Suricata detection events and endpoint telemetry with Wazuh.
7. Develop and evaluate a safeguarded, time-limited response mechanism.
8. Compare baseline, detection-only and full-enforcement scenarios through authorised lab tests.
9. Document configurations, evidence, limitations and measurable results.

## Technology stack

| Component | Purpose |
| --- | --- |
| Proxmox VE | Virtual infrastructure |
| EVE-NG | Network emulation |
| pfSense | Firewall and policy enforcement |
| Suricata | Network intrusion detection |
| Wazuh | Centralised event monitoring and analysis |
| Ubuntu and Windows | Representative protected endpoints |
| Kali Linux | Authorised, isolated security testing |

## Publication roadmap

| Stage | Repository milestone |
| --- | --- |
| 01 | Project overview and objectives |
| 02 | Network architecture and topology design |
| 03 | Segmentation and addressing implementation |
| 04 | Firewall policies and verification |
| 05 | Intrusion detection configuration |
| 06 | SIEM setup and event integration |
| 07 | Endpoint monitoring |
| 08 | Controlled security test procedures |
| 09 | Detection and testing evidence |
| 10 | Response evaluation and final findings |

## Scope and publication policy

- All testing is restricted to the authorised virtual laboratory.
- The repository documents the project incrementally; this first commit records the approved scope, not completion of every objective.
- Live host details, credentials, raw secrets and sensitive configuration exports are excluded from public documentation.
- Implementation results will be added after reviewing the actual artefacts and test evidence.


## Implemented design and evidence review

The [campus design](docs/campus-design-summary.md) traces the Student path and lists the intended department policies. The [scenario evaluation](tests/scenario-evaluation.md) reports dated observations, the limits of the comparison, and outstanding live checks.
