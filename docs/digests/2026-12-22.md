# Generation Research Daily Digest

> 生成时间：2026-12-22T18:22:33+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [Learning Action-Conditioned World Model through Point Trajectory Forecasting](http://arxiv.org/abs/2612.31674v1)

- **评分**：81/100
- **作者**：Yuanbin Man, Miao Yin
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：论文提出一种面向机器人操作的动作条件多视角世界模型，重点解决固定外部相机与持续运动的腕部相机之间的跨视角几何和时间不一致问题。模型以预训练视频扩散Transformer为骨干，采用交替的视角内时间注意力和同帧跨视角空间注意力，并通过机器人动作、共享机器人坐标系中的逐像素相机射线以及持久参考帧进行条件控制。其核心是MoT结构：独立的三维点轨迹流与视频流双向交…
- **精读笔记**：[打开笔记](../notes/2026-12-22/2612.31674-learning-action-conditioned-world-model-through.md)

### 2. [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](http://arxiv.org/abs/2612.35525v1)

- **评分**：79/100
- **作者**：Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.
- **方向**：Video Generation, World Models
- **一句话**：论文研究量化因果视频世界模型在长时域生成中的误差累积问题。作者发现，K/V 投影在构建 KV 缓存和当前视频块去噪两个阶段都会影响后续生成；量化误差会被历史缓存反复读取，并随连续 rollout 逐步放大。TRACER 通过解析未来因果注意力输出对各个缓存通道的敏感度，识别对下游生成最重要的误差方向，再结合输入统计量进行加权低秩校正。校准过程在量化模型自身…
- **精读笔记**：[打开笔记](../notes/2026-12-22/2612.35525-tracer-temporal-response-aware-calibration-for-e.md)

### 3. [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](http://arxiv.org/abs/2612.35449v1)

- **评分**：78/100
- **作者**：Sharpa,  :, Shuai Chen et al.
- **方向**：World Models
- **一句话**：Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

## 快速浏览

### 1. [SlotWorld: A Fast Object-Centric World Model for Robot Learning](http://arxiv.org/abs/2612.32619v1)

- **评分**：76/100
- **作者**：Liangguang Zhou, Charles Cheng Ji, Tianxing Zhou et al.
- **方向**：World Models
- **一句话**：World models let robots plan and learn policies without costly trials on real hardware.

### 2. [Mind the Space: Benchmarking Spatial State Evolution in Video World Models](http://arxiv.org/abs/2612.32905v1)

- **评分**：74/100
- **作者**：Xinyun Liu, Mingyang Wu, Yi Nian et al.
- **方向**：World Models
- **一句话**：A generated video can depict the requested action while failing to realize its spatial consequences.

### 3. [MirrorMan: Closing the Loop from Monocular Video to Real-Time Humanoid Imitation](http://arxiv.org/abs/2612.34555v1)

- **评分**：74/100
- **作者**：Yi Lu, Tianyu Xiong, Qiu Shen et al.
- **方向**：World Models
- **一句话**：Monocular video-driven humanoid imitation typically chains human pose estimation, motion retargeting, and motion tracking.

### 4. [CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading](http://arxiv.org/abs/2612.31771v1)

- **评分**：73/100
- **作者**：Yangming Zhang, Siyi Wu, Yuanbin Man et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Robotic world models support planning by predicting how a scene will change as a robot acts.

### 5. [Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence](http://arxiv.org/abs/2612.34257v1)

- **评分**：62/100
- **作者**：Haoxiang Ren, Yifei Sheng, Haonan Wang et al.
- **方向**：World Models
- **一句话**：Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability.

### 6. [WorldState: Scalable Implicit Memory for Interactive Video World Models](http://arxiv.org/abs/2612.34122v1)

- **评分**：61/100
- **作者**：Wenbo Nie, Xuanyang Zhang, Lehan He et al.
- **方向**：World Models
- **一句话**：Interactive video world models generate videos conditioned on user inputs and camera movements.

### 7. [View4D: Synchronized Multi-View Video Generation in the Open World](http://arxiv.org/abs/2612.35197v1)

- **评分**：58/100
- **作者**：Yunzhi Yan, Zhen Xu, Haotong Lin et al.
- **方向**：Video Generation, World Models
- **一句话**：We present View4D, a generative method that synthesizes synchronized multi-view videos with moving cameras from a single input video.
