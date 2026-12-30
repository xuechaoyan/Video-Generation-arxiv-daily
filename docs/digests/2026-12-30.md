# Generation Research Daily Digest

> 生成时间：2026-12-30T03:50:16+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation](http://arxiv.org/abs/2612.43692v1)

- **评分**：80/100
- **作者**：Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出 ReCollage，用自监督重建学习从长视频历史中选择内容相关的原生 VAE token，并保留其时空源位置作为紧凑记忆。上下文编码器利用可学习查询生成 token 拼贴，再通过 collage-and-scatter 操作将选择结果映射回原始视频网格，并以修复条件训练视频扩散模型。训练完成后，冻结的选择器既可为经过轻量微调的生成器提供稀疏记忆，…
- **精读笔记**：[打开笔记](../notes/2026-12-30/2612.43692-recollage-self-supervised-token-collages-as-memo.md)

### 2. [Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](http://arxiv.org/abs/2612.43772v1)

- **评分**：79/100
- **作者**：Yanzuo Lu, Ronglai Zuo, Shuiyang Mao et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：论文提出 Relay Forcing，用与学生模型相同的流式窗口机制预训练中继教师，从而将教师到学生的 DMD 转化为同质蒸馏，避免同时处理注意力形式转换、曝光偏差和步数压缩。方法结合双向中继延续、自历史重演和非线性轨迹头：每个窗口保留注意力汇聚与尾部中继帧，利用带噪历史重建来适应推理时的生成历史，并以一次 DiT 前向计算加轻量轨迹头展开 8 个 ODE…
- **精读笔记**：[打开笔记](../notes/2026-12-30/2612.43772-relay-forcing-real-time-streaming-video-generati.md)

### 3. [YiMu: Direct Your Avatar in Real Time with Versatile Control](http://arxiv.org/abs/2612.45409v1)

- **评分**：75/100
- **作者**：Yanghao Wang, Hongrui Wang, Dong Liang et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出 YiMu v1，一种从参考图像、声音参考和逐块输入的文本指令联合生成语音与视频的实时交互式数字人模型。模型将双向 MiniMax-H3 改造为因果自回归架构，使用两阶段教师强制训练学习连续生成，再通过因果 ODE 蒸馏实现每块四步采样，并用长序列上的窗口化 PDMD 训练缓解自回归误差累积。模型支持音色控制、对话、身体动作、物体交互和生成中的场景…
- **精读笔记**：[打开笔记](../notes/2026-12-30/2612.45409-yimu-direct-your-avatar-in-real-time-with-versat.md)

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

### 4. [Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](http://arxiv.org/abs/2612.44398v1)

- **评分**：72/100
- **作者**：Genmo Team
- **方向**：World Models
- **一句话**：World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consiste…

### 5. [Classifying Heads by Stability over Long Rollouts: Training-Free Sparse Attention for Autoregressive Video Diffusion](http://arxiv.org/abs/2612.46189v1)

- **评分**：66/100
- **作者**：Yihan Guo, Xin Liu, Yanqing Zhu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Sparse attention can accelerate autoregressive (AR) video diffusion.

### 6. [Hi-AM: Efficient World-Action Modeling for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.44425v1)

- **评分**：57/100
- **作者**：Zhaowei Lu, Ziluo Ding, Xin Deng et al.
- **方向**：World Models
- **一句话**：World--action models (WAMs) guide robot control by jointly predicting visual dynamics and actions, but their large video-generation backbones limit real-time onboard deployment, a…

### 7. [Towards Open-World Video World Models: A Benchmark for Scene and Object Consistency and Training-Free 3D Guidance](http://arxiv.org/abs/2612.45474v1)

- **评分**：57/100
- **作者**：Amol Harsh, Jean Lahoud, Rao Muhammad Anwer et al.
- **方向**：World Models
- **一句话**：Video world models are increasingly explored as simulators for robotics, autonomous driving, and content creation.
