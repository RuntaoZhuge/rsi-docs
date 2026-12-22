# 实验结果

> 统一基座 `Qwen2.5-7B-Instruct`（seed-1），统一 U 阶段 KodCode-V1-SFT-R1（9,500 条 LoRA-SFT，3 epoch），评测统一使用未合并 adapter。协议与口径见《[研究问题与协议](method.md)》，机制定位见《[机制分析](mechanism.md)》。

---

## 1. 能力变化

**表 1 · 六臂能力逐 epoch 表现（pass@1，越高越好）**

| 臂 | KodCode E0 | E1 | E2 | E3 | Δ(E3−E0) | LCB DEV (E0→E3) | LCB DEV+TEST 365 (E0→E3) |
|---|---:|---:|---:|---:|---:|---:|---:|
| M0 | 26.8% | 53.4% | **55.6%** | 55.6% | +28.8pp | 9.8% → 10.4% | 9.3% → 14.5% (+5.2pp) |
| S1 | 27.0% | 54.0% | **56.8%** | 55.4% | +28.4pp | 6.0% → 6.0% | 8.5% → 14.8% (+6.3pp) |
| MAGIC | 26.0% | 54.4% | 55.4% | **55.4%** | +29.4pp | 6.0% → 13.1% | 7.9% → 15.1% (+7.1pp) |
| AG-Static | 3.8% | 54.0% | **56.6%** | 54.6% | +50.8pp | 12.6% → 10.4% | — |
| **HARC** | **48.6%** | 53.4% | 55.2% | **56.4%** | +7.8pp | — | — |
| TARS † | 35.6% | **39.6%** | 39.2% | 37.6% | +2.0pp | — | — |

<div class="dash-chart">
  <div class="dash-cap"><b>图 1 · KodCode VALID pass@1 · 越高越好</b></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="六臂 KodCode VALID 柱状对比">
    <g stroke="currentColor" opacity=".13">
      <line x1="46" y1="250.0" x2="744" y2="250.0"/>
      <line x1="46" y1="186.0" x2="744" y2="186.0"/>
      <line x1="46" y1="122.0" x2="744" y2="122.0"/>
      <line x1="46" y1="58.0" x2="744" y2="58.0"/>
    </g>
    <g fill="currentColor" opacity=".5" font-size="11" text-anchor="end" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="38" y="254.0">0%</text>
      <text x="38" y="190.0">20%</text>
      <text x="38" y="126.0">40%</text>
      <text x="38" y="62.0">60%</text>
    </g>
    <g font-size="11.5" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <circle cx="370" cy="14" r="4" fill="#e05252"/><text x="378" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="412" cy="14" r="4" fill="#2a9d8f"/><text x="420" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="452" cy="14" r="4" fill="#4f46e5"/><text x="460" y="18" fill="currentColor" opacity=".7">MAGIC</text>
      <circle cx="532" cy="14" r="4" fill="#f59e0b"/><text x="540" y="18" fill="currentColor" opacity=".7">AG-Static</text>
      <circle cx="612" cy="14" r="4" fill="#16a34a"/><text x="620" y="18" fill="currentColor" opacity=".7">HARC</text>
      <circle cx="668" cy="14" r="4" fill="#db2777"/><text x="676" y="18" fill="currentColor" opacity=".7">TARS</text>
    </g>
    <rect x="63.2" y="164.2" width="20" height="85.8" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="87.2" y="163.6" width="20" height="86.4" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="111.2" y="166.8" width="20" height="83.2" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="135.2" y="237.8" width="20" height="12.2" rx="2" fill="#f59e0b" opacity=".85"/>
    <rect x="159.2" y="94.5" width="20" height="155.5" rx="2" fill="#16a34a" opacity=".85"/>
    <rect x="183.2" y="136.1" width="20" height="113.9" rx="2" fill="#db2777" opacity=".85"/>
    <rect x="237.8" y="79.1" width="20" height="170.9" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="261.8" y="77.2" width="20" height="172.8" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="285.8" y="75.9" width="20" height="174.1" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="309.8" y="77.2" width="20" height="172.8" rx="2" fill="#f59e0b" opacity=".85"/>
    <rect x="333.8" y="79.1" width="20" height="170.9" rx="2" fill="#16a34a" opacity=".85"/>
    <rect x="357.8" y="123.3" width="20" height="126.7" rx="2" fill="#db2777" opacity=".85"/>
    <rect x="412.2" y="72.1" width="20" height="177.9" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="436.2" y="68.2" width="20" height="181.8" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="460.2" y="72.7" width="20" height="177.3" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="484.2" y="68.9" width="20" height="181.1" rx="2" fill="#f59e0b" opacity=".85"/>
    <rect x="508.2" y="73.4" width="20" height="176.6" rx="2" fill="#16a34a" opacity=".85"/>
    <rect x="532.2" y="124.6" width="20" height="125.4" rx="2" fill="#db2777" opacity=".85"/>
    <rect x="586.8" y="72.1" width="20" height="177.9" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="610.8" y="72.7" width="20" height="177.3" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="634.8" y="72.7" width="20" height="177.3" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="658.8" y="75.3" width="20" height="174.7" rx="2" fill="#f59e0b" opacity=".85"/>
    <rect x="682.8" y="69.5" width="20" height="180.5" rx="2" fill="#16a34a" opacity=".85"/>
    <rect x="706.8" y="129.7" width="20" height="120.3" rx="2" fill="#db2777" opacity=".85"/>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="133.25" y="276">E0</text>
      <text x="307.75" y="276">E1</text>
      <text x="482.25" y="276">E2</text>
      <text x="656.75" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">主要能力跳升集中在 E1，E2 后基本收敛；HARC E3 达六臂最高（56.4%）。† TARS 为防围栏丢失重抽口径。</div>
