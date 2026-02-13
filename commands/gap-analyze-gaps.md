---
description: "Phase 3: Business logic gap analysis with FMEA risk scoring, dependency graph, critical path, and Pareto analysis"
---

# Gap Analyzer — Phase 3: Business Logic Gap Analysis + Risk Quantification

Cross-reference Phase 1 (PRD) against Phase 2 (Code) to identify all gaps, then quantify risk using FMEA, map dependencies, and apply Pareto analysis.

## Prerequisites
Load these files:
- `.gap-analysis/01-prd-summary.md` (features, rules, inputs, workflows)
- `.gap-analysis/01a-ambiguity-report.md` (clarity scores per requirement)
- `.gap-analysis/01b-feature-classification.md` (MoSCoW + Kano per feature)
- `.gap-analysis/01c-traceability-matrix.md` (trace IDs)
- `.gap-analysis/01d-consistency-check.md` (contradictions, logic gaps, rule dependencies)
- `.gap-analysis/02-code-analysis.md` (entities, logic, complexity, state machines)

If any don't exist, tell the user which phases to run first.

---

## STEP 1: Gap Identification

For EVERY feature and business rule in the PRD, search the code analysis for implementation.

**Classify each:**
- ✅ **IMPLEMENTED** — Fully matches PRD requirements
- ⚠️ **PARTIAL** — Some logic exists but incomplete
- ❌ **MISSING** — No implementation found
- 🔴 **CONFLICTING** — Implementation contradicts PRD
- 🔄 **OUTDATED** — Implementation exists but for old requirements

**Also check for:**
- Entities in code not in PRD (untraced code from Phase 2)
- Security gaps (missing auth, input validation)
- Data migration gaps (schema changes needed)
- API contract mismatches
- **Contradictions from Consistency Check (01d):** Each CONTRA-XXX becomes a CONFLICTING (🔴) gap automatically
- **Logic Gaps from Consistency Check (01d):** Each LGAP-XXX becomes a MISSING (❌) gap automatically
- **Rule Clusters from Consistency Check:** If one rule in a cluster has a gap, flag the entire cluster

Save the raw gap inventory to `.gap-analysis/03-business-gaps.md`:

```markdown
# Business Logic Gap Analysis

## Summary
- Total PRD Features: [X]
- Fully Implemented: [X] ✅
- Partially Implemented: [X] ⚠️
- Not Implemented: [X] ❌
- Conflicting Implementation: [X] 🔴

## Gap Inventory

### GAP-001: [Short title]
- **RTM Trace:** RTM-FEAT-XX.YY / RTM-BR-XXX
- **Category:** MISSING | PARTIAL | CONFLICTING | OUTDATED
- **PRD Reference:** FEAT-XX.XX / BR-XXX
- **Current State:** [What exists in code now]
- **Required State:** [What the PRD requires]
- **Delta:** [Specific difference]
- **Affected Files:** [file paths]
- **Estimated Complexity:** S | M | L | XL
- **Depends On:** [GAP-XXX, GAP-YYY — other gaps that must be resolved first]
- **Blocks:** [GAP-XXX — gaps that cannot be resolved until this one is done]

### GAP-002: ...
(continue for ALL gaps)
```

---

## STEP 2: FMEA — Failure Mode and Effects Analysis

For EACH gap identified in Step 1, calculate a **Risk Priority Number (RPN)**.

### Severity (S): 1-10
Rate based on business impact if this gap causes a failure in production.

**Use MoSCoW + Kano from Phase 1 as calibration:**

| Kano × MoSCoW | Must | Should | Could | Won't |
|----------------|------|--------|-------|-------|
| Must-be        | 9-10 | 7-8    | 5-6   | 1-2   |
| One-dimensional| 7-8  | 5-6    | 3-4   | 1-2   |
| Attractive     | 5-6  | 3-4    | 2-3   | 1     |
| Indifferent    | 2-3  | 1-2    | 1     | 1     |

Then adjust:
- If gap affects financial data (payroll, billing): +1
- If gap affects user authentication/authorization: +1
- If gap affects data integrity (data loss possible): +1
- Cap at 10

