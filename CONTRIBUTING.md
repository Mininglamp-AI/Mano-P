# 贡献指南 · Contributing to Mano-P

感谢你对 Mano-P 感兴趣！我们欢迎各类贡献：文档改进、Bug 报告、功能建议、学术合作。

## 🎯 你可以贡献什么

| 贡献类型 | 适合场景 | 入口 |
| --- | --- | --- |
| **文档改进** | 发现错别字、链接失效、说明不清晰 | 直接提 PR |
| **Bug 报告** | mano-cua CLI 报错、本地模型跑不起来、崩溃 | [Issue 模板](#-issue-bug-报告) |
| **功能建议** | 想要新参数、支持新平台、新的推理模式 | [Issue 模板](#-feature-功能建议) |
| **测试反馈** | 在自己设备上跑 benchmark，对比报告 | GitHub Discussions |
| **失败用例** | 某个 GUI 任务 Mano-P 失败了，想帮助改进模型 | GitHub Issues + 复现步骤 |
| **学术合作** | 想基于 Mano-Action 训练自己的模型、共建基准 | **model@mininglamp.com** |
| **翻译** | 把 docs/*.md 翻译成中文/英文（对等补足） | 提 PR |

## 📌 子项目对应关系

贡献前请先找到正确的仓库，在错误的仓库提 PR 会被关闭并指引到正确位置：

| 你想改什么 | 去哪个仓库 |
| --- | --- |
| Mano-P 项目文档、README、架构图 | **本仓库**（Mininglamp-AI/Mano-P） |
| mano-cua CLI 工具 bug / 新功能 | [Mininglamp-AI/mano-skill](https://github.com/Mininglamp-AI/mano-skill) |
| Cider SDK 量化加速问题 | [Mininglamp-AI/cider](https://github.com/Mininglamp-AI/cider) |
| Mano-AFK 应用构建器问题 | [Mininglamp-AI/mano-afk](https://github.com/Mininglamp-AI/mano-afk) |
| Homebrew 安装问题 | [Mininglamp-AI/homebrew-tap](https://github.com/Mininglamp-AI/homebrew-tap) |
| HuggingFace / ModelScope 模型文件 | 在对应模型页提交 Issue |

## 🐛 Issue · Bug 报告

提交 Bug 时请尽量提供：

```
**环境信息：**
- OS: macOS 15.1 / Windows 11 / Ubuntu 22.04
- 芯片: Apple M4 Pro / Intel / ...
- 内存: 16GB / 32GB / 64GB
- mano-cua 版本: mano-cua --version
- 运行模式: Cloud / Local（带 --local）

**复现步骤：**
1. 运行 `mano-cua run "..."`
2. 预期：...
3. 实际：...

**控制台输出 / 截图：**
（粘贴或附上）
```

**安全提示**：提交前请确认截图中没有敏感信息（微信聊天、银行账户等）。必要时打码。

## 💡 Feature · 功能建议

```
**当前痛点：**
我想让 Mano-P 做 X，但现在只能做到 Y。

**建议方案：**
在 mano-cua run 里加一个 --xxx 参数，用来...

**替代方案（如果有）：**
也可以通过...实现，但不够优雅。
```

## 🔀 Pull Request 工作流

### 对外部贡献者

```bash
# 1. Fork 仓库到你自己的账号
gh repo fork Mininglamp-AI/Mano-P

# 2. 克隆 fork（origin 自动指向你自己的仓库）
git clone https://github.com/<你的用户名>/Mano-P.git
cd Mano-P

# 3. 添加上游 remote（方便同步原仓库更新）
git remote add upstream https://github.com/Mininglamp-AI/Mano-P.git

# 4. 创建特性分支（不要直接在 main 上改）
git checkout -b docs/add-quick-start-guide

# 5. 提交 & 推送
git add .
git commit -m "docs: add Chinese translation for quick-start.md"
git push -u origin docs/add-quick-start-guide

# 6. 发 PR
gh pr create --base main --head <你的用户名>:docs/add-quick-start-guide \
  --title "docs: 快速上手指南中文版" \
  --body "..."
```

### Commit Message 规范

我们遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>[optional scope]: <description>

[optional body]
```

**常用 type**：
- `docs` — 文档改动（README、md 文件）
- `fix` — Bug 修复
- `feat` — 新功能
- `perf` — 性能优化
- `refactor` — 重构（不改功能）
- `test` — 测试相关
- `chore` — 杂项

示例：
```
docs(quick-start): 补充本地模式常见坑
fix(cli): --local 模式下 MLX 路径找不到
feat(cider): 新增 W4A8 量化模式
```

### PR Checklist

- [ ] PR 标题清晰，描述具体改了什么
- [ ] 如果是 Bug 修复：附上复现步骤
- [ ] 如果是新功能：说明使用场景和收益
- [ ] 文档改动：Markdown 渲染正常（GitHub 预览确认）
- [ ] 所有新文件有对应的变更记录（CHANGELOG.md 如果适用）
- [ ] 没有误提交的 `.env`、密钥、临时文件

### Review 流程

1. **自动化检查**：CI 跑 markdown lint / 链接完整性
2. **人工 review**：至少一位 Maintainer 审查
3. **Feedback**：Maintainer 可能 request changes
4. **合并**：approve 后 squash merge 到 main

**不要在 PR 里 force push**——如果你需要修复 review 意见，正常 `git commit` + `git push` 即可，PR 会自动更新。

## 🏗️ 项目结构

```
Mano-P/
├── README.md                 # 英文项目主页
├── README_CN.md              # 中文项目主页
├── CHANGELOG.md              # 版本变更记录
├── LICENSE                   # Apache 2.0
├── CONTRIBUTING.md           # 本文档
├── CODE_OF_CONDUCT.md        # 行为准则
├── SECURITY.md               # 安全漏洞披露
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── quick-start.md        # 5 分钟快速上手
│   ├── architecture.md       # Mano-P 生态架构设计
│   └── training-methodology.md # Mano-Action 训练方法论
└── pics/                     # README 引用的图片资源
```

## 🤝 学术合作

Mano-P 团队欢迎：

- 基于 Mano-Action 训练框架的独立复现和改进
- 新基准测试数据集（GUI Grounding / CUA / BUA）
- 联合发表的论文（请先与我们沟通数据/模型权限）
- 企业内部系统的定制化模型训练咨询

联系：**model@mininglamp.com**（请在邮件中简要说明你的研究方向和预期）

## ❓ 有其他问题？

- 先翻 [README FAQ](README.md#-faq)
- 再搜 [GitHub Issues](https://github.com/Mininglamp-AI/Mano-P/issues)
- 还找不到答案？去 [Discussions](https://github.com/Mininglamp-AI/Mano-P/discussions) 开个新话题
