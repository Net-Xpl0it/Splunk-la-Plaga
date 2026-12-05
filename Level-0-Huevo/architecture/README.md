# Architecture

## Diagram
![Architecture diagram](images/01-architecture-diagram.png)

IPs and ports live in the text below. Not in the picture.

## How data flows
1. Win-1 and Win-2 write Security and Sysmon events to their event logs.
2. The Universal Forwarder on each host reads them (set in `inputs.conf`).
3. It sends them over TCP 9997, inside the VNet, to `linux-machine`.
4. Splunk stores them in the `endpoint` index.
5. I search them in the web UI on port 8000.

Splunk has no connector to click.
Forwarder + `inputs.conf` does what the Azure Monitor Agent + a Data Collection Rule does in the Azure SOC Lab.

## Design decisions
- **Splunk on Linux.** Lighter. The Windows hosts only run the small forwarder.
- **Security + Sysmon.** Security logs show the land: logons, accounts, groups, Kerberos. Sysmon shows where the enemies stand: what ran, who it called.
- **No NAT Gateway.** It was half my bill, and it kept charging while the VMs slept. Deleted. See troubleshooting.
- **Win-1 has no public IP.** The domain controller never faces the internet. I reach it through Bastion (Developer SKU, free).
- **Attack only my own hosts.** Every test hits a VM I built for this.

## Network and exposure
`nsg-soc` sits on `snet-lab`. Inbound, from my own public IP only:

| Priority | Port | To | Why |
|----------|------|----|-----|
| 100 | 3389 | Win-2 | RDP, also the brute-force target |
| 110 | 22 | linux-machine | SSH admin |
| 120 | 8000 | linux-machine | Splunk web UI |

Inside the VNet, the default `AllowVnetInBound` rule carries log forwarding (9997) and AD traffic.
`DenyAllInBound` drops the rest.
My home IP changes. When it does, update the three rules.

## Cost control
- Deallocate VMs when idle. A stopped VM that is still allocated still bills.
- Disks and public IPs bill even when VMs are deallocated. Delete what you don't use.
- Subscription cap is 6 regional vCPUs. So: three 2-vCPU VMs. No fourth.
