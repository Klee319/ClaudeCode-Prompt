# Coding Style

## Immutability (CRITICAL)

ALWAYS create new objects, NEVER mutate:

```
// WRONG: Mutation
function update(obj, key, value) {
  obj[key] = value  // MUTATION!
  return obj
}

// CORRECT: Immutability
function update(obj, key, value) {
  return { ...obj, [key]: value }
}
```

## File Organization

MANY SMALL FILES > FEW LARGE FILES:
- High cohesion, low coupling
- 200-400 lines typical, 800 max
- Extract utilities from large components
- Organize by feature/domain, not by type

## Error Handling

ALWAYS handle errors comprehensively:
- Catch specific error types
- Provide user-friendly error messages
- Log enough context for debugging
- Never swallow errors silently

## Input Validation

ALWAYS validate user input at system boundaries:
- Use schema validation libraries (zod, joi, etc.)
- Validate early, fail fast
- Return clear validation error messages

## Code Quality Checklist

Before marking work complete:
- [ ] Code is readable and well-named
- [ ] Functions are small (<50 lines)
- [ ] Files are focused (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Proper error handling
- [ ] No debug statements (console.log, print, etc.)
- [ ] No hardcoded values
- [ ] No mutation (immutable patterns used)
