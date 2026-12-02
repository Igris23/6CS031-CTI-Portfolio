# Workshop 9 - Introduction to MISP: Installation and Setup

MISP (Malware Information Sharing Platform) is an open-source platform for collecting, sharing and analysing threat intelligence, including indicators of compromise (IoCs), malware samples and attack patterns [3]. The aim of this workshop was to deploy a working MISP instance in Docker and to learn the basics of its interface. The Azure lab was not available, so the whole platform was built locally on the laptop using Docker inside WSL2, which the module leader allowed as an alternative.

## Deploying MISP in Docker

Docker was first installed from the official apt repository, and the installation was verified with the hello-world image [1]. The official misp-docker project was then cloned, and its template.env file was copied to .env. The BASE_URL value in .env was set to the address of the host so that the web interface would resolve correctly. The image was built with docker compose build and the stack was started with docker compose up -d. MISP 2.5.52 then became reachable in the browser over HTTPS. The first login used the default credentials admin@admin.test, and the very first action was to change that default password to a strong one, because a default administrator account is an obvious target.

## Organisation and Users

An organisation named University of Wolverhampton was created under Administration, and a unique identifier was generated for it with the Generate UUID button. A user account was then added to this organisation using a student email address and a separate password that is not reused anywhere else, as the brief required. Separating the organisation from individual users mirrors how a real MISP community works: data is owned and shared at the organisation level, while each analyst logs in under their own account, which keeps actions attributable.

## Galaxies and Taxonomies

After the account setup, the MISP galaxies and taxonomies were updated from the interface (Galaxies > Update Galaxies, and Event Actions > List Taxonomies > Update Taxonomies). These two features are what let MISP add meaning to raw indicators, and it is worth being clear about the difference between them.

| Feature | What it is | Example |
| --- | --- | --- |
| Galaxy | A library of structured knowledge objects (clusters) that can be attached to an event or attribute to give it rich context | MITRE ATT&CK techniques, threat-actor groups, malware families (Malpedia) |
| Taxonomy | A controlled vocabulary of classification tags used to label and filter events in a consistent way | TLP (sharing rules), PAP (permissible actions), the admiralty source-reliability scale |

*Table 1.1. MISP galaxies compared with MISP taxonomies*

In short, a galaxy answers "what does this indicator relate to?" (for example, which ATT&CK technique [4] or which malware family), while a taxonomy answers "how should this event be labelled and handled?". Updating both ensures that current frameworks are available before any event is created, which is exactly why this step comes before building events in the next workshop.

## Enabling the Traffic Light Protocol

The TLP taxonomy was then enabled by clicking the play icon next to it, and the individual tags tlp:clear, tlp:green, tlp:amber, tlp:amber+strict and tlp:red were created from the Enabled tab (Figure 1.1). TLP (Traffic Light Protocol) is a simple colour code that tells a recipient how widely a piece of intelligence may be shared [2]. Clear means it can be released publicly; green means it can be shared across the wider community but not publicly; amber restricts it to the recipient's organisation and clients on a need-to-know basis; amber+strict limits it to the organisation only; and red restricts it to the named individuals it was given to. Enabling TLP first means that every event created afterwards can carry an explicit sharing rule, so the next analyst immediately knows what they are allowed to do with it.

![](screenshots/W9_tlp_tags.png)

*Figure 1.1. TLP taxonomy enabled with its five tags created*

## Reflection

Setting MISP up from scratch made it clear how much of the platform's value comes from preparation rather than from the data itself. Before a single indicator is entered, the organisation, users, galaxies and taxonomies all have to be in place, and it is these that later turn a bare IoC into shareable intelligence. Running the whole stack locally in Docker instead of the Azure lab also showed how lightweight MISP is: a single docker compose up command brings up the full application. The main lesson I took away is that the setup stage is where the context is defined, and without it the sharing stage in the following workshop would have nothing to attach that context to.

## References

1. Docker Inc. (n.d.). Docker documentation. Retrieved December 2, 2026, from https://docs.docker.com/
2. FIRST. (n.d.). Traffic Light Protocol (TLP) version 2.0. Retrieved November 26, 2026, from https://www.first.org/tlp/
3. MISP Project. (n.d.). MISP user guide – a threat sharing platform. Retrieved November 26, 2026, from https://www.misp-project.org/documentation/
4. MITRE Corporation. (n.d.). MITRE ATT&CK. Retrieved November 26, 2026, from https://attack.mitre.org/
