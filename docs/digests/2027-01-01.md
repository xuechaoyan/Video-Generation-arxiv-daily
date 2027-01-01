# Generation Research Daily Digest

> 生成时间：2027-01-01T19:07:01+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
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
- **一句话**：本文研究如何利用单次驾驶日志生成沿任意查询轨迹行驶的同一真实场景视频，以支持闭环驾驶仿真。DriveROM 将带位姿的日志视频作为固定只读记忆，通过绝对位姿与相对自运动的双尺度相机条件控制视点，并使用非对称注意力避免生成内容污染真实日志。模型经过双向训练、因果训练和因果蒸馏，最终实现 4 步逐帧自回归生成，同时利用 KV 缓存提高滚动效率。作者在 Waym…
- **精读笔记**：[打开笔记](../notes/2027-01-01/2612.48156-driverom-controllable-autoregressive-driving-vid.md)

## 快速浏览

### 1. [DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation](http://arxiv.org/abs/2612.47762v1)

- **评分**：72/100
- **作者**：Xulu Zhang, Yuanhang Li, Taiheng Zhang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Recent advances in avatar generation have improved visual quality and motion control, but real-time deployment remains computationally expensive.

### 2. [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](http://arxiv.org/abs/2612.46525v2)

- **评分**：70/100
- **作者**：Bohan Li, Hongsi Liu, Shu Han et al.
- **方向**：World Models
- **一句话**：Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint.

### 3. [ResAR: Efficient Residual-Centric Inference for Spacetime Autoregressive Video Generation](http://arxiv.org/abs/2612.48955v1)

- **评分**：69/100
- **作者**：Minghe Li, Yang Sui, Xiao Jin et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Spacetime autoregressive video models combine multiscale spatial generation within each clip with temporal autoregression across clips, avoiding repeated full-resolution denoising…

### 4. [WorldBind: Surfel-Anchored Memory for Persistent World Generation](http://arxiv.org/abs/2612.47186v2)

- **评分**：64/100
- **作者**：Zijie Wu, Wenbo Hu, Wangbo Yu et al.
- **方向**：World Models
- **一句话**：Generating persistent scenes across viewpoint changes in video world models requires memory that can reliably consolidate generated observations.

### 5. [L$^2$WAM: Looped Latent World Action Models with Warm-Start Replanning for Manipulation](http://arxiv.org/abs/2612.50474v1)

- **评分**：61/100
- **作者**：Jeong-Jung Kim, Dooyeol Koh, Changki Sung et al.
- **方向**：World Models
- **一句话**：Action-chunking visuomotor policies achieve high manipulation accuracy by predicting multi-step trajectories; however, executing full chunks open-loop delays visual feedback when…

### 6. [OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control](http://arxiv.org/abs/2612.49308v1)

- **评分**：61/100
- **作者**：Zuojin Tang, Yunchuan Peng, Jingzhou You et al.
- **方向**：World Models
- **一句话**：Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video.

### 7. [PolarFlow: World-Guided Reinforcement Learning via Attraction and Repulsion for One-Step Driving Policies](http://arxiv.org/abs/2612.50734v1)

- **评分**：60/100
- **作者**：Yuhao Wei, Ze Xu, Delin Ouyang et al.
- **方向**：World Models
- **一句话**：World-action models (WAMs) leverage scenario prediction to provide flow-matching action experts with rich spatiotemporal priors for end-to-end autonomous driving.
