---
description: "Phase 5: Interactive edge case review with Weighted Decision Matrix for complex decisions and Quality Metrics Dashboard"
argument-hint: "[start|resume|skip-to EC-XX-NNN|summary|export]"
---

# Edge Case Review — Phase 5: Interactive Decision Session

Start (or resume) an interactive session to review edge cases one by one with the product owner. For complex decisions, offers a Weighted Decision Matrix. At session end, generates a comprehensive Quality Metrics Dashboard.

**Argument (optional):** $ARGUMENTS
- No argument or `start` → Start from beginning (HIGH risk first)
- `resume` → Resume from first PENDING edge case
- `skip-to EC-XX-NNN` → Jump to specific edge case
- `summary` → Show progress summary only
- `export` → Generate final specs + dashboard from all decisions

## Setup

1. Load `.gap-analysis/04-edge-cases/INDEX.md`
2. Load all edge case files from `.gap-analysis/04-edge-cases/EPIC-*.md`
3. Load `.gap-analysis/03a-fmea-analysis.md` (for RPN context)
4. Load `.gap-analysis/03c-pareto-analysis.md` (for vital-few context)
5. Sort edge cases by: Risk Level (HIGH → MEDIUM → LOW), then by FMEA RPN of related gap (descending), then by Epic order
6. Count total, decided, skipped, pending
7. If resuming, find the first ⏳ PENDING case

---

## INTERACTIVE LOOP

For EACH edge case (in sorted order), present it like this:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 Edge Case EC-XX-NNN                          [X of Y]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📦 Epic: EPIC-XX — [Name]
🔗 Gap:  GAP-XXX — [Title]  (RPN: [X] [emoji])
📊 Method: [BVA | State Machine | Heuristic]
⚡ Risk: 🔴 HIGH  /  🟡 MEDIUM  /  🟢 LOW
🏷️ Pareto: [VITAL FEW ⭐ | USEFUL MANY]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ SCENARIO:
   If [actor] [does action] when [condition],
   what should the system do?

💡 SUGGESTED BEHAVIORS:

   [1] → [Option A]
         ↳ Trade-off: [explanation]

   [2] → [Option B]
         ↳ Trade-off: [explanation]

   [3] → [Option C]
         ↳ Trade-off: [explanation]

   [4] → [Option D]  (if exists)
         ↳ Trade-off: [explanation]

   [5] → ✏️  Write your own answer
   [6] → ⚖️  Use Weighted Decision Matrix (for complex tradeoffs)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⌨️  Enter: 1-6 | s=skip | b=back | q=quit | n=add note
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Handle User Input

- **`1`, `2`, `3`, `4`** — Record the selected suggestion as the decision
- **`5`** — Ask: "Type your decision:" and wait for their text input
- **`6`** — Launch Weighted Decision Matrix (see below)
- **`s`** — Mark as ⏭️ SKIPPED, move to next
- **`b`** — Go back to previous edge case
- **`q`** — Save progress, show summary, exit
- **`n`** or **`notes: [text]`** — Add note without deciding

---

## WEIGHTED DECISION MATRIX (when user selects option 6)

When the user chooses option 6, guide them through a structured multi-criteria analysis:

### Step 1: Confirm Criteria

Present default criteria and let user adjust:

```
⚖️  WEIGHTED DECISION MATRIX
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Default criteria (assign weights that sum to 100):

  [A] Implementation Cost     — How expensive to build?
  [B] User Impact             — How much does it help users?
  [C] Risk Reduction          — How much risk does it eliminate?
  [D] Time-to-Market          — How fast to deliver?
  [E] Maintenance Burden      — How much ongoing cost?

Enter weights as: A,B,C,D,E (must sum to 100)
Example: 20,30,25,15,10

Or type 'default' for equal weights (20,20,20,20,20)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 2: Score Each Option

For each suggestion (Options 1-4), ask the user to rate on a 1-5 scale for each criterion:

```
Rate Option 1: "[Option A text]"
  Implementation Cost (1=expensive, 5=cheap): _
  User Impact (1=low, 5=high): _
  Risk Reduction (1=low, 5=high): _
  Time-to-Market (1=slow, 5=fast): _
  Maintenance Burden (1=high burden, 5=low burden): _
```

Repeat for each option.

### Step 3: Calculate & Present Results

**Weighted Score = Σ(weight_i × score_i)** for each option

```
⚖️  DECISION MATRIX RESULTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

              | Cost(20) | Impact(30) | Risk(25) | Speed(15) | Maint(10) | TOTAL |
Option 1      |  3 (60)  |  5 (150)   | 4 (100)  |  2 (30)   |  4 (40)   |  380  |
Option 2      |  4 (80)  |  3 (90)    | 3 (75)   |  5 (75)   |  3 (30)   |  350  |
Option 3      |  2 (40)  |  4 (120)   | 5 (125)  |  1 (15)   |  2 (20)   |  320  |

🏆 RECOMMENDED: Option 1 (Score: 380)
   Runner-up:   Option 2 (Score: 350)
   Difference:  30 points (8.6% margin)

