# Generation Research Daily Digest

> 生成时间：2026-12-05T19:35:52+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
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
- **一句话**：论文研究不依赖双向视频预训练的原生自回归视频生成。作者首先通过相机环绕实验表明，自回归训练在未见起始视角插值和长时外推中比双向训练更能保持场景结构与运动一致性。随后提出两阶段流程：在预训练阶段，使用梯度解耦的教师强制训练，包括分别归一化干净上下文梯度与噪声目标梯度的 Decoupled Muon，以及用于编码历史上下文的独立 KV-cache 写入器；在蒸…
- **精读笔记**：[打开笔记](../notes/2026-12-05/2612.04334-native-autoregressive-few-step-video-diffusion-m.md)

### 3. [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1)

- **评分**：76/100
- **作者**：Jerry Xiong, Ying Shen, Ismini Lourentzou
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：本文提出 WDDQ（World Diffusion Done Quick），一种面向 Minecraft 的高效视频扩散世界模型训练方案。模型采用 4 倍时间压缩、32 倍空间压缩的低维潜空间，并通过像素扩散解码器恢复高保真画面；世界模型由带动作条件的因果掩码预测器和基于预测潜变量的空间扩散器组成。通过预测器的管线遮蔽、时空解耦和缓存友好的结构，模型从零开…
- **精读笔记**：[打开笔记](../notes/2026-12-05/2612.06312-training-expressive-video-diffusion-world-models.md)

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