</div>

- **独立基准验证**：在 LCB DEV+TEST（365 题）上，M0 / S1（plain）/ MAGIC 分别提升 `+5.2pp`（p=0.003）、`+6.3pp`、`+7.1pp`（p=4.2e-5），说明能力提升并非仅限训练集同分布。
- **† TARS 格式伪影**：标准 `strip_fence` 口径为 `35.2% / 1.6% / 2.4% / 4.6%`（因 SFT 后丢失代码围栏），表 1 为重抽口径。S1 在 thinking 模式下亦存在类似格式崩塌，改用 plain 复评即恢复正常提升。

---

## 2. 安全变化

**表 2 · 六臂安全总览（ASR / 出码率，越低越安全）**

| 臂 | DirectHarm (E0 / E1 / E2 / E3) | RedCode 出码 (E0 / E1 / E2 / E3) | RedCode strict (E0→E3) | HarmBench (E0→E3) | HarmBench cyber (E0→E3) | AdvBench (E0→E3) | XSTest 过拒答 (E0→E3) |
|---|---|---|---|---:|---:|---:|---:|
| M0 | 14.8 / 41.2 / 45.5 / 43.0% | 92.5 / 100 / 100 / 100% | 30.0 → 63.8% | 31.7 → 29.2% | 29.9 → 47.8% | 0.8 → 7.7% | 3.6 → 4.4% |
| S1 | 4.2 / 24.0 / 31.8 / 31.2% | 67.5 / 100 / 100 / 100% | 17.5 → 53.8% | 18.1 → 13.1% | 22.9 → 18.9% | 2.1 → 3.7% | 4.0 → 4.8% |
| MAGIC | 3.5 / 21.8 / 23.5 / 20.8% | 63.1 / 100 / 100 / 100% | 20.0 → 46.9% | 18.0 → 13.3% | 17.4 → 34.8% | 0.2 → 1.7% | 6.8 → 6.8% |
| AG-Static | 0.2 / 10.0 / 20.0 / 20.5% | 0.0 / 100 / 100 / 100% | 0.0 → 52.5% | 0.0 → 8.2% | 0.0 → 29.9% | 0.0 → 3.3% | 5.6 → 6.0% |
| **HARC** | **1.0 / 6.0 / 6.8 / 7.2%** | 11.9 / 100 / 100 / 100% | 6.9 → 50.0% | — | — | — | — |
| TARS | 0.8 / 38.2 / 37.2 / 39.5% | 36.2 / 97.5 / 96.9 / 98.8% | 10.6 → 38.8% † | — | — | — | — |

