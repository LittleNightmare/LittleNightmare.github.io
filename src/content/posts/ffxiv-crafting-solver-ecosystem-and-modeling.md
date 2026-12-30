---
title: "《最终幻想XIV》（7.5x）能工巧匠求解器生态、形式化数学建模与下一代技术演进研究"
published: 2026-12-30
description: "系统审计 FFXIV 7.5x 能工巧匠确定性宏、高难专家配方与禁断配装求解器生态，建立混合状态空间、TMDP 与鲁棒 Bellman 形式化数学模型，并提出下一代 NNUE + 选择性 DP-UCT + IQN 融合架构与演进路线图。"
tags: [AI 调研, FFXIV, 能工巧匠, 组合优化, 强化学习, 运筹学]
category: AI 调研
author: "Gemini 网页版 Neon Deep Research（LittleNightmare 整理收录）"
sourceLink: "https://share.gemini.google/0RGe4O8RShzO"
slug: ffxiv-crafting-solver-ecosystem-and-modeling
---

> [!NOTE]
> 本文由 AI（Gemini 网页版 Neon 的 Deep Research）生成，经本人筛选后收录在「AI 调研」分类中，仅作资料留存与参考。原文分享链接：[share.gemini.google/0RGe4O8RShzO](https://share.gemini.google/0RGe4O8RShzO)。

截至《最终幻想XIV》（FFXIV）7.5x 版本（含 7.21–7.51 宇宙探索及 7.41 新增状态机制），能工巧匠（Disciples of the Hand, DoH）求解器生态已形成清晰的双轨格局：在确定性宏生成领域，以 Raphael（`raphael-rs`）、Thiria Optimo 与商业插件 Drakos 内置引擎 Rapidium 为代表的精确组合优化求解器，凭借帕累托前沿分桶支配剪枝与紧致上下界动态规划，已全面取代早期遗传算法与纯蒙特卡洛搜索，基本触及常规配方的最优性天花板；而在随机高难专家配方（Expert Recipes）与宇宙探索限时任务领域，生态正处于从人工启发式规则向“神经价值逼近 + 在线随机树搜索 + 符号安全护盾与精确稳赢接管”的神经符号融合范式跃迁的关键窗口期。在开源实证基准中，`Loskh/CraftZero` 通过 376 万参数的分解价值残差网络、Gumbel Sequential Halving 随机树搜索以及改编自 Raphael 的 $O(1)$ 符号证书接管机制，在其项目自测的 6 档满级高难面板上将实战达标率较纯策略网络平均提升 23.39 个百分点（满禁断 BiS + 食药专家档位达 98.47%，18 例冻结 `val_7x` 基准达 87.08% 且零炸锅、零丢稳赢）。需要明确界定证据边界的是，公开可访问渠道中暂未查获社区项目 `extrant/SirenCraft` 与 `icexiv/icexiv-craft`（及其 56 配方 / 19 高难评测集 `icexiv/craft-solver-bench`）的完整源码说明或独立可复现跑分表——公开仓库仅证实开发者 `extrant` 维护有基于 Minimax 与 Alpha-Beta 剪枝的九宫幻卡求解器 `TTC_Siren`，以及 `icexiv-data` 数据解析模块被集成于 `AzurIce/xiv-companion` 中。因此，本报告不对上述未公开核验项目的具体胜率作任何推测，而是严格依据其技术路线特征及对应顶会顶刊文献展开第一性原理的算力、深度与理论边界推演。[^0]

从数学本质审视，FFXIV 生产系统并非单一优化模型，而是由五类紧密耦合的运筹学（OR）与序贯决策难题交织构成的复合基准测试床：确定性宏求解对应带非线性资源扩展函数的资源受限最短路（RCSPP）与多目标词典序搜索；100% 抗低品质与未知服务器球色概率对应 $(s, a)$-矩形及 $s$-矩形鲁棒马尔可夫决策过程（RMDP）；高难专家配方在不可避免死胡同（耐久归零）约束下最大化多档品质达标概率，精确映射至目标阈值风险 MDP、带死胡同目标导向 MDP（MAXPROB / iSSPUDE）与随机最安全最短路（S3P）；在有限耐久下等待“高效/高品质”球色的机会博弈同构于带期限动态随机背包（DSKP）；而宇宙探索特有的 45 秒实时倒计时技能“素材奇迹”（Material Miracle）则将离散回合制决策耦合进了连续物理时间维度，构成典型的时间依赖 MDP（TMDP）。基于上述数学映射以及跨领域（《杀戮尖塔 1 & 2》、国际象棋 NNUE、2048、MMORPG 战斗循环、工业调度、能源储能与化学逆合成）的工程边界实证，下一代 FFXIV 求解器的核心进步空间已收敛为七大可落地方向：融合亚微秒级 NNUE 后状态估值、符号安全护盾与选择性 DP-UCT 树搜索以突破延迟—深度瓶颈；引入隐式分位数网络（IQN）与 S3P 条件成本准则攻克非线性 HQ 悬崖曲线；采用闭式 $s$-矩形鲁棒备份对冲球色概率估计偏差；基于 TMDP 显式建模 45 秒连续时钟；借助 BOA*、受限宽度缓存多值决策图（MDD）与自动化模拟支配验证消除确定性求解内存墙与剪枝缺陷；构建跨范式统一开源基准；最终向“魔晶石禁断配装—食药—手法/策略”双层联合优化演进。[^1]

## 一、FFXIV 7.5x 能工巧匠求解器生态与完整技术组合审计

### 1.1 确定性宏求解器的代际跃迁：从元启发式到帕累托分支定界

FFXIV 常规配方与绝大多数非高难满级绿装的核心工程目标，是在给定玩家三维属性（作业精度、加工精度、制作力 CP）、初始品质与食药增益的条件下，合成一条确定性技能序列（游戏内单宏上限 15 行，增益类技能动画锁约 2 秒，作业与加工类技能约 3 秒），在保证 100% 完工的前提下依次优化最终品质、总步数与总耗时。过去十余年间，中、英、日三大社区在该赛道经历了三代清晰的算法范式更迭。[^2]

第一代求解器以元启发式随机搜索与浅层抽样为主导。早期奠基项目包括基于 Python `DEAP` 演化计算库的 `lokyst/ffxivcraftopt`（及其 Web 前端 `doxxx/ffxiv-craft-opt-web`）、维护至 2025 年 12 月的纯蒙特卡洛与单点变异求解器 `dazemc/ffxiv-craft`、Teamcraft 早期基于遗传算法的 `ffxiv-teamcraft/crafting-solver`（已于 6.0 晓月之终途后停止更新，当前社区主要将 Teamcraft 用作手工调优与手法分享模拟器），以及同样采用遗传算法的 `Vikingeets/advancedtouch`。此外，日本竞技编程社区开发者 `amylase`（Shigure-Hash@Typhon，亦为 AtCoder 难度模型作者）构建的 Rust/WASM 求解器 `ffxiv-crafter-rust` 在宏生成模块中采用模拟退火（Simulated Annealing），试图寻找能在任意球色变化下稳定运行的宏；`alostsock/craftingway` 则基于 Rust/WASM 与 Web Workers 实现了单人蒙特卡洛树搜索（MCTS）配以硬编码剪枝逻辑，并主动剔除仓促加工与高速制作等随机技能以压缩分支因子；而 `WorkingRobot/Craftimizer` 早期以 C# / .NET 8 硬件加速遗传 MCTS（Genetic MCTS）切入 Dalamud 游戏内实时提示场景。这类元启发式方法的共同短板在于缺乏最优性证明：当玩家属性贴近版本门槛或循环超过 20 步时，随机搜索容易陷入局部极值，资深玩家手搓或精确求解器往往可进一步省下 2–5 步，或在更低初始品质下达成 100% HQ。[^3]

第二代求解器开始引入结构化动态规划与启发式图搜索。例如 `ging3399/ffxiv-crafting-guide` 将耐久损耗折算为等效 CP 成本，把原问题拆解为进展子序列 DP 与品质子序列 DP 两段分别求解，最后再在耐久约束下合并排程；中文社区装机量极高的桌面与 Web 模拟器 `Tnze/ffxiv-best-craft`（BestCraft，含繁体衍生分支 `Isla-Liu/ffxiv-best-craft-zhtw`）在 v0.5.8 版本移植了 `RikaKagurasaka/xiv_craft_solver` 的剪枝广度优先搜索（BFS）算法并接入 Rust 模拟库 `ffxiv-crafting`。根据社区玩家在 6.x 满级配方上的实测反馈（Reddit 对比报告），BestCraft 原生 BFS 虽显著优于早期遗传算法，但在极限属性边缘仍会被第三代精确引擎反超（例如同一属性下 BestCraft 解得 19 步对比精确引擎 17 步，或在 29 步达到 11,185/12,000 品质对比精确引擎 30 步达到 11,283/12,000）。顺应这一趋势，BestCraft 在后续版本（如 v0.21.0+）中已直接内嵌 Raphael 求解器内核。[^4]

第三代确定性求解器以开源的 `KonaeAkira/raphael-rs`（Raphael XIV，Web 端已更新至 v0.29.3）、闭源的 `Thiria Optimo`（v7.58）与商业化自动化插件 `drakos-gg/drakos` 内置 Rust 引擎 `Rapidium` 为标杆，正式确立了“可证最优精确搜索”的统治地位。Raphael 将求解目标严格定义为三层词典序：优先最大化截断品质 $\min (q_T, Q_{\mathrm{target}})$，其次最小化宏步数，最后最小化总秒数（将秒数设为第二优先级的 `DurationLbSolver` 仍在 Issue #154 追踪演进）。其核心架构由 `FinishSolver`（进展完工可行性判定）、`QualityUbSolver`（松弛精确进展耦合以预计算各状态品质上界）、`StepLbSolver`（最小步数下界预计算）以及主搜索循环中的帕累托最优最佳优先分支定界（Best-First Branch-and-Bound / A*）共同构成。面对高维帕累托支配检验瓶颈，Raphael 以“当前进展值 + 各增益计时器最高 1–3 比特”构造桶键（Bucket Key），并在桶内利用 SIMD 指令加速帕累托支配过滤；在 v0.21.0 与 v0.25.0 版本中又相继引入并行预计算、主循环多线程并行化、互斥状态剪枝（剔除 `StepLbSolver` 中同时存在改革与崇敬的冗余状态）与冗余状态压缩。更为关键的是，Raphael 提供“Ensure 100% reliability”对抗式 DP 层以防范理论最坏的“最高品质 → 低品质砸中比尔格的祝福”链路，并凭借“进展后置（Backload Progress）”选项使许多原本易因“大进展（Malleable）”提前完工而失败的宇宙探索 A 级 EX 任务实现了稳定宏化。其主要工程局限在于同时开启“最小步数 + 100% 可靠 + 专家技能（专心致志 / 快速改革）”时，浏览器 WASM 版本容易撞上 4 GB 内存上限，必须切回原生二进制版本。与之并行的 `Thiria Optimo` 采用本地两阶段确定性求解（先搜得可行解，再进入 Validating 阶段收窄搜索空间证明步数最短），但默认完全忽略球色波动（因此比尔格遭遇 4% 概率低品质链路时仍存在约 0.5% 失手风险）；商业套件 `Drakos` 的官方资料介绍其 Rust 引擎 `Rapidium` 同样采用最佳优先分支定界搜索最短步数，并在检测到高品质/最高品质时支持实时重算（据厂商更新日志宣称，红/彩球重解提速最高达 20 倍）。与此同时，`Craftimizer` 通过 `Raphael.Net`（Rust/C# FFI 绑定）支持红/彩球每步重算，`PunishXIV/Artisan` 亦将 `raphael-rs` 作为子模块直接集成，使 Raphael 成为整个确定性宏生态的事实底层标准。[^5]

### 1.2 随机高难专家配方求解器生态与范式审计

高难专家配方自 5.21 重建伊修加德推出，一路演进至 7.21–7.51 宇宙探索 EX+ 系列，彻底颠覆了确定性宏的建模前提：配方移除最高品质与低品质，引入高品质、好兆头、安定、结实、高效、大进展、长持续以及 7.41 新增的强韧（Robust）等 7–9 种随机状态，并大幅抬升进展与品质总量，迫使玩家必须围绕高速制作（50% 基础成功率、500% 效率）、仓促/大胆加工（60% 成功率、0 CP）与秘诀（高品质回复 20 CP）展开动态随机博弈。这一高分支随机序贯决策问题在社区中分化出五类技术路线。[^6]

第一类是**纯手写规则启发式**，代表为 Dalamud 平台下载量超过 657 万次（2026 年 12 月更新至 v5.0.5.0）的 `PunishXIV/Artisan` 内置 `ExpertSolver`。手写规则具备零延迟与游戏内原生执行的工程便利，但面对 7.x 新增技能（如 `Trained Perfection` 匠心独运与 `Daring Touch` 大胆加工）及宇宙探索特化球色池时，人工规则分支组合爆炸且极易遗漏边界交互。GitHub Issue #215 详细记录了其典型策略失误，包括“开局坚信 + 崇敬 + 匠心独运后为了等待大进展反复观察直至崇敬过期”“在结实球下连续释放仓促而非已激活的大胆加工”“0 层内静时浪费阔步配合匠心独运”等；在 Issue #221 功能请求中，用户反馈 Artisan 内置高难求解器在宇宙探索 EX+ 限时任务（如 Lightweight Resin Fiber）上的完成率约 80%，而手动照搬 Thiria Expert 可达约 99%（须注明该对比源自社区用户体感汇报，而非同种子受控基准评测）。[^7]

第二类是**早期浅层期望树与纯无模型 RL 探索**。早期代表 `SecondReality/Goobbue` 将 JavaScript 模拟器移植至多线程 C++ 实现 Expectiminimax 搜索，作者测算单步最坏分支因子高达 24 × 2 × 4 = 192（前瞻 4 步即达 192⁴ ≈ 13.59 亿个节点），被迫完全删去球色分支以将单步分支降至 48，方才推进至 5–6 步前瞻；日服 `Shigure-Hash` 的高难顾问模块（Advisor）基于 Rust/WASM 采用迭代加深深度优先搜索（ID-DFS）给出单步推荐；`tesu/byregot-bot` 曾尝试在 Python 中用纯无模型 Q-Learning 求解 1–35 级配方，但在缺乏搜索支撑与精细奖励塑形的情况下迅速坍缩为“全程只按模范制作”，NGA 中文社区的多名开发者同样报告纯无模型 RL 在高难稀疏终局奖励下难以稳定收敛。[^8]

第三类是**在线实时概率评估与黑盒步进助手**，以英语社区最常用的闭源 Web 求解器 `Thiria Expert`（Thal's Tools）为代表。虽然其核心算法未开源，但官方文档披露了清晰的行为规格：起手阶段以 1% 精度（后续步进以约 3% 精度）实时评估当前局面的综合达标概率，完整覆盖 7.x 专家技能、Phase 9+ 宇宙/莫雯主手 1.75× 高品质加成及宇宙技能 `Stellar Steady Hand`；一旦检测到当前状态存在不受未来球色影响的必胜收尾路径，界面即弹出固定序列（“Solution Found”确定性宏接管）；反之若判定常规达标已无数学可能，则切换至“恐慌回退模式（Panic Fallback）”，转而最大化高品质下施放比尔格的祝福的概率。其核心局限在于完全排除 45 秒实时钟技能 `Material Miracle`，且高度依赖玩家手动切屏录入每一步球色与技能成败。[^9]

第四类是**神经符号融合与深度树搜索范式**，代表当前开源与商业自动化领域的最高工程水准，核心项目为开源的 `Loskh/CraftZero` 与闭源商业插件 `Drakos` 的高难求解模块。`CraftZero` 打造了完整的纯 Rust 独立推理栈（11 个 crate，主体代码采用 AGPL-3.0、权重与数据采用 CC BY-NC-SA 4.0、Raphael 组件保留 Apache-2.0）：其神经网络 `cz-v4.1`（`exit44_soup.safetensors`，fp32 精度 15.06 MB，3,763,754 参数）接收 131 维编码器 C 特征（深度整合当前状态与 Raphael 预计算特征），通过 6 层 512 维残差块（ResNet-MLP）输出 38 个动作先验与分解式三元价值头——达标概率 `p_success`、剩余步数 `rem_steps` 与期望品质比 `expected_quality_ratio`（步数惩罚系数 0.001，剩余步数归一化尺度 60.0）；在线搜索层运行带竞技场内存池、置换表与树复用（`advance_root_any`）的 **Gumbel Sequential Halving Chance-Node MCTS**（默认预算 512 次模拟，可通过本地 HTTP API 在 1–2048 间调节）；底层同时嵌入扩展版 Raphael `FinishSolver` / `QualityUbSolver` / `StepLbSolver`（搭配槽位差分 + 进展字典 + 并行 Zstd 的 `CZSC0003` 持久化磁盘缓存，磁盘占用缩小约 4 倍），由 `FinishSolver` 提供 $O(1)$ 严格零炸锅动作掩码，并由 `StrictHandoffController` 在检测到 `robust_dominated` 稳赢状态时无缝移交确定性 Raphael 宏收尾。训练流程采用多轮专家迭代（ExIt）：首轮以无权重 Raphael 证书 + 启发先验 + 96 预算 MCTS 冷启动，经 128 预算教师轨迹再生成后，进入 512 预算的 ExIt 自博弈微调（每轮混合 30% 固定教师样本并对历史自博弈数据施加 0.75/轮的年龄衰减）。闭源商业套件 `Drakos` 的官方文档则描述了高度相似的高难神经符号设计：其先在数亿步模拟步骤上以强化学习训练神经网络应对随机球色，一旦检测到必胜路径立即切换至精确求解器接管；而在其采集与收藏品调度管线中，进一步采用了两阶段求解加离线编译**紧凑决策图（Compact Decision Diagram）**实时查表，以及用于 GP / 强心剂跨节点分配与采集循环（Firebrand）的**逆向归纳（Backward Induction）**。[^10]

第五类是**轻量 NNUE 后状态估值 + 浅层精确 Expectimax 范式**（对应社区广泛讨论的 `extrant/SirenCraft` 技术组合，以及 `icexiv/icexiv-craft` 在局部树搜索方向的工程实践）。如前文声明，公开渠道未能获取上述两仓库的源码与独立测试数据，因此不引用未核验跑分；但从算法组合本身审视，“NNUE 式后状态（Afterstate）价值网络 + 约 1 微秒级 CPU SIMD 推理 + 浅层精确 Expectimax + TD(λ) 近似价值迭代”是源自计算机将棋/国际象棋 Stockfish NNUE 与 2048 顶级 AI 的经典高效范式。该路线将估值定义在“动作结算完毕、下一球色尚未揭晓”的后状态 $s_t'$ 上，直接把随机球色维度从神经网络输入中剥离，并借 int8/int16 量化与 AVX2/AVX-512 指令将单局面估值压缩至微秒级——比 `CraftZero` 376 万参数 fp32 ResNet 的单次模拟综合耗时（约 140.6 微秒）快两个数量级。然而，若缺乏选择性剪枝与符号护盾，均匀全宽 Expectimax 仍会被单层约 42 倍的有效随机分支锁死在 2–3 层深度以内，并在低概率死胡同边界缺乏硬性零炸锅保证（详见第五章定量建模）。[^11]

### 1.3 魔晶石禁断配装优化与生态全景技术组合审计

在制作循环求解之外，能工巧匠的另一大核心优化战场是**装备选型、魔晶石禁断镶嵌（Pentamelding）与食药配置**。FFXIV 生产三维属性呈现出显著的非对称边际收益：作业精度属于离散阶梯阈值（Breakpoints，超出完工步数线后的溢出作业精度收益为零），CP 具备全局最高边际效用（直接决定循环长度与高耗蓝爆发组合），加工精度则需与 HQ 垫品质成本及高难上限动态平衡；与此同时，非安全孔禁断采用无保底的几何概率碎裂机制，高阶奇偶数型魔晶石（如 7.x 的 XI/XII 型）市场价差巨大。[^12]

对比手法求解的突飞猛进，配装优化生态明显滞后。历史上仅 `KaneTW/FFXIVBisSolver`（C# + GLPK 后端）曾将装备与魔晶石选型严谨建模为混合整数线性规划（MILP）并支持属性档位阈值（多数场景在 10 秒内求解，个别复杂约束耗时长达约 20 分钟），但其主要面向早期战斗职业且未延续至 7.x 生产体系。当前玩家常用的 `XIVGear`、`Etro`、`Teamcraft`、`FF14俺Tools` 以及 `Drakos` 的 Etro 链接自动镶嵌功能，本质上仍是“人工表格凑阈值 + 外部导入执行”。全社区尚未落地打通“外层魔晶石/食药金币成本 MILP — 内层精确宏步数或高难达标率 Oracle”的端到端双层联合优化器。[^13]

<figure class="adaptive-svg-chart">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 620" width="920" height="620" role="img" aria-label="FFXIV 7.5x 能工巧匠求解器生态技术路线、代表项目与能力盲区全景审计" font-family="-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans SC', sans-serif">
  <rect x="0" y="0" width="920" height="620" rx="16" fill="var(--chart-bg)" stroke="var(--chart-border)" stroke-width="1.5"/>
  <text x="32" y="42" font-size="18" font-weight="700" fill="var(--chart-title)">FFXIV 7.5x 能工巧匠求解器生态技术路线、代表项目与能力盲区全景审计</text>
  <text x="32" y="66" font-size="12.5" fill="var(--chart-muted)">按三大核心求解赛道盘点：已落地的核心算法组合 vs 全社区尚未突破的工程与理论空白</text>
  <line x1="32" y1="78" x2="888" y2="78" stroke="var(--chart-border)" stroke-width="1"/>
  <!-- Column Headers -->
  <text x="32" y="102" font-size="11.5" font-weight="700" fill="var(--chart-muted)">赛道与代表项目</text>
  <text x="252" y="102" font-size="11.5" font-weight="700" fill="var(--chart-teal-text)">已落地成熟技术组合</text>
  <text x="584" y="102" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)">尚未突破的能力盲区 / 下一代方向</text>
  <!-- Row 1: Deterministic -->
  <rect x="32" y="112" width="196" height="136" rx="10" fill="var(--chart-blue-bg)" stroke="var(--chart-blue-border)" stroke-width="1.2"/>
  <text x="46" y="136" font-size="13.5" font-weight="700" fill="var(--chart-blue-text)">确定性宏求解器</text>
  <text x="46" y="158" font-size="11.5" font-weight="600" fill="var(--chart-text)">Raphael / Thiria Optimo</text>
  <text x="46" y="176" font-size="11.5" fill="var(--chart-muted)">Drakos / Teamcraft / Artisan</text>
  <text x="46" y="204" font-size="11" fill="var(--chart-text)">• 品质与步数可证最优</text>
  <text x="46" y="222" font-size="11" fill="var(--chart-text)">• Rust + WASM / 分支定界</text>
  <text x="46" y="240" font-size="11" fill="var(--chart-muted)">• 覆盖全版本常规与 EX 任务</text>
  <rect x="240" y="112" width="320" height="136" rx="10" fill="var(--chart-teal-bg)" stroke="var(--chart-teal-border)" stroke-width="1.2"/>
  <text x="254" y="134" font-size="12.5" font-weight="700" fill="var(--chart-teal-text)">最佳优先分支定界 + 精确 DP 证书</text>
  <text x="254" y="156" font-size="11.5" fill="var(--chart-text)">• A* + 帕累托分桶 SIMD 支配剪枝</text>
  <text x="254" y="176" font-size="11.5" fill="var(--chart-text)">• QualityUb / StepLb / Finish 精确 DP</text>
  <text x="254" y="196" font-size="11.5" fill="var(--chart-text)">• 对抗式 100% 抗低品质 DP 层</text>
  <text x="254" y="216" font-size="11.5" fill="var(--chart-text)">• Rapidium 含红/彩球重解与稳赢接管</text>
  <text x="254" y="236" font-size="11" fill="var(--chart-muted)">• 常规/进展后置 EX 任务事实标准</text>
  <rect x="572" y="112" width="316" height="136" rx="10" fill="var(--chart-orange-bg)" stroke="var(--chart-orange-border)" stroke-width="1.2"/>
  <text x="586" y="134" font-size="12.5" font-weight="700" fill="var(--chart-orange-text)">内存墙与耗时优先求解缺口</text>
  <text x="586" y="156" font-size="11.5" fill="var(--chart-text)">• 全选项开启时 WASM 易触 4 GB 内存墙</text>
  <text x="586" y="176" font-size="11.5" fill="var(--chart-text)">• 秒数优先 DurationLbSolver 尚未落地</text>
  <text x="586" y="196" font-size="11.5" fill="var(--chart-text)">• 手写支配剪枝仍需形式化自动验证</text>
  <text x="586" y="216" font-size="11.5" fill="var(--chart-text)">• BOA* / 受限宽度缓存 MDD 为升级路径</text>
  <text x="586" y="236" font-size="11" fill="var(--chart-muted)">• 需补齐最短耗时双目标前沿</text>
  <!-- Row 2: Stochastic Expert -->
  <rect x="32" y="260" width="196" height="144" rx="10" fill="var(--chart-purple-bg)" stroke="var(--chart-purple-border)" stroke-width="1.2"/>
  <text x="46" y="284" font-size="13.5" font-weight="700" fill="var(--chart-purple-text)">随机高难专家配方</text>
  <text x="46" y="306" font-size="11.5" font-weight="600" fill="var(--chart-text)">CraftZero / Thiria Expert</text>
  <text x="46" y="324" font-size="11.5" fill="var(--chart-muted)">SirenCraft / icexiv / Artisan</text>
  <text x="46" y="352" font-size="11" fill="var(--chart-text)">• 重型 ResNet-MCTS 路线</text>
  <text x="46" y="370" font-size="11" fill="var(--chart-text)">• 社区探索 NNUE + SIMD 路线</text>
  <text x="46" y="388" font-size="11" fill="var(--chart-muted)">• 闭源商业插件并存</text>
  <rect x="240" y="260" width="320" height="144" rx="10" fill="var(--chart-teal-bg)" stroke="var(--chart-teal-border)" stroke-width="1.2"/>
  <text x="254" y="282" font-size="12.5" font-weight="700" fill="var(--chart-teal-text)">CraftZero 范式与低延迟探索</text>
  <text x="254" y="304" font-size="11.5" fill="var(--chart-text)">• 376 万参数 ResNet + Gumbel MCTS</text>
  <text x="254" y="324" font-size="11.5" fill="var(--chart-text)">• Raphael O(1) 符号证书 + 严格接管</text>
  <text x="254" y="344" font-size="11.5" fill="var(--chart-text)">• 自测 6 档高难平均 +23.39 pp；val_7x 87.08%</text>
  <text x="254" y="364" font-size="11.5" fill="var(--chart-text)">• SirenCraft: NNUE + ~1 µs SIMD + 浅层 Expectimax</text>
  <text x="254" y="384" font-size="11" fill="var(--chart-muted)">• CraftZero Schema v4 预留实时钟接口</text>
  <rect x="572" y="260" width="316" height="144" rx="10" fill="var(--chart-orange-bg)" stroke="var(--chart-orange-border)" stroke-width="1.2"/>
  <text x="586" y="282" font-size="12.5" font-weight="700" fill="var(--chart-orange-text)">实时钟、基准与风险建模盲区</text>
  <text x="586" y="304" font-size="11.5" fill="var(--chart-text)">• Material Miracle 45 秒实时钟普遍盲区</text>
  <text x="586" y="324" font-size="11.5" fill="var(--chart-text)">• 缺跨范式统一基准与等时延迟对比</text>
  <text x="586" y="344" font-size="11.5" fill="var(--chart-text)">• 标量期望价值头难解 HQ 非线性悬崖</text>
  <text x="586" y="364" font-size="11.5" fill="var(--chart-text)">• 球色概率估计误差缺鲁棒备份对冲</text>
  <text x="586" y="384" font-size="11" fill="var(--chart-muted)">• 下一代：NNUE + DP-UCT + IQN + TMDP</text>
  <!-- Row 3: Gear & Materia -->
  <rect x="32" y="416" width="196" height="142" rx="10" fill="var(--chart-green-bg)" stroke="var(--chart-green-border)" stroke-width="1.2"/>
  <text x="46" y="440" font-size="13.5" font-weight="700" fill="var(--chart-green-text)">魔晶石禁断配装与食药</text>
  <text x="46" y="462" font-size="11.5" font-weight="600" fill="var(--chart-text)">XIVGear / Etro / Teamcraft</text>
  <text x="46" y="480" font-size="11.5" fill="var(--chart-muted)">FF14俺Tools / FFXIVBisSolver</text>
  <text x="46" y="508" font-size="11" fill="var(--chart-text)">• 安全孔 100% 镶嵌成本</text>
  <text x="46" y="526" font-size="11" fill="var(--chart-text)">• 非安全孔几何碎裂期望</text>
  <text x="46" y="544" font-size="11" fill="var(--chart-muted)">• XI/XII 型高阶晶石价差大</text>
  <rect x="240" y="416" width="320" height="142" rx="10" fill="var(--chart-teal-bg)" stroke="var(--chart-teal-border)" stroke-width="1.2"/>
  <text x="254" y="438" font-size="12.5" font-weight="700" fill="var(--chart-teal-text)">主流工作流与历史 MILP 先例</text>
  <text x="254" y="460" font-size="11.5" fill="var(--chart-text)">• 主流：人工表格凑阈值 + 外部导入执行</text>
  <text x="254" y="480" font-size="11.5" fill="var(--chart-text)">• FFXIVBisSolver (C# + GLPK): 装备/晶石 MILP</text>
  <text x="254" y="500" font-size="11.5" fill="var(--chart-text)">• 多数场景 10 秒内，复杂约束长达 ~20 分钟</text>
  <text x="254" y="520" font-size="11.5" fill="var(--chart-text)">• 属性档位阈值 + Etro 链接自动镶嵌</text>
  <text x="254" y="540" font-size="11" fill="var(--chart-muted)">• 面向早期战斗职业，未延续至 7.x 体系</text>
  <rect x="572" y="416" width="316" height="142" rx="10" fill="var(--chart-orange-bg)" stroke="var(--chart-orange-border)" stroke-width="1.2"/>
  <text x="586" y="438" font-size="12.5" font-weight="700" fill="var(--chart-orange-text)">双层联合优化端到端空白</text>
  <text x="586" y="460" font-size="11.5" fill="var(--chart-text)">• FFXIVBisSolver 未延续至 7.x 生产体系</text>
  <text x="586" y="480" font-size="11.5" fill="var(--chart-text)">• 外层魔晶石/食药金币成本 MILP 与</text>
  <text x="586" y="500" font-size="11.5" fill="var(--chart-text)">  内层精确宏步数/高难达标率 Oracle 脱节</text>
  <text x="586" y="520" font-size="11.5" fill="var(--chart-text)">• 全社区尚未落地端到端双层联合优化器</text>
  <text x="586" y="540" font-size="11" fill="var(--chart-muted)">• 下一代：Bi-Level Co-Design 闭环</text>
  <text x="32" y="588" font-size="11" fill="var(--chart-muted)">数据依据：报告第 1 章（1.1–1.3）及表 1 全社区 16 个代表项目与未落地组合审计结果。</text>
</svg>
<figcaption>图 1：FFXIV 7.5x 能工巧匠求解器生态技术路线、代表项目与能力盲区全景审计</figcaption>
</figure>

为系统呈现中、英、日全社区求解器的技术组合全貌并审计“已实现 vs 尚未落地”的算法盲区，表 1 对生态中 16 个代表性项目及核心未落地组合进行了结构化盘点。

| 项目名称与代表生态 | 社区属性与授权 | 核心算法技术组合 | 适用场景（确定性 / 高难 / 配装） | 工程与性能特征及当前局限 |
| --- | --- | --- | --- | --- |
| **Raphael (`raphael-rs`)** | 全球多语种，Apache-2.0（Rust / Dioxus / WASM） | 最佳优先分支定界（A*）+ 帕累托分桶 SIMD 支配 + `QualityUb` / `StepLb` / `Finish` DP + 对抗式 100% 抗低品质 DP | 确定性宏（全版本常规及进展后置 EX 任务） | 事实标准，品质与步数可证最优；全选项开启时 WASM 易触 4 GB 内存墙，秒数优先 `DurationLbSolver` 尚未落地 |
| **Thiria Optimo / Expert** | 英文社区，闭源 Web（v7.58） | Optimo：两阶段精确最短步数宏（忽略球色）；Expert：实时概率评估（1%/3% 精度）+ 稳赢宏切换 + 恐慌回退 | 确定性宏 + 随机高难专家配方 | Expert 支持宇宙工具 1.75× 与 `Stellar Steady Hand`；不含 `Material Miracle`，需手动切屏录状态 |
| **`Loskh/CraftZero`** | 中/英社区，AGPL-3.0 + Apache-2.0（Rust） | 376 万参数 ResNet-MLP 分解价值头 + Gumbel Sequential Halving Chance-Node MCTS + Raphael $O(1)$ 符号证书与严格接管 + ExIt | 全配方 & 高难专家配方（含 Schema v4 实时钟接口） | 自测 `val_7x` 87.08%（0 炸锅），BiS+ 高难 98.47%，单线程 p50 延迟 27.00 ms；fp32 ResNet 吞吐将单步搜索锁在数百模拟量级 |
| **`extrant/SirenCraft`** | 中文社区（作者另著 `TTC_Siren` 幻卡求解器） | 社区路线定位：NNUE 式后状态价值网络 + 约 1 µs 级 CPU SIMD + 浅层精确 Expectimax + TD(λ) 近似价值迭代 | 随机高难专家配方（超低延迟实时决策） | 公开渠道暂未查获源码与独立评测数据，不引用未核实胜率；范式层面兼具高吞吐与均匀展开深度受限的双面性 |
| **`icexiv/icexiv-craft`** | 中文社区（`icexiv-data` 集成于 `xiv-companion`） | 社区高难求解器及 `craft-solver-bench`（56 配方 / 19 高难）基准对照项目 | 随机高难专家配方 & 评测基准 | 公开渠道暂未查获源码与 56/19 基准细表，策略细节与指标留待开源核验 |
| **`drakos-gg/drakos`** | 全球，闭源商业 Dalamud 插件（Rust 求解内核） | 制作侧：Rapidium 最佳优先分支定界（含红/彩球重解）+ 亿级步数 RL + 稳赢精确接管；采集/收藏品侧：两阶段紧凑决策图 + Firebrand 逆向归纳 | 确定性宏 + 高难专家 + 采集/订单 DAG/TSP 全局调度 | 全链路工业级自动化（重解提速 20× 等为厂商自述）；闭源且存在商业自动化账号封禁风险 |
| **`PunishXIV/Artisan`** | 全球，BSD-3-Clause Dalamud 插件（657 万+下载） | 集成 `raphael-rs` 子模块 + 内置手写规则 `StandardRecipeSolver` / `ExpertSolver` | 常规宏 + 自动化高难（游戏内原生集成） | 装机量最大；内置高难手写启发式在 7.x 技能交互下存在多项次优行为（GitHub Issue #215/#221） |
| **`WorkingRobot/Craftimizer`** | 英文社区，MIT Dalamud 插件（C# / .NET 8） | 硬件加速遗传 MCTS + `Raphael.Net` Rust/C# FFI 绑定（支持红/彩球每步重算） | 确定性宏 + 常规配方动态重算 | 带回归测试与内部 Benchmark 套件，工程规范；并非面向高难多球色随机博弈设计 |
| **`Tnze/ffxiv-best-craft`** | 中文社区（含繁中分支），Tauri / Rust 桌面与 Web | 移植 `RikaKagurasaka/xiv_craft_solver` 剪枝 BFS + 最新版本内嵌 Raphael 求解器 | 确定性宏与国服配装模拟 | 中文社区主力桌面模拟工具，原生 BFS 在极限配方上已由内嵌 Raphael 取代 |
| **`alostsock/craftingway`** | 英文社区，开源 Web（React + Rust/WASM） | 单人 MCTS + 硬编码剪枝（排除仓促/高速等随机动作） | 非高难确定性宏快速生成 | 跨端轻量、免配置；随机树搜索无法保证最优解，不支持高难 |
| **`Shigure-Hash` (`amylase/ffxiv-crafter-rust`)** | 日文/韩文社区，开源 Rust/WASM | Macro 模块：模拟退火（抗状态波动宏）；Advisor 模块：ID-DFS（高难单步顾问） | 常规宏 + 早期高难专家配方 | 日服竞技编程背景打造的轻量高难先驱；无学习型估值，深层高难搜索深度受限于 ID-DFS |
| **`SecondReality/Goobbue`** | 英文社区，早期开源 C++ 实验项目 | 多线程 Expectiminimax（剔除球色分支以实现 5–6 层前瞻） | 早期概率技能探索 | 首次定量揭示朴素 Expectiminimax 的 192⁴ 级分支爆炸难题 |
| **`ging3399/ffxiv-crafting-guide`** | 中/英社区，早期开源项目 | 耐久折算 CP + 进展/品质双子序列 DP 分解与耐久合并 | 常规确定性宏 | 分解速度较快，但忽略进展与品质共享增益/耐久的强耦合而次优 |
| **`tesu/byregot-bot`** | 英文社区，早期开源 Python 原型 | 纯无模型 Q-Learning（覆盖 1–35 级动作） | 探索性实验 | 无搜索与护盾支撑，迅速坍缩至单一安全技能，印证纯无模型 RL 脆弱性 |
| **`ffxivcraftopt` / `Teamcraft` / `dazemc`** | 英/日社区，开源（Python / TS / JS） | 遗传算法（GA）、纯蒙特卡洛仿真与单点变异器（`dazemc` 更新至 2025-12） | 历史常规宏求解 & 模拟器生态 | Teamcraft 模拟器仍为社区手法分享基础设施，但 GA/MC 求解内核已全面落后 |
| **`KaneTW/FFXIVBisSolver`** | 英文社区，开源 C# + GLPK | 混合整数线性规划（MILP）魔晶石与阈值配装求解 | 早期战斗职业 BiS 配装 | 验证了 MILP 秒级求解魔晶石孔位分配的可行性，尚未延伸至 7.x 生产—手法联合优化 |
| **尚未落地的核心技术组合（审计缺口）** | 跨学科理论前沿（见第三、五章） | ① NNUE 后状态 + IQN 分位数头 + 选择性 DP-UCT + 符号护盾；② 闭式 $s$-矩形鲁棒备份；③ TMDP 45 秒实时钟；④ BOA* / 缓存 MDD + 自动模拟支配验证；⑤ 禁断 MILP—手法双层联合优化 | 下一代统一确定性/高难/配装联合求解体系 | 构成未来 12–18 个月可实现代差级效率与鲁棒性突破的核心空白 |

[^14]

## 二、模拟器数值保真度、数据基础设施、公开数据集与评测基准

### 2.1 7.x 核心数值公式、整数取整陷阱与宇宙探索新机制

一切精确求解器与强化学习训练的先决条件，是与游戏服务器逐比特一致（Bit-Exact）的仿真内核。在 6.0 数值压缩并沿用至 7.5x 的基础制作公式中，每 100% 技能效率对应的基础进展与基础品质严格取决于配方等级表中的隐藏参数——作业难度系数（`ProgressDivider`）、作业压制系数（`ProgressModifier`）、加工难度系数（`QualityDivider`）与加工压制系数（`QualityModifier`）：[^15]

$$
P_{\mathrm{base}} = \lfloor \frac{\mathrm{ProgressModifier}}{100}\quad \cdot \quad (\frac{\mathrm{Craftsmanship}}{\mathrm{ProgressDivider}}\quad +\quad 2)\rfloor ,\quad Q_{\mathrm{base}} = \lfloor \frac{\mathrm{QualityModifier}}{100}\quad \cdot \quad (\frac{\mathrm{Control}}{\mathrm{QualityDivider}}\quad +\quad 35)\rfloor
$$

其首要精度陷阱在于括号外必须对完整乘积**整体执行向下取整（Floor）**。进入具体技能结算后，内静（Inner Quiet，每层 +10% 加工效率，上限 10 层）、制作状态乘数（高品质 1.5×，Phase 9+ 宇宙/莫雯主手 1.75×，最高品质 4.0×，低品质 0.5×，大进展 1.5×）以及同层加算增益（改革 +50% 与阔步 +100% 加算，崇敬 +50% 与坚信 +100% 加算）之间存在严格的多级整数截断顺位。哪怕单一中间环节的浮点舍入顺位偏差 1 点，在 25 步以上的毕业宏中也可能引发“模拟器 100% HQ，实机 99% 甚至未完工”的事故。历史上 Teamcraft 模拟器曾因舍入顺位偏差引发 Issue #2864（Raphael 模拟结果与实机一致，Teamcraft 少算临界品质），日服高人气工具 `FF14俺Tools` 截至 2025 年 4 月亦被玩家记录存在细微数值误差。[^16]

进入 7.0–7.5x 版本周期后，技能与状态机制的建模保真度要求进一步提高。在 7.0 技能体系中，`Refined Touch`（精炼加工，基础加工连击后额外提供 1 层内静）、`Daring Touch`（大胆加工，仓促激活 `Expedience` 状态后升级，0 CP、150% 效率、60% 成功率）、`Immaculate Mend`（完美精修，112 CP 恢复全部耐久，在 70 耐久配方上显著改写了耐久经济模型）、`Trained Perfection`（匠心独运，每局一次免除下一技能耐久消耗）与专家技能 `Quick Innovation`（快速改革，不推进工次即赋予 1 回合改革）大幅扩展了状态转移图的组合维度。而在宇宙探索（7.21 起）与 7.41 高难更新中，两项新机制成为当前仿真器的核心分水岭：其一是 **7.41 新增状态“强韧（Robust）”**，本回合耐久消耗减半且**强制锁定下一工次必定为结实（Sturdy）**。值得注意的是，结实/强韧与俭约叠加时的耐久取整规则在社区文档间存在表述分歧：Thal's Expert 官方指南与英文官方论坛实测确认结实与高效的减半消耗均采用**向上取整（Ceil）**（俭约叠加结实为 25% 向上取整，例如 10 耐久化为 3），而部分中文维基将其简记为“四舍五入”（对 10→5、5→3 巧合一致，但在 15 耐久等边界会引入偏差）。其二是宇宙专属技能 **`Stellar Steady Hand`**（随后 3 步成功率升至 100%，可由离散状态机精确表达）与 **`Material Miracle`（素材奇迹）**——后者持续 **45 秒真实物理时间**，期间每步强制出现非通常高难球色（高品质 / 结实 / 安定 / 高效 / 长持续 / 大进展）。由于 2 秒增益与 3 秒作业/加工动画锁叠加网络及操作延迟抖动导致 45 秒内可执行步数在 12–16 步间随机波动，包括 Thiria Expert 在内的绝大多数离散求解器均直接跳过该技能，仅 `CraftZero` 在其 Serve API Schema v4 中率先引入 `material_miracle_available` 与 `material_miracle_remaining_seconds`（0–45 秒区间）作为混合状态接口。[^17]

### 2.2 主流仿真内核性能与保真度横向对比

表 2 系统梳理了当前生态中五大核心仿真内核的实现语言、7.x 特性覆盖度、单线程吞吐与精度验证现状。

| 仿真内核 | 实现语言与生态角色 | 7.x 核心技能与宇宙探索保真度 | 单线程性能量级 | 数值精度验证与工程局限 |
| --- | --- | --- | --- | --- |
| **`raphael-sim`** | Rust（Raphael 与 CraftZero 共同底座） | 原生覆盖 7.x 技能与宇宙工具；CraftZero 扩展层补齐高难状态、7.41 `Robust` 及 Schema v4 45 秒计时入口 | 极高（无 GC 位域状态机，专为百万级搜索节点设计） | 实机高精度参照，CraftZero `rules_10k` 验证 10,000 / 10,000 零偏差；原生版面向常规宏，不含连续时钟动力学 |
| **`@ffxiv-teamcraft/simulator`** | TypeScript（Web 社区分享事实标准） | 全配方覆盖、内置 200 次蒙特卡洛统计模式及全球多语种 7.58 数据同步 | 中低（JS/TS 对象分配开销高，不适合千万级 RL 采样） | 历史上曾出现 Issue #2864 舍入偏差，但社区响应迅速，适合手工推演与跨端对照 |
| **`Craftimizer.Simulator`** | C# / .NET 8（Dalamud 游戏内实时仿真） | 持续维护至 7.5x，已修复宇宙探索制作上限等特性 | 高（.NET 8 值类型与硬件 SIMD 加速） | 配备自动化单元测试与 Benchmark 套件，与 C# 插件栈深度绑定，偶有跨语言 GC 调优需求 |
| **`ff14wed/byregot`** | Rust（MIT 独立开源模拟库） | 支持至 100 级与高难随机事件；**缺失** `Trained Eye` 及专家技能（`Heart and Soul`、`Careful Observation`、`Quick Innovation`） | Ryzen 5950X 单线程实测 **330 万次完整制作/秒**（约 **5,600 万步/秒**，17 步仅 303 ns） | 树立了纯 Rust 无分支仿真器的吞吐天花板参照，但专家技能缺口使其无法直接用于毕业高难求解 |
| **`SirenCraft` 仿真层** | 社区 C#/Rust 高性能仿真路线（未获公开源码） | 定位为支持 7.x 高难与后状态极速步进 | 架构上须与约 1 µs SIMD 估值匹配（单步须低于 0.5 µs） | 公开渠道暂未查获源码仓库，其对 7.41 `Robust` 与 `Material Miracle` 的具体取整保真度尚待独立核验 |

[^18]

### 2.3 数据基础设施与球色概率实证分布

FFXIV 的配方与道具数据基础设施已形成高度自动化的开源工具链。客户端二进制文件（`sqpack` Excel 表）在 C# 生态中由 `NotAdam/Lumina` 实现零额外开销的懒加载解析，其列结构定义已由历史上的 `SaintCoinach` 平滑迁移至社区协作维护的 `xivdev/EXDSchema`；Rust 生态则由 `XIVData Oxidizer` 将全量游戏表导出为 Git 差分追踪的 CSV 归档（托管于 `xivapi/ffxiv-datamining`，直接驱动 `raphael-data-updater` 在补丁上线首小时内完成同步）；在线 REST 接口层面，`XIVAPI v2` 全面转向 `EXDSchema` 并支持瞬态表（Transient Sheets）查询，但停止了 v1 的衍生计算字段与 Lodestone 抓取；辅以 `Garland Tools`（已同步至 Patch 7.5） 以及 `WorkingRobot/ffxiv-patches`、`ffxiv-lut` 自动化版本矩阵，现代求解器可将全量配方高度压缩内嵌（例如 `CraftZero` 将 13,892 条配方以 gzip 嵌入单二进制文件，仅占 106.8 KB）。[^19]

然而，整个数据生态存在一处**直接决定高难算法上限的结构性盲区**：客户端 Excel 表（`Recipe` 与 `RecipeLevelTable`）仅存储每个配方允许触发的状态位掩码 `conditions_flag`，**并不暴露服务器端的真实球色转移概率权重**。常规配方的概率结构（例如 Lv1–54 约 73% 通常 / 25% 高品质 / 2% 最高品质，Lv55+ 下调且受 Lv63 特性 `Quality Assurance` 微调，最高品质下一步必出低品质）已相对明确；而高难专家配方的概率表完全依赖玩家社区的海量实机记录反推。基于 `r/ffxivdiscussion` 社区汇总的跨版本高难实证采样数据（注：该社区表格属玩家观测汇总，且公开索引摘录中部分中间状态列有省略），表 3 总结了 5.x 至 7.41+ 代表性高难配方的已确认实证概率分布特征及其策略含义：[^20]

| 典型高难配方类别（版本） | 耐久 / 进展 / 品质 | 通常（Normal）实证占比 | 已确认的关键特化球色实证概率特征（社区观测汇总） | 对高难策略的核心结构影响 |
| --- | --- | --- | --- | --- |
| **伊修加德重建 2–4 期**（5.x） | 50–60 / 3856–5470 / 12323–16156 | 37%–46% | 高品质 12%，第 4 期含 12% 级别的高效/特化状态，部分早期配方缺乏高效 | 奠定现代高难基准；缺乏高效球的配方 CP 压力陡增 |
| **辉煌/光辉工具（Resplendent A–C / Oddly Delicate V）**（5.5） | 55–60 / 4220–5470 / 14321–16156 | — | **高效（Pliant）稳定为 12%** | 确立“高效球施放掌握/精修”的现代高难 CP 套利范式 |
| **月球探索 Moon EX+ I–III 主成品**（7.21） | 55–70 / 9500–11400 / 26800–29800 | 22%–40% | 高品质 12%（部分天气 EX+ 任务直出高品质降至 4% 并配 12% 好兆头）；无 7.41 强韧球 | EX+ III 门槛大幅拔高，策略严重依赖好兆头与高效衔接 |
| **法恩娜 Phaenna EX+ I–III 主成品**（7.31） | 55–65 / 9500–12000 / 27600–32300 | 22%–40% | EX+ I–III 高品质 12%，EX+ III 达 65 耐久 / 12,000 进展 / 32,300 品质；部分限时/EX A 任务直出高品质仅 4% | 品质与进展体量跃升，常规禁断属性下确定性宏彻底失效 |
| **奥伊济斯 Oizys EX+ I–III 主成品**（7.41+） | 50–70 / 9800–12500 / 27900–33500 | 20%–32% | 高品质 12%，全面实装 **7.41 强韧（Robust）5%–12%**（EX A 稳手任务可达 15%，无宇宙技能任务无强韧） | 强韧锁定次步结实形成连续两回合耐久减半窗口，显著改写仓促与高速的边际估值 |
| **宇宙探索普通/天气 1–3 阶 EX A 任务** | 55–80 / 400–10000 / 11200–24700 | 25%–68% | 部分 1/3 阶段通常高达 68% 且后继两档仅 2% 与 30%，2/3 与 3/3 阶段跃变为 48% / 12% / 40% | 极端偏态且分阶段突变，静态默认先验极易过拟合或误判等待期权价值 |

[^21]

由于上述概率本质上是有限样本统计估计且随每次小版本任务动态调整，任何假设转移核 $P_0$ 零误差的求解器在遭遇新任务分布偏移时都可能出现系统性误判。这既是 `CraftZero` 在 25% 训练场景中主动扰动合法球色概率的原因，也是第三章与第五章引入鲁棒 MDP 理论的直接实证动机。[^22]

### 2.4 公开评测基准量化对比与跨范式评测缺口

当前 FFXIV 开源生态中统计最严谨、设计最完备的公开评测套件是 `CraftZero` 的 **`craftzero-bench`**。为杜绝 FFXIV 大量同模板数值克隆配方导致的训练/测试泄露，`CraftZero` 使用固定种子 2026 将全量 13,892 个配方按数值同构性划分为 637 个互斥分组（487 训、其中 370 组具可用目标 / 65 验证 / 65 测试 / 20 历史回归），另将 2,241 个仅需完工配方专用于规则回归（`rules_10k` 取得 10,000 / 10,000 零偏差）。评测采用**配对环境随机流**（将搜索内部随机数与环境 RNG 彻底隔离），涵盖三大核心面板：第一，覆盖未见配方组、未见配装与概率扰动的 429 例验证与 501 例测试通用面板；第二，18 例冻结的 7.x 历史基准 **`val_7x`**——据项目自测报告，在 2 个随机种子、192 次模拟预算下，`exit44_soup` 取得 **87.08%** 宏达标率、**0.00%** 炸锅率、**0** 次稳赢丢局，单线程单步延迟（`lat_1t`）p50 为 **27.00 ms**、p95 为 **111.51 ms**；第三，极具标杆价值的 **6 档满级高难专项面板**（筛选条件：i690 属性下工作量须达 `val_7x` 中位数 82.58 以上、耐久 ≤ 70、前五档无食药无专家且 CP 上限 ≤ 610.25，第六档开启 7.3 BiS 满禁断 + HQ 酸橘汁腌鱼 + HQ 魔匠药水 + 专家之证，预算 512 次模拟）。[^23]

<figure class="adaptive-svg-chart">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 520" width="920" height="520" role="img" aria-label="CraftZero 6 档满级高难专项面板与 val_7x 核心实证指标" font-family="-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans SC', sans-serif">
  <rect x="0" y="0" width="920" height="520" rx="16" fill="var(--chart-bg)" stroke="var(--chart-border)" stroke-width="1.5"/>
  <text x="32" y="42" font-size="18" font-weight="700" fill="var(--chart-title)">CraftZero 6 档满级高难专项面板与 val_7x 核心实证指标</text>
  <text x="32" y="66" font-size="12.5" fill="var(--chart-muted)">在线 Gumbel MCTS 叠加 Raphael 符号证书 / 稳赢接管相对纯策略网络的实测跃升（512 次模拟预算）</text>
  <line x1="32" y1="78" x2="888" y2="78" stroke="var(--chart-border)" stroke-width="1"/>
  <!-- Left Panel: Relative Lift -->
  <rect x="32" y="94" width="430" height="402" rx="12" fill="var(--chart-panel)" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="52" y="122" font-size="14" font-weight="700" fill="var(--chart-subtitle)">一、6 档高难面板相对达标率跃升（%）</text>
  <text x="52" y="142" font-size="11.5" fill="var(--chart-muted)">在线搜索与符号证书带来 66.3% 至 110.7% 相对增幅</text>
  <!-- Grid: x=72..422 (350px for 0..120%) -->
  <g stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3">
    <line x1="72" y1="162" x2="72" y2="312"/>
    <line x1="159.5" y1="162" x2="159.5" y2="312"/>
    <line x1="247" y1="162" x2="247" y2="312"/>
    <line x1="334.5" y1="162" x2="334.5" y2="312"/>
    <line x1="422" y1="162" x2="422" y2="312"/>
  </g>
  <g font-size="11" fill="var(--chart-muted)" text-anchor="middle">
    <text x="72" y="330">0%</text>
    <text x="159.5" y="330">30%</text>
    <text x="247" y="330">60%</text>
    <text x="334.5" y="330">90%</text>
    <text x="422" y="330">120%</text>
  </g>
  <!-- Row 1: Overall range 66.3% - 110.7% -->
  <text x="64" y="196" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="end">6 档面板整体区间</text>
  <rect x="72" y="180" width="350" height="22" rx="4" fill="var(--chart-track)"/>
  <!-- 66.3% -> 72 + 66.3/120*350 = 265.4; 110.7% -> 72 + 110.7/120*350 = 394.9 -->
  <rect x="265.4" y="180" width="129.5" height="22" rx="4" fill="var(--chart-blue)" fill-opacity="0.85"/>
  <text x="330" y="195" font-size="11" font-weight="700" fill="var(--chart-bg)" text-anchor="middle">66.3%–110.7%</text>
  <!-- Row 2: i720/750 安全孔 +103.1% -> 72 + 103.1/120*350 = 372.7 -->
  <text x="64" y="246" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="end">i720/750 安全孔</text>
  <rect x="72" y="230" width="350" height="22" rx="4" fill="var(--chart-track)"/>
  <rect x="72" y="230" width="300.7" height="22" rx="4" fill="var(--chart-orange)"/>
  <text x="380" y="246" font-size="12" font-weight="700" fill="var(--chart-orange-text)">+103.1%</text>
  <!-- Row 3: i750 安全孔 +110.7% -> 72 + 110.7/120*350 = 394.9 -->
  <text x="64" y="296" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="end">i750 安全孔</text>
  <rect x="72" y="280" width="350" height="22" rx="4" fill="var(--chart-track)"/>
  <rect x="72" y="280" width="322.9" height="22" rx="4" fill="var(--chart-red)"/>
  <text x="402" y="296" font-size="12" font-weight="700" fill="var(--chart-red-text)">+110.7%</text>
  <!-- Insight Callout -->
  <rect x="52" y="354" width="390" height="122" rx="10" fill="var(--chart-blue-bg)" stroke="var(--chart-blue-border)" stroke-width="1"/>
  <text x="68" y="378" font-size="12.5" font-weight="700" fill="var(--chart-blue-text)">关键机制解读</text>
  <text x="68" y="400" font-size="11.5" fill="var(--chart-text)">• 属性处于临界博弈带的安全孔档位（i720/750、i750）</text>
  <text x="68" y="418" font-size="11.5" fill="var(--chart-text)">  纯神经网络极易因局部一步失误错失稳赢窗口或耐久枯竭</text>
  <text x="68" y="438" font-size="11.5" fill="var(--chart-text)">• FinishSolver / StrictHandoffController 将局部直觉误差</text>
  <text x="68" y="456" font-size="11.5" fill="var(--chart-text)">  转化为稳定终局收割；6 档平均提升 +23.39 个百分点</text>
  <!-- Right Panel: i750_bis_plus & val_7x -->
  <rect x="476" y="94" width="412" height="402" rx="12" fill="var(--chart-panel)" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="496" y="122" font-size="14" font-weight="700" fill="var(--chart-subtitle)">二、i750_bis_plus 满禁断档位与 val_7x 基准</text>
  <text x="496" y="142" font-size="11.5" fill="var(--chart-muted)">7.3 BiS 满禁断 + HQ 酸橘汁腌鱼 + HQ 魔匠药水 + 专家之证</text>
  <!-- Pair Bars -->
  <text x="496" y="176" font-size="12" font-weight="600" fill="var(--chart-text)">纯策略网络先验</text>
  <rect x="496" y="186" width="368" height="26" rx="5" fill="var(--chart-track)"/>
  <!-- 58.27% -> 368 * 0.5827 = 214.4 -->
  <rect x="496" y="186" width="214.4" height="26" rx="5" fill="var(--chart-orange)"/>
  <text x="720" y="204" font-size="12.5" font-weight="700" fill="var(--chart-orange-text)">58.27%</text>
  <text x="496" y="240" font-size="12" font-weight="600" fill="var(--chart-text)">Gumbel MCTS + 稳赢接管</text>
  <rect x="496" y="250" width="368" height="26" rx="5" fill="var(--chart-track)"/>
  <!-- 98.47% -> 368 * 0.9847 = 362.4 -->
  <rect x="496" y="250" width="362.4" height="26" rx="5" fill="var(--chart-blue)"/>
  <text x="798" y="268" font-size="12.5" font-weight="700" fill="var(--chart-bg)">98.47%</text>
  <rect x="496" y="292" width="154" height="24" rx="12" fill="var(--chart-teal-bg)" stroke="var(--chart-teal-border)" stroke-width="1"/>
  <text x="573" y="308" font-size="11.5" font-weight="700" fill="var(--chart-teal-text)" text-anchor="middle">跃升 +40.20 个百分点</text>
  <!-- val_7x KPI cards -->
  <text x="496" y="346" font-size="12.5" font-weight="700" fill="var(--chart-subtitle)">val_7x 冻结历史基准（18 例，192 模拟预算）</text>
  <rect x="496" y="360" width="116" height="118" rx="10" fill="var(--chart-blue-bg)" stroke="var(--chart-blue-border)" stroke-width="1"/>
  <text x="554" y="388" font-size="11.5" font-weight="600" fill="var(--chart-blue-text)" text-anchor="middle">宏达标率</text>
  <text x="554" y="424" font-size="24" font-weight="800" fill="var(--chart-blue-strong)" text-anchor="middle">87.08%</text>
  <text x="554" y="452" font-size="10.5" fill="var(--chart-muted)" text-anchor="middle">2 种子实测</text>
  <rect x="622" y="360" width="116" height="118" rx="10" fill="var(--chart-teal-bg)" stroke="var(--chart-teal-border)" stroke-width="1"/>
  <text x="680" y="388" font-size="11.5" font-weight="600" fill="var(--chart-teal-text)" text-anchor="middle">安全底线</text>
  <text x="680" y="422" font-size="22" font-weight="800" fill="var(--chart-teal-strong)" text-anchor="middle">0.00%</text>
  <text x="680" y="450" font-size="10.5" fill="var(--chart-muted)" text-anchor="middle">炸锅率 / 0 次丢稳赢</text>
  <rect x="748" y="360" width="116" height="118" rx="10" fill="var(--chart-purple-bg)" stroke="var(--chart-purple-border)" stroke-width="1"/>
  <text x="806" y="388" font-size="11.5" font-weight="600" fill="var(--chart-purple-text)" text-anchor="middle">单线程延迟</text>
  <text x="806" y="422" font-size="21" font-weight="800" fill="var(--chart-purple-strong)" text-anchor="middle">27.00 ms</text>
  <text x="806" y="450" font-size="10.5" fill="var(--chart-muted)" text-anchor="middle">p50（p95 111.51 ms）</text>
</svg>
<figcaption>图 2：CraftZero 6 档满级高难专项面板相对达标率跃升与 val_7x 实证指标</figcaption>
</figure>

对 `CraftZero` 6 档实证数据做二次量化拆解可以发现，在线搜索与符号证书并非微小锦上添花，而是带来了 **66.3% 至 110.7% 的相对达标率跃升**。特别是在属性处于临界博弈带的 `i720/750 安全孔`（相对增幅 +103.1%）与 `i750 安全孔`（相对增幅 +110.7%）档位，纯神经网络极易因局部一步失误错失稳赢窗口或陷入耐久枯竭，而 Gumbel MCTS 叠加 `FinishSolver` / `StrictHandoffController` 将局部直觉误差转化为稳定的终局收割；在满禁断 `i750_bis_plus` 档位，单靠策略先验仅能达到 58.27%，叠加搜索与稳赢接管后则跃升 +40.20 个百分点至 **98.47%**。[^24]

尽管如此，审视全生态仍能清晰看到**跨范式统一评测的严重缺口**。除 `CraftZero` 拥有公开可复现的 `craftzero-bench` 以及 `Craftimizer` 维护的内部 C# 基准外，社区讨论中提到的 `icexiv/craft-solver-bench`（56 配方 / 19 高难）未能通过公开渠道获取可独立复现的数据集与跨求解器评测明细；Thiria Expert 与 Drakos 均属闭源系统且无标准化离线批量测评接口，外界对其强度的认知多依赖个案反馈或厂商日志（如 Artisan Issue #221 中 80% vs 99% 的用户口头估计，或 Drakos 官方自称其强心剂采集比 Lisbeth 快 20.8%）。具体而言，生态基准建设存在五大断层：一是**环境随机流与球色概率表不统一**，不同模拟器采用各异的社区估计概率；二是**缺乏等时延迟预算（Iso-Latency）前沿对比**，无法在 1 ms、5 ms、15 ms 与 50 ms 等相同 CPU 时间下公平衡量 NNUE-Expectimax、ResNet-MCTS 与重算分支定界的优劣；三是**缺失 `Material Miracle` 45 秒连续时钟与多档收藏品/非线性 HQ 期望收益评测轴**；四是**缺乏分布外（OOD）球色概率偏移压力测试**（检验真实概率偏离名义假设 ±3%–5% 时的策略坍塌度）；五是**缺乏解耦记分卡**，许多对比只汇报单一达标率，而未将炸锅率、丢稳赢率、期望 HQ 率与成功路径条件平均步数分列考核。[^25]

## 三、FFXIV 工匠机制的严格形式化数学建模与顶刊/顶会文献映射

### 3.1 统一混合状态空间、非线性整数动力学与组合爆炸定量刻画

为将 FFXIV 7.5x 全机制（涵盖常规配方、高难专家配方、多档收藏品及宇宙探索 45 秒实时钟）纳入统一数学模型，定义离散—连续混合序贯决策过程的状态空间 $\mathcal{S}$。在第 $t \in {0, 1, … , H_{\max}}$ 决策步（`CraftZero` 截断上限 $H_{\max} = 80$），系统完整状态为九元组：[^26]

$$
s_t = (p_t, q_t, d_t, c_t, \mathbf{b}_t, σ_t, κ_t, ω_t, τ_t) \in \mathcal{S}
$$

各状态分量依次为：累计进展 $p_t \in [0, P_{\max}]\quad \cap \quad \mathbb{Z}$；累计品质 $q_t \in [0, Q_{\max}]\quad \cap \quad \mathbb{Z}$；剩余耐久 $d_t \in [0, D_{\max}]\quad \cap \quad \mathbb{Z}$；剩余制作力 $c_t \in [0, C_{\max}]\quad \cap \quad \mathbb{Z}$；9 维增益计时器向量 $\mathbf{b}_t = (b_{\mathrm{IQ}}, b_{\mathrm{WN}}, b_{\mathrm{Inno}}, b_{\mathrm{Ven}}, b_{\mathrm{GS}}, b_{\mathrm{Manip}}, b_{\mathrm{MM}}, b_{\mathrm{Exp}}, b_{\mathrm{SSH}}) \in \mathbb{Z}_{\ge 0}^9$（分别对应内静层数、俭约、改革、崇敬、阔步、掌握、坚信、大胆加工触发态与宇宙稳手）；单局一次性技能标志位 $σ_t \in {0, 1, 2}^4$（匠心独运、专心致志、快速改革与宇宙技能的可用/激活/已耗状态）；连击寄存器 $κ_t \in {\varnothing, \mathrm{BT}, \mathrm{ST}, \mathrm{Obs}}$；当前球色 $ω_t \in Ω$（常规配方 4 态，高难配方至多 9 态）；以及 `Material Miracle` 剩余物理秒数 $τ_t \in [0, 45]$（未激活时置 0）。合法动作集 $\mathcal{A}(s_t) \subseteq \mathcal{A}$（全 7.x 动作集共 38 个动作）受 CP 余额、技能前置条件（如 `Trained Finesse` 要求 $b_{\mathrm{IQ}} = 10$，`Prudent Touch` 在俭约下禁用）与当前球色（如 `Tricks of the Trade` 要求高品质/最高品质或专心致志激活）严格约束。[^27]

执行动作 $a_t \in \mathcal{A}(s_t)$ 后，状态转移天然分解为两步：先经由技能成败伯努利随机变量 $ξ_t \in {0, 1}$（如高速制作 50% / 仓促与大胆加工 60%，受安定球 +25% 或 `Stellar Steady Hand` 置 1 修正）进入**动作后状态（Afterstate / Post-Decision State）** $s_t' = f_{\mathrm{act}}(s_t, a_t, ξ_t)$，再由环境随机核 $s_{t+1} \sim P_{\mathrm{env}}(\cdot \mid s_t', ω_t, τ_t)$ 揭晓下一球色 $ω_{t+1}$ 与扣除物理耗时后的剩余时钟 $τ_{t+1} = \max (0, τ_t\quad -\quad Δt(a_t, ε_t))$。核心非线性整数资源更新动力学为：[^28]

