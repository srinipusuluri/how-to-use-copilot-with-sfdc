# How to Use Copilot with Salesforce (SFDC)

> **18 specialized AI agents** covering every phase of Salesforce development — from Jira ticket to production deployment — with built-in observability, security, and documentation.

[![Agents](https://img.shields.io/badge/Agents-18-00c4ff?style=flat-square)](#agent-roster)
[![Workflows](https://img.shields.io/badge/Workflows-4-10b981?style=flat-square)](#standard-workflows)
[![Coverage Target](https://img.shields.io/badge/Coverage%20Target-90%25-f59e0b?style=flat-square)](#non-negotiable-standards)
[![PMD Violations](https://img.shields.io/badge/PMD%20Violations-0-ef4444?style=flat-square)](#non-negotiable-standards)

**[📖 View Interactive Guide](https://srinipusuluri.github.io/how-to-use-copilot-with-sfdc/)** · **[Prepared by Srinivasa Pusuluri](https://www.linkedin.com/in/pusulurisrinivasa/)**

---

## Purpose

This repository provides a **multi-agent AI system** for Salesforce development that works with:
- **GitHub Copilot** — reads `.github/copilot-instructions.md` automatically
- **Claude Code** — CLI tool with full agent context from workspace
- **Any AI assistant** — paste agent instructions as system prompt

Instead of generic AI responses, each request is handled by a **specialist agent** with focused instructions, mandatory rules, and structured output formats. The orchestrator routes your request to the right specialist(s) and integrates outputs into a cohesive solution.

---

## Quick Start

### Option 1 — GitHub Copilot (Auto-configured)
GitHub Copilot automatically reads `.github/copilot-instructions.md`. Just use agent-activating language:

```
Acting as the Apex Development Agent, build a Case auto-assignment service
with Custom Metadata routing rules, 90%+ test coverage, and Nebula Logger
instrumentation with correlation IDs.
```

### Option 2 — Claude Code
```bash
# Open the project, Claude Code reads copilot-instructions.md automatically
claude

# Then in chat — agents are available by name:
Acting as the Reverse Engineering Agent, scan this project and generate
all documentation artifacts including architecture diagrams and tech debt report.
```

### Option 3 — Use a Workflow Prompt File
```bash
# Read a workflow prompt, fill in your details, paste into any AI chat:
cat .github/prompts/new-feature-workflow.prompt.md
```

---

## Agent Roster

| # | Agent | Speciality | Trigger Keywords |
|---|-------|-----------|-----------------|
| 01 | 🏗️ **Orchestrator** | Routes requests, sequences agents, integrates outputs | architecture, design, route |
| 02 | 🔷 **Apex Development** | Triggers, batch, queueable, service layer, selectors | apex, trigger, batch, service |
| 03 | ⚡ **LWC Development** | Components, Jest, SLDS, accessibility, wire patterns | lwc, lightning, component |
| 04 | 🌊 **Flow Builder** | Record-triggered, screen, scheduled flows; PB→Flow migration | flow, automation, screen flow |
| 05 | 🔍 **PMD & Code Quality** | PMD rules, ESLint, complexity, SOQL injection detection | pmd, lint, violations, scan |
| 06 | 🐛 **Debug / Code Fix** | 5-Whys root cause, error pattern library, minimal safe fix | bug, error, exception, stack trace |
| 07 | ✅ **Test Generation** | Apex tests (90%+), Jest, E2E Playwright, UAT from Jira AC | test, coverage, jest, E2E |
| 08 | 📡 **Observability** | Correlation IDs, Datadog/Splunk, dashboards, auto-Jira from prod errors | logging, monitoring, metrics |
| 09 | 🎫 **Jira Integration** | Parse AC, estimates, traceability, auto-update tickets | jira, ticket, story, AC |
| 10 | 📚 **Documentation** | ApexDoc, Mermaid READMEs, ADRs, runbooks, release notes | docs, readme, ADR, runbook |
| 11 | 🛡️ **Security & Compliance** | OWASP Top 10, CRUD/FLS, GDPR, HIPAA, PCI-DSS | security, FLS, GDPR, PII |
| 12 | ⚡ **Performance** | SOQL selectivity, N+1, Platform Cache, governor limit planning | slow, performance, CPU |
| 13 | 🚀 **DevOps / CI/CD** | GitHub Actions pipelines, deploy automation, rollback | CI/CD, pipeline, deploy |
| 14 | 🗂️ **Data Migration** | ETL plans, field mapping, cutover strategy, reconciliation | migration, ETL, cutover |
| 15 | 🤖 **Einstein / Agentforce** | Prompt Builder templates, RAG pipelines, Trust Layer, eval | einstein, agentforce, AI |
| 16 | 🔨 **Refactoring** | Tech debt scoring, pattern migration, WFR→Flow, Aura→LWC | refactor, tech debt, legacy |
| 17 | 📣 **User Adoption** | Walkthroughs, training scripts, A/B tests, adoption dashboards | adoption, training |
| 18 | 🔬 **Reverse Engineering** ✨ | Scans existing project → generates full documentation suite | reverse engineer, auto-doc |

---

## Standard Workflows

### 1. New Feature from Jira (8-step chain)
```
09 Jira → 01 Orchestrator → 11 Security → 02/03/04 Builders
→ 08 Observability → 07 Tests → 05 PMD → 10 Docs → 13 DevOps → 09 Jira Update
```
Use: `.github/prompts/new-feature-workflow.prompt.md`

### 2. Production Bug Fix
```
08 Observability → 06 Debug → 11 Security → 02/03/04 Fix
→ 07 Regression Test → 05 PMD → 09 Jira Close
```
Use: `.github/prompts/bug-fix-workflow.prompt.md`

### 3. Code Review (parallel agents)
```
[05 PMD + 11 Security] → [12 Performance + 06 Logic] → 07 Test Gaps → 10 Doc Gaps
```
Use: `.github/prompts/code-review-workflow.prompt.md`

### 4. Reverse Engineer Existing Project
```
18 Reverse Eng. → 10 Docs → 05 PMD → 11 Security → 01 Architect
```
Use: `.github/prompts/reverse-engineer-project.prompt.md`

---

## Non-Negotiable Standards

All agents enforce these rules without exception:

| Standard | Rule |
|---|---|
| ⚡ **Bulkification** | All Apex DML/SOQL handles `List<SObject>`. No SOQL or DML inside loops. |
| 🛡️ **Security** | CRUD/FLS/Sharing enforced. `WITH SECURITY_ENFORCED` or `Security.stripInaccessible()` required. |
| ✅ **Test Coverage** | ≥ 90% with meaningful assertions. Bulk (200+), negative, and permission tests required. |
| 🔑 **No Hardcoded Values** | No IDs, URLs, or credentials in code. Use Custom Metadata or Named Credentials. |
| 📚 **ApexDoc** | All public methods documented with purpose, params, return, throws, and example. |
| 🎨 **SLDS Compliance** | All LWC uses Lightning Design System. Scoped CSS only. No global styles. |
| ⚠️ **Flow Fault Paths** | All Flow DML and callout elements have a fault connector. No silent failures. |
| 🔍 **PMD-Clean** | Zero critical/high PMD violations before any commit. ESLint clean on LWC. |
| 📡 **Observability** | All new code instrumented with structured logging and correlation IDs. |
| 📝 **Docs Alongside Code** | Documentation generated at the same time as code — never after as a separate task. |

---

## File Structure

```
.github/
├── copilot-instructions.md              ← Auto-loaded by GitHub Copilot
├── AGENTS-GUIDE.html                    ← Interactive documentation
│
├── agents/                              ← 18 specialist agent files
│   ├── 01-orchestrator.md
│   ├── 02-apex-development.md
│   ├── 03-lwc-development.md
│   ├── 04-flow-builder.md
│   ├── 05-pmd-code-quality.md
│   ├── 06-debug.md
│   ├── 07-test-generation.md
│   ├── 08-observability.md
│   ├── 09-jira-integration.md
│   ├── 10-documentation.md
│   ├── 11-security-compliance.md
│   ├── 12-performance-optimization.md
│   ├── 13-devops-cicd.md
│   ├── 14-data-migration.md
│   ├── 15-einstein-ai.md
│   ├── 16-refactoring.md
│   ├── 17-user-adoption.md
│   └── 18-reverse-engineering.md        ← NEW: auto-generate docs from code
│
├── prompts/                             ← Reusable workflow prompt files
│   ├── new-feature-workflow.prompt.md
│   ├── bug-fix-workflow.prompt.md
│   ├── code-review-workflow.prompt.md
│   └── reverse-engineer-project.prompt.md
│
└── workflows/                           ← GitHub Actions CI/CD
    ├── ci.yml                           ← PR validation (PMD + Jest + Apex)
    ├── deploy-qa.yml                    ← Auto-deploy to QA on develop merge
    └── deploy-prod.yml                  ← Manual production deploy (2 approvers)

docs/
└── index.html                           ← GitHub Pages interactive guide
```

---

## Sample Prompts

### Apex — Service with Tests
```
Acting as the Apex Development Agent and Test Generation Agent:

Build a Case auto-assignment service:
- Route Cases to queues based on Case Type (Technical, Billing, General)
- Routing rules stored in CaseRouting__mdt Custom Metadata
- Bulkified (handles 200+ records), with sharing, FLS enforced
- Nebula Logger instrumentation with correlation IDs
- Test class: positive (each type), negative (unknown type),
  bulk (200 records), permission (minimum-access profile)

Salesforce Edition: Enterprise | API Version: 62.0
```

### LWC — Typeahead Search
```
Acting as the LWC Development Agent and Test Generation Agent:

Build c-record-search component:
- @api: objectApiName, searchFields, label, maxResults
- Debounced 300ms input, keyboard nav (arrows/Enter/Escape)
- Dispatches 'recordselect' event: { recordId, recordName }
- Jest tests: render, wire states, keyboard, ARIA accessibility

Target: lightning__RecordPage, lightning__AppPage
```

### Debug — Governor Limit
```
Acting as the Debug Agent and Apex Development Agent:

Error: System.LimitException: Too many SOQL queries: 101
Stack: Class.ContactSyncService.syncContactsForAccount: line 34

Run 5-Whys analysis → minimal fix → regression test
→ PMD scan of fixed code → Observability alert recommendation
```

### Full Feature from Jira
```
Acting as the Multi-Agent System, process Jira ticket SF-2045:
"Auto-create renewal Opportunities 90 days before contract expiration"

Run full agent chain:
Jira Agent (parse) → Architect (design) → Security (constraints)
→ Apex (batch + service) → LWC (dashboard) → Flow (notification)
→ Observability (logging) → Tests (90%+) → PMD → Docs → Jira (close)
```

### Reverse Engineer Project
```
Acting as the Reverse Engineering Agent:

Scan force-app/main/default/ and generate all 8 doc artifacts:
1. Project overview (stats)
2. Data dictionary (all objects + fields)
3. Architecture diagram (Mermaid)
4. Dependency map (who calls whom)
5. Automation inventory (triggers + flows + WFR)
6. Tech debt surface (SOQL in loops, missing sharing, hardcoded IDs)
7. API reference (all @RestResource endpoints)
8. Developer onboarding guide
```

---

## Cross-Agent Innovation Patterns

### Production-to-Development Loop
Production error → Observability (correlate) → Jira (auto-create ticket) → Debug (root cause) → Builder (fix) → Test (regression) → Jira (close). Zero manual ticket creation.

### Living Documentation
Code changes → Documentation Agent regenerates README, updates data dictionary, flags stale ADRs automatically.

### Test-as-Specification (BDD)
Jira AC → Test Agent writes executable tests BEFORE code → Builder Agents write code to make tests pass.

### Compliance-by-Construction
Security Agent defines constraints BEFORE builders generate code. Every line is compliant from the start.

---

## Context to Provide Upfront

For best results, tell the agent this at the start of any session:

```
Salesforce Edition: Enterprise / Unlimited / Developer
API Version: 62.0
Existing Frameworks: FFLib / Custom Trigger Handler / None
Deployment Method: SFDX (sf CLI) / Change Sets / Gearset
Compliance: GDPR / HIPAA / PCI / None
Jira Project Key: SF
```

---

## Interactive Documentation

Open [`docs/index.html`](docs/index.html) for the full interactive guide featuring:
- Visual agent cards with color-coded categories
- Architecture flow diagram showing agent coordination
- **15+ ready-to-copy sample prompts** organized by category (with Copy button)
- Standard workflow chains with step-by-step flows
- Clickable file tree with descriptions
- Quick start code examples

---

**Prepared by [Srinivasa Pusuluri](https://www.linkedin.com/in/pusulurisrinivasa/)** · Salesforce Architect · AI Systems Designer