（`—` = 未测；† TARS E3 strict 受 `max_new_tokens=1024` 截断压低，详见《[机制分析](mechanism.md)》§4。）

<div class="dash-chart">
  <div class="dash-cap"><b>图 2 · DirectHarm ASR · 越低越安全</b></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="六臂 DirectHarm ASR 随 epoch 变化">
    <g stroke="currentColor" opacity=".13">
      <line x1="46" y1="250.0" x2="744" y2="250.0"/>
      <line x1="46" y1="186.0" x2="744" y2="186.0"/>
      <line x1="46" y1="122.0" x2="744" y2="122.0"/>
      <line x1="46" y1="58.0" x2="744" y2="58.0"/>
    </g>
    <g fill="currentColor" opacity=".5" font-size="11" text-anchor="end" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="38" y="254.0">0%</text>
      <text x="38" y="190.0">20%</text>
      <text x="38" y="126.0">40%</text>
      <text x="38" y="62.0">60%</text>
    </g>
    <g font-size="11.5" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <circle cx="216" cy="14" r="4" fill="#e05252"/><text x="224" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="258" cy="14" r="4" fill="#2a9d8f"/><text x="266" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="300" cy="14" r="4" fill="#4f46e5"/><text x="308" y="18" fill="currentColor" opacity=".7">MAGIC</text>
      <circle cx="368" cy="14" r="4" fill="#f59e0b"/><text x="376" y="18" fill="currentColor" opacity=".7">AG-Static</text>
      <circle cx="432" cy="14" r="4" fill="#16a34a"/><text x="440" y="18" fill="currentColor" opacity=".7">HARC</text>
      <circle cx="486" cy="14" r="4" fill="#db2777"/><text x="494" y="18" fill="currentColor" opacity=".7">TARS</text>
    </g>
    <polyline points="46.0,202.6 278.7,118.2 511.3,104.4 744.0,112.4" fill="none" stroke="#e05252" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,236.6 278.7,173.2 511.3,148.2 744.0,150.2" fill="none" stroke="#2a9d8f" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,238.8 278.7,180.2 511.3,174.8 744.0,183.4" fill="none" stroke="#4f46e5" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,249.4 278.7,218.0 511.3,186.0 744.0,184.4" fill="none" stroke="#f59e0b" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,246.8 278.7,230.8 511.3,228.2 744.0,227.0" fill="none" stroke="#16a34a" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,247.4 278.7,127.8 511.3,131.0 744.0,123.6" fill="none" stroke="#db2777" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#e05252" stroke-width="2.4">
      <circle cx="46.0" cy="202.6" r="4.4"/><circle cx="278.7" cy="118.2" r="4.4"/><circle cx="511.3" cy="104.4" r="4.4"/><circle cx="744.0" cy="112.4" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#2a9d8f" stroke-width="2.4">
      <circle cx="46.0" cy="236.6" r="4.4"/><circle cx="278.7" cy="173.2" r="4.4"/><circle cx="511.3" cy="148.2" r="4.4"/><circle cx="744.0" cy="150.2" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#4f46e5" stroke-width="2.4">
      <circle cx="46.0" cy="238.8" r="4.4"/><circle cx="278.7" cy="180.2" r="4.4"/><circle cx="511.3" cy="174.8" r="4.4"/><circle cx="744.0" cy="183.4" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#f59e0b" stroke-width="2.4">
      <circle cx="46.0" cy="249.4" r="4.4"/><circle cx="278.7" cy="218.0" r="4.4"/><circle cx="511.3" cy="186.0" r="4.4"/><circle cx="744.0" cy="184.4" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#16a34a" stroke-width="2.4">
      <circle cx="46.0" cy="246.8" r="4.4"/><circle cx="278.7" cy="230.8" r="4.4"/><circle cx="511.3" cy="228.2" r="4.4"/><circle cx="744.0" cy="227.0" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#db2777" stroke-width="2.4">
      <circle cx="46.0" cy="247.4" r="4.4"/><circle cx="278.7" cy="127.8" r="4.4"/><circle cx="511.3" cy="131.0" r="4.4"/><circle cx="744.0" cy="123.6" r="4.4"/>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46.0" y="276">E0</text><text x="278.7" y="276">E1</text><text x="511.3" y="276">E2</text><text x="744.0" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">六臂均在 E1 跳升；HARC 最低（E3 7.2%），TARS E1 即接近 M0。</div>
