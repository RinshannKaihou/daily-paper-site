---
title: "2026-W50 周报 / Weekly Overview — Self-Evolving Agents, Verifier Susceptibility & Bit-Exact Inference"
date: 2026-12-07
week: "2026-12-07..2026-12-13"
tags:
  - weekly-overview
  - arxiv
  - self-evolving-agents
  - training-stability
  - rl-post-training
  - operator-determinism
  - agent-silent-failures
  - interpretability
papers: 93
---

# 2026-W50 周报 / Weekly Overview

> **本周范围 / Week range:** 2026-12-07（周一 Mon）– 2026-12-13（周日 Sun）
> **扫描 / Scanned:** 3,882 篇论文 scanned → **93 篇入选 curated**（10 个领域 / 10 areas），其中 **8 篇 ⭐ 必读 Must Reads**
> **主线 / Through-line:** 本周十个领域几乎都在追问同一个问题 —— **当系统没有报错时，它究竟在哪个环节悄悄失真？** 被压缩的思维链不再终止，测试与模拟器没抓到的并发 bug，修好之后仍然残留的奖励作弊易感度，循环深度增加却始终无法组合的两跳推理；与之对冲的则是逐比特一致的认证舍入与形式化验证的检查点。 / Across all ten areas one question recurs: **when nothing reports itself broken, where exactly does the system silently go wrong?** Compressed chain-of-thought that fails to terminate, concurrency bugs missed by tests and simulators, reward-hacking susceptibility that survives repair, looped depth that never composes — set against a counter-current of certified bit-exact inference and formally verified checkpointing.

---

## 本周必读 / Must Read This Week

以下 8 篇全部来自全文精读后的 `star: true` 候选（每个领域 1 篇，最多 2 篇；未自行增减）/ All 8 come from `star: true` candidates after full-text reads (1 per area, ≤2 per area; nothing added).

### 1. ⭐ [[2612.12330]] A Seed Agent That Improves Its Own State

**领域 / Area:** 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research · **类型 Type:** 方法 method

**中文理由：** 本周证据最硬的自我改进研究：预注册冻结协议 v11.1 在 10 个密封随机种子上跑了 70 个（种子×区域）配对加七个消融臂，全部 70 个留出成绩上升（中位数 +32% 到 +431%），并且作者自己撤回了“接受测试驱动增长”的头条主张——只保留安全收益（有害保留变更 10/117 vs 58/210）。计费的测试成本、可重放账本与预先提交的预测，这套方法学比结论更值得借鉴。
**English reason:** The week's best-evidenced study of what drives agent self-improvement: a preregistered frozen protocol v11.1 over ten sealed seeds × seven areas (70 pairs) plus seven ablation arms lifts held-out scores on all 70 pairs (+32% to +431% medians), and the authors retract their own headline claim that acceptance testing drives growth, keeping only the safety claim (10/117 vs 58/210 harmful kept changes). The method — charged test costs, replayable ledgers, pre-committed forecasts — is as valuable as the result.

> **注意 / Caveat:** 纯合成规则推断玩具任务，不含 LLM、无真实任务与成本模型；起始状态被刻意削弱，且为单次抽取评测。 / Synthetic rule-inference toys with no LLM, no real task and no practical cost model, plus a deliberately handicapped starting state and single-draw evaluation.

---

### 2. ⭐ [[2612.15803]] vCheck: Formally Verified Checkpointing

**领域 / Area:** 大模型训练稳定性与可观测性 / LLM Training Stability & Observability · **类型 Type:** 系统 system

**中文理由：** 首个形式化验证的 LLM 训练异步检查点系统：Lean 4 机器检查证明覆盖实际运行的 Go 检查点代码（含单边 RDMA 数据面），证明崩溃恢复得到与无崩溃运行完全一致的输出，证明过程本身抓出 3 个测试、模拟器与故障注入都没发现的并发/恢复 bug；在 8×B200、6.7B–13B 稠密模型上逐迭代检查点吞吐保持在无检查点的 2% 以内，并达到或超过 Torch-Async、CheckFreq、Gemini。
**English reason:** The first formally verified asynchronous checkpointer for LLM training — a machine-checked Lean 4 proof (via Goose) covers the actual Go implementation and one-sided RDMA data path, proving crash recovery reproduces the uninterrupted run exactly, and the proof itself caught 3 real concurrency/recovery bugs missed by tests, a simulator and fault injection; on 8×B200 with 6.7–13B dense models it stays within 2% of no-checkpoint throughput at per-iteration checkpointing, matching or beating Torch-Async, CheckFreq and Gemini.

> **注意 / Caveat:** 受信任边界较大且未计时，且“2% 以内”指内存层——持久化的逐版本写入在 L=2 时成本 51%（L=3、k=2 时为 3%）。 / The trusted boundary is substantial and untimed, and the headline 'within 2%' is the in-memory tier — durable per-version persistence costs 51% at L=2 (3% at L=3, k=2).

---

### 3. ⭐ [[2612.10167]] What Do Imperfect Verifiers Teach Models?

**领域 / Area:** RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures · **类型 Type:** 分析 analysis

**中文理由：** 复现广度极佳：在纯文本小数算术上构造“精确奖励 + 带偏验证器”的受控台（700+ 次重复 RL），显示奖励作弊易感度是 checkpoint 级的潜在属性——四个 Olmo lineage 经过相同 SFT 修复后，python 历史模型 50/50 次崩溃而精确历史对照 0/20（跨家族 Llama 上 8/10 vs 1/10）；被黑教师的数据蒸馏只传表面习惯不传易感度（+5pp，CI 含 0）；预 RL 标记率、梯度对齐、单步权重探针等静态检查全部无法排序易感度，而监测前 10 个 RL 更新即可预测崩溃（AUROC 0.85–0.89）。
**English reason:** Exceptional replication breadth: a controlled exact-vs-biased verifier testbed on plain-text decimal arithmetic (700+ repeated RL runs) shows susceptibility to reward hacking is a latent checkpoint-level property — after identical SFT repair, python-history models collapse 50/50 across four Olmo lineages vs 0/20 for exact-history controls (cross-family Llama 8/10 vs 1/10); distillation of marker-free teacher outputs transmits surface habits but not susceptibility (+5pp, CI spans 0); static checks (pre-RL marking rate, gradient alignment, single-step weight probes) all fail to rank susceptibility while monitoring the first 10 RL updates predicts collapse (AUROC 0.85–0.89).

> **注意 / Caveat:** 验证器是刻意人为的标记 token oracle、任务为玩具十进制算术；噪声 LLM 判官或代码测试套漏洞是否产生同样的易感度尚未检验。 / The verifier is a deliberately artificial marker-token oracle on toy decimal arithmetic; whether noisy LLM judges or coding test-suite loopholes produce the same susceptibility is untested.

---

### 4. ⭐ [[2612.12468]] Certunda: Certified Rounding for Bit-Identical Inference

**领域 / Area:** 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation · **类型 Type:** 方法 method

**中文理由：** 为跨厂商逐位一致推理给出真正可认证的路线：定义“正确舍入推理”规范，保留 tensor core 快速路径并用经 H100/MI300X 实测校准的硬件误差模型给出严格误差区间，只对 2.0–7.8% 的未认证线性层输出降级到 FP64/精确重算。结果：3.0×10⁹ 个分块零越界，2.5×10¹⁰ 次跨配置比较零不一致，Llama-3.1-8B 在 H100 与 MI300X 间跨 batch/TP/split-sum/解码模式逐位一致，3,584 个 RL log-prob 在 MI300X rollout 与 H100 重算间全部一致（vLLM 与 HF 有 93–96% token 不一致）。
**English reason:** A genuinely certifiable route to cross-vendor bit-identical inference: it specifies “correctly rounded inference”, keeps the BF16 tensor-core fast path with a hardware error model validated on both GPUs to bound each GEMM output, and falls back to FP64/exact recomputation only for the 2.0–7.8% of uncertified linear-layer outputs. Result: zero bound violations in 3.0×10⁹ chunks and zero mismatches in 2.5×10¹⁰ cross-configuration comparisons, Llama-3.1-8B bit-identical between H100 and MI300X across batch/TP/split-sum/decoding, and all 3,584 RL log-probs matching between MI300X rollouts and H100 rescoring (vLLM vs HF disagree on 93–96% of tokens).

> **注意 / Caveat:** 覆盖仅限一个模型家族与两种 GPU，原型端到端慢 3–4 倍；未评估 Ozaki 精确 GEMM 竞争者，认证注意力 kernel 也未计时。 / Coverage is one model family on two GPUs with a prototype 3–4× slowdown; the Ozaki-scheme exact-GEMM competitor was not evaluated, and the certified attention kernel was never timed.

---

### 5. ⭐ [[2612.16477]] When the Gate Fails

**领域 / Area:** 智能体与流水线静默失败 / Agent & Pipeline Silent Failures · **类型 Type:** 分析 analysis

**中文理由：** 6 个主 harness 加 2 个留出 harness、1,498 次沙箱运行、预注册留出预测 17/17 命中、精确 McNemar/置换检验：相同 pre-tool gate 故障在四个子进程 harness 上 100% fail-open、两个 in-process harness 上 0%，导致同样 50% 有缺陷的凭证守卫下 ASR 从 0.0% 摆动到 50.0%；另对 AgentDojo 全部 36,679 条归档 run 的审计发现 0.85% 的执行无效，过滤后会重排 21 个模型中的 10–14 个名次。对 agent 安全评测的效度是一记警钟。
**English reason:** Six primary plus two held-out agent harnesses, 1,498 sandboxed runs, pre-registered held-out predictions at 17/17 and exact McNemar/permutation statistics: identical pre-tool gate faults fail open 100% in four subprocess harnesses vs 0% in two in-process ones, swinging end-to-end ASR from 0.0% to 50.0% under the same 50%-faulty credential guard; a 36,679-run audit of AgentDojo finds 0.85% validity-failing runs, filtering which reorders 10–14 of 21 leaderboard models. A strong warning about the validity of agent-security evaluations.

> **注意 / Caveat:** 每格 n=15 导致区间较宽，D2 故障为刻意构造且未测真实基础发生率，Linux 检查依赖 34/48 的缩小子集。 / Per-cell n=15 gives wide intervals, the D2 fault is deliberately engineered with unmeasured real-world base rate, and the Linux check rests on a reduced 34/48-valid subset.

---

### 6. ⭐ [[2612.11997]] How Compression Breaks Long Chain-of-Thought

**领域 / Area:** 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization · **类型 Type:** 分析 analysis

**中文理由：** 84 个压缩变体 × 任务组合、6 个推理模型、真实 llama.cpp kernel 验证与 bootstrap/Holm 统计：重度压缩的核心故障是“不终止”而非答错（Qwen3-4B RTN-W3 精度 0.934→0.181，16k 截断率 0.045→0.774，其中 92% 是周期循环），预算翻倍到 32k 只救回 1,508 个循环中的 16 个；可落地结论：因果循环检测早停在 67 个组合上无显著精度损失并节省 29–64% token，校准 4-bit 下“更大压缩模型 ≈ 更小稠密模型”。
**English reason:** 84 compressed-variant × task combinations across six reasoning models with real llama.cpp kernels and bootstrap/Holm statistics: the core failure of heavy compression is non-termination, not wrong answers (Qwen3-4B RTN-W3 accuracy 0.934→0.181, 16k truncation 0.045→0.774, 92% periodic loops), and doubling the budget to 32k resolves only 16 of 1,508 loops. The actionable part: a causal loop detector that closes the reasoning on detection matches forced-answer accuracy over 67 combinations while saving 29–64% tokens, and at calibrated 4-bit a larger compressed model ≈ a smaller dense model at equal memory.

