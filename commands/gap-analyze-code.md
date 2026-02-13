---
description: "Phase 2: Codebase analysis with architecture mapping, entity extraction, state machine identification, and complexity estimation"
argument-hint: "[path-to-codebase]"
---

# Codebase Analyzer — Phase 2: Deep Code Analysis

Analyze the current codebase to map architecture, extract entities, identify state machines, and estimate complexity. This output feeds into Phase 3 gap detection.

**Codebase Path:** $ARGUMENTS (defaults to current working directory if not provided)

---

## Prerequisites

Load Phase 1 outputs if available:
- `.gap-analysis/01-prd-summary.md` (entities, workflows to look for)
- `.gap-analysis/01c-traceability-matrix.md` (RTM trace IDs to map code to)

---

## ANALYSIS APPROACH

Use **Serena MCP** tools for deep semantic analysis when available. If Serena is not available, fall back to direct file reading and search commands.

### With Serena MCP (preferred)

1. **Symbol Discovery**
   - Use `serena_search_symbols` to find all models, services, controllers, and key classes
   - Use `serena_get_symbol_details` to understand entity structures and relationships
   - Use `serena_find_references` to trace business logic flows

2. **Architecture Mapping**
   - Use `serena_search_files` to locate relevant modules
   - Identify patterns: MVC, Clean Architecture, Domain-Driven Design, etc.

3. **State Machine Detection**
   - Search for state machine libraries (e.g., `aasm`, `statesman`, `xstate`, `enum` with transitions)
   - Find status/state fields with defined transitions
   - Map actual states vs PRD-defined states

### Without Serena (fallback)

1. **Structure Analysis**
   - Use `find` and `tree` to map project structure
   - Identify framework conventions (Rails, Django, Express, etc.)

2. **Entity Extraction**
   - Read model/entity files directly
   - Grep for class definitions, schema definitions, type definitions

3. **Logic Tracing**
   - Search for validators, state machines, permission checks
   - Read service/use-case files

---

## STEP 1: Repository Structure

Map the overall architecture.

```markdown
## Repository Structure

### Tech Stack
- Language: [e.g., TypeScript, Python, Ruby]
- Framework: [e.g., Next.js, Django, Rails]
- Architecture Pattern: [e.g., MVC, Clean Architecture, Microservices]

### Directory Layout
```
[tree output or structured description]
```

### Key Directories
| Directory | Purpose | Key Files |
|-----------|---------|-----------|
| /src/models | Data models | User.ts, Order.ts |
| /src/services | Business logic | OrderService.ts |
```

---

## STEP 2: Entity & Model Inventory

For EVERY entity found, document its structure with RTM trace IDs where applicable.

```markdown
## Existing Entities & Models

### Entity: [Name]
- **RTM Trace:** RTM-FEAT-XX.YY (if maps to PRD) | UNTRACED (if code-only)
- **File:** [path/to/file.ext]
- **Fields:**
  | Field | Type | Constraints | Validation | Notes |
  |-------|------|-------------|------------|-------|
  | id | UUID | PK, required | auto-gen | |
  | status | Enum | ['draft', 'active', 'closed'] | presence | State field |
  | amount | Decimal | min: 0 | numericality | |
- **Relationships:**
  - belongs_to: User (via user_id)
  - has_many: LineItems
- **Indexes:** [user_id, status], [created_at]

### Entity: [Next]...
```

---

## STEP 3: Business Logic Inventory

Document ALL business logic found in code.

```markdown
## Existing Business Logic

### BL-001: [Description]
- **RTM Trace:** RTM-BR-XXX | UNTRACED
- **File:** [path], Lines: [range]
- **Type:** Validation | Calculation | State Transition | Permission | Workflow
- **What it does:** [clear description]
- **Conditions/Guards:** [when does this logic apply]
- **Side effects:** [what else happens - emails, events, etc.]
- **Cyclomatic Complexity:** Low | Medium | High | Very High
  - (Low: 1-5, Medium: 6-10, High: 11-20, Very High: 21+)

### BL-002: ...
```

---

## STEP 4: API Endpoints / Routes

List all API endpoints with their handlers.

```markdown
## Existing API Endpoints

| Method | Path | Handler | Description | Auth | RTM Trace |
|--------|------|---------|-------------|------|-----------|
| POST | /api/orders | OrderController#create | Create order | User | RTM-FEAT-02.01 |
| GET | /api/orders/:id | OrderController#show | Get order | User | RTM-FEAT-02.02 |
| PATCH | /api/orders/:id/cancel | OrderController#cancel | Cancel order | User | UNTRACED |
```

