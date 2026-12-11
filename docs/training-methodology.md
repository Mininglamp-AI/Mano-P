# Mano-Action 训练方法论 · Training Methodology

> Mano-Action 是 Mano-P 系列模型的核心训练框架。它通过 **双向 Cycle Consistency** 和 **三阶段递进训练**，让一个小容量 VLM 也能学好 GUI 理解与操作。

---

## 💡 为什么需要 Mano-Action？

传统 GUI Agent 训练的痛点：

| 痛点                     | 说明                                                                |
| ------------------------ | ------------------------------------------------------------------- |
| **样本标注贵**           | 每个 GUI 任务都要录视频 + 标注每一帧的正确动作                       |
| **单方向学习**           | 只训练 `屏幕 → 动作`，模型不会"反推"该动作为什么正确                  |
| **在线 RL 不稳定**       | 真实 GUI 环境脆弱，模型瞎点几下就把应用搞挂了                          |
| **大小模型差距大**       | 72B CLOUD 能做的事，4B EDGE 模型差远了                               |

Mano-Action 就是为了解决这些问题。

---

## 🧬 核心思想：双向 Cycle Consistency

普通 VLA 训练只有一个方向：

```
屏幕图像 ──► Action（点击坐标 / 键盘输入）
```

Mano-Action 加了反向路径：

```
屏幕图像 ──► Action          （正方向：学会"该做什么"）
     ▲            │
     └────────────┘
    反向辅助：学会"这个 Action 对应什么样的屏幕"
```

两条路径同时训练，相当于让模型做"填空题 + 选择题"两种任务：
- 正向：**给屏幕**，选 **正确的 Action**
- 反向：**给 Action**，描述 **这个 Action 的语义和位置**

好处是：
- 模型不会只会"死记硬背坐标"，而是学到 UI 元素的语义理解
- 标注数据量减半（一条样本同时训练两个任务）
- 小模型精度显著提升（因为反向路径强迫模型学底层特征）

---

## 🏗️ 三阶段递进训练

整个训练分三阶段，**每一阶段都建立在前一阶段之上**，最终模型同时有：
- **模仿能力**（不会胡来）
- **决策能力**（能自主选择最优路径）
- **在线进化能力**（能从真实环境中持续学习）

### Stage I：SFT —— 监督微调

**目标**：让模型先学会"人类通常怎么操作 GUI"。

**数据**：
- GUI Grounding 数据集（屏幕 + 元素坐标 + 元素描述）
- BUA/CUA 轨迹（屏幕序列 + 人类操作序列）
- MIT1003 / ETMD 等通用视觉理解数据

**训练方式**：
- 标准 next-token prediction
- Mano-Action 双向 Cycle Loss 注入
- **不碰真实 GUI 环境**，纯离线

**产物**：Stage I 模型 → 能正确定位 UI 元素、执行常见操作，**但不会自主规划**。

**指标（Video-SME-2 CA Acc）**：31.27%（P1）/ 21.89%（P2）

---

### Stage II：Offline RL —— 离线强化学习

**目标**：让模型学会"在多种可能中选最好的那个"。

**数据**：
- Stage I 模型自己跑的大量轨迹（用 GSPruning 加速）
- 真实人类专家轨迹 + 合成轨迹
- **不与真实 GUI 环境交互**，所有奖励都是离线打分

**核心方法**：
- Mano-Action 双向 Reward Model：正反向都打分
- Conservative Q-Learning (CQL) 风格的保守策略优化，避免偏离数据分布
- 对候选 Action 做 reranking

**产物**：Stage II 模型 → 能做多步规划，但还是"在离线数据里打转"。

**指标（Video-SME-2 CA Acc）**：32.59%（P1）/ 20.55%（P2）

---

### Stage III：Online RL —— 在线强化学习

**目标**：让模型在真实 GUI 环境里"自己跑、自己改"。

**数据**：
- Stage II 模型在真实 GUI 环境里跑出来的轨迹（浏览器、桌面 App 等）
- 每步都有真实的后继屏幕（next observation）

**核心方法**：
- **"Think-Act-Verify" 循环**：模型先想（Think），执行动作（Act），再检查结果（Verify）
- 闭环数据流通：好轨迹留下来当训练样本，坏轨迹触发负样本学习
- GUI 环境防护（防止模型把真实 App 搞挂）

**产物**：最终 Stage III 模型 → 完全自主，OSWorld 上 58.2% 成功率。

**指标（Video-SME-2 CA Acc）**：**34.58%（P1）/ 25.29%（P2）**

### 三阶段效果对比

