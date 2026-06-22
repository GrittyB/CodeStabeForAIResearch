# CodeStable conventions

所有子技能的共享规范。由 `cs-onboard` 复制到 `.codestable/reference/conventions.md`。

---

## 核心原则

1. **用户主权** — AI 提方案，用户拍板。超出已确认范围的改动先问再做。
2. **阶段隔离** — 每个 skill 只读上游产物、只写自己的产物。范围外的发现记录但不行动。
3. **证据锚定** — 结构性声明引用具体代码位置。不确定标未知，不猜。
4. **最小变更** — 只改当前任务需要的。"以后可能有用"不是理由。
5. **追加永存** — 产物不物理删除，用 `status: superseded` + 前向引用。写之前查重。

---

## 目录结构

```
.codestable/
├── attention.md              启动必读的项目注意事项
├── requirements/             需求（假设 + 评估标准 + 边界）
│   ├── VISION.md             中心索引
│   └── {slug}.md
├── architecture/             架构（只记现状）
│   ├── ARCHITECTURE.md       总入口
│   └── {type}-{slug}.md
├── roadmap/                  规划（大需求拆解）
│   └── {slug}/
│       ├── {slug}-roadmap.md
│       └── {slug}-items.yaml
├── features/                 feature spec
│   └── YYYY-MM-DD-{slug}/
│       ├── {slug}-design.md
│       ├── {slug}-checklist.yaml
│       ├── {slug}-acceptance.md
│       └── {slug}-ff-note.md       (ff 通道，与上面互斥)
├── issues/                   issue spec
│   └── YYYY-MM-DD-{slug}/
│       ├── {slug}-report.md
│       ├── {slug}-analysis.md
│       └── {slug}-fix-note.md
├── refactors/                refactor spec
│   └── YYYY-MM-DD-{slug}/
├── compound/                 研究备忘 (cs-memo 产出)
│   └── YYYY-MM-DD-{type}-{slug}.md
│                             type ∈ {pitfall, method, decision, investigation}
├── audits/                   审计发现清单
├── brainstorm/               spike 实验代码区
│   └── {slug}/
├── tools/                    共享脚本
└── reference/                共享参考文档
```

### 命名规则

| 产物 | 路径格式 | 说明 |
|---|---|---|
| 需求 | `requirements/{slug}.md` | 不带日期，扁平 |
| 架构 | `architecture/{type}-{slug}.md` | 不带日期；同 type ≥6 份时收入子目录（由 cs-arch 负责） |
| 规划 | `roadmap/{slug}/` | 不带日期 |
| feature / issue / refactor | `YYYY-MM-DD-{slug}/` | 带日期 |
| 研究备忘 | `compound/YYYY-MM-DD-{type}-{slug}.md` | 日期 + 类型 + slug |

---

## 元数据

所有 spec 文档带 YAML frontmatter。

### 通用字段

| 字段 | 值 |
|---|---|
| `doc_type` | 文档类型标识（见下面各类型） |
| `status` | `draft` / `approved` / `active` / `superseded` / `outdated` |
| `summary` | 一句话摘要 |
| `tags` | 标签列表 |

### feature spec

`doc_type`: `feature-design` / `feature-acceptance`。额外：`feature`（目录名）、`roadmap` + `roadmap_item`（来自 roadmap 时填）。

### issue spec

`doc_type`: `issue-report` / `issue-analysis` / `issue-fix`。额外：`issue`（目录名）、`severity`（high / medium / low）。

### 研究备忘

`doc_type`: `memo`。额外：`type`（pitfall / method / decision / investigation）。

**`decision` 类型有硬约束力** — 后续 design 如与已有 decision 冲突，必须正面回应为什么仍然这么做，或调整方向。其他类型是软参考。

### roadmap items.yaml

状态机：`planned → in-progress → done | dropped`。终态不可回退。

- cs-feat-design 启动时改 `in-progress`，design frontmatter 填 `roadmap` / `roadmap_item`
- cs-feat-accept 完成时改 `done`

---

## 产物生命周期

### Checklist

cs-feat-design 产出 `steps`（4-8 步，按"管线骨架 → 核心算法 → 评估 → 追踪"节奏）+ `checks`。cs-feat-impl 按步执行标 `done`。cs-feat-accept 逐条验收标 `passed` / `failed`。各阶段不改对方的部分。cs-feat-ff 不产出 checklist。

### 收尾

feature / issue / refactor 完成后，一句话提示：

1. 要不要用 `cs-memo` 记录经验或决策
2. 要不要 scoped-commit

用户说"不用"立即跳过。

### Scoped-commit

范围：本次改动的代码 + spec 文档 + 实际更新的架构/roadmap 文档。不含无关的顺手修改。提交前确认用户同意。commit message 一句话说清做了什么。

---

## 归档规则

1. 不物理删除 — 用 `status: superseded` + `superseded-by` 字段
2. 写之前用 `search-yaml.py --query` 查重叠；命中时让用户选：**更新已有**（默认）/ supersede / 确认不同主题后新建
3. 实质内容必须来自用户或可追溯的代码证据，AI 不编造
4. 动手前搜 `architecture/` 和 `compound/`，搜到相关的作为参考输入
5. 写完后如暴露"每次启动都该知道"的硬约束，提示用 `cs-note` 追加到 attention.md

---

## 技能目录

| 场景 | 技能 |
|---|---|
| 不知道用哪个 | `cs`（入口路由） |
| 项目还没接入 | `cs-onboard` |
| 想法模糊 / 先聊聊 | `cs-brainstorm` |
| 新功能 | `cs-feat` → design → impl → accept（小改动走 `cs-feat-ff`） |
| Bug / 异常 | `cs-issue` → report → analyze → fix |
| 代码优化（行为不变）| `cs-refactor`（小改动走 `cs-refactor-ff`） |
| 大需求拆解 | `cs-roadmap` |
| 审计扫描 | `cs-audit` |
| 需求文档 | `cs-req` |
| 架构文档 | `cs-arch` |
| 记录经验 / 决策 / 调研 | `cs-memo` |
| 追加启动提示 | `cs-note` |

---

## 断点恢复

对话中断后恢复时，检查已有产物完成度，从上次停下的地方继续：

| 阶段 | 恢复策略 |
|---|---|
| brainstorm | 有部分内容 → 问用户接着聊还是推翻 |
| design | 逐节检查，补缺失节，不重写已完成节 |
| implement | 从第一个 `pending` 步骤开始 |
| acceptance | 从下一个未完成节继续 |
| issue-analyze | 检查各节是否有内容，缺失的补做 |
| issue-fix | 代码已改但 fix-note 不存在 → 直接验证 + 写 fix-note |

恢复时向用户简短汇报当前状态。
