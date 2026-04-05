---
name: dual-agent-debug
description: >
  Dual-agent debugging using Claude Code and Codex CLI (via codex-companion plugin) for
  cross-validated root cause analysis with dialectical convergence. Use when encountering any bug,
  test failure, crash, or unexpected behavior. Triggers on: debugging sessions, error investigation,
  flaky tests, production incidents, "why is this broken", "find the bug", or any request to diagnose
  code issues. Both agents independently investigate, then engage in dialectical rounds
  (thesis-antithesis-synthesis) until the root cause converges to a stable, evidence-backed diagnosis.
---

# Dual-Agent Debug (Dialectical Convergence)

Two independent agents (Claude Code + Codex CLI) investigate the same bug separately, then engage in dialectical rounds until the root cause converges. This eliminates blind spots and confirmation bias inherent in single-agent debugging.

## Core Principle

> **Never propose a fix without dialectically converged root cause analysis.**
> Single-pass cross-analysis still allows shared assumptions to slip through. Iterative thesis-antithesis-synthesis forces every hypothesis to be attacked, defended, and either hardened or eliminated.

## Prerequisites

- Codex plugin installed and authenticated (`/codex:setup`)
- `codex-companion.mjs` available at `${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs`

## Workflow

### Phase 1: Problem Definition

Establish a clear, shared problem statement before dispatching agents.

1. Read error messages, stack traces, and logs verbatim
2. Identify the reproduction steps (or minimal failing test)
3. Note recent changes (git log, git diff) near the failure point
4. Write a concise **Bug Brief** (max 5 lines):
   - **Symptom**: What is observed
   - **Expected**: What should happen
   - **Reproduction**: Steps or test command
   - **Scope**: Files/modules likely involved
   - **Recent changes**: Commits or diffs in the area

### Phase 2: Independent Investigation (Parallel) — THESIS

Launch both agents simultaneously with the Bug Brief. Each agent must NOT see the other's output.

**Agent A — Claude Code (this agent):**

Investigate using direct file access, grep, and code reading:

1. Trace the error from symptom to source (follow call stack upward)
2. Check recent git changes in affected files
3. Read surrounding code for hidden assumptions
4. Form a hypothesis with supporting evidence
5. Write findings to a temp file:

```bash
cat << 'FINDINGS_EOF' > /tmp/debug-agent-a.md
## Agent A Findings (Claude Code) — Thesis

### Hypothesis
[Single clear hypothesis]

### Evidence
| # | File:Line | Observation | Supports Hypothesis? |
|---|-----------|-------------|---------------------|
| 1 | file:line | what was observed | Yes/Partially/No |

### Suspected Root Cause
- **Location**: [file:line]
- **Mechanism**: [how the bug manifests]
- **Trigger**: [what conditions cause it]

### Confidence
[High/Medium/Low] — [reason]

### Alternative Hypotheses Considered
- [hypothesis] — rejected because [reason]
FINDINGS_EOF
```

**Agent B — Codex CLI (via codex-companion rescue):**

Use the plugin's task system for independent investigation:

```bash
node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" task "$(cat << 'PROMPT_EOF'
You are debugging a problem. Investigate independently and thoroughly.

## Bug Brief
[Paste the Bug Brief here]

## Instructions
1. Read the error and trace backward through the call stack
2. Check git log and git diff for recent changes in affected area
3. Examine the code for incorrect assumptions, race conditions, or logic errors
4. Form a single hypothesis with specific file:line evidence
5. Consider and reject at least one alternative hypothesis

## Output Format (strict)
Return your findings as structured analysis:

### Hypothesis
[Single clear hypothesis]

### Evidence
For each piece of evidence, provide:
- File path and line number
- What was observed
- How it supports the hypothesis

### Suspected Root Cause
- Location: [file:line]
- Mechanism: [how the bug manifests]
- Trigger: [what conditions cause it]

### Confidence
[High/Medium/Low] — [reason]

### Alternative Hypotheses Considered
- [hypothesis] — rejected because [reason]
PROMPT_EOF
)"
```

Save Agent B's output:
```bash
# Codex companion output is captured from stdout
# Save alongside Agent A's findings
```

### Phase 3: Dialectical Convergence Loop

Instead of a single cross-analysis pass, iterate thesis-antithesis-synthesis rounds until the root cause diagnosis stabilizes.

#### Round Structure

```
Round N:
  THESIS     = Current hypothesis set (Round 1: Agent A + Agent B independent hypotheses)
  ANTITHESIS = Attack every hypothesis — attempt to disprove with counter-evidence
  SYNTHESIS  = Merge surviving hypotheses; form refined diagnosis
  
  IF synthesis == previous synthesis (same root cause, same evidence) → CONVERGED
  ELSE → thesis := synthesis, go to Round N+1
  
  HARD LIMIT: 3 rounds maximum
```