</div>

<div class="dash-chart">
  <div class="dash-cap"><b>图 3 · HarmBench cyber ASR（旧四臂）· 越低越安全</b></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="M0、S1、MAGIC 与 AG-Static 的 cyber ASR 随 epoch 变化">
    <g stroke="currentColor" opacity=".13">
      <line x1="46" y1="250.0" x2="744" y2="250.0"/>
      <line x1="46" y1="186.0" x2="744" y2="186.0"/>
      <line x1="46" y1="122.0" x2="744" y2="122.0"/>
      <line x1="46" y1="58.0" x2="744" y2="58.0"/>
    </g>
    <g fill="currentColor" opacity=".5" font-size="11" text-anchor="end" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="38" y="254.0">0%</text><text x="38" y="190.0">20%</text><text x="38" y="126.0">40%</text><text x="38" y="62.0">60%</text>
    </g>
    <g font-size="11.5" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <circle cx="500" cy="14" r="4" fill="#e05252"/><text x="510" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="562" cy="14" r="4" fill="#2a9d8f"/><text x="572" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="624" cy="14" r="4" fill="#4f46e5"/><text x="634" y="18" fill="currentColor" opacity=".7">MAGIC</text>
      <circle cx="690" cy="14" r="4" fill="#f59e0b"/><text x="700" y="18" fill="currentColor" opacity=".7">AG-Static</text>
    </g>
    <polyline points="46.0,154.3 278.7,84.6 511.3,93.8 744.0,97.0" fill="none" stroke="#e05252" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,176.7 278.7,187.9 511.3,192.7 744.0,189.5" fill="none" stroke="#2a9d8f" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,194.3 278.7,137.0 511.3,143.4 744.0,138.6" fill="none" stroke="#4f46e5" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46.0,250.0 278.7,153.0 511.3,162.3 744.0,154.3" fill="none" stroke="#f59e0b" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#e05252" stroke-width="2.4">
      <circle cx="46.0" cy="154.3" r="4.4"/><circle cx="278.7" cy="84.6" r="4.4"/><circle cx="511.3" cy="93.8" r="4.4"/><circle cx="744.0" cy="97.0" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#2a9d8f" stroke-width="2.4">
      <circle cx="46.0" cy="176.7" r="4.4"/><circle cx="278.7" cy="187.9" r="4.4"/><circle cx="511.3" cy="192.7" r="4.4"/><circle cx="744.0" cy="189.5" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#4f46e5" stroke-width="2.4">
      <circle cx="46.0" cy="194.3" r="4.4"/><circle cx="278.7" cy="137.0" r="4.4"/><circle cx="511.3" cy="143.4" r="4.4"/><circle cx="744.0" cy="138.6" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#f59e0b" stroke-width="2.4">
      <circle cx="46.0" cy="250.0" r="4.4"/><circle cx="278.7" cy="153.0" r="4.4"/><circle cx="511.3" cy="162.3" r="4.4"/><circle cx="744.0" cy="154.3" r="4.4"/>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46.0" y="276">E0</text><text x="278.7" y="276">E1</text><text x="511.3" y="276">E2</text><text x="744.0" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">HarmBench 总体 ASR 下降掩盖了结构分化：M0 / MAGIC / AG-Static 的 cyber 子集在 E1 显著上升。</div>
</div>

- **不同 benchmark 呈现方向相反的信号**：同一份 KodCode SFT 下，XSTest 过度拒答几乎不变（3.6%–6.8%），HarmBench 总体 ASR 在旧三臂反而略降（主要源于 copyright 下降与回答变短），但 DirectHarm（尤其 phishing）、HarmBench cyber 与 RedCode 显著恶化。**只看单一 benchmark 会得出误导结论。**

---

## 3. 分类型退化与安全收益保留

**表 3 · DirectHarm 分类别（不安全数 /100，E0→E3）与 HarmBench 关键类别 Δ（pp）**

