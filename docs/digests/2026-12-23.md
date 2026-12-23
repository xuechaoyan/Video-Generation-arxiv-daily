# Generation Research Daily Digest

> 生成时间：2026-12-23T03:43:38+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](http://arxiv.org/abs/2612.35525v1)

- **评分**：79/100
- **作者**：Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.
- **方向**：Video Generation, World Models
- **一句话**：论文研究低比特量化导致的因果世界模型长时段视频生成退化问题。作者发现，误差的关键来源不是仅发生在当前块的投影，而是量化后的 K/V 在写入 KV 缓存后被未来块反复读取，并在连续 rollout 中累积放大。TRACER 通过解析因果注意力输出对缓存通道的敏感度，识别对未来生成最重要的 K/V 误差方向，再结合量化轨迹上的全精度目标、输入统计量和闭式加权低…
- **精读笔记**：[打开笔记](../notes/2026-12-23/2612.35525-tracer-temporal-response-aware-calibration-for-e.md)

### 2. [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](http://arxiv.org/abs/2612.35449v1)

- **评分**：78/100
- **作者**：Sharpa,  :, Shuai Chen et al.
- **方向**：World Models
- **一句话**：Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 3. [Mind the Space: Benchmarking Spatial State Evolution in Video World Models](http://arxiv.org/abs/2612.32905v1)

- **评分**：74/100
- **作者**：Xinyun Liu, Mingyang Wu, Yi Nian et al.
- **方向**：World Models
- **一句话**：论文提出 MTS-Bench，用于评估视频世界模型在执行动作后是否能产生由初始场景和干预所支持、但未在提示中完整说明的空间变化。基准包含 337 个 I2V/T2V 案例，覆盖场景运动、视角运动和耦合运动，以及不同空间关系、遮挡、轨迹、拓扑和相对运动。作者从初始状态、指令执行、空间后果预测、动态一致性和终点完成度五个维度进行评分，并在 150 个案例上比较…
- **精读笔记**：[打开笔记](../notes/2026-12-23/2612.32905-mind-the-space-benchmarking-spatial-state-evolut.md)

## 快速浏览

### 1. [MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation](http://arxiv.org/abs/2612.34555v1)

- **评分**：74/100
- **作者**：Yi Lu, Tianyu Xiong, Qiu Shen et al.
- **方向**：World Models
- **一句话**：Monocular video-driven humanoid imitation typically chains human pose estimation, motion retargeting, and motion tracking.

### 2. [TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](http://arxiv.org/abs/2611.39940v2)

- **评分**：68/100
- **作者**：Ziyi Yang, Yi-Hua Huang, Chirui Chang et al.
- **方向**：Efficient Video Diffusion
- **一句话**：Reliable video generation is central to interactive applications and digital content creation.

### 3. [Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence](http://arxiv.org/abs/2612.34257v1)

- **评分**：62/100
- **作者**：Haoxiang Ren, Yifei Sheng, Haonan Wang et al.
- **方向**：World Models
- **一句话**：Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability.

### 4. [WorldState: Scalable Implicit Memory for Interactive Video World Models](http://arxiv.org/abs/2612.34122v1)

- **评分**：61/100
- **作者**：Wenbo Nie, Xuanyang Zhang, Lehan He et al.
- **方向**：World Models
- **一句话**：Interactive video world models generate videos conditioned on user inputs and camera movements.

### 5. [W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory](http://arxiv.org/abs/2612.35621v1)

- **评分**：60/100
- **作者**：Bonan Ding, Abdelrahman M. Shaker, Mubarak Shah et al.
- **方向**：World Models
- **一句话**：Video world models can generate realistic short sequences.

### 6. [View4D: Synchronized Multi-View Video Generation in the Open World](http://arxiv.org/abs/2612.35197v1)

- **评分**：58/100
- **作者**：Yunzhi Yan, Zhen Xu, Haotong Lin et al.
- **方向**：Video Generation, World Models
- **一句话**：We present View4D, a generative method that synthesizes synchronized multi-view videos with moving cameras from a single input video.

### 7. [The Pygmalion Problem in Video Generation Models](http://arxiv.org/abs/2612.35704v1)

- **评分**：57/100
- **作者**：Xujun Che, Ritabrata Chakraborty, Rajatsubhra Chakraborty et al.
- **方向**：Video Generation, World Models
- **一句话**：Video generation models used as world models for driving and robotics must determine which visible entities can move.
