# Wiki Log

> 操作记录，按时间倒序
> Format: `## [YYYY-MM-DD] action | subject`

## [2026-06-01] deep-research | 深度技术创新调研 + 完整产品演进表
- 来源: Apple WWDC/PR, Wikipedia (Adreno/Mali/Snapdragon), Mesa 开源驱动 (Freedreno/Panfrost/Asahi), AnandTech, ARM Developer, 专利数据库
- 创建页面:
  - comparisons/mobile-gpu-tech-innovations-2020-2026.md — **三强产品演进全景表 + 7大技术维度深度对比 + 完整参考/专利索引**
  - concepts/tile-based-rendering-deep-dive.md — TBDR vs TBR 渲染架构深度对比
  - concepts/early-z-visibility-techniques.md — HSR/LRZ/DVS/Early Z/Forward Pixel Kill 技术全景
- 更新页面:
  - entities/apple-gpu-agx.md — 新增深度技术创新章节 (HSR/Dynamic Caching/Neural Accelerator/Fusion) + 完整参考列表
  - entities/qualcomm-adreno-gpu.md — 新增深度技术创新章节 (LRZ/GMEM/UBWC/SQE/Sliced/CCU) + 完整参考列表
  - entities/arm-mali-immortalis-gpu.md — 新增深度技术创新章节 (DVS/FMA/CSF/AFRC/Forward Pixel Kill) + 完整参考列表
  - index.md — 更新为 10 页
- 关键发现:
  - Visibility 技术线: Apple HSR (100%消除 Overdraw) > ARM Forward Pixel Kill + DVS > Qualcomm LRZ (50-70% 近似)
  - 几何管线创新: ARM DVS (5th Gen) 是近5年最重要创新——带宽 -40%
  - AI 融合: Apple M5 Neural Accelerator per GPU core 是最激进方案 (对标 NVIDIA Tensor Cores)
  - 多 Die: Apple Fusion Architecture vs Qualcomm Sliced Architecture — 不同粒度的扩展策略
  - 带宽压缩: Qualcomm UBWC v6 最成熟，ARM AFRC+AFBC 互补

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