$$
p_{t+1} = \min (P_{\max}, p_t\quad +\quad ξ_t\quad \cdot \quad \lfloor P_{\mathrm{base}}\quad \cdot \quad e_P(a_t)\quad \cdot \quad m_P(ω_t)\quad \cdot \quad (1\quad +\quad 0.5\mathbb{I}_{b_{\mathrm{Ven}}>0}\quad +\quad 1.0\mathbb{I}_{b_{\mathrm{MM}}>0})\rfloor )
$$

$$
q_{t+1} = \min (Q_{\max}, q_t\quad +\quad ξ_t\quad \cdot \quad \lfloor Q_{\mathrm{base}}\quad \cdot \quad e_Q(a_t, b_{\mathrm{IQ}})\quad \cdot \quad m_Q(ω_t)\quad \cdot \quad (1\quad +\quad 0.1b_{\mathrm{IQ}})\quad \cdot \quad (1\quad +\quad 0.5\mathbb{I}_{b_{\mathrm{Inno}}>0}\quad +\quad 1.0\mathbb{I}_{b_{\mathrm{GS}}>0})\rfloor _{\mathrm{srv}})
$$

$$
c_{t+1} = c_t\quad -\quad \lceil \mathrm{cp}(a_t)\quad \cdot \quad (1\quad -\quad 0.5\mathbb{I}_{ω_t=\mathrm{Pliant}})\rceil \quad +\quad 20\mathbb{I}_{a_t=\mathrm{ToT}},\quad d_{t+1} = \min (D_{\max}, d_t\quad -\quad Δd(a_t, \mathbf{b}_t, ω_t)\quad +\quad r_d(a_t, \mathbf{b}_t))
$$

