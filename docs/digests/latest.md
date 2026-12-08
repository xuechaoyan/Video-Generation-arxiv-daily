# Generation Research Daily Digest

> 生成时间：2026-12-08T22:40:12+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [SemWM: Data-Efficient Streaming World Models with Semantic Action Priors](http://arxiv.org/abs/2612.10366v1)

- **评分**：80/100
- **作者**：Yuyao Li, Ziyang Zhang, Yubin Jing et al.
- **方向**：World Models
- **一句话**：SemWM 将冻结的 MiniMax-H3 视频扩散模型适配为支持第一人称和第三人称交互的四步流式世界模型。方法利用描述可见运动的自然语言句子初始化可学习动作表示，并与注意力 LoRA 联合训练；随后依次进行全片段分块因果适配、滑动窗口与首块注意力汇聚点适配，以及在线因果一致性蒸馏和自回归分布匹配蒸馏。使用约 1 万个动作标注片段的实验显示，模型能够在恒定…
- **精读笔记**：[打开笔记](../notes/2026-12-08/2612.10366-semwm-data-efficient-streaming-world-models-with.md)

### 2. [UniWAVE: Unifying World as Video for Embodied Intelligence](http://arxiv.org/abs/2612.11656v1)

- **评分**：76/100
- **作者**：Yikun Miao, Hongrui Yin, Zhiming Liu et al.
- **方向**：World Models
- **一句话**：UniWAVE 将 RGB 观测、机器人动作和点图统一表示为视频流，并通过共享的视频 VAE 与扩散 Transformer 进行建模。它把末端执行器位姿投影到机器人坐标系下的固定正交平面，形成紧凑、相机解耦的双臂动作视频，从而无需多视角生成或专门预训练即可直接预测动作。结合稀疏视觉记忆、结构化跨模态注意力和模态特定噪声配置，同一架构可用于策略生成、动作条…
- **精读笔记**：[打开笔记](../notes/2026-12-08/2612.11656-uniwave-unifying-world-as-video-for-embodied-int.md)

### 3. [LinearEWM: Linear-Time Action-Conditioned Embodied World Model as Robot Simulator](http://arxiv.org/abs/2612.10559v1)

- **评分**：76/100
- **作者**：Hongyu Yan, Jiahang Cao, Hang Lai et al.
- **方向**：World Models
- **一句话**：LinearEWM 是一个面向双臂机器人操作的动作条件视频世界模型，将头部和左右腕部摄像头的观测统一建模为三视角未来视频，并通过闭环交互为策略提供视觉模拟环境。其核心是 URAE：RPE 在潜变量切片级别利用射线坐标变换编码双臂位姿，多视角 Plücker 在帧级别注入与各摄像头视角对齐的稠密几何信息，同时结合夹爪命令和机器人状态。模型采用 Sana Vi…
- **精读笔记**：[打开笔记](../notes/2026-12-08/2612.10559-linearewm-linear-time-action-conditioned-embodie.md)

## 快速浏览

### 1. [Source Motion Forcing for Trajectory-Consistent Causal Video Generation](http://arxiv.org/abs/2612.10325v1)

- **评分**：75/100
- **作者**：Kai Wu, Lesi Wei, Xinji Tan et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Block-causal autoregressive (AR) video diffusion is widely adopted for streaming generation and world modeling because it pairs parallel teacher-forcing flow matching (FM) during…

### 2. [Beyond Pixels: Grounding Video World Models with State-Centric Information](http://arxiv.org/abs/2612.07837v1)

- **评分**：75/100
- **作者**：Alyx Liao, Vaclav Volhejn, Amelie Royer
- **方向**：Video Generation, World Models
- **一句话**：Video world models are trained to predict future video frames from a stream of input actions, with the hope of unlocking fast, interactive and physics-accurate simulation environm…

### 3. [StudentProbe: What Survives Distillation in Training-Free Video Diffusion Acceleration](http://arxiv.org/abs/2612.10628v1)

- **评分**：70/100
- **作者**：Runguo Li, Zhixuan Liang, Xuhan Sheng et al.
- **方向**：Efficient Video Diffusion
- **一句话**：Video generation is increasingly served by distilled students---few-step and autoregressive models that produce a clip in a handful of network calls---yet the training-free accele…

### 4. [RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play](http://arxiv.org/abs/2612.11069v1)

- **评分**：70/100
- **作者**：Haowen Gong, Qiming Qiu, Mazeyu Ji et al.
- **方向**：World Models
- **一句话**：Action-conditioned world models promise learned simulators for robot policy evaluation and reinforcement learning, but must capture physical interactions beyond the execution patt…

### 5. [Recover, Then Reinforce: Post-Training Distilled World Models for Long-Horizon Interaction](http://arxiv.org/abs/2612.09450v1)

- **评分**：70/100
- **作者**：Chuyang Ke, Nikhil Vemuri, Kuangxiao Gu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：World models enable interactive generation by evolving virtual environments in response to user actions.

### 6. [VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](http://arxiv.org/abs/2612.11319v1)

- **评分**：66/100
- **作者**：Yihan Su, Yuhao Quan, Xiaoyu Xiao et al.
- **方向**：World Models
- **一句话**：Recent video generation and world models can synthesize visually compelling futures, yet their ability to capture real-world physics remains unclear.

### 7. [Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](http://arxiv.org/abs/2612.11222v1)

- **评分**：65/100
- **作者**：Hyunwook Choi, Jungho Lee, Hyunsung Kim et al.
- **方向**：World Models
- **一句话**：For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images.
