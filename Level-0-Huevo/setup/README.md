# Setup

Build the walls before the villagers move in. Region: ap-south-1 (Mumbai).

## 1. Account safety

- MFA on the root user.
- Budget alert, with credits excluded so real spend shows.

## 2. Network

1. VPC `vpc-soc`, `10.0.0.0/16`.
2. Subnet `snet-lab`, `10.0.0.0/24`, `ap-south-1a`.
3. Internet Gateway `igw-soc`, attached to the VPC.
4. Route table: add `0.0.0.0/0` to `igw-soc`.
5. Subnet settings: auto-assign public IPv4.

## 3. Security groups

Names cannot start with `sg-`. AWS keeps that for IDs.

**windows-sg**

- RDP 3389 from my IP.
- All traffic from `windows-sg` itself.

**splunk-sg**

- SSH 22 from my IP.
- TCP 8000 from my IP.
- TCP 9997 from `windows-sg`.

## 4. Instances

| Name | OS | Type | Private IP |
|---|---|---|---|
| splunk-server | Ubuntu 26.04 | m7i-flex.large | 10.0.0.6 |
| ADDC01 | Windows Server 2022 | c7i-flex.large | 10.0.0.4 |
| EMP-WS01 | Windows Server 2022 | t3.small | 10.0.0.5 |

![EC2 instances](images/01-ec2-instances.png)

## 5. Splunk

- Splunk Enterprise 10.6.2.5, running as the `splunk` user, never root.
- Receiving on port 9997.
- Index `endpoint`. Everything lands here.

## 6. Active Directory

- ADDC01 promoted to domain controller, new forest `nemesis.local`.
- OUs `IT` and `SecOps`, with test users.

![OUs and users](images/02-ad-ous-users.png)

- EMP-WS01: DNS pointed at ADDC01, then joined the domain.

![Domain join](images/03-domain-join.png)

## 7. Sensors

Both Windows machines:

- Sysmon with the sysmon-modular config. The eyes in the dark.
- Universal Forwarder 10.6.2.5, same version as the server.
- `inputs.conf` in `etc\system\local`: Application, Security, System, Sysmon, PowerShell.
- Forwarder service set to LocalSystem so it can read Sysmon. Fine for a lab, too generous for production.

![Services running](images/04-services.png)

## 8. Proof of life

Both hosts reporting.

![Logs by host](images/05-logs-by-host.png)

## Next

- Attacks from my own machine
- Attack simulations
- SPL detections and alerts
