# Architecture

One village, one castle, one watcher. Everything the village does ends up in Splunk.

![Architecture diagram](images/01-architecture-diagram.png)

## Components

| Host | OS | Role | Status |
|---|---|---|---|
| splunk-server | Ubuntu 26.04 | Splunk Enterprise | Done |
| ADDC01 | Windows Server 2022 | Domain controller | Done |
| EMP-WS01 | Windows Server 2022 | Domain member | Done |
| kali | Kali Linux | Attack box | Planned |

## Network

| Resource | Value |
|---|---|
| Region | ap-south-1 (Mumbai) |
| VPC | vpc-soc, 10.0.0.0/16 |
| Public subnet | snet-lab, 10.0.0.0/24 |
| Gateway | igw-soc |
| Default route | 0.0.0.0/0 to igw-soc |

## Security groups

| Group | Port | Source | Why |
|---|---|---|---|
| splunk-sg | 22 | My IP | SSH |
| splunk-sg | 8000 | My IP | Splunk web |
| splunk-sg | 9997 | windows-sg | Log forwarding |
| windows-sg | 3389 | My IP | RDP |
| windows-sg | All | windows-sg | Active Directory traffic |

## Data flow

1. Sysmon and Windows record what happens on each server.
2. Splunk Universal Forwarder ships the events to port 9997.
3. Splunk indexes them. The hunt starts there.

## Design decisions

- **Public subnet, locked doors.** No NAT Gateway, so no drain on credits. Only my IP gets in.
- **Splunk stays off the domain.** If the castle falls, the evidence survives.
- **One member, one attacker.** EMP-WS01 takes the hit, Kali throws it.
- **In production** the servers would sit in a private subnet behind a VPN or bastion.
