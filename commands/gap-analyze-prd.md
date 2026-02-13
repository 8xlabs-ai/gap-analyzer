---
description: "Phase 1: Deep PRD analysis with Ambiguity Detection, MoSCoW/Kano classification, and Requirements Traceability Matrix"
argument-hint: <path-to-prd-file>
---

# PRD Analyzer — Phase 1: Deep PRD Analysis

Analyze the PRD at the given path and extract a structured, scientifically scored summary.

**PRD File:** $ARGUMENTS

If no argument is provided, ask the user to provide the path to the PRD file.

Read the PRD file completely, then execute ALL of the following steps in order.

---

## STEP 1: Structured Extraction

Extract and structure the following into `.gap-analysis/01-prd-summary.md`:

```markdown
# PRD Analysis Summary

## Product Overview
- Product name, objective, target users

## Actors & Roles
- List every actor/role (user types, system actors, external integrations)

## Entities & Data Models
- Every business entity (with attributes if described)
- Relationships between entities
- For each entity field, note: data type, constraints, whether it's an INPUT (user-provided) or DERIVED

## Epics & Features (numbered)
- EPIC-XX: [Name]
  - FEAT-XX.YY: [Feature]
    - Business Rules: [...]
    - Acceptance Criteria: [...]

## Business Rules (consolidated)
- BR-XXX: [Rule description] (Source: FEAT-XX.YY)

## Workflows & State Machines
- For each workflow, describe:
  - States: [list all states]
  - Transitions: [From] → [To] via [trigger/event] when [guard condition]
  - Terminal states: [which states are end states]
  - This is critical — Phase 4 will use these for State Machine Testing

## Integrations & Dependencies
- External systems, APIs, services mentioned

## Implicit Requirements
- Requirements not explicitly stated but implied by the business logic
```

---

## STEP 2: Ambiguity Detection & Clarity Scoring

For EVERY business rule and acceptance criterion extracted in Step 1, calculate an **Ambiguity Score**.

**Method:** Scan each requirement for weak/vague language indicators:

| Category | Weak Words (flag if found) | Penalty |
|----------|---------------------------|---------|
| Vagueness | "appropriate", "adequate", "as needed", "relevant", "reasonable" | -15 each |
| Optionality | "should", "may", "might", "can", "could", "optionally" | -10 each |
| Incompleteness | "etc.", "and so on", "such as", "for example", "TBD", "to be determined" | -20 each |
| Ambiguous Logic | "and/or", "if applicable", "when necessary", "as required" | -15 each |
| Missing Boundaries | No numeric limits stated for quantities, dates, lengths, counts | -10 per missing |
| Missing Actor | No explicit actor specified (who does this?) | -20 |
| Missing Measurability | No way to verify if requirement is met | -15 |

**Clarity Index** = max(0, 100 + sum of penalties)

Score levels:
- 🟢 80-100: Clear and specific
- 🟡 60-79: Mostly clear, minor ambiguities
- 🟠 40-59: Significantly ambiguous — needs clarification
- 🔴 0-39: Critically vague — high risk of misimplementation

Save to `.gap-analysis/01a-ambiguity-report.md`:

```markdown
# Ambiguity Analysis Report

## Summary
- Total Requirements Scored: [X]
- Average Clarity Index: [X]/100
- Distribution: 🟢 [X] | 🟡 [X] | 🟠 [X] | 🔴 [X]

## Ambiguity Heat Map by Epic
| Epic | Avg Clarity | 🔴 Count | Weakest Requirement |
|------|-------------|----------|---------------------|

## Detailed Scores

### BR-001: [Rule text]
- **Clarity Index:** [X]/100 [emoji]
- **Flags:** [list of weak words found with categories]
- **Recommendation:** [specific suggestion to improve clarity]

### BR-002: ...
(continue for ALL rules and acceptance criteria)

## Top 10 Most Ambiguous Requirements (Action Required)
| Rank | ID | Clarity | Issue | Recommendation |
|------|----|---------|-------|----------------|
```

---

## STEP 3: MoSCoW + Kano Classification

Classify every feature using two complementary frameworks.

**MoSCoW** — Based on PRD language signals:
- **Must** — Words like "must", "shall", "required", "critical", "mandatory", explicit compliance/legal needs
- **Should** — Words like "should", "important", "expected", "high priority"
- **Could** — Words like "nice to have", "could", "consider", "optional", "if time permits"
- **Won't** — Explicitly deferred or out of scope

