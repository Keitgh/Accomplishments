# Accomplishments: Cybersecurity Portfolio

Hands-on SOC / blue-team investigations, written up the way I'd hand them to a team lead:
what happened, how I found it, the evidence, and what I'd do about it.

**About me:** Student working toward a SOC analyst role. CTF player with [NxT_CTFs](https://happycppd.github.io/NxTWebsite/members/nxd.html) (as NxD).
[TryHackMe](https://tryhackme.com/p/dvfroggogoat2408) · [LinkedIn](https://www.linkedin.com/in/keith-lim-guang-rong-27b140358/)

Currently working through: TryHackMe **SOC Level 1** path.

---

## Progress so far

### CTF competitions (2026)

| Event | Date | Team | Result | Certificate | Writeups |
|-------|------|------|--------|-------------|----------|
| L3m0n CTF 2026 Qualifiers | 28 Nov 2026 | NxT_CTFs | 50th / 544 | [Certificate](certificates/l3m0n-ctf-2026.webp) | [Writeups](https://happycppd.github.io/NxTWebsite/events/l3m0n-ctf-2026.html) |
| RedReaper Qualification 2026 | 27 Nov 2026 | NxT_CTFs | 21st / 369 · 4,210 pts · 43 flags | [Certificate](certificates/redreaper-qualification-2026.webp) | [Writeups](https://happycppd.github.io/NxTWebsite/events/redreaper-qualification-2026.html) |
| Crate-CTF 2026 (FOI, Swedish Defence Research Agency) | 21 Nov 2026 | NxT_junior (solo) | 197th · 900 pts · 9 solves, all scored by me | [Diploma](certificates/crate-ctf-2026-diploma.png) | n/a |
| SkillBit Flash CTF (November) | 19 Nov 2026 | n/a | Competed (2-hour CTF) | [Certificate](certificates/skillbit-flash-ctf-nov-2026.webp) | n/a |
| HICyberCon CTF 2026 | 30 Oct – 1 Nov 2026 | NxT_CTFs | 57th / 1,119 globally · 51st / 396 in Agentic AI division · 62 / 69 solved · 3,780 pts | [Certificate](certificates/hicybercon-ctf-2026.webp) | [Writeups](https://happycppd.github.io/NxTWebsite/events/hicybercon-ctf-2026.html) |
| SkillBit Flash CTF (October) | 29 Oct 2026 | NxT_CTFs | Competed (2-hour CTF) | [Certificate](certificates/skillbit-flash-ctf-oct-2026.webp) | [Writeups](https://happycppd.github.io/NxTWebsite/events/skillbit-flash-ctf-2026-10.html) |
| HITCON CTF 2026 | 23 Oct 2026 | NxT_CTFs | 158th / 754 | n/a | [Writeups](https://happycppd.github.io/NxTWebsite/events/hitcon-ctf-2026.html) |

7 competitions in about 6 weeks, across web, crypto, forensics, OSINT, reversing, pwn and AI categories.
My team profile: [NxD on NxT_CTFs](https://happycppd.github.io/NxTWebsite/members/nxd.html) · All team writeups: [NxT_CTFs writeups](https://happycppd.github.io/NxTWebsite/writeups.html)

### Training

| Program | Date | Details | Certificate |
|---------|------|---------|-------------|
| ITE Intro to Capture the Flag Bootcamp 2026 (Hexcore Labs × ITE College East) | 30 Oct & 6 Nov 2026 | 8-hour hands-on intro to cybersecurity on the Hexcore Arena platform: live cyber range, ending with a mini CTF competition | [Certificate](certificates/ite-intro-to-ctf-bootcamp-2026.png) |

### Projects

#### [HawkerFit](https://github.com/Keitgh/hawkerfit): AI hawker food & nutrition guide for Singapore *(work in progress)*

**🔗 Live: [hawkerfit.onrender.com](https://hawkerfit.onrender.com)** · [Source code](https://github.com/Keitgh/hawkerfit)
*(Free hosting: the first visit after a quiet spell can take about a minute to wake up.)*

A web app that helps people in Singapore decide where and what to eat at hawker centres, and see roughly how healthy it is.

- **Find food:** location-first home page, "spin" for a random hawker centre, meal suggestions by time of day, live weather and cleaning-closure info
- **AI nutrition scan:** snap a photo of food or a menu to get estimated calories and macros (Claude API)
- **Community:** stall directory with menus and prices, community ratings with anti-cheat checks, filters, and an admin page
- **Abuse protection:** per-visitor and site-wide daily limits on AI calls, so the API can't be spammed or run up a bill
- **Built with:** Python, FastAPI, Uvicorn, Claude API (Anthropic), NEA open data via data.gov.sg; deployable on Render

**Next up:** still in active development.

### TryHackMe: SOC Level 1 path (started Dec 2026)

- [ ] Junior Security Analyst Intro
- [ ] SOC Role in Blue Team: SOC tiers (L1/L2), CERT, threat research, GRC, pentesting, SOC engineering
- [ ] Humans as Attack Vectors
- [ ] _...rest of the path_

### Blue-team portfolio

- Set up this repo with an incident-report-style writeup template (TL;DR, investigation steps, IOCs, MITRE ATT&CK mapping, detection ideas).

---

## Writeups

| Date | Challenge | Platform | Focus | Skills / Tools |
|------|-----------|----------|-------|----------------|
| _yyyy-mm-dd_ | _Example challenge (replace me)_ | _TryHackMe_ | _Log analysis_ | _Splunk, Sysmon, MITRE ATT&CK_ |

<!-- Add one row per writeup, newest at the top. -->

## Skills covered so far

- [ ] SIEM searching (Splunk / Elastic)
- [ ] Windows event logs & Sysmon
- [ ] Network traffic analysis (Wireshark / Zeek)
- [ ] Phishing / email analysis
- [ ] Malware triage (static, sandbox)
- [ ] Threat intel & IOC enrichment
- [ ] MITRE ATT&CK mapping
- [ ] Incident reporting

---

## Rules I follow

- **No flags or direct answers** are published. Writeups show the method and evidence, not copy-paste answers.
- I only publish writeups where the platform allows it (some challenges are writeup-restricted while active).
- Everything here was done in lab environments.