---

## STEP 5: State Machines & Workflows (Critical for Phase 4)

**This is critical** — Phase 4 will use this for State Machine Testing.

For EVERY state machine or workflow found in code:

```markdown
## State Machines & Workflows (in code)

### State Machine: [Entity - Field]
- **File:** [path]
- **Library/Pattern:** [e.g., AASM, custom enum, state pattern]

#### States
| State | Description | Terminal? |
|-------|-------------|-----------|
| draft | Initial state | No |
| pending_approval | Awaiting manager | No |
| approved | Manager approved | No |
| completed | Fully done | Yes |
| cancelled | Cancelled | Yes |

#### Transitions
| From | To | Event/Trigger | Guard Condition | Side Effects |
|------|----|---------------|-----------------|--------------|
| draft | pending_approval | submit | has_required_fields | notify_manager |
| pending_approval | approved | approve | actor.is_manager | |
| pending_approval | draft | reject | actor.is_manager | notify_requester |
| approved | completed | complete | all_tasks_done | |
| * | cancelled | cancel | not_completed | refund_if_paid |

#### Code vs PRD Comparison
- States in PRD but NOT in code: [list] → GAPS
- States in code but NOT in PRD: [list] → Undocumented
- Transitions in PRD but NOT in code: [list] → GAPS
- Transitions in code but NOT in PRD: [list] → Undocumented

### State Machine: [Next]...
```

---

## STEP 6: Permissions & Access Control

Document the permission model.

```markdown
## Permissions & Access Control

### Permission Model
- **Type:** RBAC | ABAC | ACL | Custom
- **Implementation:** [e.g., Pundit, CanCanCan, custom middleware]

### Roles Defined
| Role | Description | Hierarchy |
|------|-------------|-----------|
| admin | Full access | Top |
| manager | Team management | Middle |
| user | Standard user | Base |

### Permission Rules
| Role | Resource | Actions | Conditions |
|------|----------|---------|------------|
| user | Order | create, read (own) | owner_id = current_user |
| manager | Order | read (team), approve | team membership |
| admin | Order | * | none |
```

---

## STEP 7: Existing Validations & Constraints

List all validation rules found.

```markdown
## Existing Validations & Constraints

### Model-Level Validations
| Entity | Field | Validation | Message |
|--------|-------|------------|---------|
| User | email | format, uniqueness | "Invalid email" |
| Order | amount | numericality (> 0) | "Must be positive" |

### Database Constraints
| Table | Constraint | Type | Details |
|-------|------------|------|---------|
| orders | orders_pkey | PK | id |
| orders | fk_orders_user | FK | user_id → users.id |
| orders | chk_amount | CHECK | amount > 0 |

### API-Level Validations
| Endpoint | Field | Validation | Error Code |
|----------|-------|------------|------------|
| POST /orders | items | required, non-empty array | 400 |
```

---

## STEP 8: Complexity Assessment

Estimate complexity for areas relevant to PRD gaps.

```markdown
## Complexity Assessment

### By Module
| Module | Files | Lines | Avg Complexity | Hotspots |
|--------|-------|-------|----------------|----------|
| Order Service | 5 | 1200 | High | process_payment |
| User Auth | 3 | 400 | Medium | |

### High-Complexity Functions (Cyclomatic > 15)
| Function | File | Complexity | Risk Notes |
|----------|------|------------|------------|
| processPayment | payment_service.ts:45 | 23 | Multiple payment providers |
| validateOrder | order_validator.ts:12 | 18 | Many edge cases |

### Code Health Indicators
- Test coverage: [X]% (if detectable)
- Documented functions: [X]%
- Type coverage: [X]% (for typed languages)
```

---

## OUTPUT

Save all analysis to `.gap-analysis/02-code-analysis.md`:

```markdown
# Codebase Analysis

Generated: [date]
Analyzed path: [path]

[All sections above consolidated]
```

---

## CHECKPOINT

After completing analysis, create a bead checkpoint:

```
bead save "Phase 2 complete: Code analysis for [project]. Found [X] entities, [Y] business logic blocks, [Z] endpoints. [A] state machines mapped. [B] high-complexity hotspots. [C] untraced code elements."
```

Display summary to user:
1. Entity/endpoint/logic counts
2. State machines found and PRD comparison
3. High-complexity areas
4. Untraced code (in code but not in PRD)

Then suggest running `/gap-analyzer:gap-analyze-gaps` next.
