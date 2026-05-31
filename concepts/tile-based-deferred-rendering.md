---
title: Tile-Based Deferred Rendering (TBDR)
created: 2026-05-31
updated: 2026-05-31
type: concept
tags: [tile-based-rendering, architecture, gpu-core]
sources: [entities/apple-gpu-agx.md, entities/qualcomm-adreno-gpu.md, entities/arm-mali-immortalis-gpu.md]
confidence: high
---

# Tile-Based Deferred Rendering (TBDR)

移动 GPU 的主流渲染架构，Apple、Qualcomm、ARM 三家的 GPU 均采用此方案或其变体。

## 基本原理

传统 Immediate Mode Rendering (IMR) 按 Draw Call 顺序立即处理每个三角形，需要完整的帧缓冲带宽。

TBDR 将屏幕分割为小块 (tile, 通常 16×16 或 32×32 像素)，分两个阶段：

```
Phase 1: Binning (分块)
  将几何体分配到各 tile → 生成 tile 列表
  ↓
Phase 2: Rendering (渲染)
  逐 tile 渲染：从片上内存 (GMEM/Tile Buffer) 读写
  → 解决 tile → 写入系统内存
```

**核心优势**: 帧缓冲访问在片上完成，大幅降低内存带宽和功耗。

## 三家实现对比

### Apple AGX
- 类似 PowerVR 的 TBDR 血统
- 系数寄存器预加载由**固定功能硬件**完成（PowerVR 需可编程数据序列器）
- 精细的 varying 管线: 支持 32-bit 和 16-bit 插值
- 无裁剪平面使能掩码

### Qualcomm Adreno
- **双模式**: GMEM (tile) 和 Sysmem (direct)
- GMEM 大小: 128KB–1MB (SKU 相关)
- LRZ (Low Resolution Z): 在 binning 阶段填充低分辨率深度 → 提前拒绝片段
- CCU (Color Cache Unit) 独立于 UCHE (L2 Cache)

### ARM Mali
- 经典 Tile-Based，3D-only
- Bifrost 起引入 IDK (Intra-tile Data Keep)
- Valhall 起优化 tile 调度
- 5th Gen 引入 DVS 管线进一步降低带宽

## 关键优化技术

| 技术 | 说明 | 采用方 |
|------|------|--------|
| **LRZ** | 低分辨率深度提前拒绝 | Qualcomm |
| **DVS** | 延迟顶点着色 | ARM (5th Gen) |
| **AFRC / UBWC** | 帧缓冲压缩 | ARM / Qualcomm |
| **Dynamic Caching** | GPU 内存在片动态分配 | Apple (M3+) |

## 与桌面 GPU (IMR) 的对比

| 维度 | TBDR (移动) | IMR (桌面) |
|------|-------------|------------|
| 内存带宽 | 低（片上 tile） | 高（全帧缓冲） |
| 功耗 | 极低 | 高 |
| 几何复杂度 | 受 binning 限制 | 无限制 |
| 适合场景 | 移动/嵌入式 | 桌面/服务器 |