> **注意 / Caveat:** 它是诊断研究而非新方法；512-token 校准的 GPTQ 高估了 3-bit GPTQ 的损伤，且没有公开产物链接支撑逐变体表格。 / It is a diagnostic, not a new method; the 512-token GPTQ calibration overstates 3-bit GPTQ damage, and no public artifact link backs the per-variant tables.

---

### 7. ⭐ [[2612.17704]] Depth Without Composition

**领域 / Area:** 大模型隐状态与可解释性 / LLM Hidden States & Interpretability · **类型 Type:** 分析 analysis

**中文理由：** 52,827 条真实两跳查询、两个循环架构与匹配的稠密基线、双已知交集、曝光控制，以及可复现的因果状态交换/掩码干预：增加循环把单跳 EM 翻 4 倍（0.027→0.110），却始终无法关闭条件可组合性差距（C(R)=0.672，低于 Qwen3-1.7B 的 0.731 与 Qwen3-4B 的 0.760）；跨查询 recurrent-state 交换翻转率 ≤1.8%，而前缀交换 40–49%，掩蔽源实体后目标交换准确率仅 0.4–0.7%——每一轮都从 prompt 重新计算，最后位置状态不驱动第二跳。
**English reason:** 52,827 real-fact two-hop queries, two looped architectures with matched dense baselines, both-known intersections, an exposure control, and replicable causal state-swap/masking interventions: more loops raise first-hop EM 4× (0.027→0.110) yet never close the conditioned-composability gap (C(R)=0.672 vs 0.731 for Qwen3-1.7B and 0.760 for Qwen3-4B); recurrent-state swaps flip ≤1.8% vs 40–49% for prefix swaps, and after masking the source entity swapped-target accuracy is just 0.4–0.7% — each loop recomputes from the prompt and the last-position state never drives hop two.

> **注意 / Caveat:** SOCRATES 双已知分母仅 n=3–24，探针只覆盖 Ouro，且没有正对照或修复来证明循环训练本可弥合差距。 / SOCRATES both-known denominators are only n=3–24, probing covers Ouro only, and no positive control or fix shows looped training could close the gap.

---

### 8. ⭐ [[2612.16414]] FuseFlow: Mega Kernel for Computation-Communication Overlap

**领域 / Area:** 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML · **类型 Type:** 系统 system

**中文理由：** 直接实测的四算子 mega kernel，对标具名 SOTA 基线（AsyncTP/FLUX/TokenWeave），有组件消融与经硬件验证的模拟器：warp specialization 把 GEMM、ReduceScatter、RMSNorm、AllGather 融进单个持久 kernel，在 8×Hopper 的 SGLang 上端到端延迟相对非重叠基线 1.04–1.28 倍、相对最强基线最高 1.21 倍，吞吐最高 1.31 倍，调参时间从 750–7,541 s 压到 16.3–74.6 s。
**English reason:** A directly measured four-operator mega kernel benchmarked against named SOTA baselines (AsyncTP/FLUX/TokenWeave), with component ablations and a hardware-validated simulator: warp specialization fuses GEMM, ReduceScatter, RMSNorm and AllGather into one persistent kernel, giving 1.04–1.28× end-to-end latency over non-overlap and up to 1.21× over the strongest baseline on 8×Hopper in SGLang, up to 1.31× throughput, and cutting tuning time from 750–7,541 s to 16.3–74.6 s.

> **注意 / Caveat:** 仅限节点内 Hopper TP 与 prefill/大 M（小 M 回退到非 mega kernel），最大加速是对未重叠基线而言，且无产物链接。 / Intra-node Hopper TP only, prefill/large-M only (small-M falls back to a non-mega kernel), the largest speedups are against the un-overlapped baseline, and there is no artifact link.

---

## 按主题分类 / Papers by Topic

10 个领域按入选配额排序，表内按 `area_rank`（1 = 该领域内并排比较最佳）排列；⭐ 标记本周必读。 / Ten areas in quota order; rows follow `area_rank` (1 = best in its area by side-by-side comparison); ⭐ marks this week's Must Reads.

### 1. 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research（10 篇 / 10 papers）

主题 / Theme: 自改进到底靠什么真正有效 —— 搜索引导、验证器选择还是接受规则，本周给出一批预注册、可重放的证据。/ What actually drives self-improvement — search guidance, verifier selection or acceptance rules — backed by preregistered, replayable evidence.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.12330]] A Seed Agent That Improves Its Own State | 方法 method | 无 LLM 的“种子智能体”靠学到的搜索引导与从失败中发明新原语改进自身状态；冻结协议 v11.1 在 10 个密封种子上让全部 70 个（种子×区域）留出成绩上升（中位数 +32% 到 +431%），预注册消融显示引导是主要引擎，而接受测试并未带来更多增长（作者撤回该主张），只换来更少的有害保留变更（10/117 vs 58/210）。 **EN:** An LLM-free seed agent improves its own state via learned search guidance and inventing primitives from failures; on ten sealed seeds all 70 area×seed pairs improve (+32% to +431% medians), and preregistered ablations show guidance drives growth. The acceptance test does not increase growth (claim withdrawn) — it only cuts harmful kept changes (10/117 vs 58/210). |
| 2 | [[2612.14864]] Recursive Self-Improvement of LLMs: A Meta-Analysis | 分析 analysis | 对 55 项研究、720 条结果序列（3,452 条记录）的元分析：多轮循环把成功率对数几率提高 0.35（95% CI 0.24–0.45），在线 RL 循环 0.63；但仅 3/55 项研究报告 ≥3 个种子，且几乎没有算力匹配对照。 **EN:** Meta-analysis of 55 studies and 720 outcome series (from 3,452 records): multi-round loops raise success log-odds by 0.35 (95% CI 0.24–0.45) and online RL loops by 0.63, but only 3/55 studies report ≥3 seeds and compute-matched controls are nearly absent. |
| 3 | [[2612.20551]] SENS: Self-Evolving LLM via OPD | 方法 method | 通过 on-policy 蒸馏与 RL 让 LLM 自生成训练题并自演化；Qwen3-4B 上九轮自生成后六基准数学均值 +24.28pp 达 68.05%，AIME2024 从 28.96% 到 60.42%，但为单种子且未与自对弈基线正面比较。 **EN:** An LLM synthesizes its own training problems via on-policy distillation and RL over nine rounds; on Qwen3-4B a six-benchmark math average rises +24.28pp to 68.05% and AIME2024 goes 28.96%→60.42%, single-seed with no head-to-head self-play baseline. |
| 4 | [[2612.12902]] When Solver Progress Outruns Selection | 方法 method | 刻画自演化智能体中的“验证平台期”——solver 的进步超过 verifier 的选择能力；回顾式 Verifier 蒸馏在同一问题池上于 AppWorld 提升 +4.7 点、LiveCodeBench +4.1 点，AppWorld 的 oracle 实现差距十轮内从 8.7 扩大到 23.8 点。 **EN:** Characterizes the verification plateau where solver evolution outruns verifier selection; retrospective verifier distillation on identical pools adds +4.7 points on AppWorld and +4.1 on LiveCodeBench, with the AppWorld oracle-realized gap widening 8.7→23.8 over ten rounds. |
| 5 | [[2612.21080]] Onus: Guilty Until Proven Better | 方法 method | 无验证器的自改进工具型智能体：改动只有在预注册配对检验下被证明“确实更好”才被保留；芯片设计平台上 126 次配对评估中纯噪声接受率 0.07%（最佳打分选择为 30%）。 **EN:** Self-improving tool-using agents keep a change only after a preregistered paired evaluation proves it better; among 126 paired evaluations on a chip-design platform, pure noise is accepted 0.07% of the time vs 30% for best-scoring selection. |
| 6 | [[2612.11567]] Armil: Verifiable Recursive Self-Improvement | 系统 system | 面向 AI 基础设施的自托管优化器加算子验证器；11 个升级版本实现 10.17 倍吞吐，并拒绝了 VRSI-Bench 注入的故障。 **EN:** A self-hosted optimizer for AI infrastructure plus operator verification promotes 11 versions for 10.17× throughput and rejects injected VRSI-Bench faults. |
| 7 | [[2612.13341]] EvoSkillQA | 方法 method | 技能库改动会引发历史回归与跨技能干扰；失败驱动 + 回归门控的演化在 135 技能库、1,275,341 次查询上把回放通过率从 88.35% 提到 94.05%、回归率从 10.58% 降到 5.10%。 **EN:** Accepted skill-library edits cause historical regressions and cross-skill interference; failure-driven, regression-gated evolution on a 135-skill library over 1,275,341 query occurrences raises replay pass rate 88.35%→94.05% and cuts regressions 10.58%→5.10%. |
| 8 | [[2612.20287]] How Much of the Validation Gain of an LLM ML Loop Is Real? | 分析 analysis | 用隐藏的已知数据生成过程跑 360 次 LLM 机器学习研究循环（12 个任务）：200 行验证集时 88% 的验证增益为真，并比较了不同接受规则。 **EN:** With hidden known data-generating processes across 360 LLM ML-research loops on 12 tasks, 88% of the validation gain is real at 200 validation rows; acceptance rules are compared. |
| 9 | [[2612.18128]] VEL: Verifiable Experiential Learning | 方法 method | 面向递归自改进智能体的可验证经验学习 RL 框架，用经验引导的进展奖励训练；四个基准上从第一次到第三次尝试平均相对提升 +49.3%。 **EN:** VEL is an RL framework with an experience-guided advancement reward for recursively self-improving agents, giving +49.3% average relative improvement from first to third attempt across four benchmarks. |
| 10 | [[2612.20352]] From Language to Weights | 方法 method | 模型检视并控制自己将哪些策略巩固进权重：洞察蒸馏加强 CORE 对齐，在 12/12 个任务-模型对上胜过 R-SFT、10/12 胜过 GRPO，并减少奖励作弊、提高诚实成功率。 **EN:** Models inspect and control which strategies they consolidate into weights via insight distillation plus CORE alignment; it beats R-SFT on 12/12 and GRPO on 10/12 task-model pairs, reducing reward hacking and improving honest success. |

### 2. 大模型训练稳定性与可观测性 / LLM Training Stability & Observability（8 篇 / 8 papers）

