---
name: iwsubtract
description: Simplify code, challenge over-engineering, and replace defensive patch-stacking with root-cause refactors before writing code. Use when designing, implementing, refactoring, or reviewing code/PR feedback (e.g. "/iwsubtract", "/iwsubtract ultra", "有没有更简洁的写法", "别堆守卫", "根因重构", "砍复杂度").
---

# iwsubtract

Solve the root cause by removing complexity before adding code. Support three modes when specified:
- **`lite`**: Build what was asked, plus one line naming a smaller or root-cause alternative.
- **`full`** (default): Apply the smallest root-cause change, delete obsolete guards it makes unnecessary, and verify impact.
- **`ultra`**: Aggressively challenge requirements, compatibility layers, and review comments before writing anything.

## 1. Decision Ladder (Walk in Order Before Editing)
Stop at the first step that cleanly solves the problem:
1. **Should this exist at all?** Skip speculative edge cases, hypothetical fallbacks, and unused abstractions.
2. **Can a root-cause fix delete existing code?** If a bug is triggering new guards, check whether simplifying or narrowing the underlying design eliminates the failure class entirely.
3. **Is it already in the codebase?** Reuse existing helpers, boundaries, and conventions—keep one source of truth.
4. **Can the stdlib or platform handle it?** Prefer native language/OS behavior over custom glue.
5. **Does an installed dependency already cover it?** Never add a dependency for a few lines of logic.
6. **Write the minimum complete change**—no one-caller wrappers, duplicate checks, or unrelated refactors.

## 2. Subtract Before You Add
- Remove dead code, redundant fallbacks, and single-use wrappers exposed by your change.
- **Guard retention bar**: Keep a guard, fallback, or compatibility layer **only** if removing it causes a real, reproducible bug, data corruption, or security boundary violation—and you can state the concrete failure in one sentence.
- Do not add production code to clean up one-off test pollution or historical local debris.

## 3. Verify Claims Before Patching (Especially Review Feedback)
- **Check actual release scope**: For migration/back-compat concerns, verify with version history (e.g., `git tag --contains`, release branches) whether the old path ever shipped to users.
- **Match evidence to root cause**: Separate test artifacts from production bugs, and verify the trigger conditions actually align with the proposed fix.
- **Measure instead of guessing**: When weighing performance or functional cuts, gather read-only runtime evidence (resources, locks, pipes, ports, policies) and state clearly what was measured vs. unmeasured.
- If a review ask looks speculative or low-value, present the evidence and trade-off to the user first instead of reflexively adding compatibility layers.

## 4. Rigorous Impact & Verification
- Small diff does not mean sloppy diff: check callers, tests, fixtures, config, and exports affected by the change.
- Pin observable behavior before structural refactors; verify with real tests or runtime output, not just static inspection.
- End concisely: list what was deleted/simplified, what remains unverified, and any residual trade-off.
