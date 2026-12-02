# Workshop 10 – Threat Intelligence Sharing with MISP

MISP (Malware Information Sharing Platform) is an open-source threat intelligence platform. It is used to collect indicators of compromise (IoCs), give them structure and share them between analysts and organisations [4]. The Azure lab was not available, so MISP 2.5.52 was deployed locally on the laptop using Docker inside WSL2 and opened at https://localhost. The workshop had three parts. First, the instance was configured. Next, a structured event was built from a real threat report. Finally, three more events were added based on live malware samples.

## Instance Configuration

Several setup steps were carried out after the first login. The admin password was changed, and an organisation and an Org Admin user were created. The MISP galaxies and taxonomies were then updated, so that frameworks such as MITRE ATT&CK and the Traffic Light Protocol (TLP) were available. Finally, the TLP taxonomy was enabled and its tags were created (Figure 1.1). TLP defines how a piece of intelligence may be shared: clear means it can be made public, green means it can go to the wider community, amber limits it to people who need to know, and red restricts it to named recipients only [3].

![](screenshots/W10_tlp_tags.png)

*Figure 1.1. TLP taxonomy enabled with its tags created*

## Creating a Structured Event

The first event was based on the Cyble report “Covert Delivery of Cobalt Strike Beacon via a Sophos Phishing Website” [2]. In this campaign, a fake Sophos domain tricks victims into downloading a Cobalt Strike implant. The event metadata was set as follows: distribution “Your organisation only”, threat level Medium and analysis Ongoing. It was also tagged tlp:clear. To give the event context, a MITRE ATT&CK galaxy with five techniques was attached. Four IoCs were then added with the Freetext Import tool, which automatically recognised each one and assigned the correct MISP attribute type (Figure 1.2).

![](screenshots/W10_event_cobaltstrike_populated.png)

*Figure 1.2. The Cobalt Strike event with TLP tag, ATT&CK techniques and IoCs*

| Item | Value | Meaning |
| --- | --- | --- |
| T1566.002 | Phishing: Spearphishing Link | Victim is lured to the fake Sophos site |
| T1204.002 | User Execution: Malicious File | Victim runs the downloaded file |
| T1059.001 | Command and Scripting Interpreter: PowerShell | Payload executes through PowerShell |
| T1055 | Process Injection | Beacon is injected into a legitimate process |
| T1071.001 | Application Layer Protocol: Web Protocols | Beacon communicates with C2 over HTTP(S) |
| domain / ip-dst / url | sopboas.com, 45.9.148.108, update URL | Network indicators of the phishing site and delivery |
| sha256 | payload hash | File indicator of the Cobalt Strike implant |

*Table 1.1. ATT&CK techniques and IoCs added to the Cobalt Strike event*

Table 1.1 shows the context that was added to the event. Mapping the report to ATT&CK turns a plain list of indicators into the story of the attack: phishing, then execution, injection and finally C2. This is more durable than the IoCs on their own. Attackers can easily change their hashes and domains, but the techniques they use stay the same. After this, the event was published (Figure 1.3). The ATT&CK heatmap on the dashboard confirmed the five techniques, spread across Initial Access, Execution, Privilege Escalation, Stealth and Command and Control.

![](screenshots/W10_dashboard_published.png)

*Figure 1.3. Dashboard after publishing, showing the ATT&CK heatmap*

## Adding Malware Samples from MalwareBazaar

Three more events were created from live samples on MalwareBazaar [1]. A different malware family was chosen for each one: Emotet (a loader), Mirai (a Linux/IoT botnet) and ValleyRAT (a remote access trojan). The same steps were followed for every sample. The SHA256 hash was copied from MalwareBazaar and imported as a payload-delivery attribute. The event was then tagged tlp:green and published. All four events on the instance can be seen in Figure 1.4.

![](screenshots/W10_list_events_all4.png)

*Figure 1.4. All four published events on the MISP instance*

The outcome is a small but complete threat library. It contains one campaign event with rich context and three atomic malware events. All of them carry a TLP tag, so anyone receiving them can see the sharing rules straight away. This reflects how a real CTI team would first populate MISP and then share selected events with trusted communities.

## Reflection

Working with MISP made the difference between raw data and intelligence very clear to me. The Freetext Import tool and the galaxies handled the tedious work of typing indicators and attaching ATT&CK context. This meant I could concentrate on what the data meant instead of on formatting. Running the platform locally in Docker, rather than in the Azure lab, also showed me how lightweight a working MISP instance can be. The main lesson I took away is that context is what makes a shared event useful to the next analyst, not the indicators by themselves. That context includes the TLP tag, the ATT&CK mapping and a clear title.

## References

1. abuse.ch. (n.d.). MalwareBazaar. Retrieved November 26, 2026, from https://bazaar.abuse.ch/
2. Cyble. (n.d.). Covert delivery of Cobalt Strike Beacon via a Sophos phishing website [Threat intelligence report]. Retrieved November 26, 2026, from https://cyble.com/
3. FIRST. (n.d.). Traffic Light Protocol (TLP) version 2.0. Retrieved November 26, 2026, from https://www.first.org/tlp/
4. MISP Project. (n.d.). MISP user guide – a threat sharing platform. Retrieved November 26, 2026, from https://www.misp-project.org/documentation/
