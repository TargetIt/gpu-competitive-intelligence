---
title: 移动 GPU 三强对比 (2026)
created: 2026-05-31
updated: 2026-05-31
type: comparison
tags: [comparison, apple-m-series, adreno, immortalis, benchmark, roadmap]
sources: [entities/apple-gpu-agx.md, entities/qualcomm-adreno-gpu.md, entities/arm-mali-immortalis-gpu.md]
confidence: high
---

# 移动 GPU 三强对比 (2026)

Apple、Qualcomm、ARM 最新一代 GPU 架构横向对比。

## 最新旗舰产品

| 维度 | Apple M5 | Qualcomm Adreno 830 | ARM Immortalis-G1 Ultra |
|------|----------|---------------------|-------------------------|
| **发布时间** | 2025.10 (base) / 2026.03 (Pro/Max) | 2024.10 (Snapdragon 8 Elite) | 2025 (5th Gen v14) |
| **渲染架构** | TBDR (AGX) | Tile-Mode + GMEM | Tile-Based (DVS 管线) |
| **核心数** | 8-10 (base) / 16-20 (Pro) / 32-40 (Max) | 3 Slices × 4 CU = 12 CU | 取决于 SoC 厂商配置 |
| **制程** | TSMC N3P (3nm 三代) | TSMC N3E | 取决于代工厂 |
| **光线追踪** | 三代引擎 (HW RT 3rd gen) | Adreno 740 起 (HW RT 1st gen) | Immortalis-G715 起 (HW RT 1st gen) |
| **光追性能** | M5 vs M4: +45% | 初代水平 | 初代水平 |
| **AI 融合** | **Neural Accelerator 嵌入每个 GPU 核** | Hexagon NPU 独立 | 矩阵乘法指令支持 |
| **AI 算力提升** | 4x vs M4, 6x vs M1 | — | — |
| **带宽压缩** | 未公开 (Apple 自研) | UBWC v6 | AFRC |
| **内存架构** | UMA, LPDDR5X | UMA, Write-Combined | UMA (SoC 厂商决定) |
| **内存带宽 (旗舰)** | 614 GB/s (M5 Max) | 约 136 GB/s (8 Elite) | SoC 厂商决定 |
| **API 支持** | Metal 4 (自有) | Vulkan 1.3, DX12, GLES 3.2 | Vulkan 1.4, GLES 3.1 |

## 架构路径对比

### Apple: 垂直整合 + AI 融合
- 芯片/OS/API 全栈自研，优化深度最高
- M5 最大变革: Neural Accelerator 进入 GPU 核心，AI 和图形在硅层面融合
- Metal 4 Tensor API 允许直接编程神经网络
- 多 Die 封装 (Fusion Architecture) 扩展性最强
- **战略方向: GPU 成为 AI 加速器的载体**

### Qualcomm: Slice 架构 + PC 扩张
- Adreno 830 引入 Sliced 架构 (3 Slices × 4 CU × 4MB Cache)
- 独立 NPU (Hexagon) 与 GPU 并行，非深度融合
- 通过 Snapdragon X Elite 大举进入 PC 市场，对标 Apple M 系列
- UBWC 带宽压缩持续迭代到 v6
- **战略方向: 手机 + PC 双线作战，扩大 TAM**

### ARM: IP 授权 + 架构代际跃进
- Immortalis 品牌从 Mali 剥离，主打高端
- DVS (Deferred Vertex Shading) 管线是 5th Gen 核心创新
- 受限于 IP 授权模式，最终产品性能取决于 SoC 厂商实现
- 5th Gen v14 (G1 系列) 持续迭代 DVS
- **战略方向: 提供更高效的 GPU IP，争夺高端授权市场**

## 关键竞争维度

### 1. AI 与 GPU 融合深度
```
Apple M5  >  Qualcomm  >  ARM
(核内融合)   (独立NPU)    (指令级)
```
Apple 在 M5 上实现了质的飞跃——Neural Accelerator 嵌入 GPU 核，这是三者中最激进的 AI-GPU 融合策略。

### 2. 光线追踪成熟度
```
Apple (3代) >> Qualcomm (1代) ≈ ARM (1代)
```
Apple 已有三代光追引擎迭代，生态和性能领先明显。

### 3. 开发者生态
```
Metal (Apple) > Vulkan (Qualcomm/ARM) > DX12 (Qualcomm PC)
```
Apple 的 Metal 是封闭但深度优化的生态；Qualcomm/ARM 依赖标准 API。

### 4. 内存带宽 (旗舰级)
```
M5 Max 614 GB/s >> M5 Pro 307 GB/s > Snapdragon ~136 GB/s
```
Apple 的统一内存带宽优势巨大，直接影响 GPU 性能天花板。

## 待深入方向

- 各家下一代 GPU 路线图（M6、Adreno 9xx、ARM 6th Gen）
- 具体 benchmark 数据对比（GFXBench, 3DMark, SPECview）
- 各家在 XR/空间计算领域的 GPU 策略
- 三星 Exynos 搭载 AMD RDNA GPU 的竞争影响
- Intel/AMD 在轻薄本市场的 GPU 竞争
