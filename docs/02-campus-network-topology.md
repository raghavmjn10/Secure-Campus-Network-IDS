# Stage 02 — Campus network architecture

**Document status:** Proposed logical design, based on the approved project proposal.  
**Implementation status:** Exact deployed topology, port mappings and addressing will be reconciled against the exported lab configuration in later implementation commits.

## Design overview

The campus is divided into logical security zones with different trust and access requirements. The initial design uses an OSPF backbone with two distribution blocks. Inter-zone policy must be enforced through the firewall; routing must not provide an alternate path that bypasses firewall policy.

```mermaid
flowchart TB
    WAN["Simulated ISP / WAN"] --> FW["pfSense<br/>Zone policy enforcement"]
    FW --> CORE["Core routing<br/>OSPF area 0 (planned)"]
    CORE --> D1["Distribution block 1<br/>Area 1 (planned)"]
    CORE --> D2["Distribution block 2<br/>Area 2 (planned)"]
    D1 --> STU["Student zone"]
    D1 --> STAFF["Staff zone"]
    D1 --> GUEST["Guest zone"]
    D2 --> SERV["Servers / DMZ"]
    D2 --> MGMT["Management zone"]
    FW -. monitored traffic .-> IDS["Suricata IDS"]
    IDS -. security events .-> SIEM["Wazuh SIEM"]
    SERV -. endpoint events .-> SIEM
    FW -. firewall logs .-> SIEM
    SIEM -. validated response, planned .-> FW
```

The diagram is a conceptual representation, not a physical cabling diagram or a claim that OSPF, redundancy, SPAN or automated enforcement have already been verified.

## Security zones

| Logical zone | Intended access policy |
| --- | --- |
| Students | Approved web and internet services; no unauthorised access to staff or management |
| Staff | Authorised server applications and internet services; privileged access only where approved |
| Servers / DMZ | Required application ports only; restrict unsolicited access |
| Management | Restricted administration and security monitoring |
| Guest | Internet-only access; isolate from internal resources |

The proposal provisionally assigns these zones VLAN identifiers and a private addressing plan. Actual VLAN IDs and subnets will be confirmed against the running lab before publishing the Stage 03 implementation record.

## Design decisions

- **Segmentation:** Separate security zones reduce unnecessary reachability.
- **Policy enforcement:** pfSense is the intended inter-zone security boundary; verify permitted and denied communication.
- **Detection:** Suricata inspects selected network traffic and generates signature-based alerts. Sensor placement and visibility remain subject to verification.
- **Centralised monitoring:** Wazuh collects relevant network, firewall and endpoint events for investigation.
- **Resilience:** A multi-area OSPF topology and limited redundancy are planned, subject to emulator and image support.
- **Response:** Any future alert-triggered block must be validated, auditable, time-limited and reversible.

## Detection-to-response concept

```mermaid
flowchart LR
    A["Lab test event"] --> B["Suricata detection"]
    B --> C["Wazuh event analysis"]
    C --> D{"Response criteria met?"}
    D -->|No| E["Log / investigate"]
    D -->|Yes| F["Validate address<br/>Check protected hosts"]
    F --> G["Temporary pfSense block"]
    G --> H["Audit and expiry"]
```

This workflow is an architectural objective. Automated response effectiveness is not established by this design document.

## Verification before implementation publication

- [ ] Export and inspect the actual EVE-NG topology and virtual links.
- [ ] Reconcile the provisional zones against live VLAN and subnet assignments.
- [ ] Verify that inter-zone traffic cannot bypass pfSense.
- [ ] Confirm actual Suricata sensor placement and traffic visibility.
- [ ] Capture genuine evidence of allowed and denied flows.
- [ ] Record deviations from the original proposed architecture.

## Next milestone

Stage 03 will record the implemented segmentation and addressing using a reviewed, sanitised configuration export and genuine validation evidence. This design excludes live management addresses, account details and credentials.
