---
mode: agent
description: Analyzes the entire Salesforce project folder and generates complete documentation — data dictionary, architecture diagrams, dependency maps, API reference, tech debt report, and developer onboarding guide.
---

# Reverse Engineer Project Documentation

Use this when you need to document an existing Salesforce codebase that has little or no documentation.

## Usage

```
Activate the Reverse Engineering Workflow for this project.

Scope: [Full project / specific folder: e.g., force-app/main/default/classes/]
Output format: [Markdown files / Single document / Both]
Focus areas: [e.g., "focus on API surface and tech debt"]
Target audience: [New developer onboarding / Technical architect / Business stakeholder]
```

## Agent Chain

```
Step 1:  Reverse Engineering Agent (18) → Full codebase scan and artifact generation
Step 2:  Documentation Agent (10)       → Polish and format all generated docs
Step 3:  PMD/Code Quality Agent (05)    → Validate tech debt findings
Step 4:  Security Agent (11)            → Flag security issues in tech debt report
Step 5:  Orchestrator Agent (01)        → Architecture diagram review and validation
```

## Output Files Generated

| File | Content | Audience |
|---|---|---|
| `docs/PROJECT-OVERVIEW.md` | Stats, summary, quick facts | All |
| `docs/DATA-DICTIONARY.md` | All SObjects, fields, relationships | Developer, Architect |
| `docs/ARCHITECTURE.md` | Mermaid diagrams, narrative | Architect, Developer |
| `docs/DEPENDENCY-MAP.md` | Class/component call graph | Developer |
| `docs/AUTOMATION-INVENTORY.md` | Triggers, Flows, PB, WFR | Developer, Admin |
| `docs/API-REFERENCE.md` | REST/SOAP surface | Integration team |
| `docs/TECH-DEBT-REPORT.md` | Prioritized debt backlog | Tech Lead, PM |
| `docs/ONBOARDING.md` | New developer guide | New team members |
| `docs/RELEASE-HISTORY.md` | Git log summary | PM, Stakeholders |

## Confidence Levels in Output

Every finding is marked:
- `[HIGH]` — directly read from metadata/annotations (reliable)
- `[INFERRED]` — derived from naming/structure (usually accurate)  
- `[ESTIMATED]` — calculated analysis (verify before acting)
- `[VERIFY]` — uncertain, requires human confirmation
