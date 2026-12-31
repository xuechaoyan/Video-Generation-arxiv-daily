# Generation Research Daily Digest

> 生成时间：2026-12-31T19:07:16+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [LaGym: Optimizing Autonomous Driving through Closed-Loop Interaction with Latent World Models](http://arxiv.org/abs/2612.48061v1)

- **评分**：80/100
- **作者**：Chengen Xie, Haochen Tian, Yihong Xu et al.
- **方向**：World Models
- **一句话**：Latent world models offer an efficient way to anticipate the consequences of driving actions.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 2. [Dual-Sim: Interlocked Physical-Generative World Simulator for Robotic Manipulation](http://arxiv.org/abs/2612.48815v1)

- **评分**：78/100
- **作者**：Chen Gao, Ke Jin, Yuhang Zheng et al.
- **方向**：World Models
- **一句话**：Action-conditioned video world models, i.e., world simulators, predict future videos of a robot executing given actions, offering a photorealistic environment for robotic manipula…
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 3. [DriveROM: Controllable Autoregressive Driving Video Generation with Read-Only Memory](http://arxiv.org/abs/2612.48156v1)

- **评分**：76/100
- **作者**：Jiaxin Wei, Jiancheng Wang, Xiong Wei et al.
- **方向**：World Models
- **一句话**：DriveROM 面向闭环驾驶仿真，将单次驾驶日志作为固定、只读的场景记忆，根据初始帧、带位姿的日志视频和查询轨迹，自回归生成同一地点在新视角和新行驶路径下的视频。方法采用双尺度相机条件，同时编码规范化的绝对位姿与相对自运动；通过只允许目标读取日志的非对称注意力保持场景证据不被生成结果污染；再将该机制扩展到 KV 缓存，并通过三阶段训练和因果蒸馏得到 4…
- **精读笔记**：[打开笔记](../notes/2026-12-31/2612.48156-driverom-controllable-autoregressive-driving-vid.md)

## 快速浏览

### 1. [SimpleAD: Exploring Temporal Modeling in Scene-Centric End-to-End Autonomous Driving](http://arxiv.org/abs/2612.46121v1)

- **评分**：75/100
- **作者**：Xiaoyu Li, Jiajia Fu, Xian Wu et al.
- **方向**：World Models
- **一句话**：Temporal modeling is fundamental to end-to-end autonomous driving (E2EAD), enabling the reuse of historical context for consistent planning.

### 2. [Two Birds, One Token: A Shared Representation for Unified World Modeling and Policy Learning in Minecraft](http://arxiv.org/abs/2612.46165v1)

- **评分**：74/100
- **作者**：Hang Yin, Zongwei Huo, Junfu Pu et al.
- **方向**：World Models
- **一句话**：Minecraft game agents must understand how their actions change the scene and respond with low latency.

### 3. [DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation](http://arxiv.org/abs/2612.47762v1)

- **评分**：72/100
- **作者**：Xulu Zhang, Yuanhang Li, Taiheng Zhang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Recent advances in avatar generation have improved visual quality and motion control, but real-time deployment remains computationally expensive.

### 4. [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)

- **评分**：70/100
- **作者**：Siyuan Ma, Ruotian Peng, Yuntian Wang et al.
- **方向**：World Models
- **一句话**：Video generators produce visually realistic videos, yet still struggle with physical consistency.

### 5. [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](http://arxiv.org/abs/2612.46525v2)

- **评分**：70/100
- **作者**：Bohan Li, Hongsi Liu, Shu Han et al.
- **方向**：World Models
- **一句话**：Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint.

### 6. [ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](http://arxiv.org/abs/2612.48955v1)

- **评分**：69/100
- **作者**：Minghe Li, Yang Sui, Xiao Jin et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Spacetime autoregressive video models combine multiscale spatial generation within each clip with temporal autoregression across clips, avoiding repeated full-resolution denoising…

### 7. [Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion](http://arxiv.org/abs/2612.46189v1)

- **评分**：66/100
- **作者**：Yihan Guo, Xin Liu, Yanqing Zhu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Sparse attention can accelerate autoregressive (AR) video diffusion.