**Kano Model** — Based on feature nature:
- **Must-be (Basic)** — Absence causes dissatisfaction, presence is expected (login, data validation, permissions)
- **One-dimensional (Performance)** — More is better, linear satisfaction (speed, report detail, search capability)
- **Attractive (Delighter)** — Absence doesn't hurt, presence delights (smart suggestions, auto-fill, bulk operations)
- **Indifferent** — No impact on user satisfaction
- **Reverse** — Feature presence could annoy users

**Why this matters for downstream phases:**
- Must-be + Must features → exhaustive edge cases in Phase 4, highest FMEA severity in Phase 3
- Attractive + Could features → fewer edge cases, lower FMEA severity
- Kano classification directly influences FMEA Severity scoring

Save to `.gap-analysis/01b-feature-classification.md`:

```markdown
# Feature Classification (MoSCoW + Kano)

## Summary
| Classification | Must | Should | Could | Won't |
|----------------|------|--------|-------|-------|
| Must-be        | [X]  | [X]    | [X]   | [X]   |
| One-dimensional| [X]  | [X]    | [X]   | [X]   |
| Attractive     | [X]  | [X]    | [X]   | [X]   |
| Indifferent    | [X]  | [X]    | [X]   | [X]   |

## Detailed Classification

### FEAT-01.01: [Name]
- **MoSCoW:** Must | Should | Could | Won't
- **Kano:** Must-be | One-dimensional | Attractive | Indifferent
- **Signal Words:** [words that drove the classification]
- **Edge Case Priority:** EXHAUSTIVE | STANDARD | MINIMAL
  - (Must-be + Must = EXHAUSTIVE, Attractive + Could = MINIMAL, else STANDARD)

### FEAT-01.02: ...
```

---

## STEP 4: Requirements Traceability Matrix (RTM)

Build a traceability matrix that assigns unique trace IDs and maps every requirement across levels. These trace IDs will be used in ALL downstream phases.

Save to `.gap-analysis/01c-traceability-matrix.md`:

```markdown
# Requirements Traceability Matrix

## Trace ID Schema
- RTM-EPIC-XX → Epic level
- RTM-FEAT-XX.YY → Feature level
- RTM-BR-XXX → Business Rule level
- RTM-AC-XX.YY.ZZ → Acceptance Criteria level

## Full Matrix

| Trace ID | Requirement | Actor | Entity | Epic | Feature | Business Rules | Acceptance Criteria | Kano | MoSCoW | Clarity |
|----------|-------------|-------|--------|------|---------|----------------|---------------------|------|--------|---------|
| RTM-FEAT-01.01 | [desc] | Employee | Leave Request | EPIC-01 | FEAT-01.01 | BR-001, BR-002 | AC-01.01.01-04 | Must-be | Must | 🟢 85 |

## Coverage Analysis
- Total Trace IDs: [X]
- Requirements with complete trace: [X] ([Y]%)
- Orphaned Requirements (no downstream): [list]
- Untraceable Features (no upstream need): [list]

## Entity-Feature Map
| Entity | Related Features | Related Business Rules |
|--------|-----------------|----------------------|
```

---

## STEP 5: Consistency Check (Formal Logic)

Analyze ALL business rules extracted in Step 1 for logical consistency. This is critical — contradictions become CONFLICTING gaps in Phase 3, and logic gaps become MISSING gaps.

### Step 5a: Express Rules as Propositional Logic

For each business rule (BR-XXX), decompose into a formal logical expression:

```
BR-001: IF [condition_A] AND [condition_B] THEN [action_1]
BR-002: IF [condition_A] AND NOT [condition_C] THEN [action_2]
BR-003: IF [condition_D] OR [condition_E] THEN [action_3]
```

**Decomposition rules:**
- Identify the **antecedent** (IF part): conditions, guards, triggers
- Identify the **consequent** (THEN part): actions, state changes, side effects
- Break compound rules into atomic rules where possible
- Identify **implicit conditions** (e.g., "manager approves" implies actor=manager AND action=approve AND entity exists AND entity is in approvable state)

### Step 5b: Contradiction Detection

Two rules **contradict** when they share overlapping antecedent conditions but specify incompatible consequents.

**Check pattern:**
```
CONTRADICTION if:
  BR-A: IF P AND Q THEN X
  BR-B: IF P AND Q THEN NOT X   (or THEN Y where Y conflicts with X)
```