### Occurrence (O): 1-10
Rate based on how likely this gap is to cause a failure.

**Use code complexity from Phase 2 and ambiguity from Phase 1:**

| Base Score | Condition |
|------------|-----------|
| 8-10 | Gap is MISSING (❌) — the feature doesn't exist at all |
| 6-8 | Gap is CONFLICTING (🔴) — code does the wrong thing |
| 4-6 | Gap is PARTIAL (⚠️) — code partially implements |
| 2-4 | Gap is OUTDATED (🔄) — code exists but for old requirements |

Then adjust:
- If related code has High/Very High cyclomatic complexity: +1
- If Clarity Index of related requirement is 🔴 (<40) or 🟠 (40-59): +1
- If multiple developers likely touch this area (high coupling): +1
- **If related business rule has a HARD contradiction (from 01d): +2**
- **If related business rule has a SOFT contradiction (from 01d): +1**
- **If gap originated from a Logic Gap (LGAP-XXX from 01d): +1** (undefined behavior is likely to cause issues)
- Cap at 10

### Detection (D): 1-10
Rate based on how hard it is to catch the failure before it reaches users.

| Score | Detection Capability |
|-------|---------------------|
| 1-2 | Existing tests cover this scenario + validation in code |
| 3-4 | Some test coverage OR validation exists (not both) |
| 5-6 | Manual QA would catch it during testing |
| 7-8 | Only caught by end-user in specific scenarios |
| 9-10 | Silent failure — data corruption or security issue with no visible symptom |

### Calculate RPN

**RPN = S × O × D** (range: 1-1000)

| RPN Range | Risk Level | Action |
|-----------|------------|--------|
| 1-50 | 🟢 LOW | Monitor, address when convenient |
| 51-150 | 🟡 MODERATE | Plan to address in current cycle |
| 151-300 | 🟠 HIGH | Address with priority |
| 301-1000 | 🔴 CRITICAL | Immediate action required |

Save to `.gap-analysis/03a-fmea-analysis.md`:

```markdown
# FMEA — Failure Mode and Effects Analysis

## Summary
- Total Gaps Analyzed: [X]
- Average RPN: [X]
- Max RPN: [X] (GAP-XXX)
- Distribution: 🔴 [X] | 🟠 [X] | 🟡 [X] | 🟢 [X]
- Total Risk Exposure (sum of all RPNs): [X]

## FMEA Table

| Gap ID | Gap Title | S | O | D | RPN | Risk | S-Rationale | O-Rationale | D-Rationale |
|--------|-----------|---|---|---|-----|------|-------------|-------------|-------------|
| GAP-001 | [title] | 8 | 7 | 6 | 336 | 🔴 | Must-be/Must + financial | Missing feature | No tests, silent fail |
| GAP-002 | [title] | 5 | 4 | 3 | 60 | 🟡 | One-dim/Should | Partial impl | Some validation |
(continue for ALL gaps, sorted by RPN descending)

## Top 10 Highest-Risk Gaps
| Rank | Gap ID | Title | RPN | Primary Risk Driver |
|------|--------|-------|-----|---------------------|
| 1 | GAP-XXX | ... | 504 | Missing + no detection |
```

---

## STEP 3: Dependency Graph & Critical Path Analysis

Build a Directed Acyclic Graph (DAG) of gap dependencies using the "Depends On" and "Blocks" fields from Step 1.

**Analysis:**
1. **Fan-in** per gap = number of gaps it depends on (prerequisites)
2. **Fan-out** per gap = number of gaps it blocks (downstream)
3. **Bottleneck gaps** = highest fan-out (most things depend on them)
4. **Critical Path** = longest chain of dependent gaps (determines minimum calendar time)
5. **Independent gaps** = fan-in = 0, fan-out = 0 (can be done anytime, in parallel)
6. **Circular dependencies** = if found, flag as architectural issue

**Topological Sort** = the mathematically optimal implementation order that respects all dependencies.

Save to `.gap-analysis/03b-dependency-graph.md`:

