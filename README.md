![Four security use cases from my homelab](images/overview.svg)

# My SOC Homelab

A SOC is the team that watches a company's computers for attacks. I built a small one on my laptop and used it to practise four everyday jobs of a SOC analyst.

## 1. Is this alert real?

**Problem:** security tools raise many alerts, and most are harmless.

**What I did:** I checked four alerts on a Windows computer. For each one I asked which program ran, who started it, and what else happened at that time.

**Result:** two were harmless, one needed watching, and one was escalated because I could not confirm what caused it.

![Wazuh showing the escalated alert](images/1-escalated-alert.png)

*The escalated alert: PowerShell created a script file in a temporary folder.*

**Lesson:** if you are not sure, do not guess. Escalate and say what you do not know.

*Tools: Wazuh, Sysmon, Zeek*

## 2. Is data being stolen?

**Problem:** some malware quietly sends files and passwords to an attacker.

**What I did:** I studied recorded network traffic from two real infections, without opening any malware.

**Result:** one infected computer sent about 547 KB to an unknown server in a single upload. The other downloaded a 35 MB file, then sent data to an address with "credentials" in its name.

![Wireshark showing 13 uploads to one server](images/2-uploads-to-unknown-server.png)

*The first infected computer sent 13 requests to the same unknown server.*

**Lesson:** you can learn a lot from where data goes and how much is sent, even without reading it.

*Tools: Wireshark, MISP, VirusTotal*

## 3. What looks unusual?

**Problem:** you cannot spot strange traffic if you do not know what normal looks like.

**What I did:** I compared a small normal recording with a suspicious one.

**Result:** the normal one had 2 connections and the suspicious one had 124. A second tool also found 4 refused connections that I had missed.

![Zeek output listing connection states](images/3-connection-states.png)

*REJ means refused. The highlighted 547,032 bytes is the large upload from use case 2.*

**Lesson:** check your conclusion with a second tool.

*Tools: Zeek, Wireshark*

## 4. Do two clues belong together?

**Problem:** one small clue means little. Two related clues on the same computer mean more.

**What I did:** I ran two harmless commands that attackers also use: one shows account permissions, the other lists saved logins. Then I wrote a rule that raises one alert when both happen within 10 minutes.

**Result:** at first the rule ran without errors but found nothing, because it was reading the wrong field. After I fixed it, it raised 3 alerts.

![Kibana showing 3 high-severity correlated alerts](images/4-combined-alerts.png)

*The fixed rule raised 3 high-severity alerts.*

**Lesson:** "no errors" does not mean "it works". Always test a rule with something it should catch.

<details>
<summary>See the rule</summary>

```eql
sequence by event_data.host.name with maxspan=10m
  [any where rule.name == "Security Privileges Enumeration Via Whoami.EXE"]
  [any where rule.name == "Potential Reconnaissance For Cached Credentials Via Cmdkey.EXE"]
```

</details>

*Tools: Security Onion, Sigma, Kibana*

---

All tests were harmless and ran on my own machines. The malware recordings are public samples from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/), and no malware is stored here. I ran the lab work myself and used an AI assistant for guidance and writing.

**Mahmoud Mohamed El Said**, junior SOC analyst
