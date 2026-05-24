---
mode: agent
description: Production bug diagnosis to fix workflow — root cause analysis, minimal safe fix, regression test, and Jira update.
---

# Bug Fix Workflow

Use when a production error or user-reported bug needs investigation and a safe fix.

## Usage

```
Activate the Bug Fix Workflow for:

Error Message: [paste exact error]
Stack Trace: [paste from debug log or email alert]
Correlation ID: [if available from Observability dashboard]
Affected Users: [user / profile / all]
Frequency: [always / intermittent — N times per day]
Jira Ticket: [SF-XXX or "create new"]
Steps to Reproduce: [describe if known]
```

## Agent Chain

```
Step 1:  Observability Agent (08)   → Pull correlated logs, identify pattern, check dashboard
Step 2:  Debug Agent (06)           → 5-Whys root cause analysis, propose minimal fix
Step 3:  Security Agent (11)        → Verify fix doesn't introduce security regression
Step 4:  Apex/LWC/Flow Agent       → Implement the fix (smallest safe change)
Step 5:  Test Generation Agent (07) → Write regression test that would have caught this
Step 6:  PMD Agent (05)             → Verify fix is PMD-clean
Step 7:  Jira Integration Agent (09)→ Update ticket with root cause, fix, test, and close
```

## Required Output

### Root Cause Report
- Symptom (what user sees)
- Root cause (specific file, line, pattern)
- 5-Whys breakdown
- Contributing factors (why it wasn't caught before)

### Fix
- File changed (specific, minimal)
- Lines changed (show before/after)
- Risk assessment (what could break)

### Regression Test
- Test method that specifically reproduces the bug scenario
- Assertion that confirms the fix

### Prevention
- What guard/test would have caught this?
- Is this pattern present elsewhere? (scan for same anti-pattern)
- Monitoring alert to add?

### Jira Update Payload
- Root cause summary (one sentence)
- Fix deployed (environment, timestamp)
- Regression test added (test class, method name)
- Status: Closed
