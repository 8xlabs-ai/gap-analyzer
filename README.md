# 🔍 GAP Analyzer v1.2

**Claude Code Plugin — Scientific PRD-to-Code Business Logic Gap & Edge Case Analyzer**

> Give it a PRD. It reads your code. It finds every gap. It quantifies every risk. It walks you through every edge case — scientifically.

---

## What's New in v1.2

| Method | Phase | What It Does |
|--------|-------|--------------|
| 🔬 **Ambiguity Detection** | PRD | Scores every requirement for vague language (0-100 Clarity Index) |
| 🧮 **Consistency Check** | PRD | Formal logic: detects contradictions, logic gaps, redundancies, rule dependency chains |
| 📊 **MoSCoW + Kano** | PRD | Classifies features to calibrate downstream risk and edge case depth |
| 🔗 **Traceability Matrix** | PRD | Assigns trace IDs used across ALL phases for end-to-end tracking |
| ⚠️ **FMEA** | Gaps | Calculates Risk Priority Numbers (Severity × Occurrence × Detection) |
| 🔀 **Dependency Graph** | Gaps | Finds critical path and optimal implementation order via topological sort |
| 📈 **Pareto Analysis** | Gaps | Identifies the 20% of gaps causing 80% of risk |
| 🎯 **Boundary Value Analysis** | Edges | Tests every input at 7 critical boundary points |
| 🔄 **State Machine Testing** | Edges | Tests every transition, invalid transitions, and trap states |
| ⚖️ **Weighted Decision Matrix** | Review | Multi-criteria scoring for complex tradeoff decisions |
| 📋 **Quality Dashboard** | Review | Aggregates all metrics into a single readiness score |

---

## Installation

```
/plugin marketplace add 8xlabs-ai/gap-analyzer
/plugin install gap-analyzer
```

Or test locally:
```bash
git clone https://github.com/8xlabs-ai/gap-analyzer.git
claude --plugin-dir /path/to/gap-analyzer
```

---

## Quick Start

```
/gap-analyzer:gap-analyze docs/prd.md
```

---

## Commands

| Command | Phase | Description |
|---------|-------|-------------|
| `/gap-analyzer:gap-analyze <prd>` | All | Full pipeline |
| `/gap-analyzer:gap-analyze-prd <prd>` | 1 | PRD + Ambiguity + MoSCoW/Kano + RTM |
| `/gap-analyzer:gap-analyze-code [path]` | 2 | Code scan + complexity + state machines |
| `/gap-analyzer:gap-analyze-gaps` | 3 | Gaps + FMEA + Dependencies + Pareto |
| `/gap-analyzer:gap-analyze-edges` | 4 | BVA + State Machine Testing + Heuristics |
| `/gap-analyzer:gap-analyze-review` | 5 | Interactive Q&A + Decision Matrix + Dashboard |

---

## How Methods Connect

```
Phase 1 (PRD)                    Phase 3 (Gaps)               Phase 4 (Edges)
┌─────────────────┐              ┌─────────────────┐           ┌─────────────────┐
│ Ambiguity Index ─┼──────────→──┤ FMEA Occurrence │           │                 │
│ (Clarity 0-100) │              │ (O score input) │           │                 │
├─────────────────┤              ├─────────────────┤           │                 │
│ Consistency     ─┼──→ CONTRA ──┤ Auto-CONFLICTING├──→ RPN ──┤ Edge Case Depth │
│ (Formal Logic)  ─┼──→ LGAP ───┤ Auto-MISSING    │    │      │ + [RULE] seeds  │
│                 ─┼──→ O adj ──┤ FMEA Occurrence │    │      │                 │
├─────────────────┤              ├─────────────────┤    │      │                 │
│ MoSCoW + Kano  ─┼──────────→──┤ FMEA Severity   ├──→ │  ──┤ Exhaustive →    │
│ (classification) │              │ (S score input) │    │      │  Minimal        │
├─────────────────┤              ├─────────────────┤    │      │  Minimal)       │
│ Input Inventory ─┼─────────────┼─────────────────┼────┼──→───┤ BVA 7/5/3-point │
│ (all inputs)    │              │                 │    │      │                 │
├─────────────────┤              ├─────────────────┤    │      ├─────────────────┤
│ State Machines  ─┼─────────────┼─────────────────┼────┼──→───┤ SM N-Switch     │
│ (workflows)     │              │                 │    │      │ Testing         │
├─────────────────┤              ├─────────────────┤    │      └────────┬────────┘
│ RTM Trace IDs  ─┼──→ used ────┤ Gap Dependencies├──→ │               │
│ (traceability)  │   everywhere │ → Critical Path │    │               │
└─────────────────┘              │ → Topo Sort     │    │               │
                                 ├─────────────────┤    │      Phase 5 (Review)
                                 │ Pareto Analysis ├────┘      ┌─────────────────┐
                                 │ (vital 20%)     ├──────→────┤ Decision Matrix │
                                 └─────────────────┘           │ Quality Dashboard│
                                                               └─────────────────┘
```

---

## Output Structure

```
.gap-analysis/
├── 01-prd-summary.md              # PRD + Input Inventory
├── 01a-ambiguity-report.md         # Clarity scores (0-100) per requirement
├── 01b-feature-classification.md   # MoSCoW + Kano per feature
├── 01c-traceability-matrix.md      # RTM with trace IDs
├── 01d-consistency-check.md       # Formal logic: contradictions, logic gaps, rule deps
├── 02-code-analysis.md            # Code map + complexity + state machines
├── 03-business-gaps.md            # Gap inventory with dependencies
├── 03a-fmea-analysis.md           # S × O × D = RPN per gap
├── 03b-dependency-graph.md        # DAG + critical path + topo sort
├── 03c-pareto-analysis.md         # Vital few (20% → 80% risk)
├── 04-edge-cases/
│   ├── INDEX.md                   # Master tracker
│   └── EPIC-XX-edge-cases.md      # BVA + SM + Heuristic per epic
├── 05-decisions-summary.md        # PO decisions
├── 06-implementation-specs.md     # Dev-ready specs
└── 07-quality-dashboard.md        # Readiness score (0-100)
```

---

## Companion Tools

- **Serena MCP** — Deep code analysis (symbol search, reference tracing)
- **Beads** — Context checkpointing between phases

---

## License

MIT — [8xlabs-ai](https://8xlabs.ai)
