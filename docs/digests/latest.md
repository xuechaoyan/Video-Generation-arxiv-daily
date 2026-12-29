# Generation Research Daily Digest

> 生成时间：2026-12-29T05:01:07+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [SpecAhead: Lookahead Scheduling and Speculative Decoding for Fast Autoregressive Video Diffusion](http://arxiv.org/abs/2612.41851v1)

- **评分**：76/100
- **作者**：Ruiqiang Zhang, Zhenxin Zhu, Zhijian Huang et al.
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：论文提出 SpecAhead，用小型草稿模型预测未来视频帧，同时让冻结的大型目标模型负责锚点去噪和所有帧的提交，从而确保 KV 缓存始终由目标模型写入。方法包括在锚点第一次去噪后依据难度和位置先验决定草稿长度的前瞻调度、利用目标模型中间特征进行锁步推测解码，以及针对锁步信息结构的轨迹蒸馏。基于 14B 目标模型和 1.3B 草稿模型的实验表明，草稿比例提高…
- **精读笔记**：[打开笔记](../notes/2026-12-29/2612.41851-specahead-lookahead-scheduling-and-speculative-d.md)

### 2. [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](http://arxiv.org/abs/2612.35525v2)

- **评分**：76/100
- **作者**：Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.
- **方向**：Video Generation
- **一句话**：论文研究因果视频世界模型在低比特量化后出现的长时域视觉退化问题。作者发现，误差主要通过KV缓存的构建和后续跨块注意力读取持续传播；传统局部重建或均匀低秩补偿无法区分不同缓存通道对未来生成的影响。TRACER在量化模型自身的滚动轨迹上计算因果注意力敏感度，使用输入统计和敏感度加权的闭式岭回归与低秩SVD，对K/V投影进行后量化校准，并通过多轮轨迹回忆适应分布…
- **精读笔记**：[打开笔记](../notes/2026-12-29/2612.35525-tracer-temporal-response-aware-calibration-for-e.md)

### 3. [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](http://arxiv.org/abs/2612.40652v1)

- **评分**：74/100
- **作者**：Jipu Li, Shan Tian, Marco Diana et al.
- **方向**：World Models
- **一句话**：论文提出DIWM，用于在自动驾驶闭环仿真中生成具有持续驾驶风格差异的多智能体反事实交通世界。模型从相同历史状态并行演化事实分支和反事实分支，通过普通运动与干预响应双路径网络、成对响应残差、风格调制和递归状态反馈，建模局部干预引发的多跳交互传播；随后利用运动学约束执行器保证轨迹物理可行，并通过3D高斯渲染和NeoVerse视频扩散生成几何一致的反事实视频。在…
- **精读笔记**：[打开笔记](../notes/2026-12-29/2612.40652-inferring-counterfactual-traffic-worlds-under-he.md)

## 快速浏览

### 1. [SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation](http://arxiv.org/abs/2612.42023v1)

- **评分**：74/100
- **作者**：Jia Li, Xiaomeng Fu
- **方向**：Autoregressive and Streaming Video
- **一句话**：Interactive autoregressive video generation requires balancing prompt responsiveness with temporal consistency.

### 2. [World2Code: Rethinking the Role of Video Diffusion in Code World Models](http://arxiv.org/abs/2612.41084v1)

- **评分**：73/100
- **作者**：Xuechen Wang, Yangguang Zhang, Yanming Yang et al.
- **方向**：Video Generation, World Models
- **一句话**：Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency.

### 3. [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](http://arxiv.org/abs/2612.40796v2)

- **评分**：72/100
- **作者**：Zikang Zhou, Chantong Wang, Hongxin Chen et al.
- **方向**：World Models
- **一句话**：While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action m…

### 4. [JASPER: Joint Action-State Prediction with Embedding Regularization](http://arxiv.org/abs/2612.40588v1)

- **评分**：64/100
- **作者**：Akash Karnatak, Abhishek Parmar, Anurag Maurya
- **方向**：World Models
- **一句话**：World-action models (WAMs) mostly use future prediction as a training signal and report limited benefit from imagining the future at test time.

### 5. [Applications of world models in autonomous driving](http://arxiv.org/abs/2612.40879v1)

- **评分**：64/100
- **作者**：Zhengxian Chen, Pengyi Xiao, Boqi Li et al.
- **方向**：World Models
- **一句话**：World models for autonomous driving predict how traffic scenes evolve and are increasingly used for data generation, representation learning, simulation and planning.

### 6. [PhyStory Technical Report: Persistent Chronological Memory and Real-Time Egocentric World Modeling](http://arxiv.org/abs/2612.42818v1)

- **评分**：61/100
- **作者**：Yijie Xu, Sicheng Hu, Hongyang Cheng et al.
- **方向**：World Models
- **一句话**：Hands change the world; cameras only look at it.

### 7. [Motion World Models for Robot Control](http://arxiv.org/abs/2612.41448v1)

- **评分**：60/100
- **作者**：Xiang Li, Yichi Zhang, Kanchana Ranasinghe et al.
- **方向**：Video Generation, World Models
- **一句话**：We introduce Motion World Models (MWMs), a framework for language-conditioned robot control that jointly predicts future RGB frames, dense pixel motion, and relative depth with RG…
