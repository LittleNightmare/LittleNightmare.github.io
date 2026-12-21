---
title: "Antigravity-Ducktor：把 AI 科研导师 Ducktor 带到 Google Antigravity"
published: 2026-12-21
description: "把 HKUSTDial/Ducktor 搬到 Google Antigravity 上的原生插件，聊聊在 Antigravity 下和其他 harness 的区别与想法。"
tags: [Antigravity, Ducktor, AI 科研, 插件]
category: 开发工具
image: ./images/antigravity-ducktor.webp
slug: antigravity-ducktor
---

# 简介

前阵子做了个小项目 [Antigravity-Ducktor](https://github.com/LittleNightmare/Antigravity-Ducktor)，把 [HKUSTDial/Ducktor](https://github.com/HKUSTDial/Ducktor) 适配到了 Google Antigravity（App / IDE / `agy` CLI）上。

Ducktor 本身是个面向 AI 科研的插件，基于 [Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)。它覆盖综述、构思、提纲、写作、润色和自查这些环节，但和常见的「直接帮我写论文」不太一样：它会在过程里把关键取舍和依据讲清楚，同时把笔记、决策和检查记录留在项目的 `.duck/` 目录里，方便回头查。

# 在 Antigravity 下和其他 harness 的区别

目前 Ducktor 有几个宿主版本：原版支持 Claude Code 和 Codex，面向 DeepSeek Harness（`dsh`）的是 [DeepSeek-Ducktor](https://github.com/HKUSTDial/DeepSeek-Ducktor)，Antigravity-Ducktor 则是 Google Antigravity 这一侧。

核心能力上各端保持一致：14 个 `/duck*` 命令、经验卡片和科研手册都直接同步自上游；数据格式也是同一套 `.duck/` 目录，同一个项目在 Antigravity、Claude Code、Codex、DSH 之间切换不用迁移。用 Claude Code / Codex 时装原版，用 DSH 时装 DeepSeek-Ducktor，在 Antigravity 这边装这个适配版就行。

在 Antigravity 里用起来，目前主要的区别和预期方向大概是这样：

- **不打扰日常项目**：默认按项目休眠，全局装了插件也不会在非科研项目里弹提示或创建 `.duck/`。如果想让非科研项目彻底零痕迹，也可以只挂载到指定的项目目录。
- **多端统一**：Antigravity 有 App、IDE 和 `agy` CLI，主力环境本来就在这边的话，不用为了用 Ducktor 专门切去别的命令行；后面也方便和 Antigravity 里的其他插件或工具一起配合。
- **兼容 DSH 约定**：可选兼容 DeepSeek-Ducktor 的额外经验卡片和 `.duck/background.md`，两边混用更顺手。

至于 hook 怎么写、目录怎么映射这些实现细节这里就不展开了，仓库 README 里都有。

# 安装与使用

最简单的是全局一行装：

```bash
agy plugin install https://github.com/LittleNightmare/Antigravity-Ducktor/tree/main/plugins/ducktor
```

装完在 Antigravity 里新开会话，发 `/duck` 能看到命令列表。默认是关着的，发 `/duck on` 或 `/duck quiet` 才会在当前项目开启陪伴式指导，`/duck off` 关掉。

如果只想在单个科研项目里用，可以按项目挂载：

```bash
git clone https://github.com/LittleNightmare/Antigravity-Ducktor.git
cd Antigravity-Ducktor
node scripts/mount.mjs /path/to/your-research-project
```

它会把插件装到 `<project>/.agents/plugins/ducktor/`，并自动写进 `.git/info/exclude`。之后想卸载，运行 `node scripts/unmount.mjs /path/to/your-research-project` 就行，不会动 `.duck/` 里的东西。其他可选配置可以看仓库 README。

# 还在早期阶段

项目目前刚起步，先跑通了基础适配和上游同步。在 Antigravity 下怎么把它的优势真正用起来，比如结合多端交互、配合其他插件或科研工具链，我自己也还在摸索。

如果试用过程中遇到问题，或者对在 Antigravity 下怎么把 Ducktor 做得更好有什么想法，欢迎去 GitHub 提 Issue / PR，或者直接在这里留言讨论。

# 致谢与链接

上游所有 `/duck*` 技能、常驻规则、经验卡片、手册、`library/` 技能库以及 `bin/duck.js` 的核心逻辑都来自 [HKUSTDial/Ducktor](https://github.com/HKUSTDial/Ducktor)，`library/skills` 上游来自 [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)。

许可证按目录区分：适配器代码和脚本为 MIT，同步自上游的内容为 CC BY-NC-SA 4.0。

- 仓库：[LittleNightmare/Antigravity-Ducktor](https://github.com/LittleNightmare/Antigravity-Ducktor)
- 本站项目页：[Antigravity-Ducktor](/projects/antigravity-ducktor/)
