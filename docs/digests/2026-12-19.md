# Generation Research Daily Digest

> 生成时间：2026-12-19T16:05:25+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](http://arxiv.org/abs/2612.28590v1)

- **评分**：80/100
- **作者**：Runjia Qian, Yunhan Zhou, Fan Wu et al.
- **方向**：World Models
- **一句话**：论文提出 RoboForcing，一个面向人体与多种机器人形态的统一动作条件视频世界模型。模型将手部和夹爪关键点投影为共享的二维轨迹，并结合相机几何，从 7,227 小时、12 类来源的视频中学习。其核心是 300 亿参数、每 token 激活 29 亿参数的 MoE 视频 DiT，以及由双向训练、块因果教师训练、一致性蒸馏和自滚动分布匹配组成的训练流程。…
- **精读笔记**：[打开笔记](../notes/2026-12-19/2612.28590-roboforcing-streaming-action-conditioned-world-m.md)

### 2. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：本文提出 MoWorld-1.5，将全景生成、几何与语义理解、闭环相机导航、轨迹条件视频补全以及三维高斯泼溅重建整合为一个面向重建的世界模型。系统先由单幅图像生成全景并建立粗略点云先验，再通过 MoLM 和 MoNav 规划符合指令且几何可行的探索轨迹，利用几何锚定的视频扩展补全未观测区域，最后通过非刚性 ICP 和 3DGS 构建可持久导航和实时渲染的三…
- **精读笔记**：[打开笔记](../notes/2026-12-19/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 3. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出Causal PDD，用单阶段蒸馏将视频流模型转化为四步自回归生成器。方法在学生模型自身生成的历史上，同时进行分块轨迹匹配和窗口级分布匹配：前者利用因果教师稳定中间去噪轨迹，后者利用双向教师保持跨块质量、连贯性和多样性。为支持长视频，论文设计了可学习的KV压缩与Top-k历史块检索机制，在保留远距离上下文的同时限制注意力开销。实验覆盖文本到视频、相…
- **精读笔记**：[打开笔记](../notes/2026-12-19/2612.27215-causal-parallel-decoding-distillation-for-few-st.md)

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