**Types of contradictions:**
| Type | Pattern | Example |
|------|---------|---------|
| **Direct** | Same conditions → opposite actions | "IF balance < 0 THEN block" vs "IF balance < 0 THEN allow with warning" |
| **Subsumption** | Broader rule contradicts narrower | "All leave requires approval" vs "Emergency leave is auto-approved" (exempt or not?) |
| **Temporal** | Rules conflict at time boundaries | "Shifts ≤ 8 hours" vs "Overtime allows 12-hour shifts" (override or capped?) |
| **Role-based** | Different rules for overlapping roles | "Managers approve up to 10 days" vs "Senior managers approve up to 5 days" (is senior manager also manager?) |
| **Precedence** | No clear priority between conflicting rules | Two rules both apply with different outcomes |

Flag severity:
- 🔴 **HARD CONTRADICTION** — logically impossible for both rules to be correct
- 🟡 **SOFT CONTRADICTION** — rules may conflict in edge cases, needs clarification

### Step 5c: Redundancy Detection

Two rules are **redundant** when one is a logical subset of the other.

```
REDUNDANT if:
  BR-A: IF P THEN X
  BR-B: IF P AND Q THEN X   (BR-B is redundant — BR-A already covers it)
```

| Type | Pattern | Impact |
|------|---------|--------|
| **Full** | Rule B entirely covered by Rule A | Safe to remove B, verify intent |
| **Partial** | Rule B matches A for some conditions | May indicate specialization — clarify |
| **Overspecified** | Multiple rules say the same thing differently | Maintenance burden, divergence risk |

Flag as: ⚪ **REDUNDANCY** — not a risk, but a maintenance concern.

### Step 5d: Logic Gap Detection (Missing ELSE Branches)

For each group of related rules, check if all condition combinations are covered.

**Method: Condition Enumeration**

1. List all atomic conditions in related rules: P, Q, R, ...
2. Build truth table: enumerate all 2^n combinations (for small n ≤ 5)
3. For each combination, check which rule applies
4. If NO rule applies → **LOGIC GAP**

```
Example:
  BR-001: IF (type = full-time) AND (balance > 0) THEN allow leave
  BR-002: IF (type = part-time) THEN reject leave

  | type        | balance | Rule   |
  |-------------|---------|--------|
  | full-time   | > 0     | BR-001 ✅ |
  | full-time   | ≤ 0     | ??? ❌ LOGIC GAP |
  | part-time   | > 0     | BR-002 ✅ |
  | part-time   | ≤ 0     | BR-002 ✅ |
  | contractor  | > 0     | ??? ❌ LOGIC GAP — no rule for contractors |
  | contractor  | ≤ 0     | ??? ❌ LOGIC GAP |
```

For large n (> 5 conditions), use **pairwise condition coverage** instead of full truth table.

Flag as: 🟠 **LOGIC GAP** — condition combination with no defined behavior.

### Step 5e: Rule Dependency Graph

Build a directed graph showing rule interdependencies.

**Dependencies occur when:**
- Rule B's antecedent includes a state/value that is Rule A's consequent
- Rule B explicitly overrides Rule A ("except when...", "unless...")
- Rule B extends Rule A ("in addition to...")
- Two rules operate on the same entity field

**Analyze:**
- **Chains:** A → B → C (long = fragile, cascading changes)
- **Clusters:** Highly interdependent rules (must implement together)
- **Isolated rules:** No dependencies (implement independently)
- **Most-referenced rule:** Changes here cascade widest

### Output: `.gap-analysis/01d-consistency-check.md`

