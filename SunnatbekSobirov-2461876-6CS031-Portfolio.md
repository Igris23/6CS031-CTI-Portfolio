# 6CS031 Cyber Threat Intelligence – Practical Portfolio

Sunnatbek Sobirov (2461876), University of Wolverhampton, Semester 1, 2026-27.

This is the full portfolio: all ten weekly workshops, each a shortened write-up (max 500 words).

## Contents

- Task 1 – Threat Landscape and Intelligence Gathering with Shodan (Week 1)
- Task 2 – Person of Interest Investigation with Maltego (Week 2)
- Task 3 – Malware Analysis with ANY.RUN (Week 3)
- Task 4 – Threat Modelling with the Microsoft Threat Modelling Tool (Week 4)
- Workshop 5 - Machine Learning for Intrusion Detection (KDD Cup 99)
- Workshop 6 - Hidden Service Protocol and Attacks on Anonymity Networks
- Workshop 7 - Introduction to Wazuh: Installation and Agent Configuration
- Workshop 8 - Detecting a Brute-Force Attack with Wazuh
- Workshop 9 - Introduction to MISP: Installation and Setup
- Workshop 10 - Threat Intelligence Sharing with MISP

---

## Task 1 – Threat Landscape and Intelligence Gathering with Shodan (Week 1)

### Task 1A – Threat Types and Attacks

| Threat | How it works | Example in a typical network |
| --- | --- | --- |
| Advanced Persistent Threat (APT) | Long-term targeted intrusion by a well-funded, often state-backed group; custom malware, stolen credentials, legitimate tools such as PowerShell, slow lateral movement and quiet exfiltration | A spear-phishing email gives access to one laptop; the attacker collects credentials, moves to the file server and domain controller and sends data out over HTTPS for months (APT29, SolarWinds 2020) |
| Phishing | Social engineering by email, SMS (smishing) or voice (vishing); spear-phishing targets individuals, whaling targets executives; signs are urgency, impersonation and look-alike domains | A fake Microsoft 365 "password expiry" email links to a cloned login page; with the stolen password the attacker reads the mailbox from outside without passing the firewall |
| Ransomware | Encrypts files or systems and demands payment; double extortion (steal, then encrypt); Ransomware-as-a-Service affiliates | An internet-facing RDP server is brute-forced, backups are disabled, ransomware is pushed by Group Policy and shares and VMs are encrypted overnight (WannaCry via SMB, NHS 2017) |
| Distributed Denial of Service (DDoS) | Floods a service from many sources (botnet): volumetric (UDP/DNS amplification), protocol (SYN flood) or application layer (HTTP flood); used for hacktivism, extortion or distraction | A Mirai-style IoT botnet floods the link shared by the website and VPN gateway, so staff cannot work remotely and customers cannot order (Dyn 2016) |
| Man in the Middle (MITM) | Attacker sits between two parties through ARP/DNS spoofing, an evil-twin access point or SSL stripping; adversary-in-the-middle kits (Evilginx) steal session cookies and bypass MFA | ARP spoofing on guest Wi-Fi captures logins sent to internal HTTP apps; reduced by HTTPS with HSTS, 802.1X and Dynamic ARP Inspection |

*Table 1.1. Threat types and how they could play out in a typical network*

Table 1.1 summarises the five threat types from the workshop. Most attacks start with a person or an exposed service: phishing and brute-forced RDP give the first foothold, then APT groups and ransomware operators move laterally and stay hidden. DDoS and MITM target availability and the confidentiality of traffic instead. Cases such as WannaCry in the NHS [24] show that each type has already caused real damage.

### Task 1B – Review of Search Engines and Threat Maps

| Tool | What it does | Strengths | Limitations |
| --- | --- | --- | --- |
| Shodan | Scans the internet and indexes service banners (ports, software versions, certificates, screenshots) | Powerful filters (port, org, os, vuln); large IoT/ICS coverage; API and CLI | Free tier limits results and filters; data can be weeks old; honeypots fake banners |
| Censys | Indexes hosts and TLS certificates from internet-wide scans | Excellent certificate search for hidden assets; structured query language | Free access is heavily rate-limited; syntax takes time to learn |
| ZoomEye | Chinese cyberspace search engine for devices and web components | Strong Asia-Pacific coverage; component and fingerprint search | Partly Chinese interface; registration required; less English documentation |
| Check Point ThreatCloud map | Live visualisation of attacks detected by Check Point sensors | Quick view of attack trends, targeted countries and malware families | Only Check Point telemetry; cannot be queried for IoCs |
| IVRE | Open-source framework for your own recon database (Nmap, Masscan, Zeek) | Self-hosted and free; full control over data | Needs setup and own scanning, which requires legal authorisation |

*Table 1.2. Comparison of OSINT search engines and threat maps*

Table 1.2 compares the tools reviewed in the workshop. Shodan [28], Censys [5] and ZoomEye [37] index banners of internet-facing devices and can be queried for a specific organisation, while the Check Point map [6] only visualises attacks. IVRE [17] gives full control but needs authorised scanning. Shodan was chosen for the research because of its filters, IoT/ICS coverage and free account.

### Task 1C – Shodan Investigation

All searches were made on 15 November 2026 with a free account. I only viewed data already indexed by Shodan, never connected to any device, and IP addresses are partly masked.

#### Basic searching

| Query | Purpose | Total results |
| --- | --- | --- |
| apache | Search by service | 14,752,337 |
| port:21 | Search by port (FTP) | 4,401,806 |
| country:"GB" | Search by country | 60,806,765 |
| apache country:"GB" port:80 | Combined query | 159,456 |

*Table 1.3. Results of the basic Shodan queries*

![](Workshop01-Shodan/screenshots/Figure_01.png)
![](Workshop01-Shodan/screenshots/Figure_02.png)
![](Workshop01-Shodan/screenshots/Figure_03.png)
![](Workshop01-Shodan/screenshots/Figure_04.png)

