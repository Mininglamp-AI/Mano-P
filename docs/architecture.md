# 架构设计 · Architecture

> Mano-P 生态由三个开源项目构成：**Mano-P 模型**、**Mano-Skill（Mano-CUA）** 和 **Cider SDK**。每个组件职责清晰、可独立部署。

---

## 🧩 组件关系图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          🤖 AI Agent 层                                      │
│           Claude Code / OpenClaw / 任意支持 ClawHub 的 Agent                 │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ 自然语言指令
                                   ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      🛠️ Mano-Skill（Mano-CUA）                               │
│                                                                              │
│   • 形式一：mano-skill（ClawHub Skill，给 Agent 调用）                       │
│   • 形式二：mano-cua（CLI 工具，给开发者直接使用）                            │
│                                                                              │
│   职责：屏幕截图 → 调用模型 → 执行鼠标/键盘动作 → 循环直到任务完成            │
│   输出：click · type · hotkey · scroll · drag · mouse-move · screenshot · wait│
│                                                                              │
│   运行模式：  ┌──────────────┐        ┌──────────────────────┐               │
│              │  Cloud Mode   │  OR    │   Local Mode          │               │
│              │ 默认 / 零配置 │        │ --local / 完全离线    │               │
│              └──────┬───────┘        └──────────┬───────────┘               │
└──────────────────────┼────────────────────────────┼──────────────────────────┘
                       │ 截图 + 任务描述             │
                       ▼                            ▼
┌──────────────────────────────────────┐  ┌───────────────────────────────────┐
│     ☁️ Cloud Backend                 │  │  💻 Local On-Device Inference    │
│     mano.mininglamp.com              │  │                                 │
│                                     │  │                                 │
│   自动路由：                        │  │   ┌─────────────────────────┐   │
│   ┌──────────────┐ ┌─────────────┐ │  │   │  Cider SDK (MLX 加速)  │   │
│   │ Mano Model   │ │ Claude CUA  │ │  │   │  W8A8 / W4A8 激活量化  │   │
│   │ 简单任务/低延迟│ │ 复杂推理/多步│ │  │   │ 条件编译 (M5+/M4)      │   │
│   └──────────────┘ └─────────────┘ │  │   └──────────────┬──────────┘   │
└──────────────────────────────────────┘  │                  │              │
                                          │   ┌──────────────▼──────────┐   │
                                          │   │ Mano-CUA-2.0-4B (MLX 8bit)│  │
                                          │   │ 4B 参数 · ~6.4GB 内存    │   │
                                          │   │ Apple M4+ 可跑          │   │
                                          │   └─────────────────────────┘   │
                                          └───────────────────────────────────┘
```

---

## 📦 三个项目各管什么

### 1️⃣ Mano-P（本仓库）

| 角色 | 说明 |
| ---- | ---- |
| 旗舰仓库 | 项目介绍、基准测试、白皮书、模型发布信息 |
| 入口文档 | 把所有子项目聚合在一起的"门户" |
| 不包含代码 | 代码分散在下面两个子仓库 |

**链接**: [github.com/Mininglamp-AI/Mano-P](https://github.com/Mininglamp-AI/Mano-P)

### 2️⃣ Mano-Skill / Mano-CUA

| 角色 | 说明 |
| ---- | ---- |
| 客户端 | 截图、执行鼠标键盘、管理任务生命周期 |
| 两种形态 | ClawHub Skill（Agent 调用）+ CLI 工具（开发者调用） |
| 双模式 | Cloud 默认 + Local 可选 |

**链接**:
- [github.com/Mininglamp-AI/mano-skill](https://github.com/Mininglamp-AI/mano-skill)
- [ClawHub 页面](https://clawhub.ai/hanningwang/mano-cua)
- Homebrew: `brew tap Mininglamp-AI/tap && brew install mano-cua`

### 3️⃣ Cider SDK

| 角色 | 说明 |
| ---- | ---- |
| 推理加速 | 在 MLX 基础上补充 W8A8 / W4A8 激活量化原语 |
| 兼容补丁 | 修复 mlx_vlm 的多图 RoPE、chunked prefill 等问题 |
| 跨模型 | 任何 MLX 模型都能用 Cider 加速，不局限于 Mano-P |

**链接**: [github.com/Mininglamp-AI/cider](https://github.com/Mininglamp-AI/cider)

### 4️⃣ （即将开放）Mano-Action 训练方法论

| 角色 | 说明 |
| ---- | ---- |
| 训练框架 | Mano-P 模型的三阶段 SFT → Offline RL → Online RL 训练 |
| 剪枝量化 | GSPruning、混合精度量化等边缘部署技术 |
| 学术开源 | 为研究社区提供可复现的 GUI-VLA 训练管线 |

---

## 🔄 一次 GUI 任务的完整生命周期

以命令 `mano-cua run "打开 Safari 搜索 Python" --local` 为例：

```
┌───────────────┐
│ 用户敲命令     │  mano-cua run "打开 Safari 搜索 Python" --local
└───────┬───────┘
        ▼