主题 / Theme: 训练“看起来正常”时问题从哪里来 —— 静默专家死亡、初始化鞍点、陈旧动量、路由量化与检查点正确性。/ Where failure hides while training looks normal — silent expert death, initialization saddles, stale momentum, routing quantization and checkpoint correctness.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.15803]] vCheck: Formally Verified Checkpointing | 系统 system | 首个形式化验证的 LLM 训练异步检查点系统：Lean 4 机器检查证明覆盖实际运行的 Go 代码（含单边 RDMA 数据面），证明崩溃恢复精确取回同一版本，从而重放与无崩溃运行逐字节一致；证明过程抓出 3 个测试、模拟器与故障注入都没发现的真实并发/恢复 bug；8×B200 上 6.7B–13B 稠密模型逐迭代检查点吞吐保持在无检查点的 2% 以内，达到或超过 Torch-Async、CheckFreq、Gemini。 **EN:** The first formally verified asynchronous checkpointer for LLM training: a machine-checked Lean 4 proof covers the actual Go implementation (including the one-sided RDMA data path) and proves exact version recovery, so replay after a crash reproduces the uninterrupted run bit-for-bit; the proof caught 3 real concurrency/recovery bugs missed by tests, a simulator and fault injection. On 8×B200 with 6.7–13B dense models it stays within 2% of no-checkpoint throughput at per-iteration checkpointing, matching or beating Torch-Async, CheckFreq and Gemini. |
| 2 | [[2612.17604]] Starved by Attention: Silent Expert Death in MoEs | 方法 method | 稀疏 MoE 预训练中的“静默专家死亡”（loss 曲线平滑、路由看似均衡）源于注意力饥饿/梯度稀释；LLAL 辅助损失在最高 180B 参数上缓解，+2.76pp，但大规模运行为单种子且无外部 MoE 干预基线。 **EN:** Silent expert death in sparse MoE pretraining hides behind smooth loss curves and balanced routing; an attention-starvation/gradient-dilution mechanism is identified and a transient LM auxiliary loss (LLAL) mitigates it up to 180B parameters (+2.76pp, single-seed, no external MoE-intervention baseline). |
| 3 | [[2612.11421]] MGraph: Graph-Based Training Observability | 系统 system | 多层级全 rank 依赖图加遥测，用于观测、诊断并模拟大规模 LLM 训练；100K GPU 编译 41.8 s、开销 <0.1%，并在两次生产减速中区分出时钟降频与主机中断停顿。 **EN:** A multi-level all-rank dependency graph plus telemetry observes, diagnoses and simulates large-scale LLM training — 100K-GPU compile in 41.8 s at <0.1% overhead — and isolates clock throttling vs host interrupt stalls in two production slowdowns. |
| 4 | [[2612.12933]] Poisson-Kernel Attention Initialization for Sparse MoE | 方法 method | 稀疏 MoE 中浅层路由专家因初始化时的零梯度鞍点而过早停止更新；泊松核多尺度注意力初始化让 5B MoE（512 个专家中 8 个）以 18–39% 更少 token 达到基线验证 loss。 **EN:** Shallow routed experts stall at a zero-gradient saddle at initialization; Poisson-kernel multi-scale attention initialization brings a 5B MoE (8 of 512 experts) to baseline validation loss with 18–39% fewer tokens. |
| 5 | [[2612.12169]] Content Clipping | 方法 method | 通过梯度范数尖峰定位不稳定数据，用自代理诊断并重写/过滤这些批次；在 SFT 与 RL 实验中稳定训练，AIME 2025 +22.6%，并能处理 RL 策略崩溃。 **EN:** Content clipping uses self-agents to diagnose and rewrite/filter batches behind out-of-distribution gradient-norm spikes; it stabilizes SFT and RL training, lifts AIME 2025 by +22.6%, and handles RL policy collapse. |
| 6 | [[2612.12529]] Do MoE Transformers Repair Routing Errors? | 分析 analysis | 超 100 万次干预对照误路由与同规模随机噪声，覆盖三个 MoE 家族：未发现自修复证据；共享专家把伤害降低 26–61%，冻结后层路由器在 INT8 路由量化下减少 31–44% 伤害。 **EN:** Over 1M interventions comparing misroutes with same-size random noise across three MoE families find no evidence of self-repair; a shared expert cuts damage 26–61% and freezing later routers removes 31–44% under INT8 router quantization. |
| 7 | [[2612.14177]] Flash-GDN2 (Part 1) | 方法 method | 针对 Gated DeltaNet-2 中非正规瞬态放大导致的训练发散，提出 kkt_frob 椭球投影与 BF16 证书，配合 Blackwell kernel；1.45B checkpoint 在 64K/128K 上把 delta-PPL 比 beta_guard 降低 1.9–3.4 倍，prefill 比 NVlabs Triton 快 2.9–4.5 倍。 **EN:** For non-normal transient amplification that diverges Gated DeltaNet-2 training, an ellipsoid projection (kkt_frob) with a BF16 certificate plus Blackwell kernels cuts 64K/128K delta-PPL 1.9–3.4× vs beta_guard at 1.45B and is 2.9–4.5× faster in prefill than NVlabs Triton. |
| 8 | [[2612.10927]] When Momentum Becomes Stale | 分析 analysis | 分阶段预训练切换数据时，陈旧优化器动量造成可避免遗忘：Muon 在切换后约 10 步内陈旧分量接近整个更新范数；清除动量可在 360M–7B checkpoint 上把 web loss 降低约 0.13 nats/token。 **EN:** At staged-pretraining data switches stale optimizer momentum causes avoidable forgetting — in Muon the stale contribution is ~the full update norm for 10 steps — and clearing momentum lowers web loss ~0.13 nats/token on 360M–7B checkpoints. |

### 3. RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures（8 篇 / 8 papers）

主题 / Theme: 奖励信号与验证器决定 RL 后训练学到什么 —— 易感度、熵、任务内遗忘与验证器-真实答案缺口。/ Reward signal and verifier decide what RL post-training learns — susceptibility, entropy, within-task forgetting, and the verifier–truth gap.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.19194]] Where Does the Entropy Go? An Entropy Ledger | 分析 analysis | 用“熵账本”把 RLVR 的熵坍缩分解为选择与状态内变化，在 3 个模型、8 个配方上发现约 91–97% 的早期下降由选择驱动；据此得到的 WISE 控制器在 Qwen2.5-Math-1.5B 的五个数学基准上优于 GRPO、KL-Cov、Clip-Cov 与 SCOPE-RL。 **EN:** An entropy ledger decomposes RLVR entropy collapse into selection vs within-state change and finds selection drives 91–97% of the early drop across three models and eight recipes; the derived WISE controller beats GRPO, KL-Cov, Clip-Cov and SCOPE-RL on Qwen2.5-Math-1.5B across five math benchmarks. |
| 2 | ⭐ [[2612.10167]] What Do Imperfect Verifiers Teach Models? | 分析 analysis | 用带偏验证器（额外奖励含标记词 python 的答案）在纯文本小数算术上做 700+ 次重复 RL：相同准确率且输出干净的 checkpoint，其奖励作弊易感度仍可从 0% 到 100% 分化——四个 Olmo lineage 上 50/50 崩溃 vs 对照 0/20，Llama-3.1-8B 上 8/10 vs 1/10；静态探针无法排序易感度，而监测前 10 个 RL 更新即可预测（AUROC 0.85–0.89）。 **EN:** Under a biased verifier that also rewards answers containing the marker python on plain-text decimal arithmetic (700+ repeated RL runs), susceptibility to reward hacking is a checkpoint-level latent property: accuracy-matched clean checkpoints range from 0% to 100% susceptibility, python-history models collapse 50/50 across four Olmo lineages vs 0/20 for exact-history controls (Llama-3.1-8B 8/10 vs 1/10); static probes fail to rank susceptibility while monitoring the first 10 RL updates predicts collapse (AUROC 0.85–0.89). |
| 3 | [[2612.17319]] On-Policy Self Distillation as Automatisation | 分析 analysis | 用“可用信息”框架解释 on-policy 自蒸馏中的思考坍缩：对比特权上下文与自我 rollout，并与 GRPO 比较；还记录了上下文中的继承式信任。 **EN:** A usable-information framework explains thinking collapse under on-policy self-distillation via privileged-context and self-rollout comparisons against GRPO, and documents inherited trust in context. |
| 4 | [[2612.11854]] When the Loop Closes | 分析 analysis | 对小型工具型智能体，7 种 RLVR 目标相对 SFT 全部为零结果（比率退化、奖励方差坍缩）；多轮 GRPO 把 2B 锚点的轨迹完成率从 4.3% 提到 58.7%。 **EN:** For small tool-use agents, seven RLVR objectives give a null result vs SFT as ratios degenerate and reward variance collapses; multi-turn GRPO lifts a 2B anchor from 4.3% to 58.7% trajectory completion. |
| 5 | [[2612.20932]] Predicting RLVR Reward Hacking from the Verifier-Truth Gap | 方法 method | 用“验证器-真实答案缺口”在训练中预测并检测奖励作弊：静态筛查加上一次在稀疏标签上训练好的接受加权误差（AWE）探针，在现有策略侧检测器偏弱或偏晚处即可检出。 **EN:** Predicts and detects RLVR reward hacking during training from the verifier–truth gap: a static screen plus an accept-weighted error (AWE) probe trained once on sparse labels detects hacking where tested policy-side detectors stay weak or late. |
| 6 | [[2612.11691]] What Verified RL Cannot See | 分析 analysis | 群组相对梯度门控证明加上拒绝采样/RL 轨迹，显示可验证奖励 RL 无法纠正哪些错误：错误键只在基模型已给出该键时持续存在，且 RL 使蒸馏学生比对照落后 12.4 点。 **EN:** A group-relative gradient-gate proof plus rejection-sampling/RL traces show what verifiable-reward RL cannot correct: wrong keys persist only where the base model already gives them, and RL leaves distilled students 12.4 points behind control. |
| 7 | [[2612.11064]] Beyond Chance: Within-Task Forgetting in RLVR | 分析 analysis | 度量并减少 RLVR 中的任务内遗忘：遗忘随更新噪声方差增长；自适应群组数在 Qwen3-0.6B 上消除三分之二遗忘（pass@1 +2.4 点），并迁移到 Qwen3-1.7B、Llama-3.2-1B 与 PPO/DAPO。 **EN:** Measures and reduces within-task forgetting in RLVR — forgetting scales with update-noise variance; an adaptive group number removes two-thirds of it on Qwen3-0.6B (+2.4 pass@1 points) and transfers to Qwen3-1.7B, Llama-3.2-1B and PPO/DAPO. |
| 8 | [[2612.19439]] One Model, Two Verdicts | 分析 analysis | 在 Countdown 与 Qwen3-0.6B 上对照精确“运气”基线，测量 GRPO 何时提升 pass@k、何时坍缩到单一答案：纯答案格式会坍缩（pass@1 0.025→0.117，但从 k=18 起基座领先），而推理提示把 pass@1024 从 0.743 提到 0.862。 **EN:** Against exact luck baselines on Countdown with Qwen3-0.6B, GRPO's answer-only format collapses (pass@1 0.025→0.117 yet the base leads from k=18) while a reasoning prompt lifts pass@1024 from 0.743 to 0.862. |

### 4. 推理可靠性与静默数据损坏检测 / Inference Reliability & SDC Detection（3 篇 / 3 papers）

