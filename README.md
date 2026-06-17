# ASU PRIG Automation

> **Showcase repository** — documentation only. Source code is not published due to project confidentiality.

---

# Project Overview

RPA automation for operational railway planning software.

Production desktop automation system for ARM Naryadchik (АРМ Нарядчика) — the dispatcher workstation application used in railway operations. Automates synchronization of train schedules, routes, crew shifts and operational data between Excel planning files and a legacy railway desktop system that provides no API access.

---

## Business Problem

Railway operational planning at the dispatcher workstation (ARM Naryadchika) relied on a legacy desktop application with no API, no export/import interfaces, and no integration capabilities. Planning data lived in Excel files. Transferring this data into the operational system required manual UI operations by dispatch staff:

- Train schedules entered manually into ARM Naryadchika
- Routes and crew shifts copied field by field from Excel planning files
- Operational data synchronized manually between planning documents and the production system
- High risk of human error in time-critical railway operations
- No programmatic access to the legacy desktop application

The operations team needed automation that bridges Excel planning workflows and the legacy system — without API access, without modifying the production application.

---

## Solution

Desktop RPA automation using AutoIt and Windows UI Automation:

1. Read planning data from Excel files (schedules, routes, crew shifts, operational data)
2. Automate UI interaction with ARM Naryadchika via Windows UI Automation
3. Enter synchronized data into the legacy desktop application programmatically
4. Run as repeatable automation scripts on dispatcher workstations

No API. No modifications to the legacy system. Full UI-level automation of the production railway planning application.

**Scale:** synchronizes train schedules, routes, crew shifts and operational data

---

## Architecture

```mermaid
flowchart LR
    XLS["Excel Planning Files<br/>schedules · routes · crew · operational data"] --> BOT["AutoIt Scripts<br/>+ Windows UI Automation"]
    BOT --> ARM["ARM Naryadchika<br/>legacy desktop app · no API"]
```

**Data synchronized:**

| Data type | Source | Target |
|---|---|---|
| Train schedules | Excel planning files | ARM Naryadchika |
| Routes | Excel planning files | ARM Naryadchika |
| Crew shifts | Excel planning files | ARM Naryadchika |
| Operational data | Excel planning files | ARM Naryadchika |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Automation | AutoIt |
| UI interaction | Windows UI Automation |
| Data source | Excel |
| Target system | ARM Naryadchika (legacy desktop app) |
| Platform | Windows Desktop |

---

## Challenges

| Challenge | Approach |
|---|---|
| **Legacy system without API** | Full UI Automation via AutoIt — no API required |
| **Excel-to-desktop data sync** | Read Excel planning files, map fields to UI controls |
| **Complex dispatcher UI** | AutoIt scripts tuned to ARM Naryadchika control structure |
| **Operational data accuracy** | Field-level mapping from Excel to application forms |
| **Production system stability** | Non-invasive automation — no changes to legacy application |
| **Repeatable planning workflows** | Scriptable automation for recurring schedule/route/crew updates |

---

## Results

- Automated synchronization of train schedules, routes, crew shifts and operational data between Excel planning files and ARM Naryadchika
- Legacy railway desktop system integrated into planning workflow without API access
- Reduced manual data entry for dispatch operators
- Repeatable automation for recurring operational planning tasks

---

## Key Features

- AutoIt automation scripts for ARM Naryadchika
- Windows UI Automation for legacy desktop application interaction
- Excel planning file integration (schedules, routes, crew shifts, operational data)
- No API required — full UI-level automation
- Non-invasive — legacy production system unchanged
- Repeatable scripts for operational planning workflows
- Target: ARM Naryadchika dispatcher workstation in railway operations

---

## Contact

[@vladimirr124](https://t.me/vladimirr124)

**Tags:** `autoit` · `rpa` · `ui-automation` · `excel` · `windows` · `railway` · `legacy-integration` · `enterprise`
