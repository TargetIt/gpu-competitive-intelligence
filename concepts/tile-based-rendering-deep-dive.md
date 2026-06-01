---
title: TBDR vs TBR 渲染架构深度对比
created: 2026-06-01
updated: 2026-06-01
type: concept
tags: [tile-based-rendering, architecture, gpu-core, comparison]
sources:
  - raw/articles/apple-m4-wikipedia.md
  - raw/articles/asahi-mesa-docs.md
  - raw/articles/freedreno-mesa-docs.md
confidence: high
contested: false
---

# TBDR vs TBR：移动 GPU 渲染架构核心差异

## 定义

移动 GPU 广泛使用**分块渲染 (Tile-Based Rendering)**，将屏幕分割为小方块（16×16 或 32×32 像素），逐块处理以减少片上内存和带宽需求。

但不同厂商在 **"Deferred"（延迟着色）** 这一环节有本质差异：

| 类型 | 代表厂商 | 定义 |
|------|----------|------|
| **TBDR** (Tile-Based Deferred Rendering) | Apple AGX, ARM Mali | 像素着色**完全延迟**到可见性判断 (HSR) 之后 |
| **TBR** (Tile-Based Rendering) | Qualcomm Adreno | 分块渲染，但**不保证**在 HSR 之后才着色 |

## 管线流程对比

### Apple AGX TBDR
```
顶点处理 (TA) → Tile Binning → HSR (逐 tile) → Fragment Shading → Tile Resolve
                                    ↑ 此阶段后才着色
```

### Qualcomm Adreno TBR
```
顶点处理 → Tile Binning → (Early Z/LRZ) → Fragment Shading → Late Z → GMEM Resolve
                              ↑ 低精度近似剔除     ↑ 可能着色后被丢弃
```

### ARM Mali TBDR
```
顶点处理 → Tile Binning → HSR + Forward Pixel Kill → Fragment Shading → Tile Resolve
                                    ↑ ARM 也有 HSR，但 DVS 进一步优化几何阶段
```

## 为什么 TBDR 更节能

1. **零 Overdraw**: HSR 后只有 1 个 fragment 需要着色（离相机最近的）
2. **Tile 本地性**: 所有深度/颜色读写都在片上 tile buffer 完成，不访问 DRAM
3. **带宽节约**: Tile resolve 时只写最终颜色到帧缓冲

Adreno 的 TBR 依赖 LRZ 做近似剔除，但不如 HSR 精确。这意味着在复杂场景中，Adreno 可能着色更多最终不可见的像素——但 Adreno 的 GMEM 更大，且 UBWC 压缩弥补部分带宽劣势。

## 参考来源
- [[apple-gpu-agx]] — Apple AGX 的 TBDR 实现
- [[qualcomm-adreno-gpu]] — Adreno 的 TBR + GMEM 双模式
- [[arm-mali-immortalis-gpu]] — ARM 的 TBDR + DVS 演进
- Asahi Linux AGX Documentation: https://asahilinux.org/docs/hw/soc/agx/
- Wikipedia Tiled Rendering: https://en.wikipedia.org/wiki/Tiled_rendering
