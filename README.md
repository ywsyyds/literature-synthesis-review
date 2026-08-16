# literature-synthesis-review

精读本地文献出综述。Deep-read a batch of LOCAL papers (PDF or PDF-to-Markdown) and synthesize them into a themed narrative literature review — themes, comparisons, consensus and controversies, research gaps — **without** online database search.

这是 AIPOCH `medical-research-skills` 系列缺的一块拼图:系列里的 `literature-review` / `systematic-review` 是联网检索驱动,`literature-close-read` 是单篇精读;本 skill 补上"**本地 PDF 批量精读 → 跨文献综合综述**"的离线编排流水线。

## 流水线

```
PDF 文件夹
   │  pdf-extract(或自带提取器)→ Markdown(## Page XX)
   ▼
逐篇精读(per_paper_notes_template.md)→ notes/*.md
   │
   ▼
证据矩阵(paper × 维度对比表,Table 1)
   │
   ▼
综合综述(review_template.md)→ 主题分节 + 共识/争议 + 研究空白 + 参考文献
```

## 核心设计(防幻觉)

- **可追溯引用**:正文 `[n]` 编号 ↔ 证据矩阵 ↔ 精读笔记 ↔ 原文页码,四层贯通
- **只写原文**:原文未说明的字段一律标注"原文未提及/未提供",不推断、不补全
- **范围声明**:综述标题/摘要强制注明"基于本地 N 篇文献",避免冒充完整检索综述
- **矛盾如实并列**:文献间冲突不强行调和,数字口径不一致(如样本量矛盾)照录并标注
- **默认中文输出**,全程离线

## 安装

```bash
# 复制到 Claude Code 用户技能目录
mkdir -p ~/.claude/skills
cp -r literature-synthesis-review ~/.claude/skills/
```

## 使用

| 触发方式 | 示例 |
|---|---|
| 斜杠命令 | `/literature-synthesis-review D:\文献\PDFs 精读并写中文综述` |
| 自然语言 | "精读这几篇本地文献写个综述" / "把这批 PDF 精读后综合成综述" |

输入:一个含 ≥3 篇 PDF(或已转好的 .md)的文件夹。
输出:`outputs/<主题>_literature_review.md` + `outputs/notes/*.md`(逐篇笔记)。

## 依赖与协作

- `pdf-extract` — 输入为 PDF 时转换文本(本 skill 自带的 `extract_text.py` 可作为无依赖备选)
- `literature-close-read` — 单篇精读标准参照
- 需要联网检索补全文献时,请用 `literature-review` / `systematic-review`

## 致谢与许可

- 结构与约定遵循 [AIPOCH medical-research-skills](https://github.com/aipoch/medical-research-skills)(MIT)
- 本仓库内容为原创,采用 [MIT License](LICENSE)
