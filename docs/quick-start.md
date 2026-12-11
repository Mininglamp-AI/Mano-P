# 快速入门 · Quick Start

> 5 分钟内跑通 Mano-P 的第一个 GUI 自动化任务。

---

## 🎯 你想做什么？

Mano-P 生态有三种典型的上手路径，根据你的目标选择：

| 目标                                       | 推荐方式                         | 难度 | 耗时  |
| ------------------------------------------ | -------------------------------- | ---- | ----- |
| 让 AI Agent（Claude Code / OpenClaw）自动帮你点电脑 | [路径 A · 安装 mano-skill](#路径-a安装-mano-skill) | ⭐    | 2 分钟 |
| 自己写一行命令执行 GUI 任务                 | [路径 B · 安装 mano-cua CLI](#路径-b安装-mano-cua-cli) | ⭐⭐   | 5 分钟 |
| 在 Mac 本地跑 Mano-P 小模型（**完全离线、零数据外传**） | [路径 C · 本地推理](#路径-c本地推理)     | ⭐⭐⭐  | 15 分钟 |

---

## 路径 A：安装 mano-skill（给 AI Agent 用）

让 Claude Code / OpenClaw / 其他支持 ClawHub 的 Agent 自动拥有 GUI 操作能力。

```bash
# 安装 ClawHub CLI（如果还没装）
# 参考 https://docs.openclaw.ai/tools/clawhub

# 一键安装 Mano-Skill
clawhub install mano-cua
```

然后在 Claude Code 里直接说：

```
帮我打开微信，告诉 FTY 会议推迟到明天
```

Agent 会自动调用 mano-skill 完成整个 GUI 操作，无需手动执行任何命令。

### 权限提示
第一次使用时，macOS 会弹出权限请求。请到 **系统设置 → 隐私与安全性** 中为你的终端/Agent 授权：
- ✅ 屏幕录制（Screen Recording）
- ✅ 辅助功能（Accessibility）

---

## 路径 B：安装 mano-cua CLI（手动命令行）

适合开发者写脚本、批量任务，或直接手动调用。

```bash
# macOS / Linux（Homebrew）
brew tap Mininglamp-AI/tap
brew install mano-cua

# 验证安装
mano-cua --help
```

### 跑第一个任务

```bash
# 打开 Safari，自动搜索 "Python 3.13 new features"
mano-cua run "搜索 Python 3.13 new features 并打开第一个结果" --url "https://www.google.com"

# 自动打开 Notes App，创建一篇标题为 "Meeting Summary" 的笔记
mano-cua run "打开备忘录，新建一条，标题写 Meeting Summary" --app "Notes"

# 批量任务：打开多个网页对比
mano-cua run "打开三个浏览器标签，分别访问 github.com、google.com、arxiv.org"
```

### 常用参数

```bash
mano-cua run \
  "你的任务描述"           # 自然语言描述，越具体越好
  --url "https://..."    # 可选：先打开这个 URL
  --app "Notes"          # 可选：先启动这个应用
  --local                # 可选：使用本地 Mano-P 模型（离线）
  --minimize             # 可选：缩小状态面板
  --max-steps 20         # 可选：最多执行步数（默认 15）
```

### 停止当前任务

```bash
mano-cua stop
```

---

## 路径 C：本地推理（Private AI 完全离线）

你需要：
- Mac mini / MacBook，**Apple M4 芯片 + 32GB RAM** 或更高
- 或使用 Mano-P 算力棒（USB 4.0+ 连接任意 Mac）

```bash
# ① 环境检查
mano-cua check

# ② 安装本地推理 SDK（Cider，MLX 加速）
mano-cua install-sdk

# ③ 下载 Mano-CUA-2.0-4B 模型
mano-cua install-model
```

下载完成后，所有截图和任务描述 **完全不出你的设备**：

```bash
mano-cua run "打开 Safari，搜索 Mano-P 项目" --local --minimize
```

### 验证是否真的在本地跑

打开活动监视器，观察 `mano-cua` 进程的网络活动——你会看到 **零出站流量**（首次拉模型之后）。

### 下载加速（可选）

| 模型中心            | 链接                                                                           |
| ------------------- | ------------------------------------------------------------------------------ |
| 🤗 Hugging Face     | [Mano-CUA-2.0-4B-MLX-8bit](https://huggingface.co/Mininglamp-2718/Mano-CUA-2.0-4B-MLX-8bit) |
| 🪄 ModelScope（CN） | [Mano-CUA-2.0-4B-MLX-8bit](https://www.modelscope.cn/models/Mininglamp2718/Mano-CUA-2.0-4B-MLX-8bit) |

如果 `mano-cua install-model` 下载较慢，可以用 `huggingface-cli` 或 `modelscope` 先手动下载，再把路径配置到 `~/.mano/config.json`。

---

## ✅ 成功标志

- 你看到屏幕右上角出现一个小型状态面板
- 鼠标光标开始自动移动、点击、输入
- 任务完成后状态面板显示 ✅ 成功
- （本地模式）整个过程活动监视器里没有 `mano-cua` 的网络出站

## 🧨 常见坑

| 症状                                    | 解决                                                                                              |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| "找不到 Accessibility 权限"             | 系统设置 → 隐私与安全性 → 辅助功能 → 勾选你的终端                                                |
| 鼠标卡住不动                            | 按 `Cmd+C` 结束当前进程，再运行 `mano-cua stop`；重启 macOS 后权限重置                             |
| 本地模式报 MLX 错误                     | 确认芯片是 M4+、MLX 已正确安装（`pip show mlx mlx_vlm cider`）                                      |
| 任务中断/卡死                           | 增大 `--max-steps`（最大 50）；或者把一个大任务拆成多个 `run` 调用                                   |
| 多显示器只动了其中一个                  | Mano-P 当前只控制 **主屏**。系统设置 → 显示器排列 → 把任务需要的窗口拖到主屏                         |
| W8A8 速度还不如 W8A16（16GB 设备）      | 16GB 内存设备启用 W8A8 可能会触发 swapping，建议用 32GB+ 内存或降为 W8A16                           |

---

## 📚 下一步

- 了解 [📐 架构设计](architecture.md) — Mano-P / Mano-Skill / Cider 三者关系
- 阅读 [⚗️ 训练方法论](training-m methodology.md) — 研究 Mano-Action 三阶段训练框架
- 查看 [📊 Benchmark](https://github.com/Mininglamp-AI/Mano-P#-benchmark-performance) — Mano-P 在 OSWorld、WebRetriever 等榜单上的表现
- 加入 [💬 社区](https://github.com/Mininglamp-AI/Mano-P/discussions) — 提问、分享你的自动化案例
