---
name: antigrative-dashboard
aliases:
  - antigravity-pulse
  - Antigrative Dashboard
category: 插件与工具
description: 在 Antigravity 模型选择器旁实时展示生成速率（tok/s）、缓存命中率、上下文占用与 5 小时 / 周共享额度，支持多账号用量隔离、Remote-SSH 与中英繁切换，覆盖桌面 App、独立 IDE 与 CLI 状态栏。需要监控 Antigravity Token 吞吐量与额度消耗时使用。
tags:
  - plugin
  - antigravity
  - dashboard
  - token
  - quota
  - monitoring
repo: https://github.com/ATtacK030130/antigrative-dashboard
subpath: .
ref: d2c858bb7185c0eebd51241b387f7f96998452bf
version: 0.9.20
install_cmd: python manage.py install
requires:
  - Python 3.10+
  - Antigravity Desktop (2.21.1+，已实测 2.36.0) / 独立 Antigravity IDE / CLI (Node.js 20+)
reviewed: true
added: 2026-11-19
---

# Antigrative Dashboard

> 仓库地址：[ATtacK030130/antigrative-dashboard](https://github.com/ATtacK030130/antigrative-dashboard)（插件 ID：`antigravity-pulse`，License: MIT）

紧凑型 Antigravity Token 吞吐量与额度监控插件：缩略指标常驻在模型选择旁，鼠标悬停展开详情，数据全部通过本地回环接口读取，不向外上传采集数据。

## 核心能力与适配宿主

- **核心监控指标**：当前会话加权与最近一次请求 `tok/s`、缓存读取/命中率、当前上下文占用估计、消耗预测，以及 Gemini / Claude & GPT 分组 5h 与周额度及重置倒计时（`v0.9.20` 强化周额度估算防抖与多账号统计隔离，默认按当前账号展示，未归属历史归入「本地全部」）。
- **支持子代理、远程与多层级**：主对话与子代理（subagent / Teamwork）分别展示统计并做请求去重汇总，切换对话自动刷新统计，支持 App SSH Host / IDE Remote-SSH（`v0.9.17+`），跟随宿主深浅主题并持久保存语言切换。
- **三种宿主模式**：
  - **Antigravity 桌面 App**（Windows / Linux / macOS，`2.21.1+`，本机已实测 `2.36.0`）
  - **独立 Antigravity IDE**（通过 Release 的 `.vsix` 安装；VS Code 等编辑器里的 Antigravity 扩展暂未兼容）
  - **Antigravity CLI 状态栏**（需 Node.js 20+，展示上下文、会话 Token、缓存命中率、估算速率 `≈ t/s`、花费与分组额度；内置 `#usage` / `#用量` 零额度查询命令与 `python manage.py usage-cli`）

## 下载与安装（给后续设备 / Agent 用）

> [!WARNING] 注意事项
> 1. **区分宿主**：安装前先确认目标机器装的是 **桌面 App**、**独立 IDE** 还是 **CLI（`agy`）**，三者安装命令不同。
> 2. **保留目录或使用发布包**：桌面 App / CLI 模式可使用 GitHub Releases 的 `antigrative-dashboard-<version>.zip`（附 `.sha256` 校验文件）或克隆仓库安装；已有 `v0.9.1+` 桌面端也支持通过插件菜单 **⋯ → Check for updates** 在线检查升级。
> 3. **调试端口**：Antigravity Desktop 2.33.0+ 及独立 IDE 需要 `--remote-debugging-port=0 --remote-debugging-address=127.0.0.1`；桌面版 `manage.py install` 会自动配置快捷方式/启动器。

### 方式一：桌面 App（Windows PowerShell）

```powershell
# 从仓库克隆安装，或解压 GitHub Releases 的 antigrative-dashboard-0.9.20.zip 后运行：
git clone https://github.com/ATtacK030130/antigrative-dashboard.git
cd antigrative-dashboard
python manage.py install
# 或者运行：.\install.ps1
# 检查状态：python manage.py status
```

> Linux / macOS 将 `python` 换为 `python3`（或运行 `sh install.sh`）；升级覆盖安装会保留现有统计与偏好设置，完成后完全退出并重开 Antigravity 即可生效。

### 方式二：Antigravity CLI 状态栏

```bash
python manage.py install-cli
# 预览效果：node cli/statusline.mjs --preview --language zh-CN
# 自检诊断：node cli/statusline.mjs --doctor
# 查看用量：python manage.py usage-cli --watch
```

### 方式三：独立 Antigravity IDE

1. 从 [GitHub Releases](https://github.com/ATtacK030130/antigrative-dashboard/releases/latest) 下载对应版本的 `.vsix`（如 `antigrative-dashboard-ide-0.9.20.vsix`），在 IDE 扩展页选择「从 VSIX 安装」（或使用 `ide/manage.py install`）。
2. 为 IDE 启动快捷方式末尾追加参数：`--remote-debugging-port=0 --remote-debugging-address=127.0.0.1` 并重启。

## 依赖与安全提示

- 桌面 App 与 IDE 无第三方 pip / npm 依赖，后台复用应用自带 Node.js；安装器脚本需 **Python 3.10+**。
- 仓库内包含平台适配、sidecar 注入及快捷方式修改脚本（如 `manage.py`、`install.ps1`），已审阅 `v0.9.20` `manage.py` 安装逻辑并核对官方 Release SHA-256 校验值；后续跨版本升级或在新环境运行前仍建议核对 `.sha256` 校验文件。

## 个人使用记录

- 2026-11-30：Windows Antigravity Desktop 2.36.0 实机从 `v0.9.19` 升级至 `v0.9.20`（`runtime` 模式，SHA-256 校验通过，通过 `python manage.py install` 覆盖升级）。 