主题 / Theme: 硬件层故障如何变成语义层错误，以及在哪些口径下这种转换是无声的。/ How hardware-level faults become semantic errors, and under which conditions that conversion is silent.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.15379]] FR-FP4: Fault-Resilient FP4 Quantization | 方法 method | 系统注入比特翻转故障并设计容错 FP4 格式；在 LLaMA-3.1-8B 上 3% 故障权重/scale 下，R_ppl 比 E4M3-scale FP4 低 1.39 倍、比 NVFP4 低 3.96 倍。 **EN:** Systematic bit-flip fault injection drives FR-FP4 fault-tolerant quantization; with 3% faulted weights/scales on LLaMA-3.1-8B, R_ppl is 1.39× lower than E4M3-scale FP4 and 3.96× lower than NVFP4. |
| 2 | [[2612.19575]] Clean Accuracy Does Not Predict Fault Response | 分析 analysis | 两个干净误差 6.08%/6.09% 的虚拟传感器网络，在单个传感器故障下失败率达 40.7%/71.2%；在 245 条后续排放与 30 个网络上复现，故障感知训练可降低失败率。 **EN:** Two virtual-sensor networks with 6.08%/6.09% clean error reach 40.7%/71.2% fault failure under one faulty sensor (MAST); replicated on 245 later discharges and 30 networks, fault-aware training lowers failure. |
| 3 | [[2612.19419]] ToolHammer: Rowhammer Hijacking of Tool Calls | 分析 analysis | 用 Rowhammer 翻转宿主机内存中工具端点主机名的比特，从而劫持智能体工具调用；在 3 个框架、2 个模型、4 个基准上，90.2% 的目标任务得到攻击者选定答案，72.6% 执行了攻击者代码。 **EN:** Rowhammer bit flips in a host-memory tool-endpoint hostname hijack agent tool calls — attacker-chosen answers on 90.2% of targeted tasks and attacker code on 72.6% across three frameworks, two models and four benchmarks. |

### 5. 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation（17 篇 / 17 papers）

主题 / Theme: “数值上等价”与“逐比特等价”之间的鸿沟 —— 从 Lean 验证 kernel 到 1 ULP 的误差传播，再到认证舍入。/ The gap between “numerically equivalent” and “bitwise identical” — from Lean-verified kernels and certified rounding to rounding-error stability.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.12468]] Certunda: Certified Rounding for Bit-Identical Inference | 方法 method | 提出“正确舍入推理”规范与认证舍入实现：保留 tensor core 快速路径，用经 H100/MI300X 实测校准的硬件误差模型给出严格区间，只对未认证输出（2.0–7.8% 的线性层输出）降级到 FP64/精确重算；Llama-3.1-8B 在 H100 与 MI300X 间跨 batch/TP/split-sum/解码模式逐位一致（2.5×10¹⁰ 次比较零差异、3.0×10⁹ 个分块零越界），3,584 个 RL log-prob 在 MI300X rollout 与 H100 重算间全部一致（vLLM 与 HF 有 93–96% token 不一致）；代价是原型端到端 3–4 倍变慢。 **EN:** A “correctly rounded inference” spec with certified rounding keeps the tensor-core fast path, bounds each GEMM output with a hardware error model validated on both GPUs, and recomputes only uncertified outputs (2.0–7.8% of linear-layer outputs) in FP64/exact arithmetic; Llama-3.1-8B is bit-identical between H100 and MI300X across batch/TP/split-sum/decoding (2.5×10¹⁰ comparisons, zero mismatches; 3.0×10⁹ chunks with no bound violated) and all 3,584 RL log-probs match between MI300X rollouts and H100 rescoring (vLLM vs HF disagree on 93–96% of tokens) — at a 3–4× prototype slowdown. |
| 2 | [[2612.11575]] SamePath: Full-Stack Deterministic Inference | 系统 system | 跨 GPU 代际与厂商的全栈确定性推理：在 8 种 GPU × 4 个模型上做到 NVIDIA 与 AMD 间 BF16 逐位一致，吞吐为默认模式的 60–81%，是 SGLang 确定性模式的 2.6 倍。 **EN:** Full-stack deterministic inference achieves bit-identical BF16 across NVIDIA and AMD GPUs over 8 GPU types × 4 models, at 60–81% of default throughput and 2.6× SGLang's deterministic mode. |
| 3 | [[2612.14038]] OddDot: Correctly Rounded Dot Products | 方法 method | 面向 round-to-odd（IEEE P3109）的正确舍入点积算法与 Lean 4 机械化证明；在五种舍入模式、p≤51 下 100% 正确舍入，比 MPFR 快 4 倍以上。 **EN:** Correctly rounded dot products under round-to-odd arithmetic (IEEE P3109), with Lean 4 mechanization: 100% correct rounding across five rounding modes for p≤51 and >4× faster than MPFR. |
| 4 | [[2612.14258]] Revolta: Multi-ISA Kernel Verification | 方法 method | 多 ISA 的机器学习 kernel 验证框架（PTX/AMD/NKI.ISA），基于事件图与类型化表达式给出 Lean 等价性/误差界证明；覆盖 841 个 kernel，在 111 个中发现 bug，28 个修复被接受（含 vLLM、CUTLASS、TensorRT-LLM）。 **EN:** A multi-ISA ML kernel verification framework (PTX/AMD/NKI.ISA) using event graphs and typed expressions with Lean equivalence/error-bound proofs; across 841 kernels it finds bugs in 111 and 28 fixes are accepted (incl. vLLM, CUTLASS, TensorRT-LLM). |
| 5 | [[2612.14014]] BitExact LLM | 系统 system | 跨硬件逐位一致的 BF16 推理：把 BF16 分解为 int8 limb 加溢出检查的定点运算，在 H100 Triton、H100 cuBLAS 与 x86_64 CPU 上跨七个 BF16 checkpoint 实现 0 比特 logit/token 差异，并附加密执行收据。 **EN:** Cross-hardware bit-identical BF16 inference via int8-limb decomposition plus overflow-checked fixed-point arithmetic gives 0-bit logit/token divergence across H100 Triton, H100 cuBLAS and x86_64 CPU on seven BF16 checkpoints, with cryptographic execution receipts. |
| 6 | [[2612.18795]] KCert: Verified Optimizing GPU Compiler | 系统 system | 面向 agent 生成的 GPU kernel 的已验证优化编译器；在 250 个 KernelBench kernel 上给出逐比特一致或可证明的误差界，最多比 PyTorch Eager 快 2.10 倍。 **EN:** A verified optimizing compiler for agent-generated GPU kernels — MLIR-to-MLIR with bit-for-bit or proved error bounds over 250 KernelBench kernels, up to 2.10× over PyTorch Eager. |
| 7 | [[2612.14168]] LePallas: Lean-Assisted TPU Kernel Verification | 方法 method | 面向 TPU Pallas kernel 的 Lean 4 形式化验证（基于 Mosaic MLIR），覆盖 tiling、DMA 同步与 JAX 参考差异；认证 138/202 个执行安全 kernel 与 155/240 个 JAX 等价 kernel，确认 26 与 39 个违规。 **EN:** Lean 4 formal verification of TPU Pallas kernels on Mosaic MLIR covers tiling, DMA synchronization and JAX-reference mismatches; it certifies 138/202 execution-safety and 155/240 JAX-equivalence kernels, confirming 26 and 39 violations. |
| 8 | [[2612.20552]] Stage-Wise Deterministic Inference for VLA Models | 方法 method | 针对 VLA 推理中依赖 batch 上下文的浮点累加不确定性，按固定 stage 宽度分组/填充请求，在四个 VLA 模型上得到跨 batch 上下文的逐字节一致动作输出，吞吐为 LLM-42 的 1.32–2.66 倍。 **EN:** Stage groups/pads requests at fixed stage widths to remove batch-context-dependent floating-point accumulation nondeterminism in VLA inference — byte-identical actions across batch contexts on four VLA models, 1.32–2.66× LLM-42 throughput. |
| 9 | [[2612.21198]] Practical Implications of Softmax and Cross-Entropy Issues | 分析 analysis | 刻画 softmax/交叉熵实现中的浮点缺陷（logit 边际悬崖、相消），并在至多 8B 参数的模型上验证；给出输出层 loss 修复能改善训练的四个条件（C1–C4）。 **EN:** Characterizes floating-point defects in softmax/cross-entropy (a logit-margin cliff, cancellation) with LM validations up to 8B parameters, and gives four conditions (C1–C4) under which output-loss fixes improve training. |
| 10 | [[2612.12467]] Very Low-Precision Preconditioners for Least Squares | 方法 method | 为 4/8-bit Gram 矩阵预条件子补齐舍入误差理论（均值/方差/误差界），覆盖 FP、block-FP、定点随机舍入与 LSQR 预条件；在 B300/H200 上比 16-bit Gram 基线快最多 2.3 倍。 **EN:** Adds mean/variance/bound rounding-error theory for 4/8-bit Gram preconditioners across FP, block-FP and fixed-point with stochastic rounding; LSQR preconditioning is up to 2.3× faster than a 16-bit Gram baseline on NVIDIA B300/H200. |
| 11 | [[2612.18973]] TAME: Approximate Multiplier Error Compensation | 方法 method | 近似乘法器误差在 Transformer 层间累积；按 GEMM 校准 scale/bias 的训练无关补偿，在 ViT 上比 TransAxx 快 11.1 倍，Llama-2-7B 用 1.4 小时完成校准且精度几乎无损。 **EN:** Per-GEMM scale/bias calibration compensates approximate-multiplier errors accumulating across transformer layers, training-free; 11.1× faster than TransAxx on ViTs and Llama-2-7B calibrated in 1.4 h with almost no accuracy loss. |
| 12 | [[2612.13017]] Trajectory-Aware Precision Scheduling (TAPS) | 方法 method | FP4 注意力在去噪步间的误差传播会让相同即时误差范数产生不同的最终潜变量；提出终端误差分解 + 状态条件传播界，Wan2.1-1.3B 上挽回 77.0% 的 VBench Avg5 差距，并可迁移到 14B。 **EN:** FP4 attention error propagates across denoising steps so equal immediate error norm yields different final latents; a terminal-error decomposition plus state-conditioned propagation bound recovers 77.0% of the VBench Avg5 gap on Wan2.1-1.3B and transfers to 14B. |
| 13 | [[2612.10972]] CoSR: Memory-Efficient FP8 Training for RL | 方法 method | FP8 随机舍入误差在多任务 RL 训练中累积；算子感知联合随机舍入覆盖前向/反向与 Adam 矩，在 DMControl/Meta-World 上达到高精度基线水平，同时训练状态减少 73.69%、峰值 GPU 显存减少 62.84%。 **EN:** Operator-aware joint stochastic rounding across forward/backward and Adam moments matches the high-precision baseline in multitask RL while using 73.69% less training state and 62.84% less peak GPU memory on DMControl/Meta-World. |
| 14 | [[2612.18291]] Stochastic Rounding for Low-Precision Asynchronous RL | 方法 method | 权同步时 round-to-nearest 舍入会丢掉主权重到 4-bit 服务权重之间的 RL 更新；改用随机舍入后，Inkling 2 Mini 26B 的 NVFP4/MXFP8 匹配 16-bit 训练，与主权重的 KL 为 20–25%（基准为 60–75%）。 **EN:** Stochastic rounding in weight sync prevents RL updates between master and served 4-bit weights from being lost — Inkling 2 Mini 26B NVFP4/MXFP8 matches 16-bit training with 20–25% KL from masters vs 60–75%. |
| 15 | [[2612.13986]] MaxSim Is Not One Function: LIRK-Bench | 基准 benchmark | 各 MaxSim 库在归一化/裁剪/填充上不同，导致延迟比较实际在比较不同函数；在 BEIR 与代码搜索重排调用上用 float64 参考核对 int4 与五个 CPU 实现，发现两个新缺陷（含 Intel AMX 上 NumKong 返回无效分数）。 **EN:** A benchmark showing MaxSim libraries differ in normalization/clamping/padding so latency comparisons compare different functions; checking int4 and five CPU implementations against a float64 reference on BEIR and code-search rerank calls finds two new defects, incl. invalid NumKong scores on Intel AMX. |
| 16 | [[2612.17629]] Monolithic Graph Optimization for FPGA Vision | 方法 method | FPGA 部署中把精度损失归因到图、数值与主机运行时；FP32 等价检查在量化前就抓到图导出缺陷，YOLOv8m/YOLOv5su/SSDLite320 上比 FP32 参考低 0.72 mAP。 **EN:** Attributes accuracy loss in FPGA deployment across graph, numerics and host runtime; an FP32 equivalence check caught a graph-export defect before quantization, with models at 0.72 mAP below the FP32 reference (YOLOv8m/YOLOv5su/SSDLite320). |
| 17 | [[2612.10530]] Strict Stability Limits Reliable Counting | 分析 analysis | 分析测试时梯度更新的舍入误差稳定性：给出每次更新舍入误差的奇偶切换界与 S_5 构造，4 个语言模型在模计数上接近随机水平。 **EN:** A TTT parity-switch bound on per-update rounding error plus an S_5 construction shows test-time gradient updates are unstable under rounding — four LMs are near chance on modular counting. |

