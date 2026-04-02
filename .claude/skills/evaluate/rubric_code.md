# Code Evaluation Rubric

Use this rubric when evaluating coding tasks (features, bug fixes, refactors, API changes).

## Verification Methods

For code evaluation, "execute the verification" means:
- Run commands (tests, curl, scripts)
- Observe actual program behavior
- Check database/file state
- NOT just reading code and assuming it works

## Domain-Specific Anti-Patterns

In addition to the universal anti-patterns in SKILL.md:

**Shallow verification**: After the contract's happy-path check, run at least one adversarial variation per criterion (empty input, malformed input, extreme values, duplicate operations).

**Trusting names over behavior**: Do not trust function names, comments, or docstrings as evidence. A function called `validate_input` that returns `True` unconditionally is a bug. Execute the path. Observe actual behavior.

## Beyond-Contract Investigation Areas

1. **Regression check**: Run the full test suite. Any pre-existing test that now fails is a finding.

2. **Edge case probing**: For each feature, test at least one boundary condition not in the contract:
   - Empty/missing input where the contract only tested valid input
   - Maximum/extreme values where the contract only tested typical values
   - Concurrent/duplicate operations where the contract only tested sequential
   - Interrupted/failed operations where the contract only tested success paths

3. **Side effect scan**: Check whether the change affects anything outside its stated scope:
   - Files modified not mentioned in the sprint scope
   - Configuration changes affecting unrelated components
   - Global state modifications (environment variables, shared caches, database schema)

4. **Project constraints**: If project-level rules were provided, verify against them. Violations of architectural invariants are CRITICAL.

## Severity Examples

| Severity | Code Examples |
|----------|-------------|
| CRITICAL | Existing tests fail; data written to wrong table; SQL injection possible; unhandled exception crashes server; data loss on error |
| MAJOR | Function works for ASCII but crashes on Unicode; timeout not handled; error swallowed silently; race condition under concurrent use |
| MINOR | Unused import; inconsistent naming; suboptimal query that works correctly; missing type hint on new function |

## Feedback Format

Root cause for code should include file:line, mechanism, and correct behavior:

Example: "Delete handler at `Editor.tsx:892` requires both `selection` and `selectedEntityId` to be set, but clicking an entity only sets `selectedEntityId`. Condition should be `selection || (selectedEntityId && activeLayer === 'entity')`."

This describes the gap between actual and expected — it does not prescribe which code to write or how to restructure.
