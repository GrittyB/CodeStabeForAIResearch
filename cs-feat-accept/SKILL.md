---
name: cs-feat-accept
description: feature 流程阶段 3——验收闭环：对照 design 核实现 + 回写 architecture / requirement / roadmap，产出 {slug}-acceptance.md。触发："功能写完了验收一下"、"做最后检查"、"出验收报告"。前置 cs-feat-impl 完成。
---

# cs-feat-accept

代码写完但流程没结束。本阶段：核对实现 → 归并架构 → 落档 requirement → 回写 roadmap → 产出报告。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

---

## 启动检查

1. 代码确实实现到位（git status 看到改动）
2. design `status=approved`，各节完整
3. checklist `steps` 全 `done`，`checks` 全 `pending`
4. 读 design 全文 + checklist + 架构 doc + 代码 diff
5. 断点恢复：已有 acceptance.md → 从未完成节继续

---

## 验收报告

逐节填写，路径 `features/{feature}/{slug}-acceptance.md`。

```markdown
# {功能名称} 验收报告

> 验收日期：YYYY-MM-DD
> 关联方案：{design 路径}

## 1. 数据契约核对

对照 design 数据结构：
- [ ] 接口示例逐项：设计 vs 代码实际行为
- [ ] "现状→变化"逐项：声称的变化 vs 实际代码改动
- [ ] 流程图核对：节点/调用关系在代码有落点

偏差 → 先修代码或回填 design。

## 2. 行为与决策核对

- [ ] 需求摘要逐项验证
- [ ] "不做什么"逐项核对（grep 确认确实没做）
- [ ] 关键决策落地
- [ ] 流程级约束核对

## 3. 验收场景核对

对照 design 验收契约逐条：
- [ ] S1：{场景} → 证据来源 + 结果

## 4. 术语一致性

对照 design 术语 grep 代码。不一致 → 改代码。

## 5. 架构归并

对照 design 架构关联节，实际写入 architecture doc：
- 名词归并：新实体/类型/契约 → architecture 的结构节
- 流程归并：跨模块可见的主流程 → architecture 的模块交互
- 约束归并：跨 feature 稳定的约束 → architecture 的已知约束

## 6. requirement 回写

- requirement 空 + 无新能力 → 跳过
- requirement 空 + 有新能力 → cs-req backfill
- requirement 指向 draft → cs-req update (draft→current)
- requirement 指向 current + 改了边界 → cs-req update

## 7. roadmap 回写

frontmatter 有 `roadmap`/`roadmap_item` → items.yaml 改 `done` + 同步主文档。validate-yaml.py 校验。

## 8. attention.md 候选

"下个 feature 的 AI 还会再踩"的事才记。列出候选，不擅自写入。

## 9. 遗留

后续优化 / 已知限制 / "顺手发现"列表。
```

---

## 核对节奏

逐节做，每节完成更新 checklist `checks`（`passed`/`failed`）。第 5/6/7 节是写文件的动作不是自评。

---

## 退出条件

- [ ] 报告 9 节都填完
- [ ] checklist checks 全 `passed`
- [ ] 架构/req/roadmap 需要更新的已实际写入
- [ ] 用户终审确认

---

## 退出后

收尾推荐（用户"不用"立即跳过）：
1. 经验/坑点/决策 → `cs-memo`
2. attention.md 候选 → 逐条问，同意则 `cs-note`
3. scoped-commit
