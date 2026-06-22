---
name: cs-roadmap
description: 把"大到塞不进单个 feature"的需求做成完整事前规划：概设 + 接口契约 + 子 feature 拆解清单。两种模式 new / update。触发："帮我把这块需求拆一下"、"开一份 roadmap"，或 feature-design 发现需求太大。
---

# cs-roadmap

把大需求拆成带依赖关系的子 feature 清单，附模块拆分和接口契约。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

> 规范见 `.codestable/reference/conventions.md`。模板见同目录 `reference.md`。

**为什么单独一层**：requirements 记"要什么"、architecture 记"系统现状"、roadmap 记"怎么分步实现"。混在一起查不清也改不动。

**roadmap 承载前瞻架构方案**：architecture 只记现状，前瞻的接口契约放 roadmap，feature 落地后由 acceptance 提炼回 architecture。

---

## 模式分流

| 模式 | 触发 |
|---|---|
| `new` | "拆需求"、"开 roadmap"、brainstorm case 3 移交 |
| `update` | "加子 feature"、"改顺序"、"标 drop" |

每次只动一份 roadmap。

---

## 工作流

### 1. 锁定目标

模式 + slug + 范围。new 先敲定英文 slug。

### 2. 读取材料

attention.md + 其他 roadmap（防重复）+ 相关 req/arch/compound + 用户素材。update 额外读当前主文档 + items.yaml + 已启动子 feature 的 design。

### 3. 拆解与起草

**顺序：先模块拆分 → 模块间接口契约 → 再拆子 feature**。架构方案不清楚就硬拆，结果是每个 feature 各自发明轮子。

完整初稿一次性给用户（不分批）。模板见 reference.md。

**拆解纪律**：
- 接口契约写到签名/数据结构/错误码级别，不允许"待定"
- 每条子 feature 能独立走完一次 feature 流程
- 依赖图必须是 DAG，依赖要有具体理由
- 标一条最小闭环（做完能端到端跑通最窄路径）
- 明确不做的边界
- 技术依赖外的优先级让用户拍板

### 4. 自查

模块职责清楚？接口可执行？slug 不冲突？依赖是 DAG？最小闭环最小？和 req/arch 不矛盾？update 时改接口契约评估了存量影响？

### 5. 用户 review

主文档 + items.yaml 完整给用户。

### 6. 写入

- new：建 `roadmap/{slug}/`，写主文档 + items.yaml，`validate-yaml.py` 校验
- update：改主文档 + items.yaml，drop 不删（`status: dropped` + 理由）

---

## 与 feature 的衔接

- feature-design 起头时读 roadmap 接口契约作为硬约束，frontmatter 带 `roadmap`/`roadmap_item`
- 接口不合理 → 回 roadmap update 改，不在 feature 里绕开
- acceptance 完成时回写 items.yaml `status: done`

---

## 边界

- 不写单 feature 内部实现细节 — 归 feature-design
- 不改 requirements/architecture/代码 — 问题记"观察项"
- 不替用户排产品优先级
- 单目标，不发散
