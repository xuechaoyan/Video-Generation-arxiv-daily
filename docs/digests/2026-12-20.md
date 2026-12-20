# Generation Research Daily Digest

> 生成时间：2026-12-20T02:28:57+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](http://arxiv.org/abs/2612.28590v1)

- **评分**：80/100
- **作者**：Runjia Qian, Yunhan Zhou, Fan Wu et al.
- **方向**：World Models
- **一句话**：RoboForcing 是一个统一的人体—机器人动作条件视频世界模型，使用相机几何和手部/夹爪关键点构成的共享二维动作表示，解决不同具身形态和相机配置之间的动作对齐问题。模型采用 300 亿参数的 MoE 视频扩散 Transformer，在 7,227 小时视频上训练。通过块因果教师训练、一致性蒸馏和基于自身滚动生成的分布匹配蒸馏，模型能够以每个视频块…
- **精读笔记**：[打开笔记](../notes/2026-12-20/2612.28590-roboforcing-streaming-action-conditioned-world-m.md)

### 2. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：MoWorld-1.5 面向从单张图像、少量视角或部分全景图构建可持续导航的三维世界。它首先通过 MoPano-360 生成无缝 360° 全景并建立粗略点云先验；随后由具备几何和语义理解能力的 MoLM 定位文本指定目标，MoNav 在点云中采用闭环反馈规划相机轨迹；MoWorld 根据点云渲染结果、掩码、文本和轨迹生成跨帧一致的完整观测；最后，MoSp…
- **精读笔记**：[打开笔记](../notes/2026-12-20/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 3. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出Causal PDD，用单阶段蒸馏将多步视频流模型转化为四步自回归因果视频生成器。模型在自身生成的历史上训练：利用因果教师进行逐块轨迹匹配，以减少曝光偏差和误差累积；利用双向教师进行窗口级分布匹配，以保持跨块质量、连贯性和多样性。针对长视频中KV缓存不断增长的问题，论文进一步提出可学习的KV压缩与Top-k历史块检索机制。实验覆盖文本到视频、相机控…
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
