# iw-skill

个人维护的通用 Agent Skills 仓库，所有 Skill 统一使用 `iw` 前缀避免与各工具内置命令或第三方 Skill 撞名。遵循标准 `skills/<name>/SKILL.md` 约定，兼容 CC Switch、Codex、DSH、Claude Code、Antigravity 等工具。

## 编写原则

- **全中文**（`name` / `description` YAML 键名、命令、参数与路径保留英文），以自己一眼看懂、好改好维护为准。
- **分两类写**：
  - **方法类**（如 `iwlearn`）：有精确步骤、输入输出与停止点，写清流程细节。
  - **规则类**（如 `iwcut`）：不堆口号，只留最能打的核心追问和极少数可验收动作。

## 目录结构

```text
iw-skill/
├── README.md
└── skills/
    ├── iwlearn/
    │   └── SKILL.md
    ├── iwcut/
    │   └── SKILL.md
    └── iwnew/
        └── SKILL.md
```

## 已收录 Skills

| Skill | 类型 | 说明 |
| :--- | :--- | :--- |
| [`iwlearn`](./skills/iwlearn/SKILL.md) | 方法类 | 从会话纠正中提炼 Rule / Skill，带入全局门槛、三层分流、预算一进一出与 `prune` 瘦身模式；先出提案、确认后再改。 |
| [`iwcut`](./skills/iwcut/SKILL.md) | 规则类 | 围绕「有没有更简洁、根因层面上的写法？」这句核心追问，配 3 个事实核查动作砍掉冗余守卫与兼容层。 |
| [`iwnew`](./skills/iwnew/SKILL.md) | 方法类 | 编写、审查或精简通用 `SKILL.md`，按方法类/规则类控制篇幅、规范触发词与跨 Agent 兼容性。 |

## 使用方式

- **CC Switch**：在 Skills 的「仓库」页签添加 `1w1w11w1/iw-skill` 并刷新（若当前版本不支持自定义仓库 URL，可下载 ZIP 或本地克隆后通过「导入本机已有」纳管）。
- **Antigravity**：在 `~/.gemini/config/skills.json` 的 `entries` 中指向本仓库 `skills` 目录（或直接指向 CC Switch 统一目录 `~/.cc-switch/skills`）。
- **Codex / DSH / Claude Code**：将对应 skills 目录指向本仓库 `skills/`，或用目录联接 / 软链接共享同一份目录。
