# Level 0 (Huevo)

The egg. Small lab, first infection, first hunt.

Sister lab of my [Azure SOC Lab](https://github.com/Net-Xpl0it/Microsoft-Security-Projects/tree/main/Azure-SOC-Lab) (Sentinel + KQL).

## Goals

- Build a small Active Directory lab on AWS.
- Ship Windows and Sysmon events to Splunk.
- Attack it, then hunt the traces with SPL.
- Redo my KQL detections in SPL.

## Status

| Step | Status |
|---|---|
| VPC, subnet, gateway, route | Done |
| Security groups | Done |
| EC2 instances | Planned |
| Splunk Enterprise | Planned |
| Active Directory | Planned |
| Sysmon and Universal Forwarder | Planned |
| Attacks | Planned |
| Detections | Planned |

## Contents

- [Architecture](architecture/)
- [Setup](setup/)
- [Events](events/)
- [SPL](spl/)
- [Detections](detections/)
- [Troubleshooting](troubleshooting.md)

## Note

This lab started on Azure and moved to AWS when the free credit ran out. New map, same parasite.
