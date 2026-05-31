---
title: Apple GPU (AGX) 架构
created: 2026-05-31
updated: 2026-05-31
type: entity
tags: [apple-m-series, architecture, tile-based-rendering, unified-memory, ray-tracing, metal]
sources: [raw/articles/apple-m4-wikipedia.md, raw/articles/apple-m5-wikipedia.md, raw/articles/asahi-mesa-docs.md]
confidence: high
---

# Apple GPU (AGX) 架构

Apple 自研 GPU，内部代号 **AGX**，集成于 Apple Silicon 全系 SoC（A 系列 iPhone/iPad、M 系列 Mac）。

## 架构概览

- **渲染架构**: Tile-Based Deferred Rendering (TBDR)
- **着色器**: Unified Shader Cores (USC)，统一标量着色引擎
- **API**: Metal（自有）、OpenGL ES（via Metal 翻译层）
- **制程**: 依赖 TSMC 先进制程（3nm N3E/N3P）
- **内存**: 统一内存架构 (UMA)，CPU/GPU/NPU 共享 LPDDR5X

## 产品演进

### M3 系列 (2023)
- 首次引入硬件光线追踪、Dynamic Caching、Mesh Shading
- 10 核 GPU (base)，TSMC 第一代 3nm (N3B)

### M4 系列 (2024-2025)
- TSMC 第二代 3nm (N3E)，28B 晶体管
- GPU: 8/10 核 (base)，16/20 核 (Pro)，32/40 核 (Max)
- 光追引擎性能较 M3 翻倍
- 内存带宽: 120 GB/s (base) / 273 GB/s (Pro) / 546 GB/s (Max)
- 支持 ARMv9.2a + SME

### M5 系列 (2025-2026) ⭐ 最新
- TSMC 第三代 3nm (N3P)
- **重大变革: Neural Accelerator 嵌入每个 GPU 核**
  - AI 峰值算力为 M4 的 4x，M1 的 6x
  - 可通过 Metal 4 Tensor API 直接编程
- GPU 核心: 8/10 (base)，16/20 (Pro)，32/40 (Max)
- 三代光追引擎，光追性能 +45% (vs M4 base)
- 图形性能 +30% (base) / +20% (Pro/Max)
- Dynamic Caching 第二代
- M5 Pro/Max 采用 **Fusion Architecture** 双 die 封装
- 内存带宽: 153.6 GB/s (base) / 307 GB/s (Pro) / 614 GB/s (Max)

## AGX 微架构（来自 Asahi Linux 逆向工程）

### 核心组件
- **USC (Unified Shader Cores)**: 统一着色器核心，执行所有着色器类型
- **VDM (Vertex Data Master)**: 顶点数据管理
- **st_var 指令**: 输出 varyings，支持 32-bit 和 16-bit 插值

### Varying 管线
```
顶点着色器 → 重映射硬件 → 系数寄存器 → 片段着色器 → 迭代器
```
复杂的固定功能管线，在着色器核心间传递插值数据。

### 关键设计特征
- 类似 PowerVR 的 TBDR，但系数寄存器预加载由固定功能硬件完成（PowerVR 需要可编程数据序列器）
- 无裁剪平面使能掩码——对 API 兼容有影响（Vulkan vs OpenGL）

## 核心技术方向

| 方向 | 现状 |
|------|------|
| **统一内存 (UMA)** | 行业标杆，CPU/GPU/NPU 零拷贝共享 |
| **光线追踪** | 三代引擎，M5 光追性能领先 |
| **AI 融合** | Neural Accelerator 嵌入 GPU 核，Metal 4 Tensor API |
| **动态缓存** | 第二代，优化 GPU 内存分配 |
| **Mesh Shading** | 硬件加速，M3 起引入 |
| **多 Die 封装** | Fusion Architecture (M5 Pro/Max) |
