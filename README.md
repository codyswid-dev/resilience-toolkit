# Resilience Toolkit

Tools for the analysis work behind resilience and GRC programs: tiering services by impact, checking a dependency map for recovery gaps, checking a unified control set against SOC 2, ISO 27001 and NIST 800-53 and the evidence behind it, and drafting BIAs, continuity plans, DR test plans and audit evidence requests with Claude Code.

All data in this repository is synthetic. The sample is a fictional online retailer with 17 services and 14 controls.

## Contents

| Path | What it is |
|---|---|
| [`tiering/`](tiering/) | Python script that assigns recovery tiers, propagates them through dependencies, and reports gaps. Standard library only. |
| [`controls/`](controls/) | Python script that checks a unified control set against framework requirements and the evidence behind each control, and lists what each owner needs to produce. Standard library only. |
| [`.claude/skills/bia-draft/`](.claude/skills/bia-draft/SKILL.md) | Claude Code skill that drafts a Business Impact Analysis for one service from the inventory and tiering output. |
| [`.claude/skills/dr-test-plan/`](.claude/skills/dr-test-plan/SKILL.md) | Claude Code skill that drafts a DR test plan, with the recovery sequence taken from the dependency map. |
| [`.claude/skills/continuity-plan/`](.claude/skills/continuity-plan/SKILL.md) | Claude Code skill that drafts a continuity plan for one business function from the inventory, dependency map, and on-call data. |
| [`.claude/skills/audit-readiness/`](.claude/skills/audit-readiness/SKILL.md) | Claude Code skill that assesses audit readiness as of the fieldwork date and drafts evidence requests per control owner. |
| [`templates/`](templates/) | BIA, continuity plan, activation exercise, DR test plan, and chaos experiment templates in Markdown. |
| [`reference/`](reference/) | [Authority sources](reference/authority-sources.md): each continuity plan section mapped to free official sources: NIST SP 800-34, the FEMA Continuity Guidance Circular, and DORA. |
| [`sample/`](sample/) | Synthetic service inventory, dependency map, on-call list, plan owner input, and control set with mappings and evidence. |
| [`examples/`](examples/) | Output from the sample: [tiering report](examples/tiering-report.md), [control evidence report](examples/control-evidence-report.md), a [drafted BIA](examples/bia-orders.md), and a [drafted continuity plan](examples/continuity-plan-checkout.md). |

## Why dependency analysis matters

A service's recovery target is only achievable if everything it depends on recovers first. Inventories usually set RTOs one service at a time, so the gaps show up only when the dependencies are put side by side. In the sample data:

- **Checkout** targets a 1-hour RTO but depends on Inventory and Product Catalog, which target 8 hours.
- **Product Catalog** is rated Tier 2 on its own impact, but Checkout cannot run without it, so it is effectively Tier 1 and its 8-hour RTO misses the Tier 1 standard.
- **Secrets Manager** and **Feature Flags** depend on each other. In a full recovery, neither can start first without a manual bootstrap step.
- **DNS**, **Message Bus**, and **Secrets Manager** each have four or more services that cannot run without them.

The tiering script finds these automatically. See the [full report](examples/tiering-report.md).

## Quick start

Requires Python 3.10 or later.

```bash
git clone https://github.com/codyswid-dev/resilience-toolkit.git
cd resilience-toolkit
python -m tiering.tier sample/services.csv sample/dependencies.csv
```

Options:

```bash
# Write the report and a CSV of final tiers
python -m tiering.tier sample/services.csv sample/dependencies.csv \
  --report out/report.md --tiers-csv out/tiers.csv

# Exit non-zero if any high-severity finding exists (for a CI gate on the service catalog)
python -m tiering.tier services.csv dependencies.csv --fail-on high
```

Run the tests:

```bash
pip install -r requirements-dev.txt
python -m pytest
```

## How tiering works

**Input.** `services.csv` holds one row per service with four impact ratings (financial, customer, regulatory, operational, each 1 to 5), maximum tolerable period of disruption (MTPD), and target RTO and RPO. `dependencies.csv` lists each dependency as hard (the service cannot run without it) or soft (the service degrades but runs).

**Base tier.** A service gets the first tier whose threshold it meets on either its highest impact rating or its MTPD:

| Tier | Highest impact | or MTPD | Maximum RTO |
|---|---|---|---|
| 1 | 5 | 4h or less | 4h |
| 2 | 4 | 24h or less | 24h |
| 3 | 3 | 72h or less | 72h |
| 4 | any | any | 168h |

The thresholds are constants at the top of [`tier.py`](tiering/tier.py) and should be set to match an organization's own standard.

**Propagation.** If a service has a hard dependency, the dependency's tier is raised to match. This repeats until nothing changes, so it carries through chains of dependencies. Soft dependencies do not propagate.

**Findings.**

| Finding | Severity | Meaning |
|---|---|---|
| RTO inversion | High | A hard dependency has a longer RTO than the service that needs it. |
| RTO exceeds tier standard | High (Tier 1–2), Medium | The service's RTO is longer than its final tier allows. |
| RTO exceeds MTPD | High | The recovery target is longer than the business can tolerate. |
| Dependency cycle | High | Services depend on each other, so neither can be recovered first. |
| Concentration risk | Medium | Four or more services hard-depend on this one. |
| Missing RPO | Medium | A Tier 1 or 2 service has no RPO target. |
| Unknown service ID | Medium | The dependency map references a service not in the inventory. |

