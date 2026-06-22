# 代码维度速查（研究项目）

写代码前确认关键维度档位。没明说的走默认，偏离默认时标出让用户确认。

---

## 核心维度（每次都定）

### 严谨度 Rigor

- **quick-test**: 跑通就行，异常直接崩。探索性脚本、一次性分析。
- **reproducible**: 固定随机种子、记录依赖版本、结果可复现。内部实验。
- **publication-grade**: 完整的实验配置记录、统计检验、消融实验。发表用。

### 结构 Structure

- **script**: 单文件，直接跑。
- **module**: 拆多个文件，有明确的 import 关系。
- **pipeline**: 数据 → 模型 → 评估 → 追踪，各阶段可独立运行。
- **framework**: 可扩展的抽象层，支持多种实验配置。

### 算力意识 Compute

- **unconstrained**: 怎么方便怎么写。
- **budget-conscious**: 避免明显浪费（重复推理、不必要的全量加载）。
- **optimized**: 有明确的算力/显存预算，按预算设计批处理和缓存策略。

### 受众 Audience

- **self**: 自己看得懂就行。
- **lab**: 实验室成员能复现和修改。
- **community**: 外部研究者能无背景读懂，有文档和示例。

---

## 场景维度（相关时才定）

### 可复现性 Reproducibility

- **best-effort**: 记录主要参数，不保证精确复现。
- **seeded**: 固定随机种子 + 依赖版本锁定。
- **deterministic**: seeded + 确定性算法 + 硬件配置记录。

### 实验追踪 Tracking

- **none**: 无追踪。
- **logged**: 关键指标写日志文件。
- **versioned**: 配置 + 指标 + 产物版本化管理（如 W&B、MLflow）。

### 数据溯源 Provenance

- **untracked**: 数据来源不记录。
- **documented**: 数据来源、预处理步骤有文档。
- **immutable**: 数据集版本化 + 不可变 + 处理管线可审计。

---

## 常用默认组合

| 场景 | 组合 |
|---|---|
| Jupyter 探索 | quick-test + script + unconstrained + self |
| 内部实验 | reproducible + module + budget-conscious + lab + seeded + logged + documented |
| 论文提交 | publication-grade + pipeline + optimized + community + deterministic + versioned + immutable |

没明说就按场景走默认。动手前列出偏离默认的维度，让用户确认。
