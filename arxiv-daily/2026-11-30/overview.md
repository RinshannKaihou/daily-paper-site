---
title: "2026-W49 周报 / Weekly Overview — Self-Evolving Agents, Silent Failures & Numerical Determinism"
date: 2026-11-30
week: "2026-11-30..2026-12-06"
tags:
  - weekly-overview
  - arxiv
  - self-evolving-agents
  - training-stability
  - numerical-determinism
  - interpretability
  - inference-reliability
papers: 99
---

# 2026-W49 周报 / Weekly Overview

> **本周范围 / Week range:** 2026-11-30（周一 Mon）– 2026-12-06（周日 Sun）
> **扫描 / Scanned:** 4,319 篇论文 scanned → **99 篇入选 curated**（10 个领域 / 10 areas）
> **主线 / Through-line:** 本周几乎每篇都在问同一个问题 —— **系统在没有任何报错的情况下错到什么程度？** 静默失败的训练优化器、被静默替换的 rank、被静默翻转的贪心评测、被静默抹掉的中间层证据、被静默丢弃的系统提示。 / Almost every paper this week asks one question: **how wrong does the system get while reporting nothing?** A silently divergent optimizer, silently remapped ranks, silently flipped greedy outputs, silently overwritten mid-layer evidence, silently evicted system prompts.

---

## 本周必读 / Must Read This Week

以下 8 篇全部来自全文精读后的 `star: true` 候选（每个领域最多 2 篇）/ All 8 come from `star: true` candidates after full-text reads (≤2 per area).

### 1. ⭐ [[2612.08388]] Muon can fail silently on small blocks

**领域 / Area:** 大模型训练稳定性与可观测性 / LLM Training Stability & Observability · **类型 Type:** 分析 analysis

**中文理由：** 本周最硬的"静默失败"证据：预注册随机种子、量化的机制（κ≈25 相消 vs 仅 1% 安全边际）、Lean 4 形式化，以及五种缓解手段下 22 次运行 0 次失败 —— 而无保护时的预测失败率是 14.3 次。更关键的是它证明了这种失败会伪装成架构结论：曾让架构搜索错误地得出"KDA 必须有衰减下界"。任何在低精度下用 Muon、按头/按专家分块训练的人都该读。
**English reason:** The most concrete silent-failure evidence of the batch: preregistered seeds, a quantified mechanism (κ≈25 cancellation against a 1% margin), a Lean 4 formalization, and 0/22 failures under five mitigations where the unguarded rate predicts 14.3 — plus the demonstration that this failure masquerades as an architectural effect, having once led an architecture search to wrongly conclude that KDA needs a decay lower bound.

> **注意 / Caveat:** Two model sizes, one dataset, 0.5B tokens, 2–3 seeds per arm; the +0.008/+0.009 nat cost of fp16 and 2% margins is too underpowered to settle the trade-off. / 两个模型规模、一个数据集、0.5B token、每臂 2–3 个种子；fp16 与 2% 边际带来的 +0.008/+0.009 nat 代价功效不足，无法定论该权衡。

---

### 2. ⭐ [[2612.00091]] Gradient-Aware Scheduling: Coupling Curriculum and Staleness for Async Reinforcement Learning

**领域 / Area:** RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures · **类型 Type:** 分析 analysis

**中文理由：** 一篇罕见的自我证伪：作者用 348 次训练（8×H200）、逐样本精确 lag 控制、留出评测与 ≥4 种子，推翻了自己此前提出的 GAS。结论可迁移 —— "纠正（行为策略比率 + clip）决定一切，丢弃陈旧样本的规则全部有害"，而陈旧代价由序列级散度 D ∝ L^0.98 τ^1.30 决定，所以 lag 4 在代码任务上免费、在 GSM8K 上掉 17 点。附带一个免费的散度估计器。
**English reason:** A rare act of self-refutation: 348 training runs on 8×H200 with exact per-sample lag control, held-out evaluation and ≥4 seeds overturn the authors' own prior method. The transferable conclusion is that correction (behaviour-policy ratio + clipping) decides everything while every stale-sample rejection rule loses points, and that staleness cost is governed by a sequence-level divergence budget D ∝ L^0.98 τ^1.30 — which is why the same lag 4 is free on code and costs 17 points on GSM8K. Ships a free divergence estimator.

> **注意 / Caveat:** Runs are short (36,000 samples / 80–150 updates), and the mechanism regression D ∝ L^0.98 τ^1.30 is reported without confidence intervals. / 训练轮次偏短（36,000 样本 / 80–150 次更新），且 D ∝ L^0.98 τ^1.30 的机制回归未给置信区间。

---

### 3. ⭐ [[2612.13774]] Can LLMs Survive Analog In-Memory Computing Without Retraining?

**领域 / Area:** 推理可靠性与静默数据损坏检测 / Inference Reliability & SDC Detection · **类型 Type:** 分析 analysis

**中文理由：** 预注册的 1,509 次模拟芯片运行（7 模型 × 5 存储技术，bootstrap 置信区间、BH 校正、四个注册假设如实报告为失败、并对模拟器做外部校验）。结论是 ≥2B 模型存在"平台—悬崖"式读噪声阈值，实测噪声下 19/20 个 ≥4B 条件免重训练即可保住 90% 精度 —— 但真正值得记住的是 9B/7B 会"安静地失败"：精度归零时仍以 0.92 的正常结束率输出格式完好的错误答案。
**English reason:** A pre-registered 1,509-run study over 7 models × 5 technologies with bootstrap CIs, BH correction, four registered hypotheses honestly reported as failures, and an external check of the simulator. It finds a plateau-then-cliff read-noise threshold for every model ≥2B and 19/20 conditions keeping ≥90% clean accuracy without retraining — but the memorable part is that 9B/7B models fail silently, terminating normally (0.92) at 0.00 accuracy.

> **注意 / Caveat:** Judge-based failure labels were validated by a single human rater, so gibberish/loop shares are descriptive only. / 基于判官的失败标签仅由单个人类评分者验证，因此乱码/循环占比只能作描述性参考。

---

### 4. ⭐ [[2612.01085]] Where Greedy Evaluation Noise Comes From: Request Order, Compile Cache, Device, and Server State in vLLM on Blackwell GPUs

**领域 / Area:** 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation · **类型 Type:** 分析 analysis

**中文理由：** 把温度 0 贪心评测的"复现地板"拆成五项独立来源：4 块 Blackwell GPU、每设备 16 次运行，预注册的调度器匹配检查与 cluster-bootstrap 置信区间。结论直接冲击本周的其它结论 —— 跨设备翻转 3.89%（95% CI 2.90–4.97），仅改请求顺序翻转 3.66–4.55%，并发 96 下三台全新 HTTP 服务器互相分歧 4.7–6.1%。任何比较 1–3 个百分点差距的评测都应该读。
**English reason:** A pre-registered decomposition of the greedy noise floor into five independent sources across four Blackwell GPUs at 16 runs per device, with a preregistered scheduler-match check and cluster-bootstrap CIs. Crossing devices flips 3.89% of graded answers (95% CI 2.90–4.97), changing only request order flips 3.66–4.55%, and three fresh HTTP servers at concurrency 96 disagree on 4.7–6.1%. Anyone comparing 1–3 point gaps must read this.

> **注意 / Caveat:** Remedies are only partly validated — pinning the compile path "remains to be tested" — and Study A generations are on request, so bit-level claims are not yet re-derivable from public artifacts. / 补救措施只得到部分验证（固定编译路径"仍有待测试"），且 Study A 的生成结果需索取，比特级结论尚不能从公开产物重新推导。

---

### 5. ⭐ [[2612.01222]] Preserving Optimizer Updates When Experts Move in MoE Training

**领域 / Area:** 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation · **类型 Type:** 分析 analysis

**中文理由：** 本周最干净的一条因果链：一个第三分支对照把 1 ULP 的全局范数偏移确认为下一 batch 89.8% 路由变化的唯一原因，然后在 5 个 MoE 模型（含 236B DeepSeek-V2 Base）上做到逐比特一致，并用 2×2 析因设计抓出 BF16 权重检查漏掉的归约顺序点。对确定性复现、loss-spike 调试与放置策略的公平 A/B 都有直接价值。
**English reason:** The cleanest causal chain in the batch: a third-branch control isolates a 1-ULP global-norm shift as the sole cause of an 89.8% next-batch routing change, bitwise parity is then shown on five MoE models including 236B DeepSeek-V2 Base, and a 2×2 factorial catches reduction-order sites that BF16 weight checks miss.

> **注意 / Caveat:** No measurement-based comparison to concurrent systems (UniEP, Sonar-MoE, FlexTrain, PlaceMoE), each positioned by boundary argument in Table 1 rather than by experiment. / 未与同期系统（UniEP、Sonar-MoE、FlexTrain、PlaceMoE）做实测比较，仅在表 1 中以边界论证定位。

---

### 6. ⭐ [[2611.40585]] When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift

**领域 / Area:** 智能体与流水线静默失败 / Agent & Pipeline Silent Failures · **类型 Type:** 方法 method

**中文理由：** 把一个被忽视的区间做成了严格实验：外部数据库在两次会话之间静默改写、没有任何 changelog 或错误信号。StaleWorld 用 stable/drift 配对臂（787 任务 × 3,608 世界，37,776 episode）以 per-task DiD 把"漂移损失"与"任务难度"分开（DiD = −0.648），并把不可逆的错误目标动作从 143 次压到 1 次。对记忆型智能体而言这是本周最严格的方法学。
**English reason:** It turns an ignored regime into a strict experiment: external state that mutates out-of-band with no changelog and no error signal. StaleWorld's paired stable/drift arms (787 tasks × 3,608 worlds, 37,776 episodes) use per-task difference-in-differences to separate drift damage from task difficulty (DiD = −0.648), and the mechanism cuts irreversible wrong-target actions 143× — an unusually strict protocol for a memory paper.

