# Generation Research Daily Digest

> 生成时间：2026-12-22T04:27:36+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [Learning Action-Conditioned World Model through Point Trajectory Forecasting](http://arxiv.org/abs/2612.31674v1)

- **评分**：81/100
- **作者**：Yuanbin Man, Miao Yin
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：论文提出一种面向机器人操作的动作条件多视角视频世界模型，针对外部摄像机与腕部摄像机在连续视角变化下容易产生的跨视角不一致、几何漂移和模糊问题，引入三维点轨迹作为显式几何约束。模型以视频扩散Transformer为骨干，通过MoT轨迹流与视频流双向交互，结合机器人动作、共享机器人坐标系中的逐像素相机射线以及持久多视角参考帧进行预测。为降低多视角时空注意力成本…
- **精读笔记**：[打开笔记](../notes/2026-12-22/2612.31674-learning-action-conditioned-world-model-through.md)

### 2. [Solis: Streaming Unified World Models for Robotic Interaction](http://arxiv.org/abs/2612.30630v1)

- **评分**：78/100
- **作者**：Chenming Zhang, Wenzhao Zheng, Ruiqi Song et al.
- **方向**：World Models
- **一句话**：Solis 是一个将未来观测、机器人动作和任务进展价值统一建模的流式视频扩散世界模型。模型把每个未来时间分块表示为视频、动作和值槽，并通过时间块因果注意力实现跨模态联合预测和因果时序建模。训练时对不同分块独立施加噪声，推理时采用滚动扩散：前导分块完成去噪并输出动作，后续分块保留其潜变量和噪声进度，在新观测到来后继续 refinement，同时在末端加入纯噪…
- **精读笔记**：[打开笔记](../notes/2026-12-22/2612.30630-solis-streaming-unified-world-models-for-robotic.md)

### 3. [SlotWorld: A Fast Object-Centric World Model for Robot Learning](http://arxiv.org/abs/2612.32619v1)

- **评分**：76/100
- **作者**：Liangguang Zhou, Charles Cheng Ji, Tianxing Zhou et al.
- **方向**：World Models
- **一句话**：论文提出 SlotWorld，一种面向机器人学习的快速物体中心世界模型。它通过 Slot Attention 将每帧编码为少量具有稳定槽顺序的物体槽，并在单位超球面上使用带槽特定 FiLM 动作调制的残差 Transformer 动力学进行预测；编码器、解码器和动力学模型从头联合训练，结合重建损失、潜变量一致性损失及噪声历史训练以提升长时域稳定性。由于状态…
- **精读笔记**：[打开笔记](../notes/2026-12-22/2612.32619-slotworld-a-fast-object-centric-world-model-for.md)

## 快速浏览

### 1. [Mind the Space: Benchmarking Spatial State Evolution in Video World Models](http://arxiv.org/abs/2612.32905v1)

- **评分**：74/100
- **作者**：Xinyun Liu, Mingyang Wu, Yi Nian et al.
- **方向**：World Models
- **一句话**：A generated video can depict the requested action while failing to realize its spatial consequences.

### 2. [CadenceKV: Efficient Long-Horizon Robotic World Modeling via Predictive KV Cache Offloading](http://arxiv.org/abs/2612.31771v1)

- **评分**：73/100
- **作者**：Yangming Zhang, Siyi Wu, Yuanbin Man et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Robotic world models support planning by predicting how a scene will change as a robot acts.

### 3. [ForceWorld: A Force World Simulator with Visual and Force Feedback](http://arxiv.org/abs/2612.30334v1)

- **评分**：73/100
- **作者**：Yefei Chen, Yaxuan Li, Zhongyi Zhou et al.
- **方向**：World Models
- **一句话**：Many existing world models focus on predicting future visual observations conditioned on robot actions.

### 4. [CueKernel: Ahead-of-Time Scheduling for Real-Time Action-Conditioned World Models](http://arxiv.org/abs/2612.30404v1)

- **评分**：72/100
- **作者**：Yangming Zhang, Jian Xu, Miao Yin
- **方向**：World Models
- **一句话**：World models predict how an environment evolves under different actions, enabling planning, policy learning, and evaluation in simulation.

### 5. [PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose](http://arxiv.org/abs/2612.30626v1)

- **评分**：65/100
- **作者**：Keyu Ji
- **方向**：World Models
- **一句话**：A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity…

### 6. [WorldZero: Mastering Camera Control from Its Own Dreams](http://arxiv.org/abs/2612.31390v1)

- **评分**：58/100
- **作者**：Pinze Ren, Linghao Meng, Junyuan Mao et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Accurate camera control is difficult in autoregressive video world models because small motion errors can accumulate across generated blocks.

### 7. [ExecWorld: Sim-Ready World Modeling from Embodied Videos via Task-Execution Feedback](http://arxiv.org/abs/2612.31059v1)

- **评分**：58/100
- **作者**：Zikai Wang, Zhilu Zhang, Zhixiong Ma et al.
- **方向**：World Models
- **一句话**：Multimodal LLM agents offer a promising paradigm for building simulation-ready worlds from embodied manipulation videos via code synthesis.
