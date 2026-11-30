# Generation Research Daily Digest

> 生成时间：2026-11-30T04:35:51+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion](http://arxiv.org/abs/2611.35314v1)

- **评分**：80/100
- **作者**：Yingwei Song, Tony Zhu, Kelly Peng et al.
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：论文针对流式长视频扩散中的KV缓存注意力瓶颈，提出ZenAttention。该方法将完成的视频块一次性写入NVFP4缓存，并直接以4位计算注意力；为抑制量化误差的累积反馈，采用均值—残差分解、缩放校正、Jensen偏差校正和抖动舍入；为保护最新帧中的高敏感时序复制模式，将最新缓存帧置于8位层，并与较旧的4位层共享在线softmax。实验覆盖8个1.3B–5…
- **精读笔记**：[打开笔记](../notes/2026-11-30/2611.35314-zenattention-4-bit-attention-directly-on-a-quant.md)

### 2. [WorldInteract: Controllable Streaming Video Generation for Multi-Material Interactions](http://arxiv.org/abs/2611.34730v1)

- **评分**：77/100
- **作者**：Ahmed Hatem, Caoliwen Wang, Robert Hoang et al.
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：WorldInteract 面向具有多种材料的交互式物理世界，提出一种可控流式视频生成方法。其核心是将材料行为与接触响应解耦：生成器从无物体间接触的视频中学习不同材料在速度变化后的运动方式，物理控制器则根据视觉估计的质量、恢复系数、深度和目标跟踪结果预测碰撞，并通过统一的速度增量接口向生成器提供接触冲量。方法采用三阶段训练：在 3 万个涵盖 22 类材料的…
- **精读笔记**：[打开笔记](../notes/2026-11-30/2611.34730-worldinteract-controllable-streaming-video-gener.md)

### 3. [ShowNow: Fine-Grained Speculative Streaming for Responsive World Models](http://arxiv.org/abs/2611.34693v1)

- **评分**：76/100
- **作者**：Yiren Song, Guian Fang, Mike Zheng Shou
- **方向**：World Models
- **一句话**：论文提出 ShowNow，用于解决交互式世界模型中视频虽能实时生成、但用户操作响应滞后的问题。系统采用单潜变量、细粒度的 prepare–select–commit 流程，在播放期间提前生成多个动作条件未来，并在输入到达时选择对应分支。作者构建了匹配的 ViZDoom 多未来数据集，结合因果蒸馏、自回归训练、共享历史树注意力、缓存复用和融合提交，在单张 H…
- **精读笔记**：[打开笔记](../notes/2026-11-30/2611.34693-shownow-fine-grained-speculative-streaming-for-r.md)

## 快速浏览

### 1. [BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](http://arxiv.org/abs/2611.36334v1)

- **评分**：76/100
- **作者**：Chaokang Jiang, Yucai Bai, Peng Zhou et al.
- **方向**：World Models
- **一句话**：Closed-loop validation of autonomous driving requires surround-camera video streams that preserve 3D geometric coherence across overlapping views, remain visually stable over mult…

### 2. [FastFrames: Video Generation at Interactive Latency](http://arxiv.org/abs/2611.23226v2)

- **评分**：76/100
- **作者**：Gene Chou, Guandao Yang, Fujun Luan et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Autoregressive video diffusion models generate frames based on new observations and inputs, making them a promising medium for interactive visual experiences.

### 3. [LiveVAE: Causal Window Attention Makes Efficient Streaming Video VAE](http://arxiv.org/abs/2611.34912v1)

- **评分**：74/100
- **作者**：Jiachen An, Sijie Zhao, Le Li et al.
- **方向**：Video Generation
- **一句话**：While video diffusion models have grown faster and increasingly streamable, the video VAE remains a primary latency bottleneck across interactive generation and editing pipelines.

### 4. [Agentic LongLive: Asynchronous Agentic Memory for Long Video Generation](http://arxiv.org/abs/2611.34907v1)

- **评分**：74/100
- **作者**：Shaoteng Liu, Shuai Yang, Wei Huang et al.
- **方向**：Autoregressive and Streaming Video, Efficient Video Diffusion
- **一句话**：Real-time autoregressive video generators stream minutes of video and accept new prompts on the fly, but struggle to keep people, objects, and places consistent over a long intera…

### 5. [APLaW-V2X: Asynchronous Persistent Latent Worlds for Cooperative Generative Planning](http://arxiv.org/abs/2611.35487v1)

- **评分**：66/100
- **作者**：Zhiguo Zhao, Siyi Yan, Peitong Wu et al.
- **方向**：World Models
- **一句话**：Roadside observations provide complementary information for autonomous driving, yet communication delays may cause valuable evidence to arrive after the observed scene has changed.

### 6. [AnyCam: Anything Can Represent Camera for Video Generation](http://arxiv.org/abs/2611.34944v1)

- **评分**：62/100
- **作者**：Weijie Lyu, Zhixin Shu, Yuntian Ke et al.
- **方向**：Video Generation
- **一句话**：Camera-controlled video generation re-renders a video along a target camera trajectory, yet moving the camera around an object, the most natural way to change the viewpoint of an…

### 7. [WorldPhy: Benchmarking Fine-Grained Physical Plausibility of World Models in Robotics](http://arxiv.org/abs/2611.34130v1)

- **评分**：62/100
- **作者**：Ziyuan Chu, Mingzhi Zheng, Kaiyue Zhang et al.
- **方向**：World Models
- **一句话**：World models are increasingly used in robotics to improve the performance of embodied models.
