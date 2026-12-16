# Generation Research Daily Digest

> 生成时间：2026-12-16T05:17:05+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation](http://arxiv.org/abs/2612.23210v1)

- **评分**：74/100
- **作者**：Penglin Li, Weihang Li, Wanli Ma et al.
- **方向**：World Models
- **一句话**：Predictive world models for robotic manipulation face a trade-off between computational cost and physical fidelity.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

## 快速浏览

### 1. [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](http://arxiv.org/abs/2612.22924v1)

- **评分**：67/100
- **作者**：Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出SURROUND，用少量无序透视图像、重建点云的全景渲染以及文本条件，微调预训练视频扩散模型，生成可沿任意6-DoF相机路径运动的360°视频。点云渲染负责几何与相机控制，输入图像前缀负责外观细节。作者还通过Self-Forcing和DMD将双向模型蒸馏为四步自回归模型，在固定大小缓存下以最高6.8 FPS流式生成长视频。实验表明，360°输出在稀…

### 2. [Predicting Semantic Latents for Robust and Efficient World-Action Models](http://arxiv.org/abs/2612.24777v1)

- **评分**：67/100
- **作者**：Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah et al.
- **方向**：Video Generation, World Models
- **一句话**：论文提出 SLAP，一种基于预训练视频扩散模型的世界动作模型。它将后训练目标从未来像素预测改为未来语义视觉潜变量预测，并联合生成机器人动作，以减少对光照、背景和外观等无关因素的敏感性。SLAP 通过单次前向传播预测语义潜变量，缓存视觉分支的键值供动作扩散反复使用，并从中间 Transformer 层读取特征，从而降低闭环控制延迟。在 LIBERO-Plus…

### 3. [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](http://arxiv.org/abs/2612.25011v1)

- **评分**：65/100
- **作者**：Roni Goldshmidt, Yossi Kindi, Hamish Scott et al.
- **方向**：World Models
- **一句话**：Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from…

### 4. [Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning](http://arxiv.org/abs/2612.22331v1)

- **评分**：62/100
- **作者**：Menghao Yin, Jiaju Yin, Ke Zhang et al.
- **方向**：World Models
- **一句话**：Action-conditioned latent world models enable visual planning without pixel reconstruction, but their long-horizon predictions suffer from a mismatch between training and autoregr…

### 5. [Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation](http://arxiv.org/abs/2612.23828v1)

- **评分**：59/100
- **作者**：Yajie Li, Bozhou Zhang, Chun Gu et al.
- **方向**：World Models
- **一句话**：World action models improve robot control by learning to predict future scenes alongside robot actions.

### 6. [World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](http://arxiv.org/abs/2612.24587v1)

- **评分**：58/100
- **作者**：Xilai Li, Lei Zhu
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Visual fusion seeks to recover a coherent physical scene from complementary sensors for dependable open-world perception.

### 7. [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](http://arxiv.org/abs/2612.22951v1)

- **评分**：58/100
- **作者**：Canyu Zhao, Xunzhi Xiang, Zhu Yu et al.
- **方向**：World Models
- **一句话**：We aim for a world that is not authored in advance but grows wherever the user goes.

### 8. [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](http://arxiv.org/abs/2612.24933v1)

- **评分**：57/100
- **作者**：Xinjiang Wang, Xia Chen, Zhihao Sun et al.
- **方向**：World Models
- **一句话**：Building generalist robots requires learning from diverse world experience beyond robot demonstrations.

### 9. [Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space](http://arxiv.org/abs/2612.23913v1)

- **评分**：55/100
- **作者**：Ziyu Shan, Xiao Ma, Gaoyuan Wu et al.
- **方向**：World Models
- **一句话**：World-action models (WAMs) couple future forecasting with robotic control, but their reliance on large video generators makes training costly and slows inference with iterative fu…
