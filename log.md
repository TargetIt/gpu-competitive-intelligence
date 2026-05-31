# Wiki Log

> 操作记录，按时间倒序
> Format: `## [YYYY-MM-DD] action | subject`

## [2026-05-31] ingest | 首轮 GPU 竞品调研
- 来源: Wikipedia (Apple M4/M5, Adreno, Mali), Mesa 开源驱动文档 (Freedreno, Panfrost, Asahi)
- 创建页面:
  - entities/apple-gpu-agx.md — Apple GPU 架构
  - entities/qualcomm-adreno-gpu.md — Qualcomm Adreno 架构
  - entities/arm-mali-immortalis-gpu.md — ARM Mali/Immortalis 架构
  - concepts/tile-based-deferred-rendering.md — TBDR 概念
  - comparisons/mobile-gpu-2026-comparison.md — 三强横向对比
- 关键发现:
  - Apple M5: Neural Accelerator 嵌入 GPU 核，AI-GPU 融合最激进
  - Qualcomm Adreno 830: Sliced 架构 + PC 扩张
  - ARM: 5th Gen DVS 管线大幅降低带宽
  - Apple 光追领先两代，内存带宽优势巨大

## [2026-05-31] create | Wiki initialized
- Domain: GPU 竞品调研 — Apple、Qualcomm、ARM 移动 GPU 架构
- Structure created with SCHEMA.md, index.md, log.md
