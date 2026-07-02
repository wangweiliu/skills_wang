---
name: search-paper
description: 按主题检索顶会（ACL/EMNLP/ICLR/ICML/NeurIPS）某年份的论文，整理中英文标题与摘要并保存到 /Users/wwl/workspace/paper。当用户要求搜论文、筛 paper、整理某会议某年的文章时使用。
---

# SearchPaper — 顶会论文检索与归档

## 目标

根据用户给定的「会议 + 年份 + 分组 + 主题」，从 papers.cool 一次性拉取该会议该年的全部论文，按主题筛选后，输出中英文标题与摘要，保存到本地 `/Users/wwl/workspace/paper`。

## 工作流

### 1. 明确检索参数

- **会议**：ACL / EMNLP / ICLR / ICML / NeurIPS（其它会议先确认 papers.cool 是否有对应 venue）
- **年份**：如 2025、2026
- **分组 group**：Poster（默认）/ Oral / Spotlight。用户未指定时默认 Poster；要「亮点/口头报告」则用 Oral/Spotlight
- **主题**：用户关心的关键词或方向，如 "Audio LLM"、"LLM Safety"、"Trustworthy Alignment"

### 2. 查论文总数（openaccept.org）

打开 `https://openaccept.org/` ，找到该会议该年的论文总数 `N_total`。

- 各会议路径形如 `https://openaccept.org/c/ai/iclr/` ，进入后定位到对应年份
- 例：从 `https://openaccept.org/c/ai/iclr/` 确定 ICLR 某年总数为 5339
- 这个数字用于下一步设置 `show` 参数，确保单页返回全部论文，不漏

### 3. 构造 papers.cool 列表页 URL

列表页格式：

```text
https://papers.cool/venue/{CONF}.{YEAR}?group={Group}&show={N}
```

- `{CONF}` 与 papers.cool 的 venue 名一致（ICLR / ICML / NeurIPS / ACL / EMNLP）
- `{N}` 取一个**大于 `N_total`** 的整数（如 `N_total=5339`，则 `show=6000`），即可在单页返回全部论文
- 例：`https://papers.cool/venue/ICLR.2026?group=Poster&show=6000`
- 若要求 Oral：`https://papers.cool/venue/ICLR.2026?group=Oral&show=6000`

> ⚠️ 若 papers.cool 上找不到该 venue/年份，或 openaccept.org 没有该会议数据，**向用户索要正确的列表页网址**，不要自己猜。

### 4. 抓取并按主题筛选

- 抓取列表页全部条目（标题 + OpenReview 链接 + ID）
- 按用户主题筛选：标题/摘要命中关键词的留下。主题较宽时可分「核心 / 相关 / 一般」多档分类
- 对每篇命中论文，进入其 OpenReview 页面（`https://openreview.net/forum?id={ID}`）取正式 abstract

### 5. 补中文标题与中文摘要

- papers.cool / OpenReview 上若已有中文标题或中文摘要，**直接采用**
- 没有中文的，开一个子 agent（Agent 工具）翻译英文标题与摘要：
  - 翻译要求：准确、学术化、不增删事实；摘要可适当凝练但不要捏造
  - 把英文原文完整传入，要求只返回译文，不要解释
  - 多篇需要翻译时，并行起多个 agent

### 6. 保存到本地

- 路径：`/Users/wwl/workspace/paper/{CONF}/{YEAR}/{CONF}{YEAR}_{Group}_{Topic}_Papers.md`
  - 例：`/Users/wwl/workspace/paper/NeurIPS/2025/NeurIPS2025_Oral_LLM_Safety_Papers.md`
  - 例：`/Users/wwl/workspace/paper/ICLR/2026/ICLR2026_Oral_LLM_Trustworthy_Alignment_Safety_Papers.md`
- 文件名中 `Topic` 用下划线连接的关键词，`Group` 首字母大写（Poster/Oral/Spotlight）
- 若 `{CONF}/{YEAR}` 目录不存在，先创建
- 全程**只新增**，不修改已有旧文件

## 输出模板

文件顶部写元信息，再逐篇列出。每篇含中英文标题、关键词、来源链接、中英文摘要。

```markdown
# {CONF} {YEAR} {Group}: {Topic} 相关论文

## Scope and Screening Notes

- Source venue page: https://papers.cool/venue/{CONF}.{YEAR}?group={Group}&show={N}
- Venue: {CONF} {YEAR} {Group}
- Screening focus: {一句话说明筛选主题与边界}
- Note: 中文摘要为翻译/凝练版本，非逐字直译；英文摘要为基于官方 abstract 的整理。

## 1. {English Title}

- 中文标题：{Chinese Title}
- Relevance: {为何与主题相关}
- Keywords: {关键词，逗号分隔}
- Sources:
  - Venue listing: https://papers.cool/venue/{CONF}.{YEAR}?group={Group}&show={N}
  - OpenReview: https://openreview.net/forum?id={ID}

### English Abstract

{English abstract}

### 中文摘要

{Chinese abstract}

## 2. ...
```

> 当命中论文很多（几十篇以上）且用户只要快速浏览时，可改用**表格精简版**：每篇一行 `| OpenReview ID | Title | 一句话摘要 |`，按子主题分组。数量大时可在筛选后问用户要详版还是精简版。

## 注意事项

- `show` 一定要**大于** openaccept.org 上查到的总数，否则只返回前 N 篇，会漏论文
- OpenReview ID 取 URL 中 `id=` 的值，作为论文唯一标识，便于去重与回链
- 翻译交给子 agent 时，单篇单传，要求只返回译文
- 抓取的列表页是动态渲染时，可保存一份本地 HTML 副本便于复查（如 `/tmp/{conf}{year}_poster_papers.html`）
