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

## Next

- Key pair and EC2 instances
- Splunk Enterprise
- Active Directory
- Sysmon and Universal Forwarder
