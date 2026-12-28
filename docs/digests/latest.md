# Generation Research Daily Digest

> 生成时间：2026-12-28T21:43:49+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](http://arxiv.org/abs/2612.40652v1)

- **评分**：74/100
- **作者**：Jipu Li, Shan Tian, Marco Diana et al.
- **方向**：World Models
- **一句话**：论文提出DIWM，用于在自动驾驶闭环仿真中生成具有持续驾驶风格差异的多智能体反事实交通世界。模型通过共享场景编码、事实/反事实成对递归分支、普通运动与干预响应双路径网络、风格调制控制分解以及受运动学约束的执行器，建模局部干预引发的多跳交互传播，并保持无干预时的事实一致性。基于Waymo数据的实验表明，DIWM在轨迹预测、真实行为分布、交互传播、物理可行性和…
- **精读笔记**：[打开笔记](../notes/2026-12-28/2612.40652-inferring-counterfactual-traffic-worlds-under-he.md)

### 2. [StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](http://arxiv.org/abs/2612.39090v1)

- **评分**：74/100
- **作者**：Yanzuo Lu, Tian Ye, Yitong Li et al.
- **方向**：World Models
- **一句话**：论文提出 StreamRender-H3，将确定性的代码游戏引擎与流式视频扩散渲染器分离：前者负责地图、物理、碰撞、相机和玩家输入，后者仅根据逐帧扁平语义地图、初始参考图像和固定文本提示生成逼真视频。系统使用带 sink 和历史缓存的双向滑动窗口、Resampling Forcing、三分支结构引导拟合以及流式 DMD，将每个视频块的生成压缩到两步去噪。作…
- **精读笔记**：[打开笔记](../notes/2026-12-28/2612.39090-streamrender-h3-interactive-coding-worlds-with-r.md)

### 3. [ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation](http://arxiv.org/abs/2612.25882v2)

- **评分**：73/100
- **作者**：Wenchuan Wang, Shaojin Wu, Mengqi Huang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：论文研究因果流式视频生成中的在线主体替换问题：用户在视频生成过程中提供新的参考图像，系统需要更换主体，同时保持原场景和运动连续性。作者发现，缓存历史中只有与旧主体相关的令牌会阻碍切换，场景上下文令牌则应保留。ReCast 冻结因果生成骨干，通过少步条件对齐和参考条件分布匹配蒸馏适配参考分支，再利用角色记忆从参考注意力中定位主体，并通过记忆引导的历史路由屏蔽…
- **精读笔记**：[打开笔记](../notes/2026-12-28/2612.25882-recast-customizing-and-recasting-subjects-on-the.md)

## 快速浏览

### 1. [World2Code: Rethinking the Role of Video Diffusion in Code World Models](http://arxiv.org/abs/2612.41084v1)

- **评分**：73/100
- **作者**：Xuechen Wang, Yangguang Zhang, Yanming Yang et al.
- **方向**：Video Generation, World Models
- **一句话**：Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency.

### 2. [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](http://arxiv.org/abs/2612.40796v1)

- **评分**：72/100
- **作者**：Zikang Zhou, Chantong Wang, Hongxin Chen et al.
- **方向**：World Models
- **一句话**：While multimodal large language models (MLLMs) have unlocked scaling in the digital world, the path toward physical intelligence remains fragmented across vision-language-action m…

### 3. [Everett: Exact and Efficient State Restoration for Autoregressive World Models](http://arxiv.org/abs/2612.40198v1)

- **评分**：70/100
- **作者**：Jinyuan Zhang, Shan Yu, Xiukun Huang et al.
- **方向**：World Models
- **一句话**：Generative video models are rapidly evolving towards world models that serve as learned simulators for self-driving, robotics, and gameplay.

### 4. [SolarWM-Lite: Less Is More for Interactive World Models](http://arxiv.org/abs/2612.39765v1)

- **评分**：64/100
- **作者**：Junchao Huang, Shengju Qian, Zixin Zhang et al.
- **方向**：World Models
- **一句话**：Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional tr…

### 5. [JASPER: Joint Action-State Prediction with Embedding Regularization](http://arxiv.org/abs/2612.40588v1)

- **评分**：64/100
- **作者**：Akash Karnatak, Abhishek Parmar, Anurag Maurya
- **方向**：World Models
- **一句话**：World-action models (WAMs) mostly use future prediction as a training signal and report limited benefit from imagining the future at test time.

### 6. [WorldVerse: Any Views To Compose, One World To Traverse](http://arxiv.org/abs/2612.39578v1)

- **评分**：64/100
- **作者**：Yuxue Yang, Chenjie Cao, Yisu Zhang et al.
- **方向**：World Models
- **一句话**：Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes.

### 7. [Applications of world models in autonomous driving](http://arxiv.org/abs/2612.40879v1)

- **评分**：64/100
- **作者**：Zhengxian Chen, Pengyi Xiao, Boqi Li et al.
- **方向**：World Models
- **一句话**：World models for autonomous driving predict how traffic scenes evolve and are increasingly used for data generation, representation learning, simulation and planning.
