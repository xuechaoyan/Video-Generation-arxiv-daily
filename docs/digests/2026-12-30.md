# Generation Research Daily Digest

> 生成时间：2026-12-30T23:12:59+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [YiMu: Direct Your Avatar in Real Time with Versatile Control](http://arxiv.org/abs/2612.45409v1)

- **评分**：75/100
- **作者**：Yanghao Wang, Hongrui Wang, Dong Liang et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出 YiMu v1，一种面向实时交互式视听数字人生成的因果自回归模型。模型以参考图像、声音参考和逐块输入的文本指令为条件，联合生成语音与视频，并支持音色控制、对话、身体动作、物体交互和生成中的场景编辑。作者将双向 MiniMax-H3 改造成分块因果模型，使用两阶段教师强制训练、因果 ODE 蒸馏和长序列上的投影分布匹配蒸馏，以缓解自回归推理中的误差…
- **精读笔记**：[打开笔记](../notes/2026-12-30/2612.45409-yimu-direct-your-avatar-in-real-time-with-versat.md)

### 2. [SimpleAD: Exploring Temporal Modeling in Scene-Centric End-to-End Autonomous Driving](http://arxiv.org/abs/2612.46121v1)

- **评分**：75/100
- **作者**：Xiaoyu Li, Jiajia Fu, Xian Wu et al.
- **方向**：World Models
- **一句话**：本文提出 SimpleAD，用于端到端自动驾驶中的场景中心、无显式感知监督的时间建模。模型将多视角相机特征编码为稀疏场景令牌，以动作条件的 Transformer 潜在世界模型预测下一时刻的场景先验，再通过当前观测的交叉注意力进行后验校正，最后直接预测自车未来航点。该预测—更新机制避免了 BEV 的稠密特征融合和任务特定查询，也不需要感知标注或重建损失。实…
- **精读笔记**：[打开笔记](../notes/2026-12-30/2612.46121-simplead-exploring-temporal-modeling-in-scene-ce.md)

### 3. [GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](http://arxiv.org/abs/2612.45408v1)

- **评分**：74/100
- **作者**：Dianyi Wang, Leheyi De, Shu Yao et al.
- **方向**：World Models
- **一句话**：论文提出 GWM-Elysium-v1，一个由 Omni Planner 与 Omni Streaming Renderer 组成的实时交互式世界模型。规划器利用多轮交互记忆维护有状态多模态参考序列，将用户意图、主体引用、视频控制信号和空间代理转换为统一条件；共享的 33B 视听扩散 Transformer 则以因果分块方式，在四步去噪中连续生成 720p…
- **精读笔记**：[打开笔记](../notes/2026-12-30/2612.45408-gwm-elysium-v1-towards-agent-driven-world-models.md)

## 快速浏览

### 1. [Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft](http://arxiv.org/abs/2612.46165v1)

- **评分**：74/100
- **作者**：Hang Yin, Zongwei Huo, Junfu Pu et al.
- **方向**：World Models
- **一句话**：Minecraft game agents must understand how their actions change the scene and respond with low latency.

### 2. [Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](http://arxiv.org/abs/2612.44398v1)

- **评分**：72/100
- **作者**：Genmo Team
- **方向**：World Models
- **一句话**：World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consiste…

### 3. [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)

- **评分**：70/100
- **作者**：Siyuan Ma, Ruotian Peng, Yuntian Wang et al.
- **方向**：World Models
- **一句话**：Video generators produce visually realistic videos, yet still struggle with physical consistency.

### 4. [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](http://arxiv.org/abs/2612.46525v1)

- **评分**：70/100
- **作者**：Bohan Li, Hongsi Liu, Shu Han et al.
- **方向**：World Models
- **一句话**：Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint.

### 5. [Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion](http://arxiv.org/abs/2612.46189v1)

- **评分**：66/100
- **作者**：Yihan Guo, Xin Liu, Yanqing Zhu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Sparse attention can accelerate autoregressive (AR) video diffusion.

### 6. [WorldBind: Surfel-Anchored Memory for Persistent World Generation](http://arxiv.org/abs/2612.47186v1)

- **评分**：64/100
- **作者**：Zijie Wu, Wenbo Hu, Wangbo Yu et al.
- **方向**：World Models
- **一句话**：Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations.

### 7. [MixWorld: Sim-and-Real Co-Training for Robotic World Models](http://arxiv.org/abs/2612.47093v1)

- **评分**：57/100
- **作者**：Lei Huang, Abhay Deshpande, Samuel M. Batema et al.
- **方向**：World Models
- **一句话**：Action-conditioned world models require training data spanning diverse interactions and camera viewpoints to generalize reliably, yet collecting such data at scale in the real wor…
