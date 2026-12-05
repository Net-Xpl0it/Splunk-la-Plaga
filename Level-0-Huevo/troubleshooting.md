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