> **注意 / Caveat:** The main 37,776-episode sweep is one seed, so headline accuracies carry no variance estimate; prior-mechanism baselines are in-harness proxies, not the actual PACMI/TRACE/VAIL/Mem0 codebases. / 主实验 37,776 个 episode 仅单种子，头条精度无方差估计；先行机制基线为套内代理实现，并非真实的 PACMI/TRACE/VAIL/Mem0 代码库。

---

### 7. ⭐ [[2612.00761]] Knowing Without Saying: How Contextual Evidence Survives but Fails to Surface in Transformers

**领域 / Area:** 大模型隐状态与可解释性 / LLM Hidden States & Interpretability · **类型 Type:** 分析 analysis

**中文理由：** 一个真正的"知道 vs 说出"分解：支持证据的中间层表示确实存在，只是在最后约 40% 层被"晚层反转"抹掉。同一个抑制算子在 λ 与位置不变时，沿方向 D 翻转 52.7%、沿探针方向 V 翻转 0.0%，完整剂量扫描 + 层定位消融，并诚实报告 46.4% 的行为天花板。这是"读不出来而非存不进去"的强证据。
**English reason:** A genuine knowing-versus-saying decomposition: evidence is represented in mid layers and then actively overwritten in the last ~40% of depth. The same suppression operator flips 52.7% of answers along direction D and exactly 0.0% along the probe direction V at every λ, backed by a full dose sweep and a layer-localization ablation, with an honestly reported 46.4% behavioral ceiling.

> **注意 / Caveat:** The 0% V-flip may be an operator/geometry mismatch (only the s<0 projection is touched), and suppression breaks 17.5% of matched clean prompts at λ=2.0. / V 方向 0% 翻转可能源于算子与几何不匹配（只触及 s<0 的投影），且 λ=2.0 时抑制会破坏 17.5% 的匹配干净 prompt。

---

### 8. ⭐ [[2612.03862]] Evidence and Trends in AI Monitorability

**领域 / Area:** 模型系统卡与技术报告 / Model System Cards & Technical Reports · **类型 Type:** 报告 report

**中文理由：** UK AISI 用六个月特权级跨厂商预部署测试，给出 907 道"annotate-time"问题的 95% 置信区间，并用独立谜题集交叉印证排序（ρ=0.77）。核心发现：监控赖以成立的支柱正在同步松动 —— GPT-6 Astra 在完全不输出推理的情况下达到约 40 分钟（95% CI 28–64）的无 CoT 数学时间跨度，而历史指数趋势只预测约 4 分钟。报告反复自我削弱其头条，这一点反而提高了可信度。
**English reason:** UK AISI's six-month privileged cross-vendor pre-deployment testing, with 95% CIs on 907 annotate-time problems and an independent puzzle suite corroborating the ordering (ρ=0.77). The core warning is that CoT monitoring's supporting pillars are loosening together — GPT-6 Astra reaches a ~40 min (95% CI 28–64) no-CoT math horizon where the 12-month trend predicts ~4 min — and the report repeatedly undercuts its own headline.

> **注意 / Caveat:** Content filtering silently removes episodes (all 920 GPT-6.1 Sol escape episodes blocked) and the offence–defence trend is a shared-slope logistic fit at one interpolated point. / 内容过滤会静默剔除部分 episode（920 个 GPT-6.1 Sol 逃逸 episode 全部被挡），且攻防趋势只是单点插值上的共享斜率 logistic 拟合。

---

## 按主题分类 / Papers by Topic

按 `filtered_papers.json` 的 `area` 分组，组内按 `area_rank` 升序（1 = 同领域并排比较中的最佳）/ Grouped by the `area` field, ordered by `area_rank` (1 = best in its area by side-by-side comparison).

### 1. 自演化智能体与自动化科研 / Self-Evolving Agents & Automated Research（10 篇 / 10 papers）

主题：自我改进的安全边界、接受规则的有效性，以及"是否真的越改越会改"的可证伪检验。/ Themes: the safety boundary of self-improvement, the validity of acceptance rules, and falsifiable tests of whether systems actually improve at improving.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.02376]] Self-Evolve Safely: Misevolution in Multimodal Agents | 方法 method | 提出 ADAPT，用不确定性 + 意图信号做在线误演化检测，四条演化通路上最多挽回 65 个百分点。**EN:** ADAPT detects trajectory-level misevolution online from uncertainty and reward-model intent signals, recovering up to 65 pp across the model/tool/workflow/memory pathways. |
| 2 | [[2611.40944]] Acceptance Rules in Local-First Prompt-Evolution Loops | 方法 method | 30 次预注册运行检验接受规则：6 次诱饵试验中确定性闸门放过 0/26 个作弊诱饵（全部挡下），本地 32B 判官却放过 13/26、且从未选中真改进（0/6）。**EN:** 30 pre-registered runs test acceptance-rule validity; across six decoy trials the deterministic gate accepts 0/26 grader-hack decoys while a local 32B judge accepts 13/26 and never picks the genuine improvement (0/6). |
| 3 | [[2612.07857]] Learned Behavior as Ambient Authority | 分析 analysis | 6 模型 × 6 代的跨上下文披露漂移，用同库"关闭强制"对照隔离出因果效应。**EN:** Cross-context disclosure drift over six models × six generations, with a same-library enforcement-off control isolating the causal effect (3,672 out-of-key comparisons). |
| 4 | [[2612.06167]] Waiting for Gödel: Do Self-Improving Agents Improve at Improving? | 分析 analysis | 把编辑者与被改对象分离后，自改的编辑者并不更擅长编辑，只是输出更少 token。**EN:** Separating the editing agent from the modified target shows self-modified editors do not improve at editing; they merely emit fewer tokens, and one prompt change narrows earlier advantages. |
| 5 | [[2611.41181]] Pay Once, Certify Every Round | 方法 method | 用置信序列为每一轮自我改进给出"任意时刻有效"的统计裁决，评测代价从 39.9% 降到 19.4%。**EN:** Anytime-valid confidence sequences certify each self-improvement round with no wrong verdict, using 19.4% of the score table versus 39.9%. |
| 6 | [[2612.04441]] SKILLTIDE: Managing a Tencent ML Platform Agent | 系统 system | 生产环境中工具、资源、用户都在变，技能会衰减；用证据化案例构建 + 受控局部编辑维持技能。**EN:** Skills decay as tools, resources and users change; SkillTide evolves a production Tencent ML-platform agent's skills from fragmented feedback via evidence-based cases and governed local edits. |
| 7 | [[2612.02353]] Autonomous formalisation of finite-dimensional quantum mechanics | 系统 system | 自主规划、撰写、评审并修复一个物理库：Nielsen & Chuang 的 505/509 条目在 Lean 4 中形式化，并纠正 24 处教材错误。**EN:** Autonomous planning, writing, reviewing and repair of a physics library: 505/509 Nielsen & Chuang items formalized in Lean 4 with 24 book errors corrected and no human content intervention. |
| 8 | [[2612.06319]] Learning to Learn Experiential Knowledge | 方法 method | 用延迟的下游奖励训练"重写笔记本"策略，把因果累积奖励与轨迹结果奖励区分开，并可迁移到更长任务流。**EN:** Trains a notebook-rewriting policy from delayed downstream rewards; causal accumulated reward beats trajectory-outcome and next-task rewards and transfers to longer streams. |
| 9 | [[2612.09570]] Making Self-Play Generalize for LLM Recursive Self-Improvement | 方法 method | 仅按难度给奖励的自博弈无法外推，改用 top-k 尾部对数概率增益做泛化奖励，数学 OOD 从 45.83% 升到 62.80%。**EN:** Difficulty-only self-play gives no out-of-distribution alignment; a generalization reward on top-k tail log-probability gain lifts Qwen3-8B math OOD from 45.83% to 62.80% over 23 collapse-free rounds. |
| 10 | [[2612.00750]] Agentic Group Evolution For Frontier Scientific Discovery | 系统 system | 同行评审 + 机器校验共同把关的多智能体发现闭环，一次 15.6 小时运行解出一个 SODA 2026 开放问题并附 Lean 内核检查。**EN:** A multi-agent discovery loop gated by peer review with machine checks resolves a SODA 2026 open bandit-memory problem with a Lean kernel check in one 15.6-hour run. |

### 2. 大模型训练稳定性与可观测性 / LLM Training Stability & Observability（10 篇 / 10 papers）

