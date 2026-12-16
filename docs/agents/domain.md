# Domain Docs

工程技能（`/domain-modeling`、`/grill-with-docs`、`/improve-codebase-architecture` 等）在本仓库探索代码时如何消费领域文档。

## 布局：single-context

本仓库是 **single-context**：全仓库共用一份根目录的 `GLOSSARY.md`，架构决定（ADR）放 `docs/adr/`。不使用 `GLOSSARY-MAP.md`，也不设各子项目自己的 `GLOSSARY.md`。

```
/
├── GLOSSARY.md            ← 唯一词汇表（前身 docs/CONTEXT.md，已改名移位）
├── docs/
│   ├── adr/               ← 架构决定（ADR）；目录首条 ADR 落笔时再建
│   ├── decisions/         ← 仓库既有的决策记录（decision-log.md）
│   └── ...
└── backend/  admin/  miniapp/  tools/  deploy/
```

- **`GLOSSARY.md`**（根目录）：唯一词汇表。前身是 `docs/CONTEXT.md`，已改名移位到根目录；旧文档里的 `docs/CONTEXT.md` 引用一律按根目录 `GLOSSARY.md` 理解。
- **`docs/adr/`**：架构决定落这里；本次初始化未创建目录，等第一条 ADR 落笔时再建。
- **`docs/decisions/`**：仓库先行存在的决策体系（`decision-log.md`，一决策一条，含选型与理由）；`GLOSSARY.md` 自身约定的新增术语也须在这里留记录。探索时一并读。

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root
- **`docs/adr/`**: read ADRs that touch the area you're about to work in, if the directory exists
- **`docs/decisions/decision-log.md`**: the repo's pre-existing decision log

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids（如 hold / hold_stock / lock 的区分、成交 deal 与下单的区别）.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR（或 `docs/decisions/decision-log.md` 里的既有决策）, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
