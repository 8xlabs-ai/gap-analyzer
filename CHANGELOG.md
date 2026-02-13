# Changelog

## [1.2.0] — 2026-02-13

### Added — Consistency Check (Formal Logic)
- **Propositional Logic Decomposition** (Phase 1): Every business rule expressed as IF/AND/OR/THEN
- **Contradiction Detection**: 5 types — Direct, Subsumption, Temporal, Role-based, Precedence (Hard 🔴 / Soft 🟡)
- **Logic Gap Detection**: Condition enumeration with truth tables to find missing ELSE branches
- **Redundancy Detection**: Full, Partial, and Overspecified redundancy identification
- **Rule Dependency Graph**: Chains, clusters, isolated rules, fragility assessment
- **Consistency Score (0-100)**: Weighted formula aggregating all formal logic findings
- **Phase 3 Auto-injection**: Contradictions → CONFLICTING gaps, Logic Gaps → MISSING gaps
- **FMEA Calibration**: Hard contradictions +2 Occurrence, Soft +1, Logic gaps +1
- **Phase 4 Seeding**: [RULE] dimension seeded from CONTRA-XXX and LGAP-XXX
- **Dashboard Integration**: Consistency metrics in PRD Quality, factored into Readiness Score
- **New output**: `.gap-analysis/01d-consistency-check.md`

### Changed
- Phase 1 now has 6 steps (Step 5 = Consistency Check, Step 6 = Input Inventory)
- FMEA Occurrence scoring includes consistency adjustments
- PRD Quality Grade includes consistency dimension
- Readiness Score rebalanced: PRD Clarity 15%, PRD Consistency 10%
- Organization standardized to `8xlabs-ai` across all files

## [1.1.0] — 2025-02-13

### Added — Scientific Methods
- **Ambiguity Detection** (Phase 1): Clarity Index scoring (0-100) for every requirement with weak-word detection
- **MoSCoW + Kano Classification** (Phase 1): Dual-framework feature categorization feeding downstream risk calibration
- **Requirements Traceability Matrix** (Phase 1): End-to-end trace IDs (RTM-*) used across all phases
- **Input Inventory** (Phase 1): Catalog of all inputs for systematic BVA in Phase 4
- **FMEA Risk Analysis** (Phase 3): Severity × Occurrence × Detection = Risk Priority Number per gap
- **Dependency Graph + Critical Path** (Phase 3): DAG with topological sort for optimal implementation order
- **Pareto Analysis** (Phase 3): 80/20 identification of vital-few gaps
- **Boundary Value Analysis** (Phase 4): 7/5/3-point systematic testing per input by data type
- **State Machine N-Switch Testing** (Phase 4): 0-switch, 1-switch, negative transition coverage
- **Edge Case Depth Calibration**: Exhaustive→Minimal depth based on Pareto + Kano + MoSCoW
- **Weighted Decision Matrix** (Phase 5): Multi-criteria scoring (option 6) for complex tradeoffs
- **Quality Metrics Dashboard** (Phase 5): Aggregate readiness score across all dimensions

### Changed
- Phase 2 now outputs cyclomatic complexity estimates and explicit state machine extraction
- Phase 3 gap format includes "Depends On" / "Blocks" fields for dependency graph
- Phase 4 edge cases tagged by generation method [BVA], [SM], or heuristic category
- Phase 5 edge case presentation includes FMEA RPN and Pareto badge
- Organization updated to 8xlabs-ai

## [1.0.0] — 2025-02-13

### Added
- Initial release as official Claude Code plugin
- 5-phase analysis pipeline: PRD → Code → Gaps → Edge Cases → Review
- 6 slash commands in `commands/` directory
- 10-dimension heuristic edge case framework
- Interactive terminal Q&A with suggestions + custom answers
- Resume support for interrupted review sessions
- Auto-generated implementation specifications
- Sample PRD for testing
