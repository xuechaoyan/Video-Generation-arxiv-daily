# Generation Research Daily Digest

> 生成时间：2026-12-09T08:03:33+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [UniWAVE: Unifying World as Video for Embodied Intelligence](http://arxiv.org/abs/2612.11656v1)

- **评分**：76/100
- **作者**：Yikun Miao, Hongrui Yin, Zhiming Liu et al.
- **方向**：World Models
- **一句话**：UniWAVE 将 RGB 观测、机器人动作和点图统一表示为视频流，并利用共享的视频 VAE 与扩散 Transformer 进行联合建模。其核心是将双臂动作投影到机器人坐标系下三个固定正交平面，并将连续动作块压缩编码为动作帧，从而避免多视角生成、相机标定和额外动作专家。通过稀疏视觉记忆、结构化注意力和模态特定噪声分配，同一架构可执行策略生成、动作条件世界…
- **精读笔记**：[打开笔记](../notes/2026-12-09/2612.11656-uniwave-unifying-world-as-video-for-embodied-int.md)

### 2. [EdenLive: Real-Time Generative Rendering from Any Visual Reference](http://arxiv.org/abs/2612.11880v1)

- **评分**：72/100
- **作者**：Zehuan Huang, Tian-Xing Xu, Chunli Peng et al.
- **方向**：Video Generation
- **一句话**：We present EdenLive, a real-time generative video renderer for interactive applications in the Project Eden series.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

## 快速浏览

### 1. [RoboWorld100: Learning and Evaluating Robot World Models from Diverse Play](http://arxiv.org/abs/2612.11069v1)

- **评分**：70/100
- **作者**：Haowen Gong, Qiming Qiu, Mazeyu Ji et al.
- **方向**：World Models
- **一句话**：论文提出 RoboWorld100，一个面向动作条件机器人世界模型的数据集与评估框架，包含104个任务—平台设置、10类交互、9种采集平台和6类相机视角，结合真实与仿真环境中的人类任务相关探索数据。作者在视觉质量之外，引入基于逆动力学的动作一致性、基于进度模型的任务进度一致性，以及连续长时滚动稳定性评估。实验比较了多个世界模型，显示探索数据在相同训练预算下…

### 2. [ARMem: Autoregressive Latent Memory for Streaming Video Generation](http://arxiv.org/abs/2612.12341v1)

- **评分**：68/100
- **作者**：Ruoyu Wang, Qingdong He, Xu Peng et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：Long-horizon autoregressive (AR) video generation requires compact memory that preserves persistent information while adapting to evolving content.

### 3. [VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](http://arxiv.org/abs/2612.11319v1)

- **评分**：66/100
- **作者**：Yihan Su, Yuhao Quan, Xiaoyu Xiao et al.
- **方向**：World Models
- **一句话**：Recent video generation and world models can synthesize visually compelling futures, yet their ability to capture real-world physics remains unclear.

### 4. [Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](http://arxiv.org/abs/2612.11222v1)

- **评分**：65/100
- **作者**：Hyunwook Choi, Jungho Lee, Hyunsung Kim et al.
- **方向**：World Models
- **一句话**：For world models of real cities, grounding has so far covered only appearance, by conditioning video generation on street-view images.

### 5. [ActRefiner: Spatially Grounded Action Conditioning for Precise Action Following in World Models](http://arxiv.org/abs/2612.13170v1)

- **评分**：63/100
- **作者**：Changhao Ju, Donghai Hong, Yangbo Bian et al.
- **方向**：World Models
- **一句话**：World models learn real-world causal dynamics from action-conditioned videos.

### 6. [Improving Hybrid Attention for Efficient Autoregressive Video Generation](http://arxiv.org/abs/2612.13428v1)

- **评分**：62/100
- **作者**：Liuzhou Zhang, Disen Lan, Harold Haodong Chen et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Hybrid attention bounds the growing key-value cache in autoregressive video generation, yet adapting pretrained models without training from scratch hinges on two challenges: (\te…

### 7. [WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](http://arxiv.org/abs/2612.11702v1)

- **评分**：61/100
- **作者**：Chaofan Luo, Zihao Yang, Wangbo Yu et al.
- **方向**：World Models
- **一句话**：Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interac…

### 8. [Twin-in-the-Loop: Digital Twins as Persistent Shared State for Multi-Agent Video World Models](http://arxiv.org/abs/2612.13701v1)

- **评分**：61/100
- **作者**：Byungjun Kim, Hyunsoo Cha, Shengze Wang et al.
- **方向**：World Models
- **一句话**：When several people act in a shared virtual world, a change made by one must persist after it leaves view and appear to everyone who looks later.
