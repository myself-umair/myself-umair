![Umair Jamal banner: a hooded mascot with glowing red eyes pointing at the viewer, beside the title UMAIR JAMAL, Cybersecurity Enthusiast and SOC Analyst in Training](assets/banner/hero-banner.png)

![Hooded mascot inside a glowing red ring](assets/stickers/pfp.png)**Watch every log. Hunt every threat. Stop every breach.**

[Portfolio](https://umairjamal.vercel.app/)  ·  [GitHub](https://github.com/myself-umair)  ·  [LinkedIn](https://linkedin.com/in/myself-umair/)  ·  [Email](mailto:umairjamal@proton.me)

---

<table style="min-width: 50px;">
<colgroup><col style="min-width: 25px;"><col style="min-width: 25px;"></colgroup><tbody><tr><td colspan="1" rowspan="1"><h3>01 · Who I am</h3><p>I'm Umair, an 18-year-old college student at PakTurk Maarif who wants to defend networks for a living. I got hooked on security after my first capture-the-flag event. Since then most of my evenings have gone to log files, packet captures and home lab machines.</p><p>My goal is a junior SOC analyst role: triaging alerts, learning from senior responders, and growing into threat hunting and incident response.</p></td><td colspan="1" rowspan="1" style="text-align: center;"><img src="assets/stickers/enthusiast.png" alt="Hooded mascot holding a Cybersecurity Enthusiast sign" width="210"></td></tr></tbody>
</table>

### 02 · How I learn

I learn by building and breaking things in my own lab, then writing the detection rule that would have caught the attack. Phishing emails, brute-force attempts and suspicious processes are the cases I like most, because each one turns scattered logs into a single story about who did what, and how.

I also share what I learn. My cheat sheets and write-ups are written so beginners can follow them.

![Hooded mascot with a question mark, captioned Think Different](assets/stickers/think.png)  

![Terminal panel reading whoami: Cyber Security Enthusiast, SOC Analyst, Threat Hunter in Training](assets/stickers/whoami.png)

---

## What I Do

<table style="min-width: 50px;">
<colgroup><col style="min-width: 25px;"><col style="min-width: 25px;"></colgroup><tbody><tr><td colspan="1" rowspan="1"><p><strong>Blue Team &amp; SOC Operations</strong><br>Wazuh, Sysmon, Splunk, Elasticsearch, alert triage, custom detection rules mapped to MITRE ATT&amp;CK.</p><p><strong>Threat Intelligence &amp; Hunting</strong><br>VirusTotal, URLScan, Any.run, hash verification, IOC lookups, phishing analysis and header inspection.</p><p><strong>Network Security</strong><br>Wireshark, Zeek, tcpdump, pfSense and OPNsense, IP addressing, packet analysis.</p></td><td colspan="1" rowspan="1"><p><strong>Offensive Security &amp; Research</strong><br>TryHackMe and Hack The Box practice, Burp Suite, Metasploit, CyberChef, OWASP material, all on lab targets.</p><p><strong>Malware Analysis &amp; Reverse Engineering</strong><br>Early stage. I'm learning this area now and will count it as demonstrated only once it shows up in my work.</p><p><strong>Security Automation &amp; Agentic AI</strong><br>Python network scanners and log parsers, Bash hardening checks, and AI that assists analysis without making the final call (as in ScamTracer).</p></td></tr></tbody>
</table>

![Hooded mascot holding a magnifying glass, captioned Investigate Analyze Hunt](assets/stickers/investigate.png)  

![Hooded mascot behind a padlock shield, captioned Blue Team](assets/stickers/blue-team.png)  

![Hooded mascot with a crosshair, captioned Threat Hunting](assets/stickers/threat-hunting.png)

---

## Featured Projects

![Hooded mascot with a laptop, captioned Explore My Projects](assets/stickers/explore.png)

Each project below is a finished application or a public repository. Links and stacks were checked against the repositories.

### 01 · CyberShield: Live Threat Intelligence

![CyberShield banner](https://raw.githubusercontent.com/myself-umair/CyberShield/HEAD/assets/CyberShield-Banner.png)A real-time threat dashboard that combines news from 19 security sources with the official CISA Known Exploited Vulnerabilities (KEV) catalog.

- **Problem:** threat news is scattered across many sites, and it is hard to tell which vulnerabilities attackers are actually exploiting.
- **Features:** live feed with per-article severity, category filters (ransomware, zero-days, CVEs, breaches), a source manager, and a KEV exploitation matrix.
- **Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4.
- **Links:** [Live demo](https://cybershield-news.vercel.app/) · [Repository](https://github.com/myself-umair/CyberShield)

![Hooded mascot at a laptop, captioned Code Secure Defend](assets/stickers/laptop-01.png)

### 02 · Nox · ScamTracer: Scam Investigation Platform

![ScamTracer investigation console showing a scam verdict with risk score and evidence](https://raw.githubusercontent.com/myself-umair/Nox-ScamTracer/HEAD/evidence/screenshots/website/02-console-scam-verdict.png)*Scams hide in the dark. Nox doesn't.* ScamTracer examines a suspicious message, URL, domain, phone number, IP address, file hash or supported file, then returns a verdict, a risk score, the evidence behind it and next steps.

- **Problem:** delivery notices, payment requests and bank alerts are hard for ordinary people to check before they act.
- **Features:** verdicts from `MALICIOUS` to `NO KNOWN THREAT`, a 0–100 risk score, an evidence ledger with sources, a case reference, and downloadable case reports.
- **Design choice:** deterministic rules and source results decide the verdict. The AI assistant explains results and helps with language. English, Roman Urdu and Urdu are supported.
- **Stack:** Next.js 16, TypeScript (strict), Node.js with a WhatsApp bridge, Vercel, and an AI layer for language help.
- **Links:** [Live website](https://scamtracer-nox.vercel.app) · [Repository](https://github.com/myself-umair/Nox-ScamTracer)

![Nox, the detective cat mascot of ScamTracer](https://raw.githubusercontent.com/myself-umair/Nox-ScamTracer/HEAD/website/public/nox/sticker-detective.png)

### 03 · Shadowmap: ARP Network Mapper

![Shadowmap console showing a subnet scan with per-device details](https://raw.githubusercontent.com/myself-umair/Shadowmap/HEAD/Shadowmap.png)

A Python network scanner that sweeps a subnet, fingerprints each live host (MAC, vendor, latency, OS guess) and draws the network as an interactive topology map.

- **Problem:** on a home or lab network it is hard to see every device, or to spot an unknown one.
- **Features:** Scapy ARP scan, topology view with colour-coded device types, last-scan statistics, and one-click JPG export.
- **Stack:** Python 3.7+, Scapy, PyQt5, NetworkX, PyVis. Runs on Windows and Linux.
- **Scope:** built for authorised networks only.
- **Link:** [Repository](https://github.com/myself-umair/Shadowmap)

---

## Technical Skills

<table style="min-width: 50px;">
<colgroup><col style="min-width: 25px;"><col style="min-width: 25px;"></colgroup><tbody><tr><td colspan="1" rowspan="1"><p><strong>Programming &amp; Scripting</strong><br>Python, Bash, TypeScript</p><p><strong>Cybersecurity</strong><br>Blue team, SIEM, threat hunting, DFIR, phishing analysis, MITRE ATT&amp;CK, alert triage, hardening basics</p><p><strong>Networking</strong><br>IP addressing and subnetting, IPv6, Ethernet and routers, wireless setup, Wireshark, Zeek, tcpdump, pfSense, OPNsense</p><p><strong>Security Tools</strong><br>Wazuh, Sysmon, Splunk, Elasticsearch, Burp Suite, Metasploit, CyberChef, VirusTotal, URLScan, Any.run</p></td><td colspan="1" rowspan="1"><p><strong>Development &amp; Automation</strong><br>Next.js, React, Node.js, Docker, Python automation, log parsers, network scanners</p><p><strong>Operating Systems</strong><br>Ubuntu, Debian, Kali Linux, Linux log analysis and hardening basics</p><p><strong>Platforms</strong><br>TryHackMe, Hack The Box, Blue Team Labs Online, LetsDefend, CyberDefenders, Vercel, GitHub</p></td></tr></tbody>
</table>

![Hooded mascot beside a shield with a padlock, captioned Security First](assets/stickers/security-first.png)  

![Hooded mascot with headphones beside a shield, captioned SOC Analyst in Training](assets/stickers/training.png)

---

## Learning & Current Focus

Things I'm working on right now. This is learning in progress, not demonstrated expertise.

- **Zeek logs** and reading network telemetry at scale
- **MITRE ATT&CK mapping** of lab attacks to detection coverage
- **Splunk SPL** for hunting and correlation
- **DNS tunnelling detection**
- **AI-assisted security work**, especially where AI helps an analyst explain findings while people make the final decision

![Hooded mascot with a glowing brain, captioned Always Learning](assets/stickers/always-learning.png)  

![Terminal panel reading Security In Progress with a loading bar](assets/stickers/progress.png)

---

## Certifications & Achievements

**Cisco Networking Academy** (course completions, verifiable on the portfolio)

- **Introduction to Cybersecurity**, issued Sep 19, 2026. Covers cyber threats, common vulnerabilities, online protection and security careers.
- **Networking Basics**, issued Sep 26, 2026. Covers network types, Ethernet and IP addressing, IPv6, routers and wireless setup.

**Education**

- FBISE Matriculation (SSC): 88.45% aggregate, PakTurk Maarif
- FBISE HSSC-I (First Year): 88.57% aggregate, PakTurk Maarif
- HSSC-II (Second Year): in progress

**Lab practice** (self-reported on the portfolio)

- 40+ labs and rooms completed
- 30+ phishing cases investigated
- 15 PCAP analyses
- 12 detection rules written

![Hooded mascot with a check mark, captioned Access Granted](assets/stickers/access-granted.png)

---

## Open Source & GitHub Activity

![Hooded mascot with open arms, captioned Open Source](assets/stickers/open-source.png)  

![Hooded mascot with a pull request sign, captioned Pull Requests Welcome](assets/stickers/pull-request.png)

![GitHub stats for myself-umair](https://github-readme-stats.vercel.app/api?username=myself-umair&show_icons=true&theme=transparent&hide_border=true&title_color=E5141E&icon_color=00E5FF&text_color=FFFFFF) 

![Most-used languages for myself-umair](https://github-readme-stats.vercel.app/api/top-langs/?username=myself-umair&layout=compact&theme=transparent&hide_border=true&title_color=E5141E&text_color=FFFFFF)

![Contribution streak for myself-umair](https://streak-stats.demolab.com/?user=myself-umair&theme=transparent&hide_border=true&background=0D0D0D00&ring=E5141E&fire=E5141E&currStreakLabel=00E5FF&sideLabels=FFFFFF&dates=FFFFFF)

![Hooded mascot holding a glowing gold star, captioned Leave a Star](assets/stickers/star.png)  

![Hooded mascot giving a thumbs up beside a gold star, captioned Leave a Star](assets/stickers/star-01.png)

---

## Connect With Me

|  |  |
| --- | --- |
| **Portfolio** | [umairjamal.vercel.app](https://umairjamal.vercel.app/) |
| **GitHub** | [github.com/myself-umair](https://github.com/myself-umair) |
| **LinkedIn** | [linkedin.com/in/myself-umair](https://linkedin.com/in/myself-umair/) |
| **Email** | [umairjamal@proton.me](mailto:umairjamal@proton.me) |

![Hooded mascot with a LinkedIn badge, captioned Let's Connect](assets/stickers/lets-connect.png)  

![GitHub mascot logo with glowing red eyes](assets/stickers/github.png)

---

![Hooded mascot giving a thumbs up](assets/stickers/like.png)

**Security is a habit, not a product. Read the logs, question the alert, share what you learn.**

If a project here helped you, a star on the repo means a lot. Explore the repositories, open an issue if something breaks, and say hello.

![Hooded mascot pointing at the viewer, captioned Follow Me](assets/stickers/follow.png)  

![Hooded mascot waving, captioned Thanks for Visiting](assets/stickers/thanks.png)  

![Terminal reading sudo make a safer world](assets/stickers/sudo.png)