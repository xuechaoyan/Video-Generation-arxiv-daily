# Generation Research Daily Digest

> 生成时间：2026-12-07T04:44:32+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](http://arxiv.org/abs/2612.05524v1)

- **评分**：83/100
- **作者**：Yuchao Gu, Guian Fang, Yiren Song et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 2. [Being Before Seeing: Persistent Video Worlds on Geometric Scaffolds](http://arxiv.org/abs/2612.07009v1)

- **评分**：78/100
- **作者**：Yi-Hua Huang, Peter Hedman, Tuotuo Li et al.
- **方向**：World Models
- **一句话**：论文提出 Onto，一个“先存在、后呈现”的持久视频世界模型。它在生成视频前固定显式三维支架，用支架深度控制相机运动，并将生成的 VAE 特征写入由支架体素寻址的空间记忆，在重新访问或物体移动时读取这些特征。基于 Wan2.2-TI2V-5B，模型采用因果少步扩散、短上下文和两次函数评估，实现流式生成。实验表明，Onto 在相机跟踪、回访一致性、环路闭合和…
- **精读笔记**：[打开笔记](../notes/2026-12-07/2612.07009-being-before-seeing-persistent-video-worlds-on-g.md)

### 3. [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1)

- **评分**：76/100
- **作者**：Jerry Xiong, Ying Shen, Ismini Lourentzou
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：本文提出 WDDQ（World Diffusion Done Quick），一种在单个 GH200 GPU 上不到 50 小时内从零训练 Minecraft 视频扩散世界模型的方法。该方法使用高压缩视频潜空间、高保真的因果像素扩散解码器，以及由掩码时序预测器和预测条件扩散器组成的可分离世界模型架构。预测器负责根据历史视频和动作预测下一潜在帧，扩散器则对其进…
- **精读笔记**：[打开笔记](../notes/2026-12-07/2612.06312-training-expressive-video-diffusion-world-models.md)

## 快速浏览

### 1. [Beyond Pixels: Grounding Video World Models with State-Centric Information](http://arxiv.org/abs/2612.07837v1)

- **评分**：75/100
- **作者**：Alyx Liao, Vaclav Volhejn, Amelie Royer
- **方向**：Video Generation, World Models
- **一句话**：Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environm…

### 2. [ABot-World-0.5: Reliable Physical Intelligence via Scaling](http://arxiv.org/abs/2612.05986v2)

- **评分**：74/100
- **作者**：Fan Jiang, Zhaoxu Sun, Mengchao Wang et al.
- **方向**：World Models
- **一句话**：The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC)…

### 3. [FAR-1: a robotics-native omni-model](http://arxiv.org/abs/2612.06623v1)

- **评分**：70/100
- **作者**：FAR Technical Staff
- **方向**：World Models
- **一句话**：We introduce FAR-1, a state-of-the-art foundation model for robotics and physical intelligence.

### 4. [SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](http://arxiv.org/abs/2612.06567v1)

- **评分**：68/100
- **作者**：Yang Chen, Yicheng Zhu, Tianmu Zhao et al.
- **方向**：World Models
- **一句话**：Recent video world models can generate visually convincing driving scenes, but their ability to reproduce realistic traffic interactions remains uncertain.

### 5. [PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game](http://arxiv.org/abs/2612.07628v1)

- **评分**：64/100
- **作者**：Minhyuk Hwang, Joonghyuk Shin, Jaesik Park
- **方向**：World Models
- **一句话**：Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history.

### 6. [The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](http://arxiv.org/abs/2612.05956v1)

- **评分**：64/100
- **作者**：Tuan Van Vo, Anamika J H, Ian Reid
- **方向**：World Models
- **一句话**：Move the camera away from its training view, and a robot policy often fails, although the task has not changed.

### 7. [PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution](http://arxiv.org/abs/2612.06903v1)

- **评分**：60/100
- **作者**：Hanrui Xu, Zongji Yu, Bo Peng et al.
- **方向**：World Models
- **一句话**：Reliable action execution is increasingly important for task-oriented agents.