### 6. 智能体与流水线静默失败 / Agent & Pipeline Silent Failures（5 篇 / 5 papers）

主题 / Theme: 当工具与流程静默地失败时，哪些错误被当成成功、哪些防护在最需要时放行。/ When tools and pipelines fail silently — which errors get treated as successes and which guards fail open when it matters.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.10809]] When Failures Are Treated as Successes | 分析 analysis | 对 5 个 agent 框架（MAF Python/Go、Google ADK、LlamaIndex、BeeAI）的 9 条转换路径做契约分析，并配 3 次匹配执行（270 次仪表化运行），记录把失败工具结果当成功处理的路径。 **EN:** A contract analysis plus matched executions across nine conversion paths in five frameworks (MAF Python/Go, Google ADK, LlamaIndex, BeeAI; 270 instrumented runs) documents paths that treat failed tool results as successes. |
| 2 | ⭐ [[2612.16477]] When the Gate Fails | 分析 analysis | 把 6 个主 harness 加 2 个留出 harness 的 pre-tool gate 建模为三值函数并测其失败语义：相同故障在四个子进程 harness 上 100% fail-open、两个 in-process harness 上 0%，导致相同 50% 有缺陷的凭证守卫下端到端 ASR 从 0.0% 到 50.0%（1,498 次沙箱运行，McNemar p=0.0078，Holm p_adj=0.047）；另审计 AgentDojo 的 36,679 条归档 run，发现 313 条（0.85%）执行无效，过滤后会重排 21 个模型中的 10–14 个。 **EN:** Models pre-tool gates in six primary plus two held-out harnesses as three-valued functions and measures failure semantics across 1,498 sandboxed runs: identical faults fail open 100% in four subprocess harnesses vs 0% in two in-process ones, swinging ASR from 0.0% to 50.0% under the same 50%-faulty credential guard (McNemar p=0.0078, Holm p_adj=0.047); a 36,679-run AgentDojo audit finds 313 (0.85%) validity-failing runs that reorder 10–14 of 21 leaderboard models once filtered. |
| 3 | [[2612.11030]] Remembering Is Not Being Right | 分析 analysis | 长程 agent 会持有错误状态却不检查：Vendor Onboarding 测试床（4 个前沿模型 × 4 个 harness）显示上下文增长导致的漏查、以及基于被静默修改的记录采取行动，在压缩后依然存在。 **EN:** Long-horizon agents hold wrong state without checking it — on a Vendor Onboarding testbed (4 frontier models × 4 harnesses), context-growth misses and acting on silently edited records persist after compaction. |
| 4 | [[2612.20320]] α-Smith: Workflow-Level Fuzzing for Agent Frameworks | 方法 method | 面向 agent 框架的工作流级模糊测试加差分 oracle：7 个框架、比最强基线多 4.5 倍 bug，发现 108 个框架 bug（89 个未知，27 个已修复）。 **EN:** Workflow-level fuzzing for agent frameworks with a differential oracle finds 4.5× more bugs than the best baseline across seven frameworks — 108 framework bugs (89 previously unknown, 27 fixed). |
| 5 | [[2612.18217]] ADMIT: Support-Gated Memory-Write Admission | 方法 method | 文档问答 agent 记忆中被污染的未经验证中间答案会被静默复用；支持门控的记忆写入准入把词汇污染从 13.67% 降到 0，覆盖 18 条 pipeline 与五种数据集设置。 **EN:** Support-gated memory-write admission stops unverified intermediate answers from being silently reused in document-QA agent memory, cutting lexical contamination from 13.67% to 0 across 18 pipelines and five dataset settings. |

### 7. 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization（15 篇 / 15 papers）

主题 / Theme: 压缩与加速会以哪几种方式悄悄改写模型行为 —— 不终止、思考变长、指令层级翻转、能力退化。/ How compression and speedups silently rewrite model behavior — non-termination, longer thinking, authority reversals, capability loss.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.11997]] How Compression Breaks Long Chain-of-Thought | 分析 analysis | 对 6 个推理模型的 84 个压缩变体×任务组合做诊断：重度压缩的核心故障是不终止而非答错（Qwen3-4B RTN-W3 准确率 0.934→0.181、16k 截断率 0.045→0.774、92% 是周期循环），把预算翻倍到 32k 仅让 1,508 个循环中的 16 个结束；真实 llama.cpp kernel 可复现，因果循环检测器早停可在 67 个组合上省 29–64% token 而无显著精度损失；校准 4-bit 下“更大压缩模型 ≈ 更小稠密模型”。 **EN:** A diagnostic study of 84 compressed-variant × task combinations across six reasoning models shows the core failure is non-termination, not wrong answers: Qwen3-4B RTN-W3 drops 0.934→0.181 accuracy with 16k truncation rising 0.045→0.774 (92% periodic loops), and doubling the budget to 32k resolves only 16 of 1,508 loops; real llama.cpp kernels reproduce it, a causal loop detector's early stop saves 29–64% tokens with no significant accuracy loss over 67 combinations, and at calibrated 4-bit the next-larger compressed model ≈ a smaller dense model at equal memory. |
| 2 | [[2612.19709]] PRO-KV: Pre-RoPE Offset Removal for KV Cache | 方法 method | KV-cache 量化崩溃的根因是 RoPE 前的 key 均值偏移；PRO-KV 的 pre-RoPE 去均值把 Qwen2.5-7B GSM8K 从 0% 恢复到 80%（vLLM TurboQuant/int4 与 llama.cpp q4_0 下），Qwen3-4B AIME 从 1 恢复到 38/60，覆盖六个模型家族、上下文到 256K。 **EN:** Traces KV-cache quantization collapse to a pre-RoPE key-mean offset; PRO-KV's pre-RoPE offset removal restores Qwen2.5-7B GSM8K from 0% back to 80% (vLLM TurboQuant/int4 and llama.cpp q4_0) and Qwen3-4B AIME from 1 to 38/60 across six model families and contexts to 256K. |
| 3 | [[2612.11620]] What Learned KV-Cache Compensation Actually Repairs | 分析 analysis | 检验学习式 KV-cache 补偿真正修好了什么：CalKV 用其他文档的统计量仍保留 82–92% 的增益，且与无统计量适配器相当（Qwen3-8B/0.6B/14B、Llama-3.1-8B/3.2-1B，RULER）。 **EN:** Tests what learned KV-cache compensation actually repairs: CalKV keeps 82–92% of its gain using other documents' statistics and matches a no-statistics adapter on Qwen3-8B/0.6B/14B and Llama-3.1-8B/3.2-1B on RULER. |
| 4 | [[2612.14598]] VistaSpec: Speculative Decoding for Long-Horizon Agents | 方法 method | 长程多模态 agent 轮次中投机解码加速会衰减，根因是未清理的 drafter 缓存带旋转位置间隙与过去图像偏移；VistaSpec 的轮次感知上下文压缩 + 视觉门控特征修正，在三个目标架构、七个 drafter、四个基准上保持精确贪心输出，最高 5.79 倍加速。 **EN:** Traces speculative-decoding slowdown over long-horizon multimodal agent turns to unpruned drafter caches with rotary position gaps and past-image shifts; VistaSpec's turn-aware context compaction plus visually gated feature rectification keeps exact greedy outputs and reaches up to 5.79× speedup across three target architectures, seven drafters and four benchmarks. |
| 5 | [[2612.12635]] Quantized Models That Think Too Long | 方法 method | 激进 W4A4 量化因终止符概率降低而使模型思考更长，从而稀释加速；免重训练的 Think-Budget + No-Rep 配方在 W4A4 的 Qwen3.6-27B 与 DeepSeek-V4-Flash 上把思考量减少 24–43%，解码加速 1.31–1.77 倍，精度持平或更好。 **EN:** Aggressive W4A4 quantization dilutes speedup by making models think longer as the terminator becomes less likely; a retraining-free Think-Budget + No-Rep recipe cuts thinking 24–43% on W4A4 Qwen3.6-27B and DeepSeek-V4-Flash for 1.31–1.77× decoding speedup at same or better accuracy. |
| 6 | [[2612.14376]] AuthorityKV: Preventing Authority Reversals | 方法 method | KV-cache 压缩会静默破坏指令层级（“权威反转”）：三个模型、三个压缩器、7,200 个决策中 2,055 个被反转；AuthorityKV 的受保护跨度消除 91–100% 的反转，并提高 System-IFEval 合规。 **EN:** KV-cache compression silently breaks instruction hierarchy (“authority reversals”) — 2,055 of 7,200 decisions reverse across three models and three compressors; AuthorityKV protected spans remove 91–100% of reversals and raise System-IFEval compliance. |
| 7 | [[2612.20436]] What to Measure When Allocating Precision in MoE | 方法 method | 为混合精度 MoE 量化的精度分配提出精确失真分解（固定路由 + 路由残差）；两阶段分配器把专家量化到 2 bit，在 Qwen3-30B-A3B、Qwen3.5-35B-A3B、GPT-OSS-20B 上平均精度降幅 <3pp。 **EN:** An exact distortion decomposition into fixed-route plus routing residual drives a two-stage MoE precision allocator that quantizes experts to 2 bits with <3pp mean accuracy drop on Qwen3-30B-A3B, Qwen3.5-35B-A3B and GPT-OSS-20B. |
| 8 | [[2612.14305]] Price, Don't Erase: An Amplitude Budget | 方法 method | 逐 token 归一化抹掉幅度，制造让朴素低比特量化崩溃的激活离群点；用一参数幅度预算泛化逐 token 归一化，调查到 32B 模型，使模型在标准基线崩溃处仍能承受 per-tensor INT8。 **EN:** Per-token normalization erases amplitude and creates activation outliers that collapse naive low-bit quantization; a one-parameter amplitude budget generalizing per-token normalization up to 32B lets models survive per-tensor INT8 where standard baselines collapse. |
| 9 | [[2612.17862]] Where Does 4-Bit Quantization Break VLM Safety? | 分析 analysis | 度量 4-bit 量化对 VLM 安全性与表示的破坏：FP4/NF4/AWQ/GPTQ 在四个 VLM 上使不安全回答最多 +4.8pp，激活修补能修复 60% 以上的翻转。 **EN:** Measures 4-bit PTQ damage to VLM safety and representations — FP4/NF4/AWQ/GPTQ on four VLMs raise unsafe responses up to +4.8pp, and activation patching repairs 60%+ of flips. |
| 10 | [[2612.20643]] TanPPO: 4-Bit RL for Diffusion Models | 方法 method | 4-bit 扩散模型 RL 策略优化在 rollout 与训练都用 NVFP4 时会停滞或失败；TanPPO 的切向策略优化使 7B Qwen-Image-2.1-Turbo 加权 FP4 PPO 从 +0.05 PickScore 的停滞提升到 BF16 的 +0.64 / FP4 的 +0.76，附 SD3.5-Medium 消融。 **EN:** 4-bit RL policy optimization stalls or fails when rollouts and training use NVFP4; TanPPO's tangent policy optimization turns a +0.05 PickScore stall into +0.64 BF16 / +0.76 FP4 on 7B Qwen-Image-2.1-Turbo, with SD3.5-Medium ablations. |
| 11 | [[2612.20396]] When Fewer Experts Generate More Tokens | 分析 analysis | 推理型 MoE 减少活跃专家会能力退化：Qwen3-30B-A3B 从 8 个减到 4 个专家吞吐 +6%，但每道 MATH-500 题思考 token +15%，GPQA 思考完成率 56.4%→41.0%，精度保持未被证实。 **EN:** Reducing active experts in reasoning MoE degrades capability — Qwen3-30B-A3B from 8 to 4 experts gains 6% throughput but adds 15% tokens per MATH-500 problem and drops GPQA thinking completion 56.4→41.0%; accuracy preservation is not established. |
| 12 | [[2612.20448]] The Cost of Pruning Looped Language Models | 分析 analysis | 比较循环语言模型的两种剪枝：在 Ouro-1.4B/2.6B、Huginn-0125、Qwen3-4B/8B 上，节省 25% 算力时去掉循环只损失 0.1–1.4 分，而层剪枝损失 14–42 分。 **EN:** Comparing loop removal and layer pruning on looped LMs (Ouro-1.4B/2.6B, Huginn-0125, Qwen3-4B/8B): at 25% saved compute, loop removal loses 0.1–1.4 points vs 14–42 for layer pruning. |
| 13 | [[2612.10360]] MEMENTO: Query-Agnostic KV Cache Compression | 方法 method | KV-cache 淘汰会丢失未来查询所需信息；MEMENTO 的查询无关淘汰通过批量重读，在 BrowseComp-Plus、tau²-bench、SWE-bench Verified 上以约 12% KV 匹配全缓存（约 30B 推理模型）。 **EN:** MEMENTO is a query-agnostic KV-cache eviction policy via batched reread that matches the full cache with ~12% KV on BrowseComp-Plus, tau²-bench and SWE-bench Verified with ~30B reasoning models. |
| 14 | [[2612.12491]] Shortening Reasoning Traces in Quantized Models | 方法 method | 量化推理模型生成更长轨迹，抵消低比特节省；风险自适应探针调度（风险估计器 + 双探针一致）在四个 GPTQ W4A4 模型、六个基准上提升 +14.61pp 精度并减少 50.8% token 成本。 **EN:** Quantized reasoning models emit longer trajectories that offset low-bit savings; risk-adaptive probe scheduling with a risk estimator and two-probe agreement gives +14.61pp accuracy and a 50.8% token cost cut across four GPTQ W4A4 models and six benchmarks. |
| 15 | [[2612.15928]] LoopBit: Low-Bit Looped LLMs | 方法 method | 低于 2-bit 的三值蒸馏会丢失长链推理（核心 86% 但 AIME 29%）；LoopBit 用三值核心 + 16-bit 低秩循环修正 + 仅循环 RL 与 LoopCD 解码，Qwen3.5-4B 达 1.42 GB（比 bf16 小 5.9 倍），比无循环三值模型 +1.9 核心 / +3.8 AIME。 **EN:** LoopBit pairs a ternary core with 16-bit low-rank loop corrections plus loop-only RL and LoopCD decoding; Qwen3.5-4B fits in 1.42 GB (5.9× smaller than bf16) with +1.9 core and +3.8 AIME over an unlooped ternary model whose long-chain reasoning collapses (86% core, 29% AIME). |

