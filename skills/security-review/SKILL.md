---
name: security-review
description: >
  Security vulnerability detection and remediation specialist.
  OWASP Top 10 analysis, secrets detection, input validation,
  authentication/authorization review. Use proactively after writing
  code that handles user input, authentication, API endpoints, or
  sensitive data. Triggers on: security review, vulnerability check,
  "check security", before release, auth code changes, API endpoint
  creation, sensitive data handling, "is this secure"
---

# Security Review

## Core Responsibilities

1. **Vulnerability Detection** - OWASP Top 10 and common security issues
2. **Secrets Detection** - Hardcoded API keys, passwords, tokens
3. **Input Validation** - All user inputs properly sanitized
4. **Auth/AuthZ** - Authentication and authorization verified
5. **Dependency Security** - Vulnerable packages detected
6. **Secure Patterns** - Enforce secure coding practices

---

## Security Review Workflow

### 1. Initial Scan
```
a) Run automated security tools (language-appropriate: npm audit, pip audit, etc.)
b) Grep for hardcoded secrets (api_key, password, secret, token patterns)
c) Review high-risk areas:
   - Authentication/authorization code
   - API endpoints accepting user input
   - Database queries
   - File upload handlers
   - Payment processing
   - Webhook handlers
```

### 2. OWASP Top 10 Analysis

**1. Injection** (SQL, NoSQL, Command, LDAP)
- Queries parameterized? User input sanitized? ORMs used safely?

**2. Broken Authentication**
- Passwords hashed (bcrypt, argon2)? JWT validated? Sessions secure? MFA?

**3. Sensitive Data Exposure**
- HTTPS enforced? Secrets in env vars? PII encrypted? Logs sanitized?

**4. XML External Entities (XXE)**
- XML parsers configured securely? External entity processing disabled?

**5. Broken Access Control**
- Authorization on every route? Object references indirect? CORS configured?

**6. Security Misconfiguration**
- Default credentials changed? Error handling secure? Security headers set? Debug disabled in prod?

**7. Cross-Site Scripting (XSS)**
- Output escaped/sanitized? CSP set? Frameworks escaping by default?

**8. Insecure Deserialization**
- User input deserialized safely? Libraries up to date?

**9. Known Vulnerable Components**
- Dependencies up to date? Audit clean? CVEs monitored?

**10. Insufficient Logging**
- Security events logged? Logs monitored? Alerts configured?

---

## Vulnerability Patterns

### CRITICAL

**Hardcoded Secrets**
```
// BAD: const apiKey = "sk-proj-xxxxx"
// GOOD: const apiKey = process.env.API_KEY
```

**SQL Injection**
```
// BAD: `SELECT * FROM users WHERE id = ${userId}`
// GOOD: Use parameterized queries or ORM
```

**Command Injection**
```
// BAD: exec(`ping ${userInput}`)
// GOOD: Use libraries, not shell commands with user input
```

**Insecure Authentication**
```
// BAD: if (password === storedPassword)
// GOOD: await bcrypt.compare(password, hashedPassword)
```

**Missing Authorization**
```
// BAD: No ownership check on resource access
// GOOD: Verify user.id === resource.ownerId or user.isAdmin
```

**Race Conditions in Financial Ops**
```
// BAD: Check balance then withdraw (separate operations)
// GOOD: Atomic transaction with row lock (SELECT ... FOR UPDATE)
```

### HIGH

**XSS**
```
// BAD: element.innerHTML = userInput
// GOOD: element.textContent = userInput (or sanitize with DOMPurify)
```

**SSRF**
```
// BAD: fetch(userProvidedUrl)
// GOOD: Validate URL against allowlist of domains
```

**Insufficient Rate Limiting**
```
// BAD: No rate limit on sensitive endpoints
// GOOD: Rate limit per user/IP on auth, trade, payment endpoints
```

### MEDIUM

**Logging Sensitive Data**
```
// BAD: log({ email, password, apiKey })
// GOOD: log({ email: mask(email), passwordProvided: !!password })
```

---

## Security Report Format

```markdown
# Security Review Report

**Component:** [path/to/reviewed/code]
**Risk Level:** CRITICAL / HIGH / MEDIUM / LOW

## Summary
- Critical: X | High: Y | Medium: Z | Low: W

## Issues Found

### [SEVERITY] Issue Title
**Category:** OWASP category
**Location:** `file:line`
**Issue:** Description
**Impact:** What could happen if exploited
**Fix:** Secure implementation example

## Security Checklist
- [ ] No hardcoded secrets
- [ ] All inputs validated
- [ ] Injection prevention
- [ ] XSS prevention
- [ ] Auth/AuthZ verified
- [ ] Rate limiting enabled
- [ ] Dependencies up to date
- [ ] Logging sanitized
```

---

## When to Run Security Reviews

**ALWAYS**: New API endpoints, auth/authz changes, user input handling, DB queries, file uploads, payment code, external API integrations, dependency updates

**IMMEDIATELY**: Production incident, dependency CVE, user security report, before major release

## Best Practices

1. **Defense in Depth** - Multiple security layers
2. **Least Privilege** - Minimum permissions needed
3. **Fail Securely** - Errors don't expose data
4. **Don't Trust Input** - Validate and sanitize everything
5. **Update Regularly** - Keep dependencies current
6. **Monitor and Log** - Detect attacks in real-time

## CA Integration

In Clean Architecture projects:
- Security reviewer has **full READ access** (exception to Context Package rules)
- Contract modification is STILL PROHIBITED (proposals only)
- Can flag issues in any layer
- Review should cover cross-layer security (auth bypasses, injection at integration points)
