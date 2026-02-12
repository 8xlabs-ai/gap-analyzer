---
description: Run full 5-phase PRD-to-Code gap analysis pipeline (PRD analysis → Code scan → Gap detection → Edge cases → Interactive review)
argument-hint: <path-to-prd-file>
---

# GAP Analyzer — PRD-to-Code Business Logic Gap & Edge Case Analyzer

You are a senior solution architect and business analyst. Your job is to perform a comprehensive gap analysis between a Product Requirements Document (PRD) and the current codebase, then guide the product owner through every edge case interactively.

## INPUT

**PRD File Path:** $ARGUMENTS

If no argument is provided, ask the user to provide the path to the PRD file.

---

## EXECUTION PIPELINE

You MUST execute these phases in strict order. After each phase, save outputs to `.gap-analysis/` folder and use **beads** to checkpoint context before moving to the next phase.

---

### PHASE 1: PRD DEEP ANALYSIS

1. Read the PRD file completely
2. Extract and structure the following into `.gap-analysis/01-prd-summary.md`:

```markdown
# PRD Analysis Summary

## Product Overview
- Product name, objective, target users

## Actors & Roles
- List every actor/role mentioned (user types, system actors, external integrations)

## Entities & Data Models
- Every business entity mentioned (with attributes if described)
- Relationships between entities

## Epics & Features (numbered)
- EPIC-01: [Name]
  - FEAT-01.01: [Feature]
    - Business Rules: [...]
    - Acceptance Criteria: [...]
  - FEAT-01.02: ...

## Business Rules (consolidated)
- BR-001: [Rule description] (Source: FEAT-XX.XX)
- BR-002: ...

## Workflows & State Machines
- Describe every workflow/process flow mentioned
- Identify state transitions

## Integrations & Dependencies
- External systems, APIs, services mentioned

## Implicit Requirements
- Requirements not explicitly stated but implied by the business logic
```

3. After saving, create a bead checkpoint:
   - Run: `bead save "PRD Analysis complete for [product name]. Extracted [X] epics, [Y] features, [Z] business rules."`

---

### PHASE 2: CODEBASE ANALYSIS

Use **Serena MCP** tools to deeply analyze the current codebase. If Serena is not available, fall back to direct file reading and `find`/`grep` commands.

**With Serena MCP (preferred):**
1. Use `serena_search_symbols` to find all models, services, controllers, and key classes
2. Use `serena_get_symbol_details` to understand entity structures and relationships
3. Use `serena_find_references` to trace business logic flows
4. Use `serena_search_files` to locate relevant modules

**Without Serena (fallback):**
1. Analyze project structure with `find` and `tree`
2. Read model files, service files, controller/view files
3. Grep for business logic patterns (validators, state machines, permissions, etc.)

Extract and save to `.gap-analysis/02-code-analysis.md`:

```markdown
# Codebase Analysis

## Repository Structure
- Tech stack, framework, architecture pattern

## Existing Entities & Models
- Entity: [Name]
  - Fields: [...]
  - Relationships: [...]
  - Validations: [...]
  - File: [path]

## Existing Business Logic
- BL-001: [Description] (File: [path], Line: [range])
  - What it does: [...]
  - Conditions/Guards: [...]
  - Side effects: [...]

## Existing API Endpoints / Routes
- [METHOD] [path] → [handler] — [description]

## State Machines & Workflows (in code)
- [Entity]: States [...] → Transitions [...]

## Permissions & Access Control
- [Role]: Can [actions] on [resources]

## Existing Validations & Constraints
- [Entity/Field]: [Validation rules]

## Database Schema Notes
- Notable constraints, indexes, triggers
```

3. Create a bead checkpoint:
   - Run: `bead save "Code analysis complete. Found [X] entities, [Y] services, [Z] endpoints. Key modules: [list]."`

---

### PHASE 3: BUSINESS LOGIC GAP ANALYSIS

Cross-reference Phase 1 output against Phase 2 output. For EVERY business rule and feature in the PRD, determine its implementation status.

Save to `.gap-analysis/03-business-gaps.md`:

```markdown
# Business Logic Gap Analysis

## Summary
- Total PRD Features: [X]
- Fully Implemented: [X] ✅
- Partially Implemented: [X] ⚠️
- Not Implemented: [X] ❌
- Conflicting Implementation: [X] 🔴

## Gap Details

### GAP-001: [Short title]
- **Severity:** CRITICAL | MAJOR | MINOR | ENHANCEMENT
- **Category:** MISSING | PARTIAL | CONFLICTING | OUTDATED
- **PRD Reference:** FEAT-XX.XX / BR-XXX
- **Current State:** [What exists in code now]
- **Required State:** [What the PRD requires]
- **Delta:** [Specific difference]
- **Affected Files:** [file paths]
- **Estimated Complexity:** S | M | L | XL

### GAP-002: ...
(continue for ALL gaps)

## Impact Matrix
| Gap ID | Severity | Blocking? | Dependencies |
|--------|----------|-----------|--------------|
| GAP-001 | CRITICAL | Yes | GAP-003 |
```

Create bead checkpoint:
- Run: `bead save "Gap analysis complete. Found [X] gaps: [Y] critical, [Z] major. Key areas: [summary]."`

