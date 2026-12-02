# Workshop 8 – Detecting a Brute-Force Attack with Wazuh

This workshop builds on the Wazuh deployment from Workshop 7. A Linux endpoint was added and then attacked. The victim was an Ubuntu server with an SSH service and a Wazuh agent, named Ubuntu_2461876. The attacker was a Kali Linux container. Both machines were placed on the same Docker network as the manager. The goal was to carry out a real brute-force attack and check that Wazuh could both detect it and identify where it came from.

## Agents and Attack Setup

![](screenshots/W7-W8_agents_list.png)

*Figure 1.1. All agents registered on the manager, including Ubuntu_2461876*

In Figure 1.1, the Ubuntu agent (ID 002, 172.18.0.5) appears as Active next to the Windows host. Two tools were then run from the Kali attacker (172.18.0.6) against the Ubuntu server. First, nmap [1] was used with service and OS detection (nmap -sV -O) to locate the open SSH port. Next, THC-Hydra [3] was used to brute-force SSH with the command hydra -l sunnat -P common_pass.txt ssh://172.18.0.5. Hydra tried 52 passwords against the user sunnat.

## Detection on Wazuh

![](screenshots/W8_threat_hunting_events.png)

*Figure 1.2. Threat Hunting events showing the SSH brute-force on Ubuntu_2461876*

Wazuh picked up the attack without any difficulty (Figure 1.2). A whole chain of rules fired on the Ubuntu agent. Rule 5710 “sshd: Attempt to login using a non-existent user” (level 5) was raised for each guess, together with rule 5503 “PAM: User login failed”. Rule 2502 “syslog: User missed the password more than one time” followed at level 10. Once the number of failures passed the threshold within a short period, the composite rule 5712 “sshd: brute force trying to get access to the system” also fired at level 10. This is exactly the pattern expected from a tool like Hydra.

## Source of the Attack

![](screenshots/W8_event_srcip_kali.png)

*Figure 1.3. Event detail: data.srcip is the Kali attacker*

The source of the attack becomes visible when a single event is opened (Figure 1.3). The data.srcip field contains 172.18.0.6, which is the IP address of the Kali machine. In other words, the attacker address that Wazuh recorded matches the host that actually launched the attack. The event also shows data.srcuser as sunnat, the account Hydra was targeting, and the victim agent as 172.18.0.5.

## MITRE ATT&CK Mapping

Wazuh maps the attack to MITRE ATT&CK technique T1110 (Brute Force). Because Hydra tried many passwords against one account, the more precise sub-technique is T1110.001 (Password Guessing) [2]. Using SSH as the way in corresponds to T1021.004 (Remote Services: SSH). From a defensive point of view, this detection would justify three actions: blocking the source IP, requiring key-based SSH authentication, and rate-limiting login attempts with a tool such as fail2ban.

## Reflection

Running the whole attack from start to finish showed me how a SIEM turns noisy log lines into one clear alert. Dozens of failed SSH logins were reduced to a single brute-force detection, which already included the attacker's IP, the targeted user and an ATT&CK technique. Building the lab locally in Docker instead of the Azure lab also had an unexpected benefit. Because I had set up the network myself, it was easy to confirm that data.srcip really matched the Kali host.

## References

1. Lyon, G. (n.d.). Nmap: The network mapper. Retrieved November 26, 2026, from https://nmap.org/
2. MITRE Corporation. (n.d.). MITRE ATT&CK. Retrieved November 26, 2026, from https://attack.mitre.org/
3. van Hauser, & Roesler, D. (n.d.). THC-Hydra [Computer software]. GitHub. Retrieved November 26, 2026, from https://github.com/vanhauser-thc/thc-hydra
