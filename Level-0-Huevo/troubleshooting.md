# Troubleshooting

Every problem. Every fix. In order.

## NAT Gateway ate my credits
- **Symptom:** Cost analysis. NAT Gateway was about half the spend, even with VMs off.
- **Fix:** detach from the subnet, then delete.
```
az network vnet subnet update -g rg-soc --vnet-name VNet-SOC -n snet-lab --remove natGateway
az network nat gateway delete -g rg-soc -n NAT_NAME
```
- Deleting first fails: "disassociate from all subnets".
- **Lesson:** Bastion does not need NAT. NAT only gives outbound internet to VMs without a public IP.

## Windows VMs would not start
- **Check:** `az vm start` for the VM, and `az vm list-usage -l koreacentral -o table`.
- **Finding:** the subscription allows 6 regional vCPUs. Three 2-vCPU VMs use all of it. No room for a fourth or a bigger size.

## Portal VM list shows an error banner
- **Symptom:** "An error occurred when trying to fetch resources". VMs were fine.
- **Fix:** display glitch. Refresh, or list with the CLI.

## Splunk refuses to run as root
- **Symptom:** "Running Splunk Enterprise as root is deprecated... use --run-as-root".
- **Fix:** run as the `splunk` user.
```
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```

## Splunk can't write its logs
- **Symptom:** `cannot create "/opt/splunk/var/log/splunk"`, "Could not open log file (13)".
- **Cause:** folders inside `/opt/splunk` were owned by root. Wrong key, chest stays shut.
- **Fix:**
```
sudo chown -R splunk:splunk /opt/splunk
```

## Splunk page won't load by hostname
- **Symptom:** "Server Not Found" on `http://linux-machine:8000`.
- **Cause:** private hostname. My laptop can't resolve it.
- **Fix:** use the public IP.

## Orphan public IP
- **Symptom:** `Win-1-ip` in the resource group, attached to nothing. Still billing.
- **Fix:** delete unattached public IPs.

---

# AWS

New map, new traps.

## Nothing shows in the console
- **Symptom:** resources missing or wrong lists.
- **Cause:** wrong region selected.
- **Fix:** check the top right. This lab lives in ap-south-1.

## Security group name rejected
- **Cause:** names cannot start with `sg-`.
- **Fix:** `windows-sg`, `splunk-sg`.

## SSH refused the login
- **Cause:** wrong user, and the key file was readable by others.
- **Fix:** log in as `ubuntu`, and `chmod 400` the key.

## Locked out after a break
- **Symptom:** SSH, RDP or port 8000 times out.
- **Cause:** my ISP changed my public IP.
- **Fix:** update the My IP rules.

## Launch wizard opened RDP to the world
- **Symptom:** new group `launch-wizard-1` with 3389 from `0.0.0.0/0`.
- **Fix:** select the existing security group before launching.

## Forwarder newer than the server
- **Symptom:** downloaded forwarder 10.9, server runs 10.6.
- **Fix:** install the matching 10.6.2.5.

## Forwarder connected, no logs
- **Symptom:** `index=_internal` had events, `index=endpoint` had none.
- **Cause:** file saved as `inputs.config`.
- **Fix:** rename to `inputs.conf`, restart the forwarder.

## Ping to Splunk fails
- **Cause:** `splunk-sg` has no ICMP rule. The Windows firewall was never the problem.
- **Fix:** add ICMP echo from `windows-sg` if ping is needed.

## Domain join: wrong password
- **Fix:** reset on the DC with `net user Administrator *`, then join as `NEMESIS\Administrator`.

## RDP to the DC fails
- **Cause:** IP address typed in the Domain box.
- **Fix:** IP goes in Server. Domain is `NEMESIS`.
