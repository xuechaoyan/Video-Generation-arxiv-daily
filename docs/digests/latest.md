# Generation Research Daily Digest

> 生成时间：2026-12-24T03:46:13+00:00 · 筛选方式：规则评分 + Cursor 全文阅读
> 精读只保留短目录；详细笔记按日期放在 [docs/notes](../notes/index.md)。

## 快速浏览

### 1. [Control Delayed, Not Denied: Low-Latency Video World Models with Speculative Camera Conditioning and Late-Arrival Correction](http://arxiv.org/abs/2612.38546v1)

- **评分**：70/100
- **作者**：Haolin Lu, Yanni Zhang, Jinxu Xiang et al.
- **方向**：World Models
- **一句话**：论文针对摄像机条件视频世界模型中输入等待造成的响应延迟问题，提出“预测后校正”推理框架。模型在真实摄像机姿态到达前，先使用轻量预测器预测未来姿态并开始去噪；随着真实姿态到达，再通过学习到的无限单应性潜空间变形、可见性感知重新加噪以及经改进 DMD 后训练的去噪器，逐步校正中间潜变量。该方法集成到 Self-Forcing 和 Rolling-Forcing…

### 2. [PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](http://arxiv.org/abs/2612.37847v1)

- **评分**：69/100
- **作者**：Cheng Yang, Chen Shi, Li Jiang
- **方向**：Video Generation, World Models
- **一句话**：论文提出 PAVE，用于从单张图像出发进行多片段、文本引导的可探索世界生成。系统先利用文本图像修复在轨迹中覆盖不足的目标视图添加新内容，再通过深度对齐将新增区域提升为全局坐标系中的临时 RGB-D 虚拟锚点，并将其沿相机轨迹投影给冻结的视频扩散模型。生成的视频随后通过流式重建更新持久化全局点云，使较早生成的内容能够在长距离探索和回访时重新出现。PAVE 无…

### 3. [TSD: Few-Step Video Diffusion with Temporal Subspace Distillation](http://arxiv.org/abs/2611.39940v2)

- **评分**：68/100
- **作者**：Ziyi Yang, Yi-Hua Huang, Chirui Chang et al.
- **方向**：Efficient Video Diffusion
- **一句话**：论文研究少步视频扩散模型在持续蒸馏训练中的运动坍缩问题：DMD虽能提升帧级细节，但训练延长后视频可能趋于静止、出现时间不连续或不合理交互。作者将视频潜变量正交分解为跨帧时间均值和零均值时间偏差，并提出TSD框架。身份锚定仅用教师预测监督时间均值，以保持内容和视觉保真度；运动下限、速度下限及时间平滑则在学生自身统计量不足时保护时间变化，动态版本进一步使用教师…

### 4. [PipeKV: Low-Latency Inference for Flow-Matching Robot Policies via Progressive KV Refresh](http://arxiv.org/abs/2612.37657v1)

- **评分**：65/100
- **作者**：Di Wu, Xiaohui Wang, Rongtian Shen et al.
- **方向**：World Models
- **一句话**：Real-time robotic manipulation requires rapid action updates, yet the inference latency of vision-language-action (VLA) policies and world-action models (WAMs) constrains closed-l…

### 5. [IC$^2$: Imagine-Compare-Correct Planning with World Models for Aerial Image-Goal Navigation](http://arxiv.org/abs/2612.38689v1)

- **评分**：63/100
- **作者**：Hong Hong, Feiyu Liao, Haitao Wang et al.
- **方向**：World Models
- **一句话**：Aerial image-goal navigation requires a drone to fly to the location where a single goal image was taken.

### 6. [CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](http://arxiv.org/abs/2612.36925v1)

- **评分**：63/100
- **作者**：Feiyang Fu, Jianrong Zhang, Hehe Fan
- **方向**：World Models
- **一句话**：World-Action Models (WAMs) integrate world prediction with action generation, but iterative sampling increases inference latency during closed-loop control.

### 7. [RGBMimic: Direct Humanoid Control from Monocular RGB Video](http://arxiv.org/abs/2612.37182v1)

- **评分**：63/100
- **作者**：Zejian Kang, Xiangbo Wang, Xiangru Huang
- **方向**：World Models
- **一句话**：A single camera could let a performer control a remote humanoid without wearing a motion capture suit.

### 8. [Mira-Action: Canonical Visual Action Maps for Robotic World Models](http://arxiv.org/abs/2612.36781v2)

- **评分**：62/100
- **作者**：Zeyuan He, Tianjia Liu, Yang-Tian Sun et al.
- **方向**：Video Generation, World Models
- **一句话**：Pretrained video diffusion models provide rich priors over motion and interaction, but low-dimensional, embodiment-specific robot commands lack direct alignment with their visual…

### 9. [VoxWM: A Self-Evolving Voxel World Model](http://arxiv.org/abs/2612.37697v1)

- **评分**：60/100
- **作者**：Xingjian Tian, Zhehan Tan, Hongyi Chen et al.
- **方向**：World Models
- **一句话**：Interactive world models struggle to combine unbounded spatial persistence, faithful editing, autonomous dynamics, and drift-free observation because existing video and coupled 3D…

### 10. [Out of View, Still in Motion: Dynamic Entity Re-entry in Video World Models](http://arxiv.org/abs/2612.37707v1)

- **评分**：59/100
- **作者**：Yansong Zhu, Shaohao Rui, Xiaofeng Mao et al.
- **方向**：World Models
- **一句话**：Recent advances in video world models enable realistic and controllable simulation, yet long-horizon dynamic memory remains challenging when evolving entities leave the field of v…
