# Kerberoasting (T1558.003)

This time the moves came from a script. [Atomic Red Team](https://github.com/redcanaryco/invoke-atomicredteam) replays real attacker techniques on demand, so I let it swing first and watched the logs.

## What ran

Kerberoasting tests on ADDC01. PowerShell pulled WinPwn and Rubeus straight from GitHub and ran them to request crackable service tickets.

## First trace: PowerShell script logs

    index=endpoint host="ADDC01" Kerberoasting

Script block logging (4104) kept the code that ran, Rubeus commands included. Useful, but searching for the word "Kerberoasting" is weak. Rename the function and it slips past.

## Better trace: the download cradle

    index=endpoint host="ADDC01" sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" downloadstring iex

Two Sysmon process creation events. PowerShell with `IEX` and `DownloadString` in the command line: fetch from the internet, run in memory. My Sysmon config tagged both as T1059.001.

![Sysmon download cradle events](images/03-kerberoasting-detection.png)

## What tripped me

`CommandLine="*downloadstring*"` returned nothing. The Sysmon events arrive as raw XML and the fields aren't extracted here, so I searched plain keywords.

## Not proven yet

I haven't confirmed a ticket was issued (Event 4769 with RC4, 0x17). This detects the delivery, not the ticket theft.

## Note to self

Tools change names. Pulling code from the web into memory stays loud.
