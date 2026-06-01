---
title: Early Z / Visibility 技术
created: 2026-06-01
updated: 2026-06-01
type: concept
tags: [architecture, gpu-core, tile-based-rendering]
sources:
  - raw/articles/freedreno-mesa-docs.md
  - raw/articles/asahi-mesa-docs.md
  - raw/articles/mali-wikipedia.md
confidence: high
contested: false
---

# Early Z / Visibility：移动 GPU 的隐藏面消除技术

## 核心问题

在 3D 渲染中，大量像素被前景物体遮挡——如果不加处理，**50–80% 的像素着色计算是浪费的**。Visibility 技术的目标：在像素着色之前确定哪些像素真正可见。

## 技术演进线 (2020–2025)

```
Apple:   HSR (M1, 全系, 逐像素精确) → Dynamic Caching (M3, 片上内存灵活分配)
Qualcomm: LRZ (Adreno 全系, 低精度 Block) → Early Z + Late Z (RB 单元)
ARM:     HSR + Forward Pixel Kill (Midgard+) → DVS (5th Gen, 延迟顶点着色)
```

## 各技术详解

### 1. HSR (Hidden Surface Removal) — Apple AGX

**原理**: 在 Tile Binning 完成后、Fragment Shading 前，对每个 tile 执行逐像素的深度比较。HSR 产出该 tile 的"可见像素列表"—只有这些像素会被送去着色。

**实现**: Asahi Linux 逆向工程显示，HSR 是 AGX 的固定功能硬件单元，与 tile buffer 紧密耦合。HSR 的结果直接控制 Fragment Shader 的调度。

**效果**: **100% 消除 Overdraw**——每个像素最多着色 1 次。

### 2. LRZ (Low Resolution Z) — Qualcomm Adreno

**原理**: 维护一个低分辨率（通常 4×4 像素块）的深度缓冲区。当一个三角形被光栅化时，LRZ 可以快速判断整个 4×4 块是否被更近的几何体完全遮挡。

**位置**: GRAS (Rasterizer) 单元内

**效果**: 约减少 50–70% Overdraw（不如 HSR 精确，但硬件开销更小）

**驱动细节** (来自 Freedreno): LRZ 状态可由驱动控制启用/禁用。对于半透明物体或修改深度的 shader，驱动会禁用 LRZ 以避免错误剔除。

### 3. Forward Pixel Kill — ARM Mali (Midgard 2nd+)

**原理**: 与 HSR 类似但执行时机不同。Forward Pixel Kill 在像素着色**已经开始但尚未完成**时，如果检测到该像素被后续三角形遮挡，则**提前终止着色**。这减少了带宽和 ALU 浪费，但不如 Apple HSR 彻底。

### 4. DVS (Deferred Vertex Shading) — ARM 5th Gen

**原理**: 将 Vertex Shading 延迟到 Tile Binning 和可见性判断之后。传统的管线：
```
Vertex Shader → Primitive Assembly → Tile Binning → Fragment Shader
```
DVS 管线：
```
(Tile Binning 先完成) → 可见性判断 → Vertex Shader (仅可见图元) → Fragment Shader
```
DVS 消除了被遮挡顶点的处理，ARM 声称 **内存带宽 -40%**，性能 +15%。

**这是近 5 年移动 GPU 几何管线最重要的创新**——它解决了 Vertex Shader 的 overdraw 问题（传统 TBDR 只解决 Fragment Shader 的 overdraw）。

## 对比总结

| 技术 | 厂商 | 精确度 | 消除层级 | 硬件成本 |
|------|------|--------|----------|----------|
| HSR | Apple | 逐像素 | Fragment | 高 |
| LRZ | Qualcomm | 4×4 Block | Fragment | 低 |
| Forward Pixel Kill | ARM | 逐像素 | Fragment (进行中) | 中 |
| DVS | ARM | 逐顶点 | Vertex | 中 |

## 参考来源
- [[tile-based-rendering-deep-dive]] — TBDR 宏观对比
- [[qualcomm-adreno-gpu]] — Adreno LRZ 实现
- [[arm-mali-immortalis-gpu]] — ARM DVS 管线
- Freedreno LRZ 文档: Mesa GitLab
- ARM DVS 技术博客: ARM Community Blog
