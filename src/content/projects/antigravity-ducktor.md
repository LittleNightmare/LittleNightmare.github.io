---
title: "Antigravity-Ducktor"
slug: antigravity-ducktor
published: 2026-12-21
draft: false
order: 96
description: "把 HKUSTDial/Ducktor 搬到 Google Antigravity 上的原生插件，支持 14 个 /duck* 科研命令，与 Claude Code、Codex、DeepSeek-Ducktor 共用同一套 .duck/ 工作区。目前处于早期阶段，欢迎提想法和反馈。"
image: "images/antigravity-ducktor.webp"
status: "published"
tags:
  - Antigravity
  - Ducktor
  - AI 科研
  - 插件
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/LittleNightmare/Antigravity-Ducktor"
  - label: "上游 Ducktor"
    icon: "material-symbols:link"
    value: "https://github.com/HKUSTDial/Ducktor"
---

## 项目简介

Ducktor 是一个面向 AI 科研的「学术导师」插件（基于 [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)），在综述、构思、提纲、写作、润色、自查等环节提供引导，并把决策、笔记和依据沉淀在项目的 `.duck/` 目录里。

Antigravity-Ducktor 是它的 [Google Antigravity](https://antigravity.google)（App / IDE / `agy` CLI）原生插件适配版。项目目前处于早期阶段，欢迎提 Issue、PR 或任何想法。

## 特点与区别

- 完整同步上游的 14 个 `/duck*` 命令、10 个 `library/` 技能、23 张经验卡片和科研手册。
- 默认按项目休眠，全局安装不打扰日常项目；也可以只挂载到单个科研项目，其他项目彻底零痕迹。
- 在 Antigravity 的 App、IDE 和 `agy` CLI 下原生可用，不用为了用 Ducktor 切到其他命令行。
- 与 Claude Code / Codex 上的原版 Ducktor 以及 DeepSeek Harness 上的 [DeepSeek-Ducktor](https://github.com/HKUSTDial/DeepSeek-Ducktor) 共用同一套 `.duck/` 目录，可无缝切换；可选兼容 DSH 的额外卡片和 `.duck/background.md` 约定。
- 运行时零依赖，只需要 Node.js >= 18。

## 快速安装

全局安装：

```bash
agy plugin install https://github.com/LittleNightmare/Antigravity-Ducktor/tree/main/plugins/ducktor
```

如果只想挂载到单个科研项目，可以克隆仓库后运行：

```bash
git clone https://github.com/LittleNightmare/Antigravity-Ducktor.git
cd Antigravity-Ducktor
node scripts/mount.mjs /path/to/your-research-project
```

卸载时用 `node scripts/unmount.mjs /path/to/your-research-project`，不会动 `.duck/` 里的内容。

安装后新开会话发送 `/duck` 查看命令，再用 `/duck on`（或 `/duck quiet`）按项目开启。详细配置和技术说明见 [README](https://github.com/LittleNightmare/Antigravity-Ducktor)。

## 相关链接

- 项目仓库：[LittleNightmare/Antigravity-Ducktor](https://github.com/LittleNightmare/Antigravity-Ducktor)
- 上游项目：[HKUSTDial/Ducktor](https://github.com/HKUSTDial/Ducktor)、[HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)
- 姊妹适配层：[HKUSTDial/DeepSeek-Ducktor](https://github.com/HKUSTDial/DeepSeek-Ducktor)
- 博客介绍：[Antigravity-Ducktor：把 AI 科研导师 Ducktor 带到 Google Antigravity](/posts/antigravity-ducktor/)

> 许可证：适配器代码与工具脚本为 MIT，同步自上游的内容为 CC BY-NC-SA 4.0。
