---
title: ARM Mali/Immortalis GPU 架构
created: 2026-05-31
updated: 2026-05-31
type: entity
tags: [mali, immortalis, architecture, tile-based-rendering, ray-tracing, vulkan]
sources: [raw/articles/mali-wikipedia.md, raw/articles/panfrost-mesa-docs.md]
confidence: high
---

# ARM Mali/Immortalis GPU 架构

ARM 的 GPU IP 核，授权给苹果（早期）、三星、联发科、华为等 SoC 厂商。Immortalis 是 2022 年起的高端品牌线。

## 架构演进

```
Utgard (2005)        — 非统一着色器（分离 VS/PS）
  ↓
Midgard v4-v5 (2010) — 统一着色器，T600-T880
  ↓
Bifrost v6-v7 (2016) — G31, G51, G52, G71, G72, G76
  ↓
Valhall v9-v10 (2019)— G57, G77, G78, G310, G510, G610
  ↓
4th Gen (2022)       — Immortalis-G715, Mali-G715, G615
  ↓
5th Gen (2023)       — Immortalis-G720, Mali-G720, G620
  ↓
5th Gen v13-v14 (2024-25) — G725, G1-Pro/Premium/Ultra
```

## 各代关键技术特征

### Valhall (2019)
- 超标量引擎
- 简化标量 ISA
- 动态调度
- Mali-G77: 最多 16 核，512KB–2MB L2 Cache
- 性能密度 +30%，能效 +30% (vs G76)

### Valhall 4th Gen (2022)
- 首次引入 **Immortalis** 品牌（旗舰线）
- **硬件光线追踪** — Immortalis-G715 起
- Variable Rate Shading (VRS)
- 新执行引擎: FMA 块翻倍，Matrix Multiply 指令
- ARM Fixed Rate Compression (AFRC)
- 性能 +15%，能效 +15% (vs G710)

### 5th Gen (2023) ⭐
- Immortalis-G720 / Mali-G720 / Mali-G620
- **Deferred Vertex Shading (DVS) 管线** — 核心创新
- 性能 +15%，内存带宽 -40% (vs G715)
- DVS 延迟顶点着色，减少几何处理带宽

### 5th Gen v13-v14 (2024-2025) ⭐ 最新
- G725 (v13), G1-Pro/Premium/Ultra (v14)
- Vulkan 1.4 支持（PanVK 已 conformant）
- 持续优化 DVS 管线

## 技术特征

- **渲染架构**: Tile-Based，3D-only（无显示控制器，需外部 Display Controller）
- **API 支持**: OpenGL ES 3.1, Vulkan 1.4 (PanVK)
- **开源驱动**: Panfrost (GLES), PanVK (Vulkan)
- **授权模式**: IP 核授权，由 SoC 厂商集成和定制

## 核心技术方向

| 方向 | 现状 |
|------|------|
| **DVS 管线** | 5th Gen 核心创新，大幅降低带宽 |
| **光线追踪** | Immortalis-G715 起硬件支持 |
| **VRS** | 4th Gen 起支持 |
| **矩阵乘法** | 4th Gen 执行引擎新增 Matrix Multiply |
| **AFRC 压缩** | 自有定帧率压缩 |
| **高端品牌** | Immortalis 系列对标苹果/高通旗舰 |

---

## 深度技术创新

### 1. DVS (Deferred Vertex Shading) — 几何管线革新
**技术点**: 延迟顶点着色到可见性判断之后
**原理**: 传统管线 Vertex Shader → Tile Binning → Fragment Shader。DVS 改为：Tile Binning → 可见性判断 → Vertex Shader（仅可见图元）→ Fragment Shader。
**效果**: 内存带宽 **-40%**，性能 +15%。这是近 5 年移动 GPU 几何管线最重要的创新。
**参考**: ARM Community Blog — 5th Gen GPU Architecture [(link)](https://community.arm.com/arm-community-blogs/b/graphics-and-gaming-blog)

### 2. FMA Block 翻倍 + Matrix Multiply — 执行引擎
**技术点**: Valhall 4th Gen 执行引擎重构
**原理**: 4th Gen 将 FMA (Fused Multiply-Add) block 大小翻倍，并新增 Matrix Multiply 指令——在 shader core 内提供基础 ML 加速能力。
**参考**: ARM TCS22 发布

### 3. CSF (Command Stream Frontend) — 固件调度
**技术点**: 固件替代硬件 Job Manager
**原理**: Valhall 3rd Gen (G710) 用 CSF 固件调度器替代传统的固定功能 Job Manager。CSF 运行在 GPU 微控制器上，可固件升级，支持更灵活的上下文切换和抢占。
**参考**: Panfrost 驱动文档 [(link)](https://docs.mesa3d.org/drivers/panfrost.html)

### 4. AFRC (ARM Fixed Rate Compression) — 带宽压缩
**技术点**: 定帧率压缩
**原理**: 4th Gen 引入的 AFRC 与 AFBC 互补。AFRC 针对固定功能管线（tile resolve、display output）做无损压缩，减少 DRAM 带宽。
**参考**: ARM Developer — Frame Buffer Compression [(link)](https://developer.arm.com/Architectures/Frame%20Buffer%20Compression)

### 5. Forward Pixel Kill — 着色中 Overdraw 消除
**技术点**: 着色进行中的像素终止
**原理**: Midgard 2nd 起支持，在像素着色进行中检测到被遮挡时提前终止。不如 Apple HSR 彻底（提前终止而非完全跳过），但比 Qualcomm LRZ 精确。
**参考**: ARM Mali Wikipedia [(link)](https://en.wikipedia.org/wiki/Mali_(processor))

## 完整参考列表

### ARM 官方
- ARM GPU Architecture: https://developer.arm.com/Architectures/GPU%20Architecture
- ARM Ray Tracing Guide: https://developer.arm.com/documentation/101897/latest/Ray-tracing
- ARM AFBC/AFRC Specification: https://developer.arm.com/Architectures/Frame%20Buffer%20Compression
- ARM Community Blog — 5th Gen GPU: https://community.arm.com/arm-community-blogs/b/graphics-and-gaming-blog

### 开源驱动 / 逆向工程
- Panfrost Mesa 驱动: https://docs.mesa3d.org/drivers/panfrost.html
- PanVK Vulkan 驱动: https://docs.mesa3d.org/drivers/panvk.html

### Wikipedia
- Mali (processor): https://en.wikipedia.org/wiki/Mali_(processor)

### 相关 Wiki 页面
- [[tile-based-rendering-deep-dive]] — TBDR vs TBR 对比
- [[early-z-visibility-techniques]] — HSR/LRZ/DVS 技术对比
- [[mobile-gpu-tech-innovations-2020-2026]] — 三强产品演进全景表

## 与苹果/高通的关键差异

- ARM 是 **IP 授权商**，不是芯片设计者——取决于 SoC 厂商的集成水平
- 苹果当年使用的 A 系列 GPU 早期基于 Imagination PowerVR，后自研 AGX
- ARM GPU 3D-only，需外部显示控制器，不如苹果/高通 SoC 集成度高
- Immortalis 品牌意图在高端市场与苹果/高通正面竞争
