[Home](../../README.md) / Project 1

# Alert triage

> **In short:** I built a SIEM, investigated four Windows alerts, and escalated the one I could not explain.

| | |
|---|---|
| **Date** | December 2026 |
| **Tools** | Wazuh, Sysmon, Zeek |
| **TryHackMe** | SOC Fundamentals, Security Analyst Intro, Introduction to SIEM, Exploring Wazuh |

## What I did

1. Installed Wazuh and connected a Windows 11 and an Ubuntu computer to it.
2. Added Sysmon on Windows for detailed logs, and Zeek on Ubuntu to record network connections.
3. Created normal activity, such as browsing and built-in Windows commands.
4. Investigated four alerts: which program ran, who started it, and what else happened at that time.
5. Wrote an escalation report for the alert I could not close.

![Wazuh showing both computers as active](images/agents-active.png)

*Both computers connected and sending logs.*

## What I found

| Alert | Level | What I saw | Decision |
|---|---|---|---|
| `net.exe user` run from PowerShell | 3 | Matches commands I ran myself | Closed |
| Failed login | 5 | One local failure, cause not certain | Monitored |
| `sdbinst.exe` run by the system | 12 | A normal Windows process with nothing suspicious around it | Closed |
| PowerShell created a script in a temporary folder | 15 | Looks like PowerShell's own test file, but I could not confirm what started it | **Escalated** |

![The level 15 alert in Wazuh](images/escalated-alert.png)

*The escalated alert.*

![21 similar files in 24 hours](images/repeated-file.png)

*A similar file appeared 21 times in 24 hours, which suggests normal behaviour.*

## What I learned

- A high level does not always mean an attack. The level 12 alert was normal Windows activity.
- If I cannot confirm something, I escalate it and say exactly what is missing.

[Next: Malware traffic](../02-malware-traffic/README.md)
