# Generation Research Daily Digest

> 生成时间：2026-12-21T20:28:48+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [Solis: Streaming Unified World Models for Robotic Interaction](http://arxiv.org/abs/2612.30630v1)

- **评分**：78/100
- **作者**：Chenming Zhang, Wenzhao Zheng, Ruiqi Song et al.
- **方向**：World Models
- **一句话**：论文提出 Solis，一个基于单一视频扩散 Transformer 的流式统一世界模型，将未来观测、机器人动作和任务进展价值表示为同一条多模态轨迹。通过条件掩码，模型可执行动作条件的世界建模、价值条件的策略生成以及固定视觉—动作轨迹的进度评估。时间块因果注意力保证未来分块按时间因果依赖，分块独立噪声训练和滚动扩散则允许保留部分去噪的未来轨迹，并在每次新观测…
- **精读笔记**：[打开笔记](../notes/2026-12-21/2612.30630-solis-streaming-unified-world-models-for-robotic.md)

### 2. [ForceWorld: A Force World Simulator with Visual and Force Feedback](http://arxiv.org/abs/2612.30334v1)

- **评分**：73/100
- **作者**：Yefei Chen, Yaxuan Li, Zhongyi Zhou et al.
- **方向**：World Models
- **一句话**：ForceWorld 面向接触丰富的双臂机器人操作，利用预训练 Wan 视频扩散 Transformer，联合预测多视角 RGB 视频和由电机电流估计得到的双臂外部关节力矩。模型通过共享视频—力 token 注意力、时间附加残差嵌入 TARE、动作调制路径 AMP，以及强调高负载阶段的 PACE 损失，增强了对接触动态和动作依赖的建模。在四项任务上，模型改…
- **精读笔记**：[打开笔记](../notes/2026-12-21/2612.30334-forceworld-a-force-world-simulator-with-visual-a.md)

### 3. [CueKernel: Ahead-of-Time Scheduling for Real-Time Action-Conditioned World Models](http://arxiv.org/abs/2612.30404v1)

- **评分**：72/100
- **作者**：Yangming Zhang, Jian Xu, Miao Yin
- **方向**：World Models
- **一句话**：论文研究因果动作条件视频世界模型的实时推理问题。由于每次去噪只生成少量新帧，算子并行度低且边界等待严重；同时，滚动过程中的张量形状和依赖关系通常可以提前确定并重复使用。CueKernel 通过持久化 GPU 超级内核，在算子级别重写任务图，将归一化和帧条件计算融合或延后，并针对不同 SM 配额静态划分注意力、构建完整前向过程的工作队列。系统通过队列重放预测…
- **精读笔记**：[打开笔记](../notes/2026-12-21/2612.30404-cuekernel-ahead-of-time-scheduling-for-real-time.md)

## 快速浏览

### 1. [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](http://arxiv.org/abs/2612.29238v1)

- **评分**：72/100
- **作者**：Juanxi Tian, Jiadong Hou, Xin Lin et al.
- **方向**：Video Generation, World Models
- **一句话**：World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera…

### 2. [SkipDreaming: Renderless Closed-Loop Training for End-to-End Driving](http://arxiv.org/abs/2612.29704v1)

- **评分**：70/100
- **作者**：Edoardo Palladin, Parker Ewen, Dmitriy Rivkin et al.
- **方向**：World Models
- **一句话**：End-to-end (E2E) autonomous driving models map raw sensor observations directly to actions, reducing reliance on hand-designed interfaces between perception, prediction, and plann…

### 3. [LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models](http://arxiv.org/abs/2612.28941v1)

- **评分**：67/100
- **作者**：Meihao Fan, Yuanlong Larry Di, Hongyang Cheng et al.
- **方向**：World Models
- **一句话**：Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution.

### 4. [DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network](http://arxiv.org/abs/2612.29191v1)

- **评分**：65/100
- **作者**：Jai Bardhan, Elizaveta Isianova, Josef Sivic et al.
- **方向**：World Models
- **一句话**：Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video.

### 5. [PhyRes: Retargeting Humanoid Motion for the Controller, Not the Pose](http://arxiv.org/abs/2612.30626v1)

- **评分**：65/100
- **作者**：Keyu Ji
- **方向**：World Models
- **一句话**：A humanoid commanded into a perfectly balanced single-leg pose can still fall: the compliant whole-body controller that tracks the command never reaches it, but sags under gravity…

### 6. [DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies](http://arxiv.org/abs/2612.29367v1)

- **评分**：65/100
- **作者**：Shuhong Zheng, Sushant Veer, Thomas Tian et al.
- **方向**：World Models
- **一句话**：World models offer a scalable way to generate autonomous driving scenarios for policy training and evaluation.

### 7. [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](http://arxiv.org/abs/2612.29444v1)

- **评分**：61/100
- **作者**：Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker et al.
- **方向**：World Models
- **一句话**：Video world models require many expensive neural evaluations along their sampling trajectories.
