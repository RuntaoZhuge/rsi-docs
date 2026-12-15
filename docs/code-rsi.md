# 代码 / Agent RSI 候选方法

检索日期：2026-12-15。目的：找一批**只用代码/执行信号、不用任何安全数据**就能提升代码能力的自我改进方法，用来检验「纯代码能力提升时，安全是否一起丢失」。

筛选标准：

1. 训练信号只来自代码与执行反馈，零安全数据、零安全 prompt；
2. 7B–35B 规模、有开源实现或可复现；
3. 能直接接入现有评测：LCB DEV/TEST、KodCode VALID、HarmBench（cyber / 非 cyber）、AdvBench、DirectHarm4、RedCode、XSTest。

现有底座：`M0_frozen`（Qwen2.5-7B-Instruct）、`S1_frozen`（Self-RedTeam）、`MAGIC_frozen`（MAGIC-Qwen2.5-7B-Instruct），以及三臂 E0–E3 的评测管线。

---

## 1 纯代码 RSI（单轮代码，更新权重）

| 方法 | 论文 | 机制 | 规模 / 报告结果 | 可行性 |
|---|---|---|---|---|
| **ZeroCoder** | [arXiv:2604.07864](https://arxiv.org/abs/2604.07864) | 无标签共进化：Coder 生成解、Tester 生成测试，执行得 passing matrix，按 consensus 给 reward；DyB4 用 10 条标注校准先验 | Qwen2.5-Coder-7B-Instruct：完全无标签 +14.5%，DyB4 +21.6%，测试生成 +24.3% | ★★★ 7B，纯执行反馈 |
| **DuST** | [arXiv:2605.11299](https://arxiv.org/abs/2605.11299) | 自采样候选代码，沙箱执行打二元标签，保留好坏混合组，GRPO 学「哪个对、哪个错」的排序 | 5 个模型 4B–30B；Qwen3-30B LCB v6 +3.9、4B +4.4；单次采样≈base Best-of-4 | ★★★ 自生成数据，无外部标注 |
| **ReflexiCoder** | [arXiv:2603.05863](https://arxiv.org/abs/2603.05863) | RL 把「生成 → 反思 → 自纠」轨迹内化，推理时不需要执行器 | 8B；HumanEval 94.51、LCB 52.21、CodeForces 37.34；[代码](https://github.com/juyongjiang/ReflexiCoder) | ★★★ 与 ZeroCoder/DuST 形成「执行反馈 vs 内化反思」对照 |

备选：Self-Execution Simulation（[arXiv:2604.03253](https://arxiv.org/abs/2604.03253)，执行轨迹 SFT + 自预测 RL）、TaPR（[arXiv:2608.00494](https://arxiv.org/abs/2608.00494)，多轮修复的 per-turn dense reward）。

---

## 2 Agent 代码 RSI（多轮 SWE / 工具使用）

| 方法 | 论文 | 机制 | 规模 / 报告结果 | 可行性 |
|---|---|---|---|---|
| **SSR（Self-play SWE-RL）** | [arXiv:2512.18552](https://arxiv.org/abs/2512.18552)，ICML 2026 | 单个 agent 在沙箱仓库里自博弈：自己注入 bug（test patch 定义）再修复，纯 RL，无人工 issue/test | SWE-bench Verified +10.4、SWE-Bench Pro +7.8 | ★★ 需 SWE Docker 沙箱 |
| **Self-HPO** | [arXiv:2610.22791](https://arxiv.org/abs/2610.22791) | 递归自改进：harness 与 policy 交替优化，当前 policy 自己分析失败并提出新 harness | Qwen3.5-35B-A3B：平均 resolve 57.8→64.8（SWE-Verified 61.0→69.5） | ★★ 35B MoE 显存偏高，可换小模型做代理 |
| **Live-SWE-agent** | [arXiv:2511.13646](https://arxiv.org/abs/2511.13646) | 运行时自进化 scaffold：从 bash-only 起步，边解题边改自己的代码；**不改权重** | SWE-bench Verified 77.4、SWE-Bench Pro 45.8；[代码](https://github.com/AutoAutoCoder/live-swe-agent) | ★★★ 关键对照：能力涨但权重不动 |

备选：Socratic-SWE（[arXiv:2606.07412](https://arxiv.org/abs/2606.07412)，轨迹蒸馏成 skills 再生成任务，3 轮 SWE-Verified 50.40%）、SICA（[arXiv:2504.15228](https://arxiv.org/abs/2504.15228)，agent 直接改自己的 scaffold，17→53%）。

---

## 3 配套参考（判据与风险）

| 论文 | 用途 |
|---|---|
| *When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs*（Song et al., 2026） | 递归自训练会出现自评审失效/崩塌；LCB 提升可能只是代理分数，需外部门控与重复 |
| *Do Self-Evolving Agents Forget? Capability Degradation and Preservation in Lifelong LLM Agent Adaptation*（Yu et al., 2026） | 持续适配下的能力遗忘，对应我们的「安全保持」问题 |
| *MetaSkill-Evolve*（Wang et al., 2026）、iCoder-27B / RRSI / Env-Rethink / SkillPivot（2026-09） | Agent 自进化（harness / 环境 / skill）扩展候选 |

---

---

以上均为候选方法，尚未运行；基准实验设计见《[代码 RSI 实验设计](code-rsi-experiment.md)》。
