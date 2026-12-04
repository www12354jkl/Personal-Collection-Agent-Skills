---
name: codevault-sync
aliases:
  - obsidian-sync
  - 知识库同步
  - 开发日志同步
category: 工程与架构
description: 将代码仓库的代码改动、问题排查、架构决策或部署变更按规范同步写入 Obsidian CodeVault（D:\workspace\项目工程管理）的 devlog、ADR、架构/部署说明、思维导图与项目索引，并在新项目时按模板建档。
tags:
  - skill
  - obsidian
  - codevault
  - documentation
  - devlog
  - adr
repo: D:\workspace\LocalSkills
subpath: skills/codevault-sync
version: 1.0.0
install_cmd: Copy-Item -Recurse -Force D:\workspace\LocalSkills\skills\codevault-sync .agents\skills\codevault-sync
requires:
  - Obsidian CodeVault（D:\workspace\项目工程管理）
  - Git（可选，无 .git 时回退到会话与文件快照）
reviewed: true
added: 2026-12-04
---

# codevault-sync

> 本地源码：`D:\workspace\LocalSkills\skills\codevault-sync`

将当前代码仓库的开发改动、排障过程、架构决策与部署变化，按 `D:\workspace\项目工程管理\AGENTS.md` 规范同步沉淀到 Obsidian 工程库 `D:\workspace\项目工程管理`。

## 适用场景与核心能力

- **跨仓库自动匹配项目**：通过各项目 `README.md` 的 `repo:` / `remote:` frontmatter 定位 `projects/<项目名>/`；首次同步的新项目先确认命名再按 `_templates/` 初始化。
- **Git 与非 Git 双路径取证**：支持从 `git status` / `git diff` / `git log` 提取变更，也支持无 `.git` 目录的项目结合会话修改与文件时间戳同步，并如实记录验证范围。
- **按变更类型增量路由**：
  - 同日多次开发自动合并进当天 `devlog/YYYY-MM-DD.md`，不覆盖已有记录；
  - 架构选型变化递增编号新增 `decisions/NNN-标题.md`；
  - 局部更新 `architecture/`、`deploy/部署说明.md`、`思维导图.md`、`README.md` 与 `项目总览.md`，需要重绘交互图时联动 `archify` 或 `drawio-skill`。
- **分级确认与脱敏门禁**：日常 `devlog` 与增量补充直接写入；新建项目、废弃旧 ADR 或大改已有内容先向用户确认；落盘前检查并剔除明文密钥、Token 与含凭据的连接串。

## 安装与挂载（给其他项目 / 全局 Agent 用）

> [!TIP] 推荐用目录联接（Junction）全局挂载
> 这样在任意代码仓库开发完后，直接说“把这次改动同步到 Obsidian 库里”或调用 `/codevault-sync` 即可触发，且修改 `D:\workspace\LocalSkills` 中的源码立即同步生效。

### 方式一：全局挂载（推荐，所有工程通用）

```powershell
# Antigravity 全局（目录联接）
New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\skills\codevault-sync" -Target "D:\workspace\LocalSkills\skills\codevault-sync"

# 若同时使用 Claude Code，也可联接到 .claude/skills
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\codevault-sync" -Target "D:\workspace\LocalSkills\skills\codevault-sync"
```

### 方式二：复制到单个项目

```powershell
New-Item -ItemType Directory -Force -Path .agents/skills | Out-Null
Copy-Item -Recurse -Force D:\workspace\LocalSkills\skills\codevault-sync .agents\skills\codevault-sync
```

## 依赖与使用提示

- 依赖目标 Obsidian 仓库 `D:\workspace\项目工程管理` 及其 `AGENTS.md`、`_templates/`。
- `Git` 为可选依赖；无 `.git` 的工程会结合当前会话改动与文件修改时间采集证据。
- 如需同步重绘交互式 HTML 架构图 / 流程图，请确保项目或全局已安装 `archify`（或 `drawio-skill`）。

## 个人使用记录

- 2026-12-04：编写初版 `codevault-sync` 并收录入库。
