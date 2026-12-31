# RDP Brute Force

Pointed my own Debian box at EMP-WS01's RDP, no Kali needed. Same thing a real attacker does with one leaked username: throw passwords at the door until one sticks, or you give up.

## Setup

- Target: `lkennedy` on EMP-WS01, port 3389.
- First tool: **Crowbar**. Ran clean, finished in under a second, said "no results." Turned out it was lying. FreeRDP v3's auth-only mode always exits with status 1, success or fail, and Crowbar reads that exit code to decide. On Debian 13 (which only ships FreeRDP 3), that check is broken. A correct password looked identical to a wrong one.
- Second tool: **Hydra**. Its RDP module is marked experimental for a reason. Never got past "connection failed to establish," even with FreeRDP working fine everywhere else.
- Fell back to `xfreerdp3` directly, one password at a time, in auth-only mode. Not automated, but it tells the truth: a correct password gets deep into the connection (NLA completes, SEC_E_OK), a wrong one dies early.

![xfreerdp auth success](images/01-xfreerdp-auth-success.png)

## What landed in Splunk

    index=endpoint host="EMP-WS01" (EventCode=4625 OR EventCode=4624)
    | table _time, EventCode, Logon_Type, Source_Network_Address, Account_Name

![Splunk logon events](images/02-splunk-logon-events.png)

The real test ran at 14:10:48 local time. Splunk shows a 4624 for lkennedy at 08:40:48 UTC, same five and a half hour offset as the rest of the lab, Logon_Type=3 (network, no desktop opened). Timestamps line up to the second. That's the tell that ties the terminal output to the log.

## Note to self

A SIEM doesn't care which tool sent the traffic, Crowbar, Hydra, a bare xfreerdp call, a real attacker. It's all 4625s and 4624s on the wire. If your detection only looks for a known tool's fingerprint, you'll miss the attacker who just does it by hand.