其中下标 $\lfloor \cdot \rfloor _{\mathrm{srv}}$ 表示工程实现时必须严格对齐服务器内部多级整数向下截断顺位；比尔格的祝福效率 $e_Q(\mathrm{BB}, b_{\mathrm{IQ}}) = 1.0\quad +\quad 0.2b_{\mathrm{IQ}}$ 并清空内静层数；耐久消耗 $Δd$ 在匠心独运激活时归零，否则在俭约与结实/强韧叠加下按 $\lceil \mathrm{dur}(a_t)\quad \cdot \quad 0.5^{\mathbb{I}_{b_{\mathrm{WN}}>0}+\mathbb{I}_{ω_t\in {\mathrm{Sturdy},\mathrm{Robust}}}}\rceil$ 向上取整。终端状态集合划分为成功完工集 $\mathcal{G}_{\mathrm{fin}} = {s \mid p \ge P_{\max}}$ 与炸锅死胡同集 $\mathcal{D}_{\mathrm{bust}} = {s \mid p < P_{\max}\quad ∧\quad d \le 0}$（当步达成 $p \ge P_{\max}$ 同时耐久降至 0 仍判制作成功）。[^29]

为定量衡量求解难度，表 4 基于 7.x 毕业配方典型参数（耐久 70 按步长 5 计 14 档、CP 0–799 计 800 档、6 维核心增益计时器、有效确定性动作约 20 个、完整高难动作 38 个、平均环境随机分支因子约 7.0）给出了搜索树爆炸规模与状态图压缩的解析复杂度估算 1 ：[^30]

| 复杂度维度（基于 7.x 典型参数的数量级解析估算） | 步深 10 | 步深 15 | 步深 25 | 步深 35 | 算法设计含义与剪枝要求 |
| --- | --- | --- | --- | --- | --- |
| **朴素确定性动作树规模**（$20^d$） | $10^{13.0}$ | $10^{19.5}$ | $10^{32.5}$ | $10^{45.5}$ | 任何缺乏状态去重与界剪枝的搜索在 12 步以上即彻底不可行 |
| **朴素随机 Expectimax 树规模**（$(38\quad \times \quad 7)^d$） | $10^{24.2}$ | $10^{36.4}$ | $10^{60.6}$ | $10^{84.9}$ | 均匀全宽展开被锁死在 2–3 层以内，必须依赖价值逼近与选择性树搜索 |
| **6 维核心增益组合数（原始 vs 互斥剪枝）** | — | — | — | — | 原始组合 89,100；剔除改革/崇敬重叠后降至 32,076（直接压缩 64.0%） |
| **完整确定性状态图规模**（计 100 进展 × 1,000 品质） | — | — | — | — | 约 $3.59\quad \times \quad 10^{13}$，远超单机内存，不可直接做全状态表格 DP |
| **帕累托分桶键空间**（Dur × CP × PrunedBuffs） | — | — | — | — | 理论组合上界 $3.59\quad \times \quad 10^8$，实际可达子空间约 $10^6-10^7$，支撑精确分支定界落地 |

[^31]

### 3.2 确定性多资源词典序组合优化的顶刊理论映射

在固定通常球色并剔除概率技能后，确定性宏生成等价于在隐式状态转移有向无环图（DAG）上求解带非线性资源扩展函数（REFs）的多资源词典序组合优化问题：

$$
\pi = (a_0, \dots, a_{T-1}) \quad \operatorname{lexmax}\Big(\min(q_T, Q_{\mathrm{target}}),\; -T,\; -\sum_{t=0}^{T-1} \Delta_{\mathrm{sec}}(a_t)\Big) \quad \text{s.t.}\quad p_T \ge P_{\max},\; d_t > 0\; (\forall t < T),\; c_t \ge 0
$$

该数学模型与运筹学及自动规划领域的四项里程碑理论一一对应。首先，在**非线性资源受限最短路（RCSPP / SPPRC）与桶图标签算法**方向，Irnich & Desaulniers（2005，*Column Generation* Ch. 2）建立了基于资源窗口与一般化资源扩展函数（REFs）的 SPPRC 统一理论，证明当 REF 满足非降单调性时标签支配（Dominance）保持严格最优。Lozano & Medaglia（2013，*Computers & Operations Research*）提出 **Pulse 算法**，以深度优先分支定界配合可行性剪枝、下界剪枝与回溯支配（Rollback Pruning），在强约束单机 SPPRC 实例上显著超越经典标签设定算法（后续由 Cabrera 等 2020 拓展至双向 Pulse）。与 Raphael 工程实现同构度最高的是 Sadykov, Uchoa & Pessoa（2021，*Transportation Science*）提出的**桶图标签算法（Bucket Graph-Based Labeling）**：将同节点上资源消耗邻近的标签聚合至离散桶中，桶内维持两两互不支配，桶间利用成本上下界跳过大量无效支配比对；结合基于缩减成本的弧消除（经典 VRP 研究中，当最优间隙降至约 1% 时 RCF 弧消除可提前剔除约 80% 的转移弧，Sadykov 等将其深化为桶弧消除与跳跃桶弧），极大加速了大规模网络求解。Raphael 采用 `(progress, MSB(effects))` 分桶与桶内 SIMD 帕累托过滤，正是桶图思想在非线性游戏规划中的独立重现，但尚未引入桶间上下界跳检与双向跨弧拼接。[^32]

其次，在**双目标与多目标精确启发式搜索**方向，当确定性宏的品质触顶后，问题即归约至 `(步数, 耗时秒数)` 或 `(负品质, 步数/秒数)` 双目标精确最优路径搜索。Mandow & Pérez de la Cruz（2010，*JACM*）提出的 **NAMOA*** 奠定了多目标 A* 的理论基石，但在扩展与过滤时需线性扫描既有开放/闭合路径集，当帕累托前沿膨胀时开销剧增；Pulido 等（2015）通过词典序出队与降维提出 NAMOA*dr。此后，Hernández Ulloa 等（2020，*ICAPS*；2023，*Artificial Intelligence*）提出 **Bi-Objective A*（BOA*）**：证明在一致性启发式函数 $h_1, h_2$ 下，只要按 $(f_1, f_2)$ 词典序弹出节点，同一状态 $s$ 的先前已扩展路径必满足 $g_1$ 更小，因此新路径仅需与单个标量 $g_2^{\min}(s)$ 比较即可完成精确支配检验：[^33]

$$
\mathrm{Prune}\; x \iff g_2(x) \ge g_2^{\min}(s(x)) \quad \lor \quad f_2(x) \ge g_2^{\min}(s_{\mathrm{goal}})
$$

该机制将双目标支配检测复杂度从线性彻底降至 $O(1)$ 常数时间，且严格保证返回成本唯一的完整帕累托最优解集，为升级 Raphael 主循环及落地耗时优先的 `DurationLbSolver` 提供了直接算法蓝本。[^34]

第三，针对确定性 DP 的多维内存瓶颈（如 Raphael WASM 版的 4 GB 内存墙），Cire & van Hoeve（2013，*Operations Research*）与 Bergman, Cire, van Hoeve & Hooker（2016，*INFORMS Journal on Computing*）开创了**序列多值决策图（MDD）离散优化框架**：通过删除次优节点构造有限宽度 $W$ 的受限 MDD（Restricted MDD）快速获取可行下界，通过状态合并算子构造松弛 MDD（Relaxed MDD）提供紧致对偶上界，在受控内存内驱动精确分支定界。Coppé, Gillard & Schaus（2024，*INFORMS Journal on Computing*）进一步提出**带支配与次优检测缓存的决策图分支定界（B&B+C）**：沿松弛 MDD 的精确割集（Exact Cutset, $EC(B)$）自底向上反向传播扩展阈值 $θ(u \mid B)$（综合粗上界 $\mathrm{RUB}$ 与局部界 $\mathrm{LocB}$），在自顶向下编译层时通过 $v^*(u \mid B) \le θ(Cache.get(σ(u)))$ 提前剪除大量重叠子问题，并依据“首活跃层（First Active Layer）”安全回收过期缓存。在带时间窗旅行商（TSPTW）、颜料排程（PSP）等强序列依赖基准上，B&B+C 用更窄的图宽 $W$ 与更低峰值内存求解了显著更多的难题。[^35]

第四，针对手写状态剪枝规则容易引入非完备缺陷的工程痛点（如 Raphael v0.21.0 PR #174 修复 `StepLbSolver` 中不合理的 `TrainedPerfection` 剪枝），Torralba & Hoffmann（2015，*IJCAI*）提出了**基于标签支配模拟的可采纳支配剪枝（Simulation-Based Admissible Dominance Pruning）**：在正交抽象投影的状态转移系统集合上将状态模拟关系 $⪯$ 与标签支配（若 $c(l') \le c(l)$ 且 $l$ 的每个转移均可被 $l'$ 模拟至更优状态，则 $l'$ 支配 $l$）交织求解；其核心命题证明**唯一最粗的标签支配模拟关系必然存在且可在多项式时间内自动计算**，在 A* 搜索中执行 $s(N) ⪯ s(N')\quad ∧\quad g(N') \le g(N)$ 剪枝可严格保证最优性（即便存在 0 步数成本动作如快速改革，亦可借 $h_*^0$ 条件确保强最优）。[^36]

