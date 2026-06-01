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

---

## 深度技术创新

### 1. HSR (Hidden Surface Removal) — Visibility
**技术点**: 逐像素精确可见性判断
**原理**: 在 Tile Binning 完成后，Fragment Shading 前，HSR 固定功能单元对每个 tile 执行深度比较，产出"可见像素列表"。只有这些像素进入着色阶段。
**效果**: **100% 消除 Overdraw**——每像素至多着色 1 次。
**与竞品差异**: Adreno 的 LRZ 是 4×4 block 级近似判断，ARM 的 Forward Pixel Kill 是着色中的打断——都不如 Apple HSR 精确彻底。
**参考**: Asahi Linux AGX 逆向文档 [(link)](https://asahilinux.org/docs/hw/soc/agx/)

### 2. Dynamic Caching — 片上内存管理
**技术点**: 运行时动态分配片上 SRAM
**原理**: 传统 GPU 在编译期静态划分寄存器/threadgroup/tile 内存。Dynamic Caching 在运行时按任务需求动态分配——充分利用片上 SRAM，减少 register spilling，提高 GPU 利用率。
**来源**: Apple 称为"Apple GPU 历史上最大的重新设计" (WWDC Tech Talk 111375)

### 3. Neural Accelerator per GPU Core — AI 融合
**技术点**: GPU 核内 AI 推理加速单元
**原理**: M5 在每个 GPU 核内嵌入专用 Neural Accelerator（区别于独立的 Neural Engine），通过 Metal 4 Tensor API 编程。支持矩阵乘法、卷积、注意力等 ML 原语。**这是对标 NVIDIA Tensor Cores 的分布式方案**。
**效果**: M5 GPU AI 性能 = 4× M4 GPU = 6× M1 GPU

### 4. UltraFusion → Fusion Architecture — 多 Die 封装
**技术点**: 硅中介层互联 → 双 die 键合
**演化**:
- **UltraFusion** (M1/M2 Ultra): 2.5 TB/s 硅中介层连接两个相同 Max die
- **Fusion Architecture** (M5 Pro/Max): 两个异构 die **键合为单一逻辑 SoC**，分布 CPU/GPU/NPU/内存控制器

## 完整参考列表

### Apple 官方
- M1 PR: https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/
- M3 PR: https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max/
- M4 Pro/Max PR: https://www.apple.com/newsroom/2024/10/apple-introduces-m4-pro-and-m4-max
- M5 PR: https://www.apple.com/newsroom/2025/10/apple-unleashes-m5/
- M5 Pro/Max PR: https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max/

### WWDC 技术 Session
- WWDC 2020 (TBDR for Mac): https://developer.apple.com/videos/play/wwdc2020/10631
- WWDC 2022 (Metal 3 Mesh Shaders): https://developer.apple.com/videos/play/wwdc2022/10066
- Tech Talk 111375 (M3 Dynamic Caching): https://developer.apple.com/videos/play/tech-talks/111375

### 反向工程 / 第三方分析
- Asahi Linux AGX Docs: https://asahilinux.org/docs/hw/soc/agx/
- AnandTech M1 Max GPU: https://www.anandtech.com/show/17024/apple-m1-max-performance-review/6
- AnandTech M1 Ultra: https://www.anandtech.com/show/17306

### 相关 Wiki 页面
- [[tile-based-rendering-deep-dive]] — TBDR vs TBR 对比
- [[early-z-visibility-techniques]] — HSR/LRZ/DVS 技术对比
- [[mobile-gpu-tech-innovations-2020-2026]] — 三强产品演进全景表
