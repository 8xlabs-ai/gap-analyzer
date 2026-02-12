# 🔍 GAP Analyzer

**Claude Code Plugin — PRD-to-Code Business Logic Gap & Edge Case Analyzer**

> Give it a PRD. It reads your code. It finds every gap. It walks you through every edge case — interactively.

```
PRD → Analysis → Code Scan → Gap Report → Edge Cases → Interactive Q&A → Implementation Specs
```

---

## Installation

### Method 1: Direct Install (Quickest)

Inside Claude Code, run:

```
/plugin install gap-analyzer@8xlabs-ai/gap-analyzer
```

Or, if you haven't added the marketplace yet:

```
/plugin marketplace add 8xlabs-ai/gap-analyzer
/plugin install gap-analyzer
```

### Method 2: Install from Marketplace UI

```
/plugin
```

Then go to the **Discover** tab, search for `gap-analyzer`, and press Enter to install.

Choose your scope:
- **User scope** (default) — available in all your projects
- **Project scope** — shared with team via `.claude/settings.json`
- **Local scope** — just you, just this project

### Method 3: Test Locally During Development

Clone and load directly:

```bash
git clone https://github.com/8xlabs-ai/gap-analyzer.git
cd your-project
claude --plugin-dir /path/to/gap-analyzer
```

---

## Quick Start

Once installed, open Claude Code in your project directory:

```bash
cd /path/to/your/project
claude
```

Then run the full pipeline:

```
/gap-analyzer:gap-analyze docs/prd.md
```

That's it. The plugin runs all 5 phases and starts the interactive session.

---

## Commands

All commands are namespaced under `gap-analyzer:`. If there are no name conflicts, you can drop the prefix.

| Command | Phase | Description |
|---------|-------|-------------|
| `/gap-analyzer:gap-analyze <prd>` | All | Full pipeline — runs all 5 phases |
| `/gap-analyzer:gap-analyze-prd <prd>` | 1 | Deep PRD analysis & structuring |
| `/gap-analyzer:gap-analyze-code [path]` | 2 | Codebase analysis (Serena MCP or fallback) |
| `/gap-analyzer:gap-analyze-gaps` | 3 | Business logic gap identification |
| `/gap-analyzer:gap-analyze-edges` | 4 | Edge case generation (10 dimensions) |
| `/gap-analyzer:gap-analyze-review` | 5 | Interactive decision session |

### Review Session Sub-commands

```
/gap-analyzer:gap-analyze-review            # Start from beginning
/gap-analyzer:gap-analyze-review resume     # Resume from where you left off
/gap-analyzer:gap-analyze-review skip-to EC-03-012   # Jump to specific case
/gap-analyzer:gap-analyze-review summary    # Show progress only
/gap-analyzer:gap-analyze-review export     # Regenerate specs from decisions
```

### Interactive Session Controls

| Key | Action |
|-----|--------|
| `1-4` | Select a suggested behavior |
| `5` | Write your own custom answer |
| `s` | Skip (come back later with `resume`) |
| `b` | Go back to previous edge case |
| `q` | Quit and save progress |
| `n` | Add a note without deciding |

---

## How It Works

### Phase 1: PRD Deep Analysis
Reads your PRD and extracts actors, entities, epics, features, business rules, workflows, and implicit requirements.

### Phase 2: Codebase Analysis
Scans your code using **Serena MCP** (if available) or file-based analysis to map entities, business logic, endpoints, and permissions.

### Phase 3: Gap Analysis
Cross-references PRD vs code. Classifies each feature as ✅ Implemented, ⚠️ Partial, ❌ Missing, or 🔴 Conflicting.

### Phase 4: Edge Case Generation
For each gap, generates edge cases across **10 dimensions**: Boundary, State, Permission, Workflow, Data Integrity, Integration, Rule Conflicts, User Behavior, Temporal, and Scale.

### Phase 5: Interactive Review
Presents each edge case as:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 Edge Case EC-02-007                      [23 of 89]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❓ SCENARIO:
   If a manager assigns an employee to a shift that overlaps
   with an existing approved shift, what should the system do?

💡 SUGGESTED BEHAVIORS:

   [1] → Block the assignment entirely with an error
         ↳ Safest, but inflexible for urgent coverage

   [2] → Show a warning but allow override with a reason
         ↳ Balanced — audit trail + flexibility

   [3] → Auto-detect and offer to swap/split the shifts
         ↳ Best UX but complex, higher dev cost

   [5] → ✏️  Write your own answer
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Output Structure

```
your-project/
└── .gap-analysis/
    ├── 01-prd-summary.md            # Structured PRD breakdown
    ├── 02-code-analysis.md          # Codebase entity & logic map
    ├── 03-business-gaps.md          # Full gap inventory
    ├── 04-edge-cases/
    │   ├── INDEX.md                 # Master tracker with status
    │   ├── EPIC-01-edge-cases.md
    │   ├── EPIC-02-edge-cases.md
    │   └── ...
    ├── 05-decisions-summary.md      # All PO decisions compiled
    └── 06-implementation-specs.md   # Dev-ready specifications ← key deliverable
```

---

## Plugin Structure

```
gap-analyzer/
├── .claude-plugin/
│   ├── plugin.json            # Plugin manifest (metadata)
│   └── marketplace.json       # Marketplace catalog
├── commands/                  # Slash commands (at root, NOT inside .claude-plugin/)
│   └── gap-analyze.md         # Full pipeline orchestrator (all 5 phases)
├── README.md
├── LICENSE
└── CHANGELOG.md
```

> ⚠️ **Important**: `commands/` must be at the repo root level, not inside `.claude-plugin/`. Only `plugin.json` goes inside `.claude-plugin/`.

---

## Recommended Companion Tools

### Serena MCP (Deep Code Analysis)
Enables structural code understanding — symbol search, reference tracing, entity analysis.

### Beads (Context Management)
Checkpoints context between phases, essential for large codebases.

---

## Managing the Plugin

```bash
# Disable without uninstalling
/plugin disable gap-analyzer

# Re-enable
/plugin enable gap-analyzer

# Uninstall
/plugin uninstall gap-analyzer

# Update (after repo changes)
/plugin marketplace update
/plugin install gap-analyzer
```

---

## License

MIT — [8xLabs.ai](https://8xlabs.ai)
