---
name: dual-agent-review
description: >
  Dual-agent code review using Claude Code and Codex CLI (via codex-companion plugin) for
  cross-validated quality analysis with dialectical convergence. Use when reviewing code changes,
  PRs, commits, or any modified code before merging. Triggers on: "review this code", "review my PR",
  "check this change", code quality assessment, pre-merge review, refactoring validation, or any
  request to evaluate code correctness, security, performance, and maintainability. Both agents
  independently review, then engage in dialectical rounds (thesis-antithesis-synthesis) until all
  issues converge to a stable verdict.
---

# Dual-Agent Review (Dialectical Convergence)

Two independent agents (Claude Code + Codex CLI) review the same code separately, then engage in dialectical rounds until findings converge. This eliminates reviewer blind spots and produces thorough, stable reviews.

## Core Principle

> **Every review finding must survive dialectical convergence.**
> Single-pass cross-analysis still allows shared blind spots. Iterative thesis-antithesis-synthesis cycles force each finding to be defended, challenged, and either hardened or eliminated until no new issues emerge.

## Prerequisites

- Codex plugin installed and authenticated (`/codex:setup`)
- `codex-companion.mjs` available at `${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs`

## Workflow

### Phase 1: Review Scope Definition

Establish what is being reviewed before dispatching agents.

1. Identify the changeset:
   - Uncommitted changes: `git diff` + `git diff --staged`
   - Branch diff: `git diff main...HEAD`
   - Specific commit: `git show <sha>`
2. Understand the intent (PR description, commit message, or user explanation)
3. Write a concise **Review Brief** (max 5 lines):
   - **Intent**: What the change is supposed to accomplish
   - **Scope**: Files and modules modified
   - **Type**: Feature / bugfix / refactor / performance / security
   - **Risk areas**: Parts most likely to contain issues
   - **Context**: Relevant architectural constraints or conventions

### Phase 2: Independent Review (Parallel) — THESIS

Launch both agents simultaneously. Each agent must NOT see the other's output.

**Agent A — Claude Code (this agent):**

Review using direct file access, reading changed files and their context:

1. Read every changed file in full (not just the diff)
2. Check for: correctness, edge cases, error handling, security, performance
3. Evaluate: naming, structure, duplication, test coverage
4. Assess: does the change match the stated intent?
5. Write findings to a temp file using structured format:

```bash
cat << 'REVIEW_A_EOF' > /tmp/review-agent-a.md
## Agent A Review (Claude Code) — Thesis

### Findings
| # | Severity | File:Line | Title | Confidence | Description | Recommendation |
|---|----------|-----------|-------|------------|-------------|----------------|
| 1 | critical/high/medium/low | file:line | title | 0.0-1.0 | description | fix |

### Positive Observations
- [What was done well]

### Summary
[1-2 sentence overall assessment]

### Verdict
[APPROVE / NEEDS-ATTENTION]
REVIEW_A_EOF
```

**Agent B — Codex CLI (via codex-companion):**

Use the plugin's adversarial review for a skeptical, challenge-oriented review:

```bash
# For uncommitted changes (working-tree scope):
node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" adversarial-review --wait

# For branch diff:
node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" adversarial-review --wait --base main

# With specific focus areas from the Review Brief:
node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" adversarial-review --wait "[risk areas from Review Brief]"
```

Codex returns structured JSON output conforming to the review-output schema:
```json
{
  "verdict": "approve" | "needs-attention",
  "summary": "...",
  "findings": [
    {
      "severity": "critical|high|medium|low",
      "title": "...",
      "body": "...",
      "file": "...",
      "line_start": 1,
      "line_end": 10,
      "confidence": 0.85,
      "recommendation": "..."
    }
  ],
  "next_steps": ["..."]
}
```

Save the raw Codex output for cross-analysis:
```bash
# Codex companion output is captured from stdout
# Save it alongside Agent A's findings
```

### Phase 3: Dialectical Convergence Loop

This is the core differentiator. Instead of a single cross-analysis pass, iterate thesis-antithesis-synthesis rounds until convergence.

#### Round Structure

```
Round N:
  THESIS     = Current combined findings (Round 1: Agent A + Agent B raw findings)
  ANTITHESIS = Challenge every finding — attempt to refute, downgrade, or expose gaps
  SYNTHESIS  = Merge surviving findings; identify new issues exposed by the challenge
  
  IF synthesis == previous synthesis (no new issues, no severity changes) → CONVERGED
  ELSE → thesis := synthesis, go to Round N+1
  
  HARD LIMIT: 3 rounds maximum (diminishing returns beyond this)
```

#### Round 1: Initial Cross-Analysis

Read both agents' findings and perform the first synthesis:

**Antithesis (Challenge Phase):**

For each Agent A finding:
- Can Codex's structured output confirm or contradict it?
- Does the file:line reference actually contain the issue claimed?
- Is the severity justified by the actual impact?

For each Agent B (Codex) finding:
- Verify the file and line range exist and contain the described code
- Check confidence score — findings below 0.5 require extra scrutiny
- Does Agent A's broader context reading support or refute this?

**Synthesis:**

