# Karpathy LLM Wiki Vault · 来源记录

`jason-effi-lab/karpathy-llm-wiki-vault` 是一个基于 Karpathy LLM Wiki 理念的 Obsidian 示例库。它将资料摄取、知识检索和健康检查分别写为 Claude Code Skills，并用索引、操作日志和 Obsidian 双链维护生成的知识页。

- 原网址 [jason-effi-lab/karpathy-llm-wiki-vault](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault)
- 访问日期为 2026-11-27（America/New_York）。核对范围包括 `main` 的提交树、README、`CLAUDE.md`、三个 Skill 定义，以及示例索引、日志和来源页。[固定版本 `18f4e71518af7d0c51a2fc65f5e3ec3043668e54`](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/tree/18f4e71518af7d0c51a2fc65f5e3ec3043668e54)

## 目录与页面规范

- `assets/` 为共用媒体目录。`raw/` 的 `01-articles/`、`02-papers/`、`03-transcripts/`、`04-meeting_notes/` 按资料类型收件，`09-archive/` 保存已处理资料。`wiki/` 分为 `sources/`（一份资料的摘要）、`concepts/`（概念与方法）、`entities/`（人物、组织、工具等）和 `syntheses/`（综合分析）。[README 目录说明](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/README.md#L9-L39)
- `wiki/index.md` 按类别列出双链和一句话说明，`wiki/log.md` 以 `## [YYYY-MM-DD] <动作> | <简述>` 为条目标题追加记录。内容页使用 YAML frontmatter（`title`、`type`、`tags`、`sources`、`last_updated`），正文的「关联连接」使用双链。存在冲突时，规则要求保留各方说法并注明分歧。[CLAUDE.md 页面与日志规范](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/CLAUDE.md#L16-L79)

## 三项工作流

- `ingest` 支持扫描整个收件箱或处理指定文件。读取原件、建立来源摘要、按需扩展或更新实体与概念页，登记索引和日志后再原样移动源文件到归档。未提取到 PDF 正文时记录可获取的文件信息。Skill 将存档排除在摄取范围之外。[ingest 定义](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/.claude/skills/ingest/SKILL.md#L22-L128)
- `query` 从索引定位，再读相关内容页与综合页，以双链标注依据，库内无相关知识时说明。用户同意后可保存综合页并登记索引，查询结果追加到日志。[query 定义](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/.claude/skills/query/SKILL.md#L17-L76)
- `lint` 核对文件与索引的双向覆盖，检查死链、无入链页面和知识冲突。Skill 先生成报告，收到修复确认后才写入并追加日志。[lint 定义](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/.claude/skills/lint/SKILL.md#L20-L68)

## 与原始理念及提交树的差异

- Karpathy 的原文给出不可变原始资料、持续维护的 Wiki 和代理规则三个层次，提出 ingest、query、lint，以及索引与日志。分类目录、摄取后归档、Obsidian 双链和具体 frontmatter 属于此示例库的实现约定。原文也将 `AGENTS.md` 列为可用的规则文件。[Karpathy 原文固定版本](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f/ac46de1ad27f92b28ac95459c782c07f6b8c964a)
- README 列出了 `04-meeting_notes/`、`obsidian-cli` 和 `defuddle`。固定版本的 Git 树没有会议记录目录，只有 ingest、query、lint 三个 Skill。README 把 PDF 纳入媒体目录的描述，提交树中的示例论文存放在 `raw/02-papers/`。[README](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/README.md#L13-L39) · [raw 树](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/tree/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/raw) · [Skill 树](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/tree/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/.claude/skills)
- `CLAUDE.md` 将 `raw/` 定义为只读。ingest 定义允许归档移动，其来源摘要模板填写收件路径，归档步骤未要求同步引用。提交中的归档示例 `The Complete Prompt Engineering Guide (2025).md` 已移动，来源页仍指向旧路径。日志称七份资料均已归档，同一提交的归档目录只有这一份。示例索引还保留了尚未建立的页面链接。[只读规则](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/CLAUDE.md#L5-L14) · [归档步骤](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/.claude/skills/ingest/SKILL.md#L120-L128) · [归档目录](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/tree/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/raw/09-archive) · [示例来源页](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/wiki/sources/%E6%91%98%E8%A6%81-complete-prompt-engineering-guide-2025.md#L1-L7) · [归档日志](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/wiki/log.md#L63-L68) · [索引示例](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault/blob/18f4e71518af7d0c51a2fc65f5e3ec3043668e54/wiki/index.md#L31-L53)
