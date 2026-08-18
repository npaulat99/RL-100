# RL-100 — EmbedRisk Demo Project

This folder is a **demo project** for [EmbedRisk](https://embedrisk.io), a webapp that guides teams through a **Threat and Risk Assessment (TRA)** for embedded / industrial products, with AI assistance built into every step.

It exists to show two things:

1. **What a project structured with EmbedRisk looks like** — the folder layout, the artifacts produced at each TRA step, and how they connect (traceability from assumptions all the way to countermeasures and defects).
2. **What the result of the AI-assisted workflow can look like** — starting from a handful of loose, informal engineering notes (`docs/`) and letting the AI assistant propose and help build the structured TRA content (`01-project-description/` … `09-defects/`).

> ⚠️ **Not a reference TRA.** RL-100 is a fictitious radar level sensor. The assessment here is intentionally an early, incomplete snapshot (concept phase, several open questions) — it is meant to be a realistic *example*, not a claim of a complete or "correct" security assessment. Don't reuse the threats/countermeasures as-is for a real product.

## The story behind this project

RL-100 is a compact radar level sensor for continuous level measurement in tanks and silos (chemical, food & beverage, water/wastewater, pharma, tank farms). The project is still in the **concept and architecture phase**: the MCU is only a candidate, secure boot/key storage/logging retention are all still open, and the team wants to run a TRA workshop *before* those decisions are locked in.

The starting point for this demo is exactly what a real project usually has lying around before anyone opens a TRA tool: a Lastenheft, a Pflichtenheft draft, some UX notes, a rough architecture sketch, and a list of open security questions. See [docs/](docs/):

| File | Content |
|---|---|
| [docs/project-context.md](docs/project-context.md) | Short project summary / current phase |
| [docs/lastenheft.md](docs/lastenheft.md) | Customer requirements (functional, environmental, security expectations) |
| [docs/pflichtenheft.md](docs/pflichtenheft.md) | Engineering draft: components, interfaces, planned software functions |
| [docs/system-architecture.md](docs/system-architecture.md) | Preliminary block diagram and hardware decisions |
| [docs/hardware-decisions.md](docs/hardware-decisions.md) | Approved/open hardware decisions and engineering-identified risks |
| [docs/use-cases.md](docs/use-cases.md) | Informal use case descriptions with open questions inline |
| [docs/ux-notes.md](docs/ux-notes.md) | HMI, engineering interface, user roles |
| [docs/open-security-questions.md](docs/open-security-questions.md) | Unresolved topics flagged for the TRA workshop |

Using EmbedRisk's AI assistant, these notes were turned step by step into the structured TRA data found in the numbered folders below — the assistant reads the notes, drafts assets/threats/requirements/etc., and a human reviews and adjusts them.

## Project structure

EmbedRisk organizes a TRA into a fixed sequence of steps, each with its own folder and JSON file. RL-100 follows that structure end to end:

| Step | Folder | Purpose |
|---|---|---|
| 1 | [01-project-description/](01-project-description/) | Project/device metadata, scope, security level target, intended & foreseeable use |
| 2 | [02-assumptions/](02-assumptions/) | Assumptions and attacker profiles |
| 3 | [03-system-assets/](03-system-assets/) | Device, components, interfaces, trust boundaries, data assets |
| 4 | [04-dfd/](04-dfd/) | Data flow diagram tying assets/interfaces/trust boundaries together |
| 5 | [04b-use-cases/](04b-use-cases/) | Formalized use cases |
| 6 | [05-requirements/](05-requirements/) | Security requirements derived from customer needs and threats |
| 7 | [06-threats/](06-threats/) | Identified threats (STRIDE-style), one entry per threat |
| 8 | [07-attack-trees/](07-attack-trees/) | Attack trees for selected high-value threats |
| 9 | [08-countermeasures/](08-countermeasures/) | Countermeasures mitigating threats/requirements |
| 10 | [09-defects/](09-defects/) | Known defects/residual issues (empty in this snapshot) |

Each JSON file is the underlying data model behind the EmbedRisk UI for that step — the app renders these as tables, diagrams, and forms.

### Versioning

[10-tra-versions/](10-tra-versions/) contains **immutable snapshots** of the TRA at specific points in time. [10-tra-versions/v1.0/](10-tra-versions/v1.0/) is the initial assessment ("v1.0", assessed 2026-08-17), a full copy of steps 1–10 as they stood at that moment. The current, editable data is what's in the top-level numbered folders; [01-project-description/change-tracker.json](01-project-description/change-tracker.json) records what changed between versions and why.

### Report

[report/](report/) contains the generated, shareable output of the assessment:

- [report/index.html](report/index.html) — a self-contained HTML report (scope, assets, DFD, threats, requirements, countermeasures, defects)
- [report/traceability.csv](report/traceability.csv) / [report/traceability.json](report/traceability.json) — traceability matrix linking requirements ↔ threats ↔ countermeasures
- [report/sbom.cdx.json](report/sbom.cdx.json) — CycloneDX SBOM for the assessed system

## What the assessment currently contains

As a rough sense of scale for this example (v1.0 snapshot):

- 19 assumptions + 6 attacker profiles
- 1 device, 7 components, 7 interfaces, 2 trust boundaries, 14 data assets
- 1 formalized use case (with several more sketched only in `docs/use-cases.md`)
- 14 security requirements
- 22 threats
- 2 attack trees
- 14 countermeasures
- 0 defects logged yet

Target security level: **SL-C 2**. Status: **draft** — several hardware and firmware decisions (secure boot, key storage, logging retention, Ethernet PHY) are still open, which is reflected directly in the threats and open questions rather than papered over.

## How to use this demo

- Read `docs/` first to see the "before" state — the kind of unstructured input a project usually starts with.
- Walk through steps `01-project-description/` → `09-defects/` to see the "after" state — the structured TRA an AI-assisted EmbedRisk workflow produces from those notes.
- Open [report/index.html](report/index.html) in a browser for the consolidated view.
- Compare `01-project-description/change-tracker.json` and `10-tra-versions/v1.0/` to see how EmbedRisk tracks changes and versions an assessment over time.
