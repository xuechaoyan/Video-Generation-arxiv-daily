# Generation Research Daily Digest

> 生成时间：2026-12-19T02:46:49+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](http://arxiv.org/abs/2612.28590v1)

- **评分**：80/100
- **作者**：Runjia Qian, Yunhan Zhou, Fan Wu et al.
- **方向**：World Models
- **一句话**：论文提出 RoboForcing，用统一的二维手部/夹爪关键点轨迹和相机几何表示，联合建模人体与机器人交互视频。模型是一个总参数 30B、每个 token 激活 2.9B 参数的 MoE 视频扩散 Transformer，在 7,227 小时视频上训练。作者先训练双向模型和块因果教师，再通过一致性蒸馏与自滚动分布匹配得到 4 步因果生成器。该生成器可逐 l…
- **精读笔记**：[打开笔记](../notes/2026-12-19/2612.28590-roboforcing-streaming-action-conditioned-world-m.md)

### 2. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：本文提出 MoWorld-1.5，一种面向可导航三维世界重建的世界模型，将全景生成、几何与语义理解、闭环相机导航、轨迹条件视频补全以及三维高斯泼溅重建整合为统一流程。MoPano-360 从单张图像生成无缝 360° 全景并构建粗略点云先验；MoLM 进行几何感知和语言条件目标定位；MoNav 根据场景反馈在线规划覆盖充分且物理可行的相机轨迹；MoWorl…
- **精读笔记**：[打开笔记](../notes/2026-12-19/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 3. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：本文针对自回归视频扩散模型在长视频生成中的误差累积、采样速度和上下文开销问题，提出Causal PDD。该方法在学生模型自身rollout上进行单阶段蒸馏，同时用因果教师匹配每个视频块的去噪轨迹，用双向教师匹配多个连续视频块的联合分布，从而兼顾质量、稳定性和多样性。为降低长历史KV缓存的存储与注意力成本，作者设计了可学习的分层KV压缩和Top-k历史块检索…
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
