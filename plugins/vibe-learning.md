---
name: vibe-learning
aliases:
  - Vibe Learning
category: 插件与工具
description: 在本机浏览器用 Claude Code 边讲边画，支持分步图解、选中追问、复述纠错和保存思维模型。
tags:
  - tool
  - skill
  - learning
  - education
  - visual-learning
  - claude-code
repo: https://github.com/Tasihi89/vibe-learning
subpath: .
ref: a3c73c5c16fa22eee403c3c94f89847f91c055e7
version: 1.0.0
install_cmd: 'curl -fsSL https://raw.githubusercontent.com/Tasihi89/vibe-learning/main/install.sh | bash'
requires:
  - macOS
  - 已安装并登录 Claude Code
  - Node.js 18 及以上（安装器可准备独立版本）
reviewed: true
added: 2026-12-04
---

# vibe-learning

[GitHub 仓库](https://github.com/Tasihi89/vibe-learning) · [使用说明与界面截图](https://github.com/Tasihi89/vibe-learning/blob/a3c73c5c16fa22eee403c3c94f89847f91c055e7/README.md) · [上游 SKILL.md](https://github.com/Tasihi89/vibe-learning/blob/a3c73c5c16fa22eee403c3c94f89847f91c055e7/SKILL.md)

在浏览器里输入想学的问题，Claude 一边解释，一边画出概念之间的关系。应用在 macOS 本机运行，也可从 Claude Code 用 `/vibe-learning` 打开。

## 适用场景与核心能力

- **分步图解**。遇到有先后顺序的机制，图会随讲解逐步展开。术语旁边配有人话解释，便于沿着图自己往下推。
- **选中追问**。选一段没看懂的文字，追问会挂成旁边的备注。备注也可以展开成独立页面继续问。
- **复述纠错**。用自己的话讲一遍，Claude 会画出你理解的关系，指出哪里需要修改。改好的图可以存进「思维模型」。
- **回看学习路径**。目录和地图保留追问分支，重点页面可用颜色标记。

## 下载与安装（给其他项目 / Agent 用）

上游支持在 macOS 上通过 Claude Code 安装，也可在 Mac 终端运行下面的命令。安装器会放好浏览器应用和 Claude Code 的启动技能。[上游安装说明](https://github.com/Tasihi89/vibe-learning/blob/a3c73c5c16fa22eee403c3c94f89847f91c055e7/README.md#安装)

```bash
curl -fsSL https://raw.githubusercontent.com/Tasihi89/vibe-learning/main/install.sh | bash
```

## 依赖与使用说明

- 学习记录写在本机的 `~/.vibe-learning/`。回答由本机服务调用 Claude Code 生成，使用用户自己的 Claude Code 登录和额度。
- 当前上游后端是 Claude Code。仓库文档提供了将 `serve.mjs` 中的 `startAgent()` 改接 Codex 等命令行 AI 的开发入口。[后端适配说明](https://github.com/Tasihi89/vibe-learning/blob/a3c73c5c16fa22eee403c3c94f89847f91c055e7/AGENTS.md#换成别的-aicodex-等)
- 仓库采用 MIT 许可，卡片版本取自 [package.json](https://github.com/Tasihi89/vibe-learning/blob/a3c73c5c16fa22eee403c3c94f89847f91c055e7/package.json)。相关卡片见 [[teach]]。

## 个人使用记录

-