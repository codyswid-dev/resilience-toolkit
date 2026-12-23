# Authority Sources for the Continuity Plan

Which published documents stand behind each section of the [continuity plan template](../templates/continuity-plan-template.md). Every source here is official and free to read, so anyone can check a citation. Each one was checked against the official full text on 2026-12-23.

This is a pointer map, not legal advice or a statement of compliance. Topics are paraphrased. Read the source before relying on it.

## Sources

| Short name | Document | Written for | Edition |
|---|---|---|---|
| NIST | [NIST SP 800-34 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf), Contingency Planning Guide for Federal Information Systems | US federal information systems | May 2010, updated November 2010 |
| FEMA | [Continuity Guidance Circular](https://www.fema.gov/sites/default/files/documents/fema_continuity-guidance-circular_02162026.pdf) | Governments, nonprofits and private companies | February 2018 (2024 update) |
| DORA | [Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng), Digital Operational Resilience Act | EU financial entities; binding | December 2022 |
| DORA RTS | [Delegated Regulation (EU) 2024/1774](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj), ICT risk management | EU financial entities; binding. Title III replaces these articles for entities on the simplified framework | June 2024 |

## Section map

NIST numbers are sections. FEMA numbers are the printed page numbers. DORA numbers are articles. A dash means the source has no direct equivalent.

| Plan section | NIST | FEMA | DORA | DORA RTS |
|---|---|---|---|---|
| 1. Scope and objectives | 3.2, 4.1 | p. 16 | 11(2)(a), 11(5), 12(6) | 24(1)(a), 26(1)(c) |
| 2. Activation | 4.2.1, 4.2.3 | pp. 12-13 | 11(2)(c) | 24(1)(a)(iv), 26(1)(a) |
| 3. Roles and contacts | 3.4.6, 4.2.2 | pp. 10, 27-28 | 11(7) | 24(1)(b)(i), 26(1)(d) |
| 4. Notification and escalation | 4.2.2, 4.3.3 | pp. 13, 33 | 14(2) | 24(1)(b)(i) |
| 5. Communications | 2.2.3 | pp. 13, 28 | 11(2)(e), 11(7), 14 | 24(1)(b)(vi) |
| 6. Continuing the business | 3.4, 4.5 | pp. 13, 22-24 | 11(2)(a) | 26(2), 26(3) |
| 7. Recovery sequence | 4.3.1, 4.3.2 | - | 11(3), 12(1) | 26(1)(b), 26(1)(e) |
| 8. Return to normal | 4.4 | pp. 13-15 | 12(7), 13(2) | 26(1)(a), 26(1)(f) |
| 9. Third parties | 3.6, 4.5 | - | 11(4) | 25(2)(b), 26(4) |
| 10. Exercises and maintenance | 3.5, 3.6 | pp. 33-35 | 11(6), 13(6) | 25 |
| 11. Known gaps | 4.4 | p. 34 | 13(3) | 25(5) |
| 12. Approval and version history | 3.6 | pp. 34-35 | 11(6) | 24(1)(b)(iv) |

## What the sources say about using the plan

- **People should be able to work without the document.** NIST 3.5.2 says staff should be trained to carry out their recovery roles without the plan in hand, because copies may be unavailable in the first few hours.
- **Test whether people can be reached.** NIST 3.5.1 gives timing a call tree as an example of a test. FEMA (p. 33) lists alert and notification systems among the things to test. The [activation exercise template](../templates/activation-exercise-template.md) does this.
- **Contact lists go out of date first.** NIST 3.6 says they need more frequent review than the rest of the plan.
- **Plan for the person who does not answer.** NIST 3.4.6 says team leaders should have a designated alternate, and 4.2.2 says the plan should state what happens when someone cannot be contacted.
- **Test the people as well as the systems.** DORA RTS 25(2)(e) requires testing to verify that staff can respond, along with third-party providers and systems.

## Where this template differs

- NIST 4.2.2 and 4.5 put contact details and detailed recovery procedures in the plan's appendices. This template links to the on-call tool and the teams' own procedures, so there is one copy to keep current. If you do the same, keep an offline copy of both for an outage that takes those tools down.
- NIST and DORA RTS 26 cover technology recovery. This template also covers the business function, which is closer to the FEMA circular.

## Using this map

- Add a column for any other rule your organization answers to, such as a national regulator, a customer contract, or a licensed standard. US financial institutions should add the FFIEC [Business Continuity Management booklet](https://ithandbook.ffiec.gov/it-booklets/business-continuity-management), which is free but not mapped here.
- Check the editions at each annual plan review.
