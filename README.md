# iw-skill

个人维护的通用 Agent Skills 仓库，所有 Skill 统一使用 `iw` 前缀避免与各工具内置命令或第三方 Skill 撞名。遵循标准的 `skills/<name>/SKILL.md` 目录约定，可用于 CC Switch、Codex、DSH、Claude Code 和 Antigravity 等工具。

## 目录结构

```text
iw-skill/
├── README.md
└── skills/
    ├── iwlearn/
    │   └── SKILL.md
    └── iwsubtract/
        └── SKILL.md
```

## 已收录 Skills

| Skill | 说明 |
| :--- | :--- |
| [`iwlearn`](./skills/iwlearn/SKILL.md) | 从当前会话的纠正与约束中提炼可复用的 Rule 或 Skill，内置全局预算、三层分流（全局 / 项目 / 按需 Skill）与 `prune` 规则瘦身模式；先出提案、确认后再改。 |
| [`iwsubtract`](./skills/iwsubtract/SKILL.md) | 写代码/重构/评审前走减法决策阶梯，用根因重构替代守卫堆砌，包含 `lite` / `full` / `ultra` 三档强度、防守保留门槛与评审真伪/实测核查。 |

## 使用方式

- **CC Switch**：在 Skills 的「仓库」页签添加 `1w1w11w1/iw-skill` 并刷新（若当前版本不支持自定义仓库 URL，可从 GitHub 下载 ZIP 或本地克隆后通过「导入本机已有」纳管）。
- **Antigravity**：克隆到本地后，在 `~/.gemini/config/skills.json` 的 `entries` 中指向本仓库的 `skills` 目录（或直接指向 CC Switch 的统一目录 `~/.cc-switch/skills`）。
- **Codex / DSH / Claude Code**：将对应工具的 skills 目录指向本仓库的 `skills/`，或用目录联接 / 软链接共享同一份目录。
