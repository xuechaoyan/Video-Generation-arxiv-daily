# Generation Research Daily Digest

> 生成时间：2026-12-24T17:57:49+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [StreamRender-H3: Interactive Coding Worlds with Real-time Streaming Diffusion Render](http://arxiv.org/abs/2612.39090v1)

- **评分**：74/100
- **作者**：Yanzuo Lu, Tian Ye, Yitong Li et al.
- **方向**：World Models
- **一句话**：论文提出 StreamRender-H3，将确定性的代码游戏引擎与流式视频扩散渲染器分离：前者负责状态、地图、物理和相机，后者依据扁平语义地图、开场参考图和固定文本提示生成逼真视频。通过滑动窗口、历史重采样、三分支结构引导拟合、两步流式 DMD、因果 VAE 以及多 GPU 推理优化，系统在八个 GB200 GPU 上实现面向交互式闭环的实时渲染，并在赛车…
- **精读笔记**：[打开笔记](../notes/2026-12-24/2612.39090-streamrender-h3-interactive-coding-worlds-with-r.md)

## 快速浏览

### 1. [Control Delayed, Not Denied: Low-Latency Video World Models with Speculative Camera Conditioning and Late-Arrival Correction](http://arxiv.org/abs/2612.38546v1)

- **评分**：70/100
- **作者**：Haolin Lu, Yanni Zhang, Jinxu Xiang et al.
- **方向**：World Models
- **一句话**：论文研究相机条件视频世界模型中的输入到潜变量延迟问题，指出批量自回归生成常因等待完整相机输入而产生额外延迟。作者提出“预测后校正”框架：先用轻量 Transformer 预测未来相机位姿并提前去噪，随后随着真实位姿到达，通过学习的无限单应性潜变量变形、可见性感知重新加噪和改进的 DMD 后训练，逐步修正视角并完成去噪。该方法集成到 Self-Forcing…

### 2. [PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](http://arxiv.org/abs/2612.37847v1)

- **评分**：69/100
- **作者**：Cheng Yang, Chen Shi, Li Jiang
- **方向**：Video Generation, World Models
- **一句话**：论文提出 PAVE，用于从单张图像出发进行多片段、文本引导且可探索的世界生成。系统先利用文本图像修复在轨迹中暴露最多的目标视图添加指定内容，再通过深度对齐将新增区域提升为带空间位置的 RGB-D 虚拟三维锚点，由冻结的视频扩散模型沿相机轨迹生成连续视频。同时，流式重建模块将实际生成的观测注册到持久化全局三维地图，用于跨片段记忆和场景重访。PAVE 无需训练…

### 3. [PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](http://arxiv.org/abs/2612.37657v1)

- **评分**：65/100
- **作者**：Di Wu, Xiaohui Wang, Rongtian Shen et al.
- **方向**：World Models
- **一句话**：Real-time robotic manipulation requires rapid action updates, yet the inference latency of vision-language-action (VLA) policies and world-action models (WAMs) constrains closed-l…

### 4. [SolarWM-Lite: Less Is More for Interactive World Models](http://arxiv.org/abs/2612.39765v1)

- **评分**：64/100
- **作者**：Junchao Huang, Shengju Qian, Zixin Zhang et al.
- **方向**：World Models
- **一句话**：Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional tr…

### 5. [WorldVerse: Any Views To Compose, One World To Traverse](http://arxiv.org/abs/2612.39578v1)

- **评分**：64/100
- **作者**：Yuxue Yang, Chenjie Cao, Yisu Zhang et al.
- **方向**：World Models
- **一句话**：Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes.

### 6. [IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation](http://arxiv.org/abs/2612.38689v1)

- **评分**：63/100
- **作者**：Hong Hong, Feiyu Liao, Haitao Wang et al.
- **方向**：World Models
- **一句话**：Aerial image-goal navigation requires a drone to fly to the location where a single goal image was taken.

### 7. [CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](http://arxiv.org/abs/2612.36925v1)

- **评分**：63/100
- **作者**：Feiyang Fu, Jianrong Zhang, Hehe Fan
- **方向**：World Models
- **一句话**：World-Action Models (WAMs) integrate world prediction with action generation, but iterative sampling increases inference latency during closed-loop control.

### 8. [RGBMimic: Direct Humanoid Control from Monocular RGB Video](http://arxiv.org/abs/2612.37182v1)

- **评分**：63/100
- **作者**：Zejian Kang, Xiangbo Wang, Xiangru Huang
- **方向**：World Models
- **一句话**：A single camera could let a performer control a remote humanoid without wearing a motion capture suit.

### 9. [DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](http://arxiv.org/abs/2612.39173v1)

- **评分**：62/100
- **作者**：Haobo Li, Yanhong Zeng, Zeyu Lou et al.
- **方向**：World Models
- **一句话**：Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy lea…
