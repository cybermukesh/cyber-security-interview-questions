<div align="center">

# 🔐 Cyber Security Interview Questions (2026)
### Beginner → Intermediate → Advanced → Scenarios → Real Project

**145 real interview questions with short, interview-ready answers**, written by **Mukesh Kumar Rao (CyberMukesh)**, a lead security consultant who has trained 100K+ students.

Every section links to its free video lesson.

[![YouTube Course](https://img.shields.io/badge/▶_Watch_the_full_course-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PLEKdJAcYM9vg)
[![All Links](https://img.shields.io/badge/Roadmap_+_Notes-7C3AED?style=for-the-badge&logo=linktree&logoColor=white)](https://links.cybermukesh.com)

⭐ **Star this repo** so you have it before your next interview.

</div>

---

## 📚 Contents

| # | Level | Topic | Video |
|---|---|---|---|
| 1 | Intro | How to crack a cyber security interview | [Watch](https://youtu.be/Zu2PtYDF1gk) |
| 2 | Beginner | Job roles and password attacks | [Watch](https://youtu.be/IJAr0SKtNp8) |
| 3 | Beginner | Network security | [Watch](https://youtu.be/uQWs68jInhw) |
| 4 | Beginner | Operating system security | [Watch](https://youtu.be/yVPkTmYZefY) |
| 5 | Beginner | Cryptography | [Watch](https://youtu.be/verz3_0Zz9g) |
| 6 | Beginner | Security fundamentals (CIA, MFA) | [Watch](https://youtu.be/pD90Afv2xOM) |
| 7 | Beginner | Security vs privacy | [Watch](https://youtu.be/iWWeFqyTWQk) |
| 8 | Intermediate | Penetration testing basics | [Watch](https://youtu.be/yrmuD7gT6tU) |
| 9 | Intermediate | Web application pentesting | [Watch](https://youtu.be/F6hd-YREUvE) |
| 10 | Intermediate | Network and mobile app pentesting | [Watch](https://youtu.be/xe3eLsBAzlE) |
| 11 | Intermediate | Pentesting deep dive | [Watch](https://youtu.be/8vsPE-QN4GE) |
| 12 | Advanced | Cloud pentesting (AWS) | [Watch](https://youtu.be/pK0Z65AsKbA) |
| 13 | Case study | Scenario-based questions | [Watch](https://youtu.be/irMCaw5HNwc) |
| 14 | Projects | Resume projects and SIEM | [Watch](https://youtu.be/Jc9ACAFFiqA) |
| 15 | Real project | Kali Linux pentest walkthrough | [Watch](https://youtu.be/6ea8V7lq2l4) |
| ➕ | 2026 bonus | SOC analyst, AI security, detection engineering, HR round | — |

> New parts go live daily at 12 PM IST (Dec 13–27, 2026). A link will work once its part is live.

---

## 1️⃣ How to Crack a Cyber Security Interview — [▶ Video](https://youtu.be/Zu2PtYDF1gk)

1. **Tell me about yourself.** — 60 seconds: background → what you've practised hands-on (labs, CTFs, projects) → why this role.
2. **Why cyber security?** — Give a real trigger (a breach you studied, a lab you built), not "it pays well".
3. **What's the difference between a SOC analyst and a pentester?** — SOC detects and responds to attacks; a pentester simulates attacks to find weaknesses first.
4. **How do you stay updated?** — Name a routine: daily threat news, CVE feeds, weekly lab practice, writing notes.
5. **What have you built or broken recently?** — Always have one home-lab story ready.
6. **What's your weakest area?** — Name it honestly, plus the plan you're following to fix it.
7. **Do you have certifications?** — Certifications help; hands-on proof (a GitHub repo, write-ups) helps more.
8. **Where do you see yourself in 3 years?** — A specialisation path: SOC L1 → L2 → detection engineer, or pentester → red teamer.

## 2️⃣ Job Roles + Password Attacks — [▶ Video](https://youtu.be/IJAr0SKtNp8)

1. **Name common cyber security roles.** — SOC analyst, incident responder, pentester, red teamer, cloud security engineer, GRC analyst, AppSec engineer, threat hunter.
2. **What is network security?** — The controls that protect the confidentiality, integrity and availability of data in transit and of network resources.
3. **What is a brute-force attack?** — Trying every possible password until one works.
4. **Dictionary attack vs brute force?** — A dictionary attack tries a list of likely passwords; brute force tries every combination.
5. **What is credential stuffing?** — Reusing username/password pairs leaked from one site to log in to other sites.
6. **What is password spraying?** — One common password tried against many accounts, to avoid lockouts.
7. **How do you defend against password attacks?** — MFA, rate limiting, lockout, breached-password checks, long passphrases.
8. **What is a rainbow table, and how does salting stop it?** — Precomputed hash→password lookups. A unique salt per password makes precomputed tables useless.
9. **What is encryption in simple terms?** — Turning readable data into unreadable data that only someone holding the key can reverse.

## 3️⃣ Network Security — [▶ Video](https://youtu.be/uQWs68jInhw)

1. **Why is public Wi-Fi risky?** — Traffic can be sniffed, and fake hotspots (evil twins) can intercept logins.
2. **How does a VPN protect you?** — It encrypts traffic between you and the VPN server, which hides it from the local network.
3. **What does a firewall do?** — It allows or blocks traffic based on rules (IP, port, protocol, application).
4. **Stateful vs stateless firewall?** — A stateful firewall tracks connections; a stateless one checks each packet on its own.
5. **What is a DDoS attack?** — Flooding a target from many machines so real users can't reach it.
6. **IDS vs IPS?** — An IDS detects and alerts; an IPS sits inline and blocks.
7. **TCP vs UDP?** — TCP is connection-based and reliable (handshake, retransmission); UDP is connectionless and fast.
8. **Explain the TCP 3-way handshake.** — SYN → SYN-ACK → ACK.
9. **What is ARP spoofing?** — Sending fake ARP replies to sit between two hosts (man-in-the-middle).
10. **What is DNS spoofing/poisoning?** — Corrupting DNS answers to send users to a malicious IP.
11. **Common ports?** — 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 445 SMB, 3389 RDP, 3306 MySQL.
12. **What is network segmentation?** — Splitting a network into zones so one compromise can't spread everywhere.

## 4️⃣ Operating System Security — [▶ Video](https://youtu.be/yVPkTmYZefY)

1. **Why do patches matter?** — Most breaches exploit known, already-fixed vulnerabilities.
2. **What is authentication in an OS?** — Proving identity (password, key, biometrics) before you get access.
3. **Authentication vs authorization?** — Authentication is who you are; authorization is what you're allowed to do.
4. **Why should you not run as root/admin?** — Any malware or mistake then runs with full system power. Use least privilege.
5. **What is malware? Name the types.** — Malicious software: virus, worm, trojan, ransomware, spyware, rootkit.
6. **Virus vs worm?** — A virus needs a host file or a user action; a worm spreads by itself.
7. **How do you remove malware?** — Isolate → identify → kill and remove → patch the entry point → restore from a clean backup if needed.
8. **What is privilege escalation?** — Gaining higher permissions than you were given (for example user → root).
9. **Linux file permissions (rwx, 755)?** — Owner/group/others; 7=rwx, 5=r-x.
10. **What is hardening?** — Removing unused services, enforcing strong configuration, patching, logging, least privilege.

## 5️⃣ Cryptography — [▶ Video](https://youtu.be/verz3_0Zz9g)

1. **Plaintext, ciphertext, key?** — Readable data, encrypted data, and the secret that transforms one into the other.
2. **Symmetric vs asymmetric encryption?** — Symmetric uses one shared key (AES); asymmetric uses a public/private key pair (RSA, ECC).
3. **Public key vs private key?** — The public key is shared freely to encrypt or verify; the private key is kept secret to decrypt or sign.
4. **Why does key length matter?** — Longer keys mean far more possibilities, so brute force becomes infeasible.
5. **Hashing vs encryption?** — Hashing is one-way (integrity, password storage); encryption is reversible with a key.
6. **What is a digital signature?** — A hash signed with a private key. It proves who sent the data and that it wasn't changed.
7. **How does HTTPS work (short)?** — A TLS handshake agrees on keys using asymmetric crypto, then data flows with fast symmetric encryption.
8. **Encoding vs encryption?** — Encoding (Base64) is not security; anyone can reverse it.
9. **What is a certificate authority?** — A trusted party that signs certificates linking a domain to its public key.
10. **Which hashing algorithms should you use for passwords?** — bcrypt, scrypt or Argon2. Never plain MD5 or SHA-1.

## 6️⃣ Security Fundamentals — [▶ Video](https://youtu.be/pD90Afv2xOM)

1. **What is the CIA triad?** — Confidentiality, integrity, availability.
2. **Give an attack on each.** — Data leak (C), tampering (I), DDoS (A).
3. **What is defense in depth?** — Layered controls, so one failure doesn't mean a breach.
4. **What is MFA, and why use it?** — Two or more factors (know, have, are). It stops most stolen-password attacks.
5. **Threat vs vulnerability vs risk?** — Threat = who or what can harm; vulnerability = the weakness; risk = likelihood × impact.
6. **What is zero trust?** — Never trust by default; verify every user, device and request.
7. **What is social engineering?** — Manipulating people instead of systems: phishing, pretexting, tailgating.
8. **Why does security awareness training matter?** — People are the most targeted entry point.
9. **What is least privilege?** — Give only the access a task needs, for only as long as it's needed.

## 7️⃣ Security vs Privacy — [▶ Video](https://youtu.be/iWWeFqyTWQk)

1. **Security vs privacy?** — Security protects data from attacks; privacy is about how personal data is collected, used and shared.
2. **What is PII?** — Information that identifies a person: name, phone, ID numbers, address, biometrics.
3. **How do you protect PII?** — Minimise it, encrypt it, restrict access, mask it in logs, set retention limits.
4. **How do cookies affect privacy?** — Third-party cookies track users across sites.
5. **What should secure cookie flags be?** — `Secure`, `HttpOnly`, `SameSite`.
6. **What is data classification?** — Labelling data (public, internal, confidential, restricted) so controls match its sensitivity.
7. **What is data masking vs tokenization?** — Masking hides parts of a value; tokenization replaces it with a meaningless token.
8. **What is a data breach notification?** — The legal duty to tell regulators or users after personal data is exposed.

## 8️⃣ Penetration Testing Basics — [▶ Video](https://youtu.be/yrmuD7gT6tU)

1. **What is penetration testing?** — An authorised, simulated attack to find and prove vulnerabilities.
2. **Types of pentests?** — Network, web app, mobile, wireless, cloud, social engineering, physical.
3. **Black, grey and white box?** — No knowledge, partial knowledge, full knowledge (including source code).
4. **Vulnerability scan vs pentest?** — A scan is automated and lists possible issues; a pentest manually proves they can be exploited, and the impact.
5. **Red team vs blue team vs purple team?** — Attack, defend, and both working together to improve detection.
6. **Pentest phases?** — Scoping → recon → scanning → exploitation → post-exploitation → reporting.
7. **Why are rules of engagement important?** — They set legal scope, timing and limits. Never test without written permission.
8. **What makes a good pentest report?** — An executive summary, risk ratings, clear reproduction steps, impact, and a fix for each finding.

## 9️⃣ Web Application Pentesting — [▶ Video](https://youtu.be/F6hd-YREUvE)

1. **Server-side vs client-side attacks?** — Server-side targets the backend (SQLi, SSRF); client-side targets the user's browser (XSS, CSRF).
2. **What is XSS? Name the types.** — Injected script running in a victim's browser: reflected, stored, DOM-based.
3. **How do you prevent XSS?** — Context-aware output encoding, input validation, CSP, HttpOnly cookies.
4. **What is SQL injection?** — User input changes a database query.
5. **How do you prevent SQLi?** — Parameterised queries / prepared statements and least-privilege database users.
6. **What is CSRF?** — Tricking a logged-in user's browser into sending an unwanted request. Prevent it with anti-CSRF tokens and SameSite cookies.
7. **What is IDOR?** — Changing an ID to read or modify another user's data, because there's no authorization check.
8. **What is directory traversal?** — `../` input that reads files outside the intended folder.
9. **Name the OWASP Top 10 (2021).** — Broken access control, cryptographic failures, injection, insecure design, security misconfiguration, vulnerable components, auth failures, integrity failures, logging failures, SSRF.
10. **What is SSRF?** — Making the server send requests to places it shouldn't, such as internal services or cloud metadata.
11. **How do you test a login page?** — Brute-force protection, username enumeration, SQLi, MFA bypass, session handling, password reset flaws.
12. **What is a JWT, and a common flaw?** — A signed token. Flaws: `alg:none`, weak secrets, not verifying the signature.

## 🔟 Network + Mobile App Pentesting — [▶ Video](https://youtu.be/xe3eLsBAzlE)

1. **Network pentest methodology?** — Discovery → port and service scan → version and vulnerability check → exploit → pivot → report.
2. **What is firewall evasion?** — Techniques like fragmentation, decoys and timing changes to get past filtering. Testers use them to check whether the rules actually hold.
3. **What is pivoting?** — Using a compromised host to reach networks you couldn't reach directly.
4. **Android vs iOS app testing basics?** — Static analysis of the APK/IPA, then dynamic testing through a proxy.
5. **What is insecure data storage?** — Tokens, passwords or PII saved in plain text in prefs, databases or logs on the device.
6. **What is SSL pinning, and why bypass it in a test?** — The app only trusts its own certificate. Testers bypass it to inspect the app's API traffic.
7. **Risks of inter-app communication?** — Exported activities, insecure intents and deep links that let other apps trigger actions.
8. **What are hardcoded secrets?** — API keys or credentials found inside the app binary.

## 1️⃣1️⃣ Pentesting Deep Dive — [▶ Video](https://youtu.be/8vsPE-QN4GE)

1. **How do you explain your pentest approach in an interview?** — Methodology first, then a real example of something you found and fixed.
2. **What is lateral movement?** — Moving from the first foothold to other systems using stolen credentials or trust.
3. **What is persistence?** — Keeping access after a reboot (scheduled tasks, services, keys).
4. **How do you rate severity?** — CVSS plus business impact: what can an attacker really do?
5. **What is a false positive, and how do you rule it out?** — A reported issue that isn't real. Rule it out by reproducing it manually before reporting.
6. **How do you chain low-severity bugs?** — For example, open redirect + OAuth flow = account takeover. Impact is what matters.
7. **What do you do if you find critical data during a test?** — Stop, don't access more than needed, and inform the client immediately.

## 1️⃣2️⃣ Cloud Pentesting (AWS) — [▶ Video](https://youtu.be/pK0Z65AsKbA)

1. **Goal of cloud pentesting?** — Find misconfigurations and identity weaknesses in your part of the shared responsibility model.
2. **What is the shared responsibility model?** — The provider secures the cloud itself; you secure what you put in it (data, IAM, configuration).
3. **Risks of misconfigured security groups?** — Ports like 22/3389/databases open to `0.0.0.0/0`.
4. **How do S3 buckets get exposed?** — Public ACLs or bucket policies, and Block Public Access turned off.
5. **What is SSRF in the cloud?** — SSRF that hits the instance metadata service to steal temporary credentials. IMDSv2 reduces this.
6. **Serverless (Lambda) security concerns?** — Over-privileged roles, secrets in environment variables, event injection, vulnerable dependencies.
7. **What is IAM least privilege in AWS?** — Policies scoped to specific actions and resources; no `*:*`.
8. **How do you secure CloudFormation/IaC?** — Scan templates before deploying, avoid hardcoded secrets, use drift detection.
9. **What logging should be enabled?** — CloudTrail (all regions), VPC Flow Logs, GuardDuty, S3 access logs.

## 1️⃣3️⃣ Scenario / Case Study Questions — [▶ Video](https://youtu.be/irMCaw5HNwc)

1. **You're testing a banking platform. Where do you start?** — Scope and rules of engagement → map functions (login, transfers, beneficiaries) → test auth, access control and business logic (negative amounts, race conditions).
2. **How do you explain a stored XSS impact to a non-technical client?** — "Any customer who opens this page can have their session stolen, so an attacker can act as them."
3. **You find an exposed S3 bucket with customer data. What next?** — Confirm without downloading more than needed, report urgently, then recommend Block Public Access, a policy fix, a log review and breach assessment.
4. **A user reports a suspicious email. What do you do?** — Analyse headers and links in a sandbox, check who else received it, block the sender and domain, reset credentials if anyone clicked.
5. **A server shows unusual outbound traffic at 3 AM. Next steps?** — Triage (process, destination), contain (isolate), investigate (logs, persistence), eradicate, recover, write lessons learned.
6. **How do you structure any scenario answer?** — Understand → contain → investigate → fix → prevent → communicate.

## 1️⃣4️⃣ Resume Projects + SIEM — [▶ Video](https://youtu.be/Jc9ACAFFiqA)

1. **Give 7 cyber security project ideas.** — Web app assessment, network pentest lab, IoT security test, wireless audit, phishing awareness simulation, password-cracking analysis, mobile app analysis.
2. **How do you deploy a SIEM?** — Define use cases → onboard log sources → parse and normalise → write detection rules → tune false positives → dashboards and alerts.
3. **What logs matter most?** — Authentication, endpoint (EDR), firewall/proxy, DNS, cloud audit logs.
4. **How do you assess a cloud document management system?** — Access control, sharing links, encryption, audit logging, data residency.
5. **How do you present a project in an interview?** — Problem → what you built → what you found → what you'd improve.

## 1️⃣5️⃣ Real Pentest Walkthrough (Kali Linux) — [▶ Video](https://youtu.be/6ea8V7lq2l4)

1. **What is recon, and why does it come first?** — Mapping the attack surface. You can't attack what you haven't found.
2. **What does directory brute-forcing find?** — Hidden paths: admin panels, backups, config files.
3. **When is SSH brute-forcing in scope, and what's the fix?** — Only with written permission. Fix: key-only authentication, fail2ban, MFA.
4. **How does offline hash cracking work?** — Take the stolen hashes and test wordlist candidates locally, with no lockouts.
5. **What goes in remediation?** — A specific fix, its priority, and a way to verify it's fixed.

> ⚠️ For education only. Practise in your own lab or on systems you have written permission to test.

---

## ➕ 2026 Bonus — What Interviewers Ask Now

### 🛡️ SOC Analyst (L1/L2)
1. **An alert fires: what do you do in the first 10 minutes?** — Validate it (true or false positive), scope it (which hosts and users), check severity, contain if confirmed, document everything.
2. **SOC tiers?** — L1 triage, L2 investigation, L3 threat hunting / detection engineering.
3. **What is an IOC vs an IOA?** — An IOC is evidence after the fact (hash, IP); an IOA is attacker behaviour while it's happening.
4. **What is the MITRE ATT&CK framework used for?** — Mapping attacker tactics and techniques to your detections and gaps.
5. **How do you analyse a phishing email?** — Headers (SPF/DKIM/DMARC), sender domain age, URLs and attachments in a sandbox, who else received it.
6. **What is EDR?** — Endpoint detection and response: monitoring endpoint behaviour, with isolate and respond actions.
7. **What is alert fatigue, and how do you reduce it?** — Too many low-value alerts. Fix with tuning, suppressing known-good activity, and risk-based scoring.
8. **What is the incident response lifecycle?** — Preparation → detection and analysis → containment → eradication → recovery → lessons learned.

### 🤖 AI Security (most asked in 2026)
1. **What is prompt injection?** — Input that overrides an AI model's instructions. Direct: typed by the user. Indirect: hidden in a webpage or document the AI reads.
2. **How do you secure an AI chatbot connected to company data?** — Least-privilege tool access, authorization checks outside the model, output filtering, logging, human approval for risky actions.
3. **What is data leakage in LLM apps?** — The model reveals system prompts, other users' data or secrets.
4. **How can AI help a SOC?** — Alert summarisation, triage suggestions, query writing. Always verify its output; don't trust it blindly.
5. **What are the AI-specific risks in agentic AI?** — Tools acting on poisoned instructions, excessive permissions, no human in the loop.

### ⚙️ Detection Engineering
1. **What makes a good detection rule?** — High signal, low noise, mapped to an ATT&CK technique, tested against real logs, documented.
2. **What is detection-as-code?** — Rules kept in version control, tested in CI, and deployed automatically.
3. **How do you test a detection?** — Simulate the technique in a lab and confirm the alert fires.

### 💬 HR / Behavioural
1. **Tell me about a time you made a mistake.** — Own it, say what you did to fix it, and what changed afterwards.
2. **How do you explain a technical risk to management?** — Business impact, likelihood, cost to fix, in plain language.
3. **Why should we hire you?** — Hands-on proof + willingness to learn + how you'll add value from day one.

---

<div align="center">

### 📺 Watch the full free course
**[Cyber Security Interview Questions — Beginner to Advanced](https://www.youtube.com/playlist?list=PLEKdJAcYM9vg)**

### 🔗 Free roadmap, notes and all my links
**[links.cybermukesh.com](https://links.cybermukesh.com)**

⭐ If this helped you, **star the repo** and share it with someone preparing for interviews.

© Mukesh Kumar Rao (CyberMukesh). Free to read and share with credit.

</div>