```markdown
# Business Rule Consistency Check (Formal Logic)

## Summary
- Total Business Rules Analyzed: [X]
- Rules Expressed in Propositional Logic: [X]
- Contradictions Found: [X] (🔴 Hard: [X] | 🟡 Soft: [X])
- Redundancies Found: [X]
- Logic Gaps Found: [X]
- Rule Dependencies Mapped: [X]

## Consistency Score: [X]/100
  Formula: 100 - (hard_contradictions × 15) - (soft_contradictions × 8) - (logic_gaps × 5) - (redundancies × 2)
  - 🟢 80-100: Highly consistent
  - 🟡 60-79: Minor inconsistencies
  - 🟠 40-59: Significant inconsistencies — clarification needed
  - 🔴 0-39: Critical inconsistencies — PRD needs rework

## Business Rules in Propositional Logic

### BR-001: [Original rule text]
- **Logic:** IF [P] AND [Q] THEN [action]
- **Conditions:** P = [description], Q = [description]
- **Consequent:** [action description]
- **Dependencies:** Depends on BR-XXX | Depended on by BR-YYY | None

### BR-002: ...

## 🔴 Contradictions

### CONTRA-001: [Title]
- **Rules:** BR-XXX vs BR-YYY
- **Type:** Direct | Subsumption | Temporal | Role-based | Precedence
- **Severity:** 🔴 HARD | 🟡 SOFT
- **Explanation:** [Why these rules conflict]
- **Overlapping Conditions:** [Where both rules fire]
- **Conflicting Actions:** [BR-XXX says] vs [BR-YYY says]
- **Recommendation:** [How to resolve]
- **→ FEEDS INTO:** Phase 3 as pre-identified CONFLICTING gap

## 🟠 Logic Gaps (Missing ELSE Branches)

### LGAP-001: [Title]
- **Related Rules:** BR-XXX, BR-YYY
- **Uncovered Condition:** [Combination not handled]
- **Example Scenario:** "When [specific case], no rule defines behavior"
- **Recommendation:** [Suggest new rule or clarify scope]
- **→ FEEDS INTO:** Phase 3 as pre-identified MISSING gap

## ⚪ Redundancies

### REDUN-001: [Title]
- **Rules:** BR-XXX is redundant with BR-YYY
- **Type:** Full | Partial | Overspecified
- **Explanation:** [Why one subsumes the other]
- **Recommendation:** [Consolidate or differentiate]

## Rule Dependency Graph

### Dependency Chains (longest first)
1. BR-XXX → BR-YYY → BR-ZZZ (chain length: 3)
2. BR-AAA → BR-BBB (chain length: 2)

### Rule Clusters (must implement together)
- Cluster 1: [BR-001, BR-003, BR-007] — [what binds them]
- Cluster 2: [BR-002, BR-005] — [what binds them]

### Isolated Rules (implement independently)
- BR-004, BR-006, BR-009

### Fragility Assessment
- Most referenced rule: BR-XXX (depended on by [X] rules) — high cascade risk
- Longest chain: [X] rules deep

## Impact on Downstream Phases
- **Phase 3 (Gaps):** [X] contradictions → CONFLICTING gaps, [Y] logic gaps → MISSING gaps
- **Phase 3 (FMEA):** Contradicted rules increase Occurrence (+1 soft, +2 hard)
- **Phase 4 (Edges):** [RULE] dimension uses contradictions as seed scenarios
- **Phase 5 (Dashboard):** Consistency Score feeds into PRD Quality Score
```

---

## STEP 6: Input Inventory (for Phase 4 BVA)

Identify EVERY user input and system input across all features. Phase 4 will use this for systematic Boundary Value Analysis.

Append to `.gap-analysis/01-prd-summary.md` under a new section:

```markdown
## Input Inventory (for Boundary Value Analysis)

### INP-001: [Input Name]
- **Feature:** FEAT-XX.YY
- **Actor:** [who provides this input]
- **Data Type:** String | Integer | Float | Date | DateTime | Boolean | Enum | File
- **Constraints Stated in PRD:**
  - Min: [value or "not specified"]
  - Max: [value or "not specified"]
  - Required: Yes | No | Conditional
  - Format: [regex or description, if any]
  - Allowed Values: [enum list, if any]
- **Constraints NOT Stated (inferred as missing):** [list what's missing]

### INP-002: ...
```

---

## CHECKPOINT

After completing all 6 steps, create a bead checkpoint:

```
bead save "Phase 1 complete: [product name]. [X] epics, [Y] features, [Z] business rules. Ambiguity: avg clarity [X]/100, [Y] red flags. Consistency: score [X]/100, [Y] contradictions, [Z] logic gaps. Classification: [X] Must/Must-be. RTM: [X] trace IDs, [Y]% coverage. [Z] inputs for BVA."
```

Display a summary to the user showing:
1. Epic/Feature/Rule counts
2. Ambiguity summary (how many red/orange flags)
3. **Consistency summary** (contradictions, logic gaps, consistency score)
4. MoSCoW distribution
5. Any orphaned or untraceable requirements

Then suggest running `/gap-analyzer:gap-analyze-code` next.