*Figure 1.1. Basic searches: service apache (a), port:21 (b), country:"GB" (c) and the combined query (d)*

Table 1.3 lists the four queries and Figure 1.1 shows their first results. Even simple searches leak details: Apache/2.4.29, a 2017 release with known CVEs (a); vsFTPd 3.0.3 (b); TR-069 router management on port 7547 among the top GB ports, with one host in Wolverhampton (c); and end-of-life PHP 7.3.28 and Apache 2.2.22 (d).

#### FTP device in my country (Uzbekistan)

![](Workshop01-Shodan/screenshots/Figure_05.png)

*Figure 1.2. Host page of an FTP server in Tashkent (query port:21 country:"UZ")*

| Field | Finding |
| --- | --- |
| IP address (partly masked) | 81.162.xx.xx |
| Organisation / ISP | PS Cloud Services LLC (AS61106), cloud hosting |
| Location | Tashkent, Uzbekistan |
| FTP software and version | ProFTPD Server (Debian), exact version hidden |
| Other open ports | 22, 25, 80, 143, 443, 465, 587, 993, 995, 7777, 8888 |
| Tags | self-signed, starttls |

*Table 1.4. Details of the FTP host in Tashkent*

Figure 1.2 and Table 1.4 show the host I opened. The banner hides the ProFTPD version, which is good practice, but the host runs 12 services, including ports 7777/8888 often used by hosting panels, so its attack surface is large. Its self-signed certificate also makes MITM easier.

#### Identifying exposed devices

![](Workshop01-Shodan/screenshots/Figure_06.png)
![](Workshop01-Shodan/screenshots/Figure_07.png)
![](Workshop01-Shodan/screenshots/Figure_08.png)

*Figure 1.3. Checking login (a), port (b) and database (c): anonymous FTP, Modbus on port 502 and MongoDB with partial authentication*

Figure 1.3 shows the three exposed devices; their data is listed in Table {APP}.1 in Appendix {APP}. The anonymous FTP server (a) runs outdated vsFTPd 2.2.2, and the MongoDB server (c) has authentication only partly enabled, like the databases wiped and ransomed in bulk in 2017. The most serious find was the Modbus device on a Canadian mobile network (b), probably a remote field controller. Modbus has no authentication, so anyone could query it. Not every port:502 result was Modbus, so each result needs checking by hand.

#### Reflection

Shodan showed how much an organisation reveals without anyone touching its systems: exact versions can be matched to public CVEs in seconds. Results can be out of date and the free account limits filters, but it is still a quick way to map an attack surface. Simple fixes are closing unused ports, putting management interfaces behind a VPN and hiding version strings. I never logged in to anything, as that would breach the Computer Misuse Act 1990 [8].

---

## Task 2 – Person of Interest Investigation with Maltego (Week 2)

I mapped the public footprint of the Spanish actors Aina and Marc Clotet and their link to Funicular Films. As agreed with the tutor, I used Maltego CE [20] on my own laptop instead of the Azure lab, with standard transforms and public information only, checking every finding on its source page.

### Step 1 – Discovery from Names

![](Workshop02-Maltego/screenshots/Figure_09.png)

*Figure 2.1. Discovery graph for Aina and Marc Clotet*

The Data Hub items from the workshop (Wikipedia, Wayback Machine, IBM Watson) are no longer free, so I added both Wikipedia articles [35] [36] as URL entities and ran To Website [links on this web page] (Figure 2.1). The articles show that Aina (born 23/09/1982) and Marc (born 29/04/1980) are siblings and actors from Barcelona. The graph returned ainaclotet.com, the Málaga Film Festival and Spanish and Catalan press, some shared by both pages. Marc's site was missing because of a broken TLS chain, so I added it manually (dashed edge).

### Step 2 – Online Footprinting: Websites and Contact Artefacts

![](Workshop02-Maltego/screenshots/Figure_10.png)
![](Workshop02-Maltego/screenshots/Figure_11.png)

*Figure 2.2. Transforms on ainaclotet.com/i/es/ (a) and verification of the contacts in the browser (b)*

Figure 2.2 shows the transforms on Aina's contact page [7] (a) and the check in the browser (b). To Phone Numbers found three numbers and one false positive from page code; To Email Addresses found nothing, as the addresses are mailto links. In the browser the numbers belonged to her agents, Paper Street Actors (Barcelona) and Affirmative Entertainment (Los Angeles). The English page shows aina@funicularfilms.com, which I used in Step 3. The "© 2013" footer suggests the details may be dated.

![](Workshop02-Maltego/screenshots/Figure_12.png)

*Figure 2.3. Phone numbers extracted from the 2010 archived contact page of marc-clotet.com*

Marc's live site was unusable, so I searched the Wayback Machine index and added the 2010 archived contact page [16] (Figure 2.3). It gave two phone numbers, merged into one entity, and by reading the page I found his agent Eli Cabrero of Juego de Damas and his own emails, none of which are on the live site. Aina's agent Esther Cabrero shares the surname and 08024 postcode, which would need verification.

### Step 3 – Organisations and Affiliations

![](Workshop02-Maltego/screenshots/Figure_13.png)

*Figure 2.4. Funicular Films About Us and Team pages: contact email and linked sites*

On the About Us and Team pages of funicularfilms.com [14] (Figure 2.4) the transforms found hola@funicularfilms.com, social pages and a Mailchimp newsletter. The pages state that Aina Clotet, Marc Clotet, Jan Andreu (CEO) and Marta Baldó founded the company in Barcelona in 2021. Neither Wikipedia article mentions it, so the link was only found by pivoting through websites. Table 2.1 is the one-page summary, and the full evidence pack is in Table {APP}.1, Appendix {APP}.