Accept recommendation? (y/option number/n to redo weights)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Record the matrix-selected option as the decision, with metadata:
- **Decision Method:** Weighted Decision Matrix
- **Weights:** [A,B,C,D,E]
- **Winning Score:** [X]
- **Margin:** [X]%

---

## PROGRESS & CHECKPOINTS

Every 10 decisions, show:
```
━━━━━━━━━━━━━━━━━━━━━━ PROGRESS ━━━━━━━━━━━━━━━━━━━━━━━
✅ Decided: XX/YY  │  ⏭️ Skipped: XX  │  ⏳ Remaining: XX
🔴 High Risk Remaining: XX  │  ⭐ Vital Few Remaining: XX
📊 Decisions: Direct: XX │ Custom: XX │ Matrix: XX
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Every 25 decisions, bead checkpoint:
```
bead save "Review: [X] decided, [Y] skipped, [Z] remaining. Position: EC-XX-NNN. Matrix used [W] times."
```

---

## SESSION END — Generate Final Deliverables

When all edge cases are reviewed OR user quits, generate 3 files:

### File 1: `.gap-analysis/05-decisions-summary.md`

```markdown
# Edge Case Decisions Summary

## Session Info
- Date: [current date]
- Total Edge Cases: [X]
- Decided: [X] (Direct: [X], Custom: [X], Matrix: [X])
- Skipped: [X]

## Decision Method Distribution
| Method | Count | % |
|--------|-------|---|
| Direct Selection (1-4) | [X] | [X]% |
| Custom Answer (5) | [X] | [X]% |
| Weighted Decision Matrix (6) | [X] | [X]% |
| Skipped | [X] | [X]% |

## All Decisions by Epic

### EPIC-XX: [Name]
| EC ID | Scenario | Gap RPN | Decision | Method | Notes |
|-------|----------|---------|----------|--------|-------|

## Skipped Cases (Need Follow-up)
| EC ID | Scenario | Risk | Gap RPN |
|-------|----------|------|---------|

## Custom Decisions (Review Recommended)
| EC ID | Scenario | Custom Decision |
|-------|----------|-----------------|

## Matrix Decisions (with scores)
| EC ID | Scenario | Winner | Score | Margin | Weights Used |
|-------|----------|--------|-------|--------|--------------|
```

### File 2: `.gap-analysis/06-implementation-specs.md`

```markdown
# Implementation Specifications
*Auto-generated from edge case decisions*
*Traceable via RTM IDs*

## EPIC-XX: [Name]

### FEAT-XX.XX: [Feature Name]
**RTM Trace:** RTM-FEAT-XX.YY

**Business Rules:**
- RULE: When [condition], the system SHALL [decided behavior]. (EC-XX-NNN, GAP-XXX)

**Validation Rules (from BVA):**
- VALIDATE: [Field] MUST be between [min] and [max]. (EC-XX-NNN) [BVA]
- VALIDATE: [Field] MUST NOT be empty. (EC-XX-NNN) [BVA]
- VALIDATE: [Field] MUST NOT exceed [max_length] characters. (EC-XX-NNN) [BVA]

**State Transition Rules (from State Machine Testing):**
- TRANSITION: [From] → [To] WHEN [event] AND [guard]. (EC-XX-NNN) [SM]
- BLOCK: [From] → [To] is NOT allowed. Show error: "[message]". (EC-XX-NNN) [SM]

**Error Handling:**
- ON ERROR [condition]: System SHALL [response]. (EC-XX-NNN)

**Permission Rules:**
- ALLOW: [Role] CAN [action] WHEN [condition]. (EC-XX-NNN) [PERM]
- DENY: [Role] CANNOT [action] WHEN [condition]. (EC-XX-NNN) [PERM]

**Edge Case Behaviors:**
- WHEN [scenario]: [Decided behavior]. (EC-XX-NNN)
```

### File 3: `.gap-analysis/07-quality-dashboard.md` — Quality Metrics Dashboard

```markdown
# Quality Metrics Dashboard
*Generated: [date]*

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📊 PRD Quality Score

### Requirements Clarity
- **Average Clarity Index:** [X]/100
- **Distribution:** 🟢 [X] | 🟡 [X] | 🟠 [X] | 🔴 [X]
- **Most Ambiguous Epic:** [EPIC-XX] (avg clarity: [X])

### Requirements Consistency (Formal Logic)
- **Consistency Score:** [X]/100
- **Contradictions:** [X] (🔴 Hard: [X] | 🟡 Soft: [X])
- **Logic Gaps (missing ELSE):** [X]
- **Redundancies:** [X]
- **Rule Dependency Chains:** longest = [X] rules, most-referenced = BR-XXX ([Y] dependents)
- **Gaps Originated from Consistency Check:** [X] (CONFLICTING: [X], MISSING: [X])

### Requirements Completeness
- **Total Trace IDs:** [X]
- **End-to-End Traced:** [X] ([Y]%)
- **Orphaned (no downstream):** [X]
- **Untraceable (no upstream):** [X]

