# Generation Research Daily Digest

> 生成时间：2027-01-01T04:09:57+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [LaGym: Optimizing Autonomous Driving through Closed-Loop Interaction with Latent World Models](http://arxiv.org/abs/2612.48061v2)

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
- **一句话**：本文提出 DriveROM，用于将单次驾驶日志转化为可闭环交互的驾驶视频渲染器。模型输入初始帧、带相机位姿的记录视频和查询轨迹，生成保持原场景身份、但沿新轨迹行驶的视频。方法采用绝对位姿与相对自车运动的双尺度条件、仅允许目标读取日志的只读记忆，以及结合 KV 缓存的逐帧因果生成，并通过三阶段训练将双向视频扩散模型蒸馏为 4 步自回归模型。在 Waymo、n…
- **精读笔记**：[打开笔记](../notes/2027-01-01/2612.48156-driverom-controllable-autoregressive-driving-vid.md)

## 快速浏览

### 1. [DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation](http://arxiv.org/abs/2612.47762v1)

- **评分**：72/100
- **作者**：Xulu Zhang, Yuanhang Li, Taiheng Zhang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Recent advances in avatar generation have improved visual quality and motion control, but real-time deployment remains computationally expensive.

### 2. [PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)

- **评分**：70/100
- **作者**：Siyuan Ma, Ruotian Peng, Yuntian Wang et al.
- **方向**：World Models
- **一句话**：Video generators produce visually realistic videos, yet still struggle with physical consistency.

### 3. [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](http://arxiv.org/abs/2612.46525v2)

- **评分**：70/100
- **作者**：Bohan Li, Hongsi Liu, Shu Han et al.
- **方向**：World Models
- **一句话**：Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint.

### 4. [ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](http://arxiv.org/abs/2612.48955v1)

- **评分**：69/100
- **作者**：Minghe Li, Yang Sui, Xiao Jin et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Spacetime autoregressive video models combine multiscale spatial generation within each clip with temporal autoregression across clips, avoiding repeated full-resolution denoising…

### 5. [WorldBind: Surfel-Anchored Memory for Persistent World Generation](http://arxiv.org/abs/2612.47186v2)

- **评分**：64/100
- **作者**：Zijie Wu, Wenbo Hu, Wangbo Yu et al.
- **方向**：World Models
- **一句话**：Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations.

### 6. [L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation](http://arxiv.org/abs/2612.50474v1)

- **评分**：61/100
- **作者**：Jeong-Jung Kim, Dooyeol Koh, Changki Sung et al.
- **方向**：World Models
- **一句话**：Action-chunking visuomotor policies achieve high manipulation accuracy by predicting multi-step trajectories; however, executing full chunks open-loop delays visual feedback when…

### 7. [OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](http://arxiv.org/abs/2612.49308v1)

- **评分**：61/100
- **作者**：Zuojin Tang, Yunchuan Peng, Jingzhou You et al.
- **方向**：World Models
- **一句话**：Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video.