┌───────────────┐
│ ① 任务解析    │  识别意图：打开 App → URL 搜索 → 点击结果
└───────┬───────┘
        ▼
┌───────────────┐
│ ② 环境准备    │  --local → 加载本地 MLX 模型；--url → 启动 Safari
└───────┬───────┘
        ▼
┌───────────────┐     ┌───────────────────────────────────────┐
│ ③ 主循环       │◄────┤  每一步：                              │
│                │     │                                       │
│                │     │  a. macOS CGDisplayCreateImage 截图    │
│                │     │  b. 截图 + 历史动作 → 拼成 prompt      │
│                │     │  c. 本地 MLX/W8A8 推理 → 返回 JSON     │
│                │     │     {"action":"click", "x":320, "y":180} │
│                │     │  d. macOS CGEvent 模拟鼠标/键盘        │
│                │     │  e. 判定是否 done → 继续或退出          │
│                │     └───────────────────────────────────────┘
└───────┬───────┘
        ▼
┌───────────────┐
│ ④ 任务结束     │  状态栏显示 ✅ 总步数 / 耗时 / 执行摘要
└───────────────┘
```

### Cloud vs Local 的关键区别

| 维度          | Cloud 模式                            | Local 模式                                  |
| ------------- | ------------------------------------- | ------------------------------------------- |
| **推理位置**  | mano.mininglamp.com                  | 你的 Mac（MLX + Cider）                     |
| **数据**      | 截图 + 任务描述离开机器                | 零网络出站                                   |
| **模型选择**  | 自动路由 Mano / Claude CUA           | 固定本地 Mano-CUA-2.0-4B                    |
| **首步延迟**  | ~9 秒（含网络往返）                    | ~8 秒（本机纯计算）                          |
| **硬件要求**  | 无                                    | M4+ 芯片 + 32GB RAM                         |
| **默认启用**  | ✅ 是                                  | ❌ 需加 `--local`                             |
| **W8A8 加速** | N/A                                   | Cider 自动启用（M5+）                       |
| **适合场景**  | 快速上手、复杂推理任务、无硬件配置       | 敏感数据、长时间批量、Private AI            |

---

## 🎨 模型视角：Mano-CUA-2.0-4B 到底在做什么

Mano-CUA 是一个 **GUI-VLA**（Vision-Language-Action）模型：

```
                ┌──────────────────────┐
   截图 (图像)   │                      │  {"action":"click","x":200,"y":400}
   + 任务描述    │   Mano-CUA-2.0-4B    │  {"action":"type","text":"hello"}
   + 历史动作    │                      │  {"action":"scroll","direction":"down"}
                └──────────────────────┘
