# Campus design and policy

The lab uses five Proxmox guests for EVE-NG, pfSense with Suricata, an Ubuntu application, Wazuh, and a dedicated Windows Library endpoint. A simulated ISP supplies a controlled external destination. This diagram shows logical traffic and telemetry paths. The two distribution switches each connect to both cores.

```mermaid
flowchart LR
    S[Student and Library] --> C[Campus access switch]
    D[Other departments] --> A[Services access switch]
    C --> DA[Distribution A]
    A --> DA
    A --> DB[Distribution B]
    DA --> CA[Core A]
    DA --> CB[Core B]
    DB --> CA
    DB --> CB
    CA <--> CB
    CA --> FW[pfSense and Suricata]
    FW --> ISP[Isolated ISP]
    FW --> U[Ubuntu application]
    FW -. Filter and IDS events .-> W[Wazuh]
    U -. Endpoint events .-> W
    WIN[Windows Library agent] -. Endpoint events .-> W
```

| Source | Service | Intended decision |
| --- | --- | --- |
| Administration and designated monitoring administrators | Management interfaces | Permit designated sources |
| Student | Application health | Permit |
| Student | Server SSH | Deny and log |
| Designated Student test client | Marker service | Permit until a matching temporary response |
| Library | Application health | Permit |
| Guest | Private campus services | Deny and log |
| Approved Admin, Student and Guest sources | Simulated ISP application | Permit and translate |
| Library | Simulated ISP application | Deny |
| Assigned endpoints | Agent enrollment and event transport | Permit |
| Other routed initiations | Unapproved services | Default deny |

VLAN access ports assign each department to a broadcast domain. The trunks carry the six campus VLANs to the routed policy boundary. The saved switch output records Rapid PVST+ on all six switches. The failover capture shows Distribution A selecting the alternate core path and the Student health request succeeding. Its immediate post-restore sample still shows the primary link protocol down. A successful application request on the alternate path alone cannot establish primary reconvergence.

The Student sensor observes a harmless marker on an allowed application flow. The inline WAN sensor can drop a distinct marker on the isolated ISP path. Wazuh receives both sensors' events, selected firewall decisions, and endpoint records. A specific Student marker can trigger temporary blocking of the test client's marker service while an independent health service remains reachable. The external firewall trunk and the Campus access switch uplink remain single points of failure.
