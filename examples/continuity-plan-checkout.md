# Continuity Plan: Online Sales

> **Example output.** Drafted with the `continuity-plan` skill from the synthetic data in `sample/`, including the [plan owner's input](../sample/continuity-inputs.md). All names, vendors and values are fictional.

**This plan cannot meet its objective on current targets.** Online sales can tolerate 2 hours of disruption. Five services that Checkout cannot run without have longer recovery targets: Feature Flags (24h), Product Catalog (8h), Inventory (8h), Order Database (6h) and Order Service (4h). See section 11.

**Draft status.** Fields still open: approval (header and section 12); regulator reporting, waiting for legal (section 5); procedure links (section 7); hosting provider's recovery commitment (section 9); action owners and dates (section 11).

| Field | Value |
|---|---|
| Plan ID | BCP-2026-01 |
| Lead service | checkout, Tier 1 |
| Plan owner | Elena Duarte, Commerce Eng |
| Version / date | 0.1 draft / 2026-12-23 |
| Data sources | Service inventory and dependency map 2026-12-15, on-call list 2026-12-21, owner input 2026-12-18 |
| Reviewed and approved by | [pending] |
| Next review due | 2027-06-30 |

Technical recovery procedures stay in the tools the recovery teams work in. This plan links to them. Keep an offline copy of the linked procedures and contacts. The authority documents behind each section are in [`reference/authority-sources.md`](../reference/authority-sources.md).

## 1. Scope and objectives

This plan keeps online sales running. Checkout is the point where customers complete a purchase, and it cannot run without 11 other services.

| Metric | Value | Basis |
|---|---|---|
| Maximum tolerable period of disruption (MTPD) | 2 hours | Service inventory |
| Recovery time objective (RTO) | 1 hour | Service inventory |
| Recovery point objective (RPO) | 5 minutes | Service inventory |
| Minimum service level during disruption | Accept orders at 50% of normal volume, with payment taken within 24 hours | Owner input |

**Services in scope:** checkout, payments-gw, orders, inventory, catalog, identity, customer-db, order-db, message-bus, secrets, feature-flags, dns

**Out of scope:** search. It is a soft dependency, so Checkout runs without it.

## 2. Activation

| Item | Detail |
|---|---|
| Activate when | Checkout success rate stays below 50% for 10 minutes, or any in-scope service is expected to be down for more than 30 minutes |
| Who can activate | Incident commander, or alternate |
| Outage assessment | Within 15 minutes: which services are down, whether customers can pay, whether order data is safe, expected duration |
| Deactivate when | Checkout success rate is back to normal for 60 minutes and the order backlog is reconciled |

## 3. Roles and contacts

Generated from the on-call data. Correct the source, not this table. Phone numbers and email addresses stay in the source system.

| Team | Role | Services | Primary | Alternate | Last verified |
|---|---|---|---|---|---|
| Incident Response | Incident commander | all | Dana Whitfield | Marcus Oyelaran | 2026-12-01 |
| Incident Response | Communications lead | all | Priya Raman | Tom Becker | 2026-12-01 |
| Commerce Eng | Service recovery | checkout, orders, catalog | Elena Duarte | Kofi Mensah | 2026-11-16 |
| Payments Eng | Service recovery | payments-gw | Hannah Lindqvist | Rafael Ortiz | 2026-11-30 |
| Supply Chain Eng | Service recovery | inventory | Mei Tanaka | Joel Freeman | 2026-10-19 |
| Platform Eng | Service recovery | identity, message-bus, feature-flags | Aisha Karim | Ben Sorensen | 2026-12-07 |
| Security Eng | Service recovery | secrets | Lucia Ferrante | Ben Sorensen | 2026-12-07 |
| Data Platform | Service recovery | customer-db, order-db | Omar Haddad | Grace Kimball | 2026-11-09; alternate **2026-06-10** |
| Network Eng | Service recovery | dns | Victor Nowak | **[none on record]** | 2026-11-23 |

## 4. Notification and escalation

| Step | Who is alerted | Channel | Acknowledge within | If no answer |
|---|---|---|---|---|
| 1 | Incident commander | On-call paging tool, then phone | 5 minutes | Alternate |
| 2 | Recovery teams for the affected services | On-call paging tool, then phone | 10 minutes | Alternate, then incident commander |
| 3 | Communications lead | On-call paging tool, then phone | 15 minutes | Alternate |

**Backup channel** if the primary alerting or chat tool is part of the outage: standing conference bridge, number printed on the on-call card

## 5. Communications

| Audience | What they need | Sender | Timing |
|---|---|---|---|
| Employees | Status, and what to tell customers | Communications lead | Within 30 minutes of activation, then hourly |
| Customers | Status page notice, then email to customers with affected orders | Communications lead | Within 30 minutes of activation |
| Executives | Impact, expected duration, decisions needed | Incident commander | Within 30 minutes of activation, then hourly |
| Regulators | [waiting for legal to confirm] | | |
| Vendors and partners | Expected order delay, to the payment processor and warehouse operator | Payments Eng, Supply Chain Eng | Within 60 minutes of activation |

## 6. Continuing the business

How the function keeps running at its minimum service level, by what has been lost. This covers all hazards: the cause changes, but the loss falls into one of these rows.

| Loss of | Workaround or alternate arrangement | How long it can be sustained | Who runs it |
|---|---|---|---|
| Technology | Switch the storefront to "reserve now, pay later" and queue orders for processing | 4 hours | Commerce Eng |
| People | Alternates take over from the on-call list; Support Ops covers customer contact | 3 days | Incident commander |
| Workplace | All recovery teams work remotely | No limit | Team leads |
| Third party | If the payment processor is down, use the same "reserve now, pay later" queue | 4 hours | Payments Eng |

## 7. Recovery sequence

From the recovery waves in the [tiering report](tiering-report.md). A service starts only after its hard dependencies pass health checks.

| Wave | Service | Owner | RTO | Procedure |
|---|---|---|---|---|
| 1 | dns | Network Eng | 1h | [link] |
| 1 | secrets (cycle with feature-flags) | Security Eng | 1h | [link] |
| 1 | feature-flags (cycle with secrets) | Platform Eng | 24h | [link] |
| 1 | customer-db | Data Platform | 2h | [link] |
| 1 | order-db | Data Platform | 6h | [link] |
| 2 | payments-gw | Payments Eng | 1h | [link] |
| 2 | identity | Platform Eng | 2h | [link] |
| 2 | message-bus | Platform Eng | 2h | [link] |
| 2 | catalog | Commerce Eng | 8h | [link] |
| 3 | inventory | Supply Chain Eng | 8h | [link] |
| 4 | orders | Commerce Eng | 4h | [link] |
| 5 | checkout | Commerce Eng | 1h | [link] |

## 8. Return to normal

- **Confirm recovery:** health checks pass, order and payment totals reconcile, and Commerce Eng places a test order. Signed off by the plan owner.
- **Clear the backlog:** process queued orders oldest first, then contact customers whose payment fails.
- **Move back:** turn off "reserve now, pay later" after 60 minutes of normal checkout.
- **Deactivate:** the incident commander declares the end and tells everyone alerted in section 4.
- **Review:** within 5 business days, run by the plan owner.

## 9. Third parties

| Vendor / product | Supports | Contact route | Contractual recovery commitment | Alternate |
|---|---|---|---|---|
| Card processor | payments-gw | 24-hour support line in the vendor record | 4 hours | None |
| Cloud hosting provider | all services | Support console, priority case | [owner to confirm] | Second region, not tested for this function |

## 10. Exercises and maintenance

| Activity | Frequency | Last done | Result |
|---|---|---|---|
| Activation exercise ([template](../templates/activation-exercise-template.md)) | Quarterly | **Never** | |
| DR test ([template](../templates/dr-test-plan-template.md)) | Annually | 2026-05-14 | order-db restore only, passed in 5.5 hours |
| Contact data verified | Quarterly | See section 3 | One contact overdue |
| Plan regenerated from current data | Monthly, and after any change to an in-scope service | 2026-12-23 | First draft |

## 11. Known gaps

| Gap | Effect on this plan | Action | Owner | Due |
|---|---|---|---|---|
| Network Eng has no alternate for dns | If one person does not answer, nobody is on record to recover DNS, and payments-gw, identity, catalog and message-bus all wait for it | Name an alternate in the on-call tool | | |
| Ben Sorensen is the alternate for both Platform Eng and Security Eng | secrets and feature-flags depend on each other and recover together, so one person could be covering both sides | Name a different alternate for one team | | |
| Data Platform alternate last verified 2026-06-10, 196 days before this draft | The contact record may be wrong | Verify the contact, or replace it | | |
| The activation exercise has never been run | Nobody knows whether these people can be reached in the times set in section 4 | Run one, outside business hours, before approving this plan | | |
| The card processor commits to 4 hours; payments-gw targets 1h | The vendor can meet its contract while this plan misses its target | Negotiate the commitment, or add a second processor | | |
| The technology workaround lasts 4 hours; catalog and inventory target 8h, order-db 6h and feature-flags 24h | The workaround can run out before those services are back | Shorten the targets below, or extend the workaround | | |
| It is not confirmed that the "reserve now, pay later" queue works when identity or dns is down | The workaround could fail in the same outage | Test it with each service unavailable | | |
| The last order-db restore took 5.5 hours; orders targets 4h | The restore met the order-db target (6h) but not the target of the service that needs it | Use the measured time when resolving the inversion rows below | | |
| The second hosting region has not been tested for this function | Failover may not work when needed | Include it in the next DR test | | |
| secrets and feature-flags depend on each other; feature-flags targets 24h and secrets 1h | Neither can start first in a full recovery, and payments-gw, identity and orders need secrets | Document and test a manual bootstrap procedure, or break the cycle. Align the two RTOs | | |
| RTO inversions: checkout targets 1h but needs orders (4h), identity (2h), catalog (8h) and inventory (8h) | Checkout cannot recover within its RTO | Agree shared targets with the owning teams, or raise the checkout RTO with business sign-off | | |
| RTO inversions: orders targets 4h but needs order-db (6h) and inventory (8h) | Orders cannot recover within its RTO | Shorten the order-db and inventory targets, or raise the orders RTO | | |
| catalog, inventory, order-db and feature-flags miss the 4h Tier 1 standard | Targets are too long for services Checkout cannot run without | Resolve with the two inversion rows above | | |
| dns, message-bus and secrets each have 4 services that cannot run without them | One failure affects several services in this plan | Confirm redundancy, and include all three in the next DR test | | |
| dns and feature-flags have no RPO target | Acceptable data loss is undefined | Set an RPO | | |

## 12. Approval and version history

| Role | Name | Date |
|---|---|---|
| Plan owner | | |
| Business process owner | | |
| Resilience program | | |

Changes are tracked in version control. Record the approved commit or tag here: [pending]
