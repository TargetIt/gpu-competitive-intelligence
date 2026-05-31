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

## 与苹果/高通的关键差异

- ARM 是 **IP 授权商**，不是芯片设计者——取决于 SoC 厂商的集成水平
- 苹果当年使用的 A 系列 GPU 早期基于 Imagination PowerVR，后自研 AGX
- ARM GPU 3D-only，需外部显示控制器，不如苹果/高通 SoC 集成度高
- Immortalis 品牌意图在高端市场与苹果/高通正面竞争