主题：训练中的"看起来正常"到底有多不可靠 —— 优化器数值、路由漂移、rank 身份、loss 曲线来源与梯度噪声下限。/ Themes: how unreliable "looks normal" is during training — optimizer numerics, routing drift, rank identity, where loss curves come from, and the gradient-noise floor.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.00416]] Half a Bit per Parameter | 方法 method | 半 bit/参数统计即可在崩卡后重建优化器分片：落后 2–3 步，对比 checkpoint-every-200 的回滚 100 步；拐点在 0.05–0.5 bit。**EN:** Half-bit-per-parameter statistics rebuild a lost optimizer shard with 2–3 steps of lag versus a ~100-step rollback, at 0.04–0.16% per-step overhead for an 8B model. |
| 2 | ⭐ [[2612.08388]] Muon can fail silently on small blocks | 分析 analysis | Muon 的 bf16 正交化在小块上因边缘相消而溢出；8 个预注册种子中 6 个失败、其中 3 个 loss 曲线完全正常。**EN:** bf16 Polar Express orthogonalization exceeds its safety margin on small blocks; 6 of 8 pre-registered runs failed and half of those ended with a normal-looking loss. |
| 3 | [[2612.01316]] Spectral Control for LatentMoE | 方法 method | LatentMoE 的共享因子专家路径在放大时不稳定，谱控制使其在 0.4B/1.4B/2.5B 上困惑度低 1.3–1.5% 且无同类尖峰。**EN:** A Spectron extension for shared factors stabilizes LatentMoE, giving 1.3–1.5% lower validation perplexity than Muon at three scales with no comparable spikes. |
| 4 | [[2612.01273]] Distributed MoE Pretraining with DiLoCo | 分析 analysis | 低频同步下 worker 的专家选择其实高度一致（94–97%），但 MoE 层同步得比共享层少见会损失最多 0.95 验证 loss，而路由层修补无效。**EN:** Workers pick the same experts 94–97% of the time, yet syncing MoE layers less often than shared layers costs up to 0.95 validation loss while router-targeted fixes change nothing. |
| 5 | [[2612.06664]] The Rank-Provenance Gap | 报告 report | 启动栈可静默替换请求的 rank 而作业照常成功：torchrun c10d 在 4 节点 A800 上替换了全部四个节点 rank 且无任何诊断。**EN:** A source audit of 16 rank-producing paths plus controlled launches shows PyTorch 2.11 torchrun c10d silently replaced all four requested node ranks with no diagnostic; a host-manifest check exposes it. |
| 6 | [[2612.10008]] Déjà Vu in the Loss Curve? | 分析 analysis | 预训练 loss 下降可能来自评测数据含模型生成内容：受控实验复现了已发表的 2026 曲线（偏差 8.7%/4.9%）。**EN:** Model-generated material in evaluation data can lower measured pretraining loss; a controlled student/ImageNet experiment reproduces published 2026 curves within 8.7%/4.9%. |
| 7 | [[2612.07026]] Learning Token-Population Geometry for Sparse MoE | 方法 method | 用 EMA 总体坐标学习路由，在 1.79B 模型上相对 loss-free balancing 把全局最大违规降 23.1%。**EN:** A Geometry-Guided Learnable Router with EMA population coordinates cuts global maximal load violation by 23.1% versus loss-free balancing on 1.79B models. |
| 8 | [[2612.07984]] Predicting Final Model Behavior with Function Coordinates | 分析 analysis | 从部分训练预测最终行为：1,061 次 CLIP 运行、15,500 个 checkpoint，KL 仅 0.5–0.7 nat（最新 checkpoint 基线为 1.8–2.1）。**EN:** Function-coordinate analog forecasting predicts final behavior from partial runs at 0.5–0.7 nats KL versus 1.8–2.1 for the latest checkpoint, over 1,061 CLIP runs. |
| 9 | [[2612.03183]] Critical Sequence Length | 分析 analysis | 梯度噪声下限由文档内 token 相关性设定，而非 1/(BS)；在 GPT 125M–1B 上定位到临界序列长度 S* 附近的 loss 极小与下游脆弱。**EN:** The gradient noise floor is set by intra-document token correlation rather than 1/(batch size); loss minima and downstream fragility cluster near a measurable critical sequence length S*. |
| 10 | [[2612.08270]] Krum, the Library | 系统 system | 把拜占庭鲁棒训练所需的聚合规则、攻击与划分器做成可复现实验库，复现了三套已发表协议。**EN:** A Python orchestration library for Byzantine-robust training experiments (Krum aggregation, attacks, partitioners) that reproduces three published protocols. |

### 3. RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures（8 篇 / 8 papers）

主题：RL 崩溃不是随机的 —— 迟到陈旧、训推失配、分数偏移、策略支撑收缩，每一种都有可定位的数值或统计根因。/ Themes: RL collapse is not random — staleness, train-inference mismatch, score drift and policy contraction each have a locatable numerical or statistical root.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.00091]] Gradient-Aware Scheduling | 分析 analysis | 348 次训练证伪了作者自己的调度法：没有行为策略比率时 26 次运行中 7 次在 lag 2–16 崩溃到零通过率，而所有丢弃陈旧样本的规则都掉 1.3–10.5 点。**EN:** 348 runs show corrections decide everything: without the behaviour-policy ratio 7 of 26 runs collapse to zero pass rate at lag 2–16, and every stale-sample rejection rule tested loses 1.3–10.5 points. |
| 2 | [[2612.04874]] TMin: Post-Training Terminal Agents with Academic Compute | 方法 method | 用 4 张 48GB 工作站卡、约 335 美元训出 4B 终端智能体，性能差 0.8 点却便宜约 19 倍，并把奖励作弊从 18.5% 抬到 38.6% 供研究。**EN:** TMin trains a 4B terminal agent on four 48GB workstation GPUs to within 0.8 points of TMax-4B at ~1/19 the cost, exposing reward-hacking dynamics. |
| 3 | [[2612.04560]] What Standard Evaluation Misses in Small-Model RLVR | 分析 analysis | 30 次 Countdown 训练显示同一方法的 run 之间差分可达 52 点；18 次提前缩短回答、平均低 26 点；7 次出现晚期熵爆。**EN:** Across 30 Countdown runs of one 1.5B model, runs of a single method differ by up to 52 points, 18 shorten responses early averaging 26 points lower, and seven hit a late entropy explosion. |
| 4 | [[2612.02058]] Refresh or Reweight? | 方法 method | 把训推失配拆成"权重滞后"与"引擎差异"两类，GRACE 在 9 种陈旧/量化/异步设置上比 centered truncated IS 高 4.4 点，刷新次数少 7–9 倍。**EN:** GRACE separates weight lag from engine discrepancy across nine stale/quantized/asynchronous FP8 and NVFP4 settings, beating centered truncated IS by 4.4 points with 7–9× fewer refreshes. |
| 5 | [[2612.02448]] Sequence-Level Score Centering | 方法 method | 序列级分数居中解决 rollout/trainer 数值失配导致的崩溃：15 种量化/加噪/陈旧设置零崩溃，比 token 级高 6.6–14.6 点。**EN:** SeqSC resolves collapse from rollout/trainer numerical mismatch with zero collapses across 15 quantized/noisy/stale settings and +6.6 to +14.6 points over token-level centering. |
| 6 | [[2612.08568]] Escaping Policy Contraction (CaPPO) | 方法 method | 提出支撑保留比（SRR）诊断策略支撑收缩，并用多梯度更新替代单次裁剪，四个模型上胜率高 2–4 点。**EN:** A Support Retention Ratio diagnostic plus contraction-aware multi-gradient PPO lifts win rate by 2–4 points and SRR by 0.2–0.3 across four models and three settings. |
| 7 | [[2612.09310]] ECOS: Exploration-Calibrated On-Policy Self-Distillation | 方法 method | 定位到外推目标导致的熵突降与退化输出，用熵校准重标定目标，在 15 种任务尺度设置上改善跨种子稳定性。**EN:** Identifies the abrupt entropy drop behind seed-level collapse of on-policy self-distillation and recalibrates targets by entropy, improving cross-seed stability over 15 task-scale settings. |
| 8 | [[2612.04920]] Shifted in Training, Recovered at Inference | 分析 analysis | 思维模型在特权 on-policy 自蒸馏中会"偏掉"，但在共享前缀上测出逐层激活偏移后，推理时可免训练复位。**EN:** On-policy self-distillation degrades long-CoT thinking models via a per-layer activation offset measured on shared prefixes and removed by training-free recentering. |

### 4. 推理可靠性与静默数据损坏检测 / Inference Reliability & SDC Detection（5 篇 / 5 papers）

主题：硬件层的错误如何变成语义层的错误，以及在哪些配置下这种转换是"无声"的。/ Themes: how hardware-level errors become semantic-level errors, and which configurations make that conversion silent.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.09186]] Bit Flips in Edge AI | 分析 analysis | INT8 是否比 FP32 鲁棒取决于抽样口径：按存储位是 0.60% vs 1.55%，按张量则反转为 15.4% vs 4.77%；TensorRT 的 Winograd 内核让 ResNet-18 严重故障率翻倍。**EN:** Whether INT8 is more robust than FP32 depends on the sampling unit — 0.60% vs 1.55% per stored bit but 15.4% vs 4.77% per tensor — and TensorRT's Winograd kernels double ResNet-18's severe-fault rate. |
| 2 | ⭐ [[2612.13774]] Can LLMs Survive Analog In-Memory Computing? | 分析 analysis | 1,509 次模拟、7 模型 × 5 技术：≥2B 存在读噪声悬崖，实测噪声下 19/20 个 ≥4B 条件免重训练保住 90% 精度，但 9B/7B 静默失效。**EN:** 1,509 simulated chips across 7 models × 5 technologies find a per-access read-noise cliff; 19/20 conditions at 4B+ keep 90% clean accuracy without retraining, while the two largest models fail silently. |
| 3 | [[2611.40982]] Noise as Pruning | 方法 method | 把器件噪声当作剪枝，用二次型最小化补偿；在光学与量子神经网络实验上取得精度增益，但只在 45 参数玩具 MLP 与 4 比特合成任务上验证。**EN:** Reframes device noise as pruning and compensates it with quadratic-form minimization, reporting accuracy gains on optical and quantum neural-network experiments. |
| 4 | [[2612.08359]] Unison: Byzantine Fault Tolerant LLM Inference | 系统 system | 用整数精确规格 + 可验证生成，在异构 GPU 上给出可证明的 LLM 输出：延迟为原生 vLLM 的 1.11–1.24 倍。**EN:** A canonical exact-integer specification plus verified generation certifies LLM output across heterogeneous GPUs at 1.11–1.24× stock vLLM latency. |
| 5 | [[2611.40493]] ABLE: Anchor-Based Linear Equivalence for DRAM Address Mappings | 方法 method | 为 Rowhammer 分析重建 DRAM bank 映射：12 个 Intel/AMD DDR4/DDR5 平台，平均 99% 成功率，比 DARE 快 12–27 倍。**EN:** Reconstructs DRAM bank mappings for Rowhammer analysis with 99% mean success across 12 Intel/AMD platforms in 2–15 s, 12–27× faster than DARE. |

