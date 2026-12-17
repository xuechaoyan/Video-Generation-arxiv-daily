# Generation Research Daily Digest

> 生成时间：2026-12-17T17:21:38+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)

- **评分**：75/100
- **作者**：Chao Liu, Ying Shen, Shaowei Liu et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：本文针对自回归视频扩散模型在长视频生成中的误差累积、采样速度和长程一致性问题，提出Causal PDD。该方法在学生模型自身rollout的历史上进行单阶段蒸馏，同时用因果教师匹配每个视频块的去噪轨迹，用双向教师匹配多个连续视频块的联合分布，从而兼顾稳定性、质量和多样性。为降低随视频长度增长的KV缓存与注意力成本，作者设计了可学习的两级KV压缩和top-k…
- **精读笔记**：[打开笔记](../notes/2026-12-17/2612.27215-causal-parallel-decoding-distillation-for-few-st.md)

## 快速浏览

### 1. [Sampling-based Model Predictive Control over Latent World Models for Interaction-Aware Planning](http://arxiv.org/abs/2612.26579v1)

- **评分**：70/100
- **作者**：Andrei-Carlo Papuc, Diego Martinez-Baselga, Javier Alonso-Mora
- **方向**：World Models
- **一句话**：论文提出WM-MPPI框架，将离线学习的历史与动作条件化潜在世界模型和MPPI滚动时域控制结合起来。模型在潜在空间中以自回归方式预测机器人—环境交互，并通过解码器恢复底座、末端执行器和物体位姿，供部署时定义的任务成本使用。训练数据仅来自末端执行器到达目标且伴随偶然箱子接触的模拟轨迹，但同一世界模型可通过改变规划成本支持末端到达、保持底座与箱子间距以及推动箱…

### 2. [ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation](http://arxiv.org/abs/2612.25882v1)

- **评分**：69/100
- **作者**：Wenchuan Wang, Shaojin Wu, Mengqi Huang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：论文研究因果流式视频生成中的在线主体切换问题：用户在视频生成过程中提供新的参考图像，系统需要替换原主体，同时保持场景和运动连续。作者发现，缓存历史中只有与旧主体相关的词元会阻碍切换，背景和场景词元则有助于保持上下文。ReCast 冻结因果生成骨干，通过少步条件对齐和参考条件分布匹配蒸馏训练参考分支，并利用参考注意力学习角色记忆，随后通过记忆引导的历史路由屏…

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

### 9. [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](http://arxiv.org/abs/2612.24933v1)

- **评分**：57/100
- **作者**：Xinjiang Wang, Xia Chen, Zhihao Sun et al.
- **方向**：World Models
- **一句话**：Building generalist robots requires learning from diverse world experience beyond robot demonstrations.
