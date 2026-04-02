# Sprint Contract Reference

## What Is a Sprint Contract

A sprint contract defines "done" for a chunk of work BEFORE implementation begins. The builder builds against it. The evaluator grades against it. Neither party can change it mid-sprint.

The contract does not say HOW to build. It defines WHAT success looks like, in terms that can be verified by running commands, observing behavior, or checking state.

Source: Anthropic's harness architecture for long-running agents (Planner-Generator-Evaluator pattern). The sprint contract prevents: (1) the builder declaring "done" against shifting standards, and (2) the evaluator moving goalposts after the fact.

## When to Use

Use for any task that will be evaluated by a separate agent/reviewer, any multi-hour build session, or any feature spanning multiple files.

Skip for trivial bug fixes, config changes, and one-line patches.

## Template

### Sprint: [Descriptive title]

**Context**: [1-3 sentences. What problem this sprint solves and why.]

**Scope**: [What this sprint delivers. Draw clear boundaries.]

**Not in scope**: [What is explicitly excluded.]

### Acceptance Criteria

Each criterion must be testable, specific, and binary (pass/fail). Order by priority.

1. [What must be true when done]
   Verify: [Exact command, API call, query, or observation]

2. [What must be true when done]
   Verify: [Exact command, API call, query, or observation]

### Negative Criteria

At least one required.

N1. [No regressions / no data loss / no breaking changes]
    Verify: [How to confirm]

### Deliverables

- [ ] Code committed to branch
- [ ] [Tests, config, documentation — only what this sprint requires]

## Writing Good Criteria

| Good | Bad |
|------|-----|
| POST /api/items with empty body returns 400 with "body is required" | API handles errors correctly |
| Processing 1000 items completes in under 60 seconds | Performance is acceptable |
| When DB connection drops mid-op, partial writes are rolled back | Error handling is robust |
| Running function twice with same input produces identical results | Function is idempotent |

Each criterion has exactly one verification method. If you need multiple checks, split into multiple criteria.

## Sizing Guide

| Complexity | Criteria | Notes |
|-----------|---------|-------|
| Bug fix | 3-5 | Fix + regression + edge case |
| Small feature | 5-8 | Core + errors + integration |
| Medium feature | 8-15 | Per-component + integration + performance |
| Large feature | 15-25 | Consider splitting into multiple sprints |
| Refactor | 5-12 | Behavior preservation is primary |

## Rules

1. **Immutable during sprint.** Scope change = stop and renegotiate.
2. **WHAT, never HOW.** Criteria define behavior, not implementation.
3. **At least one negative criterion.** Don't forget "what must not break."
4. **Verification must be executable.** Can't write the check = criterion too vague.
5. **Evaluator grades against THIS contract.** Out-of-scope issues are informational only.
6. **Builder knows evaluation will happen.** Tell the builder their work will be independently evaluated. This improves output quality.
7. **3-cycle limit.** If evaluator fails the same sprint 3 times, escalate to human. Either criteria need renegotiation or the task exceeds model capability.

## Example

### Sprint: User Authentication Endpoints

**Context**: App needs login/logout. Frontend form is a separate sprint. This covers backend API + token management.

**Scope**: POST /auth/login and POST /auth/logout with JWT sessions.

**Not in scope**: Frontend UI, password reset, OAuth, rate limiting, account lockout.

### Acceptance Criteria

1. POST /auth/login with valid credentials returns 200 with token
   Verify: curl -X POST /auth/login -d '{"email":"test@test.com","password":"correct"}' — status 200, token present

2. POST /auth/login with wrong password returns 401 with generic error
   Verify: curl with wrong password — 401, message does not reveal whether email exists

3. POST /auth/login with missing fields returns 400 with field-level errors
   Verify: curl with empty body — 400 with specific field errors

4. Token expires after configured duration (default 24h)
   Verify: decode JWT, check exp claim ~24h from now

5. POST /auth/logout invalidates the session
   Verify: after logout, same token on protected endpoint returns 401

6. Passwords never appear in logs or responses
   Verify: grep logs for test password — must not appear

### Negative Criteria

N1. All existing endpoints continue to function
    Verify: full test suite — zero new failures

N2. No plaintext passwords in database
    Verify: query users table — hashed values only

### Deliverables

- [ ] Code on feature/auth branch
- [ ] Tests covering criteria 1-6, N1-N2
- [ ] Token expiration env var in .env.example
