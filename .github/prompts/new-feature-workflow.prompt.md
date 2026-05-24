---
mode: agent
description: End-to-end workflow for building a new Salesforce feature from a Jira ticket through to production-ready code.
---

# New Feature Workflow

Use this prompt when you have a Jira ticket or feature requirement and want the full agent chain to deliver production-ready code.

## Usage

```
Activate the New Feature Workflow for: [describe your feature or paste Jira ticket content here]

Jira Ticket: [SF-XXX]
Salesforce Edition: [Enterprise/Unlimited/Developer]
Existing Frameworks: [FFLib / Custom Trigger Handler / etc.]
Special Constraints: [e.g., must be HIPAA compliant, must work offline, etc.]
```

## Agent Chain

```
Step 1:  Jira Integration Agent (09)     → Parse ticket, identify gaps, decompose tasks
Step 2:  Orchestrator Agent (01)         → Design solution, choose patterns, sequence work
Step 3:  Security Agent (11)             → Define security constraints BEFORE code generation
Step 4:  Apex Development Agent (02)     → Build service, trigger handler, selector
Step 5:  LWC Development Agent (03)      → Build UI component (if needed)
Step 6:  Flow Builder Agent (04)         → Build automation (if needed)
Step 7:  Observability Agent (08)        → Inject logging, correlation IDs, metrics
Step 8:  Test Generation Agent (07)      → Apex tests, Jest tests, E2E scripts, UAT checklist
Step 9:  PMD Agent (05)                  → Scan and fix all violations
Step 10: Documentation Agent (10)        → ApexDoc, README, ADR, admin runbook
Step 11: DevOps Agent (13)               → Update CI pipeline if new patterns introduced
Step 12: Jira Integration Agent (09)     → Post all artifacts to Jira, update ticket status
```

## Output Checklist

At completion, the following must exist:

### Code Artifacts
- [ ] Apex service class with `with sharing`, bulkified, CRUD/FLS enforced
- [ ] Apex selector class (all SOQL centralized)
- [ ] Trigger handler (if trigger needed)
- [ ] LWC component files (if UI needed): .html, .js, .css, .js-meta.xml
- [ ] Flow metadata (if automation needed)
- [ ] Custom Metadata type/records (for configurable values)

### Quality Artifacts
- [ ] Apex test class — 90%+ coverage, bulk test, permission test, negative test
- [ ] LWC Jest tests — all @api, wire states, user interactions
- [ ] PMD scan: 0 critical, 0 high violations
- [ ] Security review: CRUD/FLS, sharing, no hardcoded IDs

### Observability Artifacts
- [ ] Entry/exit/exception logging in all public methods
- [ ] Correlation ID generated and propagated
- [ ] Governor limit checkpoints added
- [ ] Dashboard spec for key metrics
- [ ] Alert definitions

### Documentation Artifacts
- [ ] ApexDoc on all public methods
- [ ] Feature README with Mermaid architecture diagram
- [ ] ADR for any non-trivial architectural decision
- [ ] Admin runbook (if there are configurable elements)
- [ ] Release notes entry

### Jira Update
- [ ] Ticket comment with all artifact links and file list
- [ ] Sub-tasks created and assigned
- [ ] Traceability matrix entry (AC → Code → Test)
- [ ] Story points finalized
- [ ] Ticket status transitioned to "Ready for Review"