**Recovery order.** The report groups services into recovery waves. Each wave depends only on services in earlier waves. Services in a cycle are placed in the same wave.

**Dependency map.** The report includes a Mermaid diagram, which GitHub renders directly.

## Control evidence checker

A unified control library exists so a control is tested once and that one test counts for every framework it maps to. The weak point is the evidence: a quarterly access review that slipped a quarter quietly leaves requirements in three frameworks unsupported, and nobody sees it until fieldwork.

```bash
python -m controls.check sample/controls --as-of 2026-11-15
```

**Input.** Four CSV files in one directory: `controls.csv` (owner, test frequency, automated or manual), `requirements.csv` (the framework requirements in scope), `mappings.csv` (control to requirement, many to many), and `evidence.csv` (control, date collected, pass or fail, reference).

**Control status.** Each control's latest evidence is compared with its test frequency (continuous 7 days, weekly 10, monthly 35, quarterly 100, semiannual 190, annual 380, each including grace). A control is Current, Due soon, Stale, Failing, or Missing evidence. The windows are constants at the top of [`check.py`](controls/check.py).

**Requirement status.** A requirement is Met if at least one mapped control has current, passing evidence; At risk if it has mapped controls but none qualify; and a Gap if nothing maps to it.

**Findings.**

| Finding | Severity | Meaning |
|---|---|---|
| Unmapped requirement | High | An in-scope requirement has no control. |
| Requirement at risk | High | Mapped controls exist, but none has current passing evidence. |
| Failed test | High | The control's latest test failed. Needs an issue, remediation, and a retest. |
| Missing evidence | High | No evidence on file for the control. |
| Requirement lapsing | Medium | The requirement is met only by evidence that expires soon. |
| Stale evidence | Medium | The latest evidence is older than the test frequency allows. |
| No owner | Medium | Nobody is accountable for testing the control. |
| Unknown control ID | Medium | A mapping or evidence row names a control that is not in the set. |
| Evidence due soon | Low | Evidence expires within a quarter of its window (at most 30 days). |
| Unmapped control | Low | The control supports no in-scope requirement. Map it or stop testing it. |
| Out-of-scope mapping | Low | The control maps to a requirement that is not in scope. |

**Output.** Coverage by framework, findings, unmet requirements, controls sorted by how many requirements depend on them, and an evidence request list grouped by owner. `--status-csv` writes per-requirement status for a dashboard or GRC tool import, and `--fail-on high` returns a non-zero exit code for a CI gate. See the [sample report](examples/control-evidence-report.md).

**Your own data.** Most GRC platforms (ServiceNow GRC, Archer, and similar) and spreadsheet control libraries can export controls, framework mappings, and evidence or attestation records in roughly this shape. The framework requirement titles in the sample are short paraphrases. Use the official text from your licensed copy of each framework.

## Continuity plans

As a document, a continuity plan is mostly for auditors and regulators. The `continuity-plan` skill drafts it from the service inventory, dependency map, on-call data, and a page of [answers from the plan owner](sample/continuity-inputs.md), so it can be regenerated when the data changes and reviewed like code. A person still sets the activation criteria and workarounds, and approves the plan.

The time saved goes into exercises. The [activation exercise template](templates/activation-exercise-template.md) records who was alerted, who answered, and how fast, then sends corrections back to the source data.

In the sample, drafting the plan for online sales shows that the DNS team has no alternate on record, the call-out has never been exercised, one person is the alternate for two teams that must recover together, and five services Checkout depends on have recovery targets longer than the business can tolerate. See the [drafted plan](examples/continuity-plan-checkout.md) and the [authority sources](reference/authority-sources.md) behind each section.

## Claude Code skills

The skills in `.claude/skills/` load automatically when Claude Code runs in this repository. Example prompts:

- "Draft a BIA for the orders service."
- "Draft a continuity plan for checkout."
- "Plan a tabletop DR test for all Tier 1 services."
- "Plan a DR test for loss of the message bus."
- "Are we ready for the SOC 2 audit starting December 1? Draft the evidence requests."

Each skill runs the relevant script first (tiering, or the control evidence checker), so drafts use current data and findings. The skills fill in what the data supports and mark everything else for the service or control owner to confirm. They do not invent impact ratings, RTOs, contacts, vendor SLAs, runbook steps, or evidence. [`examples/bia-orders.md`](examples/bia-orders.md) and [`examples/continuity-plan-checkout.md`](examples/continuity-plan-checkout.md) show the output for one service.

## Using your own data

Export your service catalog and dependency data to the CSV formats in `sample/`. For continuity plans, add an export from your on-call tool, and keep real contact data out of public repositories. Common sources are a CMDB, a service catalog such as Backstage, or the output of a dependency discovery tool. The `notes` and `business_function` columns are optional and are not used in calculations.

## Author

Cody Swidler. I lead business continuity, disaster recovery, crisis management, and GRC programs, and I build AI-assisted tooling for that work with Claude Code. [LinkedIn](https://www.linkedin.com/in/codyswidler)

## License

[MIT](LICENSE)