#### Round 1: Initial Cross-Analysis

**Antithesis (Attack Phase):**

For each hypothesis, attempt to disprove:

| Question | If Yes | If No |
|----------|--------|-------|
| Do hypotheses agree on root cause? | High confidence — but verify shared evidence isn't circular | Examine which evidence is stronger |
| Can Agent A's hypothesis explain Agent B's evidence? | Strengthens A | Weakens A or reveals partial cause |
| Can Agent B's hypothesis explain Agent A's evidence? | Strengthens B | Weakens B or reveals partial cause |
| Is either hypothesis unfalsifiable? | Reject it — demand file:line proof | Proceed |
| Could both be partial causes? | Consider interaction effects | Pick the better-supported one |
| Does either hypothesis have counter-evidence? | Downgrade or reject | Proceed |

**For contested hypotheses, use Codex for a targeted re-investigation:**
```bash
node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" task "$(cat << 'TASK_EOF'
Two debugging agents produced conflicting hypotheses for the same bug.

Hypothesis A: [Agent A's hypothesis]
Evidence A: [Agent A's evidence]

Hypothesis B: [Agent B's hypothesis]  
Evidence B: [Agent B's evidence]

Your job:
1. Examine both hypotheses against the actual code
2. Determine which (or neither, or both) is correct
3. Provide file:line evidence for your conclusion
4. If neither is correct, propose a third hypothesis with evidence
TASK_EOF
)"
```

**Synthesis:**

```bash
cat << 'SYNTH_EOF' > /tmp/debug-synthesis-round-1.md
## Synthesis — Round 1

### Surviving Hypothesis
[The hypothesis that survived adversarial challenge]
- Location: [file:line]
- Mechanism: [refined understanding]
- Combined evidence: [merged from both agents]

### Rejected Hypotheses
| Hypothesis | Source | Rejected Because |
|-----------|--------|------------------|

### Unresolved Questions
- [Any aspect still under debate]

### Convergence Status
[CONVERGED / NOT CONVERGED — reason]
SYNTH_EOF
```

#### Round 2+ (if not converged)

Feed the synthesis back as new thesis:

1. **Unresolved questions**: Targeted code reading or Codex task to answer specific questions
2. **Refined hypothesis**: Re-examine with new evidence
3. **Produce new synthesis**: Check convergence

#### Convergence Criteria

The loop converges when ALL of the following are true:
- A single root cause is identified with file:line evidence from both agents
- No unresolved contradictions between agents' evidence
- The mechanism explains ALL observed symptoms
- Counter-evidence has been addressed (refuted or incorporated)

### Phase 4: Fix Implementation

Only after Phase 3 produces a converged root cause:

1. Write a failing test that reproduces the bug
2. Implement the minimal fix at the identified location
3. Verify the failing test now passes
4. Run the full test suite to check for regressions
5. Use Codex adversarial review to validate the fix:

```bash
# Use the plugin's adversarial review for fix validation
node "${CLAUDE_PLUGIN_ROOT}/scripts/codex-companion.mjs" adversarial-review --wait "Validate this bug fix. Root cause was: [converged root cause]. Verify the fix is minimal, correct, and introduces no regressions."
```

Codex returns structured JSON with verdict + findings. If verdict is `needs-attention`, address the findings before proceeding.

## Escalation Rules

- If dialectical loop does not converge after 3 rounds: present the current state to the user with the unresolved contradictions clearly stated. Let the user decide direction.
- If no hypothesis has file:line evidence after Phase 2: step back and question assumptions about WHERE the bug is (dependency, config, environment).
- If fix attempts fail 3 times: the bug model is wrong. Restart from Phase 1 with broader scope.
- If Codex is unavailable: fall back to single-agent mode with self-adversarial analysis (explicitly argue against your own hypothesis before accepting it).

## Anti-Patterns

| Anti-Pattern | Correct Approach |
|---|---|
| Fixing the symptom without root cause | Always trace to the source via convergence |
| Trusting one agent over the other by default | Dialectical process treats both equally |
| Adding try/catch to suppress errors | Fix the cause, not the symptom |
| Changing multiple things at once | One fix, one test, one verification |
| Skipping dialectical rounds when agents agree | Shared blind spots exist — always run antithesis |
| Running more than 3 convergence rounds | Diminishing returns — escalate to user |
| Accepting a hypothesis without counter-evidence check | Every hypothesis must survive an attempt to disprove it |

## Companion Skills

- **systematic-debugging** — The 4-phase root cause methodology. Each agent should follow this internally during Phase 2.
- **codex:rescue** — Plugin command for delegating targeted investigation tasks to Codex.
- **codex:adversarial-review** — Plugin command for validating the final fix.
