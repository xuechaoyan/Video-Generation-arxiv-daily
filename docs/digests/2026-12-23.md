# Generation Research Daily Digest

> 生成时间：2026-12-23T18:16:39+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](http://arxiv.org/abs/2612.35525v1)

- **评分**：79/100
- **作者**：Yufeng Yuan, Shuaiting Li, Jiahao Wang et al.
- **方向**：Video Generation, World Models
- **一句话**：论文研究因果世界模型在低比特量化后进行长时域视频生成时出现的质量持续下降问题。作者发现，误差主要通过K/V投影和KV缓存跨视频块传播，并在后续去噪步骤及连续潜变量rollout中累积。TRACER利用未来因果注意力对缓存通道的敏感度，识别对后续生成最重要的误差方向，再结合量化模型自身生成的轨迹、全精度投影目标和输入统计量，以闭式岭回归及加权SVD拟合固定秩…
- **精读笔记**：[打开笔记](../notes/2026-12-23/2612.35525-tracer-temporal-response-aware-calibration-for-e.md)

### 2. [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](http://arxiv.org/abs/2612.35449v1)

- **评分**：78/100
- **作者**：Sharpa,  :, Shuai Chen et al.
- **方向**：World Models
- **一句话**：Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

## 快速浏览

### 1. [TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](http://arxiv.org/abs/2611.39940v2)

- **评分**：68/100
- **作者**：Ziyi Yang, Yi-Hua Huang, Chirui Chang et al.
- **方向**：Efficient Video Diffusion
- **一句话**：论文研究少步视频扩散蒸馏在持续训练中的运动坍缩问题：DMD虽然能提升帧级细节，但训练延长后可能产生近乎静止、时间不连续或不合理交互的视频。作者发现教师模型较可靠地保留视频潜变量的粗粒度时间均值，却会收缩时间偏差，因此将潜变量分解为时间均值子空间和零均值偏差子空间。TSD在均值子空间使用身份锚点进行教师监督，在偏差子空间使用学生自身统计量的运动下限、速度下限…

### 2. [PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](http://arxiv.org/abs/2612.37657v1)

- **评分**：65/100
- **作者**：Di Wu, Xiaohui Wang, Rongtian Shen et al.
- **方向**：World Models
- **一句话**：Real-time robotic manipulation requires rapid action updates, yet the inference latency of vision-language-action (VLA) policies and world-action models (WAMs) constrains closed-l…

### 3. [CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](http://arxiv.org/abs/2612.36925v1)

- **评分**：63/100
- **作者**：Feiyang Fu, Jianrong Zhang, Hehe Fan
- **方向**：World Models
- **一句话**：World-Action Models (WAMs) integrate world prediction with action generation, but iterative sampling increases inference latency during closed-loop control.

### 4. [RGBMimic: Direct Humanoid Control from Monocular RGB Video](http://arxiv.org/abs/2612.37182v1)

- **评分**：63/100
- **作者**：Zejian Kang, Xiangbo Wang, Xiangru Huang
- **方向**：World Models
- **一句话**：A single camera could let a performer control a remote humanoid without wearing a motion capture suit.

### 5. [Mira-Action: Canonical Visual Action Maps for Robotic World Models](http://arxiv.org/abs/2612.36781v1)

- **评分**：62/100
- **作者**：Zeyuan He, Tianjia Liu, Yang-Tian Sun et al.
- **方向**：Video Generation, World Models
- **一句话**：Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual…

### 6. [W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory](http://arxiv.org/abs/2612.35621v1)

- **评分**：60/100
- **作者**：Bonan Ding, Abdelrahman M. Shaker, Mubarak Shah et al.
- **方向**：World Models
- **一句话**：Video world models can generate realistic short sequences.

### 7. [VoxWM: A Self-Evolving Voxel World Model](http://arxiv.org/abs/2612.37697v1)

- **评分**：60/100
- **作者**：Xingjian Tian, Zhehan Tan, Hongyi Chen et al.
- **方向**：World Models
- **一句话**：Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D…

### 8. [Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models](http://arxiv.org/abs/2612.37707v1)

- **评分**：59/100
- **作者**：Yansong Zhu, Shaohao Rui, Xiaofeng Mao et al.
- **方向**：World Models
- **一句话**：Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of v…
