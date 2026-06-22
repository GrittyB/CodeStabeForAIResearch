---
name: cs
description: CodeStable 工作流根入口，把诉求路由到对应 cs-* 子技能。触发：用户只输入 `cs`、说"介绍一下 codestable"、"该用哪个技能"。本技能只做路由不做事。
---

# cs

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

本技能负责接住开放式输入，弄清意图，路由到对的子技能。不写 spec、不读写产物。

---

## 启动扫描

1. `Glob .codestable/` — 不存在则提示先 `cs-onboard`
2. 读 attention.md + Glob features/issues/roadmap 看进行中的工作
3. 匹配用户意图到路由表

---

## 路由表

| 用户诉求 | 路由 |
|---|---|
| 仓库没有 `.codestable/` | `cs-onboard` |
| 想法模糊 / "先聊聊" | `cs-brainstorm` |
| 新功能 / "加个 X" | `cs-feat` |
| Bug / 异常 / 报错 | `cs-issue` |
| 重构（行为不变） | `cs-refactor` / `cs-refactor-ff` |
| 审计扫描 / "有哪些问题" | `cs-audit` |
| 需求文档 | `cs-req` |
| 架构文档 | `cs-arch` |
| 大需求拆解 / 模块拆分 | `cs-roadmap` |
| 经验/决策/调研/踩坑 → 记录 | `cs-memo` |
| 一两行项目注意事项 → 常驻提示 | `cs-note` |
| 流程中间问"下一步" | 路由到 `cs-feat` / `cs-issue`，由其判断阶段 |

### 判断要点

- **大需求误当 feature** — "权限系统"这类 → `cs-brainstorm` 或 `cs-roadmap`，不是 `cs-feat`
- **"改一下 X"** — bug（表现错了）→ `cs-issue`；需求变更（策略变了）→ `cs-req` + `cs-feat`
- **进行中的工作** — 看到已有目录就提一句问续作还是开新的
- **memo 类型选择** — 踩坑(pitfall) / 方法技巧(method) / 已拍板决策(decision) / 代码调研(investigation)，判不出让 cs-memo 自己分

---

## 介绍模式

用户想了解体系时：

1. 一句话：CodeStable 是 AI 编码工作流，编排软件生命周期
2. 目录结构 + 三条流程（feat/issue/refactor）
3. 问"你现在最想从哪开始？" — 新功能/bug/还没接入

不一次倒出全部。问到具体的再展开。

---

## 退出

告诉用户下一步触发哪个 `cs-*`（一句话理由），不做事。
