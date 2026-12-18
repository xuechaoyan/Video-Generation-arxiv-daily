# Generation Research Daily Digest

> 生成时间：2026-12-18T16:58:05+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](http://arxiv.org/abs/2612.28590v1)

- **评分**：80/100
- **作者**：Runjia Qian, Yunhan Zhou, Fan Wu et al.
- **方向**：World Models
- **一句话**：论文提出 RoboForcing，一个统一的人类—机器人动作条件视频世界模型。模型将手部和夹爪关键点投影为共享的二维轨迹，并结合相机几何，以解决不同具身形态和视角之间的动作表示差异。其核心是一个总参数 300 亿、每 token 激活参数 29 亿的 MoE 视频扩散 Transformer，在 7,227 小时交互视频上训练。训练流程先训练双向模型和块因…
- **精读笔记**：[打开笔记](../notes/2026-12-18/2612.28590-roboforcing-streaming-action-conditioned-world-m.md)

### 2. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：论文提出 MoWorld-1.5，将全景生成、几何与语义理解、闭环相机导航、轨迹条件视频补全以及三维高斯重建整合为一个以重建为中心的世界模型。系统先从单张图像构建全景和粗略点云，再通过 MoLM 与 MoNav 规划场景感知的探索轨迹，利用几何锚定的视频生成补全未观测区域，最后通过非刚性 ICP 和 3DGS 重建持久的可导航世界，并使用扩散式高斯细化器提…
- **精读笔记**：[打开笔记](../notes/2026-12-18/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 3. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出 Causal PDD，将视频流式自回归生成蒸馏为每个视频块仅需四步的因果学生模型。该方法在学生自身历史上联合进行两类训练：用因果教师匹配块内去噪轨迹，用双向教师匹配连续窗口的联合分布，从而同时缓解曝光偏差、误差累积、质量下降和模式坍缩。为降低长视频 KV 缓存的内存与注意力成本，论文进一步设计了分层 KV 压缩和可学习的 top-k 历史块检索。…
- **精读笔记**：[打开笔记](../notes/2026-12-18/2612.27215-causal-parallel-decoding-distillation-for-few-st.md)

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
