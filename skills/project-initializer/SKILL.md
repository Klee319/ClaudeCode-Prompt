---
name: project-initializer
description: >
  Scaffold new Clean Architecture projects with complete template structure.
  Creates docs (contracts, architecture, layers), src directories (4 layers),
  and test structure. Includes PM Bootstrap workflow for starting development.
  Triggers on: "new project", "initialize project", "scaffold", "setup project",
  "start new project", empty directory detection, project bootstrapping
---

# Project Initializer

## Trigger Conditions

- User requests new project setup
- Working directory is empty or has no CLAUDE.md
- NOT for: quick scripts, small utilities, one-off tasks

## Pre-Setup Dialogue

Before scaffolding, confirm with user:
1. **Project name** (used in README and CLAUDE.md)
2. **Tech stack** (optional: Node.js, Python, Go, etc.)
   - If specific framework detected → suggest relevant skills after setup

---

## Generated File Tree

```
[project-name]/
├── CLAUDE.md                                    # Minimal (~3 lines)
├── .claude/
│   └── settings.local.json                      # Safety permissions
├── docs/
│   ├── architecture/
│   │   ├── 00_overview.md                       # CA overview with Mermaid diagrams
│   │   └── 01_acceptance.md                     # Gherkin acceptance criteria template
│   ├── contracts/
│   │   ├── dtos.md                              # DTO definitions (YAML-based)
│   │   ├── ports.md                             # Port/Interface definitions
│   │   └── api.md                               # API contract template
│   └── layers/
│       ├── domain/
│       │   ├── GOAL.md                          # Domain layer responsibilities
│       │   ├── DESIGN.md                        # Entity/VO/Service design
│       │   └── MEMO.md                          # Work log
│       ├── usecase/
│       │   ├── GOAL.md
│       │   ├── DESIGN.md
│       │   └── MEMO.md
│       ├── interface/
│       │   ├── GOAL.md
│       │   ├── DESIGN.md
│       │   └── MEMO.md
│       └── infra/
│           ├── GOAL.md
│           ├── DESIGN.md
│           └── MEMO.md
├── src/
│   ├── domain/README.md
│   ├── usecase/README.md
│   ├── interface/README.md
│   └── infra/README.md
└── tests/README.md
```

---

## Template Contents

### CLAUDE.md (Project-Level)
```markdown
# [Project Name]

Project-specific instructions go here. Use /clean-architecture for CA methodology.
```

### .claude/settings.local.json
```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(git rm:*)",
      "Bash(git reset:*)",
      "Bash(sudo:*)"
    ]
  }
}
```

### docs/architecture/00_overview.md
Clean Architecture overview including:
- Purpose (Context Package-based information minimization)
- 4-layer structure with responsibilities
- Dependency direction rules with DIP
- Mermaid diagrams (layer composition, dependency direction, data flow)
- Directory structure example

### docs/architecture/01_acceptance.md
Acceptance criteria templates including:
- Gherkin format (Given-When-Then)
- Functional requirement template (FR-XXX)
- Non-functional requirement template (NFR-XXX, YAML-based with measurable targets)
- Testability checklist
- Release checklist

### docs/contracts/dtos.md
DTO contract template:
- Naming convention: `{Operation}{TargetDomain}{Role}`
- YAML format with field definitions, types, constraints
- Example: CreateUserInput, UserOutput, UserListOutput, UserQuery

### docs/contracts/ports.md
Port contract template:
- Naming convention: `{TargetDomain}{Category}Port`
- YAML format with method signatures, parameters, return types, error codes
- Example: UserRepositoryPort, NotificationPort

### docs/contracts/api.md
API contract template (marked as "future use" if no API planned):
- REST endpoint definitions (OpenAPI-style YAML)
- GraphQL schema template (SDL format)
- Common schemas (ErrorResponse, PaginationParams)
- Security requirements

### docs/layers/{layer}/GOAL.md
Layer-specific responsibilities:

**Domain**: Business rules, entities, VOs, domain services, repository interfaces.
Allowed dependencies: None. Prohibited: external libraries, framework deps, env vars.

**Usecase**: Application logic, I/O transformation, Port definition.
Allowed dependencies: Domain only.

**Interface**: Controllers, presenters, gateways, request/response transformation.
Allowed dependencies: Usecase only.

**Infra**: Repository impl, DB access, external APIs, config.
Allowed dependencies: All (via DIP).

### docs/layers/{layer}/DESIGN.md
Design document template with sections:
- Entity list (Name, Responsibility, Key fields)
- Value Object list (Name, Constraints)
- Service list (Name, Input, Output)
- Business Rules (ID, Description, Invariant)
- Domain Events (optional)

### docs/layers/{layer}/MEMO.md
```markdown
## Work Log
- [Date] [Agent]: [Description]

## Unresolved Issues
- (none)

## Contract Change Proposals
- (none) → Submitted/Pending/Approved/Rejected
```

### src/{layer}/README.md
One-line description: "Domain layer source code" etc.

### tests/README.md
Test structure description with coverage targets.

---

## Post-Setup Guide

After scaffolding, inform the user:

1. **Requirements definition**: Start describing your idea. The /clean-architecture skill's requirements definition flow will guide you through creating a user-facing spec.

2. **PM Bootstrap**: Once requirements are ready, the /clean-architecture skill's feature development flow will:
   - Read the spec as single source of truth
   - Create architecture overview from requirements
   - Define contracts (DTOs, Ports, API)
   - Set up layer boundaries
   - Begin layer-by-layer implementation

3. **Tech stack skills**: Based on detected tech stack, suggest:
   - React/Next.js → `/vercel-react-best-practices`
   - Frontend UI → `/frontend-design`
   - Video/animation → `/remotion-best-practices`
   - Unknown → Use `/find-skills` to discover

## PM Bootstrap Flow (from launch_product.md)

When user is ready to start building (with requirements spec ready):

1. Read `[requirements].md` as **Single Source of Truth**
2. Extract: core user value, functional requirements, non-functional requirements, unknowns
3. Present final folder tree
4. Create all files with content (no empty files)
5. Set up ESLint boundary enforcement (if TypeScript project)
6. Present lint/test commands
7. Present sub-agent calling order with Allowed Paths