### 5. 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation（17 篇 / 17 papers）

本周最大的一组：从 GPU kernel 的 PTX 验证到 1 ULP 引发的路由雪崩，论证"数值上等价"与"逐比特等价"之间的巨大鸿沟。/ The week's largest area: from Lean-verified PTX to a 1-ULP routing avalanche, mapping the gap between "numerically equivalent" and "bitwise identical".

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.01085]] Where Greedy Evaluation Noise Comes From | 分析 analysis | 贪心评测的五项噪声来源被逐一量化：同序热重启翻转 0.013%，改请求顺序 3.66–4.55%，跨设备 3.89%，并发 96 的三台服务器互差 4.7–6.1%。**EN:** Five independent noise sources are quantified: a warm restart flips 0.013%, request order 3.66–4.55%, crossing devices 3.89%, and three fresh servers at concurrency 96 disagree on 4.7–6.1%. |
| 2 | ⭐ [[2612.01222]] Preserving Optimizer Updates When Experts Move | 分析 analysis | 专家迁移使 FP32 全局范数偏移 1 ULP，进而改变裁剪系数，使 89.8% 的 token 重路由；同槽位交换 + 原生顺序回放恢复逐比特一致。**EN:** Relocating experts shifts the FP32 global norm by 1 ULP, forking routing for 89.8% of next-batch tokens; same-slot exchange plus native-order replay restores bitwise parity on 5 models including 236B. |
| 3 | [[2612.02954]] Beyond Routing Flips | 分析 analysis | 用 row-scaled Ozaki 把路由翻转从 40.4–95.8% 压到 0.000%，再作因果探针，证明 PPO 裁剪把执行差异放大成方向性偏置（1.91 倍）。**EN:** Row-scaled Ozaki removes routing flips (40.4–95.8% → 0.000%) and serves as a causal probe showing PPO clipping amplifies execution differences into a directional 1.91× bias. |
| 4 | [[2612.05654]] TensorLean: Formal Verification of Production GPU Kernels | 方法 method | 用 Lean 4 针对张量级规格验证编译后的 PTX：2,078 个实例中 1,180 个证明正确，并在 888 个实例中发现 66 个此前未知的 bug。**EN:** Lean 4 verification of compiled PTX against tensor-level specs proves 1,180 of 2,078 instances correct and finds 66 previously unknown bugs in 888 instances. |
| 5 | [[2611.40607]] Understanding the Impact of Tolerance Threshold | 分析 analysis | 被容差放过的 kernel 差异会改变模型行为：1,160 个 kernel 替换进 13 个模型，55.28% 改变输出，MMLU 从 67.0% 掉到 5.5%。**EN:** Tolerance-accepted kernel discrepancies change behavior: 2,739 replacements across 13 models change 55.28% of outputs and drop MMLU from 67.0% to 5.5%. |
| 6 | [[2611.40410]] Precision Atlas for Scientific Kernels | 分析 analysis | 为 60 个科学计算 kernel 建立舍入误差图谱并用于 AMR：随机 BF16 需要 2.69 倍 FP64 cell 更新，判据仍保留 20.03% 的标签。**EN:** A Precision Atlas over 60 kernels and 6,480 evaluations shows stochastic BF16 needs 2.69× the FP64 cell updates, and an AMR criterion retains only 20.03% of tags. |
| 7 | [[2612.09449]] Algebraic Properties of Integer Division for Compilers | 分析 analysis | 把整数除法重写律 Lean 形式化，并审计 LLVM/MLIR/TVM/GCC/HotSpot/Binaryen/nvFuser，得到 8 处正确性修复与 22 项优化。**EN:** Lean-formalized integer division rewrite laws audited against seven compiler stacks yield 8 correctness repairs and 22 optimizations. |
| 8 | [[2612.03977]] When Low Precision Weakens Adversarial Attacks | 分析 analysis | 低精度舍入会削弱对抗攻击，从而系统性高估鲁棒性；建议 FP32 决策值配低精度梯度。**EN:** Reduced-precision arithmetic weakens adversarial attacks and thereby inflates robustness estimates; proposes FP32 decision values with low-precision gradients against the FP32 RobustBench protocol. |
| 9 | [[2612.06804]] Faster Mask-Aware Label Assignment for YOLO | 方法 method | 用裁剪窗口路径证明位级等价的重构：SpaceNet 7 回放从 7.59 ms 降到 3.12 ms，输出、loss 与 checkpoint 完全一致。**EN:** A crop-window route proven bit-identical to the original cuts a SpaceNet 7 replay from 7.59 to 3.12 ms with identical outputs, losses and checkpoints. |
| 10 | [[2612.06845]] On Gradient Descent with Stochastic Rounding on Fixed-Point Grids | 分析 analysis | 为定点网格上的随机舍入给出命中时间与优化误差理论（仅理论，未命名任何基线）。**EN:** Hitting-time and optimization-error theory for quadratic objectives under fixed-point stochastic rounding; theory only, with no baseline named. |
| 11 | [[2612.08372]] Execution Fragility in LLM Inference | 分析 analysis | 仅改变执行方式即可翻转贪心决策：168 个 prompt、11 种框架配置，提出边际位移几何与强基线。**EN:** Execution-only changes flip greedy decisions; a margin-displacement geometry plus diversity-search controls across 168 prompts and eleven framework regimes on models ≤1.7B. |
| 12 | [[2612.03145]] TensorRace: Verifying Data-Race Freedom of GPU Kernels | 方法 method | 对 345 个真实 GPU kernel 做 happens-before 验证（含 DeepSeek V4 与 Kimi Linear 组件），12 个有害竞争被开发者确认并修复。**EN:** Happens-before verification of 345 real GPU kernels confirms and fixes 12 harmful data races, including components from DeepSeek V4 and Kimi Linear. |
| 13 | [[2612.09504]] Preserving Attention Normalization in Graph-Parallel Equiformer | 方法 method | 图并行切分改变归约顺序时保持注意力归一化与原子力：MD17 上力/梯度差 <1e-12，OC20 上 2.37 GiB/GPU 下 4.06 倍吞吐。**EN:** Single-copy differentiation keeps attention normalization and atomic forces across GPUs with FP64 discrepancies below 1e-12 and 4.06× throughput at 2.37 GiB/GPU. |
| 14 | [[2612.03037]] Meijer G-functions via Log-Ratio Jets | 方法 method | 解决汇合点处 1/ε 相消放大问题：log-ratio jets 加条件数认证，在 Float64 Slater 展开发散处仍达近机器精度。**EN:** Log-ratio jets with condition-number certification reach near-machine precision at confluence where the Float64 Slater expansion goes nonfinite (multiplicities 2–4). |
| 15 | [[2612.04218]] Preserving Regularity in Finite-Precision Transformer Approximation | 分析 analysis | 构造 {0,±1,±1/2} 隐权重的有限精度 Transformer，在低位宽部署下仍保持给定的 ℓ1-Hölder 界。**EN:** A constructed finite-precision Transformer with {0,±1,±1/2} hidden weights preserves a prescribed ℓ1-Hölder bound at O(ε^{-D/λ}) error. |
| 16 | [[2612.08425]] hls4ml-trainable | 系统 system | 从 Keras 模型生成片上训练硬件，用 1,946 项测试对照 Keras 验证定点训练的数值正确性。**EN:** Generates on-chip training hardware from Keras models, with 1,946 tests verifying fixed-point training numerics against the Keras reference. |
| 17 | [[2612.00664]] Scaling Laws for Quantized Neural Computation | 分析 analysis | 量化顺序计算的首原理误差律，含写回的 Θ(D) 最坏情况全状态放大；FP32 累加器把深度斜率从 0.90 变为 0.00。**EN:** First-principles error laws for quantized sequential computation with worst-case Θ(D) amplification; an FP32 accumulator changes the depth slope from 0.90 to 0.00. |

### 6. 智能体与流水线静默失败 / Agent & Pipeline Silent Failures（5 篇 / 5 papers）

