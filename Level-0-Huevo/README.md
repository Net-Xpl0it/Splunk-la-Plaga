# Level 0 (Huevo)

A small SIEM lab in Azure.
Windows hosts send their logs to Splunk. I attack them. I hunt the traces with SPL.

By Jayasurya D K.
Sister lab of my [Azure SOC Lab](https://github.com/Net-Xpl0it/Microsoft-Security-Projects/tree/main/Azure-SOC-Lab) (Sentinel + KQL).
Same attacks, two SIEMs, side by side.

Las Plagas live inside the host and answer to one master.
Here the forwarders are the parasites. Splunk is the master.

## Goals
- Ingest Windows Security and Sysmon logs into Splunk
- Build an Active Directory domain and attack it
- Write SPL searches, alerts and dashboards
- Redo the Azure SOC Lab detections in SPL
- Log every problem and fix, so anyone can rebuild this

## Status
| Step | State |
|------|-------|
| Azure network, VMs, NSG | Done |
| Splunk Enterprise installed, UI reachable | Done |
| `endpoint` index, receiving port 9997 | In progress |
| Sysmon + Universal Forwarder on Windows VMs | Planned |
| Active Directory (domain controller) | Planned |
| Attacks and SPL detections | Planned |

## Components
| Component | Role |
|-----------|------|
| `linux-machine` (Ubuntu 24.04, B2als_v2) | Splunk Enterprise server. The master. |
| `Win-1` (Windows Server, B2ls_v2) | Planned domain controller. No public IP. Locked away. |
| `Win-2` (Windows Server, B2als_v2) | Planned domain member. Attack target. The bait. |
| `VNet-SOC` / `snet-lab` (10.0.0.0/24) | Lab network, Korea Central |
| `nsg-soc` | Only my own IP gets in from the internet |
| Sysmon | Endpoint events: processes, network connections |
| Universal Forwarder | Small agent. Ships logs to Splunk on TCP 9997 |
| Atomic Red Team, Hydra | Attack simulation |

## Where to look
- [Architecture](architecture/README.md)
- [Setup](setup/README.md)
- [Events](events/)
- [SPL searches](spl/)
- [Detections](detections/)
- [Troubleshooting](troubleshooting.md)
