# Setup

Rebuild steps. One screenshot per step. Blur public IPs.

## 1. Azure network
1. Resource group `rg-soc`. VNet `VNet-SOC`. Subnet `snet-lab` (10.0.0.0/24). Region Korea Central.
2. NSG `nsg-soc` on the subnet.
3. Azure Bastion, Developer SKU. Check it:
```
az network bastion show -g rg-soc -n BASTION_NAME --query sku.name -o tsv
```

## 2. Virtual machines
4. `linux-machine`: Ubuntu 24.04, Standard_B2als_v2 (2 vCPU, about 4 GB), public IP.
5. `Win-1`: Windows Server, Standard_B2ls_v2, no public IP.
6. `Win-2`: Windows Server, Standard_B2als_v2, public IP.

## 3. NSG rules
7. Allow TCP 3389 (to Win-2), 22 and 8000 (to linux-machine). Source: my own public IP only.

## 4. Install Splunk on `linux-machine`
8. Download the `.deb` from splunk.com with the page's `wget` command (10.6.2.5).
9. Check the hash against the one on the download page:
```
sha512sum splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb
```
10. Install:
```
sudo dpkg -i splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb
```
11. Fix ownership, start as the `splunk` user. Splunk 10 won't run as root.
```
sudo chown -R splunk:splunk /opt/splunk
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```
12. Create the admin account. Open `http://PUBLIC_IP:8000`. Log in.

## 5. Next
- Create the `endpoint` index. Enable receiving on 9997.
- Sysmon + Universal Forwarder on Win-1 and Win-2.
- Check data: `index=endpoint | stats count by host, source`
- Enable boot-start, so Splunk survives a reboot.

## Notes
- Done for the day? Deallocate all VMs. Compute stops billing. Disks and public IPs don't.