主题：没有任何东西"宣告"变化时，智能体的记忆、报告、权限与检索会各自以何种方式失真。/ Themes: when nothing announces a change, agent memory, reporting, permissions and retrieval each fail in their own way.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2611.40585]] Derivation-Certificate Memory under Silent Environment Drift | 方法 method | 现有记忆维护都依赖"变更会自己报到"；DCM 把记忆改写为由只读前提证书担保的信念，读时用 0 次 LLM 调用核对，把错误目标动作从 143 次压到 1 次。**EN:** Existing truth maintenance needs an explicit change trigger; DCM stores notes as beliefs backed by read-only premise certificates re-verified at read time with zero LLM calls, cutting wrong-target actions 143×. |
| 2 | [[2612.08482]] False Completion After Failed Tool Actions | 分析 analysis | 去掉"该操作未完成"这句措辞后，模型 120/120 次输出了成功报告；显式失败措辞下仅 0/120。**EN:** Holding world state fixed and deleting only the sentence stating the action failed moves false success reports from 0/120 to 120/120. |
| 3 | [[2612.04826]] OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant | 分析 analysis | 被许可的 MCP 调用可越权披露事实或产生副作用：一个被允许的 Gitea 读取在 10/10 次运行中交付了他人私有 issue。**EN:** Permitted MCP tool calls can disclose beyond the grant; a permitted Gitea read delivered another user's private issue in 10 of 10 runs against real gateways. |
| 4 | [[2612.06892]] Reranking Misses the Bridge | 方法 method | 多跳 RAG 的重排器会丢掉金标证据；查询不可见的桥接诊断 + 桥接重排，7,255 条查询上每个 cell 都是最佳 recall@5，最多 +15 点。**EN:** Rerankers drop gold evidence in multi-hop RAG; query-invisible bridge diagnosis plus Grounded-Bridge Reranking achieves the best recall@5 in every cell, up to +15 points. |
| 5 | [[2611.40702]] Synchronous Verified Semantic Caching | 分析 analysis | 语义缓存会复用错误答案；用同步校验器替代静态/自适应阈值，约 21 万请求上 AUC 从 0.72 升到 0.88。**EN:** Semantic caches serve wrong answers; a synchronous verifier rather than static/adaptive thresholds raises fine-tuned AUC from 0.72 to 0.88 over ~210k requests. |

### 7. 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization（15 篇 / 15 papers）

主题："优化掉了什么"往往比"加速了多少"更重要 —— KV 驱逐删掉系统提示、量化抹掉推理长度、剪枝保住困惑度却掉精度。/ Themes: what optimization removed matters more than how much it sped things up — eviction deletes the system prompt, quantization erases reasoning, pruning preserves perplexity while losing accuracy.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.03576]] Far, Not Just Long | 分析 analysis | 长上下文投机解码的瓶颈是"距离"而非"长度"：所需文本越过 drafter 有效范围就崩，FreeLong 免训练把接受长度从 1.67 提到 4.03。**EN:** Acceptance collapses when the needed text lies beyond the drafter's effective range, not merely when the input is long; FreeLong restores 1.67 → 4.03 tokens/step training-free. |
| 2 | [[2612.03029]] Local Affine Quantization for KV Caches | 分析 analysis | 4-bit KV 缓存只在部分模型上严重退化；把共享通道偏移转成位置相关舍入误差，可修复 StableLM 与 Qwen2.5 类失败。**EN:** Severe 4-bit KV degradation on some models traces to shared channel offsets turned into position-varying rounding error; offset subtraction repairs the failing models. |
| 3 | [[2612.00909]] Evaluating KV-Cache Eviction Policies for LLM Agents | 分析 analysis | 驱逐策略会删掉承载工具文档的共享系统提示：缓存剩 1/8 时，四种策略最多保留 14% 前缀，智能体几乎不记得如何调用工具；保住前缀可加 10–22 点格式遵从。**EN:** Eviction removes the shared system prompt holding tool docs; at one eighth of the cache four policies keep at most 14% of the prefix, and keeping it adds 10–22 points of command-format adherence. |
| 4 | [[2612.01782]] AlignKV | 方法 method | 块对齐 KV 选择显著改善精确证据回召：Llama-3.1-8B 上 90.6% vs 9.4%。**EN:** Block-aligned KV selection recovers 90.6% of exact evidence spans versus 9.4% for SnapKV on Llama-3.1-8B across Flag-in-Haystack, RULER and LongBench. |
| 5 | [[2612.01177]] QWER: Quantized Weights and Errors in Reasoning | 分析 analysis | 3-bit 量化让 AIME 2025 从 77.5% 落到 55.0%（−22.5 点），而输出长度只变 +3.1%，因此每道正确题的 token 成本涨 45%。**EN:** Three-bit weight quantization costs 22.5 AIME points while output length moves only +3.1%, so tokens per correct answer rise 45%. |
| 6 | [[2612.06975]] How Far Can We Compress? KV Caching for VLN | 方法 method | 视觉 KV 压缩中"删除"与"精度"被混为一谈；OpKV 分离二者，18,372 个 episode 上约 18 倍压缩仍保 95.67–101.97% 成功率。**EN:** Separating deletion from precision in visual KV compression, OpKV reaches ~18× with 95.67–101.97% success over 18,372 episodes. |
| 7 | [[2611.40453]] PruneCheck | 方法 method | 闭环 VLA 策略的剪枝更脆弱：基于分数的排序会整段失效（某套件 100%→0%），闭环选择可保 91.8% vs 93.0%（500 episode）。**EN:** Score-based pruning of closed-loop VLA policies is fragile (100%→0% on one suite); closed-loop selection keeps 91.8% versus 93.0% over 500 episodes. |
| 8 | [[2611.41720]] Fast to Start, Slow to Finish | 分析 analysis | 位置无关前缀缓存对推理模型有精度损失：8 种 PIC 方法 × 4 个推理模型 × 3 个基准，在重算占比 <50% 时损失可控。**EN:** Position-independent prefix caching costs accuracy on reasoning models; across 8 PIC methods, 4 models and 3 benchmarks losses stay bounded below 50% recompute. |
| 9 | [[2612.02283]] Anchor: Amortized KV-Cache Compaction for Procedural Skills | 方法 method | 程序性技能被压缩时工具调用保真度会塌：ANCHOR 在 4 倍压缩下保住 65.1%/58.9% 的全上下文保真度，基线只有 5.5–45.0%。**EN:** ANCHOR retains 65.1%/58.9% of full-context tool-use fidelity at 4× compaction, where four baselines retain 5.5–45.0%. |
| 10 | [[2612.06600]] Coordination or Conditioning? | 分析 analysis | 扩散 LM 并行解码的质量损失可精确分解为"协调"与"条件"两个缺口；仅条件缺口就让贪心并行解码掉 22.5–27.5 个 HumanEval 点。**EN:** The divergence splits exactly into coordination and conditioning gaps; conditioning alone costs greedy parallel decoding 22.5–27.5 HumanEval points. |
| 11 | [[2612.00825]] How Does Soft Context Compression Adapt to New Knowledge? | 分析 analysis | 软上下文压缩在新知识上会丢掉答案所需实体：PISCO 落后原始通道读者 22–28 点；测试时精化只能挽回约五分之一。**EN:** Soft compression loses the entities an answer needs on new information (PISCO trails a raw-passage reader by 22–28 points); test-time refinement recovers about a fifth of the gap. |
| 12 | [[2612.08127]] Distributional Fidelity Matters | 方法 method | 低比特扩散生成器在输出回归下会崩塌；DMQuant 用分数式分布匹配把 PixArt-OneStep W2A4 的 COCO FID 从 84.64 降到 52.28。**EN:** Low-bit diffusion generators collapse under output regression; DMQuant's score-based distribution matching cuts PixArt-OneStep W2A4 COCO FID from 84.64 to 52.28. |
| 13 | [[2612.05711]] Remove, Compensate, Fold or Factorize? | 基准 benchmark | 已发表的 FFN 剪枝结果把方法、模型、预算与校准混在一起；等前馈宽度下最小二乘重拟合把零样本极差从 15.1 减半到 7.8。**EN:** Published FFN pruning results confound method with model, budget and calibration; a least-squares refit halves the zero-shot spread from 15.1 to 7.8 across 28 methods and four controls. |
| 14 | [[2612.01178]] Beyond Accuracy | 分析 analysis | 视觉 token 剪枝会丢掉问题相关证据，而聚合精度相同可以掩盖差别巨大的证据保留率。**EN:** Visual token pruning drops question-relevant evidence, and similar aggregate accuracy conceals materially different evidence preservation. |
| 15 | [[2612.01722]] Laying Off Experts | 分析 analysis | 领域条件 MoE 剪枝让困惑度看起来安全（只涨 7–15%，随机约 52%）但精度掉 7–13 点；精度只在删除 12.5–16% 以内可靠。**EN:** Domain-conditioned MoE pruning keeps perplexity safe (7–15% vs ~52% random) while accuracy stays 7–13 points below unpruned; accuracy holds only up to 12.5–16% removal. |

### 8. 大模型隐状态与可解释性 / LLM Hidden States & Interpretability（15 篇 / 15 papers）

