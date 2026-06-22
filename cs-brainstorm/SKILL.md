---
name: cs-brainstorm
description: 想法还模糊时的讨论入口，做分诊后路由到 feature-design / feature-brainstorm / roadmap。AI 是思考伙伴不是记录员。触发：用户说"有个想法还没想清楚"、"先 brainstorm 一下"、"聊一聊这块"。不处理 bug 和重构。
---

# cs-brainstorm

讨论层统一入口。AI 是思考伙伴不是记录员 — 如果只是把用户的话整理一遍写下来，这步就白做了。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

---

## 分诊

| case | 信号 | 产物 | 出口 |
|---|---|---|---|
| **1 已清楚** | 能说清做什么/为谁/成功标准/不做什么 | 不写入 | `cs-feat-design` |
| **2 小需求** | 知道问题，解法/边界还摇摆 | `features/{feature}/{slug}-brainstorm.md` | `cs-feat-design` |
| **3 大需求拆解** | 多 feature，用户已有大致拆法 | 不写入（汇总给 roadmap） | `cs-roadmap` |
| **4 大需求发散** | 多 feature，边界不清想先 grill | `brainstorms/{slug}/brainstorm.md` | `cs-roadmap` |

允许升降级 — case 2 聊大了转 3/4，case 4 grill 完转 3，随时切换。

### 开聊前

1. 扫 `.codestable/` — 读 attention.md、architecture、已有 feature/roadmap/brainstorm/compound，grep 关键词防术语冲突
2. 续作检查 — 有中断的 brainstorm 就问"接着聊还是推翻？"
3. 确认不是 bug（→ cs-issue）或重构（→ cs-refactor）

### 开场分诊

一两轮对话判 case，不是填表。复述用户意图 + 问规模。

---

## 怎么聊

### 两条核心姿态

1. **区分"用户说的"和"用户要的"** — 听到"我想做 X"先问"X 是为了解决什么问题"。真问题可能不是 X 能解决的
2. **用户带方案来先评估再接受** — 复述 + 反问 + 看到明显问题直接说，提替代方向

### 对话节奏

三个动作随时可回：

1. **挖问题** — 把"真正要解决的问题"问清楚。grill 档按需启动（用户显式请求、连续两次复述被驳回、概念混用）：最多 3-5 轮重点问题，每轮给 2-4 候选让用户挑。用户敷衍立即退出
2. **发散** — 提 2-3 候选方向（含一个反直觉的），各自 1-2 句价值/代价。全部呈现完再给推荐
3. **收敛** — 选定后勾勒：核心行为 + 不做什么 + 最大未知

### spike

同时满足三条才提议：是事实问题（非偏好）、结果改变方向、5-30 分钟内可搭。结果回写 brainstorm note。

---

## 四种 case 处理

### case 1：直接退

告诉用户"想清楚了，建议直接 `cs-feat-design`"。聊过具体设计点则落精简 brainstorm。

### case 2：feature brainstorm

按"怎么聊"推进到收敛。写入到 `features/{feature}/{slug}-brainstorm.md`（模板见 reference.md）。退出："下一步 `cs-feat-design` 会读到这份记录"。

### case 3：移交 roadmap

汇总已聊信息（真问题/范围/可能子模块/接口形态），移交 `cs-roadmap`，不写入。

### case 4：创意空间

启动 grill 档 + 自由发散。比 case 2 更开放，不急收敛。写入到 `brainstorms/{slug}/brainstorm.md`（模板见 reference.md）。退出："想法存好了，准备好了触发 `cs-roadmap`"。

---

## 边界

- 不跳过分诊
- 不处理 bug/重构
- 不在 brainstorm 阶段写 design 或 roadmap — 阶段间有人工 checkpoint
- 一次只问一个问题
- 先给选项再提问
