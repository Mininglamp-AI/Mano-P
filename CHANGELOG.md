# Changelog

所有重要变更记录在此文件中，格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## [Unreleased] — 社区贡献

### Added
- 📚 **docs/ 文档套件**：新增 `docs/quick-start.md`（5 分钟快速上手）、`docs/architecture.md`（生态架构）、`docs/training-methodology.md`（Mano-Action 训练方法论）
- 🤝 **CONTRIBUTING.md**：贡献指南——子项目路由、Commit 规范、PR 工作流、学术合作说明
- 🛡️ **CODE_OF_CONDUCT.md**：基于 Contributor Covenant v2.1 的社区行为准则
- 🔐 **SECURITY.md**：安全漏洞披露流程、HackerOne / PGP 加密、定级 SLA
- 🐛 **Issue Template**：bug_report.md + feature_request.md，引导高质量问题报告
- 📋 **PR Template**：提交清单、测试勾选、关联 Issue 模板
- 🔣 **.gitattributes**：统一 LF 行尾、二进制文件标记、PNG 图片 diff 支持

### Changed
- 🔧 **README.md**（英文）：顶部导航补 Quick Start / Architecture / Training / Changelog；Key Highlights 后插入快速上手三路径表格；Approach 章节把 "Release Soon" 占位替换成完整三阶段训练流程图 + 深入文档链接；Contact 补 Discussions + 6 个子项目索引；FAQ 从 5 条扩到 11 条
- 🔧 **README_CN.md**（中文）：同步顶部导航、快速上手表、Approach 训练流程图、Contact 子项目索引

---

## [2.0] - 2025-12

### Added
- 🚀 **Mano-CUA-2.0-4B** 发布：第二代小模型，100 项真实 macOS GUI 任务上 **56% 通过率**（vs 1.0 的 47%、通义千问的 39%）
- ⚡ **Cider SDK 全开源**：W8A8 / W4A8 激活量化、SDPA decode kernel、mlx_vlm 兼容补丁
- 🧩 **Mano-AFK × Cider 协同**：本地加速的 E2E 应用构建流水线
- 📊 **Mano-P Local vs Cloud vs Qwen3-VL 对比基准**（100 项 macOS 任务）
- 🆕 Benchmark 章节新增：OSWorld、WebRetriever、Video-SME-2、MIT1003/SalEC、ETMD、Online-Mind2Web

### Changed
- 📝 统一模型命名规范为 `Mano-CUA-2.0-4B`（取代之前的 `Mano-P` 小模型混用）
- 📐 架构图更新为 Phase 1/2/3 开源路线图

### Fixed
- 🔗 修复部分外链指向错误
- 🧹 清理不再适用的 weekly report 引用

---

## [1.1] - 2025-11

### Added
- 🏆 **Mano-CUA 1.1** 达成 OSWorld 58.2% 成功率（所有专用模型第 1）
- 🌐 WebRetriever 榜单：41.7 NavEval（超过 Gemini 2.5 Pro Computer Use 的 40.9）
- 🧠 **Mano-Action 三阶段训练方法论** 完整开放（技术报告 arXiv:2509.17336）
- ✂️ **GSPruning**：2-3× 训练吞吐量提升，SR 下降 < 5%
- 🎨 **Think-Act-Verify** 推理机制：模型先规划、再执行、再自检

### Changed
- 📊 Benchmark 章节重新组织：Grounding / BUA & CUA / Perception & Cognition / Pruning / Context Learning 五大板块

---

## [1.0] - 2025-09

### Added
- 🎉 Mano-P 项目正式公开
- 🤖 Mano-CUA-1.0-4B 小模型发布
- 🛠️ mano-cua CLI 工具（Homebrew：`brew tap Mininglamp-AI/tap`）
- 🛠️ mano-skill ClawHub Skill（Agent 自动调用）
- 📖 Mano 技术报告（arXiv:2509.17336）
- 🖼️ 开源架构图（中英文双语）
- 6 个场景视频演示（AFK / 商业视频 / 本地模型 / 麻将游戏 / Cider 加速 / 日常娱乐）

---

## 🗺️ 规划中

### Q1 2026
- [ ] Mano-Action 训练框架代码开源（PyTorch pipeline）
- [ ] GSPruning 实现开源（可插拔到任意 VLM）
- [ ] 训练数据 Schema 与少量公开样本
- [ ] 算力棒部署指南

### Q2 2026
- [ ] Mano-CUA 更大尺寸模型（72B，算力棒版）
- [ ] Windows / Linux 平台稳定化
- [ ] 社区 Discussions 专区开放
- [ ] 官方 Discord / 微信群

### Q3 2026
- [ ] Cross-App 场景专项优化
- [ ] Fuzzy descriptions 专项优化（当前 30% → 目标 60%）
- [ ] Mano-Skill v2（支持并行多任务）
