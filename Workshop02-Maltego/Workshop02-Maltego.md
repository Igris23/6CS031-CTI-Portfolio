# Task 2 – Person of Interest Investigation with Maltego (Week 2)

I mapped the public footprint of the Spanish actors Aina and Marc Clotet and their link to Funicular Films. As agreed with the tutor, I used Maltego CE [5] on my own laptop instead of the Azure lab, with standard transforms and public information only, checking every finding on its source page.

## Step 1 – Discovery from Names

![](screenshots/Figure_09.png)

*Figure 2.1. Discovery graph for Aina and Marc Clotet*

The Data Hub items from the workshop (Wikipedia, Wayback Machine, IBM Watson) are no longer free, so I added both Wikipedia articles [6] [7] as URL entities and ran To Website [links on this web page] (Figure 2.1). The articles show that Aina (born 23/09/1982) and Marc (born 29/04/1980) are siblings and actors from Barcelona. The graph returned ainaclotet.com, the Málaga Film Festival and Spanish and Catalan press, some shared by both pages. Marc's site was missing because of a broken TLS chain, so I added it manually (dashed edge).

## Step 2 – Online Footprinting: Websites and Contact Artefacts

![](screenshots/Figure_10.png)
![](screenshots/Figure_11.png)

*Figure 2.2. Transforms on ainaclotet.com/i/es/ (a) and verification of the contacts in the browser (b)*

Figure 2.2 shows the transforms on Aina's contact page [1] (a) and the check in the browser (b). To Phone Numbers found three numbers and one false positive from page code; To Email Addresses found nothing, as the addresses are mailto links. In the browser the numbers belonged to her agents, Paper Street Actors (Barcelona) and Affirmative Entertainment (Los Angeles). The English page shows aina@funicularfilms.com, which I used in Step 3. The "© 2013" footer suggests the details may be dated.

![](screenshots/Figure_12.png)

*Figure 2.3. Phone numbers extracted from the 2010 archived contact page of marc-clotet.com*

Marc's live site was unusable, so I searched the Wayback Machine index and added the 2010 archived contact page [4] (Figure 2.3). It gave two phone numbers, merged into one entity, and by reading the page I found his agent Eli Cabrero of Juego de Damas and his own emails, none of which are on the live site. Aina's agent Esther Cabrero shares the surname and 08024 postcode, which would need verification.

## Step 3 – Organisations and Affiliations

![](screenshots/Figure_13.png)

*Figure 2.4. Funicular Films About Us and Team pages: contact email and linked sites*

On the About Us and Team pages of funicularfilms.com [3] (Figure 2.4) the transforms found hola@funicularfilms.com, social pages and a Mailchimp newsletter. The pages state that Aina Clotet, Marc Clotet, Jan Andreu (CEO) and Marta Baldó founded the company in Barcelona in 2021. Neither Wikipedia article mentions it, so the link was only found by pivoting through websites. Table 2.1 is the one-page summary, and the full evidence pack is in Table {APP}.1, Appendix {APP}.

| Item | Finding (with source) |
| --- | --- |
| Official websites | ainaclotet.com (Spanish version /i/es/), www.marc-clotet.com (certificate error; archived copies on the Wayback Machine), funicularfilms.com (found through the email on Aina's site) |
| Key locations | Barcelona, Spain: birthplace of both, home of their Spanish agencies and of Funicular Films. Los Angeles, US: Aina's US representation |
| Organisational affiliations | Both are founding partners of Funicular Films (Barcelona, 2021) with Jan Andreu (CEO, Andge Investments) and Marta Baldó (executive producer); productions This is not Sweden and Viva (with Ikiru Films) |
| Representation / agents | Aina: Paper Street Actors, Barcelona (Esther Cabrero) and Affirmative Entertainment, Los Angeles. Marc: Juego de Damas, Barcelona (Eli Cabrero), 2010 archived page |
| Family link | Siblings; father Bonaventura Clotet, AIDS researcher (Wikipedia) |
| Sources | Wikipedia articles of both subjects; ainaclotet.com/i/es/; web.archive.org (marc-clotet.com); funicularfilms.com/about-us/ and /team/, all accessed 19/11/2026 |

*Table 2.1. One-page summary of the investigation (Additional Task A)*

## Reflection

Maltego turned two names into a picture of websites, contacts and a company, but the transforms missed a lot: the broken-certificate site, mailto emails and the framed archive page. The Internet Archive was my most useful source, and the browser check showed that most "contacts" were agents. Even public data is personal data under UK GDPR [2], so I kept only what I needed and recorded each source.

## References

1. Clotet, A. (n.d.). Aina Clotet [Official website]. Retrieved November 19, 2026, from https://www.ainaclotet.com/i/es/
2. Data Protection Act 2018, c. 12. https://www.legislation.gov.uk/ukpga/2018/12
3. Funicular Films. (n.d.). About us. Retrieved November 19, 2026, from https://funicularfilms.com/about-us/
4. Internet Archive. (2010, May 24). Marc Clotet – Contacta [Archived web page]. Retrieved November 19, 2026, from https://web.archive.org/web/20100524015502/http://www.marc-clotet.com/secciones/contacta.html
5. Maltego Technologies. (2026). Maltego CE (Version 4.14) [Computer software]. https://www.maltego.com/
6. Wikipedia contributors. (n.d.). Aina Clotet. In Wikipedia. Retrieved November 19, 2026, from https://en.wikipedia.org/wiki/Aina_Clotet
7. Wikipedia contributors. (n.d.). Marc Clotet. In Wikipedia. Retrieved November 19, 2026, from https://en.wikipedia.org/wiki/Marc_Clotet
