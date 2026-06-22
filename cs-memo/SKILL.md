---
name: cs-memo
description: 把研究过程中的经验、方法、决策、调研沉淀为可检索的备忘文档。四种类型：pitfall（踩坑）/ method（方法技巧）/ decision（已拍板决策）/ investigation（代码调研）。触发："记录一下"、"沉淀"、"memo"、"记录决定"、"探索一下"，或 feature/issue 收尾时推送。
---

# cs-memo

研究备忘 — 把"做了什么、学到什么、决定什么、发现什么"沉淀为可检索文档。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

产物写入 `.codestable/compound/YYYY-MM-DD-{type}-{slug}.md`，frontmatter `doc_type: memo`。

---

## 四种类型

| type | 适用 | 核心问题 |
|---|---|---|
| `pitfall` | 踩坑记录 | 现象→排查→根因→预防 |
| `method` | 可复用的方法/模式/技巧 | 什么场景→怎么做→为什么有效 |
| `decision` | 已拍板的技术选型/架构/约束 | 结论→理由→替代方案→影响 |
| `investigation` | 定向代码探索/模块梳理 | 问题→证据(file:line)→结论 |

**`decision` 有硬约束力** — 后续 design 如与已有 decision 冲突，必须正面回应或调整。其他类型是软参考。

**`investigation` 必须读代码** — 证据标 `file:line`，不靠猜。结论前置（速答先于证据）。

---

## 工作流

### 1. 识别类型

从对话上下文推断 type。不确定问一个问题：
- "这是踩坑记录、方法技巧、已拍板决策，还是代码调研？"

用户描述已清楚则跳过。**decision 只归档已拍板的**，讨论中的不归档。

### 2. 查重（必做）

用 search-yaml.py 按 type + 关键词搜 `compound/`：

```bash
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter doc_type=memo --filter type={type} --query "{关键词}"
```

- 用户话里含"改/更新/补充/某条 memo" → 走更新已有
- 搜到相近旧文档 → 列给用户选：更新已有 / supersede / 确认不同主题后新建
- decision 类型：结论变了 → supersede（旧结论留痕）；只补背景 → 更新

### 3. 收集要点

按类型提问，用户说"没什么"即跳过：

**pitfall**:
1. 最初观察到的现象？
2. 试过但没用的解法？
3. 怎么发现真正原因？
4. 下次怎么更早发现？

**method**:
1. 什么场景下用？标准做法是什么？
2. 为什么有效？
3. 不适用的情况？踩过的坑？

**decision**:
1. 背景/面对的问题？
2. 结论是什么？为什么？
3. 考虑过的替代方案？
4. 对后续工作的影响？

**investigation**:
1. 最想回答的问题？聚焦哪个模块？
2. （AI 主动读代码，积累 file:line 证据 3-8 条）
3. 结论 + 置信度（evidence 不足标 medium/low）

method / investigation 类型：AI 必须主动搜代码仓找真实例子，不凭空编写示例。

### 4. 起草 + review

一次性起草完整文档（frontmatter + 正文），展示给用户确认。

### Frontmatter 模板

```yaml
---
doc_type: memo
type: {pitfall|method|decision|investigation}
status: active
summary: "一句话摘要"
tags: [tag1, tag2]
date: YYYY-MM-DD
# decision 类型额外字段：
# scope: project|module
# investigation 类型额外字段：
# confidence: high|medium|low
# target_module: 模块名
---
```

### 5. 归档

- 新建：`compound/YYYY-MM-DD-{type}-{slug}.md`
- 更新：写回原文件 + `updated: YYYY-MM-DD`
- supersede：旧文档 `status: superseded` + `superseded-by`

### 6. 后续提示

写完后检查（只提示不自动改）：
- 有"每次启动都该知道"的硬约束 → 提示用 `cs-note` 追加到 attention.md
- decision 类型涉及架构 → 提示更新 `ARCHITECTURE.md` 引用
- 用户说"不用"立即跳过

---

## 搜索

> 完整语法见 `.codestable/reference/tools.md`。

```bash
# 按类型
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter doc_type=memo --filter type=pitfall

# 按标签
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter doc_type=memo --filter tags~=attention

# 全文
python .codestable/tools/search-yaml.py --dir .codestable/compound --query "stalling behavior"

# 有效的 decision
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter doc_type=memo --filter type=decision --filter status=active
```

---

## 退出条件

- [ ] 类型已确定，查重已完成
- [ ] 文档已归档到 `compound/`
- [ ] decision: 只归档已拍板的；有 supersede 链
- [ ] investigation: 证据标 file:line；结论前置
- [ ] 后续提示已给出
