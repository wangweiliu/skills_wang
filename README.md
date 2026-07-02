# skills_wang

个人 Claude Code skill 集合。每个 skill 一个目录，目录内为 `SKILL.md`（带 frontmatter）。

## Skills

- `search-paper/` — 按主题检索顶会（ACL/EMNLP/ICLR/ICML/NeurIPS）某年份论文，整理中英文标题与摘要，保存到 `~/workspace/paper`。

## 安装

软链整个 skill 目录到 `~/.claude/skills/`（本机路径示例）：

```bash
ln -s /Users/wwl/workspace/useful_tools/skills/skills_wang/search-paper ~/.claude/skills/search-paper
```

重启 Claude Code 会话后，用 `/search-paper` 调用，或按 description 自动触发。卸载：`rm ~/.claude/skills/search-paper`。
