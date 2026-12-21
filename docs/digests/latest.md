# Generation Research Daily Digest

> 生成时间：2026-12-21T02:46:36+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](http://arxiv.org/abs/2612.28590v1)

- **评分**：80/100
- **作者**：Runjia Qian, Yunhan Zhou, Fan Wu et al.
- **方向**：World Models
- **一句话**：RoboForcing 提出一个统一的人体—机器人动作条件视频世界模型，通过相机几何和手部/夹爪关键点热图，将不同具身形态映射到共享的二维动作空间。模型采用 300 亿参数的 MoE 视频 DiT，在 7,227 小时、12 类数据源上训练。作者先训练双向模型和块因果教师，再通过一致性蒸馏与基于自身滚动生成的分布匹配蒸馏，得到每个视频块仅需 4 次去噪的流…
- **精读笔记**：[打开笔记](../notes/2026-12-21/2612.28590-roboforcing-streaming-action-conditioned-world-m.md)

### 2. [MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds](http://arxiv.org/abs/2612.27264v1)

- **评分**：77/100
- **作者**：Qi Zhu, Deyi Ji, Hanjie Xu et al.
- **方向**：World Models
- **一句话**：本文提出 MoWorld-1.5，将全景生成、几何与语义理解、闭环相机导航、轨迹条件视频补全以及三维高斯重建整合为一个面向重建的世界模型。系统先从单张图像生成全景并建立粗粒度三维点云先验，再通过 MoLM 理解场景和目标、由 MoNav 进行在线闭环轨迹规划，利用几何锚定的 MoWorld 补全未观测区域，最后通过非刚性 ICP 和 3DGS 构建可导航、…
- **精读笔记**：[打开笔记](../notes/2026-12-21/2612.27264-moworld-1-5-a-reconstruction-native-world-model.md)

### 3. [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](http://arxiv.org/abs/2612.29238v1)

- **评分**：72/100
- **作者**：Juanxi Tian, Jiadong Hou, Xin Lin et al.
- **方向**：Video Generation, World Models
- **一句话**：论文提出WorldAtlas统一基准，将视频生成、相机条件生成、显式3D/4D生成和交互式视频世界模型置于共同的下一状态评测协议下。基准包含5,000个图像条件世界规范、960个长时域记忆输入和4,961个评测方参考视频，通过视频输出统一评估生成质量、时空一致性、物理合理性、可控性及长时域记忆。作者对多类自动指标进行区分能力、鲁棒性、冗余性和人类一致性验证…
- **精读笔记**：[打开笔记](../notes/2026-12-21/2612.29238-worldatlas-a-unified-large-scale-benchmark-for-w.md)

## 快速浏览

### 1. [SkipDreaming: Renderless Closed-Loop Training for End-to-End Driving](http://arxiv.org/abs/2612.29704v1)

- **评分**：70/100
- **作者**：Edoardo Palladin, Parker Ewen, Dmitriy Rivkin et al.
- **方向**：World Models
- **一句话**：End-to-end (E2E) autonomous driving models map raw sensor observations directly to actions, reducing reliance on hand-designed interfaces between perception, prediction, and plann…

### 2. [LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models](http://arxiv.org/abs/2612.28941v1)

- **评分**：67/100
- **作者**：Meihao Fan, Yuanlong Larry Di, Hongyang Cheng et al.
- **方向**：World Models
- **一句话**：Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution.

### 3. [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](http://arxiv.org/abs/2612.29191v1)

- **评分**：65/100
- **作者**：Jai Bardhan, Elizaveta Isianova, Josef Sivic et al.
- **方向**：World Models
- **一句话**：Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video.

### 4. [DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies](http://arxiv.org/abs/2612.29367v1)

- **评分**：65/100
- **作者**：Shuhong Zheng, Sushant Veer, Thomas Tian et al.
- **方向**：World Models
- **一句话**：World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation.

### 5. [Control-Aware Tokenization for Video World Models of Physical Interaction](http://arxiv.org/abs/2612.28335v1)

- **评分**：62/100
- **作者**：Haotian Xue, Lama Moukheiber, Yongxin Chen
- **方向**：World Models
- **一句话**：Latent video world models typically rely on a frozen image autoencoder pretrained solely for per-frame pixel reconstruction.

### 6. [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](http://arxiv.org/abs/2612.29444v1)

- **评分**：61/100
- **作者**：Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker et al.
- **方向**：World Models
- **一句话**：Video world models require many expensive neural evaluations along their sampling trajectories.

### 7. [SpikeWAM: Spiking World-Action Model for Efficient Closed-Loop Planning](http://arxiv.org/abs/2612.28804v1)

- **评分**：59/100
- **作者**：Zinan Liu, Zhaolin Men, Chengbo Yan et al.
- **方向**：World Models
- **一句话**：World-action models (WAMs) enable robots to anticipate action outcomes but typically process closed-loop feedback in independent steps.
