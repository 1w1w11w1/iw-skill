---
name: iwlearn
description: Distill reusable rules or skills from recent user corrections, constraints, or successful resolutions, and prune/compact bloated rules. Use when the user asks to remember, persist, learn, or slim down rules/skills (e.g. "/iwlearn", "/iwlearn prune", "记下来", "沉淀成规则/skill", "规则瘦身").
---

# iwlearn

Maintain a lean, high-signal set of rules and skills—never let global instructions grow unchecked. Do **not** modify any rule or skill file until the user explicitly approves your proposal.

## Mode Selection
- **Capture (default)**: Extract reusable behavior from the current conversation.
- **Prune (`prune` / "规则瘦身" / "精简规则")**: Audit existing global rules to merge, demote, or retire entries.

## 1. Identify What to Learn (Capture)
1. **Analyze user messages**: Prioritize explicit corrections, constraints, overrides, and rejections (e.g., "no", "instead", "don't do X", "check Y first").
2. **Isolate the pivotal change**: Compare failed attempts against the resolution that worked to find the exact behavioral shift.
3. **Apply the global admission gate**: Only propose adding to **global rules** if at least one holds:
   - The user explicitly asked to persist it globally;
   - The same mistake happened **2+ times**;
   - A single slip has severe impact (security boundary, data loss, unwanted external action).
   Otherwise, route it to project rules, an on-demand skill, or skip it.
4. **Exit early if nothing new**: If the conversation did not reveal a genuinely reusable behavior or constraint, state that briefly and stop without proposing edits.

## 2. Three-Tier Routing (Keep the Global Tier Tiny)
1. **Global Rules** (always loaded — *strict budget*): Only cross-project invariants and hard guardrails. Keep under a tight personal budget (~30–50 lines or ~1,500 words, well below the host's hard cap).
2. **Project Rules** (repo-scoped, e.g. `AGENTS.md`): Repo conventions, paths, commands, and local boundaries.
3. **Skills** (on-demand, e.g. `skills/<name>/SKILL.md`): Multi-step workflows, checklists, command/flag recipes, and domain runbooks. Only the `description` sits in context until invoked.

## 3. Merge, Replace, or Prune (Zero Unchecked Growth)
- **Merge before appending**: Prefer rewriting an existing line to absorb the lesson (net +0 lines).
- **One-in, one-out at budget**: When a global rule file is near or over the personal budget (or already near host limits), you must also propose merging, demoting (to project rules or a skill), or deleting an older/lower-value entry before adding a new one.
- **Create new only when needed**: Create a new file only when no existing rule/skill fits, or when splitting an oversized file.

## 4. Prune Mode Checklist
When invoked to slim down existing rules, scan the target rule file and classify each entry as:
- **Keep**: Active, cross-project guardrail that prevents real recurring mistakes.
- **Merge / tighten**: Redundant or wordy items that collapse into one crisp line.
- **Demote**: Project-specific items (move to repo rules) or procedures/templates (move to a skill).
- **Retire**: Outdated rules or behaviors the model already follows reliably by default.

## 5. Mandatory Proposal Workflow
Never edit configuration, rule, or skill files immediately.

1. **Inspect host conventions**: Check the host's customization docs (if available) and existing global/workspace rule and skill files (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `SKILL.md`, etc.) for exact paths, frontmatter schema, naming, tone, and limits.
2. **Draft a concise proposal** containing:
   - **Mode, tier & target**: Capture vs. Prune, L1/L2/L3 tier, exact file path, and line/byte count before → after.
   - **Evidence**: Which correction or repeated pattern supports each addition, merge, demotion, or deletion.
   - **Exact diff / content**: Precise text to add, edit, move, or remove (include net line delta).
   - **Explicit exclusions**: One-off task facts or trivial preferences intentionally left out.
3. **Wait for explicit approval**: Present the proposal directly (or via the host's reviewable artifact mechanism if available) and stop. Apply edits only after approval.
4. **Verify after applying**: Confirm valid Markdown/frontmatter, no duplicate entries, and that the file stayed within budget; report the exact path and net size change.