```

模型输入：
- 当前屏幕截图（高分辨率 GUI 图像）
- 用户的自然语言指令
- 最近几步的动作历史

模型输出：**结构化 JSON**，只包含当前这一步该做什么。客户端负责把 JSON 转成系统级鼠标键盘事件。

这种设计的好处：
- 客户端极简（只需要截图 + 执行 + 循环）
- 模型可替换（Mano-P / Claude CUA / 未来任何 GUI-VLA）
- 动作边界清晰，安全性好（敏感操作需要用户显式确认）

---

## 🖼️ 视觉 Token 剪枝（GSPruning）

GUI 图像的大部分区域是"空气"（桌面空白、纯色背景），真正重要的只有按钮、输入框、菜单项这些 UI 元素。Mano-P 使用 **GSPruning** 技术：

| 剪枝率 | 效果                              | 吞吐量提升 |
| ------ | --------------------------------- | ---------- |
| 12.5%  | 仅保留关键点 + 语义异常点           | 2-3×        |
| 25%    | 锚点保留全局结构，保留率减半        | ~1.7×       |
| 不剪枝 | 原始 100% tokens                  | Baseline   |

在 Online-Mind2Web 上，剪枝后 **SR（成功率）下降 < 5%**，但训练样本吞吐量 **提升 2.4×**。

---

## 🚀 Cider 量化加速原理

MLX 原生只有 **weight-only** 量化（W8A16 / W4A16）——权重被量化，但激活值仍用 FP16。W8A8 会把权重和激活值都量化，省内存、加速矩阵乘法。

MLX 没有 W8A8 的原因：**没有激活值的在线量化/反量化管线**。Cider 补齐了这条管线：

```
激活值 tensor → INT8 量化 → INT8 TensorOps 矩阵乘法 → INT8 反量化 → 下游层
```

性能效果（Apple M5 Pro）：

| 量化配置 | Prefill 时间 | 内存 | 精度损失（WikiText2 PPL） |
| -------- | ------------ | ---- | ------------------------- |
| FP16     | 179.9s       | 18.93 GB | Baseline (9.726)          |
| W8A16    | 221.3s       | 12.07 GB | 9.707（几乎无损）           |
| **W8A8** | **123.5s**   | **11.32 GB** | **9.756（< 0.03 损失）**   |

注意：Cider 是 **通用加速 SDK**——任何 MLX 模型（Llama、Qwen3-VL 等）都能用，不局限于 Mano-P。

---

## 🧪 训练方法论（Mano-Action 三阶段）

详见 [training-methodology.md](training-methodology.md)。简要概览：

```
SFT（监督微调）
  │  GUI Grounding 数据集 + UI-Action 标注
  ▼
Offline RL（离线强化学习）
  │  Mano-Action 双向 Cycle Consistency
  ▼
Online RL（在线强化学习）
     └─ 真实 GUI 环境 → 收集轨迹 → 迭代更新
```

三阶段递进：先让模型学会"正确模仿"，再让模型学会"自主决策"，最后让模型在真实世界里持续进化。

---

## 📐 系统要求

| 组件       | 最低要求                              | 推荐配置                          |
| ---------- | ------------------------------------- | --------------------------------- |
| 客户端     | macOS 13+ / Windows 11+ / Ubuntu 22.04+ | macOS 15+（Apple Silicon）        |
| 本地推理   | Apple M4 芯片 + 32GB RAM              | Apple M5 Pro + 64GB RAM           |
| 算力棒模式 | 任意 Mac + USB 4.0 端口               | M4 Pro + 算力棒                   |
| Cider SDK  | Apple M5+（M4 上自动降级为纯 Python） | Apple M5 Pro                      |
| 模型下载   | ~2-4GB 可用空间                       | 10GB+ 可用空间                    |

---

## 🔗 相关链接

| 资源                     | 链接                                                              |
| ------------------------ | ----------------------------------------------------------------- |
| Mano-P 模型（HuggingFace） | [Mano-CUA-2.0-4B](https://huggingface.co/Mininglamp-2718/Mano-CUA-2.0-4B) |
| MLX 8bit 量化版本        | [Mano-CUA-2.0-4B-MLX-8bit](https://huggingface.co/Mininglamp-2718/Mano-CUA-2.0-4B-MLX-8bit) |
| Mano-Skill / CLI         | [github.com/Mininglamp-AI/mano-skill](https://github.com/Mininglamp-AI/mano-skill) |
| Cider SDK                | [github.com/Mininglamp-AI/cider](https://github.com/Mininglamp-AI/cider) |
| Mano-AFK                 | [github.com/Mininglamp-AI/mano-afk](https://github.com/Mininglamp-AI/mano-afk) |
| Mano 技术报告 (arXiv)    | [arXiv:2509.17336](https://arxiv.org/abs/2509.17336)             |
| OSWorld Benchmark        | [os-world.github.io](https://os-world.github.io/)                 |
| WebRetriever             | [github.com/hhhhhhalf/WebRetriever](https://github.com/hhhhhhalf/WebRetriever) |
