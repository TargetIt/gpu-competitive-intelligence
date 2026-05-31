# Wiki Schema

## Domain
GPU 芯片竞品调研 — 聚焦移动/嵌入式 GPU 架构：Apple、Qualcomm、ARM 及其竞争对手。
覆盖：微架构设计、制程工艺、图形 API 支持、AI 加速、光线追踪、能效比、统一内存等维度。

## Conventions
- 文件名：小写英文 + 连字符（如 `apple-m4-gpu.md`、`tile-based-deferred-rendering.md`）
- 每个 wiki 页面必须以 YAML frontmatter 开头（见下方模板）
- 使用 `[[wikilinks]]` 链接页面（每页至少 2 条出链）
- 更新页面时必须更新 `updated` 日期
- 每个新页面必须添加到 `index.md` 对应分类下
- 每次操作必须追加到 `log.md`
- **出处标记：** 综合 3+ 来源的页面，在段落末尾附加 `^[raw/articles/source.md]`

## Frontmatter
```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query
tags: [从下方分类选取]
sources: [raw/articles/source-name.md]
confidence: high | medium | low
contested: false | true
contradictions: [other-page-slug]
---
```

## Tag Taxonomy
- 架构: architecture, microarchitecture, gpu-core, shader-core
- 技术: tile-based-rendering, ray-tracing, unified-memory, tbu, compute-units, npu
- 制程: tsmc-n3e, tsmc-n4p, samsung-foundry, finfet
- API: metal, vulkan, opengl-es, directx
- 产品: apple-m-series, apple-a-series, snapdragon, adreno, mali, immortalis
- 分析: comparison, benchmark, roadmap, patent
- 源类型: paper, whitepaper, keynote, blog, patent, analyst-report

## Page Thresholds
- 实体/概念出现在 2+ 来源中或是一篇来源的核心主题 → 创建页面
- 来源中提到已有页面的内容 → 追加到已有页面
- 顺便提及、次要细节 → 不创建页面
- 页面超过 200 行 → 拆分为子主题
- 内容完全被替代 → 移至 `_archive/`

## Entity Pages
每个竞品 GPU / 公司包含：
- 概述 / 定位
- 关键参数与时间线
- 架构特点
- 与其他实体的关系（[[wikilinks]]）
- 来源引用

## Concept Pages
每个核心技术概念包含：
- 定义与原理
- 各公司实现方式对比
- 发展演进
- 开放问题
- 相关概念（[[wikilinks]]）

## Comparison Pages
横向对比包含：
- 对比目的
- 多维度对比（建议使用表格）
- 结论
- 来源

## Update Policy
- 新信息与已有内容冲突时：保留双方观点并标注日期和来源
- 在 frontmatter 中标记 `contested: true` 和 `contradictions: [page-name]`
- 在 lint 报告中标记供用户审核
