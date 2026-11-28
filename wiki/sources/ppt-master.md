---
title: PPT Master
type: source
tags: [powerpoint, 演示文稿]
sources:
  - raw/09-archive/ppt-master.md
last_updated: 2026-11-27
---

# PPT Master

PPT Master 是一个由 AI Agent 驱动的 PowerPoint 生成项目。给它一个主题、PDF、DOCX、Markdown 或网页，它会整理内容、设计页面并在本地导出可编辑的 `.pptx`。适用于先生成演示稿，再用 PowerPoint 修改文字、形状或版式的场景。[中文 README · 产品定位](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/README_CN.md#L97-L119)

## 使用方式

1. 准备 Python 3.10–3.14，以及一个能读写文件并执行命令的 Agent。完整仓库安装可在项目根目录用 `python3 -m pip install -r requirements.txt` 安装依赖。[Getting Started · 安装和工作目录](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/docs/getting-started.md#L20-L44)
2. 在 Agent 中提供素材和演示目标，例如「用这份报告做一份给团队汇报的演示稿」。默认流程会先确认受众、用途、画布和模板选择，再确认页数和视觉方案。Quick 模式可跳过这些确认。[Getting Started · 生成与快速模式](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/docs/getting-started.md#L86-L130)
3. 在 Agent 报告的项目目录下查找 `exports/<项目名>_<时间戳>.pptx`。项目也支持根据演讲者备注生成逐页配音，并将音频嵌入演示稿。[Getting Started · 成品路径](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/docs/getting-started.md#L86-L100) · [旁白与视频](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/docs/getting-started.md#L161-L174)

## 选用时要区分的能力

- **沿用现成演示稿还是提炼模板。** 要把新内容填进已有 `.pptx` 的页面，可走 Edit Native PPTX。要从现有稿件提炼模板、以后用它生成新稿，可走 Create Template，再用 Generate PPTX。[Getting Started · 模板](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/docs/getting-started.md#L46-L84)
- **编辑形状还是编辑图表数据。** 默认导出的图表和表格可按形状编辑。需要 PowerPoint 的原生图表或表格对象时，可通过 `--native-charts-and-tables` 另导出一个版本。[中文 README · 输出说明](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/README_CN.md#L324-L328)
- **动画与转场兼容性。** 项目文档以 Microsoft PowerPoint 为主要验证对象。Keynote、WPS 或 LibreOffice 打开同一文件时，部分动画效果可能有差异。[Getting Started · 动画与转场](https://github.com/hugohe3/ppt-master/blob/63a03673d5c3c928e7f52983a2c8ec65bac30002/docs/getting-started.md#L146-L159)

## 来源

[PPT Master 来源记录](../../raw/09-archive/ppt-master.md)保存了原仓库、访问日期和固定版本。本条目依据上游文档整理，尚未在本项目中实测生成效果。
