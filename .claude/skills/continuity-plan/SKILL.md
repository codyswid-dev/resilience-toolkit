---
name: continuity-plan
description: Draft a continuity plan for one business function from the service inventory, dependency map, on-call data, and plan owner input. Use when asked to draft, generate, or refresh a business continuity plan, or to check whether a plan's contacts and recovery sequence are current.
---

# Draft a continuity plan

Produce a first-draft continuity plan using `templates/continuity-plan-template.md`. The plan owner reviews and approves it. It is not an approved plan.

## Inputs

1. The lead service ID for the business function. If the user did not give one, list the IDs in the services CSV and ask.
2. The services CSV, dependencies CSV, and on-call CSV (defaults `sample/services.csv`, `sample/dependencies.csv`, `sample/on-call.csv`).
3. The plan date. Use today unless the user gives one.
4. The plan owner's input: activation criteria, communications, workarounds, return to normal, third parties, exercise dates. `sample/continuity-inputs.md` shows the format. If there is none, draft from the CSVs and leave those parts open.
5. Any other notes the user provides: vendor contracts, links to runbooks, an existing BIA.

## Steps

1. Run the tiering script so the draft uses current tiers and findings:
   ```
   python -m tiering.tier <services.csv> <dependencies.csv> --report out/tiering-report.md
   ```
2. Resolve scope: the lead service plus every service it reaches through hard dependencies, followed to the end of the chain. List soft dependencies as out of scope.
3. Match each in-scope service's `owner` to `team` in the on-call CSV. Check for:
   - a team with no on-call record
   - a role with no alternate
   - one person holding more than one role in this plan
   - a contact last verified more than 90 days before the plan date (use the user's standard if they give one)
4. Copy the template to `out/continuity-plan-<service-id>.md` and fill it in:
   - **Header and section 1:** from the inventory row. Record the date of each data source, or `[owner to confirm]` if unknown.
   - **Sections 2 and 4:** from the owner's input. If the criteria are missing, state the MTPD and RTO in the blank so the threshold is set against real numbers.
   - **Section 3:** one row per team and role, from the on-call CSV, with names and verification dates. Leave phone numbers and email addresses in the source system. Mark missing people `[none on record]`.
   - **Sections 5, 6, 8, 9 and 10:** only from the owner's input and the user's notes. Otherwise `[owner to complete]`. Where the owner said an answer is pending, say who it is waiting on.
   - **Section 7:** recovery waves from the tiering report, restricted to services in scope, renumbered if a wave is empty. Link procedures only if the user supplied them.
   - **Section 11:** contact gaps from step 3 first, then conflicts from step 5, then every tiering finding for a service in scope. Group findings with the same cause into one row.
5. Compare the owner's input with the recovery targets and record each conflict in section 11: a vendor commitment longer than the RTO of the service it supports, a workaround that runs out before the slowest in-scope RTO, a test result that missed a dependent service's RTO, or an exercise never done.
6. If any in-scope service has an RTO longer than the lead service's MTPD, say so at the top of the draft. The plan cannot meet its objective until that is resolved.
7. Add a "Draft status" note at the top listing the sections with fields still open.
8. Tell the user where the file is, how many people the plan depends on, and the top gaps. Suggest an activation exercise using `templates/activation-exercise-template.md`.

## Refreshing an existing plan

Regenerate sections 1, 3, 7 and 11 from current data. Keep everything a person wrote in the other sections. Summarize what changed so the reviewer can approve the difference.

## Rules

- Use only the data and what the user tells you. Never invent a contact, workaround, vendor commitment, activation threshold, or regulatory deadline.
- Never fix a contact in the plan. Report it so the source system is corrected.
- Real on-call data is personal information. Do not commit it to a public repository.
- Do not claim the plan complies with any standard. `reference/authority-sources.md` shows where each section comes from; compliance is for the owner and auditor to judge.
- Keep the template's section order and headings so plans are comparable.
- Write plainly. No marketing language.