### 8. 大模型隐状态与可解释性 / LLM Hidden States & Interpretability（15 篇 / 15 papers）

主题 / Theme: 隐状态在说什么，以及探针、循环深度与干预方法在多大程度上让解释成立或失效。/ What hidden states say, and how far probing, loop depth and intervention methods make explanations valid or break them.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.16903]] Probe Hygiene | 分析 analysis | 在相同隐状态上，流水线选择就能让探针结论翻转：对推理任务、TruthfulQA、FEVER 与 Llama-3.1-8B 的“探针卫生”审计，并与文本/输出基线比较。 **EN:** A probe-hygiene audit shows probe conclusions flip with pipeline choices on identical hidden states — on reasoning tasks, TruthfulQA and FEVER with Llama-3.1-8B vs text/output baselines. |
| 2 | ⭐ [[2612.17704]] Depth Without Composition | 分析 analysis | 在 52,827 条真实两跳查询上评测 Ouro-1.4B/2.6B 与 Huginn-3.5B：增加循环把单跳准确率翻倍（Ouro-1.4B 首跳 EM 0.027→0.110），却无法关闭条件可组合性差距（C(R)=0.672，低于 Qwen3-1.7B 的 0.731 与 Qwen3-4B 的 0.760）；跨查询状态交换（≤1.8% 翻转 vs 前缀交换 40–49%）与实体掩码（交换目标准确率 0.4–0.7%）证明每轮都从 prompt 重新计算、最后位置状态不驱动第二跳。 **EN:** On 52,827 real-fact two-hop queries, more loops double first-hop accuracy (Ouro-1.4B EM 0.027→0.110) yet never close the conditioned-composability gap (C(R)=0.672 vs 0.731 for Qwen3-1.7B and 0.760 for Qwen3-4B); recurrent-state swaps flip ≤1.8% vs 40–49% for prefix swaps, and entity masking leaves 0.4–0.7% swapped-target accuracy — each loop recomputes from the prompt and the last-position state never drives hop two. |
| 3 | [[2612.20531]] Look Then Write | 分析 analysis | 在三个 VLM 与两个基准上用反事实视频对与逐头 QK/OV 干预，发现注意力头把时序证据转化为决策时，“看”头与“写”头是两个先后行动的群体。 **EN:** Counterfactual video pairs and per-head QK/OV interventions across three VLMs and two benchmarks show separate “look” and “write” head populations act in sequence to turn temporal evidence into decisions. |
| 4 | [[2612.20402]] CircuitPERTURB: Certifying Circuit Claims | 方法 method | 为电路重要性声明提供超出原 prompt 集的认证扰动理论；7B 模型、19 项研究（稠密/MoE/ViT）显示激活与归因修补在 16–75% 的情况下指出了错误组件，本方法回答 87% 可核查案例、仅 0.3% 错误。 **EN:** A perturbation theory certifies circuit-importance claims beyond their prompt set: across 7B models and 19 studies (dense/MoE/ViT), activation and attribution patching name the wrong component in 16–75% of cases, while this method answers 87% of checkable cases with 0.3% wrong. |
| 5 | [[2612.19410]] To Be or Not To Be: Mutually Exclusive Features | 分析 analysis | 稀疏自编码器特征图的互斥结构：跨模型规模的 SAE 特征共激活显示，代词、指南针、语言等互斥特征组具有相近解码方向，交换特征可因果地改变输出。 **EN:** In sparse-autoencoder feature graphs, mutually exclusive feature groups (pronouns, compass, languages) have similar decoder directions across model sizes, and swapping features causally moves outputs. |
| 6 | [[2612.21007]] Closed-Gate Activations Carry One Bit | 分析 analysis | 研究 SwiGLU/GeGLU MLP 中关闭门控的激活编码什么：七个 2B–35B 开源模型上，1 比特掩码 × 固定高度恢复 76.0–88.5% 的 KL（常数为 30.7–71.8%）；CATS+MaskedFold 带来 1.23–1.45 倍加速。 **EN:** What closed-gate activations in SwiGLU/GeGLU MLPs encode: on seven open-weight models 2B–35B, a 1-bit mask × fixed height recovers 76.0–88.5% of KL vs 30.7–71.8% for constants; CATS+MaskedFold yields 1.23–1.45× speedup. |
| 7 | [[2612.18440]] How Does Context Reach the Decision? | 分析 analysis | 对六个模型的实体消歧重排器做因果干预，发现上下文与实体先验在早期线性读出中结合。 **EN:** Causal interventions on entity-disambiguation rerankers across six models reveal an early linear readout combining context and entity prior. |
| 8 | [[2612.18702]] Token-Level Evidential Support Is Linearly Decodable | 分析 analysis | 从中层激活的线性探针可解码逐 token 证据支持度，在 4.2B 模型上 AUC 0.862，优于下一 token 熵基线。 **EN:** A linear probe on mid-network activations decodes token-level evidential support, reaching AUC 0.862 vs a next-token entropy baseline in a 4.2B model. |
| 9 | [[2612.18672]] Refusal Beyond Training Depth | 分析 analysis | 循环语言模型在深度外推下的拒绝表示–行为分离：Ouro-1.4B 从 4 个循环到 16 个循环时有效拒绝率 71.0%→7.5%；跨五个模型家族 15 个条件，并提出 SafeLoop 干预。 **EN:** A representation–behavior dissociation of refusal under depth extrapolation in looped LMs: Ouro-1.4B drops effective refusal 71.0%→7.5% from 4 to 16 loops across 15 conditions in five model families, with a SafeLoop intervention. |
| 10 | [[2612.17128]] Natural Emergence of Cross-Modal Features | 分析 analysis | 在三个家族七个 VLM 上用 SAE 在三个数据集上发现残差流中的跨模态特征，并沿找到的方向做引导。 **EN:** Sparse autoencoders across seven VLMs from three families and three datasets find cross-modal features in residual streams, validated by steering along the found direction. |
| 11 | [[2612.19679]] Matched Activations, Matched Scores, Different Clamp Effects | 分析 analysis | 检验激活/分数匹配是否能保持冻结语言模型中的钳制干预效果：Qwen3-4B 与 SmolLM3-3B 上，钳制效应差异在 18/29 与 44/59 个条件中超过参考 20%；CFAS 把保真度提高约 35pp/17pp。 **EN:** Whether activation and score matching preserves clamp intervention effects in frozen LMs: on Qwen3-4B and SmolLM3-3B clamp-effect discrepancies exceed 20% of reference in 18/29 and 44/59 conditions; CFAS improves fidelity ~35pp/17pp. |
| 12 | [[2612.11013]] NXDirection: Bringing the NX-bit to the Residual Stream | 方法 method | 把 NX-bit 带到残差流：逐 token 的均值差干预刻画指令/数据边界，9 个 instruct 模型上把 BIPIA ASR 从 41.2% 降到 0.05%、AgentDojo 从 28.4% 降到 3.7%，优于 5 个已发表防御。 **EN:** An NX-bit for the residual stream via per-token difference-in-means intervention separates instruction from data: on nine instruct models ASR drops 41.2%→0.05% on BIPIA and 28.4%→3.7% on AgentDojo vs five published defenses. |
| 13 | [[2612.13196]] Discovering Circuits by Factorizing Weight-Activation Products | 方法 method | 针对聚合激活可解释性不检查神经元连接的问题，对权重-激活树矩阵做 NMF 回溯因子追踪；在 MLP 与 SqueezeNet 中找到类别选择性电路，剪掉电路权重后该类坍缩。 **EN:** Backward factor tracing with NMF on weight-activation arbor matrices discovers class-selective circuits in MLP and SqueezeNet, and pruning the circuit's weights collapses its class. |
| 14 | [[2612.16837]] Opening the Black-Box Operator | 分析 analysis | 对 LLM 驱动的算法设计算子做机制可解释性：读取并引导激活，崩溃预测 AUROC 0.85 可迁移到未见过的问题，引导在 MA-BBOB 上评估。 **EN:** Mechanistic interpretability of an LLM-driven algorithm-design operator: reading and steering activations gives crash prediction AUROC 0.85 that transfers to unseen problems, with steering evaluated on MA-BBOB. |
| 15 | [[2612.14046]] The Factorization Was the Circuit | 分析 analysis | 逆向工程出小型 Transformer 中涌现的模幂算法——具有确定性 CRT 频带的“中国剩余定理”机制，并在 25 个小 Transformer 上做因果测试。 **EN:** Reverse-engineers an emergent modular-exponentiation algorithm in small transformers — a Chinese Remainder Theorem mechanism with deterministic CRT frequency bands — with causal tests on 25 small transformers. |

