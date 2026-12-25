[Home](../../README.md) / Project 4

# Detection engineering

> **In short:** my rule reported success on every run but never raised an alert. I found out why and fixed it.

| | |
|---|---|
| **Date** | December 2026 |
| **Tools** | Security Onion, Kibana, Elastic Agent, Sysmon, Suricata, Zeek, nmap, Metasploit |
| **TryHackMe** | Introduction To Honeypots, Intrusion Detection |

## What I did

1. Installed Security Onion and connected a Windows and a Linux computer to it.
2. Fixed a certificate problem that stopped the Windows logs from arriving.
3. Ran a harmless network scan and two Windows commands that attackers also use.
4. Wrote a rule that joins the two command alerts into one.
5. Tested the rule, found the fault, fixed it and wrote an incident report.

## The attack I imitated

| Step | Command | Why an attacker uses it | ATT&CK |
|---|---|---|---|
| 1 | `whoami /priv` | See what this account is allowed to do | T1033 |
| 2 | `cmdkey /list` | See which logins are saved | T1555.004 |

One of these alone can be normal. Both on one computer within 10 minutes is worth checking.

## The rule

```eql
sequence by event_data.host.name with maxspan=10m
  [any where rule.name == "Security Privileges Enumeration Via Whoami.EXE"]
  [any where rule.name == "Potential Reconnaissance For Cached Credentials Via Cmdkey.EXE"]
```

## Why it did not work at first

| | |
|---|---|
| **Problem** | The rule ran without errors but found nothing |
| **First idea** | It was not looking far enough back in time. Changing that did not help |
| **Real cause** | I used the field `host.name`, but these alerts store the name in `event_data.host.name` |
| **Result** | After the fix, the rule raised 3 high-severity alerts |

![Three combined alerts in Kibana](images/combined-alerts.png)

*The fixed rule working.*

## A second blind spot

My first network scan raised no alert at all. The scan used one network while the sensor was listening to another. On the monitored network, the same type of scan raised 9 alerts.

![Scan alerts and command alerts](images/alerts.png)

*Orange: 9 scan alerts. Red: alerts from the `whoami` command.*

## What I learned

- "Succeeded" means the rule ran. It does not mean the rule works.
- I test every rule with something it should catch.
- No alerts can mean no attack, or no visibility.

[Previous: Network baseline](../03-network-baseline/README.md) · [Home](../../README.md)