| Item | Finding (with source) |
| --- | --- |
| Official websites | ainaclotet.com (Spanish version /i/es/), www.marc-clotet.com (certificate error; archived copies on the Wayback Machine), funicularfilms.com (found through the email on Aina's site) |
| Key locations | Barcelona, Spain: birthplace of both, home of their Spanish agencies and of Funicular Films. Los Angeles, US: Aina's US representation |
| Organisational affiliations | Both are founding partners of Funicular Films (Barcelona, 2021) with Jan Andreu (CEO, Andge Investments) and Marta Baldó (executive producer); productions This is not Sweden and Viva (with Ikiru Films) |
| Representation / agents | Aina: Paper Street Actors, Barcelona (Esther Cabrero) and Affirmative Entertainment, Los Angeles. Marc: Juego de Damas, Barcelona (Eli Cabrero), 2010 archived page |
| Family link | Siblings; father Bonaventura Clotet, AIDS researcher (Wikipedia) |
| Sources | Wikipedia articles of both subjects; ainaclotet.com/i/es/; web.archive.org (marc-clotet.com); funicularfilms.com/about-us/ and /team/, all accessed 19/11/2026 |

*Table 2.1. One-page summary of the investigation (Additional Task A)*

### Reflection

Maltego turned two names into a picture of websites, contacts and a company, but the transforms missed a lot: the broken-certificate site, mailto emails and the framed archive page. The Internet Archive was my most useful source, and the browser check showed that most "contacts" were agents. Even public data is personal data under UK GDPR [10], so I kept only what I needed and recorded each source.

---

## Task 3 – Malware Analysis with ANY.RUN (Week 3)

### Task 3.1 – Sample MD5 8ea586521adddc3b3521af2b610522a8

![](Workshop03-ANYRUN/screenshots/Figure_14.png)
![](Workshop03-ANYRUN/screenshots/Figure_15.png)

*Figure 3.1. Public submissions for the hash (a) and the analysis overview with process tree (b)*

Searching the ANY.RUN [3] public submissions for the MD5 returned six runs of the same file (Figure 3.1a). I used the run from 13 November 2026 (Windows 10 64-bit, 70 seconds). Table 3.1 answers the workshop questions.

| Question | Answer |
| --- | --- |
| Malware family / verdict | Agent Tesla (information stealer), verdict Malicious activity, score 100/100 |
| PID and process the file spins up | The sample (PID 7544) starts PID 5236 RegSvcs.exe, a legitimate Microsoft .NET utility in which Agent Tesla runs |
| Protocol, hostname, port, username, password | SMTP, mail.pgsu.co.id, port 587, username joko.wahyono@pgsu.co.id, password Vecls16@Vezs |
| Malicious destination IP and port | 107.178.108.41:587 |
| Country of the malicious IP | United States (ASN IOFLOOD – Input Output Flood, a hosting provider) |
| File hashes | MD5 8EA586521ADDDC3B3521AF2B610522A8; SHA1 68B608806F46416D6DA1F06F4922D33BBD50DDBC; SHA256 DBDA2A0E7980E112602A69E8E0B12E1435C591B8436AACC5905BDCDCA12DAFDB |
| Domains / DNS requests | mail.pgsu.co.id → 107.178.108.41 |
| Attacker's goal | Steal saved credentials (browsers, email, FTP, VPN) and system information and send them to the attacker by email |

*Table 3.1. Answers to the workshop questions*

![](Workshop03-ANYRUN/screenshots/Figure_16.png)
![](Workshop03-ANYRUN/screenshots/Figure_17.png)
![](Workshop03-ANYRUN/screenshots/Figure_18.png)

*Figure 3.2. Network evidence: Agent Tesla network threats (a), SMTP connection to 107.178.108.41:587 (b) and DNS request for mail.pgsu.co.id (c)*

![](Workshop03-ANYRUN/screenshots/Figure_19.png)
![](Workshop03-ANYRUN/screenshots/Figure_20.png)
![](Workshop03-ANYRUN/screenshots/Figure_21.png)

*Figure 3.3. Agent Tesla found by YARA in RegSvcs.exe (a), extracted SMTP configuration (b) and ATT&CK matrix (c)*

The sample is Agent Tesla, a .NET stealer sold as malware-as-a-service. The file starts the genuine, Microsoft-signed RegSvcs.exe, and YARA found Agent Tesla in its memory (Figure 3.3a), so the malware hides inside a trusted process. It collects the hostname, MachineGUID and time zone and steals saved VPN, FTP and email credentials; the mapped techniques are in Table {APP}.1, Appendix {APP}. Data leaves by SMTP through a hard-coded account (Figure 3.3b) on a US-hosted server (Figure 3.2). The .co.id domain suggests a hacked Indonesian mailbox. The goal is money: selling logins or using them for business email compromise. Hashes and IPs change easily, so a rule for "RegSvcs.exe making SMTP connections" would last longer.

### Task 3.2 – Two Further Samples

Neither hash appeared in the ANY.RUN search, because the free plan only covers six months. I opened the public report of Sample 1 by direct link and analysed Sample 2 in VirusTotal [33]. Table 3.2 compares them; the full IoC and MITRE ATT&CK [23] tables are in Appendix {APP}.

| Indicator | Sample 1 (SHA256 61c51c7a…c434) | Sample 2 (MD5 960d09b9…dd0b) |
| --- | --- | --- |
| Family | DCRat (DarkCrystal RAT), RAT with stealer functions | Packed backdoor: Sfuzuan / Midie / Convagent, 61/71 engines |
| Lure / start | Fake game cheat Province Hacks.exe, chain of droppers ending in 1.exe | Runs from the Desktop (file.exe / software.exe) |
| Persistence | Scheduled task PLUGSchedulerP every 9 minutes | Randomly named binaries in SysWOW64 run as a service |
| Evasion | ping -n 10 delay; masquerading names in C:\Users\Public\Libraries | Padded to 4 MB, XPACK packer, long sleeps, debugger checks |
| Network | HTTP POST to 630004cm.nyashtech.top behind Cloudflare (104.21.31.169) | DNS over HTTP via AliDNS 223.5.5.5; .xyz/.top domains; Tencent Cloud 119.45.110.23 |
| Goal | Remote control and data theft | Persistent access and download of further payloads |

*Table 3.2. Summary of the two further samples*

#### Sample 1 – DCRat

![](Workshop03-ANYRUN/screenshots/Figure_22.png)
![](Workshop03-ANYRUN/screenshots/Figure_23.png)

*Figure 3.4. Sample 1 overview with chain of dropped executables (a) and 1.exe detected as DCRat (b)*

![](Workshop03-ANYRUN/screenshots/Figure_24.png)
![](Workshop03-ANYRUN/screenshots/Figure_25.png)
![](Workshop03-ANYRUN/screenshots/Figure_26.png)
![](Workshop03-ANYRUN/screenshots/Figure_27.png)

*Figure 3.5. Sample 1 C2: HTTP POST to nyashtech.top (a), Cloudflare connection (b), DCRat check-in alert (c) and ATT&CK matrix (d)*

Sample 1 is DCRat disguised as a game cheat. A chain of droppers ends in 1.exe (Figure 3.4), which uses a ping delay to outlast short sandbox runs, launches PLUGScheduler.exe and creates a scheduled task restarting it every 9 minutes. It checks in by HTTP POST to a domain behind Cloudflare (Figure 3.5), so the domain is a better IoC than the IP. The server returned 404, so the C2 was probably down.

#### Sample 2 – Sfuzuan backdoor

![](Workshop03-ANYRUN/screenshots/Figure_28.png)
![](Workshop03-ANYRUN/screenshots/Figure_29.png)

*Figure 3.6. VirusTotal detection 61/71 (a) and basic properties of Sample 2 (b)*

![](Workshop03-ANYRUN/screenshots/Figure_30.png)
![](Workshop03-ANYRUN/screenshots/Figure_31.png)
![](Workshop03-ANYRUN/screenshots/Figure_32.png)
![](Workshop03-ANYRUN/screenshots/Figure_33.png)

*Figure 3.7. Sample 2 behaviour: DNS over HTTP and cloud connections (a), registry and process changes (b), Sigma/IDS matches (c) and ATT&CK mapping (d)*

Sample 2 is a packed backdoor detected by 61 of 71 engines under different names (Figure 3.6). It runs as a service from randomly named files in SysWOW64. It resolves domains through the AliDNS HTTP API, so lookups never reach local DNS logs, and fetches payloads from random .xyz/.top domains and Tencent Cloud (Figure 3.7).

### Reflection

Both further samples aim for long-term access using sandbox evasion, masquerading and persistence, so alerts on tasks and services created from user-writable folders would catch both. ANY.RUN's live process tree made IoCs easy to extract, while VirusTotal had no interactive session and its engines disagreed on names. The ATT&CK matrix missed persistence that I could see myself, so automatic mapping needs checking, and confidential samples should never go to a free public account.

---

## Task 4 – Threat Modelling with the Microsoft Threat Modelling Tool (Week 4)

The scenario is a web portal where students and staff log in to reach Canvas and an attendance database. I modelled it in the Microsoft Threat Modelling Tool 7.3 [21] with the Azure template (1.0.0.33), because the University already uses Microsoft 365 sign-in. The tool generates threats with STRIDE per interaction [29].

### Data Flow Diagram

| Element | TMT stencil | Role in the system |
| --- | --- | --- |
| Student | Browser (external interactor) | Logs in, views Canvas courses and own attendance |
| Staff | Browser (external interactor) | Logs in, records attendance and views reports |
| Web Portal | Web Application (process) | Front end hosted by the University; sessions and business logic |
| University SSO | Azure AD (process) | Authenticates users with Microsoft credentials and MFA, issues tokens |
| Canvas VLE | Generic External Interactor | Cloud LMS run by Instructure, accessed through the Canvas REST API |
| Attendance Database | Azure SQL Database (data store) | Attendance records, module lists and user IDs |
| Remote User Zone | Trust boundary | Students and staff on the internet |
| Azure Trust Boundary | Trust boundary | University cloud zone with the SSO and the database |
| Generic Trust Border Boundary | Trust boundary | Instructure's cloud, where Canvas runs |

*Table 4.1. Elements of the data flow diagram*

![](Workshop04-ThreatModelling/screenshots/Figure_34.png)

*Figure 4.1. Data flow diagram of the student/staff portal*

Table 4.1 lists the elements of the diagram in Figure 4.1: three external interactors, two processes, one data store and three trust boundaries. Five data flows connect them: Student and Staff ↔ Web Portal, Web Portal → University SSO, Web Portal ↔ Attendance Database and Canvas ↔ Web Portal. I placed the Web Portal outside all boundaries, where the internet, the University cloud and Canvas meet, so every flow crosses a boundary.

### Threat Analysis

![](Workshop04-ThreatModelling/screenshots/Figure_35.png)
![](Workshop04-ThreatModelling/screenshots/Figure_36.png)

*Figure 4.2. Threats generated in the Analysis View (a) and threat 27 set to Mitigated (b)*

The Analysis View generated 80 threats (Figure 4.2a): 28 Spoofing, 22 Information Disclosure, 12 Tampering, 10 Elevation of Privilege, 5 Repudiation and 3 Denial of Service. Many repeat for each boundary-crossing flow, for example SQL injection appears four times, so only about 35 are distinct, mostly on the Student/Staff ↔ Web Portal flows.

Threat 27, sniffing traffic to the Web Application (High, Information Disclosure), describes a MITM through TLS downgrade or a forced proxy. I set it to Mitigated (Figure 4.2b) with TLS 1.2 or higher, HSTS, Secure and HttpOnly cookies and no mixed content.

### Mitigation of Two Threats per STRIDE Category

| STRIDE category | Threat generated by TMT (ID) | Mitigation |
| --- | --- | --- |
| Spoofing | An adversary may spoof Student and gain access to Web Application (58; the same for Staff, 37) | Authenticate only through the University SSO (Microsoft Entra ID) with OpenID Connect, enforce MFA and conditional access, lock accounts after repeated failed logins |
| Spoofing | An adversary can get access to a user's session by replaying authentication tokens (65) | Short-lived access tokens with a token replay cache; validate audience, issuer and expiry on every request; send tokens only over TLS |
| Tampering | An adversary can gain access to sensitive data by performing SQL injection through Web App (61) | Parameterised queries or stored procedures, server-side input validation, least-privilege database account |
| Tampering | An adversary can deface the target web application by injecting malicious code or uploading dangerous files (59) | Strict Content Security Policy without inline JavaScript, output encoding, only approved and scanned file types stored outside the web root |
| Repudiation | An adversary can deny actions performed on Attendance Database due to a lack of auditing (72) | Azure SQL Database auditing to Log Analytics; record staff ID, time, old and new value for every attendance change |
| Repudiation | Attacker can deny the malicious act and remove the attack foot prints leading to repudiation issues (30) | Application-level audit logging of logins and admin actions, sent to a central SIEM (e.g. Microsoft Sentinel) in immutable storage |
| Information Disclosure | An adversary can gain access to sensitive data by sniffing traffic to Web Application (27) | TLS 1.2 or higher only, HSTS, Secure and HttpOnly cookies, no mixed content (set to Mitigated, Figure 4.2b) |
| Information Disclosure | An adversary can read confidential data due to weak connection string configuration (69) | encrypt=true and trustservercertificate=false, connection string in Azure Key Vault, managed identity instead of a stored password |
| Denial of Service | An adversary can leverage the weak scalability of token cache and cause DoS (63) | Distributed token cache (e.g. Azure Cache for Redis), rate limiting and Azure Front Door/WAF for peaks such as the start of term |
| Denial of Service | An adversary can perform action on behalf of other user due to lack of controls against cross domain requests (21) | Anti-CSRF tokens, SameSite cookies and X-Frame-Options / frame-ancestors headers; this threat is closer to Elevation of Privilege, although the template files it under DoS |
| Elevation of Privilege | An adversary may bypass critical steps or perform actions on behalf of other users due to improper validation logic (43) | Server-side role check on every request (students read only their own records, only staff change attendance); locked-down admin interface |
| Elevation of Privilege | An adversary can gain unauthorized access to Azure SQL DB instances due to weak network security configuration (68) | Disable public network access, use a private endpoint, allow only the portal's network in the firewall rules |

*Table 4.2. Two threats per STRIDE category and their mitigations*

Table 4.2 gives two threats per STRIDE category with their mitigations. Most rely on Azure features: Entra ID SSO with MFA against spoofing, parameterised queries against SQL injection, auditing to a SIEM against repudiation, Key Vault and private endpoints for the database, and a distributed cache with a WAF against DoS.

![](Workshop04-ThreatModelling/screenshots/Figure_37.png)

*Figure 4.3. Full report generated by the Threat Modelling Tool*

The full HTML report (Figure 4.3) shows 1 threat mitigated and 79 Not Started. In a real project I would next enter the mitigations in the tool, mark duplicates as Not Applicable and complete the model information before sharing it.

### Reflection

Threat modelling made me think about how data moves, not just what features the portal has. STRIDE gave a long list quickly, so I did not forget SQL injection or token replay, but reviewing the same threat four times was tedious. Some advice fits only ASP.NET and Azure, credit card masking is irrelevant for attendance, and almost everything was rated High, so prioritising was still my job.

---

## Workshop 5 - Machine Learning for Intrusion Detection (KDD Cup 99)

This workshop applied machine learning to an Intrusion Detection System (IDS) problem using the KDD Cup 99 dataset [15], where each row is a network connection described by 41 features and labelled normal or as an attack. The work was done in a Jupyter notebook with scikit-learn [26], so no Azure lab was needed. A personalised sample of 61,876 rows was drawn using my student number as the seed.

The personalised dataset is a random sample of 61,876 rows out of 494,021, roughly 12.5%. The rare attacks suffer most from this: only 19 of the 23 connection types are present, and spy and rootkit appear just once each. Sampling with replacement left only 58,108 unique indices. The data is also heavily imbalanced, as the two DoS attacks smurf and neptune make up 78.5% of the sample while normal traffic is only 19.7%.

On the 20,420 test connections, Random Forest [4] reached 99.96% accuracy and a weighted F1 of 1.00, which looks perfect. The macro F1, however, is only 0.83, because classes with a single test sample (buffer_overflow, imap, spy) were all predicted as normal. For an IDS this is the worst mistake: the huge DoS classes are easy, but the rare R2L and U2R attacks are missed entirely.

| Metric | Value | Interpretation |
| --- | --- | --- |
| Accuracy | 99.96% | Misleading on a set dominated by DoS |
| Macro F1 | 0.83 | Rare attacks (R2L, U2R) missed - the real weakness |
| RF, all 41 features | 0.99956 | Baseline accuracy |
| RF, 15 RFE features | 0.99931 | Almost identical with 63% fewer features |

*Table 5.1. Random Forest performance on the personalised test set*

The score is also too optimistic because the KDD data contains many duplicates (only 22,093 unique rows of 61,876), so identical records fall into both the training and test sets [30]. The five most important features are protocol_type, count, srv_count, src_bytes and service (Figure 5.1), which fits what the flood attacks smurf and neptune actually do. RFE then kept 15 features and still scored 99.93%, so almost two thirds of the features can be dropped with hardly any loss.

![](Workshop05-IDS/figures/W5_feature_importance.png)

*Figure 5.1. Random Forest feature importance for the personalised dataset*

The main lesson is that accuracy is a dangerous metric on imbalanced security data: a model that misses every rare attack still scored 99.96%, yet for an IDS those missed attacks are the ones that matter. The macro F1 told the real story, and RFE showed that a simpler model performs almost as well.

---

## Workshop 6 - Hidden Service Protocol and Attacks on Anonymity Networks

The dark web is the part of the deep web reached only through overlay networks such as Tor [2]. Tor hides a user by routing traffic through three volunteer relays, each stripping one layer of encryption [11]. Onion services extend this so the server is anonymous too, which protects journalists but also hides ransomware leak sites, making it relevant to CTI analysts. This report explains how the Hidden Service Protocol (HSP) works and how attackers break that anonymity.

| Component | Role |
| --- | --- |
| Onion service | Server hosting the content; identified by its ed25519 key and never revealing its IP |
| Introduction points | Relays chosen by the service that accept connection requests on its behalf |
| Descriptor / HSDirs | Signed record with the introduction points and keys, stored on relays with the HSDir flag |
| Rendezvous point | Relay chosen by the client where the two circuits are joined |

*Table 6.1. Components of a version 3 onion service*

The service opens circuits to its introduction points and uploads a signed descriptor to the HSDirs. A client that knows the .onion address fetches the descriptor, picks a rendezvous point and leaves a one-time cookie there, then sends an INTRODUCE message through an introduction point. The service opens its own circuit to the rendezvous point with the same cookie, and the relay joins the two [31]. The finished path is six relays, encrypted end to end, so neither side learns the other's IP and no exit relay is used (Figure 6.1).

![](Workshop06-DarkWeb/hsp_diagram.png)

*Figure 6.1. Connection to an onion service through the Hidden Service Protocol*

| Attack | How it works | Note |
| --- | --- | --- |
| Traffic correlation | An adversary watching both ends matches timing and volume | Not a bug; outside Tor's threat model [18] |
| Sybil / malicious relays | Running many relays to become the guard, HSDir or exit | 2014 relay-early attack |
| Browser exploits | A JavaScript or Firefox bug leaks the real IP outside Tor | Freedom Hosting 2013 [27] |

*Table 6.2. Main attacks against Tor*

Of these, traffic correlation is the most dangerous because it relies on no bug: the adversary simply compares the timing and volume of traffic entering and leaving Tor. Johnson et al. [18] estimated that someone running a moderate number of relays could deanonymise around 80% of users within six months. Attacking the browser is often easier, as in 2013 when the FBI used a Firefox exploit on Freedom Hosting to send visitors' real IPs outside Tor [27].

The HSP keeps both client and server anonymous by joining two three-hop circuits at a rendezvous point. Version 3 solved descriptor harvesting and proof-of-work has reduced flooding, but correlation by a large adversary and browser exploits remain. For a CTI analyst this means onion services are a valuable source that must be researched from Tails, at the Safest level and without personal accounts.

---

## Workshop 7 - Introduction to Wazuh: Installation and Agent Configuration

Wazuh is an open-source security platform that brings intrusion detection, log analysis, file integrity monitoring, vulnerability detection and compliance together in one place [34]. The Azure lab was not available, so the whole environment was set up locally. The Wazuh 4.14.11 server (manager, indexer and dashboard) runs in Docker inside WSL2, and an agent was installed on the host Windows 11 machine, sending its data to the manager over port 1514.

![](Workshop07-Wazuh/screenshots/W7-W8_agents_list.png)

*Figure 7.1. Agents registered on the Wazuh manager*

Apart from the manager (ID 000), there are two Active agents (Figure 7.1): Windows_2461876 on Windows 11 Pro and Ubuntu_2461876 on Ubuntu 24.04, the latter added for Workshop 8. For the Windows endpoint there were 0 Critical, 0 High, 408 Medium and 328 Low alerts. The absence of High alerts is expected on an ordinary workstation; most Medium alerts came from Security Configuration Assessment checks against the CIS benchmark.

![](Workshop07-Wazuh/screenshots/W7_vuln_windows_inventory_high.png)

*Figure 7.2. High-severity vulnerabilities in the Inventory view*

The vulnerability scanner reported 0 Critical, 114 High, 32 Medium and 4 Low findings on the Windows host (Figure 7.2). Nearly all of the High findings come from two outdated packages, Python 3.14.3 and the .NET Runtime 8.0.28, and every one can be fixed by updating them. This works because the scanner matches installed software versions against the National Vulnerability Database [25], and it shows why patch management is a basic control: one out-of-date runtime caused dozens of High findings.

Beyond alerts and vulnerabilities, Wazuh also offers Configuration Assessment against CIS benchmarks, File Integrity Monitoring, a searchable Threat Hunting view, MITRE ATT&CK mapping and compliance views for PCI DSS, GDPR and HIPAA. Together these turn raw endpoint logs into prioritised intelligence aligned with recognised frameworks, all from a single console.

---

## Workshop 8 - Detecting a Brute-Force Attack with Wazuh

This workshop builds on the Wazuh deployment from Workshop 7 by adding a Linux endpoint and attacking it. The victim was an Ubuntu server with an SSH service and a Wazuh agent (Ubuntu_2461876), and the attacker was a Kali Linux container, both on the same Docker network as the manager. The goal was to carry out a real brute-force attack and confirm that Wazuh could detect it and identify its source.

From the Kali attacker (172.18.0.6), nmap [19] was first used with service and OS detection to find the open SSH port. THC-Hydra [32] was then used to brute-force SSH with hydra -l sunnat -P common_pass.txt ssh://172.18.0.5, trying 52 passwords against the user sunnat.

![](Workshop08-Wazuh/screenshots/W8_threat_hunting_events.png)

*Figure 8.1. Threat Hunting events showing the SSH brute-force on Ubuntu_2461876*

Wazuh picked up the attack easily (Figure 8.1). Rule 5710 fired for each guess together with rule 5503, rule 2502 followed at level 10, and once the failures passed the threshold within a short period the composite rule 5712 "sshd: brute force trying to get access to the system" also fired at level 10. This is exactly the pattern expected from Hydra.

![](Workshop08-Wazuh/screenshots/W8_event_srcip_kali.png)

*Figure 8.2. Event detail: data.srcip is the Kali attacker*

Opening a single event shows the source (Figure 8.2): the data.srcip field contains 172.18.0.6, the IP of the Kali machine, matching the host that actually launched the attack. Wazuh maps the attack to MITRE ATT&CK technique T1110 (Brute Force), more precisely T1110.001 (Password Guessing), with SSH as the vector corresponding to T1021.004 [23]. This detection would justify blocking the source IP, requiring key-based SSH authentication and rate-limiting logins with a tool such as fail2ban. The lab showed how a SIEM reduces dozens of failed logins to one clear alert that already includes the attacker's IP, the targeted user and an ATT&CK technique.

---

## Workshop 9 - Introduction to MISP: Installation and Setup

MISP (Malware Information Sharing Platform) is an open-source platform for collecting, sharing and analysing threat intelligence, including indicators of compromise, malware samples and attack patterns [22]. The aim of this workshop was to deploy a working MISP instance in Docker and learn the basics of its interface. The Azure lab was not available, so MISP 2.5.52 was built locally using Docker inside WSL2.

Docker was installed from the official apt repository and verified with the hello-world image [12]. The misp-docker project was cloned, its template.env copied to .env, and BASE_URL set to the host address. The image was built with docker compose build and started with docker compose up -d. After the first login with the default credentials, the very first action was to change the default administrator password, because a default admin account is an obvious target.

An organisation named University of Wolverhampton was created with a generated UUID, and a user account was added under it using a student email and a separate password. Separating the organisation from individual users mirrors a real MISP community, where data is shared at organisation level while each analyst logs in under their own account.

| Feature | What it is | Example |
| --- | --- | --- |
| Galaxy | A library of knowledge objects attached to an event to give it context | MITRE ATT&CK [23], threat actors, malware families |
| Taxonomy | A controlled vocabulary of classification tags to label and filter events | TLP sharing rules, PAP, the admiralty scale |

*Table 9.1. MISP galaxies compared with MISP taxonomies*

The galaxies and taxonomies were then updated from the interface. A galaxy answers "what does this indicator relate to?", while a taxonomy answers "how should this event be labelled and handled?". Finally the TLP taxonomy was enabled and its tags tlp:clear, tlp:green, tlp:amber, tlp:amber+strict and tlp:red were created (Figure 9.1). TLP is a colour code for how widely intelligence may be shared [13]: clear is public, green is the wider community, amber is the organisation on a need-to-know basis, and red is named recipients only.

![](Workshop09-MISP-Setup/screenshots/W9_tlp_tags.png)

*Figure 9.1. TLP taxonomy enabled with its five tags created*

Setting MISP up showed how much of its value comes from preparation: before a single indicator is entered, the organisation, users, galaxies and taxonomies all have to be in place, and it is these that later turn a bare IoC into shareable intelligence. The setup stage is where the context is defined that the sharing stage then attaches to events.

---

## Workshop 10 - Threat Intelligence Sharing with MISP

Building on the MISP instance from Workshop 9, this workshop used MISP 2.5.52 to create and share structured threat intelligence [22]. The work had two parts: building one structured event from a real threat report, then adding three more events from live malware samples. All events carry a TLP tag so recipients immediately see the sharing rules [13].

The first event was based on the Cyble report on Cobalt Strike delivered through a fake Sophos phishing website [9]. Its metadata was set to "Your organisation only", threat level Medium and analysis Ongoing, and it was tagged tlp:clear. A MITRE ATT&CK galaxy with five techniques was attached for context, and four IoCs were added with the Freetext Import tool, which recognised each one and assigned the correct attribute type (Figure 10.1).

![](Workshop10-MISP/screenshots/W10_event_cobaltstrike_populated.png)

*Figure 10.1. The Cobalt Strike event with TLP tag, ATT&CK techniques and IoCs*

| Technique | Name | Meaning |
| --- | --- | --- |
| T1566.002 | Spearphishing Link | Victim is lured to the fake Sophos site |
| T1059.001 | PowerShell | Payload executes through PowerShell |
| T1055 | Process Injection | Beacon is injected into a legitimate process |
| T1071.001 | Web Protocols | Beacon communicates with C2 over HTTP(S) |

*Table 10.1. Selected ATT&CK techniques added to the Cobalt Strike event*

Mapping the report to ATT&CK [23] turns a plain list of indicators into the story of the attack, which is more durable than the IoCs alone: attackers change their hashes and domains easily, but their techniques stay the same. Three more events were then created from live samples on MalwareBazaar [1], one each for Emotet, Mirai and ValleyRAT; the SHA256 hash was imported as a payload-delivery attribute, tagged tlp:green and published (Figure 10.2).

![](Workshop10-MISP/screenshots/W10_list_events_all4.png)

*Figure 10.2. All four published events on the MISP instance*

The result is a small but complete threat library: one campaign event with rich context and three atomic malware events, all carrying a TLP tag. Working with MISP made the difference between raw data and intelligence clear to me, as the Freetext Import tool and galaxies handled the tedious work so I could concentrate on what the data meant. The main lesson is that context - the TLP tag, the ATT&CK mapping and a clear title - is what makes a shared event useful to the next analyst.

---

## References

1. abuse.ch. (n.d.). MalwareBazaar. Retrieved December 2, 2026, from https://bazaar.abuse.ch/
2. Amusa, E. (n.d.). CTI - L06 - Dark Web - Deep Web [Lecture slides]. University of Wolverhampton.
3. ANY.RUN. (n.d.). ANY.RUN interactive online malware sandbox. Retrieved November 15, 2026, from https://any.run/
4. Breiman, L. (2001). Random forests. Machine Learning, 45(1), 5-32. https://doi.org/10.1023/A:1010933404324
5. Censys. (n.d.). Censys Search. Retrieved November 15, 2026, from https://search.censys.io/
6. Check Point Software Technologies. (n.d.). Live cyber threat map. Retrieved November 15, 2026, from https://threatmap.checkpoint.com/
7. Clotet, A. (n.d.). Aina Clotet [Official website]. Retrieved November 19, 2026, from https://www.ainaclotet.com/i/es/
8. Computer Misuse Act 1990, c. 18. https://www.legislation.gov.uk/ukpga/1990/18
9. Cyble. (n.d.). Covert delivery of Cobalt Strike Beacon via a Sophos phishing website [Threat intelligence report]. Retrieved December 2, 2026, from https://cyble.com/
10. Data Protection Act 2018, c. 12. https://www.legislation.gov.uk/ukpga/2018/12
11. Dingledine, R., Mathewson, N., & Syverson, P. (2004). Tor: The second-generation onion router. In Proceedings of the 13th USENIX Security Symposium (pp. 303-320). USENIX Association.
12. Docker Inc. (n.d.). Docker documentation. Retrieved December 2, 2026, from https://docs.docker.com/
13. FIRST. (n.d.). Traffic Light Protocol (TLP) version 2.0. Retrieved December 2, 2026, from https://www.first.org/tlp/
14. Funicular Films. (n.d.). About us. Retrieved November 19, 2026, from https://funicularfilms.com/about-us/
15. Hettich, S., & Bay, S. D. (1999). KDD Cup 1999 data [Data set]. University of California, Irvine, KDD Archive. Retrieved December 2, 2026, from http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html
16. Internet Archive. (2010, May 24). Marc Clotet – Contacta [Archived web page]. Retrieved November 19, 2026, from https://web.archive.org/web/20100524015502/http://www.marc-clotet.com/secciones/contacta.html
17. IVRE. (n.d.). IVRE – network recon framework. Retrieved November 15, 2026, from https://ivre.rocks/
18. Johnson, A., Wacek, C., Jansen, R., Sherr, M., & Syverson, P. (2013). Users get routed: Traffic correlation on Tor by realistic adversaries. In Proceedings of the 2013 ACM SIGSAC Conference on Computer and Communications Security (pp. 337-348). ACM. https://doi.org/10.1145/2508859.2516651
19. Lyon, G. (n.d.). Nmap: The network mapper. Retrieved December 2, 2026, from https://nmap.org/
20. Maltego Technologies. (2026). Maltego CE (Version 4.14) [Computer software]. https://www.maltego.com/
21. Microsoft. (n.d.). Microsoft Threat Modeling Tool. Microsoft Learn. Retrieved November 19, 2026, from https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool
22. MISP Project. (n.d.). MISP user guide - a threat sharing platform. Retrieved December 2, 2026, from https://www.misp-project.org/documentation/
23. MITRE Corporation. (n.d.). MITRE ATT&CK. Retrieved December 2, 2026, from https://attack.mitre.org/
24. National Audit Office. (2017). Investigation: WannaCry cyber attack and the NHS. https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/
25. National Institute of Standards and Technology. (n.d.). National Vulnerability Database. Retrieved December 2, 2026, from https://nvd.nist.gov/
26. Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, E. (2011). Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12, 2825-2830.
27. Poulsen, K. (2013, September 13). FBI admits it controlled Tor servers behind mass malware attack. Wired. https://www.wired.com/2013/09/freedom-hosting-fbi/
28. Shodan. (n.d.). Shodan search engine. Retrieved November 15, 2026, from https://www.shodan.io/
29. Shostack, A. (2014). Threat modeling: Designing for security. Wiley.
30. Tavallaee, M., Bagheri, E., Lu, W., & Ghorbani, A. A. (2009). A detailed analysis of the KDD CUP 99 data set. In 2009 IEEE Symposium on Computational Intelligence for Security and Defense Applications (pp. 1-6). IEEE. https://doi.org/10.1109/CISDA.2009.5356528
31. The Tor Project. (n.d.). How do onion services work? Retrieved December 2, 2026, from https://community.torproject.org/onion-services/overview/
32. van Hauser, & Roesler, D. (n.d.). THC-Hydra [Computer software]. GitHub. Retrieved December 2, 2026, from https://github.com/vanhauser-thc/thc-hydra
33. VirusTotal. (n.d.). VirusTotal. Retrieved November 15, 2026, from https://www.virustotal.com/
34. Wazuh. (n.d.). Wazuh documentation (Version 4.14). Retrieved December 2, 2026, from https://documentation.wazuh.com/current/index.html
35. Wikipedia contributors. (n.d.). Aina Clotet. In Wikipedia. Retrieved November 19, 2026, from https://en.wikipedia.org/wiki/Aina_Clotet
36. Wikipedia contributors. (n.d.). Marc Clotet. In Wikipedia. Retrieved November 19, 2026, from https://en.wikipedia.org/wiki/Marc_Clotet
37. ZoomEye. (n.d.). ZoomEye cyberspace search engine. Retrieved November 15, 2026, from https://www.zoomeye.org/
