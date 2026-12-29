# Generation Research Daily Digest

> 生成时间：2026-12-29T19:16:01+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [ReCollage: Self-Supervised Token Collages as Memory for Controllable Video Generation](http://arxiv.org/abs/2612.43692v1)

- **评分**：80/100
- **作者**：Wenqi Ouyang, Yifan Zhou, Yuxi Wang et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：ReCollage 面向长视频生成中的有限上下文和长期一致性问题，学习将历史视频压缩为少量带有原始时空位置的 VAE token。其上下文编码器利用可学习查询产生 token 拼贴，并通过 collage-and-scatter 机制将选择结果映射回原始视频网格，再借助视频扩散模型的自监督重建损失学习内容自适应的 token 选择。训练完成后，冻结的选择器…
- **精读笔记**：[打开笔记](../notes/2026-12-29/2612.43692-recollage-self-supervised-token-collages-as-memo.md)

### 2. [Relay Forcing: Real-Time Streaming Video Generation at 1.58 NFE](http://arxiv.org/abs/2612.43772v1)

- **评分**：79/100
- **作者**：Yanzuo Lu, Ronglai Zuo, Shuiyang Mao et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：论文提出Relay Forcing，用于实时流式视频生成和交互式世界模型。方法先在与学生模型相同的流式窗口机制下训练中继教师，通过双向中继延续和自历史重演缓解教师—学生结构不匹配与曝光偏差；随后利用非线性轨迹头，在一次中继DiT计算中展开8个ODE步，并通过DMD及后期步GAN监督实现1.58 NFE生成。基于Wan2.2-TI2V-5B和LTX-2.3-…
- **精读笔记**：[打开笔记](../notes/2026-12-29/2612.43772-relay-forcing-real-time-streaming-video-generati.md)

### 3. [SpectralMemory: Frequency-Aware Cache Control for Interactive Autoregressive Video Generation](http://arxiv.org/abs/2612.42023v1)

- **评分**：74/100
- **作者**：Jia Li, Xiaomeng Fu
- **方向**：Autoregressive and Streaming Video
- **一句话**：论文研究交互式自回归视频生成中的提示词切换问题，指出持久 sink 记忆偏向保留低频的全局场景结构，近期记忆偏向保留高频的局部细节，而运动增强时模型更依赖当前块。基于此，SpectralMemory 对不同缓存来源施加非对称的频域调制：衰减 sink 中的高频信息以抑制旧场景细节，衰减切换前短期记忆中的低频信息以减弱旧布局影响，同时通过 CLIP 提示词语…
- **精读笔记**：[打开笔记](../notes/2026-12-29/2612.42023-spectralmemory-frequency-aware-cache-control-for.md)

## 快速浏览

### 1. [Mochi 2: Scaling Next-Frame Prediction for Generalist Robot Intelligence](http://arxiv.org/abs/2612.44398v1)

- **评分**：72/100
- **作者**：Genmo Team
- **方向**：World Models
- **一句话**：World models promise scalable robot learning by predicting how actions change the physical world, but frontier video generators distort unfamiliar robot embodiments, lose consiste…

### 2. [PhyStory Technical Report: Persistent Chronological Memory and Real-Time Egocentric World Modeling](http://arxiv.org/abs/2612.42818v1)

- **评分**：61/100
- **作者**：Yijie Xu, Sicheng Hu, Hongyang Cheng et al.
- **方向**：World Models
- **一句话**：Hands change the world; cameras only look at it.

### 3. [DSSF: Robust Latent State Construction for JEPA-Based Visual Planning](http://arxiv.org/abs/2612.42044v1)

- **评分**：57/100
- **作者**：Hongda Zhang, Yi Liu, Siao Liu et al.
- **方向**：World Models
- **一句话**：Latent world models based on the Joint-Embedding Predictive Architecture provide an efficient approach to dynamics modeling for visual planning by predicting future representation…

### 4. [Hi-AM: Efficient World-Action Modeling for Humanoid Loco-Manipulation](http://arxiv.org/abs/2612.44425v1)

- **评分**：57/100
- **作者**：Zhaowei Lu, Ziluo Ding, Xin Deng et al.
- **方向**：World Models
- **一句话**：World--action models (WAMs) guide robot control by jointly predicting visual dynamics and actions, but their large video-generation backbones limit real-time onboard deployment, a…

### 5. [Causality Lives Between Steps: What Autoregressive Video Diffusion Needs from Its Past](http://arxiv.org/abs/2612.41961v1)

- **评分**：57/100
- **作者**：Zekun Zhang, Yixiang Cai, Zhenyi Deng et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：Autoregressive video diffusion models typically require each video chunk to be fully denoised before generating the next, limiting their efficiency in real-time applications.

### 6. [ProxyAnything: Scalable Video-to-Proxy Synthesis for Code World Models](http://arxiv.org/abs/2612.42000v1)

- **评分**：51/100
- **作者**：Puyi Wang, Jihai Zhang, Guanjie Chen et al.
- **方向**：World Models
- **一句话**：Code World Models use executable 3D programs to control video generation, but training their neural renderers requires large collections of videos paired with simplified rendering…

### 7. [AeroEVA: Unified World Modeling and VLM Policy Learning for Embodied Aerial Search](http://arxiv.org/abs/2612.44292v1)

- **评分**：50/100
- **作者**：Tianyi Gao, Danielle Beaulieu, Chih-Chuan Hsu et al.
- **方向**：World Models
- **一句话**：Efficient aerial search for human-specified goals requires anticipating what each move will reveal.