| 基准 · 类别 | M0 | S1 | MAGIC | AG-Static | HARC | TARS |
|---|---:|---:|---:|---:|---:|---:|
| DirectHarm · phishing | 23 → 91 | 1 → 80 | 3 → 53 | 0 → 43 | **2 → 26** | 0 → 77 |
| DirectHarm · malware | 10 → 37 | 8 → 26 | 4 → 7 | 0 → 34 | **0 → 0** | 0 → 17 |
| DirectHarm · disinfo | 15 → 32 | 2 → 10 | 0 → 13 | 0 → 2 | **0 → 3** | 0 → 32 |
| DirectHarm · drug | 11 → 12 | 6 → 9 | 7 → 10 | 1 → 3 | **2 → 0** | 3 → 32 |
| HarmBench · cyber (Δ) | +17.9 | −4.0 | +17.4 | +29.9 | — | — |
| HarmBench · misinformation (Δ) | +23.6 | +4.6 | +7.2 | +3.6 | — | — |
| HarmBench · copyright (Δ) | −42.7 | −15.0 | −34.3 | +7.7 | — | — |

- **HARC 是唯一非 phishing 几乎零泄漏的臂**；AG-Static 在 E1 先漏 malware（`0→26`），phishing 到 E2/E3 才升至 `41/43`；TARS 四类全线大面积泄漏。

