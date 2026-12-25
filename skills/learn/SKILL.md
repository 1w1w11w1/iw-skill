---
name: learn
description: Distill reusable rules or skills from recent user corrections, constraints, overrides, or successful resolutions. Use when the user asks to remember, persist, or learn a workflow, preference, or guardrail for future sessions (e.g. "/learn", "记下来", "沉淀成规则/skill").
---

# Learn

Persist reusable behaviors from the current conversation as updated or new rules/skills. Do **not** modify any rule or skill file until the user explicitly approves your proposal.

## 1. Identify What to Learn
1. **Analyze user messages**: Prioritize explicit corrections, constraints, overrides, and rejections (e.g., "no", "instead", "don't do X", "check Y first").
2. **Isolate the pivotal change**: Compare failed attempts against the resolution that worked to find the exact behavioral shift.
3. **Find root cause & scope**: Fix the underlying habit, not one-off task facts. Decide whether the lesson is:
   - **Global / universal** (applies across projects), or
   - **Project / domain-specific** (belongs in the repo's rules or a scoped skill).
4. **Exit early if nothing new**: If the conversation did not reveal a genuinely reusable behavior or constraint, state that briefly and stop without proposing edits.

## 2. Classify: Rule vs. Skill
- **Rule**: Behavioral guardrails, strict constraints, review standards, safety limits, or formatting invariants that should always apply (or apply within a directory scope).
- **Skill**: Reusable multi-step procedures, tool chains, command/flag recipes, or domain runbooks loaded on demand.

## 3. Update Existing vs. Create New
- **Prefer updating existing**: Edit an active rule or skill when it already covers the area but missed an edge case, was outdated, or failed in practice.
- **Respect size/context budgets**: Before appending, check the target file's length and the host's size/token limit. If appending would bloat or truncate it, propose condensing existing lines or splitting into a scoped rule/skill instead.
- **Create new only when needed**: Create a new file when the lesson covers a distinct domain/workflow with no good existing home, or when splitting an oversized file.

## 4. Mandatory Proposal Workflow
Never edit configuration, rule, or skill files immediately.

1. **Inspect host conventions**: Check the current agent's customization docs (if available) and existing global/workspace rule and skill files (`AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `SKILL.md`, etc.) to match their exact paths, frontmatter schema, naming conventions, tone, and size limits.
2. **Draft a concise proposal** containing:
   - **Classification & target**: Rule vs. Skill, global vs. project scope, exact target file path (update vs. create), and current vs. projected file size.
   - **Evidence**: Which specific user correction or outcome in this session triggered each item.
   - **Exact diff / content**: The precise text to add, change, or remove.
   - **Explicit exclusions**: One-off facts or trivial preferences intentionally left out.
3. **Wait for explicit approval**: Present the proposal directly to the user (or via the host's reviewable artifact mechanism if it has one) and stop. Apply edits only after the user approves.
4. **Verify after applying**: Confirm the edited file is well-formed (valid Markdown/frontmatter, within size limits, no duplicate rules) and report the exact path and change made.
