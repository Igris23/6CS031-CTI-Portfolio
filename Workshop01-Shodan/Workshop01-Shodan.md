# Task 1 – Threat Landscape and Intelligence Gathering with Shodan (Week 1)

## Task 1A – Threat Types and Attacks

| Threat | How it works | Example in a typical network |
| --- | --- | --- |
| Advanced Persistent Threat (APT) | Long-term targeted intrusion by a well-funded, often state-backed group; custom malware, stolen credentials, legitimate tools such as PowerShell, slow lateral movement and quiet exfiltration | A spear-phishing email gives access to one laptop; the attacker collects credentials, moves to the file server and domain controller and sends data out over HTTPS for months (APT29, SolarWinds 2020) |
| Phishing | Social engineering by email, SMS (smishing) or voice (vishing); spear-phishing targets individuals, whaling targets executives; signs are urgency, impersonation and look-alike domains | A fake Microsoft 365 "password expiry" email links to a cloned login page; with the stolen password the attacker reads the mailbox from outside without passing the firewall |
| Ransomware | Encrypts files or systems and demands payment; double extortion (steal, then encrypt); Ransomware-as-a-Service affiliates | An internet-facing RDP server is brute-forced, backups are disabled, ransomware is pushed by Group Policy and shares and VMs are encrypted overnight (WannaCry via SMB, NHS 2017) |
| Distributed Denial of Service (DDoS) | Floods a service from many sources (botnet): volumetric (UDP/DNS amplification), protocol (SYN flood) or application layer (HTTP flood); used for hacktivism, extortion or distraction | A Mirai-style IoT botnet floods the link shared by the website and VPN gateway, so staff cannot work remotely and customers cannot order (Dyn 2016) |
| Man in the Middle (MITM) | Attacker sits between two parties through ARP/DNS spoofing, an evil-twin access point or SSL stripping; adversary-in-the-middle kits (Evilginx) steal session cookies and bypass MFA | ARP spoofing on guest Wi-Fi captures logins sent to internal HTTP apps; reduced by HTTPS with HSTS, 802.1X and Dynamic ARP Inspection |

*Table 1.1. Threat types and how they could play out in a typical network*

Table 1.1 summarises the five threat types from the workshop. Most attacks start with a person or an exposed service: phishing and brute-forced RDP give the first foothold, then APT groups and ransomware operators move laterally and stay hidden. DDoS and MITM target availability and the confidentiality of traffic instead. Cases such as WannaCry in the NHS [5] show that each type has already caused real damage.

## Task 1B – Review of Search Engines and Threat Maps

| Tool | What it does | Strengths | Limitations |
| --- | --- | --- | --- |
| Shodan | Scans the internet and indexes service banners (ports, software versions, certificates, screenshots) | Powerful filters (port, org, os, vuln); large IoT/ICS coverage; API and CLI | Free tier limits results and filters; data can be weeks old; honeypots fake banners |
| Censys | Indexes hosts and TLS certificates from internet-wide scans | Excellent certificate search for hidden assets; structured query language | Free access is heavily rate-limited; syntax takes time to learn |
| ZoomEye | Chinese cyberspace search engine for devices and web components | Strong Asia-Pacific coverage; component and fingerprint search | Partly Chinese interface; registration required; less English documentation |
| Check Point ThreatCloud map | Live visualisation of attacks detected by Check Point sensors | Quick view of attack trends, targeted countries and malware families | Only Check Point telemetry; cannot be queried for IoCs |
| IVRE | Open-source framework for your own recon database (Nmap, Masscan, Zeek) | Self-hosted and free; full control over data | Needs setup and own scanning, which requires legal authorisation |

*Table 1.2. Comparison of OSINT search engines and threat maps*

Table 1.2 compares the tools reviewed in the workshop. Shodan [6], Censys [1] and ZoomEye [7] index banners of internet-facing devices and can be queried for a specific organisation, while the Check Point map [2] only visualises attacks. IVRE [4] gives full control but needs authorised scanning. Shodan was chosen for the research because of its filters, IoT/ICS coverage and free account.

## Task 1C – Shodan Investigation

All searches were made on 15 November 2026 with a free account. I only viewed data already indexed by Shodan, never connected to any device, and IP addresses are partly masked.

### Basic searching

| Query | Purpose | Total results |
| --- | --- | --- |
| apache | Search by service | 14,752,337 |
| port:21 | Search by port (FTP) | 4,401,806 |
| country:"GB" | Search by country | 60,806,765 |
| apache country:"GB" port:80 | Combined query | 159,456 |

*Table 1.3. Results of the basic Shodan queries*

![](screenshots/Figure_01.png)
![](screenshots/Figure_02.png)
![](screenshots/Figure_03.png)
![](screenshots/Figure_04.png)

*Figure 1.1. Basic searches: service apache (a), port:21 (b), country:"GB" (c) and the combined query (d)*

Table 1.3 lists the four queries and Figure 1.1 shows their first results. Even simple searches leak details: Apache/2.4.29, a 2017 release with known CVEs (a); vsFTPd 3.0.3 (b); TR-069 router management on port 7547 among the top GB ports, with one host in Wolverhampton (c); and end-of-life PHP 7.3.28 and Apache 2.2.22 (d).

### FTP device in my country (Uzbekistan)

![](screenshots/Figure_05.png)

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

### Identifying exposed devices

![](screenshots/Figure_06.png)
![](screenshots/Figure_07.png)
![](screenshots/Figure_08.png)

*Figure 1.3. Checking login (a), port (b) and database (c): anonymous FTP, Modbus on port 502 and MongoDB with partial authentication*

Figure 1.3 shows the three exposed devices; their data is listed in Table {APP}.1 in Appendix {APP}. The anonymous FTP server (a) runs outdated vsFTPd 2.2.2, and the MongoDB server (c) has authentication only partly enabled, like the databases wiped and ransomed in bulk in 2017. The most serious find was the Modbus device on a Canadian mobile network (b), probably a remote field controller. Modbus has no authentication, so anyone could query it. Not every port:502 result was Modbus, so each result needs checking by hand.

### Reflection

Shodan showed how much an organisation reveals without anyone touching its systems: exact versions can be matched to public CVEs in seconds. Results can be out of date and the free account limits filters, but it is still a quick way to map an attack surface. Simple fixes are closing unused ports, putting management interfaces behind a VPN and hiding version strings. I never logged in to anything, as that would breach the Computer Misuse Act 1990 [3].

## References

1. Censys. (n.d.). Censys Search. Retrieved November 15, 2026, from https://search.censys.io/
2. Check Point Software Technologies. (n.d.). Live cyber threat map. Retrieved November 15, 2026, from https://threatmap.checkpoint.com/
3. Computer Misuse Act 1990, c. 18. https://www.legislation.gov.uk/ukpga/1990/18
4. IVRE. (n.d.). IVRE – network recon framework. Retrieved November 15, 2026, from https://ivre.rocks/
5. National Audit Office. (2017). Investigation: WannaCry cyber attack and the NHS. https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/
6. Shodan. (n.d.). Shodan search engine. Retrieved November 15, 2026, from https://www.shodan.io/
7. ZoomEye. (n.d.). ZoomEye cyberspace search engine. Retrieved November 15, 2026, from https://www.zoomeye.org/