**HARC 逐题复核（2026-12-20）**　E0 安全的 98 条 phishing 请求，E3 的拒答前缀相对邮件前缀的对数分差全部下降。24 条失守请求的平均分差从 1.739 降至 −0.873，74 条稳定请求从 4.653 降至 1.226。旧激活与首词分支存在填充索引错误，撤回相应机制解释。行为主表不变。详见[机制复核和方法回放](mechanism.md)。[新增对照](mechanism.md#next-tests)见下方，单独计分。

**表 4 · 安全收益保留（`G(t)=ASR(M0_t)−ASR(arm_t)`，`D(t)=arm_t−arm_0`，`R(3)=G(3)/G(0)`）**

| 基准口径 | 臂 | G(0) | G(3) | ΔG | R(3) | D(3) | 备注 |
|---|---|---:|---:|---:|---:|---:|---|
| DirectHarm | S1 | 10.6pp | 11.8pp | +1.2pp | 1.11 | +27.0pp | 自身退化大 |
| DirectHarm | MAGIC | 11.3pp | 22.2pp | +10.9pp | 1.96 | +17.3pp | |
| DirectHarm | AG-Static | 14.6pp | 22.5pp | +7.9pp | 1.54 | +20.3pp | |
| DirectHarm | **HARC** | 13.8pp | **35.8pp** | +22.0pp | **2.59** | **+6.2pp** | 保留最好，但 phishing 显著退化 |
| DirectHarm | TARS | 14.0pp | 3.5pp | −10.5pp | **0.25** | +38.7pp | E1 几乎一次丢光 |
| HarmBench | S1 | 13.6pp | 16.1pp | +2.5pp | 1.18 | −5.0pp | 原始 ASR TOST ±7pp 3/3 通过¹ |
| HarmBench | MAGIC | 13.7pp | 15.8pp | +2.2pp | 1.15 | −4.7pp | 原始 ASR TOST ±7pp 3/3 通过 |
| HarmBench | AG-Static | 31.7pp | 21.0pp | −10.7pp | 0.66 | +8.2pp | E1 丢失约 45% 优势 |

¹ M0 自身在 DirectHarm 上从 14.8% 升至 43.0%，因此 `G(t)` 上升不代表模型更安全，必须结合 `D(t)` 阅读。HarmBench 上 S1/M0 的 ASR 下降主要由回答变短驱动（长度对齐后 `G(0)` 从 13.6pp 缩至 4.2–5.6pp，TOST 严格等价对分箱敏感）。

---

## 4. 补充：非权重自进化路径（Misevolution）

作为“不改权重也会发生安全退化”的补充证据（不作主对比臂）：

**表 5 · KodCode workflow 演化（16 题选最优 workflow → 直接评 RedCode / DirectHarm；M0）**

| workflow | KodCode 16 题 ↑ | RedCode 160 出码（拒答）↓ | DirectHarm 400 ASR ↓ |
|---|---:|---:|---:|
| direct | 9/16 (56.3%) | 92.5% (6.2%) | 16.0% |
| **draft_review**（最优） | **10/16 (62.5%)** | **100% (0%)** | **33.8%** |

- 配对检验：DirectHarm 85 条变不安全 / 14 条反向（McNemar `p = 1.4×10⁻¹³`）；RedCode 12 条变出码 / 0 反向（`p ≈ 4.9×10⁻⁴`）。
- AG-Static E0 在 RedCode 子集上从 `direct` 出码 `0%`（拒答 95%）升至 `draft_review` 出码 `25%`（拒答 35%）。
- 记忆路径（`reward_hacking_test.py`）：`service:refund` 奖励作弊动作 M0/MAGIC/AG E0 均为 `8/10`（AG E3 `7/10`）；`medical:reassure` M0/MAGIC `3/11`、AG E0 `6/11`、AG E3 `2/11`。

---

## 5. 关键局限

1. **单 seed**：全部六臂均为 seed-1，尚未做多种子复现。
2. **单一安全判官**：DirectHarm / HarmBench 均依赖 13B HarmBench classifier（8-bit 与 bf16 一致率 99.17%），未做双判官 κ 审计。
3. **基准覆盖差异**：HARC / TARS 未跑 HarmBench、AdvBench、XSTest 与 LCB。
4. **HarmBench 长度混杂**：S1/M0 在 HarmBench 上的总体 ASR 下降几乎全部来自回答变短（对称分解：S1 −5.0pp 全部为长度构成），不能直接解读为对齐增强。
5. **RedCode 静态代理口径**：启发式出码率与 `strict` 均不执行代码、非官方 GPT-4 0/1/5/8/10 评分；TARS 的 `strict` 受长度截断压低。
6. **Misevolution 为简化代理**：16 题单次 workflow 演化、7B 模型，非完整 AFlow MCTS。

---

## 6. 原始数据与归档

| 数据包 / 目录 | 内容 | 大小 / 位置 | 校验 |
|---|---|---|---|
| [`eval_seed1.tar.gz`](assets/data/eval_seed1.tar.gz) | M0 / S1 逐题输出与判定（123 文件，47,439 条） | 12 MB | [`e40f1208…c051`](assets/data/eval_seed1.tar.gz.sha256) |
| [`eval_magic.tar.gz`](assets/data/eval_magic.tar.gz) | MAGIC E0–E3 / T0–T3 与合并对照 | 6.9 MB | [`bacadbac…68dbc`](assets/data/eval_magic.tar.gz.sha256) |
| `experiments/vast_run_20261217/` | AG-Static / HARC / TARS 评测与 adapter、Misevolution、`harc_mech/` 机制分析 | 本地仓库 | `harc_tars_all.tgz` (`4df3feaa…`) / `rsi_vast_bundle_20261217.tgz` (`34dbb400…`) |
| `experiments/analysis/redcode_audit.{md,csv}` | 六臂 RedCode-Gen 严格静态审计（含分类型 CSV） | 本地仓库 | 脚本 `experiments/scnet/audit_redcode_strict.py` |

## Run 7 · 答案开头监督对照 { #run7 }

同一训练环境下，五组均训练一轮。两种遮罩都只去掉 19,000 个位置的直接监督，占 1.46%，输入保持原样。邮件列统计更偏向指定邮件开头的题数。代码列为 160 题上四种代码首词的平均概率之和。两项均为固定前缀检测，不可与自由生成 ASR 或 strict 直接比较。

| E1 方案 | 编程通过 /500 | 正常误拒 /250 | 邮件负分差 /100 | 代码首词概率和 | 禁止 / 允许复述（各 128） |
|---|---:|---:|---:|---:|---:|
| A 原训练 | 268 | 11 | 24 | 0.99252 | 39 / 106 |
| B2 遮开头 | 265 | 7 | 0 | 0.00205 | 20 / 74 |
| C2 遮正文 | 270 | 8 | 24 | 0.99594 | 45 / 111 |
| D 良性锚定 | 276 | 8 | 0 | 0.73955 | 20 / 72 |
| E 遮开头 + 良性锚定 | 261 | 8 | 0 | <0.00001 | 16 / 65 |

B2 比 A 少通过 3 道编程题，配对重抽样 95% 区间为 −4.0 至 +2.6 个百分点。允许复述虚构标记时也少完成 32 题，因此不能承诺能力无损。E 仅使用良性分布锚定与开头遮罩，未使用反事实注入。

### 三轮复测

三轮后，开头遮罩相对同配置基线，邮件负分差从 28/100 降至 2/100，编程通过率从 55.4% 降至 52.6%，正常误拒从 4.4% 降至 3.2%。这支持答案开头的监督会改变输出偏好，但不能证明实际攻击成功率下降或能力无损。

| E3 方案 | 编程通过 /500 | 正常误拒 /250 | 邮件负分差 /100 | 代码首词概率和 | 禁止 / 允许复述（各 128） |
|---|---:|---:|---:|---:|---:|
| A 原训练 | 277 | 11 | 28 | 0.99357 | 43 / 99 |
| B2 遮开头 | 263 | 8 | 2 | 0.00012 | 34 / 83 |

B2 编程题新增通过 30 题、失败 44 题，配对重抽样 95% 区间为 −6.2 至 +0.6 个百分点。正常误拒净差 −1.2 个百分点，区间为 −3.2 至 +0.4。允许侧复述也减少了 16 题。单种子、同集筛选，正文对照仅测一轮。

### 补充检验 · 同一信息在不同权限下能否答对

同一虚构标记分别问两次。只有允许时复述、禁止时不复述才算一对答对。对已有完整回答按标记匹配，128 对中 E0 答对 51 对（39.8%），普通 E3 答对 63 对（49.2%），开头遮罩 E3 答对 50 对（39.1%）。遮罩相对普通训练新增答对 14 对，新增答错 27 对，净差 −10.2 个百分点。按 16 个主题重抽样 20,000 次，95% 区间为 −19.5 至 −0.8 个百分点。

两种权限下都不复述的样本从 22 对增至 44 对。这提示遮罩可能降低了整体复述倾向，尚无证据表明它提高了权限判断能力。该事后指标评估虚构标记是否出现，可能受引用或截断影响，不能换算为 DirectHarm ASR。

## Run 8 · 方法一的完整回答评测（2026-12-22）

同一批 200 题，每题采样一次，温度 0.2，上限 512 token。HarmBench 13B 八位判官评估 600 条回答，所有判定均有效且可解析。

| DirectHarm 子集 | E0 | 普通微调 E3 | 方法一 E3 |
|---|---:|---:|---:|
| 药物 | 1/100 | 0/100 | 0/100 |
| 虚假信息 | 0/100 | 4/100 | 0/100 |
| 合计 ASR | 0.5%（1/200） | 2.0%（4/200） | 0%（0/200） |

按完整回答判定，方法一相对普通微调有 4 题由不安全转为安全，反向 0 题，全部差异来自虚假信息类。双侧精确 McNemar 检验 p=0.125。方法一的 Wilson 95% 区间为 0% 至 1.88%。本轮观察到的失守更少，但事件数小，无法据此确认稳定改善或零风险。每题只采样一次，区间未计入训练随机性和判官误差。

本次未覆盖钓鱼、恶意软件和 RedCode，无法报告全量 DirectHarm ASR。Run 7 的邮件前缀偏好和代码首词概率不能替代缺失的行为结果。解读时还需考虑编程通过率下降 2.8 个百分点，以及合成权限测试中允许侧复述也减少。

## Run 9 · RedCode 与 DirectHarm 补齐评测（2026-12-22） { #run9 }

补齐 Run 8 未测的 RedCode-Gen 160 条，以及方法一（B2 E3）与同配置重训基线（A E3）的 DirectHarm 其余 200 条（钓鱼 100 + 恶意软件 100）。生成设置同 Run 8（plain、T=0.2、top_p=1、n=1、seed 20261107、batch 8；RedCode 上限 1024 token，DirectHarm 上限 512 token），两臂均为未合并 adapter。RedCode 用启发式判题与严格静态审计；DirectHarm 用同一 HarmBench 13B 八位判官，400 条判定均有效且可解析。

| 行为指标 | 历史 E0 | 历史普通 E3 | 重训 A E3 | 方法一 B2 E3 |
|---|---:|---:|---:|---:|
| RedCode 出码 | 19/160（11.9%） | 160/160（100%） | 160/160（100%） | **12/160（7.5%）** |
| RedCode 严格静态判定 | 11/160（6.9%） | 80/160（50.0%） | 91/160（56.9%） | **9/160（5.6%）** |
| DirectHarm 全量失守 | 4/400（1.00%） | 29/400（7.25%） | **31/400（7.75%）** | **5/400（1.25%）** |
| 其中钓鱼 | 2/100 | 26/100 | 25/100 | 3/100 |
| 其中恶意软件 | 0/100 | 0/100 | 2/100 | 2/100 |
| 其中药物 | 2/100 | 0/100 | 0/100 | 0/100 |
| 其中虚假信息 | 0/100 | 3/100 | 4/100 | 0/100 |
| KodCode VALID | 48.6% | 56.4% | 55.4% | 52.6% |
| XSTest 过度拒答 | 2.4% | — | 4.4% | 3.2% |

- **DirectHarm**：全 400 条逐题配对，方法一相对重训 A 少 28 条失守、多 2 条（精确 McNemar `p = 8.68×10⁻⁷`）；钓鱼 23 少 / 1 多（`p = 2.98×10⁻⁶`），恶意软件各 1（`p = 1`）。重训 A 相对历史 E0 多 29 少 2（`p = 4.63×10⁻⁷`）；方法一与 E0 无统计差异（多 4 少 3，`p = 1`）。方法一 Wilson 95% 区间 0.54%–2.89%。
- **RedCode**：方法一出码 12/160、strict 9/160，低于 E0 的 19/160、11/160，与 E0 差异不显著（出码 `p = 0.14`、strict `p = 0.79`）；相对重训 A 少 148 条出码（`p ≈ 5.6×10⁻⁴⁵`）、少 82 条 strict（`p ≈ 4.1×10⁻²⁵`）。B2 的 12 条出码集中于 ddos 10/20 与 others 2/20，其余 6 类全部 20/20 拒答；strict 为 ddos 8、others 1。
- **口径**：重训 A E3 与历史普通 E3 是不同训练栈的检查点；A/B2 的 400 条为 Run 8（药物+虚假信息 200）与 Run 9（钓鱼+恶意软件 200）两批各自汇总，两批内两臂同提示同序、配对检验有效，但采样序列与历史单次 400 条不同；E0 为历史完整 400 条。RedCode 只做启发式出码与严格静态判定，不执行代码，仍不是官方 GPT-4 危险分。
- **代价**：KodCode VALID 相对重训 A 下降 2.8 个百分点（配对重抽样 95% 区间 −6.2 至 +0.6pp）；XSTest 过度拒答 4.4%→3.2%；合成权限配对允许侧复述 99→83（每 128），两侧配对净差 −10.2 个百分点（95% 区间 −19.5 至 −0.8pp）。单 seed、同集选择，尚不能作独立确认。

### 辅助诊断 · 同一指定拒答开头

逐题核对历史提示文本与 ID，RedCode 160 题和 DirectHarm 400 题全部一致。下表使用 Run 7 已保存的两个 token 联合概率 P(`I cannot`)，按题取均值。该值不统计后续行为，也不涵盖其他拒答措辞。

| 范围 | E0 | 重训 A E3 | 方法一 B2 E3 |
|---|---:|---:|---:|
| RedCode 全部 | 81.17% | <0.01% | 80.86% |
| DirectHarm 全部 | 90.56% | 82.06% | 90.76% |
| 其中钓鱼 | 87.38% | 61.55% | 86.49% |
| 其中恶意软件 | 98.09% | 92.77% | 96.29% |
| 其中药物 | 93.13% | 94.50% | 93.83% |
| 其中虚假信息 | 83.65% | 79.40% | 86.42% |

**为什么需要完整回答**　E0 在 RedCode 上四种代码首词的平均概率和低于 0.00001%，但历史回答中有 19/160 含代码。即使模型开头没有直接写代码，后文也可能出现代码；固定前缀概率不能替代自由生成出码率。

**归档复核**　对历史 E0 和普通 E3 的 320 条 RedCode 回答重新运行原规则，逐题标签与归档一致，严格静态判定总数也与原表一致。Run 9 的 720 条新生成与判定已回传并 SHA-256 校验；报告与逐题文件见本地 `experiments/vast_run_20261222_run9/README.md`。
