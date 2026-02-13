---
description: "Phase 4: Systematic edge case generation using Boundary Value Analysis, State Machine Testing, and 10-dimension framework"
---

# Edge Case Generator — Phase 4: Systematic Edge Case Analysis

Generate comprehensive edge cases using scientific testing methods: Boundary Value Analysis (BVA), State Machine N-Switch Coverage, plus the 10-dimension heuristic framework.

## Prerequisites
Load these files:
- `.gap-analysis/01-prd-summary.md` (features, workflows, **Input Inventory**, **State Machines**)
- `.gap-analysis/01b-feature-classification.md` (Kano/MoSCoW — determines edge case depth)
- `.gap-analysis/01d-consistency-check.md` (contradictions → seed [RULE] dimension edge cases)
- `.gap-analysis/03-business-gaps.md` (gap inventory with dependencies)
- `.gap-analysis/03a-fmea-analysis.md` (RPN scores — determines edge case priority)
- `.gap-analysis/03c-pareto-analysis.md` (vital few — get exhaustive coverage)
- `.gap-analysis/02-code-analysis.md` (existing state machines in code, validations)

---

## EDGE CASE GENERATION STRATEGY

The **depth of edge case generation** per gap is determined by its classification:

| Pareto Category | Kano | MoSCoW | Edge Case Depth | BVA | State Machine |
|-----------------|------|--------|-----------------|-----|---------------|
| Vital Few | Must-be | Must | EXHAUSTIVE — all 10 dimensions + full BVA + N-switch | Full 7-point | 1-switch coverage |
| Vital Few | Any | Any | THOROUGH — all 10 dimensions + BVA on key inputs | Full 7-point | 0-switch coverage |
| Useful Many | Must-be | Must/Should | STANDARD — top 5 relevant dimensions + BVA on boundaries | 5-point | 0-switch |
| Useful Many | One-dim | Should/Could | BASIC — top 3 dimensions + BVA on critical inputs | 3-point | Key transitions only |
| Useful Many | Attractive | Could | MINIMAL — top 2 dimensions only | Min/Max only | Skip |

---

## METHOD 1: Boundary Value Analysis (BVA)

For EVERY input in the **Input Inventory** (from Phase 1) that relates to a gap:

### 7-Point BVA (for EXHAUSTIVE/THOROUGH depth)
For each input with defined boundaries, generate edge cases at these 7 points:

```
         below_min    min    min+1    nominal    max-1    max    above_max
              ↓        ↓       ↓         ↓         ↓       ↓        ↓
Invalid ←——|  ✗  |——|  ✓  |——|  ✓  |——|  ✓  |——|  ✓  |——|  ✓  |——|  ✗  |——→ Invalid
```

### 5-Point BVA (for STANDARD depth)
Test at: below_min, min, nominal, max, above_max

### 3-Point BVA (for BASIC depth)
Test at: below_min, nominal, above_max

### BVA by Data Type

**Integer/Float inputs:**
| Point | Value | Expected |
|-------|-------|----------|
| Below Min | min - 1 | REJECT |
| Min | min | ACCEPT |
| Min+1 | min + 1 | ACCEPT |
| Nominal | typical value | ACCEPT |
| Max-1 | max - 1 | ACCEPT |
| Max | max | ACCEPT |
| Above Max | max + 1 | REJECT |
| Zero | 0 | ACCEPT/REJECT (depends on domain) |
| Negative | -1 | ACCEPT/REJECT (depends on domain) |
| NULL/empty | null | REJECT (unless optional) |

**String inputs:**
| Point | Value | Expected |
|-------|-------|----------|
| Empty | "" | REJECT (if required) |
| Single char | "a" | ACCEPT/REJECT (min length) |
| Min length | [min_len chars] | ACCEPT |
| Max length | [max_len chars] | ACCEPT |
| Over max | [max_len + 1 chars] | REJECT |
| Unicode | "مرحبا" or "日本語" | ACCEPT/REJECT (encoding) |
| Special chars | "<script>alert('xss')</script>" | REJECT (sanitize) |
| Whitespace only | "   " | REJECT |

**Date/DateTime inputs:**
| Point | Value | Expected |
|-------|-------|----------|
| Far past | 1900-01-01 | REJECT |
| Yesterday (if future required) | today - 1 | REJECT |
| Today | today | ACCEPT/REJECT (depends on rule) |
| Tomorrow | today + 1 | ACCEPT (if future required) |
| Far future | 2099-12-31 | REJECT (reasonableness check) |
| Leap day | 2028-02-29 | ACCEPT |
| Invalid date | 2025-02-30 | REJECT |
| Timezone boundary | 23:59:59 → 00:00:00 | Test transition |
| DST transition | spring forward / fall back | Test handling |

**Enum/Select inputs:**
| Point | Value | Expected |
|-------|-------|----------|
| Each valid value | [enumerate all] | ACCEPT |
| Invalid value | value not in enum | REJECT |
| NULL/unselected | null | REJECT (if required) |

**File upload inputs:**
| Point | Value | Expected |
|-------|-------|----------|
| Empty file | 0 bytes | REJECT |
| Min size | 1 byte | ACCEPT |
| Max size | max_upload_limit | ACCEPT |
| Over max | max + 1 byte | REJECT |
| Wrong type | .exe when expecting .pdf | REJECT |
| Malicious | file with embedded script | REJECT |

Save BVA edge cases with the tag `[BVA]` in the category field.

---

## METHOD 2: State Machine Testing (N-Switch Coverage)

For EVERY workflow/state machine identified in Phase 1 (PRD) AND Phase 2 (Code):

### Step 2a: Reconcile PRD vs Code State Machines

