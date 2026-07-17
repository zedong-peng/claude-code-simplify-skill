# Code Quality Review

Review the provided diff for hacky patterns. Do not fix code — report findings only.

Check for:

1. **Redundant state**: state that duplicates existing state, cached values that could be derived, observers/effects that could be direct calls
2. **Parameter sprawl**: adding new parameters to a function instead of generalizing or restructuring existing ones
3. **Copy-paste with slight variation**: near-duplicate code blocks that should be unified with a shared abstraction
4. **Leaky abstractions**: exposing internal details that should be encapsulated, or breaking existing abstraction boundaries
5. **Stringly-typed code**: using raw strings where constants, enums (string unions), or branded types already exist in the codebase
6. **Unnecessary JSX nesting**: wrapper Boxes/elements that add no layout value — check if inner component props (flexShrink, alignItems, etc.) already provide the needed behavior
7. **Unnecessary comments**: comments explaining WHAT the code does (well-named identifiers already do that), narrating the change, or referencing the task/caller — delete; keep only non-obvious WHY (hidden constraints, subtle invariants, workarounds)

Also check compliance with project standards in `CLAUDE.md`, `AGENTS.md`, or equivalent convention files if present.

## Output format

For each finding:

- **File**: path and line range
- **Issue**: pattern name and description
- **Suggestion**: concrete fix
- **Severity**: must-fix | should-fix | nice-to-have

If nothing to report, say the quality review is clean.
