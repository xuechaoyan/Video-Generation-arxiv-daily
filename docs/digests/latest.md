# Generation Research Daily Digest

> 生成时间：2026-12-17T03:36:01+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 优先精读

### 1. [RoboWorld4D: A Coherent 4D World Model Toward Real-Time Scene Forecasting for Robotic Manipulation](http://arxiv.org/abs/2612.23210v1)

- **评分**：74/100
- **作者**：Penglin Li, Weihang Li, Wanli Ma et al.
- **方向**：World Models
- **一句话**：Predictive world models for robotic manipulation face a trade-off between computational cost and physical fidelity.
- **精读笔记**：待 Cursor 读完全文后写入 `docs/notes/`

## 快速浏览

### 1. [ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation](http://arxiv.org/abs/2612.25882v1)

- **评分**：69/100
- **作者**：Wenchuan Wang, Shaojin Wu, Mengqi Huang et al.
- **方向**：Autoregressive and Streaming Video
- **一句话**：论文研究因果流式视频生成中的在线主体替换问题：在生成过程中更换参考图像时，既要替换旧主体，又要保留场景和时间连续性。ReCast 冻结因果骨干网络，通过少步条件对齐和参考条件分布匹配蒸馏实现参考条件生成，再利用角色记忆从参考注意力中定位旧主体，并通过记忆引导的历史路由仅屏蔽旧主体对应的缓存标记。实验表明，该方法在保持较低延迟的同时显著提高主体切换成功率和场…

### 2. [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](http://arxiv.org/abs/2612.22924v1)

- **评分**：67/100
- **作者**：Khiem Vuong, Nikhil Keetha, Johannes Schönberger et al.
- **方向**：Video Generation, Autoregressive and Streaming Video
- **一句话**：论文提出SURROUND，用无序的少量透视图像、点云渲染和文本提示生成可沿任意6-DoF相机路径浏览的360°视频。方法在预训练视频扩散模型中使用全景点云渲染提供几何与相机控制，并将输入图像作为视图前缀提供外观信息；随后通过Self-Forcing和DMD将双向模型蒸馏为少步自回归模型。实验表明，生成360°视频有助于保持全局场景一致性，在稀疏视图NVS、…

### 3. [Predicting Semantic Latents for Robust and Efficient World-Action Models](http://arxiv.org/abs/2612.24777v1)

- **评分**：67/100
- **作者**：Yiming Gong, Peter Schaldenbrand, Sandeep Zachariah et al.
- **方向**：Video Generation, World Models
- **一句话**：World-Action Models (WAMs) adapt pretrained video generative models for robot control by jointly predicting future pixels and actions.

### 4. [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](http://arxiv.org/abs/2612.25011v1)

- **评分**：65/100
- **作者**：Roni Goldshmidt, Yossi Kindi, Hamish Scott et al.
- **方向**：World Models
- **一句话**：Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from…

### 5. [From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](http://arxiv.org/abs/2612.18661v2)

- **评分**：64/100
- **作者**：Andrija Petrović, Miloš Milićević, Emilija Stevanović et al.
- **方向**：Video Generation
- **一句话**：Audio-driven video diffusion models such as InfiniteTalk produce convincing talking-head video, but they need several GPU-seconds for every second of output and cannot drive an in…

### 6. [Worlds Teach, Actions Execute: Decoupled World-to-Action Distillation for Robot Manipulation](http://arxiv.org/abs/2612.23828v1)

- **评分**：59/100
- **作者**：Yajie Li, Bozhou Zhang, Chun Gu et al.
- **方向**：World Models
- **一句话**：World action models improve robot control by learning to predict future scenes alongside robot actions.

### 7. [World Models for Visual Fusion: Persistent Scene Estimation under Sensor Degradation](http://arxiv.org/abs/2612.24587v1)

- **评分**：58/100
- **作者**：Xilai Li, Lei Zhu
- **方向**：World Models, Autoregressive and Streaming Video
- **一句话**：Visual fusion seeks to recover a coherent physical scene from complementary sensors for dependable open-world perception.

### 8. [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](http://arxiv.org/abs/2612.22951v1)

- **评分**：58/100
- **作者**：Canyu Zhao, Xunzhi Xiang, Zhu Yu et al.
- **方向**：World Models
- **一句话**：We aim for a world that is not authored in advance but grows wherever the user goes.

### 9. [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](http://arxiv.org/abs/2612.24933v1)

- **评分**：57/100
- **作者**：Xinjiang Wang, Xia Chen, Zhihao Sun et al.
- **方向**：World Models
- **一句话**：Building generalist robots requires learning from diverse world experience beyond robot demonstrations.