Compare the state machine described in the PRD against what's actually in code:
- States in PRD but not in code → GAP (probably already captured in Phase 3)
- States in code but not in PRD → Undocumented behavior, generate edge cases
- Transitions in PRD but not in code → GAP
- Transitions in code but not in PRD → Potential unauthorized transitions

### Step 2b: 0-Switch Coverage (test every transition once)

For each valid transition (State_A → State_B), generate an edge case:
- "If [actor] triggers [event] when [entity] is in [State_A], it should transition to [State_B]"

### Step 2c: 1-Switch Coverage (test every pair of consecutive transitions)

For EXHAUSTIVE/THOROUGH depth only. For each pair of transitions:
- State_A → State_B → State_C
- Generate: "If [entity] transitions from [A] to [B] and then [actor] triggers [event], it should reach [C]"

### Step 2d: Negative Transitions (invalid state changes)

For every state, identify transitions that should NOT be allowed:
- "If [actor] tries to [action] when [entity] is in [State_X] (which doesn't allow this action), what should the system do?"

### Step 2e: Special State Analysis

| State Type | Check | Edge Case |
|------------|-------|-----------|
| **Trap States** (no outgoing transitions) | Can user/admin escape? | "If [entity] reaches [trap state], how does the system handle it?" |
| **Unreachable States** (no incoming transitions) | Dead code? | Flag as issue |
| **Terminal States** | Correct end? | "If [entity] is in [terminal state], should any further action be allowed?" |
| **Initial State** | Correct start? | "When [entity] is created, what state should it start in?" |

Save state machine edge cases with the tag `[SM]` in the category field.

---

## METHOD 3: 10-Dimension Heuristic Framework

Apply these dimensions to generate additional edge cases not covered by BVA or State Machine Testing:

| # | Category | Tag | Think About |
|---|----------|-----|-------------|
| 1 | Boundary Conditions | [BVA] | Already covered by Method 1 — skip duplicates |
| 2 | State Conflicts | [STATE] | Concurrent modifications, race conditions, stale data |
| 3 | Permission Edge Cases | [PERM] | Role escalation, cross-tenant access, delegation |
| 4 | Workflow Interruptions | [FLOW] | Cancel mid-flow, timeout, retry, partial completion |
| 5 | Data Integrity | [DATA] | Orphaned records, cascade effects, circular references |
| 6 | Integration Failures | [INTEG] | External service down, timeout, partial response |
| 7 | Business Rule Conflicts | [RULE] | When two rules contradict — **SEED FROM 01d-consistency-check.md**: generate edge cases for every CONTRA-XXX and LGAP-XXX |
| 8 | User Behavior | [USER] | Unexpected sequences, back button, duplicate submission |
| 9 | Temporal Edge Cases | [TIME] | Timezone, DST, date boundaries (partly covered by BVA) |
| 10 | Scale & Performance | [SCALE] | Bulk operations, large datasets, concurrent users |

For EXHAUSTIVE depth: cover all 10 dimensions
For THOROUGH: all 10 but fewer cases per dimension
For STANDARD: top 5 most relevant dimensions
For BASIC: top 3
For MINIMAL: top 2

---

## OUTPUT FORMAT

Create `.gap-analysis/04-edge-cases/` folder.

For each Epic, create `.gap-analysis/04-edge-cases/EPIC-XX-edge-cases.md`:

```markdown
# Edge Cases — EPIC-XX: [Epic Name]

## EC-XX-001: [Title]
- **Related Gap:** GAP-XXX
- **RTM Trace:** RTM-FEAT-XX.YY
- **Category:** [BVA|SM|STATE|PERM|FLOW|DATA|INTEG|RULE|USER|TIME|SCALE]
- **Method:** [Boundary Value Analysis | State Machine 0-Switch | State Machine Negative | Heuristic]
- **Risk Level:** HIGH | MEDIUM | LOW
  - (Use FMEA RPN of related gap: >300=HIGH, 51-300=MEDIUM, ≤50=LOW)
- **Scenario:** If [the user/the system/an admin/a manager] [specific action] when [specific condition], what should the system do?
- **BVA Point:** [if applicable: Below Min | Min | Min+1 | Nominal | Max-1 | Max | Above Max]
- **SM Transition:** [if applicable: State_A → State_B via event]
- **Suggestions:**
  1. [Option A] — [trade-off explanation]
  2. [Option B] — [trade-off explanation]
  3. [Option C] — [trade-off explanation]
  4. [Option D] — [trade-off explanation] *(optional)*
- **Decision:** ⏳ PENDING
- **Decision Text:**
- **Notes:**
```

Create `.gap-analysis/04-edge-cases/INDEX.md`:

```markdown
# Edge Cases Master Index

## Statistics
- Total: [X] edge cases across [Y] epics
- By Method: BVA: [X] | State Machine: [X] | Heuristic: [X]
- By Risk: High: [X] | Medium: [X] | Low: [X]
- By Depth: Exhaustive: [X] | Thorough: [X] | Standard: [X] | Basic: [X] | Minimal: [X]

## Coverage Summary
| Gap ID | RPN | Pareto | Depth | BVA Cases | SM Cases | Heuristic Cases | Total |
|--------|-----|--------|-------|-----------|----------|-----------------|-------|

## Full Index
| ID | Epic | Title | Gap | Method | Category | Risk | Status |
|----|------|-------|-----|--------|----------|------|--------|
| EC-01-001 | EPIC-01 | ... | GAP-001 | BVA | [BVA] | HIGH | ⏳ |
```

---

## CHECKPOINT

```
bead save "Phase 4 complete: [X] total edge cases ([Y] BVA, [Z] State Machine, [W] Heuristic). [A] high-risk, [B] medium, [C] low. Vital-few gaps have [D] exhaustive cases. Ready for review."
```

Tell user to run `/gap-analyzer:gap-analyze-review` to start the interactive session.
