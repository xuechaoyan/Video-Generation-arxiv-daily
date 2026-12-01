# Generation Research Daily Digest

> 生成时间：2026-12-01T00:26:22+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion](http://arxiv.org/abs/2611.35314v1)

- **评分**：80/100
- **作者**：Yingwei Song, Tony Zhu, Kelly Peng et al.
- **方向**：Video Generation, World Models, Autoregressive and Streaming Video
- **一句话**：论文研究流式长视频扩散中的低比特KV缓存注意力问题。作者指出，直接使用FP4注意力会因量化误差偏置以及缓存反馈而累积画质损失，且最新缓存帧对分数精度尤其敏感。ZenAttention将缓存一次性写入NVFP4格式，使用闭式偏差校正修复FP4分数和权重误差，并对最新缓存帧保留8 bit精度，在同一个在线softmax中融合4 bit和8 bit注意力。针对8…
- **精读笔记**：[打开笔记](../notes/2026-12-01/2611.35314-zenattention-4-bit-attention-directly-on-a-quant.md)

### 2. [BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](http://arxiv.org/abs/2611.36334v1)

- **评分**：76/100
- **作者**：Chaokang Jiang, Yucai Bai, Peng Zhou et al.
- **方向**：World Models
- **一句话**：本文提出 BoschDreams-7V，一个面向自动驾驶闭环验证的七摄像头环视视频世界模型。系统由显式三维交通状态模拟器提供HDMap和三维目标框布局，由因果扩散Transformer负责外观合成，从而将几何与视觉生成解耦。模型采用稀疏物理相机邻接注意力、四阶段训练课程、少步自强制蒸馏，以及通过LAK、双角色LoRA和记忆VJP实现的Antiphon Fo…
- **精读笔记**：[打开笔记](../notes/2026-12-01/2611.36334-boschdreams-7v-controllable-surround-view-video.md)

### 3. [FastFrames: Video Generation at Interactive Latency](http://arxiv.org/abs/2611.23226v2)

- **评分**：76/100
- **作者**：Gene Chou, Guandao Yang, Fujun Luan et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：本文研究如何将自回归视频扩散模型的端到端单帧响应延迟降低到交互式范围。作者对现有模型进行延迟剖析，发现 VAE 解码和 KV 缓存更新等非去噪组件是主要瓶颈，而非扩散采样本身。FastFrames 用基于 ConvNeXt 的轻量级像素解码器替代 VAE，用专门的轻量网络修复 KV 缓存，并结合持久化缓存、分段注意力、CUDA Graph、融合算子和上下文…
- **精读笔记**：[打开笔记](../notes/2026-12-01/2611.23226-fastframes-video-generation-at-interactive-laten.md)

## 快速浏览

### 1. [Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](http://arxiv.org/abs/2611.37541v1)

- **评分**：72/100
- **作者**：Zirui Lang, Xijun Wang, Wenbiao Zhao et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Collaborative Forcing is a training-free framework that coordinates a smaller Draft and a larger Target for autoregressive video generation.

### 2. [Draft Forcing: Target-guided Speculative Drafting and Learned Verifier for Autoregressive Video Generation](http://arxiv.org/abs/2611.30328v2)

- **评分**：70/100
- **作者**：Chenkai Xu, Yuji Ren, Zihui Liu et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：Autoregressive video diffusion models enable streaming synthesis chunk by chunk, yet invoking the large model for every chunk remains costly.

### 3. [FANE: Function-Aligned Neural Engine for Rule-Consistent Video Game Simulation](http://arxiv.org/abs/2611.37049v1)

- **评分**：68/100
- **作者**：Ziyuan Zhao, Yuxuan Wu, Gus Xia
- **方向**：Video Generation, World Models
- **一句话**：Current video generation models can produce high-quality, game-style videos from text prompts.

### 4. [APLaW-V2X: Asynchronous Persistent Latent Worlds for Cooperative Generative Planning](http://arxiv.org/abs/2611.35487v1)

- **评分**：66/100
- **作者**：Zhiguo Zhao, Siyi Yan, Peitong Wu et al.
- **方向**：World Models
- **一句话**：Roadside observations provide complementary information for autonomous driving, yet communication delays may cause valuable evidence to arrive after the observed scene has changed.

### 5. [World-R0: A Unified Representation for World Modeling](http://arxiv.org/abs/2611.37003v1)

- **评分**：61/100
- **作者**：Yifeng Shi, Mingwei Xing, Xinliang Wang et al.
- **方向**：World Models
- **一句话**：World models support video generation, action generation, and 3D scene generation, but these tasks often rely on different visual representations.

### 6. [ZETA: Towards Real-time AGI in the Frontier AAA Game with Zeroth Embodied Task Agent](http://arxiv.org/abs/2611.36517v1)

- **评分**：60/100
- **作者**：Jiahao Lu, Shicheng Fang, Jiajun Chen et al.
- **方向**：World Models
- **一句话**：Frontier AAA games provide a challenging testbed for artificial general intelligence (AGI), requiring agents to master diverse skills, interact with dynamic environments in real t…

### 7. [Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](http://arxiv.org/abs/2611.37574v1)

- **评分**：60/100
- **作者**：Wenxiao Wu, Yukang Feng, Yachen Gao et al.
- **方向**：Video Generation
- **一句话**：While diffusion and flow-based generative models have achieved impressive performance in high-fidelity image and video synthesis, this capability comes at the cost of substantial…
