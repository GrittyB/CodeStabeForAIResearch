---
name: cs-req
description: 维护 `.codestable/requirements/` 下的能力愿景文档。三种模式 draft / backfill / update。触发：design 阶段起草愿景、acceptance 阶段落档，或用户说"补一份 req"、"先把愿景写下来"。
---

# cs-req

`.codestable/requirements/` 是项目的能力清单 — 每份描述一个能力因什么问题而产生、怎么解决、边界在哪。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

> 规范见 `.codestable/reference/conventions.md`。示例见同目录 `reference.md`。

**三层时间深度**：`draft`（愿景，还没实现）→ `current`（在跑）→ `outdated`（已移除）。draft→current 主路径是 feature-acceptance。

---

## 模式

| 模式 | 场景 |
|---|---|
| `draft` | 新能力愿景，还没实现 |
| `backfill` | 已在跑但没写过 req，直接落 `current` |
| `update` | 刷新已有 req（含 draft→current 升级） |

每次只动一份。纯重构/技术债不强制要 req。

---

## 工作流

### 1. 锁定目标

模式 + slug + 范围。一份 req 描述一个能力。

### 2. 读取材料

VISION.md + 其他 req + 用户素材 + 相关 arch/compound/feature。

### 3. 一次性起草

按下面文档结构写完整初稿（不分批）。

### 4. 自查

语气人话？标题平铺？用户故事够具体？没塞实现细节？边界写了？pitch 去技术化？

### 5. 用户 review

### 6. 写入 + 索引

写入 `requirements/{slug}.md`，更新 `VISION.md` 索引。update 有结构性改动加变更日志。

---

## 文档结构

```yaml
---
doc_type: requirement
slug: {slug}
pitch: {一句话去技术化，可当宣传词}
status: current | draft | outdated
last_reviewed: YYYY-MM-DD
implemented_by: []   # architecture doc slug
tags: []
---
```

```markdown
# {标题 — 直接说能力是什么}

## 用户故事
- 作为 {角色/处境}，我希望 {能做什么}，而不是 {现在怎么难受}
（2-4 条，每条要能想象具体场景）

## 为什么需要
一段短的，讲痛点。非技术读者能读懂。

## 怎么解决
一段短的，讲能力怎么工作。不写实现细节。

## 边界
- 它不管什么
- 什么情况下别用它
- 前提条件

## 变更日志（update 才有）
- YYYY-MM-DD：{一句话}
```

对于研究项目，用户故事可以替换为假设/评估框架：
- "当研究 {X} 时，我需要 {能力 Y}，否则 {痛点 Z}"

---

## 边界

- 语气人话不是 PRD — 字段堆/上课腔不行
- 不写实现细节 — 涉及实现移到 architecture
- 不替用户编用户故事 — 必须来自用户素材或可追溯场景
- 不改代码/architecture — 问题记"观察项"