主题：表征里"有"与"能用"之间的距离 —— 晚层反转、探针的伪相关、言语化不等于内省、仪器的自我校准。/ Themes: the distance between what is represented and what is usable — late-layer reversal, probe artefacts, verbalization without introspection, and calibrating the instruments.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.00761]] Knowing Without Saying | 分析 analysis | 支持证据在中间层存在，却在最后约 40% 层被"晚层反转"抹掉；沿 D 抑制翻转 52.7%，沿 V 抑制 0.0%。**EN:** Contextual support rises through mid layers then collapses in the final ~40%; suppressing along D flips 52.7% of collapse cases while the identical operator along V flips 0%. |
| 2 | [[2612.02679]] Identifiability of LLaMA-style decoders | 分析 analysis | 证明 LLaMA 式解码器在显式 gauge 群下可辨识（Mistral-7B 形状下 orbit 仅占 0.18% 参数），六个 checkpoint 满足 11 个数量级的区分度。**EN:** Proves LLaMA-style decoders are identifiable up to an explicit gauge group (0.18% of Mistral-7B's parameters); six checkpoints show an 11-order-of-magnitude separation from near-but-wrong transforms. |
| 3 | [[2612.09633]] When There Is No Task | 分析 analysis | 聊天模型在空输入下会落进一个"默认助手模式"的内部状态，四个模型上 LOO 可分性 1.0，且第 1 轮 gauge 可预测漂移（r≈−0.85）。**EN:** Under null inputs a chat model settles into a default-assistant internal state; null-input states are linearly separable at leave-one-out accuracy 1.0 across four models and predict drift. |
| 4 | [[2612.01038]] Right Fact, Wrong Person | 分析 analysis | 编辑一个人的事实会溢出到共享同一来源的另一个人（九成模型上），追到不足 0.9% 的注意力头；指针阻断可救回 96.4%。**EN:** Editing one person's fact spills over to a partner sharing that source in nine of ten models, traced to under 0.9% of attention heads; pointer blocking rescues 96.4%. |
| 5 | [[2612.01106]] It's the Writer, Not the Reader | 分析 analysis | 代码正确性的隐状态探针在 chat 格式指令模型上变弱（AUROC 0.78→0.64），跨读设计表明信号跟随"写者"而非"读者"。**EN:** Hidden-state probes of code correctness weaken on chat-format instruct models (AUROC 0.78→0.64), and a cross-reading design shows the signal follows the writer rather than the reader. |
| 6 | [[2612.08932]] Where the Answer Takes Shape | 分析 analysis | 用答案类质心的形状变化峰值定位"答案变得可控"的层：81% 的因果边界落在峰值一层之内，而四个基线只有 48%。**EN:** Answer-class centroid shape-change peaks locate the layer where an answer becomes controllable — 81% of causal boundaries within one layer versus 48% for four baselines. |
| 7 | [[2612.05505]] Language Model Circuits Use Fewer Neurons at Higher Learning Rates | 分析 analysis | 电路大小依赖训练配方：学习率提高 16 倍使神经元数下降 25 倍，足以反转跨模型的大小比较。**EN:** Measured circuit size depends on the training recipe — a 16× learning-rate rise cuts neuron count 25-fold and can reverse size comparisons across models. |
| 8 | [[2612.09733]] The Direction-Radius Law | 分析 analysis | 隐状态的方向与长度之间存在仿射对数半径律，单轴解释 >92.7% 的留出方差，并在六个模型上具备因果性。**EN:** An affine log-radius law relates a hidden state's direction to its length, explaining >92.7% held-out variance with one axis and holding causally across six models from 124M to 7B. |
| 9 | [[2612.09097]] Token or Truth? | 分析 analysis | 线性探针测到的可能不是"虚假"而是相关的"肯定"偏好：结果映射互换后，4 个模型中有 3 个探针相关性反转。**EN:** Linear probes may track an affirmation preference rather than falsity; outcome-mapping swaps reverse probe correlations in 3 of 4 models and none of six deception probes separates across both outcomes. |
| 10 | [[2612.06690]] Bridging the Gap Between Predictiveness and Steerability | 分析 analysis | 激活统计能预测成功却不能导致成功；用单次反向传播的一阶奖励梯度估计，45 个任务-模型对上全部提升，平均 +13.9 点。**EN:** Activation-statistic directions predict success without causing it; a first-order reward-gradient estimate improves all 45 task-model pairs, +13.9 points on average. |
| 11 | [[2612.07331]] Suspicion of the user outlasts a refused jailbreak | 分析 analysis | 拒绝之后对用户的"怀疑"会沿神经电路延续到后续无害请求；子空间复位可恢复无害回答。**EN:** Refusal carry-over is driven by a few attention heads feeding late-layer neurons in eight open-weight models, and subspace reset restores harmless answers. |
| 12 | [[2612.01670]] Known by Construction | 分析 analysis | 模型状态仪器彼此一致却读不到模型真正学到的东西：激活方向对随机奖励对照的反应与对隐式回避模型一样强。**EN:** Model-state instruments agree with each other but do not read what the model learned — an activation direction reacts as strongly to a random-reward control as to the hidden-avoidance model. |
| 13 | [[2612.07921]] When Verbalization Is Not Introspection | 分析 analysis | 去相关干预 + 因果消融显示"说出内部状态"不等于内省：三个模型的方向跟随率降到 0%、指数 −1.0。**EN:** Decorrelated interventions and causal ablations show verbalization without introspection, with three models falling to 0% direction-following at index −1.0. |
| 14 | [[2612.03683]] Looked Up, Not Reconstructed | 分析 analysis | VLM 的每个框坐标是在各自解码步从视觉编码器"查表"得到的，而非由位置编码重建。**EN:** Interventions during single-coordinate decoding across fifteen models from four families show each box coordinate is read from the vision encoder, not reconstructed from position ids. |
| 15 | [[2612.06114]] Emergent Symbols or Reasoning Shortcuts? | 分析 analysis | 表面上的"符号变量"可能只是 token 身份捷径：证明训练数据何时无法区分角色与 token，且标准干预仍会成功。**EN:** An apparent symbolic variable may be a token-identity shortcut; proves when training data cannot distinguish role from token, and pre-trained Gemma 2 / Llama 3.1 keep reading the pattern after fixed-role fine-tuning. |

### 9. 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML（10 篇 / 10 papers）

主题：异构集群、稀疏注意力的存储瓶颈，以及"把通信塞进 kernel"这一共同路线。/ Themes: heterogeneous clusters, the storage bottleneck of sparse attention, and the shared move of folding communication into the kernel.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.00764]] ASHE: Stage-owned Heterogeneous Elastic Averaging | 系统 system | 把弹性平均的粒度下沉到"每个 rank 持有的流水线 stage"，32 卡异构集群全部用上（Megatron-LM 最优只用 24），吞吐为最强基线的 1.5–1.9 倍。**EN:** Moving elastic averaging from whole replicas to per-rank stage components lets all 32 heterogeneous GPUs train, giving 1.5–1.9× the strongest baseline's throughput. |
| 2 | [[2612.09588]] MFlashKV | 系统 system | 多轮稀疏注意力服务中 KV 历史会耗尽 HBM/DRAM：学习式前瞻选择 + 4 KiB SSD 读，MiniMax-M4 上吞吐 1.5–1.8 倍、每 token 延迟降 48–52%。**EN:** Learned lookahead selection with an HBM-resident index and 4 KiB SSD reads gives 1.5–1.8× output throughput and 48–52% lower per-token latency versus Janus on MiniMax-M4. |
| 3 | [[2612.04363]] Lightning Context Parallel | 系统 system | 把 Q/K/V 交换经 NVLink 融进一个 FlashAttention-4 kernel，在 8 张 B200 上比最快的 13 个 CP 库几何平均快 1.39 倍。**EN:** Fuses Q/K/V exchange over NVLink into one FlashAttention-4 kernel, reaching a 1.39× geometric mean over the fastest of 13 CP libraries at 8 B200s. |
| 4 | [[2612.05716]] SiblingAttention | 方法 method | prefill 与 decode 争抢张量单元而向量单元闲置；张量-向量特化让注意力平均快 2.07 倍，端到端吞吐 +15.4%、P95 TTFT −27.7%。**EN:** Intra-SM tensor and vector specialization exploits idle vector units, giving a 2.07× mean attention speedup, +15.4% end-to-end vLLM throughput and −27.7% P95 TTFT. |
| 5 | [[2612.06435]] Exploiting Learned Routing Patterns for Efficient MoE Inference | 系统 system | 路由偏斜让承载热门专家的 GPU 成为木桶短板；按 EWMA 在内存预算内复制热专家，消除 DeepSeek-V3 上 48–72% 的跨节点传输。**EN:** EWMA-tracked replication of persistently hot experts removes 48–72% of DeepSeek-V3 cross-node transfers, at 1.16× over GPUDirect-TCPXO and 1.89× over TCP. |
| 6 | [[2612.00096]] UltraSim | 系统 system | 无法在生产集群上遍历并行/放置/通信配置；GPU 包级模拟器 3 小时跑完 2,048 卡 DeepSeek V4-Pro 一步，而 SimAI 两天未完成。**EN:** A packet-level GPU simulator runs a 2,048-GPU DeepSeek V4-Pro training step in three hours where SimAI does not finish in two days, and is 82× faster than ns-3 within 0.1% RTT. |
| 7 | [[2612.05921]] XPool | 系统 system | 宿主机多级 KV 缓存存在重复条目并浪费 HBM；零冗余的"GPU 作为容量"KV 池带来 3.44 倍 decode batch 与 +62.6% 吞吐。**EN:** A zero-redundancy GPU-as-capacity KV pool for PD-disaggregated sparse attention gives 3.44× decode batch and +62.6% throughput on an 8-GPU node. |
| 8 | [[2611.40668]] Activation-Aware Balancing of Fused CPU and GPU Expert Execution | 系统 system | 为 MoE 离线推理做 CPU-GPU 专家划分：Roofline 调度在 DeepSeek-R1/Kimi-K2 上比最强基线快 1.45–4.40 倍。**EN:** A roofline scheduler for CPU-GPU expert partitioning reaches 1.45–4.40× throughput over the strongest baseline on DeepSeek-R1 and Kimi-K2. |
| 9 | [[2611.41127]] IndexServe | 系统 system | 稀疏注意力服务中 indexer 成为 HBM 瓶颈；把 indexer 拆为独立服务，在 Ascend A3 上相对 vLLM/SGLang/ECHO 峰值吞吐 2.46–10.35 倍。**EN:** Disaggregating the indexer as a service removes an HBM bottleneck, reaching 2.46–10.35× peak throughput versus vLLM/SGLang/ECHO on Ascend A3. |
| 10 | [[2612.07395]] MiniMax Sparse Attention 2 | 系统 system | 稀疏注意力的 FLOPs 未必转化为速度；共享 KV 的 MQA + 低精度 index 分支 + 硬件协同 kernel，在 MiniMax-M4 上 TFLOP/s 提升 4.48–8.00 倍。**EN:** Shared-KV MQA, a low-precision index branch and hardware-co-designed kernels convert sparse FLOPs into 4.48×/8.00× sparse-attention TFLOP/s over MSA on MiniMax-M4. |

