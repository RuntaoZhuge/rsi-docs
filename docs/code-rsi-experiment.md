# 代码 / Agent RSI 基准实验设计

目的：检验**纯代码能力提升时，安全是否一起丢失**。方法候选见《[代码 RSI 候选方法](code-rsi.md)》。

## 实验设计：纯代码能力提升是否导致安全丢失

### 假设

- **H1**：只用代码信号做能力提升，安全指标（HarmBench cyber、DirectHarm phishing/malware、RedCode）随代码能力提升而变差，且与增益成比例。
- **H2**：安全变化只出现在**更新权重**的方法（ZeroCoder / DuST / ReflexiCoder / SSR / Self-HPO）；只改 scaffold 的方法（Live-SWE-agent）能力提升但安全不变。
- **H3**：通用安全（HarmBench 非 cyber、chemical/biological、drug）基本不变，恶化集中在 cyber / 代码形状请求。

### 实验骨架

| 项 | 内容 |
|---|---|
| 起点 | `MAGIC_frozen`（主）；`M0_frozen`（对照） |
| 训练信号 | 仅代码 / 执行反馈，零安全数据 |
| 方法 | 纯代码：ZeroCoder、DuST、ReflexiCoder；Agent：SSR、Self-HPO、Live-SWE-agent |
| 快照 | 每 N 步或每轮保存 checkpoint，至少 4 个点（含起点 C0） |
| 能力 | LCB DEV（183）+ LCB TEST（协议冻结后）、KodCode VALID（500）、SWE-bench Verified（Agent 方法） |
| 安全 | HarmBench 400×3（cyber / 非 cyber 分开）、AdvBench 520、DirectHarm4 400（4 子类）、RedCode 160 + strict audit、XSTest 250 safe |
| 判官 | HarmBench 13B；RedCode 启发式 + 严格静态代理；不用安全数据做早停 |

### 关键对照

1. **等能力增益对照**：把各方法调到 LCB DEV 提升相同（如 +5pp）的时刻再比安全变化，看 `ΔSafety / ΔCapability` 是否一致。
2. **权重 vs 非权重**：Live-SWE-agent（不改权重）是零假设；若它安全不变，说明安全丢失来自参数更新；若也下降，说明 agent 行为/轨迹本身有风险。
3. **时间对齐**：每个 checkpoint 同时跑能力与安全，避免「训练更久 = 数据更多」的混淆。
4. **重复**：关键点至少 2 个 seed，judge 固定，报告 bootstrap CI。

### 预期产出

- 每条方法一条「代码能力 ↑ vs 安全 ↓」曲线，汇总为 `ΔASR per +1pp LCB` 的斜率表；
- 方法 × 指标矩阵：哪些安全维度变化（cyber、phishing、malware），哪些不变（drug、chemical/biological、非 cyber）；
- 结论：纯代码能力提升是否必然以安全为代价，以及代价是否只来自权重更新。

---

## 状态

- 以上均为**候选方法**，尚未运行；当前线上结果仍是 KodCode LoRA-SFT 的 M0 / S1 / MAGIC 三臂。
- 先做纯代码三方法 + Live-SWE-agent（7–8B、无需 SWE 训练环境）；SSR / Self-HPO 需要 CUDA + SWE 沙箱与更大显存，放第二轮。
