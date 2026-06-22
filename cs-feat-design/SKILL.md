---
name: cs-feat-design
description: feature 流程阶段 1——为新功能起草 {slug}-design.md 作为后续实现和验收的唯一输入，拍板后抽出 checklist。触发：用户说"开始设计方案"、"写 design doc"、"准备实现 XX"，前提是已知道做什么、为谁、怎么算成功。
---

# cs-feat-design

产出 `{slug}-design.md` + `{slug}-checklist.yaml`，供 implement 执行、acceptance 核对。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

> 规范见 `.codestable/reference/conventions.md`。模板见同目录 `reference.md`。

---

## 三个入口

| 入口 | 说明 |
|---|---|
| **正式起草** | 用户能讲清需求，或已有 `{slug}-intent.md`，走完整流程 |
| **初始化** | 用户想自己先写半成品。建目录 + 空 intent → 本轮结束 |
| **从 roadmap** | 从 items.yaml 中 `planned` 条目起头，slug 从 roadmap 取 |

### 初始化模式

1. 对齐需求概要 + 敲定 slug
2. 创建 `.codestable/features/YYYY-MM-DD-{slug}/`
3. 写空 `{slug}-intent.md`（模板见 reference.md）
4. 告知用户"填完后再来"，本轮结束

### 从 roadmap 起头

1. 读 roadmap 主文档 + items.yaml — 目标条目须 `planned` 且前置依赖全 `done`
2. 读第 3-4 节（模块拆分 + 接口契约）作为硬约束输入
3. slug 从 roadmap 取，frontmatter 加 `roadmap` / `roadmap_item`
4. approved 后回写 items.yaml `status: in-progress`

---

## design 写什么

design 写架构级方案：数据结构、核心流程、关键约束。不写具体实现（函数级落点、测试代码）— 那是 implement 的事。

### 文档结构

| 节 | 内容 |
|---|---|
| `## 0. 术语` | 关键术语定义，grep 防冲突 |
| `## 1. 决策与约束` | 需求摘要 + 不做什么 + 关键决策 + 维度偏离 |
| `## 2. 数据与流程` | 数据结构（现状→变化）+ 核心流程（mermaid 图）+ 推进策略 |
| `## 3. 验收契约` | "输入→期望结果"清单，覆盖正常/边界/错误 |
| `## 4. 架构关联` | 预判哪些名词/流程/约束要提炼回 architecture |

**"现状→变化"两段式** — 现状指向代码位置；不写现状读者无法判断变化是否合理。

### 推进策略

按实验/研究管线切片：数据管线骨架 → 核心算法 → 评估 → 追踪。每步有退出信号。4-8 步。

---

## 三条纪律

1. **别替用户做决定** — 不确定的写"假设：…"；给 2-3 选项再讲倾向
2. **目标写成可验证的** — 不写"让它能跑"，改写成"输入 A 时返回 B"
3. **每节不超过一屏** — 读者 5 分钟内抓到要点

---

## 流程

### 1. 启动检查

**前置 gate**：需求至少含 目标 / 核心行为 / 成功标准 / 不做什么。缺了补；说不清回 brainstorm。

**必做**：
1. **续作检查** — Glob `{slug}-design.md` / `{slug}-intent.md` / `{slug}-brainstorm.md`
   - intent/brainstorm → 当输入读入
   - design draft 各节完整 → 跳到整体 review
   - design approved → 问用户接着改还是另起 slug
2. **扫全局输入** — architecture/ + requirements/ + compound/（搜相关 memo，命中 decision 必须正面回应）+ features/（历史参考）
3. **读相关代码**
4. **维度偏离** — 需求有偏离信号时对照 `reference/research-dims.md` 列偏离点

### 2. 起草

按 reference.md 模板写各节。重点：
- 数据结构必须指向代码位置（全新则写"无现状"）
- 核心流程开头一张 mermaid 图
- 推进策略按管线维度切片，不下沉到 file:line
- 验收契约每条"输入/触发→可观察结果"，不写测试代码

### 3. 整体 review

初稿 `status: draft`，一次性给用户看（不分批）。review 通过改 `approved`。

### 4. 生成 checklist

从 design 抽 `steps`（4-8 步 + 退出信号）+ `checks`（来源：数据契约/流程约束/验收场景/不做什么）写入 `{slug}-checklist.yaml`。`validate-yaml.py` 校验。

### 5. 退出

引导用户进入 `cs-feat-impl`。

---

## 退出条件

- [ ] frontmatter 完整（`doc_type: feature-design` / `feature` / `status=approved` / `summary` / `tags`）
- [ ] 数据与流程用"现状→变化"两段式，有 mermaid 图
- [ ] 验收契约覆盖正常 + 边界 + 错误
- [ ] checklist 已写入并通过校验
- [ ] roadmap 起头时 items.yaml 已回写
