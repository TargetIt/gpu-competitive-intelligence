---
title: Qualcomm Adreno GPU 架构
created: 2026-05-31
updated: 2026-05-31
type: entity
tags: [adreno, snapdragon, architecture, tile-based-rendering, ray-tracing]
sources: [raw/articles/freedreno-mesa-docs.md, raw/articles/adreno-wikipedia.md]
confidence: high
---

# Qualcomm Adreno GPU 架构

Adreno 是 Qualcomm 自研 GPU IP，集成于 Snapdragon SoC 系列，覆盖手机、PC 和 XR 设备。

## 架构概览

- **渲染架构**: Tile-Mode Renderer（基于分块），支持 GMEM (on-chip) 和 Sysmem (direct) 双模式
- **统一内存**: UMA 架构，Write-Combined 内存为主，部分缓冲区可 Cache-Coherent
- **API 支持**: Vulkan 1.3, OpenGL ES 3.2, OpenGL 4.5, DirectX 12_1, OpenCL 3.0
- **开源驱动**: Freedreno (GLES), Turnip (Vulkan)
- **制程**: 台积电 / 三星双源

## 产品演进

### Adreno 700 系列 (2022-2024)
- **Adreno 740** (Snapdragon 8 Gen 2): 首个支持硬件光线追踪的 Adreno GPU
- API: Vulkan 1.1, DirectX 12_1, OpenGL ES 3.2

### Adreno 800 系列 (2024-) ⭐ 最新
- **Adreno 810** (Snapdragon 7s Gen 3, 2024.08): 首个 800 系列
- **Adreno 830** (Snapdragon 8 Elite/Gen 4): 
  - **Sliced Architecture**: 3 个 Slice × 4 CU，每 Slice 4MB Cache
  - **UBWC v6**: 第六代通用带宽压缩
  - 首个 Snapdragon 8 Elite 搭载

### Adreno X 系列 (2024-) — PC 平台
- **Adreno X1-85** (Snapdragon X Elite): 内部代号 Adreno 741，Adreno 730 放大版
- **Adreno X1-45** (Snapdragon X Plus): 内部代号 Adreno 726
- 支持 DirectX 11/12_1, OpenCL 3.0, Vulkan 1.3
- 定位: 对标苹果 M 系列在 PC 市场

## 微架构（来自 Freedreno 逆向工程）

### 核心硬件模块
| 缩写 | 名称 | 功能 |
|------|------|------|
| **SP** | Shader Processor | 统一标量着色器引擎 |
| **TP** | Texture Processor | 纹理处理 |
| **UCHE** | Unified L2 Cache | 统一二级缓存 |
| **CCU** | Color Cache Unit | 颜色缓存（独立于 UCHE） |
| **GMEM** | GPU Memory | 片上 128KB–1MB tile 缓冲 |
| **LRZ** | Low Resolution Z | 低分辨率深度提前剔除 |
| **SQE** | Simple Queue Engine | a6xx+ 微控制器，取代 PFP/ME |
| **GRAS** | Rasterizer | 光栅化 + LRZ |
| **RB** | Render Backend | Early/Late Z 测试、混合、写出 |

### 命令处理器演进
```
Adreno 2xx-4xx: PFP → ME (处理 PM4 命令)
Adreno 6xx+:   SQE (微控制器，运行 microcode，直接写硬件寄存器)
```

### 缓存层次
- **UCHE** (L2): 统一服务于顶点获取、VSC 写入、纹理 L1、LRZ、存储图像
- **CCU** (独立): 2D blit、Sysmem 渲染目标访问、GMEM 模式下的 resolve
- CCU 内存来自 GMEM 的 carveout

### Tile Rendering 双模式
1. **GMEM 模式**: 渲染目标驻留片上 GMEM，减少内存带宽
2. **Sysmem 模式**: 直接渲染到系统内存，绕开 tiling

## 核心技术方向

| 方向 | 现状 |
|------|------|
| **Sliced 架构** | Adreno 830 引入，多 Slice + 独立 Cache |
| **带宽压缩** | UBWC v6，持续迭代 |
| **光线追踪** | 740 起硬件支持 |
| **PC 市场** | Adreno X 系列，DX12/Vulkan 完整支持 |
| **微控制器 CMD** | SQE 替代固定功能 CMD 处理器 |
