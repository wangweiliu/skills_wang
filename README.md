# skills_wang

个人 Claude Code skill 集合。每个 skill 一个目录，目录内为 `SKILL.md`（带 frontmatter）。

## Skills

- `search-paper/` — 按主题检索顶会（ACL/EMNLP/ICLR/ICML/NeurIPS）某年份论文，整理中英文标题与摘要，保存到 `~/workspace/paper`。
- `read-paper/` — 按分层、多轮阅读流程理解研究论文，生成筛选、结构、深读和综合笔记。
- `pdf/` — 读取、提取、转换、合并、拆分、OCR 和填写 PDF，附带常用处理脚本。

## 安装

软链整个 skill 目录到 `~/.claude/skills/`（本机路径示例）：

```bash
ln -s /Users/wwl/workspace/useful_tools/skills/skills_wang/search-paper ~/.claude/skills/search-paper
ln -s /Users/wwl/workspace/skills/skills_wang/read-paper ~/.claude/skills/read-paper
ln -s /Users/wwl/workspace/skills/skills_wang/pdf ~/.claude/skills/pdf
```

重启 Claude Code 会话后，用 `/search-paper` 调用，或按 description 自动触发。卸载：`rm ~/.claude/skills/search-paper`。