### PRD Quality Grade: [A/B/C/D/F]
  (A: clarity>80, consistency>80, completeness>90% | B: >70, >70, >80% | C: >60, >60, >70% | D: >50, >50, >60% | F: below)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔍 Gap Analysis Metrics

### Gap Distribution
| Category | Count | % |
|----------|-------|---|
| ❌ Missing | [X] | [X]% |
| ⚠️ Partial | [X] | [X]% |
| 🔴 Conflicting | [X] | [X]% |
| 🔄 Outdated | [X] | [X]% |
| ✅ Implemented | [X] | [X]% |

### Implementation Coverage
- **Features Fully Implemented:** [X]/[Y] ([Z]%)
- **Business Rules Covered:** [X]/[Y] ([Z]%)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚠️ Risk Metrics (FMEA)

### Risk Exposure
- **Total RPN (all gaps):** [X]
- **Average RPN:** [X]
- **Max RPN:** [X] (GAP-XXX)
- **Gaps with RPN > 300 (Critical):** [X]

### FMEA Distribution
| Risk Level | Count | % of Gaps | % of Total RPN |
|------------|-------|-----------|----------------|
| 🔴 Critical (301-1000) | [X] | [X]% | [X]% |
| 🟠 High (151-300) | [X] | [X]% | [X]% |
| 🟡 Moderate (51-150) | [X] | [X]% | [X]% |
| 🟢 Low (1-50) | [X] | [X]% | [X]% |

### Pareto Summary
- **Vital Few:** [X] gaps ([Y]% of total) account for [Z]% of risk
- **Risk Eliminated by Vital-Few Decisions:** [X] RPN resolved

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧪 Edge Case Coverage

### Generation Method Distribution
| Method | Count | % |
|--------|-------|---|
| Boundary Value Analysis [BVA] | [X] | [X]% |
| State Machine Testing [SM] | [X] | [X]% |
| Heuristic (10 dimensions) | [X] | [X]% |

### Coverage by Depth
| Depth | Gaps | Edge Cases | Avg per Gap |
|-------|------|------------|-------------|
| EXHAUSTIVE | [X] | [X] | [X] |
| THOROUGH | [X] | [X] | [X] |
| STANDARD | [X] | [X] | [X] |
| BASIC | [X] | [X] | [X] |
| MINIMAL | [X] | [X] | [X] |

### State Machine Coverage
| Workflow | States | Transitions | 0-Switch | 1-Switch | Negative |
|----------|--------|-------------|----------|----------|----------|

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## ✅ Decision Metrics

### Decision Velocity
- **Total Decisions Made:** [X]
- **Skipped:** [X] ([Y]%)
- **Custom Answers:** [X] ([Y]%)
- **Matrix-Assisted:** [X] ([Y]%)

### Decision Coverage
- **Vital-Few Gaps Fully Decided:** [X]/[Y] ([Z]%)
- **High-Risk Edge Cases Decided:** [X]/[Y] ([Z]%)
- **Remaining PENDING:** [X]

### Spec Generation
- **Implementation Rules Generated:** [X]
- **Validation Rules (from BVA):** [X]
- **State Transition Rules (from SM):** [X]
- **Permission Rules:** [X]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📋 Recommended Next Steps

1. **Resolve [X] skipped edge cases** — run `/gap-analyzer:gap-analyze-review resume`
2. **Clarify [X] red-flag ambiguous requirements** — discuss with stakeholders
3. **Top 3 gaps to implement first:**
   - GAP-XXX (RPN: [X]) — [one-line description]
   - GAP-YYY (RPN: [X]) — [one-line description]
   - GAP-ZZZ (RPN: [X]) — [one-line description]
4. **Estimated implementation tiers:** [X] tiers, critical path through [list gaps]
5. **Hand off `06-implementation-specs.md` to development team**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🏷️ Overall Readiness Score

| Dimension | Score | Weight | Weighted |
|-----------|-------|--------|----------|
| PRD Clarity | [X]/100 | 15% | [X] |
| PRD Consistency | [X]/100 | 10% | [X] |
| Coverage (gaps found vs total features) | [X]/100 | 15% | [X] |
| Risk Quantification (% gaps with FMEA) | [X]/100 | 10% | [X] |
| Edge Case Coverage | [X]/100 | 20% | [X] |
| Decision Completeness | [X]/100 | 20% | [X] |
| Traceability | [X]/100 | 10% | [X] |
| **OVERALL READINESS** | | | **[X]/100** |

Readiness levels:
- 🟢 80-100: Ready for development with high confidence
- 🟡 60-79: Mostly ready, address flagged items
- 🟠 40-59: Significant gaps remain — more analysis needed
- 🔴 0-39: Not ready — major PRD or analysis gaps
```

---

Tell the user:
- "✅ Review complete!"
- "📄 Decisions: `.gap-analysis/05-decisions-summary.md`"
- "📋 Specs: `.gap-analysis/06-implementation-specs.md`"
- "📊 Dashboard: `.gap-analysis/07-quality-dashboard.md`"
- "Run with `resume` to handle skipped cases."
