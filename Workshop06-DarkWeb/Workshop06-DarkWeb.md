# Workshop 6 – Hidden Service Protocol and Attacks on Anonymity Networks

## Introduction and Objective

The dark web is the part of the deep web that can only be accessed through overlay networks such as Tor, I2P and Freenet [1]. Tor hides where a user is by passing their traffic through three relays run by volunteers. Each relay strips away one layer of encryption, so no single relay sees the whole path [4]. Hidden services, which are now called onion services, take this idea one step further and make the server anonymous too. This feature cuts both ways. It protects journalists and whistle-blowers, but it also hides ransomware leak sites and illegal markets. For that reason, it is important for analysts who gather threat intelligence from the dark web.

This report has two goals. The first is to explain how the Hidden Service Protocol (HSP) works and what components it relies on. The second is to describe how attackers can target the Tor core network and the Tor Browser to break that anonymity.

## HSP Core Operation and Components

| Component | Role |
| --- | --- |
| Onion service | Server that hosts the content; identified by its ed25519 public key and never reveals its IP address |
| Onion address | 56 characters: base32 of the public key, a checksum and a version byte; it authenticates itself, so no certificate authority is needed |
| Introduction points | Relays chosen by the service that accept connection requests on its behalf |
| Descriptor | Signed and encrypted record with the introduction points and keys |
| HSDirs | Relays with the HSDir flag that store descriptors in a hash ring; the position changes every day because of a blinded key |
| Rendezvous point | Relay chosen by the client where the two circuits are joined |
| Circuits | Three-hop Tor circuits (guard, middle, last relay) built by both sides |

*Table 1. Components of a version 3 onion service*

Table 1 lists the components of a version 3 onion service as they are defined in the rendezvous specification [13], and Figure 1 shows the order in which they are used. The process starts on the service side. (1) The service opens circuits to a few relays that act as its introduction points, and (2) uploads a signed descriptor to the HSDirs that are in charge of its blinded key. (3) A client who already knows the .onion address can calculate the same blinded key, which tells it which HSDirs to ask for the descriptor. (4) Before contacting the service, the client picks a relay to use as the rendezvous point, opens a circuit to it and leaves a one-time cookie there. (5) The client then passes an INTRODUCE message to the service through one of the introduction points. The message is encrypted so that only the service can read it, and it carries the details of the rendezvous point and the cookie. (6) To complete the connection, the service opens its own circuit to the rendezvous point and presents the same cookie, and the relay connects the two circuits [12].

![](hsp_diagram.png)

*Figure 1. Connection to an onion service through the Hidden Service Protocol*

The finished path in Figure 1 is made up of six relays, with each side choosing three of them. It is encrypted from end to end, so neither the client nor the service learns the other's IP address, and no exit relay ever sees the traffic. Version 3 also keeps the onion address hidden from the HSDirs. This was a real weakness in version 2, where any relay that became an HSDir could collect addresses and count visits. Biryukov et al. [2] used exactly this to measure hidden services and deanonymise them.

## Attacks against Tor

Tor is designed to protect against a local observer. It does not, by design, protect against an adversary who can watch both ends of a circuit [4]. Table 2 splits the main attacks into two groups: those against the core network and those against the browser.

| Layer | Attack | How it works | Example / defence |
| --- | --- | --- | --- |
| Core network | Traffic correlation | An adversary sees traffic entering and leaving Tor and matches timing and volume | Johnson et al. [5]; AS-level routing attacks, RAPTOR [9] |
| Core network | Sybil / malicious relays | Many relays are run to raise the chance of being the guard, HSDir or exit | 2014 relay-early attack [3]; in 2020 one group ran about 24% of exit capacity and stripped SSL [6] |
| Core network | HSDir and guard discovery | Becoming an HSDir to track a service, then locating its guard | Biryukov et al. [2]; fixed by v3 blinded keys and vanguards |
| Core network | Denial of service | Introduction points are flooded with INTRODUCE requests | Proof-of-work defence since Tor 0.4.8 [10] |
| Core network | Website fingerprinting | Encrypted traffic patterns between client and guard are classified to guess the site | Panchenko et al. [7]; padding |
| Browser | Browser exploits | A JavaScript or Firefox bug runs code that sends the real IP outside Tor | Freedom Hosting 2013 [8]; Safest security level |
| Browser | Fingerprinting and user mistakes | Window size, fonts, logins with real accounts or opening downloads outside Tor identify the user | Letterboxing, Tails, not maximising the window [1] |

*Table 2. Attacks against the Tor core network and the Tor Browser*

