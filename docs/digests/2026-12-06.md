# Generation Research Daily Digest

> 生成时间：2026-12-06T04:22:18+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](http://arxiv.org/abs/2612.05524v1)

- **评分**：83/100
- **作者**：Yuchao Gu, Guian Fang, Yiren Song et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 2. [Native Autoregressive Few-step Video Diffusion Model](http://arxiv.org/abs/2612.04334v1)

- **评分**：82/100
- **作者**：Haoyu Wu, Weiyang Jin, Sijin Chen et al.
- **方向**：Video Generation, Autoregressive and Streaming Video, Efficient Video Diffusion
- **一句话**：论文提出原生自回归视频生成框架 NAR，直接以因果方式进行视频预训练，不依赖双向视频预训练及其后续适配。方法在教师强制预训练中使用独立 KV-cache 写入器和 Decoupled Muon，缓解上下文编码与噪声帧去噪之间的梯度冲突；随后通过 Causal Score Distillation 将多步因果模型蒸馏为少步生成器。在 UCF-101 和 VB…
- **精读笔记**：[打开笔记](../notes/2026-12-06/2612.04334-native-autoregressive-few-step-video-diffusion-m.md)

### 3. [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1)

- **评分**：76/100
- **作者**：Jerry Xiong, Ying Shen, Ismini Lourentzou
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：本文提出 WDDQ（World Diffusion Done Quick），一种用于从零开始高效训练 Minecraft 视频扩散世界模型的方法。该方法使用具备 4 倍时间压缩和 32 倍空间压缩的低维视频自编码器，并通过像素扩散解码器恢复视觉细节；世界模型则由因果掩码预测器和基于预测结果的空间扩散器组成。预测器通过动作条件建模时序动态，扩散器负责生成下一…
- **精读笔记**：[打开笔记](../notes/2026-12-06/2612.06312-training-expressive-video-diffusion-world-models.md)

## 快速浏览

### 1. [ABot-World-0.5: Reliable Physical Intelligence via Scaling](http://arxiv.org/abs/2612.05986v1)

- **评分**：74/100
- **作者**：Fan Jiang, Zhaoxu Sun, Mengchao Wang et al.
- **方向**：World Models
- **一句话**：The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC)…

### 2. [What to Cache for Consistent Autoregressive Video Generation](http://arxiv.org/abs/2612.04959v1)

- **评分**：72/100
- **作者**：Yishan Huang, Xiaoxi Liang, Haonan An et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：In autoregressive video generation, the historical key-value (KV) cache is crucial for long-term visual consistency, yet GPU memory and real-time constraints require it to remain…

### 3. [DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory](http://arxiv.org/abs/2612.04169v1)

- **评分**：65/100
- **作者**：Min-Seop Kwak, Hyelin Nam, Yunhao Luo et al.
- **方向**：Video Generation
- **一句话**：Video generative models promise driving simulators that can render arbitrary traffic scenarios, but this requires both precise control over the scene and consistency across long r…

### 4. [Synchro: Learning a Unified Video World Model with View-Time Autoregression](http://arxiv.org/abs/2612.04228v1)

- **评分**：65/100
- **作者**：Zun Wang, Yicong Hong, Chongjian Ge et al.
- **方向**：World Models
- **一句话**：Single-player, multi-player, and source-video-based world exploration share a common challenge in modeling and managing observation context across views and time.

### 5. [The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](http://arxiv.org/abs/2612.05956v1)

- **评分**：64/100
- **作者**：Tuan Van Vo, Anamika J H, Ian Reid
- **方向**：World Models
- **一句话**：Move the camera away from its training view, and a robot policy often fails, although the task has not changed.

### 6. [Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching](http://arxiv.org/abs/2612.05187v1)

- **评分**：62/100
- **作者**：Jianxun Cui, Ping Wu, Tianhao Yang et al.
- **方向**：World Models
- **一句话**：World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstru…

### 7. [PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos](http://arxiv.org/abs/2612.04049v1)

- **评分**：60/100
- **作者**：Changjing Liu, Yiming Huang, Beilei Cui et al.
- **方向**：World Models
- **一句话**：World modeling aims to predict future observations while retaining a scene state for downstream use.
