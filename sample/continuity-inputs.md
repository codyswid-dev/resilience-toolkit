# Owner Input: Online Sales

Fictional answers from the plan owner at the sample retailer, used by the `continuity-plan` skill for the parts of a plan that the CSV files cannot supply. Anything not answered here stays marked as open in the plan.

| Field | Value |
|---|---|
| Lead service | checkout |
| Answered by | Elena Duarte, Commerce Eng |
| Date | 2026-12-18 |

## Plan details

- Plan ID: BCP-2026-01
- Data exports: service inventory and dependency map 2026-12-15, on-call list 2026-12-21
- Next review due: 2027-06-30
- Minimum service level: accept orders at 50% of normal volume, with payment taken within 24 hours

## Activation

- Activate when: checkout success rate stays below 50% for 10 minutes, or any in-scope service is expected to be down for more than 30 minutes
- Who can activate: incident commander or alternate
- First 15 minutes, establish: which services are down, whether customers can pay, whether order data is safe, expected duration
- Deactivate when: checkout success rate is back to normal for 60 minutes and the order backlog is reconciled

## Notification

- Channel: on-call paging tool, then phone
- Acknowledge within: 5 minutes for the incident commander, 10 minutes for recovery teams, 15 minutes for the communications lead
- Backup channel: standing conference bridge, number printed on the on-call card

## Communications

- Employees: status and what to tell customers. Communications lead, within 30 minutes of activation, then hourly
- Customers: status page notice, then email to customers with affected orders. Communications lead, within 30 minutes of activation
- Executives: impact, expected duration, decisions needed. Incident commander, within 30 minutes of activation, then hourly
- Regulators: not answered. Waiting for legal to confirm
- Vendors and partners: payment processor and warehouse operator told of expected order delay. Payments Eng and Supply Chain Eng, within 60 minutes of activation

## Workarounds

- Technology: switch the storefront to "reserve now, pay later" and queue orders for processing. Up to 4 hours. Commerce Eng
- People: alternates take over from the on-call list; Support Ops covers customer contact. Up to 3 days. Incident commander
- Workplace: all recovery teams work remotely. No limit. Team leads
- Not confirmed: whether the "reserve now, pay later" queue works when identity or dns is down
- Third party: if the payment processor is down, use the same "reserve now, pay later" queue. Up to 4 hours. Payments Eng

## Return to normal

- Confirm recovery: health checks pass, order and payment totals reconcile, Commerce Eng places a test order. Signed off by the plan owner
- Clear the backlog: process queued orders oldest first, then contact customers whose payment fails
- Move back: turn off "reserve now, pay later" after 60 minutes of normal checkout
- Deactivate: incident commander declares the end and tells everyone alerted in section 4
- Review: within 5 business days, run by the plan owner

## Third parties

| Vendor / product | Supports | Contact route | Contractual recovery commitment | Alternate |
|---|---|---|---|---|
| Card processor | payments-gw | 24-hour support line in the vendor record | 4 hours | None |
| Cloud hosting provider | all services | Support console, priority case | Not answered | Second region, not tested for this function |

## Exercises

- Activation exercise: quarterly. Last done: never
- DR test: annually. Last done 2026-05-14, order-db restore only, passed in 5.5 hours
- Contact data verified: quarterly
- Plan regenerated: monthly, and after any change to an in-scope service
