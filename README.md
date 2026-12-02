# 6CS031 Cyber Threat Intelligence – Portfolio Evidence

Sunnatbek Sobirov (2461876), University of Wolverhampton, Semester 1, 2026-27.

This repository holds the complete practical portfolio for the module: all ten weekly workshops, each as a full-length write-up, a Markdown version and the original evidence (screenshots, data and lab files).

- [SunnatbekSobirov-2461876-6CS031-Portfolio.docx](SunnatbekSobirov-2461876-6CS031-Portfolio.docx) – the compiled portfolio (all ten workshops, max 500 words each). This is the version submitted for assessment.
- [SunnatbekSobirov-2461876-6CS031-Portfolio.md](SunnatbekSobirov-2461876-6CS031-Portfolio.md) – the same compiled portfolio as Markdown (readable directly on GitHub).

Each workshop folder contains the report (`.docx`), the same report as Markdown (`.md`) and an evidence folder.

| # | Workshop | Report (full) | Markdown | Evidence |
|---|---|---|---|---|
| 1 | Threat Landscape with Shodan (Week 1) | [docx](Workshop01-Shodan/Task1-Shodan-Full.docx) | [md](Workshop01-Shodan/Workshop01-Shodan.md) | [screenshots](Workshop01-Shodan/screenshots) |
| 2 | Person of Interest with Maltego (Week 2) | [docx](Workshop02-Maltego/Task2-Maltego-Full.docx) | [md](Workshop02-Maltego/Workshop02-Maltego.md) | [screenshots](Workshop02-Maltego/screenshots) |
| 3 | Malware Analysis with ANY.RUN (Week 3) | [docx](Workshop03-ANYRUN/Task3-ANYRUN-Full.docx) | [md](Workshop03-ANYRUN/Workshop03-ANYRUN.md) | [screenshots](Workshop03-ANYRUN/screenshots) |
| 4 | Threat Modelling with Microsoft TMT (Week 4) | [docx](Workshop04-ThreatModelling/Task4-ThreatModelling-Full.docx) | [md](Workshop04-ThreatModelling/Workshop04-ThreatModelling.md) | [screenshots](Workshop04-ThreatModelling/screenshots) |
| 5 | Machine Learning for IDS (KDD Cup 99) | [docx](Workshop05-IDS/SunnatbekSobirov-2461876-6CS031-Workshop5-IDS-Report.docx) | [md](Workshop05-IDS/Workshop05-IDS.md) | [notebook + csv](Workshop05-IDS) |
| 6 | Dark Web: Hidden Service Protocol | [docx](Workshop06-DarkWeb/SunnatbekSobirov-2461876-6CS031-Workshop6-HSP-Report.docx) | [md](Workshop06-DarkWeb/Workshop06-DarkWeb.md) | [diagram](Workshop06-DarkWeb/hsp_diagram.png) |
| 7 | Wazuh: Installation and Agents | [docx](Workshop07-Wazuh/SunnatbekSobirov-2461876-6CS031-Workshop7-Wazuh.docx) | [md](Workshop07-Wazuh/Workshop07-Wazuh.md) | [screenshots](Workshop07-Wazuh/screenshots) |
| 8 | Wazuh: Detecting a Brute-Force Attack | [docx](Workshop08-Wazuh/SunnatbekSobirov-2461876-6CS031-Workshop8-Wazuh.docx) | [md](Workshop08-Wazuh/Workshop08-Wazuh.md) | [screenshots](Workshop08-Wazuh/screenshots) |
| 9 | Introduction to MISP: Setup | [docx](Workshop09-MISP-Setup/SunnatbekSobirov-2461876-6CS031-Workshop9-MISP-Setup.docx) | [md](Workshop09-MISP-Setup/Workshop09-MISP-Setup.md) | [screenshots](Workshop09-MISP-Setup/screenshots) |
| 10 | Threat Intelligence Sharing with MISP | [docx](Workshop10-MISP/SunnatbekSobirov-2461876-6CS031-Workshop10-MISP.docx) | [md](Workshop10-MISP/Workshop10-MISP.md) | [screenshots](Workshop10-MISP/screenshots) |

## Workshop summaries

- **Workshop 1 – Shodan.** Threat landscape search: Apache and FTP banners, port and country filters, anonymous FTP, exposed Modbus and MongoDB.
- **Workshop 2 – Maltego.** OSINT link analysis of a person of interest, extracting phone numbers and contacts from live and archived pages.
- **Workshop 3 – ANY.RUN.** Dynamic malware analysis of Agent Tesla, DCRat and a third sample, with ATT&CK mapping and extracted C2 configuration.
- **Workshop 4 – Threat Modelling.** Data flow diagram of a student/staff portal in the Microsoft Threat Modelling Tool, 80 generated threats analysed with STRIDE.
- **Workshop 5 – ML for IDS.** Random Forest on KDD Cup 99 reached 99.96% accuracy but only 0.83 macro F1; rare attacks were missed and RFE kept 99.93% with 15 features.
- **Workshop 6 – Dark Web.** The Hidden Service Protocol explained, and the main attacks on Tor (traffic correlation, Sybil relays, browser exploits).
- **Workshop 7 – Wazuh install.** Wazuh 4.14.11 server and a Windows agent; 0 Critical, 114 High vulnerabilities on the host.
- **Workshop 8 – Brute force.** Hydra SSH brute-force from Kali against an Ubuntu agent, detected by rule 5712 and mapped to MITRE T1110.
- **Workshop 9 – MISP setup.** MISP 2.5.52 deployed in Docker; organisation, users, galaxies, taxonomies and the TLP taxonomy configured.
- **Workshop 10 – MISP sharing.** One structured Cobalt Strike event (ATT&CK + IoCs) plus three MalwareBazaar samples (Emotet, Mirai, ValleyRAT), all TLP-tagged.

## Note

All data comes from public sources (Shodan index, public websites, Wayback Machine, public ANY.RUN and VirusTotal reports, MalwareBazaar hashes). The KDD Cup 99 dataset is a public research set. All Wazuh and MISP labs were run locally in isolated Docker containers. IP addresses are partly masked. No third-party system was accessed or logged in to.
