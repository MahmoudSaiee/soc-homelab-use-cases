[Home](../../README.md) / Project 3

# Network baseline

> **In short:** I compared normal and suspicious traffic, and a second tool corrected my first conclusion.

| | |
|---|---|
| **Date** | December 2026 |
| **Tools** | Wireshark, Zeek |
| **TryHackMe** | Introductory Networking, Networking Concepts |

## What I did

1. Opened a normal and a suspicious recording side by side in Wireshark.
2. Compared the number of connections, the ports and the data direction.
3. Ran Zeek on the suspicious recording to see how each connection ended.
4. Listed the main threats to a small network and scored their risk.

## What I found

| | Normal | Suspicious |
|---|---|---|
| Connections (TCP) | 2 | 124 |
| Address pairs (IPv4) | 3 | 52 |
| Biggest upload | None, only page downloads | 547 KB in one connection |

![Normal recording with 2 connections](images/normal-conversations.png)

*Normal: 2 connections.*

![Suspicious recording with 124 connections](images/suspicious-conversations.png)

*Suspicious: 124 connections. The largest are in the red box.*

**How the connections ended**

![Zeek results](images/connection-states.png)

*Red: 7 connections closed abruptly after receiving about 3.5 MB. Yellow: 4 rejected attempts. Bottom: the 547 KB upload.*

## The mistake I corrected

Wireshark showed 92 connection requests and 94 replies, so I assumed every request had been answered. Zeek showed that four had been rejected. The totals had hidden them.

## What I learned

- "Unusual" only makes sense next to "normal". My normal sample was tiny, so a real SOC needs a baseline from its own network.
- I check important conclusions with a second tool.

[Previous: Malware traffic](../02-malware-traffic/README.md) · [Next: Detection engineering](../04-detection-engineering/README.md)
