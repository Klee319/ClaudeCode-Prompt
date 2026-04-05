# Performance Optimization

## Model Selection Strategy

**Claude Haiku 4.5** (90% of Sonnet capability, 3x cost savings):
- Lightweight agents with frequent invocation
- Pair programming and code generation
- Worker agents in multi-agent systems

**Claude Sonnet 4.5** (Best coding model):
- Main development work
- Orchestrating multi-agent workflows
- Complex coding tasks

**Claude Opus 4.6** (Deepest reasoning):
- Complex architectural decisions
- Maximum reasoning requirements
- Research and analysis tasks

## Time Blindness Mitigation (CRITICAL)

Claude cannot track elapsed time. Without guardrails:
- Will run tests/builds for hours without noticing lack of progress
- Will retry the same failing approach indefinitely

**Countermeasures:**
- Set explicit timeouts on all long-running commands
- After 2-3 failed attempts at the same approach, STOP and reassess strategy
- Use incremental progress checkpoints (but infrequent - avoid context pollution)

## Context Window Management

Avoid last 20% of context window for:
- Large-scale refactoring
- Feature implementation spanning multiple files
- Debugging complex interactions

Lower context sensitivity tasks:
- Single-file edits
- Independent utility creation
- Documentation updates
- Simple bug fixes

### Context Pollution Prevention

- Never pipe large raw output (build logs, test dumps) directly into context
- Log verbose output to files, read only summaries
- Format critical info for efficient parsing (structured, single-line key facts)

## Ultrathink + Plan Mode

For complex tasks requiring deep reasoning:
1. Use `ultrathink` for enhanced thinking
2. Enable **Plan Mode** for structured approach
3. "Rev the engine" with multiple critique rounds
4. Use split role sub-agents for diverse analysis

## Capability Ceiling Awareness

When fixing remaining edge cases at high completion rates (>95%):
- Each fix increasingly risks breaking existing functionality
- "Tests pass" does NOT guarantee deep correctness
- Know when to **delegate** to specialized tools rather than brute-force with LLM
- If 3+ attempts at a fix each break something else, escalate to user or change strategy

## Build Troubleshooting

If build fails:
1. Use /build-resolver skill
2. Analyze error messages
3. Fix incrementally
4. Verify after each fix
