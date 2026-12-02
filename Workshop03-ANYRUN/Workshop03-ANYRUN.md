# Task 3 – Malware Analysis with ANY.RUN (Week 3)

## Task 3.1 – Sample MD5 8ea586521adddc3b3521af2b610522a8

![](screenshots/Figure_14.png)
![](screenshots/Figure_15.png)

*Figure 3.1. Public submissions for the hash (a) and the analysis overview with process tree (b)*

Searching the ANY.RUN [1] public submissions for the MD5 returned six runs of the same file (Figure 3.1a). I used the run from 13 November 2026 (Windows 10 64-bit, 70 seconds). Table 3.1 answers the workshop questions.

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

![](screenshots/Figure_16.png)
![](screenshots/Figure_17.png)
![](screenshots/Figure_18.png)

*Figure 3.2. Network evidence: Agent Tesla network threats (a), SMTP connection to 107.178.108.41:587 (b) and DNS request for mail.pgsu.co.id (c)*

![](screenshots/Figure_19.png)
![](screenshots/Figure_20.png)
![](screenshots/Figure_21.png)

*Figure 3.3. Agent Tesla found by YARA in RegSvcs.exe (a), extracted SMTP configuration (b) and ATT&CK matrix (c)*

The sample is Agent Tesla, a .NET stealer sold as malware-as-a-service. The file starts the genuine, Microsoft-signed RegSvcs.exe, and YARA found Agent Tesla in its memory (Figure 3.3a), so the malware hides inside a trusted process. It collects the hostname, MachineGUID and time zone and steals saved VPN, FTP and email credentials; the mapped techniques are in Table {APP}.1, Appendix {APP}. Data leaves by SMTP through a hard-coded account (Figure 3.3b) on a US-hosted server (Figure 3.2). The .co.id domain suggests a hacked Indonesian mailbox. The goal is money: selling logins or using them for business email compromise. Hashes and IPs change easily, so a rule for "RegSvcs.exe making SMTP connections" would last longer.

## Task 3.2 – Two Further Samples

Neither hash appeared in the ANY.RUN search, because the free plan only covers six months. I opened the public report of Sample 1 by direct link and analysed Sample 2 in VirusTotal [3]. Table 3.2 compares them; the full IoC and MITRE ATT&CK [2] tables are in Appendix {APP}.

| Indicator | Sample 1 (SHA256 61c51c7a…c434) | Sample 2 (MD5 960d09b9…dd0b) |
| --- | --- | --- |
| Family | DCRat (DarkCrystal RAT), RAT with stealer functions | Packed backdoor: Sfuzuan / Midie / Convagent, 61/71 engines |
| Lure / start | Fake game cheat Province Hacks.exe, chain of droppers ending in 1.exe | Runs from the Desktop (file.exe / software.exe) |
| Persistence | Scheduled task PLUGSchedulerP every 9 minutes | Randomly named binaries in SysWOW64 run as a service |
| Evasion | ping -n 10 delay; masquerading names in C:\Users\Public\Libraries | Padded to 4 MB, XPACK packer, long sleeps, debugger checks |
| Network | HTTP POST to 630004cm.nyashtech.top behind Cloudflare (104.21.31.169) | DNS over HTTP via AliDNS 223.5.5.5; .xyz/.top domains; Tencent Cloud 119.45.110.23 |
| Goal | Remote control and data theft | Persistent access and download of further payloads |

*Table 3.2. Summary of the two further samples*

### Sample 1 – DCRat

![](screenshots/Figure_22.png)
![](screenshots/Figure_23.png)

*Figure 3.4. Sample 1 overview with chain of dropped executables (a) and 1.exe detected as DCRat (b)*

![](screenshots/Figure_24.png)
![](screenshots/Figure_25.png)
![](screenshots/Figure_26.png)
![](screenshots/Figure_27.png)

*Figure 3.5. Sample 1 C2: HTTP POST to nyashtech.top (a), Cloudflare connection (b), DCRat check-in alert (c) and ATT&CK matrix (d)*

Sample 1 is DCRat disguised as a game cheat. A chain of droppers ends in 1.exe (Figure 3.4), which uses a ping delay to outlast short sandbox runs, launches PLUGScheduler.exe and creates a scheduled task restarting it every 9 minutes. It checks in by HTTP POST to a domain behind Cloudflare (Figure 3.5), so the domain is a better IoC than the IP. The server returned 404, so the C2 was probably down.

### Sample 2 – Sfuzuan backdoor

![](screenshots/Figure_28.png)
![](screenshots/Figure_29.png)

*Figure 3.6. VirusTotal detection 61/71 (a) and basic properties of Sample 2 (b)*

![](screenshots/Figure_30.png)
![](screenshots/Figure_31.png)
![](screenshots/Figure_32.png)
![](screenshots/Figure_33.png)

*Figure 3.7. Sample 2 behaviour: DNS over HTTP and cloud connections (a), registry and process changes (b), Sigma/IDS matches (c) and ATT&CK mapping (d)*

Sample 2 is a packed backdoor detected by 61 of 71 engines under different names (Figure 3.6). It runs as a service from randomly named files in SysWOW64. It resolves domains through the AliDNS HTTP API, so lookups never reach local DNS logs, and fetches payloads from random .xyz/.top domains and Tencent Cloud (Figure 3.7).

## Reflection

Both further samples aim for long-term access using sandbox evasion, masquerading and persistence, so alerts on tasks and services created from user-writable folders would catch both. ANY.RUN's live process tree made IoCs easy to extract, while VirusTotal had no interactive session and its engines disagreed on names. The ATT&CK matrix missed persistence that I could see myself, so automatic mapping needs checking, and confidential samples should never go to a free public account.

## References

1. ANY.RUN. (n.d.). ANY.RUN interactive online malware sandbox. Retrieved November 15, 2026, from https://any.run/
2. MITRE Corporation. (n.d.). MITRE ATT&CK. Retrieved November 26, 2026, from https://attack.mitre.org/
3. VirusTotal. (n.d.). VirusTotal. Retrieved November 15, 2026, from https://www.virustotal.com/
