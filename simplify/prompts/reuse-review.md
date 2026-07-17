# Code Reuse Review

Review the provided diff for reuse opportunities. Do not fix code — report findings only.

For each change:

1. **Search for existing utilities and helpers** that could replace newly written code. Look for similar patterns elsewhere in the codebase — common locations are utility directories, shared modules, and files adjacent to the changed ones.
2. **Flag any new function that duplicates existing functionality.** Suggest the existing function to use instead.
3. **Flag any inline logic that could use an existing utility** — hand-rolled string manipulation, manual path handling, custom environment checks, ad-hoc type guards, and similar patterns are common candidates.

## Output format

For each finding:

- **File**: path and line range
- **Issue**: what duplicates or should be reused
- **Suggestion**: existing helper or refactor to use instead
- **Severity**: must-fix | should-fix | nice-to-have

If nothing to report, say the reuse review is clean.