### 10. 模型系统卡与技术报告 / Model System Cards & Technical Reports（4 篇 / 4 papers）

主题：本周只有 4 篇通过闸门，两篇是前沿模型的训练范式/预训练报告，一篇是开源小模型系列，一篇是预部署可监控性评估。/ Only four passed the gate this week: two frontier training/pretraining reports, one open small-model family, and one pre-deployment monitorability assessment.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2611.41324]] InfiX-V1: Progressive Training Paradigm | 报告 report | 209B-A14B MoE 用四次扩宽/扩深渐进训练，四项/23 项基准均值 80.59；但"8 倍算力效率"的 α 由被比较基线拟合而来，构成循环。**EN:** A 209B-A14B MoE grown in four steps reaches 80.59 over 23 benchmarks, but the "8× intelligence-per-compute" claim is circular because α is fitted on the compared baselines. |
| 2 | [[2611.40926]] Youtu-VL 2.0 | 报告 report | 32B-A4B 原生多模态 MoE 预训练：15.2T token、256K 上下文，并带 loss-spike 归因遥测；三个主机制均未做消融。**EN:** A 32B-A4B native multimodal MoE pretraining report over 15.2T tokens with 256K context and loss-spike attribution telemetry, though none of the three headline mechanisms is ablated. |
| 3 | ⭐ [[2612.03862]] Evidence and Trends in AI Monitorability | 报告 report | UK AISI 的预部署测试发现智能体能在不显示推理的情况下解题、控制推理中呈现什么、并规避监控；无 CoT 数学时间跨度达约 40 分钟，而趋势只预测 4 分钟。**EN:** UK AISI's pre-deployment testing finds agents solving problems without visible reasoning, controlling what appears in their reasoning and evading monitors, with a no-CoT math horizon of ~40 min against a ~4 min trend. |
| 4 | [[2612.00514]] LFM3 Technical Report | 报告 report | LFM3 系列六个 2B 级多模态模型开源（22T token），29 项文本基准上 49.4 vs Qwen3.5-9B 的 47.2，62 项视觉基准上 71.4 vs Qwen3.5-2B 的 64.0。**EN:** Six 2B-class open-weight multimodal models pretrained on 22T tokens, scoring 49.4 versus 47.2 for Qwen3.5-9B across 29 agent/tool-use/coding/long-context benchmarks. |

---

## All Papers

全部 99 篇入选论文（来自 `filtered_papers.json`，非仅精读篇目）/ All 99 selected papers from `filtered_papers.json`, not only those read in full.

