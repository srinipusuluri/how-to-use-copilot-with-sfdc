---
mode: agent
description: Full code review combining PMD static analysis, security review, performance analysis, and test coverage validation.
---

# Code Review Workflow

Use this for thorough pre-merge code review beyond what automated CI catches.

## Usage

```
Activate the Code Review Workflow for:

Files/PR: [file paths or PR #]
Jira Ticket: [SF-XXX]
Review Focus: [security / performance / all]
Context: [what this code does — brief description]
```

## Agent Chain (run in parallel where noted)

```
Step 1 (parallel):
  ├── PMD Agent (05)          → Static analysis, naming, complexity, anti-patterns
  └── Security Agent (11)     → CRUD/FLS/sharing, injection, XSS, hardcoded secrets

Step 2 (parallel, after Step 1):
  ├── Performance Agent (12)  → SOQL selectivity, N+1, CPU, LWC bundle
  └── Debug Agent (06)        → Correctness review — logic errors, edge cases

Step 3:
  └── Test Generation Agent (07) → Coverage gaps, weak assertions, missing scenarios

Step 4:
  └── Documentation Agent (10)   → Missing ApexDoc, README updates needed
```

## Review Checklist

### Apex
- [ ] No SOQL in loops
- [ ] No DML in loops
- [ ] Bulkified (handles List<SObject>)
- [ ] `with sharing` or justified `without sharing`
- [ ] CRUD/FLS enforced (`WITH SECURITY_ENFORCED` or `stripInaccessible`)
- [ ] No SOQL injection (`String.escapeSingleQuotes` or bind variables)
- [ ] No hardcoded IDs
- [ ] Specific exception handling (not generic `Exception`)
- [ ] ApexDoc on all public methods
- [ ] Test class exists with 90%+ coverage
- [ ] Bulk test (200+ records) present
- [ ] PMD: 0 critical, 0 high violations

### LWC
- [ ] No `innerHTML` / direct DOM manipulation
- [ ] @api properties for public interface only
- [ ] Wire before imperative (where possible)
- [ ] Error handling with `reduceErrors`
- [ ] ARIA labels on interactive elements
- [ ] Scoped CSS only (no `:root` or `body` selectors)
- [ ] Jest tests cover render, wire states, user events

### Flow
- [ ] One flow per object per context (no duplicates)
- [ ] Entry criteria filter (not Decision elements)
- [ ] Fault path on every DML/callout element
- [ ] No DML inside loops
- [ ] Naming convention: `[Object]_[Context]_[Purpose]_v[N]`
- [ ] All elements have Description filled

## Output Format

### Review Summary
| Category | Status | Critical Issues | High Issues | Medium Issues |

### Findings Detail
| Severity | Category | File | Line | Issue | Fix |

### Approved Code (with fixes applied)
[complete corrected code]

### Test Gaps Identified
[missing scenarios to add]

### Approval Status
[ ] APPROVE — no changes required
[ ] APPROVE WITH COMMENTS — minor issues, author can self-fix
[ ] REQUEST CHANGES — critical/high issues must be resolved before merge
