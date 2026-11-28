# LLM Wiki 知识库

用 Markdown 管理原始资料，由 Codex 将资料整理成有出处、可交叉查阅的 Wiki。在 Obsidian 中打开仓库根目录即可浏览。

- [知识索引](wiki/index.md)汇总已收录的条目。
- [原始资料指南](raw/README.md)说明待收录资料的放置位置和归档方式。
- [维护规则](AGENTS.md)定义页面格式和维护流程。
- [更新日志](wiki/log.md)记录资料收录、巡检和结构调整。

## 目录结构

```text
.
├── AGENTS.md            Codex 维护规则
├── .agents/skills/      收录、查询、巡检工作流
├── assets/              图片及媒体附件
├── raw/                 原始资料
│   ├── 01-articles/     网页剪藏、技术文章
│   ├── 02-papers/       论文、研究报告
│   ├── 03-transcripts/  视频、播客等转录稿
│   ├── 04-meeting_notes/ 会议纪要、对话摘录、笔记
│   └── 09-archive/      已收录的原始资料
└── wiki/                可维护的知识页
    ├── index.md         知识索引
    ├── log.md           更新日志
    ├── sources/         来源摘要
    ├── entities/        人物、组织、项目、产品
    ├── concepts/        概念、框架、方法
    └── syntheses/       跨资料专题与综合分析
```

## 在 Codex 中使用

- `$wiki-ingest` 或「收录收件箱里的资料」。也可以指定文件路径或网页链接。
- `$wiki-query` 或「根据 Wiki 介绍 PPT Master，并附上出处」。需要存成专题时，直接要求写回 Wiki。
- `$wiki-lint` 或「检查 Wiki 的链接、索引和可能过时的结论」。

在 Obsidian 的「文件与链接」中可将附件目录设为 `assets/`，新链接格式设为相对路径，并关闭自动生成 Wikilink。相对 Markdown 链接可在 Obsidian 和 GitHub 中打开。[Obsidian 链接说明](https://obsidian.md/help/links)

结构参考 [Karpathy LLM Wiki Vault 的来源摘要](wiki/sources/karpathy-llm-wiki-vault.md)和 [Andrej Karpathy 的 LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)。
