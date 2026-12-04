---
name: ui-ux-pro-max
category: 前端与设计
description: 从本地设计资料库检索样式、配色、字体、图表和交互准则，用于界面设计与审查。
tags:
  - skill
  - ui-ux
  - accessibility
  - design-system
repo: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
subpath: .claude/skills/ui-ux-pro-max
ref: a38d04c3d5c298c851dbe5e6ee1965ee3de42cb5
version: 2.15.0
install_cmd: npx ui-ux-pro-max-cli init --ai codex
requires:
  - Python 3（本地搜索）
  - Node.js（使用官方 CLI 安装时）
reviewed: true
added: 2026-11-23
---

# ui-ux-pro-max

> 仓库来源 · [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · [上游 SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/v2.15.0/.claude/skills/ui-ux-pro-max/SKILL.md)

从本地设计资料库检索样式、配色、字体、图表和交互准则，用于界面设计与审查。

## 适用场景与核心能力

- 针对产品和技术栈给出设计系统及组件建议。
- 按指定技术栈查询响应式、可访问性和交互细节。

## 下载与安装（给其他项目 / Agent 用）

上游仓库的技能目录是 `.claude/skills/ui-ux-pro-max`。在目标项目根目录运行下方命令后，Codex 的主技能入口位于 `.agents/skills/ui-ux-pro-max/SKILL.md`。

```bash
npx ui-ux-pro-max-cli init --ai codex
```

## 版本与更新

- 正式版为 `2.15.0`，GitHub Release 和 npm 的 `latest` 一致。发布于 2026-08-14（UTC+8），改进了设计资料检索、技术栈匹配和无障碍准则。[发布说明](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases/tag/v2.15.0) · [npm 包](https://www.npmjs.com/package/ui-ux-pro-max-cli/v/2.15.0)
- 截至 2026-11-29，上游 `main` 新增了按精确十六进制色值查找配色，并修正了查询脚本示例的路径和 AMOLED 主题识别。这些提交尚未随正式版发布。[配色查找](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/commit/8db36338810d0942567b97ce439affd1619fcf31) · [脚本路径](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/commit/72e5fc76a4f3eb37747dc472cb3091bd46e7752a) · [AMOLED 识别](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/commit/968fb3156775cd86f2b2be8652fa25971b9ecacd)

## 依赖与安全提示

- Python 3（本地搜索）。
- Node.js（使用官方 CLI 安装时）。
- 官方工具可按 Agent 类型安装。技能自带的设计资料查询通过本地 Python 脚本运行。

## 个人使用记录

- 2026-11-29，在 EasyChat 项目安装 `2.15.0` 的主技能，并通过本地设计系统查询验证。
