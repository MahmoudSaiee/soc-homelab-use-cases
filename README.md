![SOC Homelab: 4 projects, 10 TryHackMe rooms, 13 tools](assets/banner.svg)

I built a small security operations center (SOC) on my laptop to practise the daily work of a SOC analyst: checking alerts, following suspicious traffic and writing detection rules.

**Go to:** [Projects](#projects) · [TryHackMe](#tryhackme) · [The lab](#the-lab) · [Skills and tools](#skills-and-tools)

## Projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="projects/01-alert-triage">1. Alert triage</a></h3>
<b>Question:</b> which alerts are real?<br><br>
<b>Did:</b> built a Wazuh SIEM and investigated 4 Windows alerts.<br><br>
<b>Result:</b> 2 closed, 1 monitored, 1 escalated.
</td>
<td width="50%" valign="top">
<h3><a href="projects/02-malware-traffic">2. Malware traffic</a></h3>
<b>Question:</b> is data being stolen?<br><br>
<b>Did:</b> analysed the network traffic of 2 real infections.<br><br>
<b>Result:</b> found a 547 KB upload and a live control channel.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="projects/03-network-baseline">3. Network baseline</a></h3>
<b>Question:</b> what looks unusual?<br><br>
<b>Did:</b> compared normal and suspicious traffic with two tools.<br><br>
<b>Result:</b> 2 connections against 124, and 4 rejected attempts I had missed.
</td>
<td width="50%" valign="top">
<h3><a href="projects/04-detection-engineering">4. Detection engineering</a></h3>
<b>Question:</b> can two clues become one alert?<br><br>
<b>Did:</b> deployed Security Onion and wrote a correlation rule.<br><br>
<b>Result:</b> fixed a rule that ran but never fired. It then raised 3 alerts.
</td>
</tr>
</table>

New here? Start with [project 4](projects/04-detection-engineering).

## TryHackMe

All 10 rooms are complete. [See the proof and what I took from each one](tryhackme).

| Topic | Rooms | Used in |
|---|---|---|
| SOC basics | SOC Fundamentals, Security Analyst Intro, Introduction to SIEM, Exploring Wazuh | [Project 1](projects/01-alert-triage) |
| Threats | Cyber Kill Chain, Understanding Vulnerability Databases | [Project 2](projects/02-malware-traffic) |
| Networking | Introductory Networking, Networking Concepts | [Project 3](projects/03-network-baseline) |
| Detection | Introduction To Honeypots, Intrusion Detection | [Project 4](projects/04-detection-engineering) |

## The lab

![Lab diagram: two endpoints send logs to Security Onion, and an analyst reviews them in Kibana](assets/lab.png)

Everything runs in VMware on one laptop with 16 GB of RAM. This is the setup for project 4. Project 1 used Wazuh as the SIEM.

## Skills and tools

| Skill | Tools |
|---|---|
| SIEM and alert triage | Wazuh, Security Onion, Kibana |
| Endpoint monitoring | Sysmon, Elastic Agent |
| Network analysis | Wireshark, Zeek, Suricata |
| Threat intelligence | MISP, VirusTotal, MITRE ATT&CK Navigator |
| Safe attack simulation | nmap, Metasploit (one version scan, no exploits) |

## Good to know

- Every test ran on my own machines and was harmless.
- The malware recordings are public samples from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/). No malware or recordings are stored here.
- Do not visit the suspicious addresses shown in this repository.
- I did the lab work myself, with an AI assistant for guidance, query suggestions and writing.
