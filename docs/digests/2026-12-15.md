# Generation Research Daily Digest

> 生成时间：2026-12-15T08:58:40+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](http://arxiv.org/abs/2612.18615v1)

- **评分**：78/100
- **作者**：Xiaoxi Liang, Yishan Huang, Jiasheng Zhang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Autoregressive (AR) video generation, with its streaming and interactive nature, has become a key building block for world models, game engines, and virtual companions, but suffer…
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

### 2. [Spatially-Grounded Long Video Generation with Self Geometry Forcing](http://arxiv.org/abs/2612.21014v1)

- **评分**：76/100
- **作者**：Chenguo Lin, Panwang Pan, Bowen Xue et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出JAG，用于动态相机控制下的长视频因果扩散生成。模型通过外观与几何双分支架构，从同一噪声潜变量中联合预测视频内容、深度和相机信息；通过滑动窗口、首片段frame sink及重分配RoPE支持固定上下文中的流式生成。进一步提出Self Geometry Forcing，将自预测的三维结构构建为持久空间记忆，并利用视角遵循和跨视角一致性奖励进行几何感知…
- **精读笔记**：[打开笔记](../notes/2026-12-15/2612.21014-spatially-grounded-long-video-generation-with-se.md)

### 3. [Real-Time VLAs with World Model Foresight](http://arxiv.org/abs/2612.17132v2)

- **评分**：74/100
- **作者**：Kangye Ji, Lei Bai, Huanan Liu et al.
- **方向**：World Models
- **一句话**：论文提出WM4VLA，通过世界模型预测机器人执行下一个动作块时将看到的未来RGB观测，解决异步VLA因视觉信息过时而产生的观测—执行错位问题。该方法采用执行对齐的串行调度，以已提交动作和预测时域为条件，直接跳跃预测目标时刻观测，并结合无引导推理、DMD2蒸馏、轻量VAE、静态图编译、仅源图编码和选择性解码，将世界模型延迟从4.18秒降至31.3毫秒。WM4…
- **精读笔记**：[打开笔记](../notes/2026-12-15/2612.17132-real-time-vlas-with-world-model-foresight.md)

## 快速浏览

### 1. [ReGen: Agentic Video World Modeling with Synergized Reasoning and Generation](http://arxiv.org/abs/2612.21024v1)

- **评分**：72/100
- **作者**：Chenguo Lin, Yu Tang, Weiqiao Zheng et al.
- **方向**：World Models
- **一句话**：Video world models aim to simulate environmental dynamics under interaction.

### 2. [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](http://arxiv.org/abs/2612.22924v1)

- **评分**：67/100
- **作者**：Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes.

### 3. [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](http://arxiv.org/abs/2612.17181v2)

- **评分**：65/100
- **作者**：Junwei He, Hongbo Ma, Qinfeng Xiao et al.
- **方向**：World Models
- **一句话**：Modern 3D generative models produce realistic meshes, radiance fields, and Gaussian splats, yet many such outputs do not directly expose construction history or parameter dependen…

### 4. [JoLI: Boosting Driving World Models with LiDAR Supervision](http://arxiv.org/abs/2612.17126v2)

- **评分**：64/100
- **作者**：Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet et al.
- **方向**：World Models
- **一句话**：Driving world models have made significant progress in generating realistic future frames conditioned on ego vehicle actions.

### 5. [DONK: Multiplayer World Models with Generative World State](http://arxiv.org/abs/2612.17162v1)

- **评分**：63/100
- **作者**：Guian Fang, Dongyue Lu, Shengju Qian et al.
- **方向**：World Models
- **一句话**：Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions.

### 6. [Drift-JEPA: Drift-Aware Joint-Embedding Predictive World Models for Long-Horizon Visual Planning](http://arxiv.org/abs/2612.22331v1)

- **评分**：62/100
- **作者**：Menghao Yin, Jiaju Yin, Ke Zhang et al.
- **方向**：World Models
- **一句话**：Action-conditioned latent world models enable visual planning without pixel reconstruction, but their long-horizon predictions suffer from a mismatch between training and autoregr…

### 7. [Hot-Swapping On-Screen Content in Streaming Video Generation](http://arxiv.org/abs/2612.21682v1)

- **评分**：61/100
- **作者**：Hengyuan Cao, Mingyu Qi, Mingxuan Liu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Streaming video generation promises interactive applications such as swapping a game character or changing the scene, which require abrupt prompt switches that replace on-screen c…