| Category | Criteria | Action |
|----------|----------|--------|
| Confirmed | Both agents flag same issue OR one agent's finding verified by code reading | Survives — take higher severity |
| Challenged | One agent's finding contradicted by evidence | Re-examine; downgrade or reject with reasoning |
| New Issue | Challenge process exposed a gap neither agent caught | Add as new finding |
| False Positive | Cannot be supported by file:line evidence | Reject with explanation |

Write synthesis:
```bash
cat << 'SYNTH_EOF' > /tmp/review-synthesis-round-1.md
## Synthesis — Round 1

### Confirmed Findings
| # | Severity | File:Line | Title | Source | Confidence |
|---|----------|-----------|-------|--------|------------|
| 1 | ... | ... | ... | Both/A/B | avg confidence |

### Challenged Findings (under review)
| # | Original Severity | File:Line | Challenge | Resolution Needed |
|---|-------------------|-----------|-----------|-------------------|

### Rejected Findings
| # | Original Source | Reason for Rejection |
|---|----------------|---------------------|

### New Issues Exposed
| # | Severity | File:Line | How Discovered |
|---|----------|-----------|----------------|

### Convergence Status
[CONVERGED / NOT CONVERGED — reason]
SYNTH_EOF
```

#### Round 2+ (if not converged)

Feed the synthesis back as the new thesis. Specifically:

1. **Challenged findings**: Use `/codex:rescue` to ask Codex for a second opinion on contested issues:
   ```bash
   node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" task "$(cat << 'TASK_EOF'
   Re-examine these contested review findings. For each one, provide:
   1. Whether the issue is real (with file:line evidence)
   2. Correct severity assessment
   3. Whether the original recommendation is actionable

   Contested findings:
   [paste challenged findings from synthesis]
   TASK_EOF
   )"
   ```

2. **New issues**: Verify through direct code reading (Agent A) — do they hold up?

3. **Produce new synthesis**: Merge results. Check convergence again.

#### Convergence Criteria

The loop converges when ALL of the following are true:
- No new findings emerged in this round
- No severity changes from the previous round
- All challenged findings are resolved (confirmed or rejected)
- Both agents' perspectives are represented in the final set

### Phase 4: Final Report

Present the converged review to the user:

```bash
cat << 'REPORT_EOF' > /tmp/review-final-report.md
## Dual-Agent Review Report (Dialectical Convergence)

### Metadata
- Rounds to convergence: [N]
- Agent A: Claude Code (direct analysis)
- Agent B: Codex CLI (adversarial review via codex-companion)

### Final Verdict: [APPROVE / REQUEST CHANGES / NEEDS DISCUSSION]

### Confirmed Issues (must fix before merge)
| # | Severity | File:Line | Issue | Confidence | Recommendation |
|---|----------|-----------|-------|------------|----------------|

### Validated Issues (should fix; risk if deferred)
| # | Severity | File:Line | Issue | Found By | Risk if Deferred |
|---|----------|-----------|-------|----------|------------------|

### Suggestions (optional improvements)
| # | File:Line | Suggestion |
|---|-----------|------------|

### Rejected Findings (transparency)
| # | Original Claim | Rejected Because |
|---|----------------|------------------|

### Dialectical Trace
[Brief summary of how findings evolved across rounds — what was challenged, what survived, what emerged]

### Blind Spot Analysis
- Agent A missed: [what and why]
- Agent B missed: [what and why]
REPORT_EOF
```

**Delivery rules:**
1. **Confirmed issues**: Must be fixed before merge
2. **Validated issues**: Should be fixed; explain risk if deferred
3. **Suggestions**: Optional improvements for consideration
4. **Rejected findings + dialectical trace**: Transparency about the review process
5. **CRITICAL**: Present findings ordered by severity. Ask user which to fix — do NOT auto-apply fixes

## Review Focus by Change Type

| Change Type | Primary Focus | Secondary Focus |
|---|---|---|
| Feature | Correctness, edge cases, test coverage | Naming, structure |
| Bugfix | Root cause addressed, regression test | No unrelated changes |
| Refactor | Behavior preservation, no side effects | Improved clarity |
| Performance | Benchmark evidence, no correctness loss | Readability tradeoff |
| Security | Threat model, OWASP checklist | Defense in depth |

## Anti-Patterns

| Anti-Pattern | Correct Approach |
|---|---|
| Rubber-stamping when agents agree | Still verify shared evidence in antithesis phase |
| Skipping dialectical rounds when Round 1 looks clean | Run at least the antithesis challenge on every finding |
| Flagging style-only issues as "Critical" | Reserve Critical for correctness/security |
| Reviewing only the diff, not surrounding code | Read full files for context |
| Accepting "this looks fine" without specifics | Every approval needs supporting reasoning |
| Ignoring Codex structured output confidence scores | Low-confidence findings (<0.5) need extra verification |
| Running more than 3 rounds | Diminishing returns — converge or escalate to user |
| Auto-applying fixes from review findings | Always present findings and let user decide |

## Companion Skills

- **code-review-excellence** — Review methodology and checklist. Used by each agent during Phase 2.
- **codex:adversarial-review** — Plugin command for Codex's skeptical review stance.
- **codex:rescue** — Plugin command for delegating contested findings to Codex for re-examination.
