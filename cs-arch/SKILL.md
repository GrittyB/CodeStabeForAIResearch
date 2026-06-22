---
name: cs-arch
description: 维护 `.codestable/architecture/` 只记现状的系统地图，三种模式 update / check / backfill。触发："刷新 architecture"、"做架构检查"、"补架构文档"。不写未来规划（走 cs-roadmap）。
---

# cs-arch

`.codestable/architecture/` 是项目地图 — design 前读它定位，issue 时读它理解边界。

启动：读 `.codestable/attention.md`（不存在则先 `cs-onboard`）。

> 规范见 `.codestable/reference/conventions.md`。模板见同目录 `reference.md`。

**只记现状不记计划** — 不写"未来会加什么"，那归 `cs-roadmap`。feature 落地后由 acceptance 提炼回 architecture。

---

## 模式分流

| 模式 | 触发 |
|---|---|
| `backfill` | "补架构文档"、已有模块从没写过档 |
| `update` | "刷新"、"代码变了同步 doc" |
| `check` | "设计自洽吗"、"文档有没有打架"、"方案和代码对得上吗" |

每次只跑一个模式，只锁定一个目标。check 有三个子目标：design-internal / design-vs-code / architecture-folder-internal。

---

## 工作流

### 1. 锁定目标

模式 + 目标对象 + 范围。

### 2. 读取材料

attention.md + ARCHITECTURE.md + 相关 architecture doc + 相关 compound memo。
- backfill/update：目标模块代码入口 + 核心文件
- update：当前 doc + `last_reviewed` 之后的 `git log`
- check：design doc + 对应代码（design-vs-code 时）

### 3. 执行

**backfill/update**：按 reference.md 模板写完整初稿（不分批）。每条结构化断言锚到 `file:line`，锚不到标 `TODO`。不替用户拍板决策。

**check**：按 reference.md 覆盖项逐条检查。每条不一致记位置 + 现象 + 影响 + 修复建议。

### 4. 自查 / 报告

backfill/update：自查 — 断言有锚点？没代码复述？术语不冲突？和已有 decision 不矛盾？

check：输出完整报告（不一致清单 + 严重级别 + 建议）。

### 5. 用户 review

### 6. 写入

- backfill：写 `architecture/{type}-{slug}.md`。同 type ≥6 份时收入子目录。更新 ARCHITECTURE.md 索引
- update：覆盖已有文件，`last_reviewed` 更新。结构性改动加变更日志
- check：不写入。用户可能基于报告触发 backfill/update

---

## 边界

- 只锚代码不造系统 — 代码里没有的不写
- 不替用户拍板
- check 只检查不修复
- 不改代码/spec/decision — 问题记"观察项"
- 单目标，不发散