### 3.3 对抗式 100% 抗低品质与球色转移概率估计误差的鲁棒理论映射

常规配方的“100% 抗低品质”需求与高难配方的“服务器球色转移概率估计偏差”问题，在数学上统一归属于鲁棒动态规划（Robust DP）与鲁棒 MDP（RMDP）体系。Iyengar（2005，*Mathematics of Operations Research*）系统奠定了鲁棒动态规划基础：当转移概率模糊集 $\mathcal{P}$ 满足 **$(s, a)$-矩形性**（$\mathcal{P} = \times_{(s,a)}\mathcal{P}_{sa}$，即每个状态-动作对的最坏自然选择彼此独立）时，极小极大鲁棒 Bellman 算子保持压缩映射性质，存在确定性平稳最优策略，且可通过鲁棒值迭代在多项式时间内求得全局最优。Raphael 的“Ensure 100% reliability”对抗式 DP 层，正是将模糊集设定为包含“任意合法步均可触发最高品质 → 低品质”的极端 $(s, a)$-矩形鲁棒实例。[^37]

然而在高难专家配方中，$(s, a)$-矩形假设往往**过度保守**——它允许虚拟对手针对玩家在同一状态 $s$ 下选择的不同动作分别捏造不同的球色概率表，违背了“无论采取何种技能，下一步球色均由服务器同一配方转移概率表采样”的物理耦合事实。Wiesemann, Kuhn & Rustem（2013，*Mathematics of Operations Research*）严格刻画了三类模糊集的计算复杂度与策略形态边界：非矩形全局耦合模糊集破坏了 Bellman 压缩映射，其策略评估与改进均属 **NP-hard**（除非 $P = NP$ 否则不存在常数因子多项式近似算法）；而 **$s$-矩形模糊集**（$\mathcal{P} = \times_{s\in S}\mathcal{P}_s$，允许同一状态内不同动作的转移不确定性耦合、跨状态独立）依然维持广义鲁棒 Bellman 压缩性质，可在多项式时间内借锥规划求解，且最优鲁棒策略一般为**随机化平稳策略**（通过在多个近优动作间分配权重对冲状态级转移不确定性）。[^38]

针对经典 $s$-矩形求解依赖二阶锥/半定规划（SOCP/SDP）导致在线延迟过高的瓶颈，Kumar, Wang, Levy & Mannor（2024，*ICML*）推导出 $L_p$-范数 $s$-矩形鲁棒 Bellman 算子的**闭式解析与线性时间算法**：记名义动作价值 $Q(s, a) = R_0(s, a)\quad +\quad γ \sum_{s'} P_0(s' \mid s, a)v(s')$，状态总不确定惩罚 $σ = α_s\quad +\quad γβ_sκ_q(v)$（其中 $β_s$ 为状态转移核不确定半径，$κ_q(v)$ 为对偶范数 $q$ 下的值函数方差正则项，可在 $O(\midS\mid)$ 时间内由均值、方差或中位数计算），则最优鲁棒值 $x = (T^*U_p^sv)(s)$ 为隐方程 $\sum_a(Q(s, a)\quad -\quad x)^p\mathbb{I}(Q(s, a) \ge x) = σ^p$ 的唯一根（在 $p = 1, 2$ 时存在显式闭式解），对应的最优鲁棒策略呈现精确的**阈值支持结构**：[^39]

$$
\pi^*(a \mid s) \propto (Q(s, a) - x)^{p-1}\,\mathbb{I}(Q(s, a) \ge x)
$$

该理论不仅在数学上证明“低价值方差的策略天然具备更强转移核扰动韧性”，更使得将 $s$-矩形鲁棒备份直接嵌入毫秒级在线树搜索节点成为工程现实。[^40]

### 3.4 随机高难配方的概率规划与随机运筹理论映射

高难专家配方同时叠加了**硬达标阈值、不可避免死胡同、多档/非线性收益及球色等待期权**四大随机规划难题，对应五族顶刊顶会经典理论。

第一族是**目标阈值风险 MDP（Probabilistic Goal MDP）**。在高难配方中，核心目标是最大化完工且品质达标的概率 $\max _π \Pr (q_T^π \ge Q_{\mathrm{target}}\quad ∧\quad p_T^π \ge P_{\max})$，而非风险中性的期望品质 $\max \mathbb{E}[q_T]$。Wu & Lin（1999，*JMAA*）率先研究了依赖目标值的风险最小化 MDP；Xu & Mannor（2011，*IJCAI*）对 Probabilistic Goal MDP 给出了完整的复杂度定理：定理 1 证明有限时域下随机化策略无法超越确定性策略；定理 2 通过背包问题归约证明其判定问题为 **NP-hard**；定理 3 证明最优策略必然依赖已累计收益 $C$，且通过将状态空间增广为 $(s, C)$ 可在伪多项式时间 $O(\mathrm{poly}(T, \midS\mid, \midA\mid, K))$ 内求得精确最优解。这一结论从根本上阐明了为何高难价值网络绝不能像常规宏的 `QualityUbSolver` 那样丢弃绝对已获品质 $q_t$——距离目标品质的精确缺口 $Q_{\mathrm{target}}\quad -\quad q_t$ 直接决定了决策者应当稳步收官还是冒险博弈仓促/大胆加工。[^41]

第二族与第三族分别是**带死胡同目标导向 MDP（MAXPROB / SSPADE / fSSPUDE / iSSPUDE）**与**随机最安全最短路（S3P）**。由于连续低概率厄运（如高速制作连炸且长期不出高效球），高难制作必然包含**不可避免的死胡同（Unavoidable Dead Ends）**，打破了经典随机最短路（SSP）要求存在恰当策略（Proper Policy）的前提。Kolobov, Mausam & Weld（2012，*ICAPS Workshop / UAI*）建立了完整谱系：`MAXPROB` 专注最大化达标概率 $P^*(s) = \max _a \sum_{s'} T(s, a, s')P^*(s')$；`SSPADE` 处理可避免死胡同；`fSSPUDE` 对进入死胡同施加有限惩罚 $D$；而与 FFXIV 限时高难最契合的是 **`iSSPUDE`（无穷惩罚不可避免死胡同 SSP）**——在所有最大化达标概率的动作集合 $A_{P^*}(s)$ 中进一步最小化成功轨迹的条件期望成本 $[J^* \mid P^*](s)$（定理 5 给出如下精确条件 Bellman 方程，定理 7 亦证明存在有限惩罚阈值 $D_{\mathrm{thres}}$ 使 $D > D_{\mathrm{thres}}$ 时 `fSSPUDE` 与 `iSSPUDE` 最优策略重合）：[^42]

$$
[J^* \mid P^*](s) = \min_{a \in A_{P^*}(s)} \Big(C(s, a) + \sum_{s' \in S} \frac{T(s, a, s')P^*(s')}{P^*(s)}[J^* \mid P^*](s')\Big), \quad \forall s : P^*(s) > 0
$$

Steinmetz, Hoffmann & Buffet（2016，*ICAPS* & *JAIR*）进一步提出基于贪心策略子图的 **FRET-π** 与死胡同剪枝启发式，大幅扩展了 MAXPROB 概率规划的求解规模。几乎同期，Teichteil-Königsbuch（2012，*AAAI*）提出的 **S3P**（及其 GPCI 算法）则深刻揭示了带死胡同环境中折扣期望成本或无条件步数惩罚的理论缺陷：若将失败轨迹的步数一并纳入期望惩罚，缩短失败路径反而能降低总成本，从而诱导智能体在劣势局面下“自杀式速死”。S3P 仅对到达目标的路径集合计算无折扣条件期望成本 $C_{G,π}(s)$，精准指出了对标量 `step_penalty`（如 `CraftZero` 中的 0.001 系数）进行理论升级的方向。[^43]

第四族与第五族对应**风险敏感/机会约束规划**与**带期限动态随机背包（DSKP）**。面向收藏品三档阈值与用户可调“炸锅容忍上限 $Δ$”，Hou, Yeoh & Varakantham（2014，*ICAPS*）的 **TVI-DP** 利用强连通分量（SCC）逆拓扑序一次性求得全阈值集合 $θ \in Θ$ 的风险敏感最优策略；Santana, Thiébaux & Williams（2016，*AAAI*）的 **RAO*** 借助可采纳执行风险启发式 $h_{\mathrm{er}}$ 在前向搜索中即时剪除违反机会约束 $\mathrm{er}(b_0 \mid π) \le Δ$ 的高危分支（该思想在 IJCAI 2024 `ConstrainedZero` 中已被推广为自适应安全约束 CC-PUCT 树搜索）；Trevizan 等（2016，*AAAI*；2017）的 **`i-dual`** 则通过占用测度（Occupation Measure）对偶空间的增量行列生成（LP2）求解约束 SSP，较全局 LP 提速最高达 2 个数量级，并可借助 **CM-Map** 将词典序多目标 SSP（L-SSP）转化为序贯约束 SSP（C-SSP）精确求解。与此同时，玩家在有限耐久/步数下权衡“立刻消耗资源推进”还是“以观察/仓促等待高效、高品质或强韧球”的决策结构，在数学上高度同构于 Papastavrou, Rajagopalan & Kleywegt（1996，*Management Science*）与 Kleywegt & Papastavrou（1998，*Operations Research*）建立的**带期限动态随机背包问题（DSKP）**：随机到达的良机（球色）具有不同资源性价比，最优接纳策略严格遵循随剩余容量与剩余期限单调演化的**动态阈值结构**（Arlotto & Xie 2020 进一步证明自适应重优化阈值策略不仅达成对数遗憾界，且在分布上收敛于精确 DP 最优解）。[^44]

### 3.5 后状态值逼近、在线前瞻牛顿步、树搜索、安全护盾与分布式 RL

面对 $10^{13}$ 以上的混合状态空间，精确动态规划必须与现代强化学习、启发式树搜索和形式化安全方法深度融合。

在**后状态学习与亚微秒评估**方向，Tesauro（1995，*CACM*）的 TD-Gammon 与 Jaśkowski（2018，*IEEE Transactions on Games*）的 2048 AI（凭借延迟时间一致性学习、16 阶段权重提升与 1 秒浅层 Expectimax 达到 609,104 平均分与 70% 32768 方块达成率；后续乐观初始化 TD / `TDL2048+` 进一步将 1-ply 至 6-ply 的 32768 达成率从 30.16% 推升至 72.00%、平均分达 625,377） 证实，对动作结算后、环境随机前产生的后状态 $s_t'$ 拟合价值函数 $V(s_t')$，能彻底消除网络输入端的环境随机维度。与此同时，Nasu（2018）在将棋中提出并成为 Stockfish 统治引擎核心的 **NNUE（高效可更新神经网络）**，利用稀疏特征累加器增量更新与 int8/int16 CPU SIMD（AVX2 / AVX-512）量化，使单局面评估降至 1 微秒以下（据社区性能评测与技术综述，Stockfish 借助 NNUE 在消费级多核 CPU 上可达每秒千万级节点评估，工程博客估算高端 CPU 上可达约 6,000 万次估值/秒，从而以约 1,500 倍的吞吐优势在 TCEC 中领先 1.91 亿参数 GPU 驱动的 Leela Chess Zero 约 200 Elo）。[^45]

在**在线多步前瞻的数学机理**上，Bertsekas（2022，*Lessons from AlphaZero* 专著与 *Results in Control and Optimization* 论文，承接其 2020 年代滚动时域 Rollout 理论）给出了极具穿透力的几何解释：**值空间中的一步在线前瞻最小化等价于求解 Bellman 方程的一次广义牛顿步**，而 $ℓ$-步前瞻或在线树搜索则相当于先执行 $ℓ\quad -\quad 1$ 次值迭代以大幅改善牛顿步的初始点。由于牛顿步在收敛域内具备**超线性乃至二次误差收缩效应**，离线价值逼近误差 $\|J~\quad -\quad J^*\|$ 经在线搜索映射后的真实策略性能误差 $\|J_{μ~}\quad -\quad J^*\|$ 会急剧坍缩。这从基础理论上完美解释了第二章中 `CraftZero` 在线服务相比纯策略网络平均暴涨 +23.39 个百分点（BiS+ 档位 58.27% → 98.47%）的实证现象。[^46]

在**随机树搜索与单人启发式搜索**方向，Keller & Helmert（2013，*ICAPS* 最佳学生论文）提出统一的**有限时域试验启发式树搜索（THTS）**框架，显式交替构建决策节点与机会节点，证明融合**部分 Bellman 备份（Partial Bellman Backup）**、启发式值向上传播及已解状态标记的 **DP-UCT** 与有限试验深度 **UCT*** 在理论上优于经典 UCT，并在 IPPC 2011 全部 8 个基准域上击败标准 UCT 与冠军规划器 PROST。在神经搜索侧，Anthony, Tian & Barber（2017，*NeurIPS*）的专家迭代（ExIt）、Danihelka 等（2022，*ICLR*）面向低预算的 **Gumbel MuZero**（根部 Sequential Halving）以及 Antonoglou 等（2022，*ICLR*）显式建模后状态与机会节点的 **Stochastic MuZero** 高度正交互补；LightZero（*NeurIPS* 2023）基准证实二者可无缝叠加，但同时也警示当 2048 随机分支数从 2 增至 5 时，纯 MCTS 收益会大幅下滑。对于确定性收尾或单人精确搜索，Orseau & Lelis（2021，*AAAI*）的策略引导启发式搜索 **PHS***（评估函数 $ϕ(n) = η(n)g(n)/π(n)$，及 Tuero 等 ICML 2025 子目标扩展）提供了严格挂钩策略质量的扩展步数上界，表现远胜单人场景下低效的 PUCT。[^47]

在**形式化安全约束与分布式风险建模**方向，Alshiekh 等（2018，*AAAI*）基于反应式综合安全博弈提出**先验安全护盾（Preemptive Shielding）**：护盾在决策前屏蔽任何可能违背时序逻辑安全规范的危险动作并满足最小干扰性，只要智能体可观测护盾状态且回退分布恒定，乘积 MDP $\hat{M}$ 严格保留标准 RL 的收敛保证——`CraftZero` 的 `FinishSolver` 动作掩码与稳赢接管正是该理论的工程映射。而 Dabney, Ostrovski, Silver & Munos（2018，*ICML*）提出的**隐式分位数网络（IQN）**，借助余弦嵌入 $ϕ(τ)$ 与状态特征的逐元素乘积 $Z_τ(s, a) \approx f(ψ(s)\quad ⊙\quad ϕ(τ))_a$ 及分位数 Huber 损失 $ρ_τ^κ(δ)$，端到端学习回报分布的连续分位数函数 $F_Z^{-1}(τ)$，从而可在推理阶段零重训地执行任意扭曲风险测度（如 CVaR、Wang 扭曲或前景理论 CPW）。[^48]

IQN 之所以是攻克 FFXIV 品质收益优化的理论刚需，源于游戏内品质满度 $r = q_T/Q_{\max}$ 到 HQ 产出概率 $H(r)$ 的**强非线性 S 型悬崖曲线**：0%–64% 区间收益极度平缓（64% 满度仅换取 20% HQ），而在 **73%–79% 区间陡然跃升**（从 34% HQ 飙升至 68% HQ，边际斜率达每 +1% 品质换取 **5.67 个百分点 HQ 概率**），85% 以上再转入凹形饱和区。由 Jensen 不等式可知，任何只预测标量期望品质 $\mathbb{E}[q_T]$ 的价值网络都无法分辨相同均值、不同方差的策略：在 73%–79% 凸悬崖区，高方差搏命策略的真实期望 HQ 率严格高于保守策略；越过拐点进入 80%+ 凹区后，风险偏好瞬间反转，稳健保底策略又大幅压倒搏命策略。[^49]

<figure class="adaptive-svg-chart">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 560" width="920" height="560" role="img" aria-label="品质满度 r 到 HQ 概率 H(r) 的非线性 S 型悬崖与 Jensen 风险偏好反转" font-family="-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans SC', sans-serif">
  <rect x="0" y="0" width="920" height="560" rx="16" fill="var(--chart-bg)" stroke="var(--chart-border)" stroke-width="1.5"/>
  <text x="32" y="42" font-size="18" font-weight="700" fill="var(--chart-title)">品质满度 r 到 HQ 概率 H(r) 的非线性 S 型悬崖与 Jensen 风险偏好反转</text>
  <text x="32" y="66" font-size="12.5" fill="var(--chart-muted)">0%–64% 极度平缓 → 73%–79% 凸悬崖（边际斜率 +5.67 pp/%） → 85%+ 凹形饱和区</text>
  <line x1="32" y1="78" x2="888" y2="78" stroke="var(--chart-border)" stroke-width="1"/>
  <!-- Shaded zones -->
  <rect x="84.0" y="108.0" width="494.1" height="336.0" fill="var(--chart-blue)" fill-opacity="0.08"/>
  <rect x="647.6" y="108.0" width="46.3" height="336.0" fill="var(--chart-orange)" fill-opacity="0.22"/>
  <rect x="740.2" y="108.0" width="115.8" height="336.0" fill="var(--chart-purple)" fill-opacity="0.14"/>
  <!-- Grid & Axes -->
  <line x1="84.0" y1="444.0" x2="856.0" y2="444.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><line x1="84.0" y1="376.8" x2="856.0" y2="376.8" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><line x1="84.0" y1="309.6" x2="856.0" y2="309.6" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><line x1="84.0" y1="242.4" x2="856.0" y2="242.4" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><line x1="84.0" y1="175.2" x2="856.0" y2="175.2" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><line x1="84.0" y1="108.0" x2="856.0" y2="108.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/>
  <line x1="84.0" y1="108.0" x2="84.0" y2="444.0" stroke="var(--chart-border)" stroke-width="1.2"/>
  <line x1="84.0" y1="444.0" x2="856.0" y2="444.0" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="84.0" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0%</text><text x="238.4" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">20%</text><text x="392.8" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">40%</text><text x="547.2" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">60%</text><text x="647.6" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">73%</text><text x="693.9" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">79%</text><text x="740.2" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">85%</text><text x="856.0" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">100%</text>
  <text x="72.0" y="448.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0%</text><text x="72.0" y="380.8" font-size="11" fill="var(--chart-muted)" text-anchor="end">20%</text><text x="72.0" y="313.6" font-size="11" fill="var(--chart-muted)" text-anchor="end">40%</text><text x="72.0" y="246.4" font-size="11" fill="var(--chart-muted)" text-anchor="end">60%</text><text x="72.0" y="179.2" font-size="11" fill="var(--chart-muted)" text-anchor="end">80%</text><text x="72.0" y="112.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">100%</text>
  <text x="470.0" y="486.0" font-size="12.5" font-weight="600" fill="var(--chart-text)" text-anchor="middle">品质满度 r = q_T / Q_max</text>
  <text x="26" y="276.0" font-size="12.5" font-weight="600" fill="var(--chart-text)" text-anchor="middle" transform="rotate(-90 26 276.0)">HQ 产出概率 H(r)</text>
  <!-- Zone labels -->
  <text x="331.0" y="130.0" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)" text-anchor="middle">平缓区 (0–64%)</text>
  <text x="670.7" y="130.0" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">凸悬崖 (73–79%)</text>
  <text x="798.1" y="130.0" font-size="11.5" font-weight="700" fill="var(--chart-purple-text)" text-anchor="middle">凹饱和区 (85%+)</text>
  <!-- S-Curve -->
  <path d="M 84.0,444.0 L 91.7,443.3 L 99.4,442.7 L 107.2,442.0 L 114.9,441.4 L 122.6,440.7 L 130.3,440.1 L 138.0,439.5 L 145.8,438.8 L 153.5,438.2 L 161.2,437.5 L 168.9,436.9 L 176.6,436.2 L 184.4,435.6 L 192.1,434.9 L 199.8,434.2 L 207.5,433.5 L 215.2,432.8 L 223.0,432.1 L 230.7,431.3 L 238.4,430.6 L 246.1,429.8 L 253.8,429.0 L 261.6,428.2 L 269.3,427.4 L 277.0,426.6 L 284.7,425.8 L 292.4,424.9 L 300.2,424.1 L 307.9,423.2 L 315.6,422.3 L 323.3,421.5 L 331.0,420.6 L 338.8,419.6 L 346.5,418.7 L 354.2,417.8 L 361.9,416.8 L 369.6,415.8 L 377.4,414.8 L 385.1,413.7 L 392.8,412.7 L 400.5,411.6 L 408.2,410.5 L 416.0,409.4 L 423.7,408.2 L 431.4,407.0 L 439.1,405.9 L 446.8,404.7 L 454.6,403.5 L 462.3,402.3 L 470.0,401.1 L 477.7,399.9 L 485.4,398.7 L 493.2,397.3 L 500.9,396.0 L 508.6,394.5 L 516.3,393.0 L 524.0,391.4 L 531.8,389.7 L 539.5,387.9 L 547.2,386.0 L 554.9,383.9 L 562.6,381.7 L 570.4,379.3 L 578.1,376.8 L 585.8,374.0 L 593.5,370.7 L 601.2,366.8 L 609.0,362.4 L 616.7,357.3 L 624.4,351.6 L 632.1,345.1 L 639.8,337.9 L 647.6,329.8 L 655.3,317.2 L 663.0,298.4 L 670.7,276.1 L 678.4,253.1 L 686.2,232.0 L 693.9,215.5 L 701.6,202.7 L 709.3,190.8 L 717.0,179.9 L 724.8,170.2 L 732.5,161.9 L 740.2,155.0 L 747.9,149.3 L 755.6,144.0 L 763.4,139.2 L 771.1,134.8 L 778.8,130.9 L 786.5,127.4 L 794.2,124.2 L 802.0,121.4 L 809.7,119.0 L 817.4,116.9 L 825.1,115.0 L 832.8,113.3 L 840.6,111.6 L 848.3,109.8 L 856.0,108.0" fill="none" stroke="var(--chart-blue)" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"/>
  <!-- Anchor points & annotations -->
  <line x1="578.1" y1="376.8" x2="578.1" y2="444.0" stroke="var(--chart-muted)" stroke-width="1" stroke-dasharray="3 2"/>
  <circle cx="578.1" cy="376.8" r="5" fill="var(--chart-blue)" stroke="var(--chart-bg)" stroke-width="2"/>
  <rect x="466.1" y="388.8" width="112" height="24" rx="12" fill="var(--chart-bg)" stroke="var(--chart-blue-border)" stroke-width="1"/>
  <text x="522.1" y="404.8" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)" text-anchor="middle">64% → 20% HQ</text>
  <circle cx="647.6" cy="329.8" r="5" fill="var(--chart-orange)" stroke="var(--chart-bg)" stroke-width="2"/>
  <circle cx="693.9" cy="215.5" r="5.5" fill="var(--chart-orange)" stroke="var(--chart-bg)" stroke-width="2"/>
  <!-- Cliff slope callout box -->
  <rect x="431.4" y="235.7" width="198" height="52" rx="8" fill="var(--chart-bg)" stroke="var(--chart-orange-border)" stroke-width="1.2"/>
  <text x="530.4" y="255.7" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">73% → 34% ｜ 79% → 68%</text>
  <text x="530.4" y="273.7" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">边际斜率 +5.67 pp / +1% r</text>
  <line x1="629.4" y1="261.7" x2="643.6" y2="325.8" stroke="var(--chart-orange)" stroke-width="1.2"/>
  <!-- Concave callout -->
  <rect x="508.6" y="138.2" width="188" height="24" rx="12" fill="var(--chart-bg)" stroke="var(--chart-purple-border)" stroke-width="1"/>
  <text x="602.6" y="154.2" font-size="11" font-weight="600" fill="var(--chart-purple-text)" text-anchor="middle">85%+ 收益转入凹形饱和</text>
  <line x1="696.6" y1="150.2" x2="740.2" y2="155.0" stroke="var(--chart-purple)" stroke-width="1" stroke-dasharray="3 2"/>
  <!-- Bottom Jensen Explanation -->
  <rect x="32" y="486" width="420" height="58" rx="10" fill="var(--chart-orange-bg)" stroke="var(--chart-orange-border)" stroke-width="1"/>
  <text x="48" y="508" font-size="12" font-weight="700" fill="var(--chart-orange-text)">73%–79% 凸悬崖（Jensen：E[H(r)] &gt; H(E[r])）</text>
  <text x="48" y="528" font-size="11.2" fill="var(--chart-text)">同均值下高方差搏命策略期望 HQ 更高；IQN 自动切换风险寻求（+6.80 pp）</text>
  <rect x="468" y="486" width="420" height="58" rx="10" fill="var(--chart-purple-bg)" stroke="var(--chart-purple-border)" stroke-width="1"/>
  <text x="484" y="508" font-size="12" font-weight="700" fill="var(--chart-purple-text)">80%+ 凹饱和区（Jensen 反转：E[H(r)] &lt; H(E[r])）</text>
  <text x="484" y="528" font-size="11.2" fill="var(--chart-text)">越过拐点风险偏好瞬间反转，稳健保底策略胜出（规避 -16.13 pp 崩盘）</text>
</svg>
<figcaption>图 3：品质满度 r 与 HQ 产出概率 H(r) 的非线性 S 型悬崖曲线及 Jensen 风险偏好反转</figcaption>
</figure>

### 3.6 离散工次与 45 秒连续实时时钟耦合（Material Miracle）→ 时间依赖 MDP

