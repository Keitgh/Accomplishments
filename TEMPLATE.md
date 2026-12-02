# <Challenge name>

| | |
|---|---|
| **Platform** | TryHackMe / CyberDefenders / Blue Team Labs Online / ... |
| **Link** | <url> |
| **Date** | yyyy-mm-dd |
| **Category** | SIEM / Network / Endpoint / Phishing / Malware / DFIR |
| **Difficulty** | Easy / Medium / Hard |
| **Tools** | e.g. Splunk, Wireshark, CyberChef, VirusTotal |
| **Time spent** | e.g. 2h |

## TL;DR

<2–3 sentences, written like an incident summary for a manager.
What happened, how bad, what was affected. e.g. "A user opened a malicious
attachment that ran an encoded PowerShell downloader, which pulled a second
stage from X and created persistence via a scheduled task.">

## Scenario

<Briefly restate the challenge scenario in your own words. Don't paste the whole brief.>

## Investigation

<!-- One subsection per question or step. Show HOW you got there. -->

### 1. <What I was trying to find out>

**Approach:** <What I searched / filtered / opened and why.>

```
<the query, filter, or command you used — e.g. SPL, Wireshark display filter>
```

**Evidence:** <What the result showed. Add a screenshot in ./images/ if it helps.>

![description](images/step1.png)

**Finding:** <What this tells you. Don't paste the flag/answer — describe it,
or redact it like `10.10.x.x` / `evil[.]com`.>

### 2. <Next step>

...

## Timeline

| Time (UTC) | Event |
|------------|-------|
| hh:mm | Initial access: ... |
| hh:mm | Execution: ... |
| hh:mm | Persistence: ... |

## Indicators of Compromise

<!-- Defang anything malicious: hxxp://, evil[.]com, 1.2.3[.]4 -->

| Type | Value | Notes |
|------|-------|-------|
| IP | | |
| Domain | | |
| Hash (SHA256) | | |
| File / Path | | |

## MITRE ATT&CK Mapping

| Tactic | Technique | ID | Evidence |
|--------|-----------|----|----------|
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 | |
| Execution | | | |

## Detection & Response

- **How would I detect this earlier?** <alert idea, SIEM rule logic, Sigma-style description>
- **Containment:** <isolate host, block IOCs, reset creds...>
- **Recommendations:** <patching, user training, hardening...>

## What I learned

- <New tool/technique/query you picked up>
- <Something that tripped you up and how you got past it>
