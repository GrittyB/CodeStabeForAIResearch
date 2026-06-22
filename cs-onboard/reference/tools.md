# 工具用法

`.codestable/tools/` 下共享脚本的用法。

---

## search-yaml.py

YAML frontmatter 搜索。从项目根目录运行，无需额外依赖。

```bash
python .codestable/tools/search-yaml.py --dir {目录} [--filter key=value]... [--query "关键词"] [--sort-by FIELD] [--full] [--json]
```

### filter 语法

| 语法 | 含义 |
|---|---|
| `key=value` | 精确匹配（大小写不敏感） |
| `key~=value` | 子串匹配；列表字段元素包含匹配 |
| `key=a\|b\|c` | 多候选值 OR（shell 中需加引号） |

多个 `--filter` 之间是 AND 关系。

### 常用示例

```bash
# 搜研究备忘
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter doc_type=memo --filter type=decision --filter status=active

# 按标签搜
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter tags~=attention

# 全文搜索
python .codestable/tools/search-yaml.py --dir .codestable/compound --query "stalling behavior"

# 搜已批准的 feature design
python .codestable/tools/search-yaml.py --dir .codestable/features --filter doc_type=feature-design --filter status=approved

# 按时间排序（最近优先）
python .codestable/tools/search-yaml.py --dir .codestable/compound --sort-by date --order desc

# JSON 输出（供脚本消费）
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter tags~=llm --json

# 查看完整正文
python .codestable/tools/search-yaml.py --dir .codestable/compound --filter type=method --full
```

---

## validate-yaml.py

YAML 语法和字段校验。

```bash
# 校验语法
python .codestable/tools/validate-yaml.py --file {path} --yaml-only

# 校验必填字段
python .codestable/tools/validate-yaml.py --file {path} --require doc_type --require status

# 批量校验
python .codestable/tools/validate-yaml.py --dir {目录} --require doc_type --require status
```