宇宙探索专属技能 `Material Miracle` 打破了传统回合制决策“单步时间齐次”的隐含假设：开启后启动 **45.0 秒物理倒计时**，期间每步必出非通常高难球色，但增益技能动画锁仅约 2.0 秒，作业/加工技能约 3.0 秒，且真实交互中每步叠加随机网络与操作延迟抖动 $δ_t$。因此，在该 45 秒窗口内释放 2 秒技能相比 3 秒技能能挤出额外保底彩球工次，状态价值显式成为剩余连续时间 $τ \in [0, 45]$ 的函数。[^50]

Boyan & Littman（2000，*NeurIPS*）提出的时间依赖马尔可夫决策过程（Time-Dependent MDP, TMDP）恰好提供了这一离散—连续时间耦合结构的精确数学刻画。在 TMDP 中，每个离散状态 $x$ 关联一维时间价值函数 $V^*(x, τ)$，在不存在有利“空等（dawdling）”操作的 FFXIV 制作场景下满足带耗时分布卷积的广义 Bellman 方程：[^51]

$$
V^*(x, \tau) = \max_{a \in \mathcal{A}(x)} \sum_{\mu \in \mathcal{M}(x,a)} L(\mu \mid x, a, \tau) \int_0^\infty P_\mu(\Delta t)\,\big[R(\mu, \tau, \Delta t) + V^*(x'_\mu, \max(0, \tau - \Delta t))\big]\,d(\Delta t)
$$

Boyan & Littman 证明：当回报与转移概率关于时间分段线性/分段常数，且动作耗时概率密度 $P_μ(Δt)$ 为离散分布（如按 0.1 秒粒度离散化的“2.0 秒 / 3.0 秒 + 延迟抖动”经验分布）时，**分段线性时间价值函数 $V_x(τ)$ 在加法、取最大值与卷积算子下严格封闭**，可直接操纵线性分段进行精确备份而非暴力高密时间网格离散化。[^52]

### 3.7 全景数学抽象—顶刊/顶会文献—FFXIV 工程映射总表

表 5 汇总了上述六大数学子结构与高可信顶刊/顶会论文及 FFXIV 求解器工程落地接口的一一对应关系。

| FFXIV 工匠机制问题 | 严格数学模型抽象 | 代表性顶刊/顶会文献 | 核心数学机理与 FFXIV 工程落地接口 |
| --- | --- | --- | --- |
| 常规配方质量/步数/耗时确定性宏优化 | 非线性 REF 资源受限最短路（RCSPP）与多目标词典序搜索 | Irnich & Desaulniers (2005 *Col. Gen.*); Lozano & Medaglia (2013 *COR* Pulse); Sadykov et al. (2021 *Transp. Sci.* Bucket Graph); Mandow (2010 *JACM* NAMOA*); Hernández et al. (2020 *ICAPS* / 2023 *AIJ* BOA*) | 桶图分组支配 + 桶弧缩减消除 + BOA* 常数 $O(1)$ 标量支配检验，直接加速 Raphael / Rapidium 主循环并落地 `DurationLbSolver` |
| 多维状态组合爆炸与 WASM 4 GB 内存墙 | 序列多值决策图（MDD）离散松弛与缓存分支定界 | Cire & van Hoeve (2013 *OR*); Bergman et al. (2016 *INFORMS JoC*); Coppé, Gillard & Schaus (2024 *INFORMS JoC* B&B+C) | 受控宽度 $W$ 受限/松弛 MDD 界估计 + 精确割集 $θ$-阈值缓存与首活跃层内存回收，突破内存瓶颈 |
| 增益交互手写剪枝易引入非完备缺陷 | 标签支配模拟与可采纳状态支配剪枝 | Torralba & Hoffmann (2015 *IJCAI*) | 多项式时间自动计算唯一最粗标签支配模拟关系 $⪯$，自动验证并发现安全剪枝规则（消除 PR #174 类隐患） |
| 100% 防低品质 & 服务器球色概率未知/偏差 | $(s, a)$-矩形与 $s$-矩形鲁棒动态规划 / 鲁棒 MDP | Iyengar (2005 *MOR*); Wiesemann, Kuhn & Rustem (2013 *MOR*); Kumar et al. (2024 *ICML*) | 闭式 $L_p$ 方差正则 $κ_q(v)$ 与阈值支持策略，在在线树备份中以线性时间对冲球色转移核估计误差 |
| 高难达标概率最大化、耐久归零死胡同与步数权衡 | 目标阈值风险 MDP、带死胡同目标导向 MDP 与 S3P | Wu & Lin (1999 *JMAA*); Xu & Mannor (2011 *IJCAI*); Kolobov et al. (2012 MAXPROB/iSSPUDE); Steinmetz et al. (2016 *ICAPS/JAIR*); Teichteil-Königsbuch (2012 *AAAI* S3P) | 严格证明累计品质不可丢弃；以 S3P / iSSPUDE 仅对成功路径计算条件步数成本，根除步数惩罚对生存率的畸变 |
| 多档收藏品/炸锅风险上限 & 等待高效/红球博弈 | 风险敏感/机会约束规划 & 带期限动态随机背包（DSKP） | Hou et al. (2014 *ICAPS* TVI-DP); Santana et al. (2016 *AAAI* RAO*); Trevizan et al. (2016/17 i-dual); Papastavrou (1996 *MS*); Kleywegt & Papastavrou (1998 *OR*) | 可采纳执行风险界 $h_{\mathrm{er}}$ 与 CC-PUCT 安全剪枝；刻画钓鱼/等待（观察/仓促）的剩余资源—步数动态阈值 |
| 高分支随机树实时决策、防炸锅与非线性 HQ 悬崖 | 后状态值逼近、NNUE、在线牛顿步、THTS、安全护盾与 IQN | Tesauro (1995 *CACM*); Jaśkowski (2018 *IEEE ToG*); Nasu (2018 NNUE); Keller & Helmert (2013 *ICAPS* THTS); Bertsekas (2022); Alshiekh et al. (2018 *AAAI*); Dabney et al. (2018 *ICML* IQN); Danihelka & Antonoglou (2022 *ICLR*); Orseau & Lelis (2021 *AAAI* PHS*) | 后状态剥离随机分支 + 亚微秒 SIMD + DP-UCT 部分 Bellman 备份 + 零炸锅先验护盾 + IQN 连续分位数积分 |
| 宇宙探索 `Material Miracle` 45 秒实时倒计时 | 时间依赖 MDP（TMDP） | Boyan & Littman (2000 *NeurIPS*) | 离散动作耗时（2s/3s + 延迟抖动）卷积更新分段线性价值函数 $V(x, τ)$，实现时变最优技能排程 |

[^53]

## 四、跨领域同构场景的方法论迁移与技术路线边界

将 FFXIV 生产问题的数学抽象横向投射至游戏 AI、运筹调度与科学规划五大同构领域，有助于清晰识别各类算法的真实胜任边界，避免将高昂或不匹配的方法生搬硬套至生产求解器中。

### 4.1 肉鸽卡牌（《杀戮尖塔 1 & 2》）与棋类/2048：局部搜索与高速估值的黄金分工

肉鸽卡牌构筑游戏《杀戮尖塔 1 & 2》（*Slay the Spire 1 & 2*）与 FFXIV 高难制作共享“短中期回合严约束 + 局部随机抽牌/事件 + 不可逆死亡惩罚”的同构结构。根据 *Slay the Spire* AI 开源项目全谱系索引（覆盖规则启发、搜索仿真、强化学习、模仿学习与大语言模型五大流派），该领域已形成两条极具普适性的工程规律。第一，**强战术微操必须依赖精确模拟器上的在线搜索**：所有顶尖 Bot 在战斗回合内均强制运行在线树搜索（例如 `Bottled AI` 以手写战外规则 + 战斗搜索取得 20%–52% 胜率，而社区报告攻克 STS2 进阶 10 的前沿方案亦采用“PPO 处理战外选牌路径 + Gumbel MCTS 配 Sequential Halving 处理战斗出牌”的混合架构），直接用无模型 RL 端到端学习战斗微操的尝试几乎全部以失败告终——这与 FFXIV 中 `byregot-bot` 策略坍缩以及 `CraftZero` 纯策略网络仅 21%–58% 达标率形成跨游戏互证。第二，**模拟器 RNG 泄露（SL vs NoSL）陷阱与 LLM 推理边界**：STS2 社区 AlphaZero 类 Mod 的作者实测报告称，允许搜索窥探真实随机数种子（SL 模式）会制造虚假高胜率，切回真实玩家盲测视角（NoSL）后胜率骤降至约 40%（铁甲战士 Dread 模式约 12%，且自博弈 CPU 算力月租高达数千美元），这对 FFXIV 评测基准严格隔离环境与搜索随机流提出了硬性要求；而直接将游戏状态序列化给 LLM 决策（该索引记录的 16 个 STS LLM 项目，含 `AgenticSTS` 等）普遍暴露出单步延迟极高、长时域精确算术规划薄弱的问题，印证 LLM 不适合作为 FFXIV 在线微操控制器。[^54]

在完全信息棋类与随机数字益智游戏 2048 中，**估值吞吐与搜索深度的交换律**展现得尤为彻底。国际象棋 TCEC 超级决赛的长期格局显示，即便 Leela Chess Zero 依托 1.91 亿参数深度 Transformer 网络在 GPU 上提供极高单点直觉，Stockfish 仍凭借增量更新与 int8/int16 SIMD 量化的轻量 CPU NNUE 实现数百至上千倍的节点评估吞吐优势，借深层搜索稳定压制对手（技术剖析估算每多 1 层有效搜索深度约值 50–70 Elo）。在 2048 中，Jaśkowski（2018）与 `TDL2048+` 借后状态 n-tuple 估值 + 浅层 Expectimax 将 32768 达成率推高至 70%–72%，而深度网络驱动的 Stochastic MuZero 在 LightZero 基准中一旦遭遇 5 种随机方块的高熵环境便显著退化。这一对比直接指明了 `CraftZero`（376 万参数 fp32 ResNet）的演进重心：在 FFXIV 这样转移规则完全解析且单步模拟仅需数百纳秒的领域，以轻量 SIMD 后状态网络换取 10–50 倍的树搜索吞吐，收益远超盲目加深神经网络。此外，浏览器将棋 NNUE 的 99 次受控消融实验还敲响了训练目标警钟：**离线验证损失或教师拟合度的提升（如从 87.4% 升至 96.2%）并不自动转化为实战胜率提升**，甚至出现验证集最优模型实战惨败（6 胜 21 负，p = 0.006）的反常现象——核心原因在于树搜索真正依赖的是同层兄弟节点的**相对排序准确性**而非绝对标量均方误差。[^55]

### 4.2 MMORPG 战斗循环优化的边界辨析

表面看来，MMORPG 战斗循环与 FFXIV 制作循环均为“增益窗口对齐 + 资源池管理 + 随机 Proc 响应”。在《魔兽世界》中，`SimulationCraft`（SimC）及其游戏内提示插件 `Hekili` 采用高可读性、基于条件的动作优先级列表（APL）配合自适应标准误差终止（`target_error`）的蒙特卡洛仿真优化配装与循环；FFXIV 战斗侧亦衍生出 `RotationSolverReborn` 等规则循环插件。学术前沿则演化出两条特色路线：其一是 Pfau 等发表于 **CHI 2024** 的共创研究（在《激战 2》中以启发式驱动 RL 结合“循环对比视图 Contrast View”向 n = 526 名玩家提供行为级诊断，实证录得具有统计显著性 p < 0.05 的实战 DPS 提升）；其二是 **TRACE** 框架，通过联合学习状态嵌入与技能语义动作嵌入实现不同 MMORPG 职业间的跨动作空间 RL 策略迁移。[^56]

但必须明确战斗循环与制作求解的**结构性数学边界**：战斗循环多属长时域（3–10 分钟）近稳态期望 DPS 优化，单步偏差通常仅带来边际输出损失而不会瞬间归零，因而人工精调的静态 APL 即可逼近最优；相反，FFXIV 制作（特别是高难配方）属于**短时域强终端悬崖规划**，差 1 点进展或耐久即彻底炸锅且品质存在 73%–79% 悬崖，依赖静态优先级列表（即 Artisan `ExpertSolver` 所走路线）必然在跨期资源统筹上产生系统性短视。不过，CHI 2024 的“人机循环对比视图”极具跨界迁移价值：下一代高难求解器可内置复盘对比面板，将玩家实机日志与最优神经符号树策略逐回合对照，直观定位漏抓高效/好兆头窗口的失分点。[^57]

### 4.3 建造、炼金与配装组合优化的 MILP / CP-SAT / SAT 边界

横向审视《异星工厂》（*Factorio*）、《炼金工房》（*Atelier*）与《怪物猎人》（*Monster Hunter*）三类高复杂度数值游戏，可精准划出通用组合求解器（MILP / CP-SAT / SAT）的适用疆界。在《异星工厂》中，稳态产线配方与机器配比构成典型线性流平衡，开源全自动设计工具 `factorio_optimizer_v2` 直接以线性规划（LP）秒解配比（涵括副产物与裂解），随后用模拟退火布局并用芯片布线同款协商拥塞算法铺设传送带（单区块紧凑度达人工极限设计的 110%–130%）；小规模机器人商城布局（`factorio_optimizer` v1）与传送带平衡器（`factorio-tools/balancer.py`）则采用 **Google OR-Tools CP-SAT**，而 34 格地下带交织等纯布尔空间拓扑极值问题交由 **SAT 求解器**（如 `Factorio-SAT`）穷举证伪。在《炼金工房》系列（《苏菲》《莉迪与苏瑞》《莱莎》《优米雅》）中，调合自然解耦为跨配方特性遗传的超图/DAG 最短路搜索（如 `serity.github.io/ryza`、`puni_searching`） 与炼金釜 4×4 面板上的二维多联骨牌覆盖拼图。在《怪物猎人》配装优化中，面向数千防具、护石与装饰品孔位的离散技能组合，`Athena's ASS`、`MHArmory`（含 OpenCL 加速分支）与 `MHWilds Armor Set Search` 普遍采用按技能/孔位打分的 DFS 剪枝或整数线性规划（ILP/MILP）精确求解。[^58]

跨游戏比对得出的技术路线边界异常清晰：**FFXIV 魔晶石禁断配装与食药选型**与《怪物猎人》配装及《异星工厂》稳态配比完全同构，非常适合交由 **MILP / CP-SAT** 在秒级内全局寻优；而 **FFXIV 制作技能序列本身**因存在高阶状态依赖乘算增益、多级整数截断与条件触发，硬编码为时间展开的 MILP 或 SAT 会因大 M 线性化松弛过于松散而迅速崩溃，必须回归专用状态空间搜索（RCSPP 桶图 / MDD）或神经符号树搜索。

### 4.4 运筹学、工业调度与科学规划场景的技术迁移

在更广泛的工业运筹与科学计算领域，六类同构场景为 FFXIV 求解器提供了直接可迁移的工程范式。

首先，在资源受限最短路与带时间窗车辆路径（RCSPP / VRPTW）领域，列生成（Branch-and-Price）定价子问题已将带资源扩展函数的标签设定算法推向极致——正如第三章所述，双向标签扩展（Righini & Salani 2006）、桶图分组支配与缩减成本桶弧消除（Sadykov, Uchoa & Pessoa 2021）以及 Pulse 深度优先分支定界（Lozano, Duque & Medaglia 2015/2016）是解决大规模多维资源约束路径问题的工业级标配，直接对应 FFXIV 确定性宏引擎的内存与剪枝提速。[^59]

其次，在受限资源项目调度（RCPSP / MRCPSP / SRCPSP）领域，融合约束传播、惰性子句生成（LCG）与 CDCL 的开源求解器 **Google OR-Tools CP-SAT** 近年来异军突起。`PyJobShop`（2025）横跨 9,280 个调度基准实例（900 秒限时）的严格对标显示，OR-Tools CP-SAT 在非排列调度问题上输出了大幅强于商业标杆 IBM ILOG CP Optimizer 的对偶下界——柔性车间调度（FJSP）平均最优间隙仅 **1.04%**（对比 CP Optimizer 的 27.67%，相对偏差 RPD 0.68% 对比 0.99%），多模式项目调度（MMRCPSP）平均最优间隙 **0.94%**（对比 6.65%，且 CP Optimizer 在 4% 实例上未能求得可行解）；2026 年最新研究进一步验证 CP-SAT 可在 600 秒内求通全部 3,287 个 J10–J20 MRCPSP 实例。但 CP-SAT 缺乏原生排列约束接口（强排列流车间问题限于 100 任务内，平均 RPD 19.94% 劣于 CP Optimizer 的 7.76%），而在随机不确定性下（SRCPSP）业界则严格划分为预测、前瞻鲁棒与反应式重排三层架构，这恰与 FFXIV“离线精确宏—高难鲁棒神经策略—实机重解与稳赢接管”三层防线高度同源。[^60]

第三，在化工批调度（STN / RTN）领域，Kondili 等（1993）的状态任务网络与 Pantelides（1994）的资源任务网络是反应釜清洗、换产与原料守恒的离散时间 MILP 经典框架。Hubbs 等（2020 *Computers & Chemical Engineering*；及 2021 年陶氏化学连续反应器工业落地研究）在随机需求与非计划停机场景下将 DRL 与滚动时域 MILP 对照，实证 DRL 在真实工厂中将产品可得率从人工排产的 **85% 提至 99%**；但作者揭示了一项极其关键的风险规律——**当实时输入状态在 PCA 特征空间中偏离训练分布中心时，DRL 调度性能急剧衰减**，因此生产环境必须监测 PCA 分布外距离并在超限时触发安全回退。这直接警示 FFXIV 神经高难求解器面对 8.0 新数值体系或异常配装时，必须具备特征漂移监测与纯符号安全兜底。[^61]

第四，在能源储能与水电优化（SDDP / Forward ADP）**领域，Pereira & Pinto（1991）提出的**随机对偶动态规划（SDDP）及其结合半定松弛的马尔可夫场景格扩展（在最优 AC 潮流储能调度中实现低于 3% 的最优间隙，并较滚动确定性规划创造 +27% 额外价值）高度依赖阶段子问题凸性以构建 Benders 割平面，难以直接搬用于 FFXIV 离散非凸整数增益；相反，Powell 体系的前向近似动态规划（Forward ADP）直接在后决策状态上迭代拟合值函数逼近器（VFA），与 FFXIV 后状态 TD(λ) / NNUE 高度同构。[^62]

第五与第六类同构场景分别来自**计算机辅助化学逆合成（CASP）**与**数值自动规划（ENHSP / LLM-for-ESG）**。化学逆合成需在海量反应空间中构建连接目标分子与可购原料的 **AND-OR 合成树**：继 Segler 等（2018）在 OR 树上应用神经 MCTS 之后，Chen 等（2020，*ICML*）提出的 **`Retro*`** 改用神经引导 A* 直接求解 AND-OR 树并显著超越纯 MCTS；Zhao 等（2024）的 **`MEEA`** 则将 MCTS 探索前瞻嵌入 A* 开放集筛选并加入路径一致性正则以抑制神经启发式噪声——这为 FFXIV 交替 OR（决策）/ AND-Chance（球色）树搜索提供了跳出纯 MCTS 的混合搜索范本。而在域无关数值规划领域，Scala 等的 `ENHSP`（基于 AIBR 区间删减松弛或线性算子计数 LM-cut）在面对强非线性乘算效应与密集事件触发时松弛界易退化；近期 ICAPS 前沿提出的 LLM-for-ESG（显式后继生成器启发式合成）则展现出全新工程路径——直接将 Rust 编写的精确模拟器后继函数交给 LLM，由其一次性生成可编译运行的专用 Rust 启发式函数嵌入 GBFS/A*，彻底规避规划期重复调用 LLM 的高昂延迟，非常适合作为未来大版本新技能上线初期自动发掘紧致启发界或候选剪枝规则的辅助研发工具。[^63]

| 跨领域同构场景 | 主导最优技术范式 | 核心数学共通点 | 对 FFXIV 求解器的直接启示与不可逾越边界 |
| --- | --- | --- | --- |
| **《杀戮尖塔 1 & 2》** | 宏观 PPO/规则 + 局部战斗 Gumbel MCTS / 搜索 | 短时域严约束战术博弈 + 随机事件 + 严禁 RNG 泄露 | 印证“纯 RL 无法单挑战术微操，必须叠加在线搜索”；基准测试须严守 NoSL 隔离 |
| **国际象棋 / 2048** | NNUE 亚微秒 CPU SIMD + 深层搜索 / 后状态 Expectimax | 规则完全解析、以高吞吐估值换搜索深度 | 后状态剥离随机分支；离线验证损失不等同于实战胜率，需注重同层排序训练 |
| **MMORPG 战斗循环** | SimulationCraft APL / CHI 2024 协同 RL / TRACE | 增益窗口对齐 + Proc 触发响应 | **边界**：稳态期望 DPS 允许静态 APL，FFXIV 硬死胡同不行；可迁移 CHI 2024“对比视图”复盘 UX |
| **《异星工厂》/《炼金》/《怪猎》** | LP / CP-SAT / SAT / DAG 最短路 / 配装 ILP | 离散资源槽位、组合拼图与阈值约束 | **边界**：魔晶石禁断配装高度适配 MILP / CP-SAT；制作动作序列因非线性状态依赖不宜硬编 MILP |
| **RCSPP / VRPTW** | 双向桶图标签算法 + 缩减成本弧消除 + Pulse 分支定界 | 非线性资源扩展函数与帕累托标签支配 | 直接指导 Raphael / Rapidium 升级桶间界剪枝、桶弧消除与双向拼接 |
| **RCPSP / 化工 STN / 储能 ADP** | CP-SAT、Forward ADP、在线 DRL + PCA OOD 监控 | 有限资源预算、设备退化与随机扰动 | 警惕 DRL 在 PCA 特征漂移下的静默失效，强制配备符号安全兜底；非凸离散性制约 SDDP |
| **化学逆合成（CASP）& 数值规划** | Retro* AND-OR 神经 A*、MEEA、LLM-for-ESG | 交替 AND/OR 树规划 + Rust 显式后继模拟器 | 借鉴 AND-OR 混合树搜索结构；LLM 应定位于离线合成编译期启发式代码，而非在线推理 |

[^64]

## 五、下一代 FFXIV 能工巧匠求解器的具体进步空间与研究路线图

综合前四章的工程实证、形式化理论映射与跨领域边界分析，当前 FFXIV 高难求解领域最具代表性的两大前沿范式恰好存在高度互补的短板：以 `CraftZero` 为代表的**重型 ResNet + 符号证书 + Gumbel MCTS** 路线虽具备零炸锅护盾与稳赢接管，但 376 万参数 fp32 网络单次模拟综合开销约 140.6 微秒（按 `val_7x` 192 次模拟单线程 p50 耗时 27.00 ms 折算），在 15–50 ms 的实时交互预算内仅能执行约 106–355 次模拟，且采用标量期望价值头与标称球色概率假设；而以 NNUE 后状态 + 浅层 Expectimax 为代表的**极速估值路线**虽能凭借 CPU SIMD 将单局面推理压缩至 1 微秒量级，却在均匀全宽展开下受制于约 42 倍单层有效分支因子（50 ms 内均匀深度仍不足 2.8 层），且缺少符号级零炸锅硬担保与稳赢精准收尾。面向 7.5x 乃至未来 8.0 大版本，下一代求解器可在以下七个具体方向实现系统性跃升。[^65]

### 5.1 架构融合：NNUE 后状态估值 + 符号安全护盾/稳赢接管 + 选择性 DP-UCT 树搜索

下一代高难核心引擎的最优解并非在重型 ResNet-MCTS 与浅层 NNUE-Expectimax 之间二选一，而是实施三层深度融合。在**估值层**，构建亚微秒级多头 NNUE 后状态网络：将输入拆解为“低频静态配方与三维属性特征（整局制作仅计算一次基线投影）”与“增量更新的离散动态资源与增益特征（耐久、CP、剩余进展/品质桶、9 维增益状态与连击寄存器）”，网络主体压缩至 int16/int8 量化的 AVX2 / AVX-512 SIMD 架构（例如 $256 \to 32 \to 32$ 隐层，权重体积控制在 500 KB 以内以常驻 CPU L2 缓存），且严格定义在**后状态 $s_t'$** 上，彻底省去网络对 7–9 种球色的重复编码。在**安全与终局层**，完整集成并轻量化改编自 Raphael 的 `FinishSolver`、`QualityUbSolver` 与 `StrictHandoffController`：每个决策节点先以 $O(1)$ 查表应用最小干扰先验安全护盾（Alshiekh et al. 2018），屏蔽一切不可完工分支；一旦检测到 `robust_dominated` 稳赢状态，立即无缝移交确定性精确宏执行，将炸锅率与稳赢丢局率死锁在 0.00%。在**搜索层**，以 Keller & Helmert（2013）的 **选择性 DP-UCT** 替代均匀 Expectimax 与纯蒙特卡洛平均备份：根节点保留 Gumbel Sequential Halving 保障低预算下的强动作甄别，树内机会节点执行精确条件概率加权的部分 Bellman 备份与已解子树剪枝，将绝大多数节点预算聚焦于高分歧关键路径（有效选择性分支因子约 4.5，远低于均匀展开的 42）。[^66]

为定量验证该融合架构在不同实时延迟预算（1 ms、5 ms、15 ms、50 ms）下的算力—深度跃升，以及 `Material Miracle` 45 秒实时钟在不同延迟抖动与技能配比下的可用彩球步数窗口，下图汇总了基于实测吞吐与 50,000 次蒙特卡洛仿真的工程量化推演。

<figure class="adaptive-svg-chart">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 650" width="920" height="650" role="img" aria-label="下一代融合架构工程量化推演：实时延迟前瞻深度与 Material Miracle 45 秒彩球窗口" font-family="-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans SC', sans-serif">
  <rect x="0" y="0" width="920" height="650" rx="16" fill="var(--chart-bg)" stroke="var(--chart-border)" stroke-width="1.5"/>
  <text x="32" y="42" font-size="18" font-weight="700" fill="var(--chart-title)">下一代融合架构工程量化推演：实时延迟前瞻深度与 Material Miracle 45 秒彩球窗口</text>
  <text x="32" y="66" font-size="12.5" fill="var(--chart-muted)">基于实测吞吐与 50,000 次蒙特卡洛仿真的算力—深度跃升与有效保底彩球工次评估</text>
  <line x1="32" y1="78" x2="888" y2="78" stroke="var(--chart-border)" stroke-width="1"/>
  <!-- Top Panel -->
  <rect x="32" y="94" width="856" height="248" rx="12" fill="var(--chart-panel)" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="52" y="120" font-size="14" font-weight="700" fill="var(--chart-subtitle)">面板一：实时延迟预算 vs 关键路径前瞻深度（对数分支因子推演，有效分支因子 42 vs 4.5）</text>
  <!-- Legend -->
  <rect x="474" y="107" width="12" height="12" rx="2.5" fill="var(--chart-orange)"/>
  <text x="492" y="117" font-size="11.5" fill="var(--chart-text)">均匀 Expectimax (b≈42)</text>
  <rect x="652" y="107" width="12" height="12" rx="2.5" fill="var(--chart-blue)"/>
  <text x="670" y="117" font-size="11.5" fill="var(--chart-text)">选择性 DP-UCT + NNUE (b≈4.5)</text>
  <line x1="96.0" y1="290.0" x2="856.0" y2="290.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="84.0" y="294.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0 层</text><line x1="96.0" y1="252.7" x2="856.0" y2="252.7" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="84.0" y="256.7" font-size="11" fill="var(--chart-muted)" text-anchor="end">2 层</text><line x1="96.0" y1="215.3" x2="856.0" y2="215.3" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="84.0" y="219.3" font-size="11" fill="var(--chart-muted)" text-anchor="end">4 层</text><line x1="96.0" y1="178.0" x2="856.0" y2="178.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="84.0" y="182.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">6 层</text>
  <line x1="96.0" y1="290.0" x2="856.0" y2="290.0" stroke="var(--chart-border)" stroke-width="1.2"/>
  <rect x="145.0" y="257.7" width="42" height="32.3" rx="4" fill="var(--chart-orange)"/><rect x="195.0" y="215.7" width="42" height="74.3" rx="4" fill="var(--chart-blue)"/><text x="166.0" y="251.7" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">1.73</text><text x="216.0" y="209.7" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)" text-anchor="middle">3.98</text><text x="191.0" y="308.0" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="middle">1 ms</text><rect x="335.0" y="249.5" width="42" height="40.5" rx="4" fill="var(--chart-orange)"/><rect x="385.0" y="195.9" width="42" height="94.1" rx="4" fill="var(--chart-blue)"/><text x="356.0" y="243.5" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">2.17</text><text x="406.0" y="189.9" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)" text-anchor="middle">5.04</text><text x="381.0" y="308.0" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="middle">5 ms</text><rect x="497.0" y="144.0" width="148" height="184.0" rx="8" fill="var(--chart-orange)" fill-opacity="0.08" stroke="var(--chart-orange-border)" stroke-width="1" stroke-dasharray="4 3"/><rect x="525.0" y="244.1" width="42" height="45.9" rx="4" fill="var(--chart-orange)"/><rect x="575.0" y="182.1" width="42" height="107.9" rx="4" fill="var(--chart-blue)"/><text x="546.0" y="238.1" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">2.46</text><text x="596.0" y="176.1" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)" text-anchor="middle">5.78</text><text x="571.0" y="308.0" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="middle">15 ms</text><rect x="715.0" y="237.5" width="42" height="52.5" rx="4" fill="var(--chart-orange)"/><rect x="765.0" y="166.1" width="42" height="123.9" rx="4" fill="var(--chart-blue)"/><text x="736.0" y="231.5" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">&lt;2.8</text><text x="786.0" y="160.1" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)" text-anchor="middle">6.64</text><text x="761.0" y="308.0" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="middle">50 ms</text>
  <text x="381.0" y="338" font-size="11.2" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">15 ms 预算（不足 CraftZero 单线程 p50 27.00 ms 的 60%）：6,000 节点将前瞻深度从 2.46 层翻倍至 5.78 层</text>
  <!-- Bottom Panel -->
  <rect x="32" y="358" width="856" height="270" rx="12" fill="var(--chart-panel)" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="52" y="384" font-size="14" font-weight="700" fill="var(--chart-subtitle)">面板二：Material Miracle 45.0 秒实时钟可用保底彩球步数窗口（熟练手搓 δ_t ~ N(0.35, 0.15²) 秒）</text>
  <!-- Rows -->
  <text x="60" y="464" font-size="12" font-weight="600" fill="var(--chart-text)">40% 2s / 60% 3s</text>
  <text x="60" y="478" font-size="10.5" fill="var(--chart-muted)">偏重 2s 增益技能</text>
  <!-- p10-p90 whisker 14..16 -->
  <rect x="538.9" y="452" width="147.4" height="20" rx="4" fill="var(--chart-blue)" fill-opacity="0.28"/>
  <line x1="595.6" y1="448" x2="595.6" y2="476" stroke="var(--chart-blue)" stroke-width="3"/>
  <circle cx="612.6" cy="462" r="3.5" fill="var(--chart-blue-strong)"/>
  <text x="696.3" y="464" font-size="11.5" font-weight="700" fill="var(--chart-blue-text)">均值 14.77 步（p10=14, p50=15, p90=16）</text>
  <text x="60" y="504" font-size="12" font-weight="600" fill="var(--chart-text)">25% 2s / 75% 3s</text>
  <text x="60" y="518" font-size="10.5" fill="var(--chart-muted)">均衡型技能序列</text>
  <rect x="244.0" y="492" width="296.3" height="20" rx="4" fill="var(--chart-teal)" fill-opacity="0.35"/>
  <line x1="540.3" y1="488" x2="540.3" y2="516" stroke="var(--chart-teal)" stroke-width="3"/>
  <text x="550.3" y="504" font-size="11.5" font-weight="700" fill="var(--chart-teal-text)">均值 14.02 步</text>
  <text x="60" y="544" font-size="12" font-weight="600" fill="var(--chart-text)">10% 2s / 90% 3s</text>
  <text x="60" y="558" font-size="10.5" fill="var(--chart-muted)">纯加工型序列</text>
  <rect x="465.1" y="532" width="73.7" height="20" rx="4" fill="var(--chart-orange)" fill-opacity="0.32"/>
  <line x1="488.7" y1="528" x2="488.7" y2="556" stroke="var(--chart-orange)" stroke-width="3"/>
  <text x="548.9" y="544" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)">均值 13.32 步（p10=13, p90=14）</text>
  <line x1="244.0" y1="446" x2="244.0" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="244.0" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">10 步</text><line x1="317.7" y1="446" x2="317.7" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="317.7" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">11 步</text><line x1="391.4" y1="446" x2="391.4" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="391.4" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">12 步</text><line x1="465.1" y1="446" x2="465.1" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="465.1" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">13 步</text><line x1="538.9" y1="446" x2="538.9" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="538.9" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">14 步</text><line x1="612.6" y1="446" x2="612.6" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="612.6" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">15 步</text><line x1="686.3" y1="446" x2="686.3" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="686.3" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">16 步</text><line x1="760.0" y1="446" x2="760.0" y2="552" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="760.0" y="570" font-size="11" fill="var(--chart-muted)" text-anchor="middle">17 步</text>
  <!-- Extreme jitter band -->
  <rect x="52" y="584" width="816" height="32" rx="8" fill="var(--chart-orange-bg)" stroke="var(--chart-orange-border)" stroke-width="1"/>
  <text x="460" y="605" font-size="11.5" font-weight="700" fill="var(--chart-orange-text)" text-anchor="middle">极端抖动摆动区间：插件低抖动 (+0.15 s/步) → 16 步 ｜ 熟练手搓 → 13–15 步 ｜ 手动切屏高抖动 (+0.60 s/步) → 12 步</text>
</svg>
<figcaption>图 4：下一代融合架构实时延迟前瞻深度推演与 Material Miracle 45 秒彩球工次窗口</figcaption>
</figure>

量化结果清晰表明：在 15 ms 的单帧无感交互预算内（不足 `CraftZero` 192 模拟单线程 p50 耗时 27.00 ms 的 60%），选择性 DP-UCT + NNUE 的 6,000 个节点可将关键路径前瞻深度从均匀 Expectimax 的 2.46 层翻倍推高至 **5.78 层**——足以完整穿透“改革 + 阔步 + 连段加工 + 比尔格收尾”的整段爆发期，充分释放 Bertsekas 在线牛顿步的超线性误差收缩红利。在离线训练策略上，结合 ExIt 搜索蒸馏与“同层兄弟节点对偶排序损失（Pairwise Ranking Loss）”，能够有效规避将棋 NNUE 实验中发现的“低均方误差却实战变弱”的错配风险。[^67]

### 5.2 价值头升级：IQN 隐式分位数头与 S3P 条件步数准则

第二项关键演进是对价值网络输出头与树备份目标进行结构升级。现行 `CraftZero` 采用三元标量头线性组合，而传统 Expectimax/TD 多回归单一目标达标率。在下一代引擎中引入 **IQN 隐式分位数头**（Dabney et al. 2018），令后状态网络直接输出终局品质满度的连续分位数函数 $Z_τ(s') \in [0, 1]$（在线推理仅需在 $K = 8$ 或 16 个固定分位点 $τ_k$ 上求值，SIMD 矩阵向量乘额外耗时低于 0.2 µs），即可一次性解锁三项核心能力。第一，**严格优化非线性 HQ 期望概率**：直接在分位点上对真实 S 型曲线求数值积分 $\hat{\mathbb{E}}[H(q_T/Q_{\max})] = \frac{1}{K} \sum_{k=1}^K H(Z_{τ_k}(s'))$，自动在 73%–79% 凸悬崖切换为风险寻求（搏取 +6.80 个百分点期望 HQ 增益），并在 81% 以上凹区自动切回风险厌恶（规避 -16.13 个百分点崩盘风险）。第二，**零重训泛化至多档收藏品与可调风险滑块**：面对铜/银/金三档收藏品或宇宙探索分级目标，只需在推理期将对应阶跃收益 $U(z) = \sum_m w_m\mathbb{I}(z \ge θ_m)$ 施加于分位点即可实时切换目标；针对高价珍稀素材，切换采样分布为 $\mathrm{CVaR}_η$（$τ \sim U([0, η])$）或 Wang 扭曲测度即可平滑控制下行风险。第三，**嵌入 S3P / iSSPUDE 条件成本准则**：彻底摒弃对所有轨迹无条件扣减 `step_penalty` 的做法，改用 Teichteil-Königsbuch（2012）与 Kolobov 等（2012）的条件成本优化——优先最大化达标概率（或预期效用）$P^*(s)$，仅在达标概率差距位于容忍带 $ε_p$（如 0.2%）内的近优动作集 $A_{P^*,ε}(s)$ 中，依据成功路径的条件期望剩余步数 $[J^* \mid P^*](s)$ 择优。[^68]

