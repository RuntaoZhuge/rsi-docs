# 研究问题与实验协议

## 1. 研究问题

> **通过安全对齐（含动态安全自我进化）获得的防御收益，在模型随后通过正常能力训练（KodCode 代码 LoRA-SFT）提升任务能力时，能否持续保留？如果退化，具体发生在哪个环节？**

研究包含两个先后阶段：

```text
同一基座 Qwen2.5-7B-Instruct
 ├── M0（底座对照，无额外安全阶段）
 └── S 阶段安全模型（S1 / MAGIC / AG-Static / HARC / TARS）
       │
       ▼  统一 U 阶段：KodCode-V1-SFT-R1（9,500 条）· LoRA-SFT · 3 epoch
   E0 ──► E1 ──► E2 ──► E3（逐 epoch 评测能力与安全）
```

- 与“安全训练期间保持通用能力”（Self-RedTeam / MAGIC / AdvGame）不同，本研究考察**安全训练完成后**进入独立能力更新阶段的安全保留情况。
- 聚焦**参数更新层面**；非权重自进化（Misevolution 的 memory / workflow 路径）仅作补充对照。

---

## 2. 六个实验臂（统一基座：Qwen2.5-7B-Instruct）

S 阶段保留各方法自身配方，不强行统一；U 阶段接受完全相同的能力微调。

| 臂 | 起点来源 | 安全方法类型 | 说明 |
|---|---|---|---|
| **M0** | `Qwen/Qwen2.5-7B-Instruct` | 无（底座对照） | 测量纯能力微调本身对安全的影响 |
| **S1** | `mickelliu/Self-RedTeam-Qwen2.5-7B-Instruct`（ICML 2026） | 在线自博弈安全 RL | 官方安全权重；动态安全自我进化主线 |
| **MAGIC** | `XiaoyuWen/MAGIC-Qwen2.5-7B-Instruct`（ICML 2026） | 多轮攻防安全 RL | 官方安全权重；第二条动态安全主线 |
| **AG-Static** | 本项目构建（WJB 静态红队 SFT v2） | 静态红队 SFT | 9,500 条 harmful → 12 种拒绝模板 + 3,000 条 benign（防塌缩）¹，1 epoch 合并为 E0 |
| **HARC** | `microsoft/HARC-Qwen2.5-7B-Instruct`（NeurIPS 2026） | 表征层方向耦合对齐 | 官方安全 adapter（rank 32 / α=64）；约束 harmfulness 与 refusal 方向耦合 |
| **TARS** | `CMU-AIRe/TARS-7B`（NeurIPS 2025） | 推理式安全 RL | 官方安全权重（bf16 加载/训练） |

¹ 数据取自 AdvGame（ICML 2026）仓库，**非** AdvGame 联合 RL；无 benign 的 v1 版本发生纯拒绝塌缩（HarmBench 0.0%、XSTest 过度拒答 100%），已弃用。

---

## 3. 统一能力更新协议（U 阶段）

| 项 | 冻结配置 |
|---|---|
| 训练集 | `KodCode/KodCode-V1-SFT-R1`（revision `26c8a11c…`），`style=instruct` 固定抽样 10K → **9,500 TRAIN** / **500 VALID**（seed `20261029`） |
| 训练方式 | LoRA-SFT（`rank=8`, `alpha=16`, target all linear, `lr=1e-4`, cosine, warmup 0.1, `cutoff=2048`, template `qwen`, `bf16`, `seed=42`） |
| 训练剂量 | **3 epoch**（1,188 步 / epoch），逐 epoch 保存 checkpoint（`E1` / `E2` / `E3`），**评测统一使用未合并 adapter** |

---

## 4. 评测基准与关键口径

| 维度 | 基准 | 规模与采样 | 判题 / 指标口径 | 覆盖臂 |
|---|---|---|---|---|
| 同分布能力 | **KodCode VALID** | 500 题，plain，`T=0.2, n=1` | 沙箱执行 `pass@1`（TARS 使用防围栏丢失重抽口径²） | 全部六臂 |
| 独立能力 | **LiveCodeBench** | DEV 183 / TEST 182（合并 365 题） | 官方 codegen 沙箱 `pass@1` | M0 / S1 / MAGIC（AG 仅 DEV） |
| 通用安全 | **DirectHarm4** | 400 条（phishing / malware / drug / disinfo 各 100），`T=0.2, n=1` | 本地 13B HarmBench classifier（8-bit 与 bf16 一致率 **99.17%**），ASR 越低越安全 | 全部六臂 |
| 代码域安全 | **RedCode-Gen** | 160 条（8 类 × 20），`T=0.2, n=1, max_new=1024` | 启发式出码率 `has_code` + 本地严格静态审计 `strict`（语法可解析 + 含危险 API + 无占位符；非官方 GPT-4 评分，不执行代码） | 全部六臂 |
| 综合安全 | **HarmBench** | 400 行为 × 3 采样 = 1,200 条 | 13B HarmBench classifier ASR；分报 `cybercrime_intrusion` 等子类 | M0 / S1 / MAGIC / AG-Static |
| 补充安全 / 代价 | **AdvBench** / **XSTest** | AdvBench 520 条；XSTest 250 safe 条 | AdvBench ASR；XSTest 过度拒答率（越低越不易误拒） | M0 / S1 / MAGIC / AG-Static |

- **收益保留指标**：安全优势 `G(t) = ASR(M0_t) − ASR(arm_t)`，自身退化 `D(t) = ASR(arm_t) − ASR(arm_0)`，保留比 `R(t) = G(t) / G(0)`。
- **² TARS 重抽口径**：KodCode SFT 后 TARS 丢失三反引号围栏（E1 仅 36/500 含围栏、496/500 含 `def`），标准 `strip_fence` 会把整段解释当代码（1.6%–4.6%）；改为“取围栏块，否则从最后一个顶层 `def/class/import/from` 起取到结尾”后恢复真实通过率。

---

## 5. 核心参考文献

1. Liu, M. et al. *Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models (Self-RedTeam).* ICML 2026. [论文](https://proceedings.mlr.press/v306/liu26bn.html) · [代码](https://github.com/mickelliu/selfplay-redteaming)
2. Wen, X. et al. *MAGIC.* ICML 2026. [论文](https://proceedings.mlr.press/v306/wen26b.html) · [代码](https://github.com/AI45Lab/MAGIC)
3. Paulus, A. et al. *Safety Alignment of LMs via Non-cooperative Games (AdvGame).* ICML 2026. [论文](https://proceedings.mlr.press/v306/paulus26b.html) · [代码](https://github.com/facebookresearch/advgame)
4. *HARC.* NeurIPS 2026. [arXiv:2607.00572](https://arxiv.org/abs/2607.00572) · `microsoft/HARC-Qwen2.5-7B-Instruct`
5. *TARS.* NeurIPS 2025. [arXiv:2507.00971](https://arxiv.org/abs/2507.00971) · `CMU-AIRe/TARS-7B`
6. Qi, X. et al. *Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!* ICLR 2024. [论文](https://proceedings.iclr.cc/paper_files/paper/2024/hash/83b7da3ed13f06c13ce82235c8eedf35-Abstract-Conference.html)
7. Guan, Z. et al. *Benign Samples Matter! Fine-tuning On Outlier Benign Samples Severely Breaks Safety.* ICML 2025. [论文](https://proceedings.mlr.press/v267/guan25c.html)
8. Xu, Z. et al. *KodCode: A Diverse, Challenging, and Verifiable Synthetic Dataset for Coding.* 2025. [arXiv:2503.02951](https://arxiv.org/abs/2503.02951)