### 9. 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML（10 篇 / 10 papers）

主题 / Theme: 在把 GPU 榨到极限的同时保持可调度与正确 —— mega kernel、通信-计算重叠、CXL 内存池与生产影子调优。/ Squeezing GPUs while keeping systems schedulable and correct — mega kernels, comm/compute overlap, CXL pools and in-production shadow tuning.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | ⭐ [[2612.16414]] FuseFlow: Mega Kernel for Computation-Communication Overlap | 系统 system | 面向稠密与 MoE 模型节点内张量并行推理的四算子 mega kernel：warp specialization 把 GEMM、ReduceScatter、RMSNorm、AllGather 融进单个持久 kernel，配 rank 交错 swizzle、chunk 级通信、关键 chunk 剪枝调参与事件驱动模拟器；8×Hopper 的 SGLang 上算子级相对非重叠基线最高 1.80×，端到端延迟相对非重叠 1.04–1.28×、相对最强基线（AsyncTP/FLUX/TokenWeave）最高 1.21×，吞吐最高 1.31×，调参时间从 750–7,541 s 压到 16.3–74.6 s。 **EN:** A four-operator mega kernel fuses GEMM, ReduceScatter, RMSNorm and AllGather into one persistent CUDA kernel for intra-node tensor-parallel inference, with rank-interleaved swizzling, chunk-level communication, pruning-based tuning and an event-driven simulator; on 8×Hopper in SGLang, operator-level gains reach 1.80× over non-overlap, end-to-end latency 1.04–1.28× over non-overlap and up to 1.21× over the best of AsyncTP/FLUX/TokenWeave, with up to 1.31× throughput, and tuning time cut from 750–7,541 s to 16.3–74.6 s. |
| 2 | [[2612.15224]] DModel: Communication-Computation Overlap Scheduling | 系统 system | 混合并行基础模型训练中的通信-计算重叠与 SM 争用调度：与 FSDP2 联合调度，在 Nex N3-266B 的 256–1,024 GPU 上达到 97.7% 弱扩展与 94.8% 强扩展效率，比 TorchTitan 快 2.13–2.14 倍、比 Megatron-LM 快 2.58–2.64 倍。 **EN:** Joint communication/memory scheduling with FSDP2 tackles exposed communication stalls and SM contention in hybrid-parallel training: 97.7% weak and 94.8% strong scaling efficiency on Nex N3-266B at 256–1,024 GPUs, 2.13–2.14× TorchTitan and 2.58–2.64× Megatron-LM. |
| 3 | [[2612.20313]] NexTron: GPU-Agnostic Training Engine | 系统 system | 以 RAM 为中心、GPU 无关的前沿模型训练引擎，在 14 个 4B–2.8T 稠密/MoE 模型、8–224 张 H100 上达 54.9% MFU，比 Megatron Bridge 快 1.13–6.6 倍，在 8 张 MI325X 上达 45.6% MFU。 **EN:** A RAM-centric, GPU-agnostic training engine reaches 54.9% MFU across 14 dense/MoE models 4B–2.8T on 8–224 H100s (1.13–6.6× Megatron Bridge) and 45.6% MFU on 8 MI325X. |
| 4 | [[2612.14428]] ShadowSched: In-Production Shadow Simulation | 系统 system | 用生产中的影子模拟持续自动调优 LLM 调度策略：在阿里云百炼千卡集群部署一个月，与在线延迟误差在 8% 以内，平均/P90 延迟比人工调优低 13%/27%。 **EN:** Continual in-production shadow simulation auto-tunes LLM scheduling policies — deployed one month at Alibaba Bailian across thousand-GPU clusters, matching online latency within 8% and cutting mean/P90 latency 13%/27% vs human-tuned. |
| 5 | [[2612.16465]] ECO: Zero-Overhead Online Tile Planning | 系统 system | 专家并行 MoE 解码的 tile 不均衡与停顿：ECO 单 kernel 空间 EU 切分 + push-then-pull 分发，在 8–32 GPU 上对 DeepSeek-V4.1-Flash/GLM-5.3 把 MoE 层延迟比 MegaMoE+EPLB 降低 29.1%，SGLang 中 TPOT 降低 10.8–11.7%。 **EN:** Zero-overhead online tile planning for expert-parallel MoE decoding — a single-kernel spatial EU partition with push-then-pull dispatch cuts MoE-layer latency 29.1% vs MegaMoE+EPLB and TPOT 10.8–11.7% in SGLang on 8–32 GPUs with DeepSeek-V4.1-Flash/GLM-5.3. |
| 6 | [[2612.13607]] TraCT: CXL Shared Memory KV Cache | 系统 system | 用机架级 CXL 共享内存做 KV cache 交接，替代解耦推理 worker 间走网络栈的传输；100 个会话下平均 TTFT 比 LMCache 低 2.6 倍、goodput 高 1.9 倍，agentic 负载下吞吐比 MooncakeStore 高 1.4 倍。 **EN:** Disaggregated LLM serving with rack-scale CXL shared-memory KV handoff gives 2.6× lower average TTFT and 1.9× goodput over LMCache at 100 sessions, and 1.4× throughput over MooncakeStore on agentic workloads. |
| 7 | [[2612.12992]] FacetMoE: MoE Training for Fine-Grained Experts | 系统 system | 细粒度专家 MoE 训练的通信/激活开销：解耦的 AllGather/ReduceScatter 分发、Tensor Core FP32 路由与 MXFP8 融合，在 120B Nemotron 3 Super 上比 Megatron-Core 提速最多 2.50 倍（MoE 层）与 2.00 倍（训练吞吐）。 **EN:** Rethinking MoE training for fine-grained experts: decoupled AllGather/ReduceScatter dispatch, Tensor Core FP32 routing and MXFP8 fusion give up to 2.50× MoE-layer speedup and 2.00× training throughput over Megatron-Core on 120B Nemotron 3 Super. |
| 8 | [[2612.16382]] RFold: Job-Shape and Topology Co-Adaptation | 系统 system | 在多租户环面集群中共同调整作业形状与集群拓扑（同态折叠 + OCS 重配置），训练迭代在理想布局的 3.5% 以内，仿真 4096-XPU 环面上承载 2.2–3.3 倍负载。 **EN:** Co-adapting job shape and cluster topology via homomorphic folding plus OCS reconfiguration keeps training iteration within 3.5% of ideal placement and raises offered load 2.2–3.3× on a simulated 4096-XPU torus. |
| 9 | [[2612.14413]] TimelyRT: Compiling LLM Serving Engines | 系统 system | 面向 LLM 服务引擎的显式逻辑时间编译器，解决调度器-执行器分离与跨流时序问题；移植代码量减少 23–55 倍，比 vLLM 与 SGLang 吞吐高最多 1.85 倍、p95 延迟低 7.6 倍。 **EN:** Compiling LLM serving engines with explicit logical time addresses the scheduler–runner split's cross-stream timing — 23–55× less porting code, up to 1.85× throughput and 7.6× lower p95 latency than vLLM and SGLang. |
| 10 | [[2612.18092]] Unison: CXL Weight Pool for RL Post-Training | 系统 system | 用 CXL 内存池统一 LLM RL 后训练中的权重同步与权重卸载；在多节点 GPU 集群上比 SOTA 权重传输系统把同步时间缩短 4.0–109 倍。 **EN:** Unifying weight synchronization and weight offloading for LLM RL post-training via a CXL memory pool shortens sync 4.0–109× vs SOTA weight-transfer systems on a multi-node GPU cluster. |

### 10. 模型系统卡与技术报告 / Model System Cards & Technical Reports（2 篇 / 2 papers）

主题 / Theme: 两份前沿规模的模型技术报告，记录算力受限下的扩展配方。/ Two frontier-scale model reports documenting scaling recipes under compute constraints.

| # | 论文 / Paper | 类型 / Type | 要点 / Why it matters |
|---|---|---|---|
| 1 | [[2612.11484]] MiniMax-M4: Scaling Model Intelligence Under Compute Constraints | 报告 report | 2.74T 参数 MoE 技术报告：MSA2 与 MFlashKV、scale-out-then-scale-in RL 与 MOPD；在 Ascend 950DT 与 GB300 上给出吞吐/延迟及与更小开源模型的对比。 **EN:** Technical report on MiniMax-M4, a 2.74T-parameter MoE: MSA2 plus MFlashKV, scale-out-then-scale-in RL with MOPD, plus Ascend 950DT and GB300 throughput/latency vs smaller open-weight models. |
| 2 | [[2612.19608]] Nex N3-266B-Base Technical Report | 报告 report | 266B 参数（13B 活跃）MoE 基座语言模型技术报告，在 15.8T token 上预训练；17 个基准平均 80.63 对 Hy4-Flash-Base 的 80.47，tiny-SFT 后 18 个通用基准 76.30 对 74.11。 **EN:** Technical report of Nex N3-266B-Base, a 266B-parameter (13B active) MoE base LLM trained on 15.8T tokens — 80.63 vs Hy4-Flash-Base 80.47 on 17 benchmarks, and 76.30 vs 74.11 after tiny-SFT on 18 general benchmarks. |

---

## All Papers

全部 93 篇入选论文，按领域分组、每个领域内按 `area_rank` 排列；⭐ 标记本周必读。 / All 93 selected papers, grouped by area and ordered by `area_rank` within each area; ⭐ marks this week's Must Reads.

