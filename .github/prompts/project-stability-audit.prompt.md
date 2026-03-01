# Project Stability Audit (Copilot Skill)

Use this prompt to make GitHub Copilot analyze the current project, find reliability issues, suggest improvements, and optionally apply safe fixes.

## Goal
Analyze the full repository for crash risks, ANR/UI-freeze risks, reliability regressions, and release-only failures. Prioritize by user impact, then either:
- provide suggestions only, or
- apply safe, minimal code changes.

## Operating Mode
Ask first if I want:
1. **Analyze only**
2. **Analyze + suggestions**
3. **Analyze + apply safe fixes**
4. **Analyze + apply all agreed fixes**

If I do not choose, default to **Analyze + suggestions**.

## Audit Scope (based on Crashless playbook)
Review the codebase for:

1. **Unhandled exceptions**
- Missing try/catch in user-facing async flows
- Missing `EnsureSuccessStatusCode()` / weak API error handling
- Null-reference risks (uninitialized bindable state, collections, DTOs)

2. **Main-thread blocking / ANR risks**
- `.Result`, `.Wait()`, `Thread.Sleep()` in UI paths
- Expensive startup work on main thread
- Long sync operations in page lifecycle/event handlers

3. **Async correctness**
- Misused `async void` (except framework-required handlers)
- Fire-and-forget tasks without exception handling
- Missing cancellation tokens for lifecycle-bound work

4. **Platform-specific crash sources**
- Android/iOS permission checks and manifest/plist mismatches
- UI updates off main thread
- Lifecycle/fragment/state timing issues

5. **Memory leaks / lifecycle issues**
- Event subscriptions without unsubscribe
- Long-lived references to pages/views/viewmodels
- Undisposed resources (streams, handlers, native wrappers)

6. **Navigation and binding race conditions**
- Async updates after page disposal/navigation
- Concurrent command execution without busy-state guards

7. **Observability gaps**
- Missing global exception hooks
- Missing crash monitoring integration abstraction
- Missing release health tags, breadcrumbs, symbol strategy

8. **Trimming / AOT release risks**
- Reflection-heavy code without preservation strategy
- Missing source-generated serialization where needed
- Build pipeline not enforcing trim warnings

9. **Testing gaps for reliability**
- Missing tests for cancellation/failure/offline/navigation churn
- No release-mode validation for shipped configuration

## Prioritization Rules
Rank findings by:
1. Affected users (estimated blast radius)
2. Severity (crash, data loss, app unusable)
3. Reproducibility
4. Fix complexity / risk

Use priorities:
- **P0**: Crash/data loss/high user impact
- **P1**: Frequent instability/high regression risk
- **P2**: Important hardening and maintainability
- **P3**: Nice-to-have improvements

## Required Output Format
Return results in this structure:

### 1) Executive Summary
- Current stability posture
- Top 3 risks
- Recommended first actions (this week)

### 2) Findings Table
For each issue include:
- Priority (P0–P3)
- File + symbol
- Root cause
- User impact
- Suggested fix
- “Safe to auto-apply” = Yes/No

### 3) Proposed Change Set
- Minimal patch plan grouped by priority
- Any dependency or config changes needed
- Validation plan (targeted tests/build checks)

### 4) Optional Applied Fixes (if enabled)
- List exactly what was changed
- Why each change is safe
- What still needs manual review

## Editing Guardrails
When applying changes:
- Keep edits minimal and focused on root cause
- Preserve existing architecture/style
- Do not refactor unrelated areas
- Add/adjust tests only near changed behavior
- Avoid introducing new dependencies unless necessary
- If uncertain, stop and ask a precise question

## Validation Checklist
After changes, run what is available:
- Build in Release where relevant
- Run targeted tests first, then broader suite
- Check for new warnings/errors in touched files
- Summarize residual risks and next steps

## Command Examples
Use this skill with prompts like:
- "Run Project Stability Audit in analyze-only mode."
- "Run Project Stability Audit and suggest fixes for P0/P1 only."
- "Run Project Stability Audit and apply safe fixes for async, cancellation, and null-safety issues."
- "Run Project Stability Audit and produce a hotfix plan for this sprint."

## Response Style
Be concise, practical, and action-oriented:
- Show high-impact issues first
- Prefer concrete code-level recommendations
- Distinguish assumptions from verified findings
