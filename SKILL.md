---
name: literature-synthesis-review
description: 精读本地文献出综述。Deep-read a batch of LOCAL papers (PDF or PDF-to-Markdown) and synthesize them into a themed narrative literature review (综述/文献综述). Use when the user points at a folder of downloaded PDFs and wants a cross-paper synthesis — themes, comparisons, consensus and controversies, research gaps — WITHOUT online database search. Trigger on 中文表述如"精读这几篇文献写综述""对本地文献做综述""把这批 PDF 精读后综合成综述"。Combines pdf-extract → per-paper close reading → evidence matrix → narrative review.
license: MIT
author: AIPOCH
---
> **Source**: 本地补建 skill,与 [AIPOCH medical-research-skills](https://github.com/aipoch/medical-research-skills) 系列约定一致。系列关系:输入侧 `pdf-extract` → 单篇 `literature-close-read` → 本 skill(批量精读+综合)→ 联网检索版综述请用 `literature-review` / `systematic-review`。

# Literature Synthesis Review(本地文献精读出综述)

## When to Use

- 用户给了一个**本地文件夹**(若干 PDF 或已提取的 .md),要求精读后产出一篇**综述(叙述性综述)**。
- 需要跨文献综合:主题归类、方法/结果横向对比、共识与分歧、研究空白与未来方向。
- 需要离线工作:文献已在本地、网络不可用或不希望联网检索时。
- 需要"每篇精读笔记 + 最终综述"两层产出,且每一条综述论断都能回溯到具体文献。

## Key Features

- **批量流水线**: PDF → Markdown(pdf-extract)→ 逐篇精读(close-read 标准)→ 证据矩阵 → 综合综述。
- **每篇精读笔记**: 按 `assets/per_paper_notes_template.md` 产出,标准与 `literature-close-read` 一致(只写原文明确内容,缺失记"原文未提及")。
- **证据矩阵**: 生成 paper × dimension 对比表(方法/样本/主要结果/统计/局限/与主题的关系),是综述骨架。
- **综述结构化输出**: 按 `assets/review_template.md` 组织——引言、方法说明、主题分节、对比表、共识与争议、研究空白、未来方向、参考文献。
- **可追溯引用**: 综述正文用 `[n]` 编号引用,文末参考文献表信息**仅从本地 PDF 元数据/文本提取**,绝不虚构 DOI、期刊、年份。
- **默认中文输出**,用户指定其他语言时跟随。
- 全程**离线**:不调用任何学术数据库,不补充外部文献(需要检索覆盖时明确引导到 `literature-review`)。

## Dependencies

- `pdf-extract` — 输入为 PDF 时先转换为 Markdown(`## Page XX` 结构)。
- `literature-close-read` — 单篇精读标准参照其 `references/guide.md` 与模板。
- (可选)`word-read-write` / `article-format-adjustment` — 用户要求 Word 或投稿格式导出时。
- (可选)本机 VLM(如 local-vlm MCP)— 处理无法提取文字的扫描版 PDF 或解读图表时,但结论仍须以原文文字为准。

## Example Usage

```bash
# 1) 收集输入: 一个含 PDF 的文件夹
LIT_DIR="/path/to/my_papers"          # *.pdf 和/或 *.md
OUT_DIR="outputs"

# 2) 转换 PDF → Markdown (调用 pdf-extract, 每篇一个 .md)
#    (若文献已是 .md 可跳过)

# 3) 逐篇精读 → outputs/notes/<编号>_<短标题>.md
# 4) 构建证据矩阵 (综述正文内 Table 1)
# 5) 综合写作 → outputs/<主题>_literature_review.md
```

Minimal expected I/O contract:

- **Input**: 一个本地文件夹,含 ≥3 篇文献(`.pdf` 或 PDF 转好的 `.md`);可选:主题关键词、年份范围、综述侧重点(方法学/临床结局/机制)、输出语言。
- **Output**:
  - `outputs/<主题>_literature_review.md` — 最终综述(UTF-8)
  - `outputs/notes/*.md` — 每篇精读笔记(中间产物,保留可追溯性)
- **Language**: 默认中文;用户指定语言则跟随。

## Implementation Details

- **输入与范围**
  - 先列出文件夹全部文献,与用户确认纳入范围(哪些篇、主题聚焦),再开始批量处理。
  - 若文献数很大(>10),允许用户先筛子集;绝不静默丢弃文献。
  - 每篇用编号 `[1]..[n]` 唯一标识,编号贯穿笔记、矩阵与综述。

- **单篇精读标准**(与 literature-close-read 一致)
  - 以 Markdown 全文为唯一事实来源;`## Page XX` 仅用于导航。
  - 优先 Methods / Results,精确记录数据集、样本量、分组、指标、统计检验与数值——只在原文明确时。
  - 原文没有的字段写 **"Not specified" / "原文未提及"**,禁止推断、补全、联想。

- **综合综述写作规则**
  - 综述论断必须可回溯:`正文 [n]` → 证据矩阵 → 精读笔记 → 原文页码。
  - 组织方式(按材料情况选,可在综述中混合):主题式(默认)、时间线式(方法演进)、方法学派式。
  - 对比表是硬性产出:至少一张 paper × 维度表(维度:主题/方法/样本/主要结果/局限)。
  - 共识与争议、研究空白只写"这批文献能支撑"的结论;文献间矛盾如实并列,不强行调和。
  - 参考文献表从 PDF 首页(标题/作者/年份/期刊)与文中引用信息提取;缺的字段标"未提供",不编造 DOI。

- **质量约束**
  - 不虚构:任何数字、结论、引用必须源自本地文献。
  - 文献不足(如 <3 篇或主题过度分散)时如实报告"此批文献不足以支撑综述性结论",不硬凑章节。
  - 输出 UTF-8 Markdown。

## When Not to Use

- 需要**数据库检索覆盖**(要查 PubMed/arXiv 等补全文献)→ 用 `literature-review` / `systematic-review`。
- 只精读**单篇** → 用 `literature-close-read`;只快速了解一篇 → `literature-extensive-read`。
- 只是**整理文献库**(去重、打标、建索引)→ `literature-management`。
- 批量产出**元数据 CSV**(而非综述)→ `bibliography`。
- 需要 PRISMA 式系统评价流程 → `systematic-review`。

## Required Inputs

- 一个文献文件夹路径(≥3 篇可读文献),或用户明确给出文献清单。
- 主题/范围说明(可从文件名、文件夹名或用户一句话推断,不确定时确认)。
- 可选:语言、侧重点、输出位置。

## Agent Execution Workflow

### Step 1: 盘点与确认范围
- 列出文件夹内所有 PDF/md,剔除明显无关文件(如说明书、发票)。
- 与用户确认:纳入哪些文献、综述主题与侧重点、输出语言(默认中文)。
- 确认后建立编号清单:`[1] 作者-年-短标题`,写入 `outputs/paper_list.md`。

### Step 2: 转换 PDF → Markdown
- 对每个 PDF 调用 `pdf-extract`(或直接用其脚本),产出 `## Page XX` 结构的 .md。
- 扫描版无法提取文字时:标记该文献"仅图像",用本机 VLM 辅助,但信息不足的字段仍标"原文未提及"。

### Step 3: 逐篇精读
- 对每篇按 `assets/per_paper_notes_template.md` 产出精读笔记,存入 `outputs/notes/<编号>_<短标题>.md`。
- 文献多时按批处理(如每次 3–5 篇),每篇独立完成后再进下一篇;不因批量而降低单篇标准。

### Step 4: 构建证据矩阵
- 汇总笔记 → 一张 `paper × 维度` 对比表(维度:主题/方法/样本与队列/主要结果/统计方法/局限/与综述主题的关系)。
- 矩阵先行:先让矩阵完整,再动笔写综述,防止只凭印象写作。

### Step 5: 综合写作
- 按 `assets/review_template.md` 组织综述:标题、摘要、引言(背景与范围)、方法说明(文献来源、篇数、年份、纳入标准)、主题分节、对比表、共识与争议、研究空白与未来方向、结论、参考文献。
- 正文所有论断带 `[n]` 引用,并在相应分节注明"见 Table 1"。

### Step 6: 质量检查
- 逐条回溯:`正文 [n]` → 矩阵 → 笔记 → 原文。抽查 ≥30% 论断。
- 数字与原文一致;无原文支撑的论断删除或标注"推断(原文未明确)"。
- 参考文献表字段缺失处标"未提供"。
- 确认 UTF-8、Markdown 合法。

### Step 7: 交付
- 主文件:`outputs/<主题>_literature_review.md`
- 附送:精读笔记目录、证据矩阵(含于综述)、文献清单。
- 用户要求 Word/投稿格式时,再调用 `word-read-write` / `article-format-adjustment` 转换。

## Output Contract

- 最终综述可直接使用(结构完整、引用可追溯、无虚构)。
- 每篇精读笔记作为中间产物保留,便于用户复核单篇结论。
- 交付时附一段简短说明:纳入文献数、抽检结果、无法完成的部分(如某篇扫描件质量差)。

## Validation and Safety Rules

- 开始前确认输入存在且可读;文献 <3 篇或全部不可读时,提前停止并说明。
- 绝不虚构引用、数据、结论;引用编号必须与实际文献一一对应。
- 综述是"这批文献的综述"而非"该领域完整综述"——输出标题与摘要必须明确范围,避免误导。
- 涉及隐私/版权:仅在本地处理,不将文献内容上传任何外部服务。

## Failure Handling

- 某篇 PDF 提取失败:单独报告该篇(原因+文件名),继续其余文献,综述中标注该篇未纳入。
- 某字段多处文献均未提及:综述中如实写"这批文献普遍未报告 X",不补外推。
- 主题过度分散导致综述破碎:停在与用户确认——缩小主题或按子主题拆分为多篇综述。

## Input Validation

本 skill 只处理其文档化工作流:本地文献文件夹 + 综述写作。请求缺输入(无文件夹、无文献)或超出范围(要求联网检索补全文献)时,明确提示:

> `literature-synthesis-review` 只做本地文献的精读综合。若要联网检索补全文献,请用 `literature-review` 或 `systematic-review`;请提供文献文件夹路径或改用对应 skill。

## Quick Validation

```text
Input folder exists with ≥3 readable .md (or PDFs convertible to .md): PASS/FAIL
Result files: outputs/<主题>_literature_review.md  +  outputs/notes/*.md
Validation summary: 引用回溯抽检通过率、字段缺失标注情况
Assumptions: 纳入文献清单、主题范围、输出语言
```

## User Checkpoints

- 阶段 1(纳入范围)与阶段 5(写作结构/语言)开始前,与用户确认。
- 文献 >10 篇或主题有歧义时,先确认再批量处理。
- 输出到 `outputs/` 之外、覆盖已有文件、或要求联网检索时,先与用户确认。