```
Video-SME-2 CA Accuracy (%)

Stage I    31.27 (P1)    21.89 (P2)
Stage II   32.59 (P1)    20.55 (P2)   ← Offline RL 略微提升
Stage III  34.58 (P1)    25.29 (P2)   ← Online RL 大幅提升
            ▲
            Mano-CUA 1.1 的最终版本
```

---

## 🔁 闭环数据流通系统

Mano-Action 的核心飞轮：

```
┌────────────┐   好轨迹    ┌────────────┐
│ 在线跑真实  │──────────►│  过滤清洗   │
│ GUI 环境   │            │  (GSPruning)│
└─────┬──────┘            └─────┬──────┘
      │                         │
      │ 坏轨迹（模型犯错了）      ▼
      ▼                  ┌────────────┐
┌────────────┐           │ 添加到     │
│ 负样本池    │◄──────────│ 训练集     │
└─────┬──────┘           └─────┬──────┘
      │                         │
      │ 用来训练模型"避免犯同样的错" │
      └────────────────┐        │
                       ▼        ▼
                  ┌──────────────────────┐
                  │ Mano-Action 训练循环  │
                  │   SFT → Offline RL    │
                  │   → Online RL         │
                  └──────────┬───────────┘
                             │
                             ▼
                       更强的模型 → 再去在线跑
```

---

## ✂️ 边缘部署优化

训练完的大模型不能直接跑在 Mac mini 上。需要做三件事：

### 1. 视觉 Token 剪枝（GSPruning）

GUI 图像里 87% 的 token 是"空气"。GSPruning 通过：
- **Anchor Points**：保留全局空间结构（关键 UI 元素）
- **Semantic Outliers**：识别语义上重要但位置"异常"的点

剪枝后训练样本吞吐量 **2.4×**，成功率下降 < 5%。

### 2. 混合精度量化

- W8A16：权重 INT8，激活值 FP16（MLX 原生）
- W8A8（Cider）：权重 INT8 + 激活值 INT8 每 token，**预填充加速 ~12.7%**
- W4A8（Cider）：权重 INT4，激活值 INT8，内存最小

### 3. 特定硬件适配

- Apple M4：MLX W8A16 原生支持
- Apple M5+：Cider W8A8 / W4A8 全加速
- 算力棒模式：通过 USB 4.0 连接额外 NPU

---

## 🎓 学术开源方向

我们计划在第三阶段开源：

1. **Mano-Action 训练框架** —— PyTorch 实现的三阶段训练 pipeline
2. **GSPruning 实现** —— 可插拔到任何 Vision-Language 模型的剪枝模块
3. **训练数据格式** —— GUI Grounding + BUA/CUA 轨迹的标准 JSON schema
4. **环境模拟器** —— 可复现的 GUI Agent 在线 RL 环境（浏览器 + 桌面 App）

开放后你可以：
- 用自己的 GUI 数据从头训练一个专用 Mano 模型
- 把 GSPruning 集成到你自己的 VLM（Qwen3-VL、InternVL3 等）
- 在 OSWorld / WebRetriever 上复现我们的结果

---

## 📚 相关论文

**Mano 技术报告（整体框架）**

```bibtex
@article{mano-2025,
  title={Mano Technical Report},
  author={Tianyu Fu, Anyang Su, Chenxu Zhao, Hanning Wang, Minghui Wu, Zhe Yu, Fei Hu, Mingjia Shi, Wei Dong, Jiayao Wang, Yuyang Chen, Ruiyang Yu, Siran Peng, Menglin Li, Nan Huang, Haitian Wei, Jiawei Yu, Yi Xin, Xilin Zhao, Kai Gu, Ping Jiang, Sifan Zhou, Shuo Wang},
  journal={arXiv preprint arXiv:2509.17336},
  year={2025}
}
```

**WebRetriever Benchmark**

```bibtex
@article{webretriever-2026,
  title={WebRetriever: A Large-Scale Comprehensive Benchmark for Efficient Web Agent Evaluation},
  author={Wei Dong and Tianyu Fu and Zhe Yu and Hanning Wang and Anyang Su and Zhizhou Fang and Yuyang Chen and Shuo Wang and Minghui Wu and Ping Jiang and Zhen Lei and Chenxu Zhao},
  year={2026},
  note={To be published},
  url={https://github.com/hhhhhhalf/WebRetriever}
}
```

---

## 📮 学术合作

如果你想：
- 用 Mano-Action 在自己的数据集上训练
- 研究新的 GUI Agent 方法
- 共建基准测试数据集

请联系 **model@mininglamp.com**。我们欢迎学术合作。
