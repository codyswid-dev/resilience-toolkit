# Continuity Plan: {Business function}

| Field | Value |
|---|---|
| Plan ID | {BCP-YYYY-NN} |
| Lead service | {id, tier} |
| Plan owner | {name, team} |
| Version / date | {version} / {YYYY-MM-DD} |
| Data sources | {service inventory, dependency map, on-call export, with the date of each} |
| Reviewed and approved by | {name, role, date} |
| Next review due | {date; at least annually or on material change} |

Technical recovery procedures stay in the tools the recovery teams work in. This plan links to them. Keep an offline copy of the linked procedures and contacts. The authority documents behind each section are in [`reference/authority-sources.md`](../reference/authority-sources.md).

## 1. Scope and objectives

{One or two sentences: the business function this plan keeps running, and who depends on it.}

| Metric | Value | Basis |
|---|---|---|
| Maximum tolerable period of disruption (MTPD) | {hours} | |
| Recovery time objective (RTO) | {hours} | |
| Recovery point objective (RPO) | {minutes} | |
| Minimum service level during disruption | {e.g. 50% capacity} | |

**Services in scope:** {lead service and every service it cannot run without}

**Out of scope:** {and why}

## 2. Activation

| Item | Detail |
|---|---|
| Activate when | {measurable criteria, e.g. outage expected to exceed N minutes} |
| Who can activate | {one role, and its alternate} |
| Outage assessment | {what must be known in the first N minutes: cause if known, services affected, expected duration} |
| Deactivate when | {criteria; see section 8} |

## 3. Roles and contacts

Generated from the on-call data. Correct the source, not this table.

| Team | Role | Services | Primary | Alternate | Last verified |
|---|---|---|---|---|---|
| Incident Response | Incident commander | all | | | |
| Incident Response | Communications lead | all | | | |
| | | | | | |

## 4. Notification and escalation

| Step | Who is alerted | Channel | Acknowledge within | If no answer |
|---|---|---|---|---|
| 1 | Incident commander | {on-call tool} | {minutes} | Alternate |
| 2 | Recovery teams for the affected services | {on-call tool} | {minutes} | Alternate, then {role} |
| 3 | Communications lead | {on-call tool} | {minutes} | Alternate |

**Backup channel** if the primary alerting or chat tool is part of the outage: {channel, and where people find it}

## 5. Communications

| Audience | What they need | Sender | Timing |
|---|---|---|---|
| Employees | | | |
| Customers | | | |
| Executives | | | |
| Regulators | {reporting duty and deadline, confirmed by legal or compliance} | | |
| Vendors and partners | | | |

## 6. Continuing the business

How the function keeps running at its minimum service level, by what has been lost. This covers all hazards: the cause changes, but the loss falls into one of these rows.

| Loss of | Workaround or alternate arrangement | How long it can be sustained | Who runs it |
|---|---|---|---|
| Technology | | | |
| People | | | |
| Workplace | | | |
| Third party | | | |

## 7. Recovery sequence

Use the recovery waves from the tiering report. A service starts only after its hard dependencies pass health checks.

| Wave | Service | Owner | RTO | Procedure |
|---|---|---|---|---|
| 1 | | | | {link} |
| 2 | | | | |

## 8. Return to normal

- **Confirm recovery:** {health checks, data reconciliation, business validation, and who signs off}
- **Clear the backlog:** {orders, tickets or transactions captured by workaround}
- **Move back:** {return from alternate site, region or manual process}
- **Deactivate:** {who declares the end, and who is told}
- **Review:** {date of the post-incident review and its owner}

## 9. Third parties

| Vendor / product | Supports | Contact route | Contractual recovery commitment | Alternate |
|---|---|---|---|---|
| | | | | |

## 10. Exercises and maintenance

| Activity | Frequency | Last done | Result |
|---|---|---|---|
| Activation exercise ([template](activation-exercise-template.md)) | | | |
| DR test ([template](dr-test-plan-template.md)) | | | |
| Contact data verified | | | |
| Plan regenerated from current data | | | |

## 11. Known gaps

| Gap | Effect on this plan | Action | Owner | Due |
|---|---|---|---|---|
| | | | | |

## 12. Approval and version history

| Role | Name | Date |
|---|---|---|
| Plan owner | | |
| Business process owner | | |
| Resilience program | | |

Changes are tracked in version control. Record the approved commit or tag here: {commit or tag}
