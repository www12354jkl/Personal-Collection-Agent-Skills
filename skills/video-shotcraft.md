---
name: video-shotcraft
aliases:
  - Video Shotcraft
category: 图像与视频
description: 用真实产品页面、镜头配方卡和 Remotion 制作电影感产品宣传片，也可单独制作动效镜头、选配音效或调整节拍。
tags:
  - skill
  - video
  - remotion
  - motion-design
  - storyboard
  - sound-design
repo: https://github.com/Vincentwei1021/video-shotcraft
subpath: .
ref: 28c4648da7ad101cfdce7dd0576d646dca8dc439
version: 1.0.0
install_cmd: npx skills add Vincentwei1021/video-shotcraft
requires:
  - Node.js 与 npm（Remotion 渲染、模板与工作台）
  - ffmpeg 与 ffprobe（抽帧检查与成片验收）
  - 按需使用 Puppeteer（采集页面）、uv（分析 BGM 节拍）或 Python 3（Freesound 音效工具）
reviewed: true
added: 2026-11-30
---

# video-shotcraft

[GitHub 仓库](https://github.com/Vincentwei1021/video-shotcraft) · [中文文档](https://github.com/Vincentwei1021/video-shotcraft/blob/28c4648da7ad101cfdce7dd0576d646dca8dc439/README_CN.md) · [上游 SKILL.md](https://github.com/Vincentwei1021/video-shotcraft/blob/28c4648da7ad101cfdce7dd0576d646dca8dc439/SKILL.md) · [镜头样片画廊](https://vincentwei1021.github.io/video-shotcraft/)

把网页或桌面产品的实际界面做成产品宣传片。完整流程覆盖页面素材采集、视觉定调、分镜、Remotion 动画、音乐踩点和成片验收。

## 适用场景与核心能力

- **制作完整产品片**。可用 Ink Press 模板替换截图、文案与品牌信息，也可由 Agent 自主创作，或与用户逐步确认视觉方向和分镜。
- **复用单个动效镜头**。在画廊挑样式，再按镜头配方卡定位对应的 Remotion demo，把运镜、卡片入场或界面转场适配到自己的素材。
- **处理已有视频的声音**。可单独查找 Freesound 音效候选、添加或替换音效，也可按音乐节拍对齐动效与转场。
- **交付后继续修改**。可输出 MP4 和 Remotion 源工程，在浏览器的动效工作台改镜头、字幕或音轨，也可按需导出可编辑的剪映草稿。

## 下载与安装（给其他项目 / Agent 用）

技能入口位于仓库根目录。以下是上游文档给出的安装命令。

```bash
npx skills add Vincentwei1021/video-shotcraft
```

## 依赖与使用说明

- Node.js 和 npm 用于渲染与工作台，ffmpeg 和 ffprobe 用于抽帧与验收。采集页面时按需使用 Puppeteer，分析 BGM 节拍时使用 uv，Freesound 音效工具使用 Python 3。
- 截图录制前可用演示数据替换页面里的客户或内部数据。Freesound 音效可按 CC0 或 CC BY 筛选，作品所用素材的许可与署名以各素材页为准。
- 仓库采用 Apache-2.0，卡片版本取自该提交的 [插件清单](https://github.com/Vincentwei1021/video-shotcraft/blob/28c4648da7ad101cfdce7dd0576d646dca8dc439/.claude-plugin/plugin.json)。上游已在 macOS 实测剪映草稿导出，Windows 导出尚未实测。
- 相关卡片见 [[remotion|Remotion]]。

## 个人使用记录

-