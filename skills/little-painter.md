---
name: little-painter
aliases:
  - 小画家
  - little-artist
  - retro-character-portrait
category: 图像与视频
description: 面向人物与多画风图像生成的社区提示词整合技能与插件（小画家），收录 44 套同级画法（含 42 套社区画风、1 套用户参考图提炼画法与原版复古头像框架），按自然语言自动选择画风、景别（头像/半身/全身/场景/设定页）与比例，支持多风格逐张输出、参考图分工、局部修订及离线画风图册浏览。需要生成特定画风的人物插画、头像、设定页或改图提示词时使用。
tags:
  - skill
  - plugin
  - image-generation
  - illustration
  - prompt-writing
  - character
  - chatgpt
  - antigravity
  - codex
repo: https://github.com/vvvvvvvvvashhh/little-artist
subpath: .
ref: 6bdf926cd852f89c89bab1c0ddd44032694d2ff8
version: 2.2.0
install_cmd: agy plugin install https://github.com/vvvvvvvvvashhh/little-artist
requires:
  - 具备图像生成工具的宿主环境（ChatGPT / Codex / Antigravity 等；无生图工具时也可输出可复制提示词）
  - 联网检索能力（可选，用于核实既有原作角色外观，离线时自动退化为询问用户关键外观）
reviewed: true
added: 2026-12-04
---

# 小画家 · Little Painter（little-artist）

> 仓库地址：[vvvvvvvvvashhh/little-artist](https://github.com/vvvvvvvvvashhh/little-artist)（插件 ID：`retro-character-portrait` · 技能入口：`skills/little-painter/SKILL.md` · 版本：`2.2.0`）

人物优先的多画风生图提示词整合插件与 Agent Skill，内置 **44 套同级画法**（42 套社区热门画风 + 1 套用户参考图提炼画法 + 原版 21 节复古头像框架），按需加载单张风格卡与构图规范，不把整套提示词库硬塞进上下文。

## 核心能力与使用场景

- **44 套多画风独立覆盖**：涵盖潦草鼠绘、水彩、油画棒、赛璐璐、像素块、圆珠笔杂志风、版画/木刻、炭笔、拼贴、扁平 Q 版贴纸、中世纪/复古头像等，各画法独立保留线条与完成度差异。
- **画法与景别解耦**：同一套画风可自由搭配头像、半身、全身、场景插画、三视图/设定页以及自定义长宽比；多画风请求默认拆成独立单张逐张生成，避免单图混画。
- **可控工作流模块**：按需加载动作与机位（`pose-and-camera.md`）、表演与表情（`acting.md`）、多参考图职责分工（`reference-roles.md`）、局部修订与修手换衣（`repair.md`）、透明背景原生参数判定与纯白底退路（`output-policy.md`）。
- **离线画风目录与示例图册**：随包提供 `assets/catalog/index.html`（可搜索离线目录）、`assets/catalog/catalog.md` 与 4 张 44 风格初音未来对照图，支持按编号点画并附每套画法的作者与来源记录。

## 安装与部署（给其他项目 / Agent 用）

> [!TIP]
> 优先以**完整插件包**方式安装（保留 `assets/catalog/` 离线风格目录与 44 风格对照图）；仅用 `npx skills` 单装 `skills/little-painter` 时，`SKILL.md` 里的画法参考与核心流程仍可用，但上级 `../../assets/catalog/` 离线图册不会被一起复制。

### 方式一：Antigravity 插件安装（推荐，完整保留离线图册）

```bash
agy plugin install https://github.com/vvvvvvvvvashhh/little-artist
```

> Windows 若遇到 `agy plugin install` 重命名 `.install-*` 报 `Access is denied`，可浅克隆后直接复制到 `~/.gemini/config/plugins/retro-character-portrait` 再运行 `agy plugin validate` 校验：
>
> ```powershell
> git clone --depth 1 https://github.com/vvvvvvvvvashhh/little-artist.git "$HOME\.gemini\config\plugins\retro-character-portrait"
> agy plugin validate "$HOME\.gemini\config\plugins\retro-character-portrait" --json
> ```

### 方式二：Codex / ChatGPT 插件安装

仓库根目录自带 `.codex-plugin/plugin.json` 与标准 `plugin.json`（`skills: "./skills"`），可直接下载 ZIP 或按 [Codex 插件安装说明](https://developers.openai.com/plugins/build/plugins) 加载整包目录。

### 方式三：仅安装 Agent Skill（通用客户端）

```bash
npx skills add https://github.com/vvvvvvvvvashhh/little-artist --skill little-painter
```

## 依赖、许可与安全提示

- **纯文档资产，无执行风险**：全仓库仅包含 Markdown 规则、JSON 目录、HTML 离线索引与 SVG/WebP 图片，不含可执行脚本、Hook 或 MCP Server（`reviewed: true`）。
- **生图能力由宿主提供**：插件本身不内置图像生成后端；在 Antigravity 可配合宿主内置 `image-generator` 或外部生图技能（如 `gpt-image-2`）使用，无生图工具时也可让它直接输出组织好的自然语言提示词。
- **许可与版权提醒**：
  - 仓库根目录当前未提供单独的开源 `LICENSE` 文件，二次分发或商用前请先核对原作者说明与各风格卡内的出处记录（`references/sources.md`）。
  - `assets/catalog/gallery/` 下的 4 张初音未来画风对照示例图基于 Crypton Future Media, Inc. 2007 版权角色，采用 **CC BY-NC 3.0（非商业）** 协议，仅限非商用浏览与风格对照。

## 个人使用记录

-