Of the network attacks in Table 2, traffic correlation is the most dangerous, since it does not rely on any bug in Tor. The adversary simply compares the timing and volume of traffic entering and leaving the network. Johnson et al. [5] estimated that someone running a moderate number of relays could deanonymise around 80% of users within six months. A real example was reported in 2024, when German police are said to have identified a Ricochet user through timing analysis. According to the Tor Project, the user was running an old client without vanguard protection, a feature that makes it harder to discover a guard relay [11]. Sybil attacks, in which one party runs many relays, make correlation even easier. This is what happened in the 2014 relay-early attack, when malicious relays tagged hidden-service lookups for five months [3].

Attacking the browser is often easier than attacking the network. In 2013 the FBI took control of Freedom Hosting and used it to serve a Firefox 17 ESR exploit. The exploit sent visitors' real IP and MAC addresses outside of Tor [8]. This case shows that anonymity is only as strong as its weakest layer. A well-protected network does not help if the browser leaks. This is why the Tor Browser disables plugins, letterboxes the window and offers a Safest level that blocks JavaScript. Tails goes further by forcing all traffic through Tor and keeping nothing once the computer shuts down.

## Conclusion

The Hidden Service Protocol keeps both the client and the server anonymous by joining two three-hop circuits at a rendezvous point. Introduction points and HSDirs exist only so that the two sides can find each other. Version 3 solved the problem of descriptor harvesting, and proof-of-work has reduced flooding attacks. However, correlation by a large adversary still falls outside Tor's threat model, and browser exploits are still the cheapest way in. For a CTI analyst, this means onion services are a valuable source of information on leaks and threat actors. Research should still be carried out from Tails, at the Safest level and without any personal accounts, because the same attacks can be turned against researchers.

## References

1. Amusa, E. (n.d.). CTI – L06 – Dark Web – Deep Web [Lecture slides]. University of Wolverhampton.
2. Biryukov, A., Pustogarov, I., & Weinmann, R.-P. (2013). Trawling for Tor hidden services: Detection, measurement, deanonymization. In 2013 IEEE Symposium on Security and Privacy (pp. 80–94). IEEE. https://doi.org/10.1109/SP.2013.15
3. Dingledine, R. (2014, July 30). Tor security advisory: "relay early" traffic confirmation attack. The Tor Project Blog. https://blog.torproject.org/tor-security-advisory-relay-early-traffic-confirmation-attack/
4. Dingledine, R., Mathewson, N., & Syverson, P. (2004). Tor: The second-generation onion router. In Proceedings of the 13th USENIX Security Symposium (pp. 303–320). USENIX Association. https://www.freehaven.net/anonbib/cache/tor-design.pdf
5. Johnson, A., Wacek, C., Jansen, R., Sherr, M., & Syverson, P. (2013). Users get routed: Traffic correlation on Tor by realistic adversaries. In Proceedings of the 2013 ACM SIGSAC Conference on Computer and Communications Security (pp. 337–348). ACM. https://doi.org/10.1145/2508859.2516651
6. nusenu. (2020, August 9). How malicious Tor relays are exploiting users in 2020 (Part I). Medium. https://nusenu.medium.com/how-malicious-tor-relays-are-exploiting-users-in-2020-part-i-1097575c0cac
7. Panchenko, A., Lanze, F., Zinnen, A., Henze, M., Pennekamp, J., Wehrle, K., & Engel, T. (2016). Website fingerprinting at Internet scale. In Proceedings of the Network and Distributed System Security Symposium (NDSS 2016). Internet Society. https://doi.org/10.14722/ndss.2016.23477
8. Poulsen, K. (2013, September 13). FBI admits it controlled Tor servers behind mass malware attack. Wired. https://www.wired.com/2013/09/freedom-hosting-fbi/
9. Sun, Y., Edmundson, A., Vanbever, L., Li, O., Rexford, J., Chiang, M., & Mittal, P. (2015). RAPTOR: Routing attacks on privacy in Tor. In Proceedings of the 24th USENIX Security Symposium (pp. 271–286). USENIX Association. https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/sun
10. The Tor Project. (2023, August 23). Introducing proof-of-work defense for onion services. The Tor Project Blog. https://blog.torproject.org/introducing-proof-of-work-defense-for-onion-services/
11. The Tor Project. (2024, September 18). Is Tor still safe to use? The Tor Project Blog. https://blog.torproject.org/tor-is-still-safe/
12. The Tor Project. (n.d.-a). How do onion services work? Retrieved November 26, 2026, from https://community.torproject.org/onion-services/overview/
13. The Tor Project. (n.d.-b). Tor rendezvous specification – version 3. Retrieved November 26, 2026, from https://spec.torproject.org/rend-spec/