```markdown
# Gap Dependency Graph & Critical Path

## Graph Structure
- Total gaps: [X]
- Independent gaps (no dependencies): [X]
- Dependent gaps: [X]
- Circular dependencies found: [Yes/No — if yes, list them]

## Critical Path
The longest dependency chain determines minimum implementation time:
```
GAP-XXX → GAP-YYY → GAP-ZZZ → GAP-WWW
[title]   [title]   [title]   [title]
  XL        L         M         S
```
- **Critical Path Length:** [X] gaps
- **Estimated Critical Path Effort:** [sum of complexity estimates]

## Bottleneck Gaps (highest fan-out)
| Gap ID | Title | Fan-out | Blocks |
|--------|-------|---------|--------|
| GAP-XXX | ... | 5 | GAP-A, GAP-B, GAP-C, GAP-D, GAP-E |

## Recommended Implementation Order (Topological Sort)
Apply topological sort, then within each "tier" (gaps with same prerequisites), sort by RPN descending.

### Tier 0 — No prerequisites (start here)
| Order | Gap ID | RPN | Complexity | Rationale |
|-------|--------|-----|------------|-----------|

### Tier 1 — Depends only on Tier 0
| Order | Gap ID | RPN | Depends On | Rationale |

### Tier 2 — Depends on Tier 0-1
...
(continue for all tiers)

## Parallelization Opportunities
Gaps in the same tier with no mutual dependencies can be developed in parallel:
- [GAP-A, GAP-B, GAP-C] can be developed simultaneously
- ...
```

---

## STEP 4: Pareto Analysis (80/20 Rule)

Using FMEA RPNs from Step 2, apply Pareto analysis to identify the vital few.

**Method:**
1. Sort all gaps by RPN descending
2. Calculate cumulative RPN% as you go down the list
3. Draw the Pareto line: identify where cumulative% crosses 80%
4. Everything above that line = the **vital few** (≈20% of gaps causing 80% of risk)
5. Everything below = the **useful many**

Save to `.gap-analysis/03c-pareto-analysis.md`:

```markdown
# Pareto Analysis — Vital Few vs Useful Many

## Summary
- Total gaps: [X]
- Total RPN: [sum]
- Vital Few (80% of risk): [X] gaps ([Y]% of total gaps)
- Useful Many (20% of risk): [X] gaps

## Pareto Table

| Rank | Gap ID | Title | RPN | RPN % | Cumulative % | Category |
|------|--------|-------|-----|-------|--------------|----------|
| 1 | GAP-XXX | ... | 504 | 18.2% | 18.2% | VITAL FEW |
| 2 | GAP-YYY | ... | 336 | 12.1% | 30.3% | VITAL FEW |
| 3 | GAP-ZZZ | ... | 280 | 10.1% | 40.4% | VITAL FEW |
...
| 8 | GAP-AAA | ... | 120 | 4.3% | 81.2% | ← 80% LINE |
| 9 | GAP-BBB | ... | 100 | 3.6% | 84.8% | USEFUL MANY |
(continue for ALL gaps)

## Recommendation
**Focus implementation on these [X] vital-few gaps first:**
1. GAP-XXX (RPN: 504) — [one-line why]
2. GAP-YYY (RPN: 336) — [one-line why]
...

**These [Y] gaps together account for [Z]% of your total risk.**
Resolving them first maximizes risk reduction per development effort.

## Pareto by Epic
| Epic | Gaps in Vital Few | Total RPN | % of Total Risk |
|------|-------------------|-----------|-----------------|
```

---

## CHECKPOINT

```
bead save "Phase 3 complete: [X] gaps found. FMEA: avg RPN [X], max [X], [Y] critical. Pareto: [X] vital-few gaps = [Y]% risk. Critical path: [Z] tiers. Ready for edge cases."
```

Display summary to user showing:
1. Gap distribution (implemented / partial / missing / conflicting)
2. FMEA risk distribution with top 5 highest-RPN gaps
3. Pareto vital few count and their % of total risk
4. Critical path length and bottleneck gaps
5. Recommended implementation order (first 5)

Then suggest running `/gap-analyzer:gap-analyze-edges` next.