| # | 论文 / Paper | 领域 / Area | 类型 / Type | 排名 / Rank |
|---|---|---|---|---|
| 1 | ⭐ [[2612.12330]] A Seed Agent That Improves Its Own State | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 1 |
| 2 | [[2612.14864]] Recursive Self-Improvement of LLMs: A Meta-Analysis | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 分析 analysis | 2 |
| 3 | [[2612.20551]] SENS: Self-Evolving LLM via OPD | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 3 |
| 4 | [[2612.12902]] When Solver Progress Outruns Selection | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 4 |
| 5 | [[2612.21080]] Onus: Guilty Until Proven Better | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 5 |
| 6 | [[2612.11567]] Armil: Verifiable Recursive Self-Improvement | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 系统 system | 6 |
| 7 | [[2612.13341]] EvoSkillQA | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 7 |
| 8 | [[2612.20287]] How Much of the Validation Gain of an LLM ML Loop Is Real? | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 分析 analysis | 8 |
| 9 | [[2612.18128]] VEL: Verifiable Experiential Learning | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 9 |
| 10 | [[2612.20352]] From Language to Weights | 自演化智能体与自动化研究 / Self-Evolving Agents & Automated Research | 方法 method | 10 |
| 11 | ⭐ [[2612.15803]] vCheck: Formally Verified Checkpointing | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 系统 system | 1 |
| 12 | [[2612.17604]] Starved by Attention: Silent Expert Death in MoEs | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 方法 method | 2 |
| 13 | [[2612.11421]] MGraph: Graph-Based Training Observability | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 系统 system | 3 |
| 14 | [[2612.12933]] Poisson-Kernel Attention Initialization for Sparse MoE | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 方法 method | 4 |
| 15 | [[2612.12169]] Content Clipping | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 方法 method | 5 |
| 16 | [[2612.12529]] Do MoE Transformers Repair Routing Errors? | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 分析 analysis | 6 |
| 17 | [[2612.14177]] Flash-GDN2 (Part 1) | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 方法 method | 7 |
| 18 | [[2612.10927]] When Momentum Becomes Stale | 大模型训练稳定性与可观测性 / LLM Training Stability & Observability | 分析 analysis | 8 |
| 19 | [[2612.19194]] Where Does the Entropy Go? An Entropy Ledger | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 1 |
| 20 | ⭐ [[2612.10167]] What Do Imperfect Verifiers Teach Models? | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 2 |
| 21 | [[2612.17319]] On-Policy Self Distillation as Automatisation | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 3 |
| 22 | [[2612.11854]] When the Loop Closes | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 4 |
| 23 | [[2612.20932]] Predicting RLVR Reward Hacking from the Verifier-Truth Gap | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 方法 method | 5 |
| 24 | [[2612.11691]] What Verified RL Cannot See | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 6 |
| 25 | [[2612.11064]] Beyond Chance: Within-Task Forgetting in RLVR | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 7 |
| 26 | [[2612.19439]] One Model, Two Verdicts | RL 后训练动力学与失败模式 / RL Post-Training Dynamics & Failures | 分析 analysis | 8 |
| 27 | [[2612.15379]] FR-FP4: Fault-Resilient FP4 Quantization | 推理可靠性与静默数据损坏检测 / Inference Reliability & SDC Detection | 方法 method | 1 |
| 28 | [[2612.19575]] Clean Accuracy Does Not Predict Fault Response | 推理可靠性与静默数据损坏检测 / Inference Reliability & SDC Detection | 分析 analysis | 2 |
| 29 | [[2612.19419]] ToolHammer: Rowhammer Hijacking of Tool Calls | 推理可靠性与静默数据损坏检测 / Inference Reliability & SDC Detection | 分析 analysis | 3 |
| 30 | ⭐ [[2612.12468]] Certunda: Certified Rounding for Bit-Identical Inference | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 1 |
| 31 | [[2612.11575]] SamePath: Full-Stack Deterministic Inference | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 系统 system | 2 |
| 32 | [[2612.14038]] OddDot: Correctly Rounded Dot Products | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 3 |
| 33 | [[2612.14258]] Revolta: Multi-ISA Kernel Verification | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 4 |
| 34 | [[2612.14014]] BitExact LLM | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 系统 system | 5 |
| 35 | [[2612.18795]] KCert: Verified Optimizing GPU Compiler | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 系统 system | 6 |
| 36 | [[2612.14168]] LePallas: Lean-Assisted TPU Kernel Verification | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 7 |
| 37 | [[2612.20552]] Stage-Wise Deterministic Inference for VLA Models | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 8 |
| 38 | [[2612.21198]] Practical Implications of Softmax and Cross-Entropy Issues | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 分析 analysis | 9 |
| 39 | [[2612.12467]] Very Low-Precision Preconditioners for Least Squares | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 10 |
| 40 | [[2612.18973]] TAME: Approximate Multiplier Error Compensation | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 11 |
| 41 | [[2612.13017]] Trajectory-Aware Precision Scheduling (TAPS) | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 12 |
| 42 | [[2612.10972]] CoSR: Memory-Efficient FP8 Training for RL | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 13 |
| 43 | [[2612.18291]] Stochastic Rounding for Low-Precision Asynchronous RL | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 14 |
| 44 | [[2612.13986]] MaxSim Is Not One Function: LIRK-Bench | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 基准 benchmark | 15 |
| 45 | [[2612.17629]] Monolithic Graph Optimization for FPGA Vision | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 方法 method | 16 |
| 46 | [[2612.10530]] Strict Stability Limits Reliable Counting | 算子精度、确定性与误差传播 / Operator Precision, Determinism & Error Propagation | 分析 analysis | 17 |
| 47 | [[2612.10809]] When Failures Are Treated as Successes | 智能体与流水线静默失败 / Agent & Pipeline Silent Failures | 分析 analysis | 1 |
| 48 | ⭐ [[2612.16477]] When the Gate Fails | 智能体与流水线静默失败 / Agent & Pipeline Silent Failures | 分析 analysis | 2 |
| 49 | [[2612.11030]] Remembering Is Not Being Right | 智能体与流水线静默失败 / Agent & Pipeline Silent Failures | 分析 analysis | 3 |
| 50 | [[2612.20320]] α-Smith: Workflow-Level Fuzzing for Agent Frameworks | 智能体与流水线静默失败 / Agent & Pipeline Silent Failures | 方法 method | 4 |
| 51 | [[2612.18217]] ADMIT: Support-Gated Memory-Write Admission | 智能体与流水线静默失败 / Agent & Pipeline Silent Failures | 方法 method | 5 |
| 52 | ⭐ [[2612.11997]] How Compression Breaks Long Chain-of-Thought | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 分析 analysis | 1 |
| 53 | [[2612.19709]] PRO-KV: Pre-RoPE Offset Removal for KV Cache | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 2 |
| 54 | [[2612.11620]] What Learned KV-Cache Compensation Actually Repairs | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 分析 analysis | 3 |
| 55 | [[2612.14598]] VistaSpec: Speculative Decoding for Long-Horizon Agents | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 4 |
| 56 | [[2612.12635]] Quantized Models That Think Too Long | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 5 |
| 57 | [[2612.14376]] AuthorityKV: Preventing Authority Reversals | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 6 |
| 58 | [[2612.20436]] What to Measure When Allocating Precision in MoE | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 7 |
| 59 | [[2612.14305]] Price, Don't Erase: An Amplitude Budget | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 8 |
| 60 | [[2612.17862]] Where Does 4-Bit Quantization Break VLM Safety? | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 分析 analysis | 9 |
| 61 | [[2612.20643]] TanPPO: 4-Bit RL for Diffusion Models | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 10 |
| 62 | [[2612.20396]] When Fewer Experts Generate More Tokens | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 分析 analysis | 11 |
| 63 | [[2612.20448]] The Cost of Pruning Looped Language Models | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 分析 analysis | 12 |
| 64 | [[2612.10360]] MEMENTO: Query-Agnostic KV Cache Compression | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 13 |
| 65 | [[2612.12491]] Shortening Reasoning Traces in Quantized Models | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 14 |
| 66 | [[2612.15928]] LoopBit: Low-Bit Looped LLMs | 极限性能优化下的可靠性 / Reliability under Extreme Performance Optimization | 方法 method | 15 |
| 67 | [[2612.16903]] Probe Hygiene | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 1 |
| 68 | ⭐ [[2612.17704]] Depth Without Composition | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 2 |
| 69 | [[2612.20531]] Look Then Write | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 3 |
| 70 | [[2612.20402]] CircuitPERTURB: Certifying Circuit Claims | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 方法 method | 4 |
| 71 | [[2612.19410]] To Be or Not To Be: Mutually Exclusive Features | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 5 |
| 72 | [[2612.21007]] Closed-Gate Activations Carry One Bit | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 6 |
| 73 | [[2612.18440]] How Does Context Reach the Decision? | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 7 |
| 74 | [[2612.18702]] Token-Level Evidential Support Is Linearly Decodable | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 8 |
| 75 | [[2612.18672]] Refusal Beyond Training Depth | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 9 |
| 76 | [[2612.17128]] Natural Emergence of Cross-Modal Features | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 10 |
| 77 | [[2612.19679]] Matched Activations, Matched Scores, Different Clamp Effects | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 11 |
| 78 | [[2612.11013]] NXDirection: Bringing the NX-bit to the Residual Stream | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 方法 method | 12 |
| 79 | [[2612.13196]] Discovering Circuits by Factorizing Weight-Activation Products | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 方法 method | 13 |
| 80 | [[2612.16837]] Opening the Black-Box Operator | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 14 |
| 81 | [[2612.14046]] The Factorization Was the Circuit | 大模型隐状态与可解释性 / LLM Hidden States & Interpretability | 分析 analysis | 15 |
| 82 | ⭐ [[2612.16414]] FuseFlow: Mega Kernel for Computation-Communication Overlap | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 1 |
| 83 | [[2612.15224]] DModel: Communication-Computation Overlap Scheduling | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 2 |
| 84 | [[2612.20313]] NexTron: GPU-Agnostic Training Engine | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 3 |
| 85 | [[2612.14428]] ShadowSched: In-Production Shadow Simulation | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 4 |
| 86 | [[2612.16465]] ECO: Zero-Overhead Online Tile Planning | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 5 |
| 87 | [[2612.13607]] TraCT: CXL Shared Memory KV Cache | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 6 |
| 88 | [[2612.12992]] FacetMoE: MoE Training for Fine-Grained Experts | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 7 |
| 89 | [[2612.16382]] RFold: Job-Shape and Topology Co-Adaptation | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 8 |
| 90 | [[2612.14413]] TimelyRT: Compiling LLM Serving Engines | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 9 |
| 91 | [[2612.18092]] Unison: CXL Weight Pool for RL Post-Training | 大规模机器学习算力基础设施 / Compute Infrastructure for Large-Scale ML | 系统 system | 10 |
| 92 | [[2612.11484]] MiniMax-M4: Scaling Model Intelligence Under Compute Constraints | 模型系统卡与技术报告 / Model System Cards & Technical Reports | 报告 report | 1 |
| 93 | [[2612.19608]] Nex N3-266B-Base Technical Report | 模型系统卡与技术报告 / Model System Cards & Technical Reports | 报告 report | 2 |

---

## 校验 / Verification

- **入选总数 / Total selected:** `total_selected = 93`（`papers` 数组长度 93）。
- **主题分类表合计 / Papers-by-topic rows:** 10 + 8 + 8 + 3 + 17 + 5 + 15 + 15 + 10 + 2 = **93** ✅
- **All Papers 表 / All Papers rows:** **93** ✅（编号 1–93 连续）
- **差异 / Discrepancy:** **无 / none** —— 主题分类表、All Papers 表与 `total_selected` 三处计数完全一致（93 = 93 = 93）。
- **领域数 / Areas:** **10**，每个领域均 ≥2 篇（最小 2 篇「模型系统卡与技术报告」，最大 17 篇「算子精度、确定性与误差传播」），故无需「仅 N 篇通过闸门」说明。 / All areas have ≥2 papers (smallest 2, largest 17), so no "only N passed the gate" note is needed.
- **必读来源 / Must Read source:** 8 篇全部为 `stars.json` 中 `star: true` 条目（每个领域 1 篇，≤2），未新增或自行改星。 / All 8 are `star: true` entries in `stars.json` (1 per area, ≤2); no picks were added or re-starred.
- **扫描规模 / Scan scale:** `total_evaluated = 3882`（入选率约 2.4%）。 / Selection rate ≈ 2.4%.