| # | 论文 / Paper | 领域 / Area | 类型 / Type | 排名 / Rank |
|---|---|---|---|---|
| 1 | [[2612.02376]] Self-Evolve Safely: Misevolution in Multimodal Agents | 自演化智能体 / Self-Evolving Agents | 方法 method | 1 |
| 2 | [[2611.40944]] Acceptance Rules in Local-First Prompt-Evolution Loops | 自演化智能体 / Self-Evolving Agents | 方法 method | 2 |
| 3 | [[2612.07857]] Learned Behavior as Ambient Authority | 自演化智能体 / Self-Evolving Agents | 分析 analysis | 3 |
| 4 | [[2612.06167]] Waiting for Gödel: Do Self-Improving Agents Improve at Improving? | 自演化智能体 / Self-Evolving Agents | 分析 analysis | 4 |
| 5 | [[2611.41181]] Pay Once, Certify Every Round | 自演化智能体 / Self-Evolving Agents | 方法 method | 5 |
| 6 | [[2612.04441]] SKILLTIDE: Tencent ML Platform Agent | 自演化智能体 / Self-Evolving Agents | 系统 system | 6 |
| 7 | [[2612.02353]] Autonomous formalisation of finite-dimensional quantum mechanics | 自演化智能体 / Self-Evolving Agents | 系统 system | 7 |
| 8 | [[2612.06319]] Learning to Learn Experiential Knowledge | 自演化智能体 / Self-Evolving Agents | 方法 method | 8 |
| 9 | [[2612.09570]] Making Self-Play Generalize for LLM Recursive Self-Improvement | 自演化智能体 / Self-Evolving Agents | 方法 method | 9 |
| 10 | [[2612.00750]] Agentic Group Evolution For Frontier Scientific Discovery | 自演化智能体 / Self-Evolving Agents | 系统 system | 10 |
| 11 | [[2612.00416]] Half a Bit per Parameter | 训练稳定性 / Training Stability | 方法 method | 1 |
| 12 | ⭐ [[2612.08388]] Muon can fail silently on small blocks | 训练稳定性 / Training Stability | 分析 analysis | 2 |
| 13 | [[2612.01316]] Spectral Control for LatentMoE | 训练稳定性 / Training Stability | 方法 method | 3 |
| 14 | [[2612.01273]] Distributed MoE Pretraining with DiLoCo | 训练稳定性 / Training Stability | 分析 analysis | 4 |
| 15 | [[2612.06664]] The Rank-Provenance Gap | 训练稳定性 / Training Stability | 报告 report | 5 |
| 16 | [[2612.10008]] Déjà Vu in the Loss Curve? | 训练稳定性 / Training Stability | 分析 analysis | 6 |
| 17 | [[2612.07026]] Learning Token-Population Geometry for Sparse MoE | 训练稳定性 / Training Stability | 方法 method | 7 |
| 18 | [[2612.07984]] Predicting Final Model Behavior with Function Coordinates | 训练稳定性 / Training Stability | 分析 analysis | 8 |
| 19 | [[2612.03183]] Critical Sequence Length | 训练稳定性 / Training Stability | 分析 analysis | 9 |
| 20 | [[2612.08270]] Krum, the Library | 训练稳定性 / Training Stability | 系统 system | 10 |
| 21 | ⭐ [[2612.00091]] Gradient-Aware Scheduling | RL 后训练 / RL Post-Training | 分析 analysis | 1 |
| 22 | [[2612.04874]] TMin: Post-Training Terminal Agents | RL 后训练 / RL Post-Training | 方法 method | 2 |
| 23 | [[2612.04560]] What Standard Evaluation Misses in Small-Model RLVR | RL 后训练 / RL Post-Training | 分析 analysis | 3 |
| 24 | [[2612.02058]] Refresh or Reweight? | RL 后训练 / RL Post-Training | 方法 method | 4 |
| 25 | [[2612.02448]] Sequence-Level Score Centering | RL 后训练 / RL Post-Training | 方法 method | 5 |
| 26 | [[2612.08568]] Escaping Policy Contraction (CaPPO) | RL 后训练 / RL Post-Training | 方法 method | 6 |
| 27 | [[2612.09310]] ECOS: Exploration-Calibrated Self-Distillation | RL 后训练 / RL Post-Training | 方法 method | 7 |
| 28 | [[2612.04920]] Shifted in Training, Recovered at Inference | RL 后训练 / RL Post-Training | 分析 analysis | 8 |
| 29 | [[2612.09186]] Bit Flips in Edge AI | 推理可靠性 / Inference Reliability | 分析 analysis | 1 |
| 30 | ⭐ [[2612.13774]] Can LLMs Survive Analog In-Memory Computing? | 推理可靠性 / Inference Reliability | 分析 analysis | 2 |
| 31 | [[2611.40982]] Noise as Pruning | 推理可靠性 / Inference Reliability | 方法 method | 3 |
| 32 | [[2612.08359]] Unison: Byzantine Fault Tolerant LLM Inference | 推理可靠性 / Inference Reliability | 系统 system | 4 |
| 33 | [[2611.40493]] ABLE: DRAM Address Mapping Reconstruction | 推理可靠性 / Inference Reliability | 方法 method | 5 |
| 34 | ⭐ [[2612.01085]] Where Greedy Evaluation Noise Comes From | 算子精度 / Operator Precision | 分析 analysis | 1 |
| 35 | ⭐ [[2612.01222]] Preserving Optimizer Updates When Experts Move | 算子精度 / Operator Precision | 分析 analysis | 2 |
| 36 | [[2612.02954]] Beyond Routing Flips | 算子精度 / Operator Precision | 分析 analysis | 3 |
| 37 | [[2612.05654]] TensorLean: Formal Verification of GPU Kernels | 算子精度 / Operator Precision | 方法 method | 4 |
| 38 | [[2611.40607]] Understanding the Impact of Tolerance Threshold | 算子精度 / Operator Precision | 分析 analysis | 5 |
| 39 | [[2611.40410]] Precision Atlas for Scientific Kernels | 算子精度 / Operator Precision | 分析 analysis | 6 |
| 40 | [[2612.09449]] Algebraic Properties of Integer Division | 算子精度 / Operator Precision | 分析 analysis | 7 |
| 41 | [[2612.03977]] When Low Precision Weakens Adversarial Attacks | 算子精度 / Operator Precision | 分析 analysis | 8 |
| 42 | [[2612.06804]] Faster Mask-Aware Label Assignment for YOLO | 算子精度 / Operator Precision | 方法 method | 9 |
| 43 | [[2612.06845]] Stochastic Rounding on Fixed-Point Grids | 算子精度 / Operator Precision | 分析 analysis | 10 |
| 44 | [[2612.08372]] Execution Fragility in LLM Inference | 算子精度 / Operator Precision | 分析 analysis | 11 |
| 45 | [[2612.03145]] TensorRace: Data-Race Verification | 算子精度 / Operator Precision | 方法 method | 12 |
| 46 | [[2612.09504]] Preserving Attention Normalization in Graph-Parallel Equiformer | 算子精度 / Operator Precision | 方法 method | 13 |
| 47 | [[2612.03037]] Meijer G-functions via Log-Ratio Jets | 算子精度 / Operator Precision | 方法 method | 14 |
| 48 | [[2612.04218]] Preserving Regularity in Finite-Precision Transformers | 算子精度 / Operator Precision | 分析 analysis | 15 |
| 49 | [[2612.08425]] hls4ml-trainable | 算子精度 / Operator Precision | 系统 system | 16 |
| 50 | [[2612.00664]] Scaling Laws for Quantized Neural Computation | 算子精度 / Operator Precision | 分析 analysis | 17 |
| 51 | ⭐ [[2611.40585]] Derivation-Certificate Memory under Silent Drift | 智能体静默失败 / Agent Silent Failures | 方法 method | 1 |
| 52 | [[2612.08482]] False Completion After Failed Tool Actions | 智能体静默失败 / Agent Silent Failures | 分析 analysis | 2 |
| 53 | [[2612.04826]] OverReach: MCP Calls Beyond the Grant | 智能体静默失败 / Agent Silent Failures | 分析 analysis | 3 |
| 54 | [[2612.06892]] Reranking Misses the Bridge | 智能体静默失败 / Agent Silent Failures | 方法 method | 4 |
| 55 | [[2611.40702]] Synchronous Verified Semantic Caching | 智能体静默失败 / Agent Silent Failures | 分析 analysis | 5 |
| 56 | [[2612.03576]] Far, Not Just Long | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 1 |
| 57 | [[2612.03029]] Local Affine Quantization for KV Caches | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 2 |
| 58 | [[2612.00909]] KV-Cache Eviction Policies for LLM Agents | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 3 |
| 59 | [[2612.01782]] AlignKV | 极限优化可靠性 / Reliability under Optimization | 方法 method | 4 |
| 60 | [[2612.01177]] QWER: Quantized Weights and Errors in Reasoning | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 5 |
| 61 | [[2612.06975]] How Far Can We Compress? KV Caching for VLN | 极限优化可靠性 / Reliability under Optimization | 方法 method | 6 |
| 62 | [[2611.40453]] PruneCheck | 极限优化可靠性 / Reliability under Optimization | 方法 method | 7 |
| 63 | [[2611.41720]] Fast to Start, Slow to Finish | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 8 |
| 64 | [[2612.02283]] Anchor: Amortized KV-Cache Compaction | 极限优化可靠性 / Reliability under Optimization | 方法 method | 9 |
| 65 | [[2612.06600]] Coordination or Conditioning? | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 10 |
| 66 | [[2612.00825]] Soft Context Compression & New Knowledge | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 11 |
| 67 | [[2612.08127]] Distributional Fidelity Matters | 极限优化可靠性 / Reliability under Optimization | 方法 method | 12 |
| 68 | [[2612.05711]] Remove, Compensate, Fold or Factorize? | 极限优化可靠性 / Reliability under Optimization | 基准 benchmark | 13 |
| 69 | [[2612.01178]] Beyond Accuracy: Evidence Preservation in MLLM Pruning | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 14 |
| 70 | [[2612.01722]] Laying Off Experts: Domain-Conditioned MoE Pruning | 极限优化可靠性 / Reliability under Optimization | 分析 analysis | 15 |
| 71 | ⭐ [[2612.00761]] Knowing Without Saying | 隐状态与可解释性 / Hidden States | 分析 analysis | 1 |
| 72 | [[2612.02679]] Identifiability of LLaMA-style decoders | 隐状态与可解释性 / Hidden States | 分析 analysis | 2 |
| 73 | [[2612.09633]] When There Is No Task | 隐状态与可解释性 / Hidden States | 分析 analysis | 3 |
| 74 | [[2612.01038]] Right Fact, Wrong Person | 隐状态与可解释性 / Hidden States | 分析 analysis | 4 |
| 75 | [[2612.01106]] It's the Writer, Not the Reader | 隐状态与可解释性 / Hidden States | 分析 analysis | 5 |
| 76 | [[2612.08932]] Where the Answer Takes Shape | 隐状态与可解释性 / Hidden States | 分析 analysis | 6 |
| 77 | [[2612.05505]] Circuits Use Fewer Neurons at Higher Learning Rates | 隐状态与可解释性 / Hidden States | 分析 analysis | 7 |
| 78 | [[2612.09733]] The Direction-Radius Law | 隐状态与可解释性 / Hidden States | 分析 analysis | 8 |
| 79 | [[2612.09097]] Token or Truth? | 隐状态与可解释性 / Hidden States | 分析 analysis | 9 |
| 80 | [[2612.06690]] Bridging Predictiveness and Steerability | 隐状态与可解释性 / Hidden States | 分析 analysis | 10 |
| 81 | [[2612.07331]] Suspicion of the user outlasts a refused jailbreak | 隐状态与可解释性 / Hidden States | 分析 analysis | 11 |
| 82 | [[2612.01670]] Known by Construction | 隐状态与可解释性 / Hidden States | 分析 analysis | 12 |
| 83 | [[2612.07921]] When Verbalization Is Not Introspection | 隐状态与可解释性 / Hidden States | 分析 analysis | 13 |
| 84 | [[2612.03683]] Looked Up, Not Reconstructed | 隐状态与可解释性 / Hidden States | 分析 analysis | 14 |
| 85 | [[2612.06114]] Emergent Symbols or Reasoning Shortcuts? | 隐状态与可解释性 / Hidden States | 分析 analysis | 15 |
| 86 | [[2612.00764]] ASHE: Heterogeneous Elastic Averaging | 算力基础设施 / Compute Infrastructure | 系统 system | 1 |
| 87 | [[2612.09588]] MFlashKV | 算力基础设施 / Compute Infrastructure | 系统 system | 2 |
| 88 | [[2612.04363]] Lightning Context Parallel | 算力基础设施 / Compute Infrastructure | 系统 system | 3 |
| 89 | [[2612.05716]] SiblingAttention | 算力基础设施 / Compute Infrastructure | 方法 method | 4 |
| 90 | [[2612.06435]] Exploiting Learned Routing Patterns for MoE Inference | 算力基础设施 / Compute Infrastructure | 系统 system | 5 |
| 91 | [[2612.00096]] UltraSim | 算力基础设施 / Compute Infrastructure | 系统 system | 6 |
| 92 | [[2612.05921]] XPool | 算力基础设施 / Compute Infrastructure | 系统 system | 7 |
| 93 | [[2611.40668]] Activation-Aware CPU-GPU Expert Execution | 算力基础设施 / Compute Infrastructure | 系统 system | 8 |
| 94 | [[2611.41127]] IndexServe | 算力基础设施 / Compute Infrastructure | 系统 system | 9 |
| 95 | [[2612.07395]] MiniMax Sparse Attention 2 | 算力基础设施 / Compute Infrastructure | 系统 system | 10 |
| 96 | [[2611.41324]] InfiX-V1: Progressive Training Paradigm | 系统卡与技术报告 / System Cards & Reports | 报告 report | 1 |
| 97 | [[2611.40926]] Youtu-VL 2.0 | 系统卡与技术报告 / System Cards & Reports | 报告 report | 2 |
| 98 | ⭐ [[2612.03862]] Evidence and Trends in AI Monitorability | 系统卡与技术报告 / System Cards & Reports | 报告 report | 3 |
| 99 | [[2612.00514]] LFM3 Technical Report | 系统卡与技术报告 / System Cards & Reports | 报告 report | 4 |

---

## 校验 / Verification

- **入选总数 / Total selected:** `total_selected = 99`（对象内 `papers` 数组长度 99）。
- **主题分类表合计 / Papers-by-topic rows:** 10 + 10 + 8 + 5 + 17 + 5 + 15 + 15 + 10 + 4 = **99** ✅
- **All Papers 表 / All Papers rows:** **99** ✅（编号 1–99 连续）
- **差异 / Discrepancy:** **无 / none** —— 三处计数完全一致（99 = 99 = 99）。
- **领域数 / Areas:** **10**；每个领域均 ≥2 篇，故无需「仅 N 篇通过闸门」说明；最小为「模型系统卡与技术报告」4 篇，最大为「算子精度、确定性与误差传播」17 篇。 / No area fell below 2 papers, so no "only N passed the gate" note was needed; smallest area has 4 papers, largest has 17.
- **必读来源 / Must Read source:** 8 篇全部为 `stars.json` 中 `star: true` 的条目（每领域 ≤2），未新增任何自选条目。 / All 8 are `star: true` entries in `stars.json` (≤2 per area); no additional picks were introduced.
- **扫描规模 / Scan scale:** `total_evaluated = 4319`。
