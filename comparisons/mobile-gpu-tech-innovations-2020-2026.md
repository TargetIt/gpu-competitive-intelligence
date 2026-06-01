---
title: 移动 GPU 技术演进全景 (2020-2026)
created: 2026-06-01
updated: 2026-06-01
type: comparison
tags: [comparison, architecture, tile-based-rendering, ray-tracing, benchmark, roadmap]
sources:
  - raw/articles/apple-m5-wikipedia.md
  - raw/articles/adreno-wikipedia.md
  - raw/articles/mali-wikipedia.md
  - raw/articles/asahi-mesa-docs.md
  - raw/articles/freedreno-mesa-docs.md
  - raw/articles/panfrost-mesa-docs.md
confidence: high
contested: false
---

# 移动 GPU 技术演进全景 (2020–2026)

> Apple AGX、Qualcomm Adreno、ARM Mali/Immortalis 三强产品演进、核心创新、关键技术点深度对比

---

## 一、产品演进时间线总表

### Apple GPU (AGX) — M1 → M5 (2020–2026)

| 年份 | 芯片 | 制程 | GPU 核心数 | 关键技术点 | 论文/专利/官方来源 |
|------|------|------|------------|------------|---------------------|
| 2020.11 | **M1** | TSMC N5 | 7–8 | TBDR 首次落地 Mac；统一内存 UMA；零拷贝 CPU-GPU 共享；ASC 协处理器调度 | Apple M1 PR [(link)](https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/); Asahi AGX Docs [(link)](https://asahilinux.org/docs/hw/soc/agx/) |
| 2021.10 | **M1 Pro/Max** | TSMC N5 | 14–32 | UltraFusion 2.5TB/s 硅中介层互联；双倍内存位宽 (512-bit) | Apple M1 Pro/Max PR [(link)](https://www.apple.com/newsroom/2021/10/introducing-m1-pro-and-m1-max/); AnandTech 分析 [(link)](https://www.anandtech.com/show/17024/apple-m1-max-performance-review) |
| 2022.03 | **M1 Ultra** | TSMC N5 | 48–64 | UltraFusion 双 Max die 拼接；114B 晶体管；800 GB/s 带宽 | AnandTech M1 Ultra [(link)](https://www.anandtech.com/show/17306) |
| 2022.06 | **M2** | TSMC N5P | 8–10 | 25% 晶体管增加；35% GPU 性能提升 | Apple M2 PR [(link)](https://www.apple.com/newsroom/2022/06/apple-unveils-m2/) |
| 2023.10 | **M3** | TSMC N3B | 8–40 | **Dynamic Caching** 动态片上内存分配；**硬件光追** (1st gen)；**Mesh Shading**；Vulkan via MoltenVK | Apple M3 PR [(link)](https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max/); WWDC Tech Talk [(link)](https://developer.apple.com/videos/play/tech-talks/111375) |
| 2024.05 | **M4** | TSMC N3E | 8–40 | **光追引擎 2× 提速** (2nd gen)；ARMv9.2-A + SME；Neural Engine 38 TOPS | Apple M4 PR [(link)](https://www.apple.com/newsroom/2024/10/apple-introduces-m4-pro-and-m4-max) |
| 2025.10 | **M5** | TSMC N3P | 8–40 | **Neural Accelerator 嵌入每 GPU 核**；2nd-gen Dynamic Caching；3rd-gen 光追 | Apple M5 PR [(link)](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5/) |
| 2026.03 | **M5 Pro/Max** | TSMC N3P | 16–40 | **Fusion Architecture** 双 die 键合封装；全性能核 CPU | Apple M5 Pro/Max PR [(link)](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max/) |

### Qualcomm Adreno GPU — 600 → 800 系列 (2020–2025)

| 年份 | GPU | 搭载 SoC | 制程 | 关键技术点 | 论文/专利/官方来源 |
|------|-----|----------|------|------------|---------------------|
| 2020.12 | **Adreno 660** | Snapdragon 888 | Samsung 5LPE | **首个移动 GPU 支持 VRS**；GMEM tile 渲染；LRZ 低精度深度剔除 | Wikipedia Adreno [(link)](https://en.wikipedia.org/wiki/Adreno); Freedreno docs [(link)](https://docs.mesa3d.org/drivers/freedreno.html) |
| 2021.12 | **Adreno 730** | Snapdragon 8 Gen 1 | Samsung 4LPX | SQE 微控制器 CMD 处理；UBWC 带宽压缩；UCHE 统一 L2 Cache | Freedreno a6xx [(link)](https://gitlab.freedesktop.org/mesa/mesa/-/tree/main/src/gallium/drivers/freedreno) |
| 2022.11 | **Adreno 740** | Snapdragon 8 Gen 2 | TSMC N4 | **首个 Adreno 硬件光追**；Vulkan 1.3；CCU 独立颜色缓存 | Qualcomm Snapdragon Summit 2022 |
| 2023.10 | **Adreno 750** | Snapdragon 8 Gen 3 | TSMC N4P | 光追性能提升；UBWC 继续迭代 | Qualcomm Snapdragon Summit 2023 |
| 2024.08 | **Adreno 810** | Snapdragon 7s Gen 3 | TSMC N4 | 首个 800 系列 GPU | Qualcomm 产品页 |
| 2024.10 | **Adreno 830** | Snapdragon 8 Elite | TSMC N3E | **Sliced Architecture**：3 Slice × 4 CU，每 Slice 4MB Cache；**UBWC v6** | Wikipedia Adreno 800 [(link)](https://en.wikipedia.org/wiki/Adreno); Snapdragon Summit 2024 |
| 2024.06 | **Adreno X1-85** | Snapdragon X Elite | TSMC N4 | 内部代号 Adreno 741，Adreno 730 放大版；DX12/Vulkan 1.3/OpenCL 3.0；PC 平台首发 | Qualcomm X Elite 白皮书 [(link)](https://www.qualcomm.com/products/mobile/snapdragon/pcs/snapdragon-x-elite) |

### ARM Mali/Immortalis GPU — Valhall → 5th Gen (2019–2024)

| 年份 | GPU | 架构代 | 关键技术点 | 论文/专利/官方来源 |
|------|-----|--------|------------|---------------------|
| 2019.05 | **Mali-G77** | Valhall 1st Gen | 新超标量引擎；简化标量 ISA；动态调度；16 核/2MB L2 | ARM Valhall 公告 [(link)](https://developer.arm.com); Wikipedia Mali [(link)](https://en.wikipedia.org/wiki/Mali_(processor)) |
| 2020.05 | **Mali-G78** | Valhall 2nd Gen | 异步时钟域；新 FMA 单元；AFBC 帧缓冲压缩；24 核 | ARM TCS20 |
| 2021.05 | **Mali-G710** | Valhall 3rd Gen | **CSF (Command Stream Frontend)** 替代 Job Manager；Shader Core 翻倍 | ARM TCS21; Panfrost docs [(link)](https://docs.mesa3d.org/drivers/panfrost.html) |
| 2022.06 | **Immortalis-G715** | Valhall 4th Gen | **硬件光追**；**VRS**；**FMA block 翻倍**；**Matrix Multiply 指令**；AFRC 压缩；Immortalis 品牌首发 | ARM TCS22; Wikipedia Mali |
| 2023.05 | **Immortalis-G720** | 5th Gen | **DVS (Deferred Vertex Shading)** 管线；性能 +15%；内存带宽 -40% | ARM TCS23 |
| 2024.05 | **G725 / G1** | 5th Gen v13–v14 | DVS 继续优化；Vulkan 1.4 (PanVK conformant) | ARM 开发者文档 [(link)](https://developer.arm.com/Architectures/GPU%20Architecture) |

---

## 二、核心技术创新深度对比

### 1. 渲染架构：TBDR vs TBR vs TBDR

| 维度 | Apple AGX | Qualcomm Adreno | ARM Mali/Immortalis |
|------|-----------|-----------------|---------------------|
| **渲染模式** | **TBDR** (Tile-Based Deferred Rendering) | **TBR** (Tile-Based Rendering) | **TBDR** |
| **Deferred 含义** | 所有像素着色延迟到 HSR (Hidden Surface Removal) 之后，无 Overdraw | **不延迟着色**——可能着色后被遮挡的像素 | HSR + Forward Pixel Kill (Midgard 2nd 起) |
| **Tile 内存** | Imageblock (tile memory)，Metal 可编程访问 | **GMEM** (128KB–1MB 片上 tile 缓冲) | 片上 tile buffer（大小随配置） |
| **调度方式** | **ASC** (ARM64 协处理器) 运行固件 | **SQE** (Simple Queue Engine) 微控制器 | **CSF** (Command Stream Frontend) 固件调度 (Valhall 3rd+) |
| **Overdraw 消除** | ✅ 完全消除 (HSR) | ❌ 部分消除 (LRZ/Early Z 减少) | ✅ 大部分消除 (HSR + Forward Pixel Kill) |

**技术深度分析 — TBDR vs TBR:**

TBDR 的核心思想是"先判断可见性，再着色"。整个帧被分割成 16×16 或 32×32 的 tile。几何处理阶段（Tile Accelerator / TA）将三角形分派到各个 tile，但**不执行像素着色**。HSR 单元逐 tile 确定哪些像素真正可见后，才调度 Fragment Shader 进行着色。

Qualcomm 的 TBR 虽然也分 tile，但它的着色可能在 HSR 之前发生——这在 Freedreno 驱动分析中得到证实。Adreno 依靠 **LRZ (Low Resolution Z)** 做低精度提前深度剔除来减少 overdraw，但无法完全消除。

**官方来源:**
- Apple WWDC 2020 "Bring your Metal app to Apple Silicon Macs" [(link)](https://developer.apple.com/videos/play/wwdc2020/10631)
- Asahi Linux AGX 逆向文档 [(link)](https://asahilinux.org/docs/hw/soc/agx/)
- Wikipedia Tiled Rendering [(link)](https://en.wikipedia.org/wiki/Tiled_rendering)
- Imagination PowerVR TBDR 技术白皮书 [(link)](https://www.imaginationtech.com/technologies/powervr/)

---

### 2. Early Z / Visibility 技术

| 技术 | 厂商 | 代际 | 原理 | 效果 |
|------|------|------|------|------|
| **HSR (Hidden Surface Removal)** | Apple | M1+ (全部) | Tile 内逐像素可见性判断，在着色前执行 | 完全消除 Overdraw |
| **LRZ (Low Resolution Z)** | Qualcomm | Adreno 全系 | 低分辨率（如 4×4 block）深度缓冲提前剔除 | 减少约 50–70% overdraw |
| **Forward Pixel Kill** | ARM | Midgard 2nd+ | 着色中的像素如果被后续三角形遮挡，提前终止 | 减少带宽浪费 |
| **Early Z / Late Z** | Qualcomm | Adreno RB 单元 | 标准 Early/Late Depth Test 管线 | 减少不必要的 Fragment Shader 执行 |
| **Dynamic Caching** | Apple | M3+ | 运行时动态分配片上 SRAM（寄存器 vs tile 内存 vs threadgroup 内存） | 提高 GPU 利用率，减少 register spilling |
| **DVS (Deferred Vertex Shading)** | ARM | 5th Gen (G720+) | 延迟顶点着色到可见性确定后，避免处理被遮挡的顶点 | 内存带宽 -40% |

**技术深度 — LRZ (Low Resolution Z):**

Adreno 的 LRZ 是 Freedreno 驱动文档中记录最详细的技术之一。LRZ 维护一个**低分辨率深度缓冲区**（通常分辨率降低 4×4 倍），在 GRAS (Rasterizer) 单元中执行。当一个 tile 内的三角形被光栅化时，LRZ 可以快速判断整个 4×4 像素块是否被更近的几何体完全遮挡。如果被遮挡，这些像素完全跳过 Fragment Shader。

与 Apple HSR 的差异：HSR 是逐像素精确判断，完全消除 overdraw；LRZ 是块级近似判断，更快但不够精确。

**技术深度 — DVS (Deferred Vertex Shading):**

ARM 5th Gen 的 DVS 是近 5 年移动 GPU 最重大的几何管线创新。传统管线中，Vertex Shader 对所有顶点执行（包括被遮挡的）。DVS 将顶点着色**延迟到 tile binning 完成和可见性确定之后**——只对被确定为至少部分可见的图元执行顶点着色。这直接减少了 40% 的内存带宽（减少顶点数据获取和 varying 写出）和大量 ALU 计算。

**官方来源 / 引用:**
- Freedreno LRZ 文档: Mesa Freedreno 驱动源码 [(link)](https://gitlab.freedesktop.org/mesa/mesa/-/tree/main/src/gallium/drivers/freedreno)
- ARM DVS 技术博客: ARM Community Blog — "5th Gen GPU Architecture" [(link)](https://community.arm.com/arm-community-blogs/b/graphics-and-gaming-blog)
- Apple Dynamic Caching: WWDC Tech Talk 111375 [(link)](https://developer.apple.com/videos/play/tech-talks/111375)

---

### 3. 带宽压缩技术

| 技术 | 厂商 | 引入代际 | 原理 | 最新版本 |
|------|------|----------|------|----------|
| **UBWC (Universal Bandwidth Compression)** | Qualcomm | Adreno 500+ | 通用带宽压缩，覆盖颜色、深度、纹理 | **v6** (Adreno 830) |
| **AFBC (Arm Frame Buffer Compression)** | ARM | Valhall 2nd | 帧缓冲压缩，减少 tile resolve 带宽 | 持续迭代 |
| **AFRC (Arm Fixed Rate Compression)** | ARM | Valhall 4th | 定帧率压缩，针对固定功能管线 | 2022 年引入 |
| **Lossless Render Target Compression** | Apple | M1+ (Metal 内部) | Metal 自动无损压缩渲染目标 | 不公开版本号 |

**技术深度 — UBWC:**

UBWC 是 Qualcomm 的差异化技术。它将压缩/解压缩单元集成到 GPU 的多个读写路径上：纹理读取（TP）、渲染目标写入（RB）、GMEM resolve。v6 版本在 Adreno 830 中随 Sliced Architecture 同步升级，支持每个 Slice 4MB Cache + UBWC 压缩，有效带宽可提升 2–3×。

**官方来源 / 引用:**
- Qualcomm Snapdragon 技术白皮书 [(link)](https://www.qualcomm.com/products/mobile/snapdragon)
- ARM AFBC 规范: ARM Developer [(link)](https://developer.arm.com/Architectures/Frame%20Buffer%20Compression)

---

### 4. 硬件光线追踪

| 维度 | Apple M3+ RT | Qualcomm Adreno 740+ RT | ARM Immortalis-G715+ RT |
|------|-------------|------------------------|-------------------------|
| **首款芯片** | M3 (2023.10) | Adreno 740 (2022.11) | Immortalis-G715 (2022.06) |
| **加速单元** | 专用 Intersection Engine + BVH 遍历 HW | RT 加速管线（细节未公开） | 专用 RTU (Ray Tracing Unit) |
| **API** | Metal Ray Tracing API | Vulkan Ray Tracing (VK_KHR_ray_tracing_pipeline) | Vulkan Ray Tracing |
| **BVH 结构** | 两级 BVH (Bottom-level + Top-level) | 未公开 | 两级 BVH |
| **进化速度** | 3 代 → 每代 45%–100% 提升 | Adreno 750 小幅提升 | 从 4th Gen 引入，5th Gen 优化 |
| **混合渲染** | ✅ TBDR + RT 共享 tile memory | ❓ 未公开 | ✅ TBDR + RT |

**技术深度 — 光追单元设计:**

Apple 的光追引擎从 M3 (1st gen) 到 M5 (3rd gen) 经历了三代迭代。WWDC 2023 公开了部分细节：Metal 使用 `intersector` 关键字标记光追着色器，编译器和硬件协同调度光追指令。Apple 的两级 BVH 结构遵循与 DXR/Vulkan RT 兼容的模型。

ARM 的 RTU 在 Valhall 4th Gen (Immortalis-G715) 中首次引入。ARM 采用类似 Imagination Level 4 RT 的方法：RTU 处理 ray-box 和 ray-triangle 测试，结果返回着色器核心。

**官方来源 / 引用:**
- Apple Metal for Ray Tracing (WWDC 2023): [Apple Developer](https://developer.apple.com/videos/play/wwdc2023/10147)
- ARM Ray Tracing 开发者指南: [ARM Developer](https://developer.arm.com/documentation/101897/latest/Ray-tracing)
- Qualcomm Snapdragon 8 Gen 2 光追公告: [Qualcomm](https://www.qualcomm.com/news/releases/2022/11)
- 专利: Apple 光追加速硬件专利 (US 2020/0349608 A1 等)

---

### 5. Mesh Shading / GPU-Driven Rendering

| 维度 | Apple Metal 3 | Qualcomm Adreno | ARM Mali |
|------|--------------|-----------------|----------|
| **引入时间** | WWDC 2022 (Metal 3) / HW 加速 M3+ (2023) | Vulkan Mesh Shaders (VK_EXT_mesh_shader) | Vulkan Mesh Shaders |
| **着色器类型** | `object` (mesh) + `mesh` (amplification) | Task + Mesh Shader | Task + Mesh Shader |
| **硬件加速** | M3+ 完整 HW 加速；旧芯片 compute 模拟 | 部分 Adreno 支持 | Valhall 4th+ 支持 |
| **与 TBDR 集成** | Mesh shader 输出 → TA tile binning → 3D pipe | 直接输出到光栅化器 | 输出到 tiler |

**技术深度 — Mesh Shading 的意义:**

Mesh Shading 将传统的 `Input Assembly → Vertex Shader → Tessellation → Geometry Shader` 合并为可编程的 compute-like kernel。对于 Nanite 风格的微几何渲染和 GPU-driven culling，Mesh Shading 消除了 CPU 端的 Draw Call 瓶颈和固定功能管线的限制。

**官方来源 / 引用:**
- Metal 3 Mesh Shaders: [WWDC 2022 Session 10066](https://developer.apple.com/videos/play/wwdc2022/10066)
- Vulkan Mesh Shader 扩展: [VK_EXT_mesh_shader](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VK_EXT_mesh_shader.html)
- NVIDIA Mesh Shading 白皮书 (参考): [NVIDIA Developer](https://developer.nvidia.com/blog/introduction-turing-mesh-shaders/)

---

### 6. AI/ML 加速融合

| 维度 | Apple Neural Accelerator (M5) | Qualcomm Hexagon NPU + GPU | ARM Matrix Multiply |
|------|------------------------------|---------------------------|---------------------|
| **GPU 内 ML 单元** | ✅ Neural Accelerator per GPU core (M5) | ❌ ML 负载分流到 Hexagon NPU | ⚠️ Matrix Multiply 指令 (4th Gen) |
| **编程模型** | Metal 4 Tensor API | Qualcomm AI Engine (Hexagon + Adreno + Sensing Hub) | OpenCL / Vulkan compute shader |
| **峰值 TOPS** | M5 GPU AI = 4× M4 GPU | Hexagon NPU 45 TOPS (Snapdragon 8 Elite) | 取决于核心数配置 |
| **神经渲染** | ✅ DLSS-like 场景 (inference + rendering in same core) | ❓ 可能通过 NPU-GPU 协同 | ❓ Compute shader 模拟 |

**技术深度 — Neural Accelerator in GPU Core:**

这是 2026 年移动 GPU 最激进的创新。Apple 将 Neural Accelerator 直接嵌入每个 GPU Shader Core，而不是依赖独立的 Neural Engine。这意味着：
- 神经渲染（Neural Radiance Cache、AI 超分、神经材质）可以在 Shader Core 内完成，无 NPU↔GPU 数据搬运开销
- Metal 4 Tensor API 让开发者用类似 Metal Shading Language 的语法编写 ML 推理代码
- 这是对 NVIDIA Tensor Cores 模式的直接回应，但 Apple 选择了"每个核心都有"的分布式方案

**官方来源 / 引用:**
- Apple M5 Press Release [(link)](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5/)
- Qualcomm AI Engine 文档 [(link)](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk)
- NVIDIA Tensor Cores 参考 [(link)](https://developer.nvidia.com/tensor-cores)

---

### 7. 多核 / 多 Die 扩展架构

| 维度 | Apple Fusion / UltraFusion | Qualcomm Sliced Architecture | ARM 多核心扩展 |
|------|---------------------------|------------------------------|----------------|
| **扩展方式** | UltraFusion: 硅中介层连接两个相同 die；Fusion: 双 die 键合为一个 SoC | Adreno 830: 3 Slice × 4 CU，每 Slice 独立 4MB Cache | IP 核心数授权（4–24 核），L2 Cache 共享 |
| **互连带宽** | UltraFusion 2.5 TB/s | Slice 间互联（细节未公开） | 核心间共享 L2 Cache |
| **OS 视角** | 单芯片 (UMA) | 单 GPU | 单 GPU |
| **主要场景** | Mac Studio/Pro 桌面级 | 手机/平板旗舰 | 手机/平板/汽车 |

**技术深度 — Sliced Architecture (Adreno 830):**

Qualcomm 在 Adreno 830 中引入 Sliced Architecture，每个 Slice 有独立的 4 CU + 4MB Cache。这类似于 AMD RDNA 的 Shader Array 设计和 Apple 的多核扩展思路，但粒度更粗（3 个 Slice 而非数十个）。优势是更好的频率/功耗 scaling 和更少的跨核心通信开销。

**官方来源 / 引用:**
- Qualcomm Snapdragon Summit 2024 演讲
- Apple UltraFusion: AnandTech 分析 [(link)](https://www.anandtech.com/show/17306)
- Apple Fusion Architecture: [MacRumors M5 Pro/Max](https://www.macrumors.com/2026/03/03/apple-unveils-macbook-pro-with-m5-pro-and-m5-max-chips/)

---

## 三、关键技术专利索引

| 技术域 | 公司 | 典型专利方向 | 搜索建议 |
|--------|------|-------------|----------|
| TBDR / Tile Rendering | Apple | Tile binning、HSR 硬件实现 | Google Patents: `assignee:Apple GPU "tile-based deferred rendering"` |
| Dynamic Caching | Apple | GPU 动态资源分配、寄存器重命名 | USPTO: Apple GPU memory management (2020+) |
| LRZ / Early Z | Qualcomm | 低分辨率深度缓冲、提前剔除 | USPTO: Qualcomm "low resolution z" GPU |
| UBWC | Qualcomm | 通用带宽压缩、无损渲染目标压缩 | USPTO: Qualcomm "bandwidth compression" GPU |
| Sliced Architecture | Qualcomm | 多 Slice GPU 架构 | USPTO: Qualcomm "multi-slice" GPU |
| DVS | ARM | 延迟顶点着色管线 | Patent search: ARM "deferred vertex shading" GPU |
| RT Unit | Apple/ARM/Qualcomm | BVH 遍历硬件、射线-三角形求交 | USPTO: "ray tracing" GPU mobile |
| Neural Accelerator | Apple | GPU 内 ML 加速单元 | USPTO: Apple "neural accelerator" GPU |

---

## 四、参考来源完整列表

### Apple
- [Apple M1 PR](https://www.apple.com/newsroom/2020/11/apple-unleashes-m1/)
- [Apple M1 Pro/Max PR](https://www.apple.com/newsroom/2021/10/introducing-m1-pro-and-m1-max/)
- [Apple M2 PR](https://www.apple.com/newsroom/2022/06/apple-unveils-m2/)
- [Apple M3 PR](https://www.apple.com/newsroom/2023/10/apple-unveils-m3-m3-pro-and-m3-max/)
- [Apple M4 PR](https://www.apple.com/newsroom/2024/10/apple-introduces-m4-pro-and-m4-max)
- [Apple M5 PR](https://www.apple.com/newsroom/2025/10/apple-unleashes-m5/)
- [Apple M5 Pro/Max PR](https://www.apple.com/newsroom/2026/03/apple-debuts-m5-pro-and-m5-max/)
- [WWDC 2020: Metal on Apple Silicon](https://developer.apple.com/videos/play/wwdc2020/10631)
- [WWDC 2022: Metal 3 Mesh Shaders](https://developer.apple.com/videos/play/wwdc2022/10066)
- [Tech Talk: M3 GPU advancements](https://developer.apple.com/videos/play/tech-talks/111375)
- [Asahi Linux AGX GPU Docs](https://asahilinux.org/docs/hw/soc/agx/)
- [AnandTech M1 Analysis](https://www.anandtech.com/show/16252)
- [AnandTech M1 Max GPU](https://www.anandtech.com/show/17024/apple-m1-max-performance-review/6)
- [AnandTech M1 Ultra](https://www.anandtech.com/show/17306)

### Qualcomm
- [Wikipedia: Adreno](https://en.wikipedia.org/wiki/Adreno)
- [Freedreno Mesa Driver Docs](https://docs.mesa3d.org/drivers/freedreno.html)
- [Freedreno GitLab (LRZ docs)](https://gitlab.freedesktop.org/mesa/mesa/-/tree/main/src/gallium/drivers/freedreno)
- [Qualcomm Snapdragon X Elite](https://www.qualcomm.com/products/mobile/snapdragon/pcs/snapdragon-x-elite)
- [Qualcomm AI Engine](https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk)

### ARM
- [Wikipedia: Mali (processor)](https://en.wikipedia.org/wiki/Mali_(processor))
- [ARM GPU Architecture Docs](https://developer.arm.com/Architectures/GPU%20Architecture)
- [ARM Ray Tracing Guide](https://developer.arm.com/documentation/101897/latest/Ray-tracing)
- [ARM AFBC Specification](https://developer.arm.com/Architectures/Frame%20Buffer%20Compression)
- [Panfrost Mesa Driver Docs](https://docs.mesa3d.org/drivers/panfrost.html)
- [PanVK (Vulkan) Driver](https://docs.mesa3d.org/drivers/panvk.html)

### 通用参考
- [Wikipedia: Tiled Rendering](https://en.wikipedia.org/wiki/Tiled_rendering)
- [Wikipedia: PowerVR (TBDR 原理)](https://en.wikipedia.org/wiki/PowerVR)
- [Khronos: VK_EXT_mesh_shader](https://registry.khronos.org/vulkan/specs/1.3-extensions/man/html/VK_EXT_mesh_shader.html)
- [USPTO Patent Search](https://ppubs.uspto.gov/)
- [Google Patents](https://patents.google.com/)

---

> **Last updated**: 2026-06-01
> **下一步深度阅读建议**: Asahi Linux AGX 文档（最详细的反向工程）、Freedreno 驱动源码（LRZ/UBWC 实现细节）、ARM DVS 技术白皮书
