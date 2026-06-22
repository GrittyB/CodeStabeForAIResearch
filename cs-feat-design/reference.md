# feature-design 参考模板

## 1. {slug}-design.md frontmatter

```yaml
---
doc_type: feature-design
feature: YYYY-MM-DD-{slug}
requirement: {req-slug}          # 可选
roadmap: {roadmap-slug}          # 可选：从 roadmap 起头时填
roadmap_item: {item-slug}        # 可选：与 roadmap 一起填或一起空
status: draft
summary: 一句话摘要
tags: [tag1, tag2]
---
```

## 2. 文档结构

```markdown
## 0. 术语
| 术语 | 定义 | 防冲突 |

## 1. 决策与约束
- 需求摘要：做什么、为谁、成功标准、不做什么
- 维度偏离：对照 research-dims.md，无偏离写"走默认"
- 关键决策：选型/取舍/硬约束

## 2. 数据与流程
### 2.1 数据结构
- 现状：关键类型/接口 + 代码位置
- 变化：新增/改名/拆分 + 动机
- 接口示例

### 2.2 核心流程
- 主流程图（mermaid）
- 现状 → 变化
- 流程级约束：错误语义、并发、扩展点

### 2.3 推进策略
按管线维度切片，4-8 步 + 退出信号：
1. 数据管线骨架 → 退出信号
2. 核心算法 → 退出信号
3. 评估逻辑 → 退出信号
4. 追踪/日志 → 退出信号

## 3. 验收契约
- 关键场景清单：输入/触发 → 期望可观察结果
- 不做什么的反向核对项

## 4. 架构关联
- 哪些名词/流程/约束要提炼回 architecture
- 纯内部改动写"无系统级可见变化"
```

## 3. {slug}-checklist.yaml

```yaml
feature: YYYY-MM-DD-{slug}
created: YYYY-MM-DD

steps:
  - action: "数据管线骨架：{动作}"
    exit_signal: "{可验证信号}"
    status: pending

checks:
  - item: "{检查项}"
    source: 数据契约 | 流程约束 | 验收场景 | 不做什么
    status: pending
```

## 4. {slug}-intent.md 模板

```markdown
---
doc_type: feature-intent
feature: YYYY-MM-DD-{slug}
status: draft
summary: {一句话}
---

# {slug} intent

## 背景
（一句话）

## 大致怎么做
（100 字左右，关键步骤/数据流）

## 相关数据结构
（贴类型/接口/代码位置）

## 已知不做 / 待定
（可选）
```

## 5. review 提示

> 方案已起草，请整体 review：
> 1. 术语和已有概念冲突吗？
> 2. 决策与约束准确吗？"不做什么"有遗漏吗？
> 3. 数据结构现状→变化能跑通你的场景吗？
> 4. 核心流程图和约束有没有漏？
> 5. 验收场景覆盖正常 + 边界 + 错误了吗？
>
> 有修改意见直接说，确认后进入实现阶段。