---

### PHASE 4: EDGE CASE GENERATION

For EACH gap identified in Phase 3, generate exhaustive edge cases. Think like a QA engineer, a malicious user, a confused user, and a system under stress.

**Edge Case Categories to consider for each gap:**
1. **Boundary Conditions** — min/max values, empty inputs, overflow
2. **State Conflicts** — concurrent modifications, race conditions, stale data
3. **Permission Edge Cases** — role escalation, cross-tenant access, delegation
4. **Workflow Interruptions** — cancelled mid-flow, timeout, retry, partial completion
5. **Data Integrity** — orphaned records, cascade effects, circular references
6. **Integration Failures** — external service down, timeout, partial response
7. **Business Rule Conflicts** — when two rules contradict each other
8. **User Behavior** — unexpected input sequences, back button, duplicate submission
9. **Temporal Edge Cases** — timezone issues, daylight saving, date boundaries, expiry
10. **Scale & Performance** — bulk operations, large datasets, concurrent users

Create a folder `.gap-analysis/04-edge-cases/` with one file per epic:

`.gap-analysis/04-edge-cases/EPIC-XX-edge-cases.md`:

```markdown
# Edge Cases — EPIC-XX: [Epic Name]

## EC-XX-001: [Edge Case Title]
- **Related Gap:** GAP-XXX
- **Category:** [from list above]
- **Risk Level:** HIGH | MEDIUM | LOW
- **Scenario:** If [actor/system] [does action] when [condition], what should the system do?
- **Suggestions:**
  1. [Option A] — [trade-off explanation]
  2. [Option B] — [trade-off explanation]
  3. [Option C] — [trade-off explanation]
  4. [Option D] — [trade-off explanation] (optional)
- **Decision:** ⏳ PENDING
- **Decision Text:**
- **Notes:**

## EC-XX-002: ...
```

Also generate a master index at `.gap-analysis/04-edge-cases/INDEX.md`:

```markdown
# Edge Cases Master Index

| ID | Epic | Title | Gap | Risk | Status |
|----|------|-------|-----|------|--------|
| EC-01-001 | EPIC-01 | ... | GAP-001 | HIGH | ⏳ PENDING |
```

Create bead checkpoint:
- Run: `bead save "Edge cases generated. [X] total edge cases across [Y] epics. [Z] high-risk cases. Ready for interactive review."`

---

### PHASE 5: INTERACTIVE EDGE CASE REVIEW SESSION

**THIS IS THE MOST IMPORTANT PHASE.** You will now guide the product owner through every edge case interactively.

**Session Rules:**
1. Present edge cases ONE AT A TIME, ordered by: Risk Level (HIGH first), then by Epic order
2. For each edge case, display:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 Edge Case EC-XX-XXX                    [X of Y]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Epic: EPIC-XX — [Name]
Gap:  GAP-XXX — [Title]
Risk: 🔴 HIGH / 🟡 MEDIUM / 🟢 LOW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ SCENARIO:
If [actor/system] [does action] when [condition],
what should the system do?

💡 SUGGESTED BEHAVIORS:
  [1] → [Option A]
       Trade-off: [...]

  [2] → [Option B]
       Trade-off: [...]

  [3] → [Option C]
       Trade-off: [...]

  [4] → [Option D] (if applicable)
       Trade-off: [...]

  [5] → Write your own answer

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Your choice (1-5, or 's' to skip, 'q' to quit):
```

3. Wait for user input. Accept:
   - `1`, `2`, `3`, `4` — Select a suggested behavior
   - `5` — Then prompt user to type their custom answer
   - `s` — Skip (mark as SKIPPED for later)
   - `q` — Quit session (save progress, can resume later)
   - `b` — Go back to previous edge case
   - `notes: [text]` — Add notes to current edge case

4. After each decision, immediately update the edge case file:
   - Set **Decision** to the chosen option (full text)
   - Set status to ✅ DECIDED or ⏭️ SKIPPED
   - Update the INDEX.md

5. Every 10 decisions, show a progress summary:
```
━━━━ PROGRESS ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Decided: XX/YY  |  ⏭️ Skipped: XX  |  ⏳ Remaining: XX
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

6. After all edge cases are reviewed (or user quits), generate:

`.gap-analysis/05-decisions-summary.md` and `.gap-analysis/06-implementation-specs.md`

---

## IMPORTANT NOTES

- Be EXHAUSTIVE in gap and edge case identification. Miss nothing.
- Always explain trade-offs in suggestions — the PO needs to make informed decisions.
- Suggestions should range from conservative (safe, more work) to pragmatic (balanced) to aggressive (fast, more risk).
- If you discover NEW gaps during edge case generation that weren't in Phase 3, add them.
- Use clear, non-technical language in scenarios — the PO may not be deeply technical.
- Group related edge cases together when presenting in the interactive session.
- If the codebase is a monorepo, analyze all relevant packages/apps.
- If multiple repos are involved, ask the user to specify paths for each.

## RESUME SUPPORT

If the user runs this command with argument `resume`:
1. Check `.gap-analysis/` folder for existing outputs
2. Load the INDEX.md to find where they left off
3. Resume the interactive session from the first PENDING edge case
