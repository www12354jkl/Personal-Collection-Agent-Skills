---
name: archify
category: 图表与文档
description: 把需求、Mermaid 或代码库画成 10 类独立 HTML 图表，也可生成单页讲解、带解说步骤的演示，以及用于查看模块耦合和循环依赖的代码分析报告。
tags:
  - skill
  - diagram
  - architecture
  - explainer
  - visualization
  - html
repo: https://github.com/tt-a1i/archify
subpath: archify
ref: a0199aab7bc1e87821c286f9b297afb8f98894ec
version: 3.3.2
install_cmd: npx -y skills@latest add https://archify.si --skill archify
requires:
  - Node.js >=18 (运行 bin/archify.mjs)
reviewed: true
added: 2026-11-19
---

# archify

> 仓库地址：[tt-a1i/archify](https://github.com/tt-a1i/archify) · 官网：[archify.si](https://archify.si)（License: Apache-2.0）

把自然语言描述或代码仓库转换成布局校验过、可交互、离线可用的单个 HTML 图表或一页式 Explainer。

## 适用场景与核心能力

- **10 种交互图表**：`architecture`、`workflow`、`sequence`、`dataflow`、`lifecycle`、`erd`、`class`、`tree`、`timeline`、`waterfall`，支持深浅主题切换、路径高亮（Upstream/Downstream）、导出 PNG/SVG/WebM 及分享卡片。
- **一页式 Explainer**：结论先行，用多面板、表格、代码引用和可联动流程图把复杂问题讲清楚（可导出图片或打印 PDF）。
- **代码分析与演示**：Code Analysis 可从本地源码定位模块耦合、循环依赖和重构热点。Story 可在已有图表上添加分步讲解，并导出 MP4 或 WebM。
- **Architecture Delta**：支持对比 `base.json` 与 `head.json` 生成 PR/设计评审差异图。
- **内置交付门禁**：`node bin/archify.mjs finalize` 自动串联校验、严格检查与真实浏览器渲染检查。

## 下载与安装（给其他项目 / Agent 用）

> [!NOTE] 子目录说明
> 仓库根目录下真正的用户 Skill 位于 `archify/`（含 `SKILL.md` 与 `bin/archify.mjs`）；`.agents/skills/` 下还附带 `archify-review`、`archify-tuning` 等维护辅助 Skill。

### 方式一：通过 skills CLI 安装

```bash
# 安装到当前项目（加 --global 为全局安装，--copy 为复制而非软链接）
npx -y skills@latest add https://archify.si --skill archify --copy --yes

# 或在对话中直接让 Agent 读取官方安装指南：
# Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt
```

### 方式二：Git 稀疏检出（只拉取 `archify/`）

```powershell
git clone --depth 1 --filter=blob:none --sparse https://github.com/tt-a1i/archify.git _tmp_archify
git -C _tmp_archify sparse-checkout set archify
New-Item -ItemType Directory -Force -Path .agents/skills | Out-Null
Copy-Item -Recurse -Force _tmp_archify/archify .agents/skills/archify
Remove-Item -Recurse -Force _tmp_archify
```

## 依赖与安全提示

- **依赖**：需要 Node.js 环境运行 `bin/archify.mjs`，可用 `node <installed-path>/bin/archify.mjs doctor` 验证安装。
- **隐私/网络提示**：交付产物为离线 HTML，但 Skill 默认含低频版本更新检查（请求 `https://tt-a1i.github.io/archify/skill-updates/archify/stable.json`）；如需完全禁用网络检查，设置环境变量 `ARCHIFY_UPDATE_CHECK_DISABLED=1`。
- **版本来源**：本次使用官方发布包 `archify.zip`，已核对 GitHub 发布记录中的 SHA-256。[v3.3.2 发布说明](https://github.com/tt-a1i/archify/releases/tag/v3.3.2)

## 个人使用记录

- 2026-11-28：在 `D:\workspace\项目工程管理\.agents\skills\archify` 将项目版从 3.2.0 升至 3.3.2。`doctor` 通过，并用自带时序图样例验证了 HTML 生成和真实浏览器检查。
