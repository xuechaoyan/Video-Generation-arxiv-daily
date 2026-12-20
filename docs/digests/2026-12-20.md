# Generation Research Daily Digest

> 生成时间：2026-12-20T16:23:07+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](http://arxiv.org/abs/2612.28590v1)

- **评分**：80/100
- **作者**：Runjia Qian, Yunhan Zhou, Fan Wu et al.
- **方向**：World Models
- **一句话**：RoboForcing 是一个统一的人体—机器人动作条件视频世界模型，将手部和夹爪关键点投影为共享的二维动作轨迹，并结合相机几何处理不同具身形态和视角。模型采用 300 亿参数的 MoE 视频扩散 Transformer，在 7,227 小时交互视频上训练。通过块因果教师训练、一致性蒸馏和基于自身滚动轨迹的分布匹配蒸馏，模型能够以每个视频块 4 次去噪前向…
- **精读笔记**：[打开笔记](../notes/2026-12-20/2612.28590-roboforcing-streaming-action-conditioned-world-m.md)

### 2. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：本文提出 MoWorld-1.5，一种面向持久、可导航三维世界重建的世界模型。系统从单张图像或有限观测出发，依次通过全景扩展与点云初始化、几何语义理解、闭环相机轨迹规划、带几何锚定的视频观测生成，以及非刚性点云对齐和三维高斯泼溅重建，构建可自由视点导航和实时渲染的三维表示。其视频生成模块将 MoWorld 用作轨迹对齐的多帧补全器，以点云渲染结果和有效性掩…
- **精读笔记**：[打开笔记](../notes/2026-12-20/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 3. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出Causal PDD，用于将视频扩散教师模型蒸馏为四步、块因果、自回归的视频生成器。方法在学生自身滚动生成的历史上联合优化两类目标：利用因果教师进行块级去噪轨迹匹配，以减轻曝光偏差和误差累积；利用双向教师进行窗口级边际分布匹配，以保持跨块质量、连贯性和生成多样性。针对长视频中KV缓存和注意力开销随时间增长的问题，论文设计了两级可学习KV压缩与Top…
- **精读笔记**：[打开笔记](../notes/2026-12-20/2612.27215-causal-parallel-decoding-distillation-for-few-st.md)

## 快速浏览

### 1. [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](http://arxiv.org/abs/2612.29238v1)

- **评分**：72/100
- **作者**：Juanxi Tian, Jiadong Hou, Xin Lin et al.
- **方向**：Video Generation, World Models
- **一句话**：World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera…

### 2. [Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning](http://arxiv.org/abs/2612.26579v1)

- **评分**：70/100
- **作者**：Andrei-Carlo Papuc, Diego Martinez-Baselga, Javier Alonso-Mora
- **方向**：World Models
- **一句话**：Robots operating in interactive environments must anticipate how their actions affect both their own state and the surrounding world.

### 3. [LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models](http://arxiv.org/abs/2612.28941v1)

- **评分**：67/100
- **作者**：Meihao Fan, Yuanlong Larry Di, Hongyang Cheng et al.
- **方向**：World Models
- **一句话**：Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution.

### 4. [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](http://arxiv.org/abs/2612.29191v1)

- **评分**：65/100
- **作者**：Jai Bardhan, Elizaveta Isianova, Josef Sivic et al.
- **方向**：World Models
- **一句话**：Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video.

### 5. [DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies](http://arxiv.org/abs/2612.29367v1)

- **评分**：65/100
- **作者**：Shuhong Zheng, Sushant Veer, Thomas Tian et al.
- **方向**：World Models
- **一句话**：World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation.

### 6. [TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning](http://arxiv.org/abs/2612.26920v1)

- **评分**：64/100
- **作者**：Zeyi Liu, Kexian Li, Yicong Ye et al.
- **方向**：World Models
- **一句话**：Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human sup…

### 7. [Control-Aware Tokenization for Video World Models of Physical Interaction](http://arxiv.org/abs/2612.28335v1)

- **评分**：62/100
- **作者**：Haotian Xue, Lama Moukheiber, Yongxin Chen
- **方向**：World Models
- **一句话**：Latent video world models typically rely on a frozen image autoencoder pretrained solely for per-frame pixel reconstruction.
