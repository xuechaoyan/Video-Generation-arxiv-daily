# Generation Research Daily Digest

> 生成时间：2026-12-03T13:54:45+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [Native Autoregressive Few-step Video Diffusion Model](http://arxiv.org/abs/2612.04334v1)

- **评分**：82/100
- **作者**：Haoyu Wu, Weiyang Jin, Sijin Chen et al.
- **方向**：Video Generation, Autoregressive and Streaming Video, Efficient Video Diffusion
- **一句话**：本文提出一种不依赖双向视频预训练的原生自回归视频扩散框架。作者首先通过摄像机环绕实验表明，自回归训练比双向训练更能泛化到未见起始视角，并能在长时滚动生成中保持场景几何与运动一致性。随后，Gradient-Decoupled Teacher Forcing 结合独立 KV 缓存写入器与 Decoupled Muon，缓解干净历史编码和带噪目标去噪之间的梯度冲…
- **精读笔记**：[打开笔记](../notes/2026-12-03/2612.04334-native-autoregressive-few-step-video-diffusion-m.md)

### 2. [DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation](http://arxiv.org/abs/2612.03708v1)

- **评分**：80/100
- **作者**：Tianle Chen, Yizao Tang, Junhao Wang et al.
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：DriveForge 从预训练视频扩散模型出发，构建统一的多摄像头驾驶视频生成框架。模型利用地形感知世界场景、运动感知文本、相机几何信息和相机身份等条件，通过 ControlNet 注入结构化控制，并采用邻近视角交叉注意力保持多视角一致性。首先训练高保真的双向世界模型，再通过因果化、因果一致性蒸馏和结合 Self-Forcing 的分布匹配蒸馏，将其转换为…
- **精读笔记**：[打开笔记](../notes/2026-12-03/2612.03708-driveforge-an-open-foundation-for-multi-camera-d.md)

### 3. [Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](http://arxiv.org/abs/2611.41909v2)

- **评分**：76/100
- **作者**：Xu He, Runqi Wang, Hejia Chen et al.
- **方向**：Video Generation
- **一句话**：论文提出 Semantic Forcing，用于连续文本指令驱动的交互式长视频生成。该框架将自回归语言模型规划器与因果 DiT 渲染器组成并行流式管线：规划器基于历史视觉语义和新指令，借助上下文感知思维链推理预测后续事件及其时空对齐的视觉语义标记；渲染器据此逐片段生成视频，并通过语义引导的历史 KV 缓存检索维持长程视觉一致性。作者还构建了包含单事件、多事…
- **精读笔记**：[打开笔记](../notes/2026-12-03/2611.41909-semantic-forcing-unfolding-semantic-evolution-fo.md)

## 快速浏览

### 1. [Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation](http://arxiv.org/abs/2612.03240v1)

- **评分**：73/100
- **作者**：Jaa-Yeon Lee, Jong Chul Ye
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：Existing forcing strategies mitigate drift in autoregressive video diffusion models by retaining selected historical key-value (KV) cache entries.

### 2. [MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models](http://arxiv.org/abs/2612.03795v1)

- **评分**：72/100
- **作者**：Zhiyuan Zhang, Wangguandong Zheng, Yansong Qu et al.
- **方向**：World Models
- **一句话**：Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time.

### 3. [TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](http://arxiv.org/abs/2611.39940v1)

- **评分**：68/100
- **作者**：Ziyi Yang, Yi-Hua Huang, Chirui Chang et al.
- **方向**：Efficient Video Diffusion
- **一句话**：Reliable video generation is central to interactive applications and digital content creation.

### 4. [DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models](http://arxiv.org/abs/2612.03900v1)

- **评分**：68/100
- **作者**：Zhenglin Cheng, Peng Sun, Jun Xie et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Reinforcement learning (RL) directly on few-step generators reduces rollout cost and avoids the reward degradation incurred when multi-step RL is followed by distillation.

### 5. [Vistral: Streaming Egocentric Video Generation Grounded in Exocentric 3D](http://arxiv.org/abs/2612.03175v1)

- **评分**：67/100
- **作者**：Yunyi Chen, Yang Gao, Wuyang Li et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：Video generation models often synthesize visually plausible yet scene-inconsistent content, hallucinating unobserved regions from learned priors.

### 6. [Pegas: Perceptually Guided Heuristics for Accelerating Diffusion-based Video Streaming](http://arxiv.org/abs/2611.40169v1)

- **评分**：67/100
- **作者**：Henry Kam, Bingxuan Li, Colin Groth et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：Autoregressive video diffusion models enable streaming video generation but face substantial computational and memory costs that limit their efficiency and output resolution.

### 7. [StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation](http://arxiv.org/abs/2611.40451v1)

- **评分**：66/100
- **作者**：Junwei Zhou, Yuyao Zhang, Yu-Wing Tai
- **方向**：Autoregressive and Streaming Video
- **一句话**：Generating interactive long videos requires tracking an evolving world and reasoning about the consequences of user interactions, two essential capabilities for world modeling.