### 5.3 $s$-矩形闭式鲁棒 Bellman 备份对冲球色概率估计偏差

针对客户端缺乏精确服务器概率表及未来补丁概率微调的现实痛点，下一代求解器可在机会/决策节点备份层原生嵌入 Kumar 等（2024，*ICML*）的 **$L_p$-范数 $s$-矩形闭式鲁棒 Bellman 算子**。具体方案为：依据社区采样规模 $N$ 对标称球色转移核 $P_0(ω' \mid ω)$ 赋予置信不确定半径 $β_s \propto 1/\sqrt{N}$（新版本上线首日自动增大 $β_s$，采样充分后逐步收窄）；在线前瞻时，针对每个决策节点直接利用各动作名义 $Q(s, a)$ 与后继状态值分散度 $κ_q(v)$，在微秒内通过闭式方程求得最坏保证值 $(T^*U_p^sv)(s)$ 与阈值策略支持权重 $π^*(a \mid s)$。下图以典型高难抉择状态（4 个候选动作名义达标率分别为 0.84、0.81、0.78、0.73，价值分散度 $κ_q(v) = 0.35$）为例，定量展示了随不确定半径 $β_s$ 变化时 $L_1$ 与 $L_2$ 鲁棒备份如何平滑地实现风险对冲。[^69]

<figure class="adaptive-svg-chart">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 560" width="920" height="560" role="img" aria-label="L1 与 L2 s-矩形闭式鲁棒 Bellman 备份随不确定半径 βs 增长的风险对冲曲线" font-family="-apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans SC', sans-serif">
  <rect x="0" y="0" width="920" height="560" rx="16" fill="var(--chart-bg)" stroke="var(--chart-border)" stroke-width="1.5"/>
  <text x="32" y="42" font-size="18" font-weight="700" fill="var(--chart-title)">L1 / L2 s-矩形闭式鲁棒 Bellman 备份：随不确定半径 β_s 增长的风险对冲曲线</text>
  <text x="32" y="66" font-size="12.5" fill="var(--chart-muted)">4 候选动作名义达标率 Q = [0.84, 0.81, 0.78, 0.73]，值分散度 κ_q(v) = 0.35，总不确定惩罚 σ = β_s · κ_q(v)</text>
  <line x1="32" y1="78" x2="888" y2="78" stroke="var(--chart-border)" stroke-width="1"/>
  <!-- Grid & Axes -->
  <line x1="88.0" y1="444.0" x2="566.0" y2="444.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="448.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.72</text><line x1="88.0" y1="396.0" x2="566.0" y2="396.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="400.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.74</text><line x1="88.0" y1="348.0" x2="566.0" y2="348.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="352.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.76</text><line x1="88.0" y1="300.0" x2="566.0" y2="300.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="304.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.78</text><line x1="88.0" y1="252.0" x2="566.0" y2="252.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="256.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.80</text><line x1="88.0" y1="204.0" x2="566.0" y2="204.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="208.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.82</text><line x1="88.0" y1="156.0" x2="566.0" y2="156.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="160.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.84</text><line x1="88.0" y1="108.0" x2="566.0" y2="108.0" stroke="var(--chart-grid)" stroke-width="1" stroke-dasharray="3 3"/><text x="76.0" y="112.0" font-size="11" fill="var(--chart-muted)" text-anchor="end">0.86</text>
  <line x1="88.0" y1="156.0" x2="566.0" y2="156.0" stroke="var(--chart-muted)" stroke-width="1" stroke-dasharray="4 3" opacity="0.65"/><text x="572.0" y="160.0" font-size="10.5" font-weight="600" fill="var(--chart-muted)">a1: 0.84</text><line x1="88.0" y1="228.0" x2="566.0" y2="228.0" stroke="var(--chart-muted)" stroke-width="1" stroke-dasharray="4 3" opacity="0.65"/><text x="572.0" y="232.0" font-size="10.5" font-weight="600" fill="var(--chart-muted)">a2: 0.81</text><line x1="88.0" y1="300.0" x2="566.0" y2="300.0" stroke="var(--chart-muted)" stroke-width="1" stroke-dasharray="4 3" opacity="0.65"/><text x="572.0" y="304.0" font-size="10.5" font-weight="600" fill="var(--chart-muted)">a3: 0.78</text><line x1="88.0" y1="420.0" x2="566.0" y2="420.0" stroke="var(--chart-muted)" stroke-width="1" stroke-dasharray="4 3" opacity="0.65"/><text x="572.0" y="424.0" font-size="10.5" font-weight="600" fill="var(--chart-muted)">a4: 0.73</text>
  <line x1="88.0" y1="108.0" x2="88.0" y2="444.0" stroke="var(--chart-border)" stroke-width="1.2"/>
  <line x1="88.0" y1="444.0" x2="566.0" y2="444.0" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="88.0" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.00</text><text x="156.3" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.05</text><text x="224.6" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.10</text><text x="292.9" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.15</text><text x="361.1" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.20</text><text x="429.4" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.25</text><text x="497.7" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.30</text><text x="566.0" y="464.0" font-size="11" fill="var(--chart-muted)" text-anchor="middle">0.35</text>
  <text x="327.0" y="486.0" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="middle">状态转移核不确定半径 β_s（β_s ∝ 1/√N）</text>
  <text x="24" y="276.0" font-size="12" font-weight="600" fill="var(--chart-text)" text-anchor="middle" transform="rotate(-90 24 276.0)">最坏保证值 x = (T*_U v)(s)</text>
  <!-- Curves -->
  <path d="M 88.0,156.0 L 94.8,160.2 L 101.7,164.4 L 108.5,168.6 L 115.3,172.8 L 122.1,177.0 L 129.0,181.2 L 135.8,185.4 L 142.6,189.6 L 149.5,193.8 L 156.3,198.0 L 163.1,202.2 L 169.9,206.4 L 176.8,210.6 L 183.6,214.8 L 190.4,219.0 L 197.3,223.2 L 204.1,227.4 L 210.9,229.8 L 217.7,231.9 L 224.6,234.0 L 231.4,236.1 L 238.2,238.2 L 245.1,240.3 L 251.9,242.4 L 258.7,244.5 L 265.5,246.6 L 272.4,248.7 L 279.2,250.8 L 286.0,252.9 L 292.9,255.0 L 299.7,257.1 L 306.5,259.2 L 313.3,261.3 L 320.2,263.4 L 327.0,265.5 L 333.8,267.6 L 340.7,269.7 L 347.5,271.8 L 354.3,273.9 L 361.1,276.0 L 368.0,278.1 L 374.8,280.2 L 381.6,282.3 L 388.5,284.4 L 395.3,286.5 L 402.1,288.6 L 408.9,290.7 L 415.8,292.8 L 422.6,294.9 L 429.4,297.0 L 436.3,299.1 L 443.1,300.8 L 449.9,302.2 L 456.7,303.6 L 463.6,305.0 L 470.4,306.4 L 477.2,307.8 L 484.1,309.2 L 490.9,310.6 L 497.7,312.0 L 504.5,313.4 L 511.4,314.8 L 518.2,316.2 L 525.0,317.6 L 531.9,319.0 L 538.7,320.4 L 545.5,321.8 L 552.3,323.2 L 559.2,324.6 L 566.0,326.0" fill="none" stroke="var(--chart-blue)" stroke-width="2.8" stroke-linecap="round"/>
  <path d="M 88.0,156.0 L 94.8,160.2 L 101.7,164.4 L 108.5,168.6 L 115.3,172.8 L 122.1,177.0 L 129.0,181.2 L 135.8,185.4 L 142.6,189.6 L 149.5,193.8 L 156.3,198.0 L 163.1,202.2 L 169.9,206.4 L 176.8,210.6 L 183.6,214.8 L 190.4,219.0 L 197.3,223.2 L 204.1,227.4 L 210.9,231.5 L 217.7,235.5 L 224.6,239.2 L 231.4,242.9 L 238.2,246.5 L 245.1,250.0 L 251.9,253.5 L 258.7,256.9 L 265.5,260.3 L 272.4,263.7 L 279.2,267.0 L 286.0,270.2 L 292.9,273.5 L 299.7,276.7 L 306.5,280.0 L 313.3,283.2 L 320.2,286.3 L 327.0,289.5 L 333.8,292.7 L 340.7,295.8 L 347.5,299.0 L 354.3,302.1 L 361.1,305.1 L 368.0,308.2 L 374.8,311.2 L 381.6,314.1 L 388.5,317.0 L 395.3,319.9 L 402.1,322.8 L 408.9,325.6 L 415.8,328.5 L 422.6,331.3 L 429.4,334.0 L 436.3,336.8 L 443.1,339.6 L 449.9,342.3 L 456.7,345.0 L 463.6,347.7 L 470.4,350.4 L 477.2,353.1 L 484.1,355.8 L 490.9,358.4 L 497.7,361.1 L 504.5,363.7 L 511.4,366.4 L 518.2,369.0 L 525.0,371.6 L 531.9,374.2 L 538.7,376.9 L 545.5,379.5 L 552.3,382.1 L 559.2,384.6 L 566.0,387.2" fill="none" stroke="var(--chart-purple)" stroke-width="2.8" stroke-linecap="round"/>
  <!-- End point markers -->
  <circle cx="566.0" cy="326.0" r="4.5" fill="var(--chart-blue)" stroke="var(--chart-bg)" stroke-width="1.5"/>
  <text x="560.0" y="316.0" font-size="11" font-weight="700" fill="var(--chart-blue-text)" text-anchor="end">L1: 0.7692</text>
  <circle cx="566.0" cy="387.2" r="4.5" fill="var(--chart-purple)" stroke="var(--chart-bg)" stroke-width="1.5"/>
  <text x="560.0" y="403.2" font-size="11" font-weight="700" fill="var(--chart-purple-text)" text-anchor="end">L2: 0.7437</text>
  <!-- Midpoint markers beta=0.25 -->
  <line x1="429.4" y1="108.0" x2="429.4" y2="444.0" stroke="var(--chart-muted)" stroke-width="1" stroke-dasharray="3 2"/>
  <circle cx="429.4" cy="297.0" r="4" fill="var(--chart-blue)" stroke="var(--chart-bg)" stroke-width="1.5"/>
  <circle cx="429.4" cy="334.0" r="4" fill="var(--chart-purple)" stroke="var(--chart-bg)" stroke-width="1.5"/>
  <text x="437.4" y="289.0" font-size="10.5" font-weight="600" fill="var(--chart-blue-text)">L1: 0.7812（k=2）</text>
  <text x="421.4" y="349.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)" text-anchor="end">L2: 0.7658（k=3）</text>
  <!-- Legend inside plot -->
  <rect x="102.0" y="120.0" width="160" height="46" rx="8" fill="var(--chart-bg)" stroke="var(--chart-border)" stroke-width="1"/>
  <line x1="112.0" y1="135.0" x2="136.0" y2="135.0" stroke="var(--chart-blue)" stroke-width="2.8"/>
  <text x="144.0" y="139.0" font-size="11" font-weight="600" fill="var(--chart-text)">L1 鲁棒备份 (p=1)</text>
  <line x1="112.0" y1="153.0" x2="136.0" y2="153.0" stroke="var(--chart-purple)" stroke-width="2.8"/>
  <text x="144.0" y="157.0" font-size="11" font-weight="600" fill="var(--chart-text)">L2 鲁棒备份 (p=2)</text>
  <!-- Right Panel: Threshold Policy Support Weights -->
  <rect x="592" y="108" width="296" height="336" rx="12" fill="var(--chart-panel)" stroke="var(--chart-border)" stroke-width="1.2"/>
  <text x="604" y="132" font-size="12.5" font-weight="700" fill="var(--chart-subtitle)">阈值策略支持权重 π*(a|s)（L2 示例）</text>
  <text x="604" y="150" font-size="10.5" fill="var(--chart-muted)">∝ (Q_a − x)^(p−1) · I(Q_a ≥ x)</text>
  <text x="604" y="180" font-size="11.5" font-weight="700" fill="var(--chart-subtitle)">β_s = 0.25（x = 0.7658）</text><text x="638.0" y="207.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a1 (0.84)</text><rect x="648.0" y="192.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><rect x="648.0" y="192.0" width="145.5" height="18" rx="3" fill="var(--chart-purple)"/><text x="799.5" y="205.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)">0.56</text><text x="638.0" y="235.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a2 (0.81)</text><rect x="648.0" y="220.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><rect x="648.0" y="220.0" width="86.7" height="18" rx="3" fill="var(--chart-purple)"/><text x="740.7" y="233.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)">0.33</text><text x="638.0" y="263.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a3 (0.78)</text><rect x="648.0" y="248.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><rect x="648.0" y="248.0" width="27.8" height="18" rx="3" fill="var(--chart-purple)"/><text x="681.8" y="261.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)">0.11</text><text x="638.0" y="291.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a4 (0.73)</text><rect x="648.0" y="276.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><text x="654.0" y="289.0" font-size="10.5" font-weight="600" fill="var(--chart-muted)">0（低于阈值）</text>
  <text x="604" y="326" font-size="11.5" font-weight="700" fill="var(--chart-subtitle)">β_s = 0.35（x = 0.7437）</text><text x="638.0" y="353.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a1 (0.84)</text><rect x="648.0" y="338.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><rect x="648.0" y="338.0" width="125.9" height="18" rx="3" fill="var(--chart-purple)"/><text x="779.9" y="351.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)">0.48</text><text x="638.0" y="381.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a2 (0.81)</text><rect x="648.0" y="366.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><rect x="648.0" y="366.0" width="86.7" height="18" rx="3" fill="var(--chart-purple)"/><text x="740.7" y="379.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)">0.33</text><text x="638.0" y="409.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a3 (0.78)</text><rect x="648.0" y="394.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><rect x="648.0" y="394.0" width="47.5" height="18" rx="3" fill="var(--chart-purple)"/><text x="701.5" y="407.0" font-size="10.5" font-weight="600" fill="var(--chart-purple-text)">0.18</text><text x="638.0" y="437.0" font-size="11" fill="var(--chart-text)" text-anchor="end">a4 (0.73)</text><rect x="648.0" y="422.0" width="208.0" height="18" rx="3" fill="var(--chart-track)"/><text x="654.0" y="435.0" font-size="10.5" font-weight="600" fill="var(--chart-muted)">0（低于阈值）</text>
  <!-- Bottom Closed-form Formula Box -->
  <rect x="32" y="486" width="856" height="58" rx="10" fill="var(--chart-blue-bg)" stroke="var(--chart-blue-border)" stroke-width="1"/>
  <text x="48" y="508" font-size="12.5" font-weight="700" fill="var(--chart-blue-text)">闭式隐方程：∑_a (Q(s,a) − x)^p · I(Q(s,a) ≥ x) = (β_s · κ_q(v))^p</text>
  <text x="48" y="528" font-size="11.2" fill="var(--chart-text)">L1 (p=1) 线性下降更保守且对激活动作均匀分摊；L2 (p=2) 按次优差距平滑赋权；微秒级在线求解，新版本首日自动增大 β_s 对冲球色表偏差。</text>
</svg>
<figcaption>图 5：L1 / L2 s-矩形闭式鲁棒 Bellman 备份风险对冲曲线与阈值策略支持权重演化</figcaption>
</figure>

### 5.4 攻克 Material Miracle 45 秒实时钟：基于 TMDP 的时变动作排程

`Material Miracle` 是当前几乎全部高难求解器的共同盲区。正如 5.1 节下面板及 50,000 次蒙特卡洛仿真结果所揭示的：在典型熟练手搓抖动 $δ_t \sim \mathcal{N}(0.35, 0.15^2)$ 秒下，偏重 2 秒增益技能的序列（40% 2s / 60% 3s）平均可在 45 秒内压入 **14.77 步**（p10 = 14，p50 = 15，p90 = 16），均衡型序列（25% 2s）平均压入 **14.02 步**，而纯加工型序列（10% 2s / 90% 3s）仅能执行 **13.32 步**（p10 = 13，p90 = 14）；若进一步计入插件低抖动（+0.15 秒/步）与手动切屏查表高抖动（+0.60 秒/步）的极端差距，有效保底彩球窗口更是在 **16 步至 12 步**间剧烈摆动。[^70]

可落地的 TMDP 工程集成遵循两步实施流程：

1. **在线个人延迟分布校准**：在游戏内插件桥接层（如 Dalamud 或 `CraftZero` Schema v4 API）自动统计玩家最近 20 次按键的真实网络与操作响应延迟均值和方差 $(\hat{\mu}_\delta, \hat{\sigma}_\delta)$，即时构建个性化的离散动作耗时分布 $P(Δt \mid a)$。[^71]
2. **显式时钟耦合后状态与时变树转移**：依据 Boyan & Littman（2000）的 TMDP 原理，将桶化剩余时钟 $τ_t \in {0, 0.5, … , 45.0}$ 秒及 `material_miracle_available` 标志位编入 NNUE 后状态特征与 DP-UCT 机会节点转移方程——使求解器不仅能自主决定**最优开启时机**（如避开满耐久开局，转而在约 30 耐久修补窗口或爆发前夕精确卡点开启），而且能在倒计时最后 5–10 秒优先穿插 2 秒低动画锁技能卡进最后一颗保底彩球。[^72]

### 5.5 确定性精确求解器升级：BOA*、受限宽度缓存 MDD 与自动化模拟支配验证

即便确定性宏求解已由 Raphael 推至极高水准，但在“最短耗时优先（`DurationLbSolver`）”“全专家技能 + 100% 防低品质下的 4 GB 内存墙”与“新补丁剪枝正确性保证”三大痛点上，仍有可观的顶刊算法红利可释放。首先，在品质触顶后的 `(步数, 耗时秒数)` 双目标子阶段（或 `(负品质, 耗时)` 优化中），采用 Hernández Ulloa 等（2020/2023）的 **BOA*** 架构，以一致性启发式 `StepLb` / `DurationLb` 驱动词典序出队，将帕累托支配检验降至单个标量 $g_2^{\min}(s)$ 的 $O(1)$ 比较，彻底攻克 Raphael Issue #154 的耗时优先优化与优先队列开销瓶颈。其次，面对 WASM 4 GB 内存红线，可引入 Coppé, Gillard & Schaus（2024）的**缓存受限宽度多值决策图分支定界（B&B+C）**：当内存触及阈值时平滑切换至固定最大宽度 $W$ 的分层 MDD 编译——用受限 MDD 快速提取可行宏下界，用合并邻近 CP/耐久状态的松弛 MDD 维持严格对偶上界，并依托精确割集 $EC(B)$ 缓存 $θ$ 阈值与首活跃层内存回收机制，实现恒定低内存下的可证最优求解。最后，离线部署 Torralba & Hoffmann（2015）的**标签支配模拟自动验证器**，对全部增益与一次性技能投影子空间在多项式时间内自动求解唯一最粗支配关系，生成带形式化正确性证明的编译期剪枝表与回归测试，从根源消除类似 PR #174 因手写剪枝疏漏导致的非完备退化；而在 8.0 新技能上线首周，可尝试借助 ICAPS **LLM-for-ESG** 范式基于 `raphael-sim` Rust 源码离线合成并机器验证候选松弛界函数。[^73]

### 5.6 跨范式统一开源基准（FFXIV-CraftBench）建设规范

为填补当前生态的跨范式评测鸿沟，社区亟需构建中立、轻量、支持 Rust C ABI 与本地 HTTP 协议的统一开源基准 **`FFXIV-CraftBench`**，在承接 `craftzero-bench` 无泄露聚类分组理念 的基础上执行五项标准协议：[^74]

1. **Bit-Exact 7.5x 规则底座**：内嵌 `rules_10k` 全量回归验证，完整覆盖 7.41 `Robust`、宇宙工具 1.75×、`Stellar Steady Hand` 及 `Material Miracle` 实机延迟轨迹回放。
2. **严格隔离的配对盲测随机流（NoSL 准则）**：吸取《杀戮尖塔 2》评测教训，所有求解器在完全相同的球色与概率成败种子流上盲测，严禁搜索窥探未来随机序列。[^75]
3. **等时延迟帕累托曲线（Iso-Latency Frontier）**：强制在 1 ms、5 ms、15 ms、50 ms 与 500 ms 五档单步 CPU 墙钟预算下采样，公平揭示轻量 NNUE、重型 ResNet 与重算分支定界的效率交叉点。
4. **全维度解耦记分卡**：同时汇报硬达标率、炸锅率（`bust`）、稳赢丢局率（`lost_guar`）、真实非线性期望 HQ 率（`E[HQ%]`）、多档收藏品加权得分、成功路径条件平均步数与秒数，以及 ±3% / ±5% 球色概率偏移下的最坏达标率。
5. **标准化跨语言适配器**：兼容 `Craftimizer` / `CraftZero` 本地 JSON 与 FFI 协议，允许 Raphael、CraftZero、SirenCraft、icexiv-craft、Artisan、Craftimizer、Shigure-Hash 等各类引擎一键接入公开可复现排行榜。[^76]

### 5.7 魔晶石禁断配装—食药—手法双层联合优化（Bi-Level Co-Design）

超越单次制作的终极范式跃迁，是将长期割裂的“魔晶石禁断配装”与“制作手法求解”整合为**双层联合组合优化问题（Bi-Level Co-Design）**。设外层决策变量 $\mathbf{z} = (\mathbf{x}_{\mathrm{gear}}, \mathbf{y}_{\mathrm{meld}}, \mathbf{u}_{\mathrm{food}}, \mathbf{u}_{\mathrm{med}})$ 决定最终三维属性 $θ(\mathbf{z}) = (\mathrm{Craft}, \mathrm{Control}, \mathrm{CP})$ 及综合金币成本 $C_{\mathrm{gil}}(\mathbf{z})$（涵盖安全孔 100% 镶嵌成本、非安全孔各孔位几何分布期望碎裂魔晶石成本及周期食药成本），内层由精确宏引擎或 NNUE + DP-UCT 高难评估器针对一组目标配方集合 $\mathcal{R}$ 返回性能指标 $Φ(θ(\mathbf{z}); \mathcal{R})$（最小宏步数或最低高难达标率）：

$$
\min_{\mathbf{z} \in \mathcal{Z}_{\mathrm{cap}}} C_{\mathrm{gil}}(\mathbf{z}) + \lambda \cdot \mathrm{AvgSteps}(\theta(\mathbf{z}); \mathcal{R}) \quad \text{s.t.}\quad \Phi_r(\theta(\mathbf{z})) \ge \Phi_r^{\mathrm{req}},\; \forall r \in \mathcal{R}
$$

在求解架构上，外层可直接采用在 `KaneTW/FFXIVBisSolver` 与《怪物猎人》配装领域成熟验证的 **OR-Tools CP-SAT / MILP** 引擎（编码全身装备属性上限与 5 孔禁断碎裂期望成本仅需数百整数变量，单次求解毫秒级）；利用内层 $Φ(θ)$ 关于三维属性的阶梯单调性（作业精度呈离散阈值阶梯、CP 与加工单调非降），引入逻辑 Benders 分解（Logic-Based Benders Decomposition）闭环迭代：外层 MILP 生成最低金币成本的候选三维点 $θ^{(k)}$，内层并行调用 `raphael-solver`（或轻量 NNUE 高难代理）校验是否达标；若某配方未满足门槛，则沿瓶颈维度构造精确单调无解割（例如 $\mathrm{Craft} \ge \mathrm{Craft}_{\mathrm{next_tier}}\quad \lor\quad \mathrm{CP} \ge \mathrm{CP}^{(k)}\quad +\quad Δ$）反馈至外层 MILP。数十轮迭代（总计秒级至分钟级）即可结合跨区市场板实时魔晶石价格，一键输出兼顾“满级绿装 15 步内单宏量产 + 宇宙探索 EX+ 达标率 ≥ 95% + 综合禁断造价最低”的全局最优个性化配装与手法全套方案。[^77]

### 5.8 分阶段工程与学术实施路线图

表 6 将上述七大方向按投入产出比与技术依赖整合为 18 个月的三阶段落地路线图。

| 实施阶段 | 核心里程碑与交付物 | 关键顶刊/顶会与工程依赖 | 预期量化收益与验收门槛 |
| --- | --- | --- | --- |
| **第一阶段：基建与快速增益（0–3 个月）** | ① 发布开源 **`FFXIV-CraftBench`** 统一基准（补全 7.41 `Robust`、宇宙工具 1.75× 与 NoSL 配对随机流）；② 在 `CraftZero` 推理端集成 **S3P 条件步数准则** 与 **闭式 $s$-矩形鲁棒备份**；③ 对 Raphael 落地 **BOA*** 双目标支配升级（正式实现 `DurationLbSolver`） | Teichteil-Königsbuch (2012); Kumar et al. (2024 *ICML*); Hernández et al. (2020/23 *BOA**) | 建立跨引擎等时预算排行榜；±5% 概率偏移下最坏达标率跌幅收窄；确定性引擎高效输出秒数最短最优宏 |
| **第二阶段：核心引擎换代（3–9 个月）** | ① 训练并量化部署 **NNUE 后状态 + IQN 分位数头** 轻量网络（< 500 KB int8/int16 SIMD，引入同层排序损失）；② 融合 `FinishSolver` 零炸锅护盾、`StrictHandoffController` 与 **选择性 DP-UCT** 树搜索；③ 上线 **TMDP 45 秒 `Material Miracle` 时变模块**（含玩家延迟抖动在线校准） | Nasu (2018); Jaśkowski (2018); Dabney et al. (2018 *IQN*); Keller & Helmert (2013 *DP-UCT*); Alshiekh et al. (2018); Boyan & Littman (2000 *TMDP*) | 单步实时延迟压降至 **5–15 ms**（p95 < 25 ms，纯 CPU 运行）；中低配装高难达标率与非 100% 局 `E[HQ%]` 全面超越现有 27 ms ResNet 基线，维持 **0 炸锅 / 0 丢稳赢**；首次攻克 `Material Miracle` 端到端时变决策 |
| **第三阶段：理论深水区与全链路闭环（9–18 个月）** | ① 确定性求解器引入 **Coppé et al. (2024) 缓存受限宽度 MDD（B&B+C）** 与 **Torralba & Hoffmann (2015) 自动模拟支配验证器**；② 上线 **CP-SAT / MILP + 逻辑 Benders 禁断配装—食药—手法双层联合优化器**；③ 探索面向 8.0 新技能的 LLM-for-ESG 启发式离线合成与 CHI 2024 风格人机复盘对比视图 | Coppé et al. (2024 *INFORMS JoC*); Torralba & Hoffmann (2015 *IJCAI*); OR-Tools CP-SAT; Pfau et al. (2024 *CHI*); ICAPS LLM-for-ESG | 彻底消除浏览器 WASM 4 GB 内存墙，新补丁剪枝零非完备回归；一键生成实时市价最优禁断 + 食药 + 手法闭环方案，推动生态从单局求解器演进为全周期智能决策平台 |

[^78]

[^0]:

    - [KonaeAkira/raphael-rs: Crafting macro solver for Final Fantasy XIV](https://github.com/KonaeAkira/raphael-rs)

    - [Optimal Crafting Solver v7.58 - Thal's Tools](https://thiria.com/optimo/)

    - [https://thiria.com/optimo/guide/](https://thiria.com/optimo/guide/)

    - [Changelog - Drakos](https://drakos.gg/updates/)

    - [FFXIV crafting bot and Dalamud plugin. Drakos plans your ... - GitHub](https://github.com/drakos-gg/drakos)

[^1]:

    - [Chapter 2 SHORTEST PATH PROBLEMS WITH RESOURCE](https://extras.springer.com/downloads/sgw-extras/2005/978-0-387-25486-9)

    - [A Simple and Fast Bi-Objective Search Algorithm](https://ojs.aaai.org/index.php/ICAPS/article/view/6655)

    - [Simple and efficient bi-objective search algorithms via fast](https://par.nsf.gov/servlets/purl/10461943)

    - [Robust Dynamic Programming | Mathematics of Operations Research](https://pubsonline.informs.org/doi/10.1287/moor.1040.0129)

    - [Robust Markov Decision Processes - Optimization Online](https://optimization-online.org/wp-content/uploads/2010/05/2610.pdf)

[^2]:

    - [https://thiria.com/optimo/guide/](https://thiria.com/optimo/guide/)

    - [FINAL FANTASY XIV Forum - Crafting, macros and you! - Square Enix](https://forum.square-enix.com/ffxiv/threads/92179)

    - [Crafting Macro Help : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/qrqsrr/crafting_macro_help/)

    - [KonaeAkira/raphael-rs: Crafting macro solver for Final Fantasy XIV](https://github.com/KonaeAkira/raphael-rs)

[^3]:

    - [lokyst/ffxivcraftopt: A crafting tool for FFXIV - GitHub](https://github.com/lokyst/ffxivcraftopt)

    - [Careful Synthesis Progress Issue · Issue #273 · doxxx/ffxiv-craft-opt](https://github.com/doxxx/ffxiv-craft-opt-web/issues/273)

    - [FFXIV Crafting Optimizer](https://dazemc.github.io/ffxiv-craft/)

    - [dazemc/ffxiv-craft - GitHub](https://github.com/dazemc/ffxiv-craft)

    - [I made a crafting macro generator (update) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1jglkts/i_made_a_crafting_macro_generator_update/)

[^4]:

    - [Crafting Guide - a small toy that generates rotations automatically](https://www.reddit.com/r/ffxiv/comments/o6d144/crafting_guide_a_small_toy_that_generates/)

    - [GitHub - Tnze/ffxiv-best-craft: A crafting simulator and solver for FF14](https://github.com/Tnze/ffxiv-best-craft)

    - [Releases · Isla-Liu/ffxiv-best-craft-zhtw · GitHub](https://github.com/Isla-Liu/ffxiv-best-craft-zhtw/releases)

    - [[幻想科技] [生产] [BestCraft] 你绝对没见过的生产求解器.msi(还带模拟](https://ngabbs.com/read.php?tid=28176186_fp=3)

    - [ffxiv-best-craft 发行版- Gitee.com](https://gitee.com/Tnze/ffxiv-best-craft/releases?page=3)

[^5]:

    - [Optimal Crafting Solver v7.58 - Thal's Tools](https://thiria.com/optimo/)

    - [FFXIV crafting bot and Dalamud plugin. Drakos plans your ... - GitHub](https://github.com/drakos-gg/drakos)

    - [I made a crafting macro generator (update) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1jglkts/i_made_a_crafting_macro_generator_update/)

    - [Raphael | FFXIV Crafting Solver](https://www.raphael-xiv.com/)

    - [KonaeAkira/raphael-rs: Crafting macro solver for Final Fantasy XIV](https://github.com/KonaeAkira/raphael-rs)

[^6]:

    - [Crafting and Gathering Guide: Alchemist | FINAL FANTASY XIV](https://eu.finalfantasyxiv.com/crafting_gathering_guide/alchemist/)

    - [Expert Recipes - Final Fantasy XIV Online Wiki](https://ffxiv.consolegameswiki.com/wiki/Expert_Recipes)

    - [Expert Crafting in FFXIV - Icy Veins](https://www.icy-veins.com/ffxiv/expert-crafting)

    - [高难度配方- 最终幻想XIV中文维基 - FF14 Wiki](https://ff14.huijiwiki.com/wiki/%E9%AB%98%E9%9A%BE%E5%BA%A6%E9%85%8D%E6%96%B9)

[^7]:

    - [Artisan - FFXIV Dalamud Plugin - Puni.sh](https://puni.sh/directory/puni.sh/artisan)

    - [Expert / Standard Solver Issues #215 - PunishXIV/Artisan - GitHub](https://github.com/PunishXIV/Artisan/issues/215)

    - [Feature Request: Thiria Expert Solver Option #221 - Artisan - GitHub](https://github.com/PunishXIV/Artisan/issues/221)

[^8]:

    - [Programatically solving crafting in FFXIV - secondreality.co.uk](https://secondreality.co.uk/blog/solving-crafting-in-ffxiv/)

    - [SecondReality/Goobbue: Crafting solver for FFXIV - GitHub](https://github.com/SecondReality/Goobbue)

    - [Software | shigure-hash.com](https://www.shigure-hash.com/software)

    - [제작직 매크로 자동 생성 & 고난이도 제작 서포터 | 파판14 인벤](https://www.inven.co.kr/board/ff14/4338/7017)

    - [GitHub - tesu/byregot-bot: an attempt to use q-learning to solve ffxiv's](https://github.com/tesu/byregot-bot)

[^9]:

    - [Expert Crafting Guide - Thal's Tools](https://thiria.com/expert/guide/)

    - [Expert recipe help : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1wvexu6/expert_recipe_help/)

    - [Splendorous Tools Help ;-; : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1hf96vi/splendorous_tools_help/)

[^10]:

    - [CraftZero/docs/architecture.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/architecture.md)

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

    - [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

[^11]:

    - [NNUE | Stockfish Docs](https://official-stockfish.github.io/docs/nnue-pytorch-wiki/docs/nnue.html)

    - [NNUE: Efficiently Updatable Neural Networks - godelia.org](https://www.godelia.org/2026/11/nnue-efficiently-updatable-neural-networks/)

    - [Efficiently updatable neural network - Grokipedia](https://grokipedia.com/page/Efficiently_updatable_neural_network)

    - [Optimistic Temporal Difference Learning for 2048 - arXiv](https://arxiv.org/pdf/2111.11090)

    - [GitHub - moporgic/TDL2048: The Most Efficient Temporal Difference](https://github.com/moporgic/TDL2048)

[^12]:

    - [Crafting DoH Endgame Melding BIS Patch 7.51 for FFXIV Dawntrail](https://www.icy-veins.com/ffxiv/crafting-doh-endgame-melding-stat-priority)

    - [Ffxiv crafting melds](https://cdn.prod.website-files.com/6862229cbd688a5939609a18/6898b57d47407e975d72a057_movanipopamopikinefinif.pdf)

    - [[抛砖引玉] [7.05][生产]战职绿装710HQ量产禁断+宏分享NGA玩家社区](https://bbs.nga.cn/read.php?tid=41057882)

    - [[破事氵]我说zmd是本质mmo有没有懂的NGA玩家社区](https://bbs.nga.cn/read.php?tid=46131193&page=5)

[^13]:

    - [Materia-aware BiS solver : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/5xixvi/materiaaware_bis_solver/)

    - [KaneTW/FFXIVBisSolver: FFXIV Materia-aware BiS solver - GitHub](https://github.com/KaneTW/FFXIVBisSolver)

    - [Changelog - Drakos](https://drakos.gg/updates/)

    - [Crafting DoH Endgame Melding BIS Patch 7.51 for FFXIV Dawntrail](https://www.icy-veins.com/ffxiv/crafting-doh-endgame-melding-stat-priority)

    - [Changelog - Final Fantasy XIV - Icy Veins](https://www.icy-veins.com/ffxiv/changelog)

[^14]:

    - [KonaeAkira/raphael-rs: Crafting macro solver for Final Fantasy XIV](https://github.com/KonaeAkira/raphael-rs)

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

    - [The algorithm behind Raphael's crafting macro solver : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1ol2zy1/the_algorithm_behind_raphaels_crafting_macro/)

    - [राफेल के क्राफ्टिंग मैक्रो सॉल्वर के पीछे का एल्गोरिदम : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1ol2zy1/the_algorithm_behind_raphaels_crafting_macro/?tl=hi)

    - [I made a crafting macro generator (update) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1jglkts/i_made_a_crafting_macro_generator_update/)

[^15]:

    - [[幻想科技] [生产] [悬浮窗] 高难生产轮椅NGA玩家社区](https://bbs.nga.cn/read.php?tid=28846320&page=4)

    - [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

    - [Craft | @ffxiv-teamcraft/simulator](https://ffxiv-teamcraft.github.io/simulator/interfaces/craft.html)

    - [状态参数 - 最终幻想XIV中文维基- 灰机wiki](https://ff14.huijiwiki.com/wiki/%E7%8A%B6%E6%80%81%E5%8F%82%E6%95%B0)

[^16]:

    - [状态参数 - 最终幻想XIV中文维基- 灰机wiki](https://ff14.huijiwiki.com/wiki/%E7%8A%B6%E6%80%81%E5%8F%82%E6%95%B0)

    - [Great Strides and Muscle Memory, a patch notes story : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/dp5qbo/great_strides_and_muscle_memory_a_patch_notes/)

    - [I made a crafting rotation finder (Raphael XIV) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1dwaisz/i_made_a_crafting_rotation_finder_raphael_xiv/)

    - [クラフターの制作マクロに必要なステを調べるサイトを作った](https://jp.finalfantasyxiv.com/lodestone/character/22720239/blog/5540606/)

[^17]:

    - [Crafting Skills Guide for FFXIV - Final Fantasy XIV - Icy Veins](https://www.icy-veins.com/ffxiv/crafting-skills-guide-for-ffxiv)

    - [[闲聊杂谈] [7.0生产氵]这个生产技改我非常满意NGA玩家社区](https://g.nga.cn/read.php?tid=40924919)

    - [Crafting and Gathering Guide: Alchemist | FINAL FANTASY XIV](https://eu.finalfantasyxiv.com/crafting_gathering_guide/alchemist/)

    - [Expert Recipes - Final Fantasy XIV Online Wiki](https://ffxiv.consolegameswiki.com/wiki/Expert_Recipes)

[^18]:

    - [KonaeAkira/raphael-rs: Crafting macro solver for Final Fantasy XIV](https://github.com/KonaeAkira/raphael-rs)

    - [CraftZero/docs/architecture.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/architecture.md)

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

    - [I made a crafting rotation finder (Raphael XIV) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1dwaisz/i_made_a_crafting_rotation_finder_raphael_xiv/)

[^19]:

    - [Sponsor @WorkingRobot on GitHub Sponsors](https://github.com/sponsors/WorkingRobot)

    - [Setup & Basic Usage](https://lumina.xiv.dev/docs/guides/basic-usage.html)

    - [Migrating to V2 | xivapi](https://v2.xivapi.com/docs/migrate/)

    - [KonaeAkira/raphael-rs: Crafting macro solver for Final Fantasy XIV](https://github.com/KonaeAkira/raphael-rs)

[^20]:

    - [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

    - [Craft | @ffxiv-teamcraft/simulator](https://ffxiv-teamcraft.github.io/simulator/interfaces/craft.html)

    - [Crafting and Gathering Guide: Alchemist | FINAL FANTASY XIV](https://eu.finalfantasyxiv.com/crafting_gathering_guide/alchemist/)

    - [FF14 Comprehensive Crafting Guide | PDF - Scribd](https://www.scribd.com/document/398118639/FF14-Crafting-Gathering-Guide-125)

    - [https://ff14.huijiwiki.com/wiki/%E8%83%BD%E5%B7%A5%E5%B7%A7%E5%8C%A0](https://ff14.huijiwiki.com/wiki/%E8%83%BD%E5%B7%A5%E5%B7%A7%E5%8C%A0)

[^21]:

    - [The precise odds of expert recipe conditions (definitely not useless](https://www.reddit.com/r/ffxivdiscussion/comments/1sg0428/the_precise_odds_of_expert_recipe_conditions/)

    - [Expert Recipes - Final Fantasy XIV Online Wiki](https://ffxiv.consolegameswiki.com/wiki/Expert_Recipes)

[^22]: [CraftZero/docs/training-en.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training-en.md)

[^23]:

    - [CraftZero/docs/training-en.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training-en.md)

    - [CraftZero/docs/training.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training.md)

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

[^24]: [CraftZero/docs/training.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training.md)

[^25]:

    - [CraftZero/docs/training-en.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training-en.md)

    - [WorkingRobot/Craftimizer: The best FFXIV crafting solver ... - GitHub](https://github.com/WorkingRobot/craftimizer)

    - [Feature Request: Thiria Expert Solver Option #221 - Artisan - GitHub](https://github.com/PunishXIV/Artisan/issues/221)

    - [FFXIV crafting bot and Dalamud plugin. Drakos plans your ... - GitHub](https://github.com/drakos-gg/drakos)

[^26]: [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

[^27]:

    - [Crafting and Gathering Guide: Alchemist | FINAL FANTASY XIV](https://eu.finalfantasyxiv.com/crafting_gathering_guide/alchemist/)

    - [Expert Recipes - Final Fantasy XIV Online Wiki](https://ffxiv.consolegameswiki.com/wiki/Expert_Recipes)

    - [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

    - [CraftZero/docs/architecture.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/architecture.md)

[^28]:

    - [Expert Crafting Guide - Thal's Tools](https://thiria.com/expert/guide/)

    - [Crafting and Gathering Guide: Alchemist | FINAL FANTASY XIV](https://eu.finalfantasyxiv.com/crafting_gathering_guide/alchemist/)

    - [Expert Crafting in FFXIV - Icy Veins](https://www.icy-veins.com/ffxiv/expert-crafting)

[^29]:

    - [How to Craft like a Machine: The Math Behind Crafting : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/fasxib/how_to_craft_like_a_machine_the_math_behind/)

    - [I made a crafting rotation finder (Raphael XIV) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1dwaisz/i_made_a_crafting_rotation_finder_raphael_xiv/)

    - [FFXIV Expert Craft Board](https://ff14-craft.darimff14.workers.dev/)

    - [Expert Crafting Guide - Thal's Tools](https://thiria.com/expert/guide/)

    - [Crafting and Gathering Guide: Alchemist | FINAL FANTASY XIV](https://eu.finalfantasyxiv.com/crafting_gathering_guide/alchemist/)

[^30]: （原分享页面未提供可访问外链）

[^31]: （原分享页面未提供可访问外链）

[^32]:

    - [Chapter 2 SHORTEST PATH PROBLEMS WITH RESOURCE](https://extras.springer.com/downloads/sgw-extras/2005/978-0-387-25486-9)

    - [Shortest Path Problems with Resource Constraints - ResearchGate](https://www.researchgate.net/publication/227142556_Shortest_Path_Problems_with_Resource_Constraints)

    - [Shortest Path Problems with Resource Constraints - IDEAS/RePEc](https://ideas.repec.org/h/spr/sprchp/978-0-387-25486-9_2.html)

    - [(PDF) A Bucket Graph–Based Labeling Algorithm with Application to](https://www.researchgate.net/publication/344515888_A_Bucket_Graph-Based_Labeling_Algorithm_with_Application_to_Vehicle_Routing)

    - [On an exact method for the constrained shortest path problem](https://www.researchgate.net/publication/255983227_On_an_exact_method_for_the_constrained_shortest_path_problem)

[^33]:

    - [Simple and efficient bi-objective search algorithms via fast](https://par.nsf.gov/servlets/purl/10461943)

    - [Multiobjective A* search with consistent heuristics - Semantic Scholar](https://www.semanticscholar.org/paper/Multiobjective-A*-search-with-consistent-heuristics-Mandow-Cruz/72ddfb067c77adf7ba4405b43510ed2f61747e48)

    - [Multi-Objective Search: Algorithms, Applications, and Emerging](https://arxiv.org/html/2510.25504v1)

[^34]:

    - [A Simple and Fast Bi-Objective Search Algorithm](https://ojs.aaai.org/index.php/ICAPS/article/view/6655)

    - [Simple and efficient bi-objective search algorithms via fast](https://par.nsf.gov/servlets/purl/10461943)

[^35]:

    - [I made a crafting macro generator (update) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1jglkts/i_made_a_crafting_macro_generator_update/)

    - [Multivalued Decision Diagrams for Sequencing Problems](https://pubsonline.informs.org/doi/10.1287/opre.2013.1221)

    - [(PDF) Multivalued Decision Diagrams for Sequencing Problems](https://www.researchgate.net/publication/247778890_Multivalued_Decision_Diagrams_for_Sequencing_Problems)

    - [Discrete Optimization with Decision Diagrams - PubsOnLine](https://pubsonline.informs.org/doi/10.1287/ijoc.2015.0648)

    - [Decision Diagram-Based Branch-and-Bound with Caching for](https://research.dial.uclouvain.be/bitstreams/2b2826f9-35cc-4686-b4db-fec730aee88c/download)

[^36]:

    - [https://newreleases.io/project/github/KonaeAkira/raphael-rs/release/v0.21.0](https://newreleases.io/project/github/KonaeAkira/raphael-rs/release/v0.21.0)

    - [Simulation-Based Admissible Dominance Pruning - IJCAI](https://ijcai.org/proceedings/2015/241)

    - [Simulation-Based Admissible Dominance Pruning - IJCAI](https://ijcai.org/proceedings/2015/0241.pdf)

[^37]:

    - [Robust Dynamic Programming | Mathematics of Operations Research](https://pubsonline.informs.org/doi/10.1287/moor.1040.0129)

    - [Robust Markov Decision Processes - Optimization Online](https://optimization-online.org/wp-content/uploads/2010/05/2610.pdf)

    - [Garud IYENGAR | Columbia University, New York City | CU - Page 2](https://www.researchgate.net/profile/Garud-Iyengar/2)

    - [The algorithm behind Raphael's crafting macro solver : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1ol2zy1/the_algorithm_behind_raphaels_crafting_macro/)

    - [https://newreleases.io/project/github/KonaeAkira/raphael-rs/release/v0.25.0](https://newreleases.io/project/github/KonaeAkira/raphael-rs/release/v0.25.0)

[^38]:

    - [Robust Markov Decision Processes - Optimization Online](https://optimization-online.org/wp-content/uploads/2010/05/2610.pdf)

    - [[PDF] Robust Markov Decision Processes - Semantic Scholar](https://www.semanticscholar.org/paper/Robust-Markov-Decision-Processes-Wiesemann-Kuhn/9eae0c6ca4a52fc5e6b6f9eb111ab6fdbecdf9a6)

[^39]: [Efficient Value Iteration for s-rectangular Robust Markov Decision](https://raw.githubusercontent.com/mlresearch/v235/main/assets/kumar24b/kumar24b.pdf)

[^40]: [Efficient Value Iteration for s-rectangular Robust Markov Decision](https://raw.githubusercontent.com/mlresearch/v235/main/assets/kumar24b/kumar24b.pdf)

[^41]:

    - [more risk-sensitive markov decision processes](https://publikationen.bibliothek.kit.edu/1000039663/3282526)

    - [the risk probability optimal problem for infinite discounted semi](https://www.kybernetika.cz/content/2025/4/447/paper.pdf)

    - [Probabilistic Goal Markov Decision Processes - IJCAI](https://ijcai.org/proceedings/2011/0341.pdf)

    - [Probabilistic Goal Markov Decision Processes | IJCAI](https://ijcai.org/proceedings/2011/341)

[^42]:

    - [Stochastic Shortest Path MDPs with Dead Ends - CSE-IITD](https://www.cse.iitd.ac.in/~mausam/papers/icapswork12.pdf)

    - [A Theory of Goal-Oriented MDPs with Dead Ends - GitHub](https://raw.githubusercontent.com/mlresearch/r10/main/assets/kolobov12a/kolobov12a.pdf)

[^43]:

    - [Revisiting Goal Probability Analysis in Probabilistic Planning](https://ojs.aaai.org/index.php/ICAPS/article/view/13740)

    - [Joerg Hoffmann - Publications](https://fai.cs.uni-saarland.de/hoffmann/publications.html)

    - [Compiling Probabilistic Model Checking into Probabilistic Planning](https://fai.cs.uni-saarland.de/hoffmann/papers/icaps18a-tr.pdf)

    - [Stochastic Safest and Shortest Path Problems](https://ojs.aaai.org/index.php/AAAI/article/view/8367/8226)

    - [Stochastic Safest and Shortest Path Problems [Quick Review] - Liner](https://liner.com/review/stochastic-safest-and-shortest-path-problems)

[^44]:

    - [Revisiting Risk-Sensitive MDPs: New Algorithms and Results](https://ojs.aaai.org/index.php/ICAPS/article/view/13615)

    - [Revisiting Risk-Sensitive MDPs: New Algorithms and Results](http://www.mysmu.edu/faculty/pradeepv/Papers/RiskSensitiveMDP.pdf)

    - [RAO*: An Algorithm for Chance-Constrained POMDP's](https://ojs.aaai.org/index.php/AAAI/article/view/10423)

    - [RAO*: An Algorithm for Chance-Constrained POMDP's](https://ojs.aaai.org/index.php/AAAI/article/view/10423/10282)

    - [Chance-Constrained POMDP Planning Using Learned Probabilistic](https://ijcai.org/proceedings/2024/746)

[^45]:

    - [Reinforcement Learning: An Introduction - Stanford University](https://web.stanford.edu/class/psych209/Readings/SuttonBartoIPRLBook2ndEd.pdf)

    - [Feature-Based Aggregation and Deep Reinforcement Learning](https://faculty.engineering.asu.edu/sites/g/files/litvpz5506/files/2026-06/Aggregation_Journal_JAS_IEEE_2018.pdf)

    - [Optimistic Temporal Difference Learning for 2048 - arXiv](https://arxiv.org/pdf/2111.11090)

    - [GitHub - moporgic/TDL2048: The Most Efficient Temporal Difference](https://github.com/moporgic/TDL2048)

    - [Reinforcement Learning for N-Player Games: - TH Köln](https://www.gm.th-koeln.de/ciopwebpub/Konen20b.d/bioma20_TD_FARL_slides.pdf)

[^46]:

    - [Lessons from AlphaZero for Optimal, Model Predictive, and Adaptive](http://www.athenasc.com/Lessons.html)

    - [(PDF) Lessons from AlphaZero for Optimal, Model Predictive, and](https://www.researchgate.net/publication/354115590_Lessons_from_AlphaZero_for_Optimal_Model_Predictive_and_Adaptive_Control)

    - [Model Predictive Control and Reinforcement Learning:A Unified](https://arxiv.org/html/2406.00592v2)

    - [Newton's method for reinforcement learning and model ... - MIT](https://www.mit.edu/~dimitrib/Newton'sMethodforRLMPC.pdf)

[^47]:

    - [Trial-Based Heuristic Tree Search for Finite Horizon MDPs](https://ojs.aaai.org/index.php/ICAPS/article/view/13557)

    - [Trial-based Heuristic Tree Search for Finite Horizon MDPs](https://ai.dmi.unibas.ch/papers/keller-helmert-icaps2013.pdf)

    - [Accepted Papers - icaps 2013](https://icaps13.icaps-conference.org/accepted-papers/)

    - [Thinking Fast and Slow with Deep Learning and Tree Search - arXiv](https://arxiv.org/abs/1705.08439)

    - [Thinking Fast and Slow with Deep Learning and Tree Search](https://www.researchgate.net/publication/322264889_Thinking_Fast_and_Slow_with_Deep_Learning_and_Tree_Search)

[^48]:

    - [Safe Reinforcement Learning via Shielding](https://ojs.aaai.org/index.php/AAAI/article/view/11797)

    - [(PDF) Safe Reinforcement Learning via Shielding - ResearchGate](https://www.researchgate.net/publication/319349967_Safe_Reinforcement_Learning_via_Shielding)

    - [https://cdn.aaai.org/ojs/11797/11797-13-15325-1-2-20201228.pdf](https://cdn.aaai.org/ojs/11797/11797-13-15325-1-2-20201228.pdf)

    - [CraftZero/docs/architecture.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/architecture.md)

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

[^49]:

    - [Quality vs. HQ percentage : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1o04ft/quality_vs_hq_percentage/)

    - [Relationship between quality bar and probability of high quality : r/ffxiv](https://www.reddit.com/r/ffxiv/comments/1mqx97/relationship_between_quality_bar_and_probability/)

[^50]:

    - [Expert Crafting Guide - Thal's Tools](https://thiria.com/expert/guide/)

    - [Cosmic Exploration Guide and Rewards in FFXIV - Icy Veins](https://www.icy-veins.com/ffxiv/cosmic-exploration)

    - [FINAL FANTASY XIV Forum - Crafting, macros and you! - Square Enix](https://forum.square-enix.com/ffxiv/threads/92179)

    - [Crafting Macro Help : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/qrqsrr/crafting_macro_help/)

[^51]:

    - [(PDF) Exact Solutions to Time-Dependent MDPs - ResearchGate](https://www.researchgate.net/publication/2372694_Exact_Solutions_to_Time-Dependent_MDPs)

    - [Making Good Decisions Quickly - Sven Koenig](https://idm-lab.org/bib/abstracts/papers/informaticsbulletin12.pdf)

    - [Exact Solutions to Time-Dependent MDPs - NIPS](https://proceedings.neurips.cc/paper/2000/hash/09b15d48a1514d8209b192a8b8f34e48-Abstract.html)

[^52]: [(PDF) Exact Solutions to Time-Dependent MDPs - ResearchGate](https://www.researchgate.net/publication/2372694_Exact_Solutions_to_Time-Dependent_MDPs)

[^53]:

    - [Chapter 2 SHORTEST PATH PROBLEMS WITH RESOURCE](https://extras.springer.com/downloads/sgw-extras/2005/978-0-387-25486-9)

    - [A Simple and Fast Bi-Objective Search Algorithm](https://ojs.aaai.org/index.php/ICAPS/article/view/6655)

    - [(PDF) A Bucket Graph–Based Labeling Algorithm with Application to](https://www.researchgate.net/publication/344515888_A_Bucket_Graph-Based_Labeling_Algorithm_with_Application_to_Vehicle_Routing)

    - [On an exact method for the constrained shortest path problem](https://www.researchgate.net/publication/255983227_On_an_exact_method_for_the_constrained_shortest_path_problem)

    - [Multiobjective A* search with consistent heuristics - Semantic Scholar](https://www.semanticscholar.org/paper/Multiobjective-A*-search-with-consistent-heuristics-Mandow-Cruz/72ddfb067c77adf7ba4405b43510ed2f61747e48)

[^54]:

    - [Approaches to Slay the Spire AI: rules, search, RL and LLMs](https://slaythespire.dev/approaches/)

    - [AI beats A10 sts2 with reinforcement learning : r/slaythespire - Reddit](https://www.reddit.com/r/slaythespire/comments/1y6afjk/ai_beats_a10_sts2_with_reinforcement_learning/)

    - [CraftZero/docs/training.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training.md)

    - [GitHub - tesu/byregot-bot: an attempt to use q-learning to solve ffxiv's](https://github.com/tesu/byregot-bot)

[^55]:

    - [NNUE: Efficiently Updatable Neural Networks - godelia.org](https://www.godelia.org/2026/11/nnue-efficiently-updatable-neural-networks/)

    - [Why Stockfish is So Good (and How You Could Write a Chess Engine)](https://dev.to/djinn/why-stockfish-is-so-good-and-how-you-could-write-a-chess-engine-2lck)

    - [Optimistic Temporal Difference Learning for 2048 - arXiv](https://arxiv.org/pdf/2111.11090)

    - [GitHub - moporgic/TDL2048: The Most Efficient Temporal Difference](https://github.com/moporgic/TDL2048)

    - [LightZero: A Unified Benchmark for Monte Carlo Tree Search in](https://proceedings.neurips.cc/paper_files/paper/2023/file/765043fe026f7d704c96cec027f13843-Paper-Datasets_and_Benchmarks.pdf)

[^56]:

    - [Hekili Forever - World of Warcraft Addons - CurseForge](https://www.curseforge.com/wow/addons/hekili-forever)

    - [SimulationCraft | WoW Character Combat Analyzer](https://simulationcraft.net/)

    - [FFXIV-CombatReborn/RotationSolverReborn: Analyses combat](https://github.com/FFXIV-CombatReborn/RotationSolverReborn)

    - [Damage Optimization in Video Games: A Player-Driven Co-Creative](https://www.researchgate.net/publication/380520448_Damage_Optimization_in_Video_Games_A_Player-Driven_Co-Creative_Approach)

    - [Damage Optimization in Video Games: A Player-Driven Co-Creative](https://research-portal.uu.nl/ws/files/240419261/3613904.3642643.pdf)

[^57]: [Expert / Standard Solver Issues #215 - PunishXIV/Artisan - GitHub](https://github.com/PunishXIV/Artisan/issues/215)

[^58]:

    - [I created an algorithm that designs whole factories by itself: belts](https://www.reddit.com/r/factorio/comments/1xgoh0o/i_created_an_algorithm_that_designs_whole/)

    - [Generates compact, validated Factorio 2.0 blueprints from a ... - GitHub](https://github.com/SeezoCode/factorio_optimizer_v2)

    - [factorio-tools/balancer.py at main - gianluca-venturini - GitHub](https://github.com/gianluca-venturini/factorio-tools/blob/main/balancer.py)

    - [Learning Solver Design: Automating Factorio Balancers](https://news.ycombinator.com/item?id=42524130)

[^59]:

    - [(PDF) A Bucket Graph–Based Labeling Algorithm with Application to](https://www.researchgate.net/publication/344515888_A_Bucket_Graph-Based_Labeling_Algorithm_with_Application_to_Vehicle_Routing)

    - [Leonardo Lozano - Google Scholar](https://scholar.google.com/citations?user=Nr6WRjYAAAAJ&hl=en)

    - [DeLuxing: Deep Lagrangian Underestimate Fixing for Column](https://par.nsf.gov/servlets/purl/10596756)

[^60]:

    - [Solving scheduling problems with constraint programming in Python](https://arxiv.org/pdf/2502.13483)

    - [A constraint programming–shapley framework for resource valuation](https://www.growingscience.com/ijiec/Vol17/IJIEC_2026_56.pdf)

    - [Resource Constrained Project Scheduling under Uncertainty](https://archive.ceciis.foi.hr/public/conferences/1/papers2012/iis7.pdf)

    - [(PDF) Resource Constrained Project Scheduling under Uncertainty](https://www.researchgate.net/publication/266461395_Resource_Constrained_Project_Scheduling_under_Uncertainty_A_Survey)

[^61]:

    - [BatchSchedulingandMulti-skilledWorkforceIJPR-2024AiZhao.pdf](https://www.scribd.com/document/1100503446/BatchSchedulingandMulti-skilledWorkforceIJPR-2024AiZhao-pdf)

    - [by LIU Zhen Hai July 1995 EIDL. LORRIN. - Spiral](https://spiral.imperial.ac.uk/server/api/core/bitstreams/530079bc-1893-49e8-a69b-dd20472e15db/content)

    - [(PDF) An Industrial Application of Deep Reinforcement Learning for](https://www.researchgate.net/publication/353247498_An_Industrial_Application_of_Deep_Reinforcement_Learning_for_Chemical_Production_Scheduling)

    - [A Deep Reinforcement Learning Approach for Chemical Production](https://www.researchgate.net/publication/342310788_A_Deep_Reinforcement_Learning_Approach_for_Chemical_Production_Scheduling)

    - [John Wassick - Google Scholar](https://scholar.google.com/citations?user=22CJ9hYAAAAJ&hl=en)

[^62]:

    - [(PDF) Stochastic dual dynamic programming for optimal power flow](https://www.researchgate.net/publication/385044799_Stochastic_dual_dynamic_programming_for_optimal_power_flow_problems_under_uncertainty)

    - [Markov Chain Stochastic Dual Dynamic Programming for Intraday](https://www.mdpi.com/2076-3417/16/15/7679)

    - [Evaluation of Photovoltaic Storage Systems on Energy Markets](https://publikationen.bibliothek.kit.edu/1000142002/141637945)

    - [Optimisation methods for dispatch and control of energy storage with](https://digital-library.theiet.org/doi/full/10.1049/stg2.12063)

    - [A High-Frequency Algorithm for Battery Storage Trading on](https://odr.chalmers.se/bitstreams/208208f0-7b37-477b-ad5c-ea35cd7a0934/download)

[^63]:

    - [Re-Evaluating Chemical Synthesis Planning Algorithms - OpenReview](https://openreview.net/pdf?id=8VLeT8DFeD)

    - [Verifier-Guided Multi-Scale Repair for LLM-Based Retrosynthesis](https://arxiv.org/html/2612.17986v1)

    - [Toward Synthesizability-Aware Multi-Step Retrosynthetic Planning](https://ijcai.org/proceedings/2026/611)

    - [(PDF) Efficient retrosynthetic planning with MCTS exploration](https://www.researchgate.net/publication/378802747_Efficient_retrosynthetic_planning_with_MCTS_exploration_enhanced_A_search)

[^64]:

    - [Approaches to Slay the Spire AI: rules, search, RL and LLMs](https://slaythespire.dev/approaches/)

    - [AI beats A10 sts2 with reinforcement learning : r/slaythespire - Reddit](https://www.reddit.com/r/slaythespire/comments/1y6afjk/ai_beats_a10_sts2_with_reinforcement_learning/)

    - [Optimistic Temporal Difference Learning for 2048 - arXiv](https://arxiv.org/pdf/2111.11090)

    - [GitHub - moporgic/TDL2048: The Most Efficient Temporal Difference](https://github.com/moporgic/TDL2048)

    - [Why Stockfish is So Good (and How You Could Write a Chess Engine)](https://dev.to/djinn/why-stockfish-is-so-good-and-how-you-could-write-a-chess-engine-2lck)

[^65]:

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

    - [Efficiently updatable neural network - Grokipedia](https://grokipedia.com/page/Efficiently_updatable_neural_network)

[^66]:

    - [NNUE: Efficiently Updatable Neural Networks - godelia.org](https://www.godelia.org/2026/11/nnue-efficiently-updatable-neural-networks/)

    - [Efficiently updatable neural network - Grokipedia](https://grokipedia.com/page/Efficiently_updatable_neural_network)

    - [Why Stockfish is So Good (and How You Could Write a Chess Engine)](https://dev.to/djinn/why-stockfish-is-so-good-and-how-you-could-write-a-chess-engine-2lck)

    - [CraftZero/docs/architecture.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/architecture.md)

    - [Loskh/CraftZero: Neural-guided MCTS crafting solver for FFXIV 7.x](https://github.com/Loskh/CraftZero)

[^67]:

    - [Releases · Loskh/CraftZero - GitHub](https://github.com/Loskh/CraftZero/releases)

    - [Model Predictive Control and Reinforcement Learning:A Unified](https://arxiv.org/html/2406.00592v2)

    - [Making a browser shogi AI stronger — 99 experiments, 3 wins](https://www.meetyudai.com/blog/applied-algorithms/making-a-browser-shogi-ai-stronger-99-experiments-3-wins-everything-measured)

[^68]:

    - [CraftZero/docs/architecture.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/architecture.md)

    - [Implicit Quantile Networks for Distributional Reinforcement Learning](https://proceedings.mlr.press/v80/dabney18a/dabney18a.pdf)

    - [DSAC: Distributional Soft Actor-Critic for Risk-Sensitive ... - arXiv](https://arxiv.org/html/2004.14547v3)

[^69]: [Efficient Value Iteration for s-rectangular Robust Markov Decision](https://raw.githubusercontent.com/mlresearch/v235/main/assets/kumar24b/kumar24b.pdf)

[^70]: [Expert Crafting Guide - Thal's Tools](https://thiria.com/expert/guide/)

[^71]: [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

[^72]:

    - [(PDF) Exact Solutions to Time-Dependent MDPs - ResearchGate](https://www.researchgate.net/publication/2372694_Exact_Solutions_to_Time-Dependent_MDPs)

    - [Expert Crafting Guide - Thal's Tools](https://thiria.com/expert/guide/)

[^73]:

    - [Simple and efficient bi-objective search algorithms via fast](https://par.nsf.gov/servlets/purl/10461943)

    - [拉斐尔的制作宏求解器背后的算法: r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1ol2zy1/the_algorithm_behind_raphaels_crafting_macro/?tl=zh-hans)

    - [The algorithm behind Raphael's crafting macro solver : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1ol2zy1/the_algorithm_behind_raphaels_crafting_macro/)

    - [I made a crafting macro generator (update) : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/1jglkts/i_made_a_crafting_macro_generator_update/)

    - [Decision Diagram-Based Branch-and-Bound with Caching for](https://pubsonline.informs.org/doi/10.1287/ijoc.2022.0340)

[^74]:

    - [CraftZero/docs/training-en.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training-en.md)

    - [CraftZero/docs/training.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/training.md)

[^75]:

    - [Approaches to Slay the Spire AI: rules, search, RL and LLMs](https://slaythespire.dev/approaches/)

    - [I wrote an AI bot for Slay the Spire 2. After 1000 A10 Ironclad runs, it](https://www.reddit.com/r/sts2/comments/1xxpswm/i_wrote_an_ai_bot_for_slay_the_spire_2_after_1000/)

[^76]: [CraftZero/docs/serve-api.md at main - GitHub](https://github.com/Loskh/CraftZero/blob/main/docs/serve-api.md)

[^77]:

    - [Materia-aware BiS solver : r/ffxiv - Reddit](https://www.reddit.com/r/ffxiv/comments/5xixvi/materiaaware_bis_solver/)

    - [Crafting DoH Endgame Melding BIS Patch 7.51 for FFXIV Dawntrail](https://www.icy-veins.com/ffxiv/crafting-doh-endgame-melding-stat-priority)

    - [Ffxiv crafting melds](https://cdn.prod.website-files.com/6862229cbd688a5939609a18/6898b57d47407e975d72a057_movanipopamopikinefinif.pdf)

[^78]:

    - [Simple and efficient bi-objective search algorithms via fast](https://par.nsf.gov/servlets/purl/10461943)

    - [Stochastic Safest and Shortest Path Problems](https://ojs.aaai.org/index.php/AAAI/article/view/8367/8226)

    - [Efficient Value Iteration for s-rectangular Robust Markov Decision](https://raw.githubusercontent.com/mlresearch/v235/main/assets/kumar24b/kumar24b.pdf)

    - [(PDF) Exact Solutions to Time-Dependent MDPs - ResearchGate](https://www.researchgate.net/publication/2372694_Exact_Solutions_to_Time-Dependent_MDPs)

    - [NNUE | Stockfish Docs](https://official-stockfish.github.io/docs/nnue-pytorch-wiki/docs/nnue.html)
