# Testing Requirements

## Minimum Test Coverage: 80%

Test Types (ALL required):
1. **Unit Tests** - Individual functions, utilities, components
2. **Integration Tests** - API endpoints, database operations
3. **E2E Tests** - Critical user flows

## Test-Driven Development

MANDATORY workflow:
1. Write test first (RED)
2. Run test - it should FAIL
3. Write minimal implementation (GREEN)
4. Run test - it should PASS
5. Refactor (IMPROVE)
6. Verify coverage (80%+)

## Test Output Design (for AI Consumption)

Test output is consumed by Claude, not humans. Design accordingly:

1. **Grep-friendly errors**: `ERROR:` and key info on the **same line** (not multi-line stack traces first)
2. **Minimize context pollution**: Never dump thousands of bytes of raw output into context
3. **Pre-compute summaries**: Write pass/fail counts and failure lists to a summary file
4. **Fast mode default**: For large suites, run 1-10% random samples per session. Full suite runs periodically or in CI

## Regression Prevention

When fixing bugs or adding features at high pass rates (>95%):
- New commits MUST pass existing tests before merge
- Dedicated CI pipeline for regression detection
- Avoid "fixing forward" - one fix breaking three others is net negative

## Troubleshooting Test Failures

1. Use /tdd-guide skill
2. Check test isolation
3. Verify mocks are correct
4. Fix implementation, not tests (unless tests are wrong)
