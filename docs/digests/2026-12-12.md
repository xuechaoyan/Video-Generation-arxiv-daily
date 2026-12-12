# Generation Research Daily Digest

> 生成时间：2026-12-12T04:36:40+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](http://arxiv.org/abs/2612.17071v1)

- **评分**：76/100
- **作者**：Tianyi Yang, Chenjin Wang, Zexuan Wen et al.
- **方向**：World Models
- **一句话**：论文提出DriveVerse，一个面向自动驾驶生成、仿真与评估的智能体驱动世界模型。系统将视觉语言模型子智能体、可执行交通状态、在线对抗性参与者控制和可控多视角视频生成器整合在共享框架中，通过内部闭环交互循环根据自车行为动态更新交通状态并生成视觉观测，再通过外部迭代循环利用参考策略、被测策略的成对结果和经验记忆改进场景。作者基于90个Waymo场景构建了包…
- **精读笔记**：[打开笔记](../notes/2026-12-12/2612.17071-driveverse-agentic-driving-world-modeling-for-ge.md)

### 2. [Real-Time VLAs with World Model Foresight](http://arxiv.org/abs/2612.17132v1)

- **评分**：74/100
- **作者**：Kangye Ji, Lei Bai, Huanan Liu et al.
- **方向**：World Models
- **一句话**：论文针对异步VLA中视觉观测滞后于机器人实际执行时刻的问题，提出WM4VLA。该方法在VLA推理前，利用已提交动作和当前观测预测下一动作块开始执行时的RGB图像，再据此生成动作。其核心是支持不同预测时域的时间范围条件世界模型，以及结合无引导推理、DMD2蒸馏、轻量VAE、全图编译和选择性编码/解码的端到端加速流程。在RTX 4090上，图像到图像延迟由4.…
- **精读笔记**：[打开笔记](../notes/2026-12-12/2612.17132-real-time-vlas-with-world-model-foresight.md)

## 快速浏览

### 1. [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](http://arxiv.org/abs/2612.17181v1)

- **评分**：65/100
- **作者**：Junwei He, Hongbo Ma, Qinfeng Xiao et al.
- **方向**：World Models
- **一句话**：Modern 3D generative models produce realistic meshes, radiance fields, and Gaussian splats, but these outputs lack explicit structure for editing, simulation, and manufacturing.

### 2. [Boosting Driving World Models with LiDAR Supervision](http://arxiv.org/abs/2612.17126v1)

- **评分**：64/100
- **作者**：Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet et al.
- **方向**：World Models
- **一句话**：Driving world models have made significant progress in generating realistic future frames conditioned on ego vehicle actions.

### 3. [DONK: Multiplayer World Models with Generative World State](http://arxiv.org/abs/2612.17162v1)

- **评分**：63/100
- **作者**：Guian Fang, Dongyue Lu, Shengju Qian et al.
- **方向**：World Models
- **一句话**：Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions.

### 4. [Improving Hybrid Attention for Efficient Autoregressive Video Generation](http://arxiv.org/abs/2612.13428v1)

- **评分**：62/100
- **作者**：Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Hybrid attention bounds the growing key-value cache in autoregressive video generation, yet adapting pretrained models without training from scratch hinges on two challenges: (\te…

### 5. [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](http://arxiv.org/abs/2612.13701v1)

- **评分**：61/100
- **作者**：Byungjun Kim, Hyunsoo Cha, Shengze Wang et al.
- **方向**：World Models
- **一句话**：When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later.

### 6. [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](http://arxiv.org/abs/2612.16990v1)

- **评分**：61/100
- **作者**：Jiaxing Yu, Dongyang Ren, Yishuo Xu et al.
- **方向**：World Models
- **一句话**：Video world models predict future states through video generation conditioned on scene history and interactive controls.Maintaining spatial consistency remains challenging over lo…

### 7. [SuBitKV: Sub-Bit KV Cache Compression for Autoregressive Video Generation](http://arxiv.org/abs/2612.15740v1)

- **评分**：61/100
- **作者**：Bowen Lin, Zhenghui Guo, Fanjiang Ye et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Autoregressive video generation relies on a growing key-value (KV) cache to retain information from previous frames, which raises a memory challenge as video length increases.

### 8. [RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](http://arxiv.org/abs/2612.15158v1)

- **评分**：61/100
- **作者**：Taiquan Chen, Chunshi Wang, Yawei Luo
- **方向**：Autoregressive and Streaming Video
- **一句话**：Autoregressive video diffusion enables continuous generation with a fixed-size key-value (KV) cache, yet long rollouts still suffer from identity drift and quality degradation.
