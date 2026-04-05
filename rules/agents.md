# Agent Orchestration

## Available Skills (Agent Roles)

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| /clean-architecture | CA planning, design, refactoring, docs | CA project workflow |
| /tdd-guide | Test-driven development | New features, bug fixes |
| /code-review-excellence | Code review | After writing code |
| /security-review | Security analysis | Before commits, auth/API changes |
| /build-resolver | Fix build errors | When build fails |
| /systematic-debugging | Root cause analysis | Bug investigation |
| /dual-agent-debug | Cross-validated debugging | Complex bugs |
| /dual-agent-review | Cross-validated review | Complex reviews |

## Immediate Skill Usage

No user prompt needed:
1. Complex feature requests - Use **/clean-architecture** (Planner Mode)
2. Code just written/modified - Use **/code-review-excellence**
3. Bug fix or new feature - Use **/tdd-guide**
4. Architectural decision - Use **/clean-architecture** (Architect Mode)
5. Build failure - Use **/build-resolver**

## Parallel vs Sequential

### Parallel OK
- Agents working on **different files** (read-only or different file sets)
- No **dependency** between outputs (A's result is not B's input)
- Examples: code-reviewer + security-reviewer, independent layer tests
- Note: This is **parallel specialist review**, not cross-review (see Review Modes)

### Sequential Required
- Prior **approval/output** feeds next stage (planner -> PM approval -> tdd-guide)
- **Contract changes** involved (proposal -> PM approval -> implementation)
- **Same files** being written by multiple agents

### Parallelization is pointless when
- Single unified task (one build failure, one integration error) - all agents hit the same bug
- Solution: decompose task first, then parallelize

### Synchronization
- Lock file + git conflict detection is sufficient
- No complex orchestration protocols needed

## Review Modes

### Cross-Review (Dialectical)
When cross-review or dual-agent review is requested:
- Both agents review the **same full scope** as generalists
- No specialty roles — each agent independently assesses all dimensions
- Agents then challenge each other's findings (thesis-antithesis-synthesis)
- Defer to **/dual-agent-review** for the full workflow

### Parallel Specialist Review
When deep-dive analysis is needed in specific domains:
- Assign specialty roles (security, performance, consistency, etc.)
- Each specialist reviews from their domain perspective only
- Results are collected, not debated — no dialectical loop
- Use when breadth of coverage matters more than convergence

**Do not mix these modes.** Cross-review requires generalist agents with identical scope. Specialist review requires focused agents with distinct scopes.
