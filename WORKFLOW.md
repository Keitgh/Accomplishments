# Weekly workflow (~2–4 hours)

1. **Pick** one blue-team challenge (see list below). Check the platform allows public writeups.
2. **Solve it with notes open.** Keep a scratch file as you go: every query you ran, what you saw,
   dead ends included. Take screenshots of key evidence as you go, it's painful to redo later.
3. **Write it up** within a day or two while it's fresh:
   - `mkdir writeups/yyyy-mm-dd-challenge-name/images`
   - copy `TEMPLATE.md` to `writeups/yyyy-mm-dd-challenge-name/README.md`
   - fill it in from your scratch notes. TL;DR and "What I learned" matter most to interviewers.
4. **Scrub it:** no flags/answers, defang IOCs, no personal info in screenshots (usernames, emails, IPs of your own machine).
5. **Add a row** to the table in the main `README.md` and tick any new skills.
6. **Commit & push:**
   ```
   git add .
   git commit -m "Add writeup: <challenge name>"
   git push
   ```
7. **(Optional) Share** a short LinkedIn post every few writeups: 3–4 lines on what you investigated and learned, plus the link.

## Where to find challenges

| Platform | Good for | Writeup policy |
|----------|----------|----------------|
| TryHackMe | Challenge rooms in the SOC L1 path, SOC Simulator | Generally fine; don't post flags. Check the room for restrictions. |
| CyberDefenders | SIEM, network, endpoint, DFIR labs | Check each lab's page; some restrict writeups. |
| Blue Team Labs Online | Phishing, DFIR, log investigations | Typically only for retired challenges. |
| LetsDefend | SOC alert triage, very job-like | Check their rules. |

## Ideas for the first few

- Rooms you've **already finished** in the SOC L1 path: fastest way to get your first 2–3 writeups up.
- The **challenge rooms** at the end of SOC L1 modules (investigation scenarios, not lessons).
- Easy CyberDefenders labs in Network Forensics or Endpoint Forensics.
