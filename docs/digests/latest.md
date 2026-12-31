# Generation Research Daily Digest

> 生成时间：2026-12-31T03:56:47+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [LaGym: Optimizing Autonomous Driving through Closed-Loop Interaction with Latent World Models](http://arxiv.org/abs/2612.48061v1)

- **评分**：80/100
- **作者**：Chengen Xie, Haochen Tian, Yihong Xu et al.
- **方向**：World Models
- **一句话**：Latent world models offer an efficient way to anticipate the consequences of driving actions.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 2. [DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory](http://arxiv.org/abs/2612.48156v1)

- **评分**：76/100
- **作者**：Jiaxin Wei, Jiancheng Wang, Xiong Wei et al.
- **方向**：World Models
- **一句话**：本文研究一种面向闭环驾驶仿真的日志条件视频生成任务：模型接收初始帧、带摄像机位姿的驾驶日志和查询轨迹，自回归生成同一真实场景在新轨迹下的视觉反馈。DriveROM 将真实日志作为固定只读记忆，通过绝对位姿与相对自车运动的双尺度条件控制视点和运动；利用上下文到目标的单向非对称注意力保持场景一致性，并将日志预填充到 KV 缓存，结合历史生成帧实现四步逐帧自回归…
- **精读笔记**：[打开笔记](../notes/2026-12-31/2612.48156-driverom-controllable-autoregressive-driving-vid.md)

### 3. [YiMu: Direct Your Avatar in Real Time with Versatile Control](http://arxiv.org/abs/2612.45409v1)

- **评分**：75/100
- **作者**：Yanghao Wang, Hongrui Wang, Dong Liang et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出 YiMu v1，一个面向实时交互式视听数字人生成的因果自回归模型。模型以参考图像、声音参考和按块到达的文本指令为条件，联合生成语音与视频，并支持音色控制、对话、身体动作、物体交互和生成中的场景编辑。方法将双向 MiniMax-H3 通过两阶段教师强制训练改造成因果生成器，利用共享的音视频块内注意力和跨块因果注意力保持同步与历史一致性；随后使用因果…
- **精读笔记**：[打开笔记](../notes/2026-12-31/2612.45409-yimu-direct-your-avatar-in-real-time-with-versat.md)

## 快速浏览

### 1. [SimpleAD: Exploring Temporal Modeling in Scene-Centric End-to-End Autonomous Driving](http://arxiv.org/abs/2612.46121v1)

- **评分**：75/100
- **作者**：Xiaoyu Li, Jiajia Fu, Xian Wu et al.
- **方向**：World Models
- **一句话**：Temporal modeling is fundamental to end-to-end autonomous driving (E2EAD), enabling the reuse of historical context for consistent planning.

### 2. [GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](http://arxiv.org/abs/2612.45408v1)

- **评分**：74/100
- **作者**：Dianyi Wang, Leheyi De, Shu Yao et al.
- **方向**：World Models
- **一句话**：Real-time interactive world modeling requires reasoning about how the world evolves and rendering these changes with rich audiovisual detail while maintaining consistency across i…

### 3. [Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft](http://arxiv.org/abs/2612.46165v1)

- **评分**：74/100
- **作者**：Hang Yin, Zongwei Huo, Junfu Pu et al.
- **方向**：World Models
- **一句话**：Minecraft game agents must understand how their actions change the scene and respond with low latency.

### 4. [DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation](http://arxiv.org/abs/2612.47762v1)

- **评分**：72/100
- **作者**：Xulu Zhang, Yuanhang Li, Taiheng Zhang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Recent advances in avatar generation have improved visual quality and motion control, but real-time deployment remains computationally expensive.

### 5. [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)

- **评分**：70/100
- **作者**：Siyuan Ma, Ruotian Peng, Yuntian Wang et al.
- **方向**：World Models
- **一句话**：Video generators produce visually realistic videos, yet still struggle with physical consistency.

### 6. [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](http://arxiv.org/abs/2612.46525v2)

- **评分**：70/100
- **作者**：Bohan Li, Hongsi Liu, Shu Han et al.
- **方向**：World Models
- **一句话**：Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint.

### 7. [Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion](http://arxiv.org/abs/2612.46189v1)

- **评分**：66/100
- **作者**：Yihan Guo, Xin Liu, Yanqing Zhu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Sparse attention can accelerate autoregressive (AR) video diffusion.
