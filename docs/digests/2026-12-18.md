# Generation Research Daily Digest

> 生成时间：2026-12-18T02:50:08+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：本文提出 MoWorld-1.5，将全景生成、场景理解、闭环导航、轨迹条件视频生成和三维高斯重建整合为一个面向重建的世界模型。系统先从单张图像生成全景并建立粗略三维先验，再利用几何视觉语言模型理解场景和目标，通过扩散策略在线规划带环境反馈的相机轨迹。随后，基于点云渲染结果和相机轨迹进行多帧视频补全，以生成具有跨视角一致性的世界观测。最后通过非刚性 ICP…
- **精读笔记**：[打开笔记](../notes/2026-12-18/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 2. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出 Causal PDD，将视频流式自回归生成蒸馏为每个视频块仅需四步的因果模型。方法在学生自身 rollout 的历史上，同时进行因果教师的块级去噪轨迹匹配和双向教师的窗口级分布匹配，以缓解曝光偏差、误差累积和模式坍缩。为降低长视频的 KV 缓存和注意力成本，论文进一步设计了分层 KV 压缩与 top-k 历史块检索机制。在文本到视频、相机控制图像…
- **精读笔记**：[打开笔记](../notes/2026-12-18/2612.27215-causal-parallel-decoding-distillation-for-few-st.md)

## 快速浏览

### 1. [Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning](http://arxiv.org/abs/2612.26579v1)

- **评分**：70/100
- **作者**：Andrei-Carlo Papuc, Diego Martinez-Baselga, Javier Alonso-Mora
- **方向**：World Models
- **一句话**：论文提出WM-MPPI框架，将离线训练的、历史与动作条件化的潜在世界模型同MPPI滚动时域规划结合。模型使用因果Transformer在潜在空间中自回归预测机器人—环境交互，并通过物理状态解码器输出任务成本所需的位姿。部署时冻结世界模型，仅通过改变规划成本即可支持到达、保持底座与箱体间隙以及推箱等任务。模拟移动机械臂实验表明，该方法整体优于IQL和TD3+…

### 2. [ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation](http://arxiv.org/abs/2612.25882v1)

- **评分**：69/100
- **作者**：Wenchuan Wang, Shaojin Wu, Mengqi Huang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Reference-guided subject switching replaces the subject of a causal streaming video when a new reference image arrives during generation.

### 3. [Predicting Semantic Latents for Robust and Efficient World-Action Models](http://arxiv.org/abs/2612.24777v1)

- **评分**：67/100
- **作者**：Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah et al.
- **方向**：Video Generation, World Models
- **一句话**：World-Action Models (WAMs) adapt pretrained video generative models for robot control by jointly predicting future pixels and actions.

### 4. [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](http://arxiv.org/abs/2612.25011v1)

- **评分**：65/100
- **作者**：Roni Goldshmidt, Yossi Kindi, Hamish Scott et al.
- **方向**：World Models
- **一句话**：Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from…

### 5. [TrustIntervene: Certified Interventions via World Modeling for Real-Robot Agentic Reinforcement Learning](http://arxiv.org/abs/2612.26920v1)

- **评分**：64/100
- **作者**：Zeyi Liu, Kexian Li, Yicong Ye et al.
- **方向**：World Models
- **一句话**：Human-in-the-Loop reinforcement learning (HIL-RL) enables robots to learn precise manipulation in the real world, but its training relies on extensive interventions from human sup…

### 6. [Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators](http://arxiv.org/abs/2612.26425v1)

- **评分**：62/100
- **作者**：Qin Zhao, Haobo Li, Yanhong Zeng et al.
- **方向**：World Models
- **一句话**：Action-conditioned world models are increasingly used to evaluate robot policies without real rollouts, and recent systems report near-perfect correlation between imagined and rea…

### 7. [CoLa-WAM: Learning Compact Task-Aware Latents for Real-Time World Action Models](http://arxiv.org/abs/2612.26488v1)

- **评分**：61/100
- **作者**：Zhinan Yu, Yuhang Huang, Yijie Tang et al.
- **方向**：World Models
- **一句话**：World action models (WAMs) improve robotic action generation by jointly modeling future observations and actions, enabling policies to anticipate the consequences of their actions…

### 8. [World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](http://arxiv.org/abs/2612.24587v1)

- **评分**：58/100
- **作者**：Xilai Li, Lei Zhu
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Visual fusion seeks to recover a coherent physical scene from complementary sensors for dependable open-world perception.
