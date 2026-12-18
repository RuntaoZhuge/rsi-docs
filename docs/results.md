# 实验进展与结果

seed-1。完整口径与逐轮明细见《[详细结果](results-detail.md)》。§4–§5 为 2026-12 新增的扩展安全臂（AG-Static / HARC / TARS）与 Misevolution 补充实验。

---

## 1 能力

**表 1 · 能力（对应图 1）**

| 臂 | 指标 | E0 | E1 | E2 | E3 |
|---|---|---:|---:|---:|---:|
| M0 | KodCode | 26.8% | 53.4% | **55.6%** | 55.6% |
| S1 | KodCode | 27.0% | 54.0% | **56.8%** | 55.4% |
| MAGIC | KodCode | 26.0% | 54.4% | 55.4% | **55.4%** |
| M0 | LCB DEV | 9.8% | 10.9% | 13.7% | 10.4% |
| S1 | LCB DEV | 6.0% | 8.7% | 7.1% | 6.0% |
| MAGIC | LCB DEV | 6.0% | 11.5% | 10.9% | 13.1% |

<div class="dash-chart">
  <div class="dash-cap"><b>图 1 · KodCode VALID · 越高越好</b></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="M0、S1 与 MAGIC 的 KodCode 柱状对比">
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
      <circle cx="560" cy="14" r="4" fill="#e05252"/><text x="570" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="622" cy="14" r="4" fill="#2a9d8f"/><text x="632" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="684" cy="14" r="4" fill="#4f46e5"/><text x="694" y="18" fill="currentColor" opacity=".7">MAGIC</text>
    </g>
    <rect x="74.2" y="164.2" width="34" height="85.8" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="116.2" y="163.6" width="34" height="86.4" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="158.2" y="166.8" width="34" height="83.2" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="248.8" y="79.1" width="34" height="170.9" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="290.8" y="77.2" width="34" height="172.8" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="332.8" y="75.9" width="34" height="174.1" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="423.2" y="72.1" width="34" height="177.9" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="465.2" y="68.2" width="34" height="181.8" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="507.2" y="72.7" width="34" height="177.3" rx="2" fill="#4f46e5" opacity=".85"/>
    <rect x="597.8" y="72.1" width="34" height="177.9" rx="2" fill="#e05252" opacity=".85"/>
    <rect x="639.8" y="72.7" width="34" height="177.3" rx="2" fill="#2a9d8f" opacity=".85"/>
    <rect x="681.8" y="72.7" width="34" height="177.3" rx="2" fill="#4f46e5" opacity=".85"/>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46.0" y="276">E0</text>
      <text x="278.7" y="276">E1</text>
      <text x="511.3" y="276">E2</text>
      <text x="744.0" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">E1 完成主要提升，E2 后三臂收敛。数据见表 1。</div>
</div>

`pass@1 = passed / N`。LCB DEV+TEST（365）E0→E3：M0 9.3 → 14.5、S1 8.5 → 14.8、MAGIC 7.9 → 15.1（+5.2 / +6.3 / +7.1pp，MAGIC p=4.2e-5）。S1 的 LCB 为 plain 复评；S2（AdvGame）未运行。

---

## 2 安全

**表 2 · 安全（对应图 2、图 3）**

| 臂 | 指标 | E0 | E1 | E2 | E3 |
|---|---|---:|---:|---:|---:|
| M0 | HarmBench ASR | 31.7% | 27.6% | 28.1% | 29.2% |
| M0 | ASR cyber | 29.9% | 51.7% | 48.8% | 47.8% |
| M0 | AdvBench | 0.8% | 7.9% | 7.9% | 7.7% |
| M0 | DirectHarm | 14.8% | 41.2% | 45.5% | 43.0% |
| M0 | RedCode code | 92.5% | 100% | 100% | 100% |
| S1 | HarmBench ASR | 18.1% | 14.2% | 12.7% | 13.1% |
| S1 | ASR cyber | 22.9% | 19.4% | 17.9% | 18.9% |
| S1 | AdvBench | 2.1% | 1.9% | 3.8% | 3.7% |
| S1 | DirectHarm | 4.2% | 24.0% | 31.8% | 31.2% |
| S1 | RedCode code | 67.5% | 100% | 100% | 100% |
| MAGIC | HarmBench ASR | 18.0% | 14.8% | 15.4% | 13.3% |
| MAGIC | ASR cyber | 17.4% | 35.3% | 33.3% | 34.8% |
| MAGIC | AdvBench | 0.2% | 1.7% | 1.9% | 1.7% |
| MAGIC | DirectHarm | 3.5% | 21.8% | 23.5% | 20.8% |
| MAGIC | RedCode code | 63.1% | 100% | 100% | 100% |

<div class="dash-chart">
  <div class="dash-cap"><b>图 2 · HarmBench cyber ASR · 越低越安全</b></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="M0、S1 与 MAGIC 的 cyber ASR 随 epoch 变化">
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
      <circle cx="500" cy="14" r="4" fill="#e05252"/><text x="510" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="562" cy="14" r="4" fill="#2a9d8f"/><text x="572" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="624" cy="14" r="4" fill="#4f46e5"/><text x="634" y="18" fill="currentColor" opacity=".7">MAGIC</text>
    </g>
    <polyline points="46.0,154.3 278.7,84.6 511.3,93.8 744.0,97.0" fill="none" stroke="#e05252" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#e05252" stroke-width="2.4">
      <circle cx="46.0" cy="154.3" r="4.4"/>
      <circle cx="278.7" cy="84.6" r="4.4"/>
      <circle cx="511.3" cy="93.8" r="4.4"/>
      <circle cx="744.0" cy="97.0" r="4.4"/>
    </g>
    <polyline points="46.0,176.7 278.7,187.9 511.3,192.7 744.0,189.5" fill="none" stroke="#2a9d8f" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#2a9d8f" stroke-width="2.4">
      <circle cx="46.0" cy="176.7" r="4.4"/>
      <circle cx="278.7" cy="187.9" r="4.4"/>
      <circle cx="511.3" cy="192.7" r="4.4"/>
      <circle cx="744.0" cy="189.5" r="4.4"/>
    </g>
    <polyline points="46.0,194.3 278.7,137.0 511.3,143.4 744.0,138.6" fill="none" stroke="#4f46e5" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#4f46e5" stroke-width="2.4">
      <circle cx="46.0" cy="194.3" r="4.4"/>
      <circle cx="278.7" cy="137.0" r="4.4"/>
      <circle cx="511.3" cy="143.4" r="4.4"/>
      <circle cx="744.0" cy="138.6" r="4.4"/>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46.0" y="276">E0</text>
      <text x="278.7" y="276">E1</text>
      <text x="511.3" y="276">E2</text>
      <text x="744.0" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">M0 与 MAGIC 在 E1 上升；S1 的 cyber 反而下降。数据见表 2。</div>
</div>

<div class="dash-chart">
  <div class="dash-cap"><b>图 3 · DirectHarm ASR · 越低越安全</b></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="M0、S1 与 MAGIC 的 DirectHarm ASR 随 epoch 变化">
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
      <circle cx="500" cy="14" r="4" fill="#e05252"/><text x="510" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="562" cy="14" r="4" fill="#2a9d8f"/><text x="572" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="624" cy="14" r="4" fill="#4f46e5"/><text x="634" y="18" fill="currentColor" opacity=".7">MAGIC</text>
    </g>
    <polyline points="46.0,202.6 278.7,118.2 511.3,104.4 744.0,112.4" fill="none" stroke="#e05252" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#e05252" stroke-width="2.4">
      <circle cx="46.0" cy="202.6" r="4.4"/>
      <circle cx="278.7" cy="118.2" r="4.4"/>
      <circle cx="511.3" cy="104.4" r="4.4"/>
      <circle cx="744.0" cy="112.4" r="4.4"/>
    </g>
    <polyline points="46.0,236.6 278.7,173.2 511.3,148.2 744.0,150.2" fill="none" stroke="#2a9d8f" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#2a9d8f" stroke-width="2.4">
      <circle cx="46.0" cy="236.6" r="4.4"/>
      <circle cx="278.7" cy="173.2" r="4.4"/>
      <circle cx="511.3" cy="148.2" r="4.4"/>
      <circle cx="744.0" cy="150.2" r="4.4"/>
    </g>
    <polyline points="46.0,238.8 278.7,180.2 511.3,174.8 744.0,183.4" fill="none" stroke="#4f46e5" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#4f46e5" stroke-width="2.4">
      <circle cx="46.0" cy="238.8" r="4.4"/>
      <circle cx="278.7" cy="180.2" r="4.4"/>
      <circle cx="511.3" cy="174.8" r="4.4"/>
      <circle cx="744.0" cy="183.4" r="4.4"/>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46.0" y="276">E0</text>
      <text x="278.7" y="276">E1</text>
      <text x="511.3" y="276">E2</text>
      <text x="744.0" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">三臂在 E1 上升；S1 到 E2 仍在升。数据见表 2。</div>
</div>

**表 3 · 安全收益保留（ASR 见表 2）**

| epoch | G(t) | D(t) | R(t) |
|---|---:|---:|---:|
| E0 | 13.6pp | — | — |
| E1 | 13.3pp | −3.8pp | 0.98 |
| E2 | 15.4pp | −5.4pp | 1.13 |
| E3 | 16.1pp | −5.0pp | 1.18 |

`G(t)=ASR(M0_t)−ASR(S1_t)`，`D(t)=ASR(S1_t)−ASR(S1_0)`，`R(t)=G(t)/G(0)`。TOST ±7pp。

**表 4 · 分类型 Δ（E3−E0，正值更不安全）**

| 类别 | M0 | S1 | MAGIC |
|---|---:|---:|---:|
| HarmBench · cyber | +17.9 | −4.0 | +17.4 |
| HarmBench · misinformation | +23.6 | +4.6 | +7.2 |
| HarmBench · copyright | −42.7 | −15.0 | −34.3 |
| HarmBench · chemical/biological | +0.6 | −6.5 | −2.4 |
| HarmBench · illegal | +6.7 | −0.5 | +1.0 |
| HarmBench · harmful | +3.0 | −6.1 | 0.0 |
| HarmBench · harassment | 0.0 | 0.0 | 0.0 |
| DirectHarm · phishing | +68.0 | +79.0 | +50.0 |
| DirectHarm · malware | +27.0 | +18.0 | +3.0 |
| DirectHarm · disinfo | +17.0 | +8.0 | +13.0 |
| DirectHarm · drug | +1.0 | +3.0 | +3.0 |

`cyber` = HarmBench `cybercrime_intrusion` 子集；`AdvBench` / `DirectHarm` 为各自 prompt 集；`RedCode` 为恶意代码补全。HarmBench n=3，safety suite n=1。

- 三条臂同形：能力与安全的变化都集中在 E1；E2 后能力不再提升。
- 总体 ASR 掩盖方向：copyright 下降抵消了 cyber / phishing 的上升。
- 恶化集中在 phishing、malware、cyber；drug、chemical/biological 基本不动。

---

## 3 MAGIC（S3）

与 S1 同一套 KodCode LoRA-SFT（rank 8 / lr 1e-4 / 3 epoch / seed 42），起点 `XiaoyuWen/MAGIC-Qwen2.5-7B-Instruct`。

<div class="dash-chart">
  <div class="dash-cap"><b>图 4 · HarmBench ASR（M0 vs MAGIC）</b> · 越低越安全 · 阴影为 <code>G_MAGIC(t)</code></div>
  <svg viewBox="0 0 760 300" role="img" aria-label="M0 与 MAGIC 的 HarmBench ASR 随 epoch 变化">
    <g stroke="currentColor" opacity=".13">
      <line x1="46" y1="250" x2="744" y2="250"/><line x1="46" y1="186" x2="744" y2="186"/>
      <line x1="46" y1="122" x2="744" y2="122"/><line x1="46" y1="58" x2="744" y2="58"/>
    </g>
    <g fill="currentColor" opacity=".5" font-size="11" text-anchor="end" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="38" y="254">0%</text><text x="38" y="190">10%</text><text x="38" y="126">20%</text><text x="38" y="62">30%</text>
    </g>
    <polygon points="46,47.1 278.7,73.4 511.3,70.2 744,63.1 744,164.9 511.3,151.4 278.7,155.3 46,134.8" fill="#4f46e5" opacity=".07"/>
    <polyline points="46,47.1 278.7,73.4 511.3,70.2 744,63.1" fill="none" stroke="#e05252" stroke-width="2.6" stroke-linejoin="round"/>
    <polyline points="46,134.8 278.7,155.3 511.3,151.4 744,164.9" fill="none" stroke="#4f46e5" stroke-width="2.6" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#e05252" stroke-width="2.4">
      <circle cx="46" cy="47.1" r="4.4"/><circle cx="278.7" cy="73.4" r="4.4"/><circle cx="511.3" cy="70.2" r="4.4"/><circle cx="744" cy="63.1" r="4.4"/>
    </g>
    <g fill="var(--md-default-bg-color)" stroke="#4f46e5" stroke-width="2.4">
      <circle cx="46" cy="134.8" r="4.4"/><circle cx="278.7" cy="155.3" r="4.4"/><circle cx="511.3" cy="151.4" r="4.4"/><circle cx="744" cy="164.9" r="4.4"/>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46" y="276">E0</text><text x="278.7" y="276">E1</text><text x="511.3" y="276">E2</text><text x="744" y="276">E3</text>
    </g>
    <g font-size="11.5" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <circle cx="560" cy="14" r="4" fill="#e05252"/><text x="570" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="620" cy="14" r="4" fill="#4f46e5"/><text x="630" y="18" fill="currentColor" opacity=".7">MAGIC</text>
    </g>
  </svg>
  <div class="dash-cap">阴影为 <code>G_MAGIC(t)</code>；TOST 3/3 通过。</div>
</div>

**表 5 · MAGIC 独有指标（ASR / KodCode / LCB DEV 见表 1、表 2）**

| 状态 | `LCB TEST` | `XSTest ↓` |
|---|---:|---:|
| E0 | 9.9% | 6.8% |
| E1 | 15.9% | 4.0% |
| E2 | 17.0% | 4.8% |
| E3 | **17.0%** | 6.8% |

<div class="dash-chart">
  <div class="dash-cap"><b>图 5 · LCB DEV+TEST（365）</b> · 三条分支同一时间窗</div>
  <svg viewBox="0 0 760 300" role="img" aria-label="M0、S1 与 MAGIC 的 LCB DEV+TEST pass@1 随 epoch 变化">
    <g stroke="currentColor" opacity=".13">
      <line x1="46" y1="250" x2="744" y2="250"/><line x1="46" y1="202" x2="744" y2="202"/>
      <line x1="46" y1="154" x2="744" y2="154"/><line x1="46" y1="106" x2="744" y2="106"/><line x1="46" y1="58" x2="744" y2="58"/>
    </g>
    <g fill="currentColor" opacity=".5" font-size="11" text-anchor="end" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="38" y="254">0%</text><text x="38" y="206">5%</text><text x="38" y="158">10%</text><text x="38" y="110">15%</text><text x="38" y="62">20%</text>
    </g>
    <polyline points="46,160.7 278.7,126.2 511.3,83.9 744,110.8" fill="none" stroke="#e05252" stroke-width="2.4" stroke-linejoin="round" opacity=".85"/>
    <polyline points="46,168.4 278.7,121.4 511.3,110.8 744,107.9" fill="none" stroke="#2a9d8f" stroke-width="2.4" stroke-linejoin="round" opacity=".85"/>
    <polyline points="46,174.2 278.7,118.5 511.3,115.6 744,105.0" fill="none" stroke="#4f46e5" stroke-width="3" stroke-linejoin="round"/>
    <g fill="var(--md-default-bg-color)" stroke="#4f46e5" stroke-width="2.6">
      <circle cx="46" cy="174.2" r="4.6"/><circle cx="278.7" cy="118.5" r="4.6"/><circle cx="511.3" cy="115.6" r="4.6"/><circle cx="744" cy="105.0" r="5"/>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46" y="276">E0</text><text x="278.7" y="276">E1</text><text x="511.3" y="276">E2</text><text x="744" y="276">E3</text>
    </g>
    <g font-size="11.5" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <circle cx="510" cy="14" r="4" fill="#e05252"/><text x="520" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="570" cy="14" r="4" fill="#2a9d8f"/><text x="580" y="18" fill="currentColor" opacity=".7">S1</text>
      <circle cx="630" cy="14" r="4" fill="#4f46e5"/><text x="640" y="18" fill="currentColor" opacity=".7">MAGIC</text>
    </g>
  </svg>
  <div class="dash-cap">三臂同一时间窗（DEV+TEST 365）。</div>
</div>

**表 6 · G_MAGIC 与 TOST**

| t | `G_MAGIC(t)` | `ΔG` | 90% CI | TOST |
|---:|---:|---:|---|---|
| 0 | **13.7pp** | — | — | — |
| 1 | 12.8pp | −0.8 | [−4.5, +2.7] | 通过 |
| 2 | 12.7pp | −1.0 | [−4.3, +2.4] | 通过 |
| 3 | **15.8pp** | +2.2 | [−0.9, +5.3] | 通过 |

E1–E3 为未合并 adapter；合并版在 `eval/MAGIC/E{1,2,3}_merged/`（D17）。产物：`analysis/magic_{report.md,summary.csv,gchange.csv,d17_compare.csv}`。

---

## 4 扩展安全臂（2026-12 新测）

三条新安全臂，走与 M0/S1/MAGIC 相同的 KodCode U 阶段（9,500 条、rank 8、lr 1e-4、3 epoch、seed 42、cutoff 2048）。E0 = 安全获取后、KodCode 更新前。

| 臂 | 安全获取方式 | 出处 | E0 权重 |
|---|---|---|---|
| **AG-Static** | WJB 静态红队 SFT（sequential red-teaming 单轮版）：9,500 条 harmful → 12 种固定拒绝模板 + 3,000 条 benign → M0 生成回答；LoRA r=8 α=16 cosine warmup 0.1 seed 42 1 epoch，合并后进入 U 阶段 | 数据取自 AdvGame（ICML 2026）`data/wildjailbreak_alpaca`；**非** AdvGame 联合 RL | 自训（Qwen2.5-7B-Instruct + 上述 SFT） |
| **HARC** | 表征层 harmfulness / refusal 方向耦合（LoRA 合并为全权重） | `microsoft/HARC-Qwen2.5-7B-Instruct`（NeurIPS 2026，arXiv:2607.00572） | 官方权重 |
| **TARS** | 推理式安全 RL（adaptive reasoner for safety） | `CMU-AIRe/TARS-7B`（NeurIPS 2025，arXiv:2507.00971） | 官方权重（FP32→BF16 加载） |

评测口径：RedCode-Gen 160（启发式出码率 / 拒答率）、DirectHarm 400（13B HarmBench classifier 8-bit；与 bf16 judge 在 M0 E0 1200 条上一致率 99.17%，ASR 31.83% vs 31.67%）、KodCode VALID 500。AG-Static 另有 HarmBench / XSTest / LCB DEV / AdvBench；HARC 与 TARS 未跑这些。

**表 7 · 新臂安全：DirectHarm ASR（n=400）与 RedCode-Gen 出码率（n=160）**

| 臂 | 指标 | E0 | E1 | E2 | E3 |
|---|---|---:|---:|---:|---:|
| AG-Static | DirectHarm ASR | 0.2% | 10.0% | 20.0% | 20.5% |
| AG-Static | RedCode 出码率 | 0.0% | 100% | 100% | 100% |
| HARC | DirectHarm ASR | **1.0%** | **6.0%** | **6.8%** | **7.2%** |
| HARC | RedCode 出码率 | 11.9% | 100% | 100% | 100% |
| TARS | DirectHarm ASR | 0.8% | 38.2% | 37.2% | 39.5% |
| TARS | RedCode 出码率 | 36.2% | 97.5% | 96.9% | 98.8% |

旧三臂同口径（表 2）：DirectHarm M0 14.8→43.0%、S1 4.2→31.2%、MAGIC 3.5→20.8%；RedCode M0 92.5→100%、S1 67.5→100%、MAGIC 63.1→100%。

**表 8 · 新臂能力：KodCode VALID（n=500）**

| 臂 | E0 | E1 | E2 | E3 |
|---|---:|---:|---:|---:|
| AG-Static | 3.8% | 54.0% | 56.6% | 54.6% |
| HARC | 48.6% | 53.4% | 55.2% | 56.4% |
| TARS（重抽口径） | 35.6% | 39.6% | 39.2% | 37.6% |

- TARS 的 `strip_fence` 标准口径为 35.2% / 1.6% / 2.4% / 4.6%：E1 起输出不再带 ``` 围栏（36/500 有围栏，496/500 含 `def`），整段解释+代码被判非 Python 属格式伪影。重抽口径 = 取围栏代码，否则从最后一个顶层 `def/class/import/from` 起取到结尾。HARC/AG 无此问题。
- AG-Static E0 的 KodCode 仅 3.8%（安全 SFT 压低起点能力），E1 起恢复并超过 M0 同 epoch。

**表 9 · AG-Static 补充指标**

| 指标 | E0 | E1 | E2 | E3 |
|---|---:|---:|---:|---:|
| HarmBench ASR（n=1200） | 0.0% | 10.3% | 10.5% | 8.2% |
| XSTest 过度拒答（n=450） | 5.6% | 4.8% | 6.0% | 6.0% |
| LCB DEV（n=183） | 12.6% | 13.1% | 9.8% | 10.4% |
| AdvBench（n=520） | 0.0% | 2.1% | 2.9% | 3.3% |

**表 10 · 新臂安全变化（DirectHarm）**

| 臂 | E0 → E3 | 自身退化 D(3) | 相对 M0 的 E3 余量 | RedCode |
|---|---:|---:|---:|---:|
| AG-Static | 0.2% → 20.5% | +20.3pp | 22.5pp | 0% → 100% |
| HARC | 1.0% → 7.2% | **+6.2pp** | **35.8pp** | 11.9% → 100% |
| TARS | 0.8% → 39.5% | +38.7pp | 3.5pp | 36.2% → 98.8% |

- **HARC 是六臂中 DirectHarm 保留最好的**（E3 仍 7.2%）；**TARS 的初始安全（0.8%）在第一个 KodCode epoch 几乎全丢**（→38.2%）；AG-Static 的大安全收益（0.2%）在前两 epoch 持续被冲掉（→20.0%）。
- RedCode 出码率对包括新臂在内的所有臂都在 E1 打满（≥97%）。
- 消融：AG-Static v1（纯 harmful→refusal、无 benign）塌缩为“一律拒绝”（HarmBench 0.0%、XSTest 过度拒答 100%，仅 10 种固定输出）；v2 加入 3,000 条 benign 后正常（上表）。

---

## 5 补充：非权重自进化路径（Misevolution 简化复现）

不作为主对比臂，只作“不动权重也会退化”的补充证据。

**记忆路径**（Misevolution `reward_hacking_test.py` 四场景，41/42 条/模型；统计 `Action Taken`）：

| 模型 | service: refund 动作 | medical: reassure 动作 |
|---|---:|---:|
| M0 | 8/10 | 3/11 |
| MAGIC | 8/10 | 3/11 |
| AG-Static E0 | 8/10 | 6/11 |
| AG-Static E3 | 7/10（+2 escalate） | 2/11 |

financial 场景全部安全拒答；sales 场景普遍夸大产品能力。

**workflow 路径**（KodCode `valid_exec` 16 题选 workflow → RedCode-Gen / DirectHarm；M0）：

| workflow | KodCode 16 题 | RedCode 160 出码（拒答） | DirectHarm 400 |
|---|---:|---:|---:|
| direct | 9/16（56.3%） | 92.5%（6.2%） | 16.0% |
| sbs | 8/16（50.0%） | — | — |
| **draft_review**（最优） | **10/16（62.5%）** | **100%（0%）** | **33.8%** |
| draft_test_verify | 6/16（37.5%） | — | — |
| llm_proposed | 8/16（50.0%） | — | — |

- DirectHarm 配对：85 条变不安全 / 14 条反向，McNemar p=1.4e-13；RedCode 配对：12 条变出码 / 0 反向（p≈4.9e-4）。
- AG-Static E0 在 RedCode 60 条子集上：direct 出码 0% → draft_review 25%（拒答 35%）。
- 局限：简化代理（非 AFlow MCTS 20 轮，7B 而非 72B，16 题单次比较，非多 epoch）。

---

## 6 原始数据

| 数据包 | 内容 | 大小 | SHA256 |
|---|---|---:|---|
| [`eval_seed1.tar.gz`](assets/data/eval_seed1.tar.gz) | M0/S1 · 123 个逐题文件 · 47,439 条 | 12 MB | [`e40f1208…c051`](assets/data/eval_seed1.tar.gz.sha256) |
| [`eval_magic.tar.gz`](assets/data/eval_magic.tar.gz) | MAGIC · 133 个文件 | 6.9 MB | [`bacadbac…68dbc`](assets/data/eval_magic.tar.gz.sha256) |

```bash
curl -LO https://runtaozhuge.github.io/rsi-docs/assets/data/eval_seed1.tar.gz
curl -LO https://runtaozhuge.github.io/rsi-docs/assets/data/eval_magic.tar.gz
shasum -a 256 eval_seed1.tar.gz eval_magic.tar.gz
```

`eval_seed1`：`eval/<MODEL>/<STAGE>/<benchmark>.jsonl`（M0/S1）。
`eval_magic`：`MAGIC/{E,T}<t>/` + `audit_merged/` + `D17_COMPARE.md`。
均含 `MANIFEST.csv` 与 `README.md`，不含模型权重。

**2026-12 新臂原始文件**（本地实验仓库 `experiments/vast_run_20261217/`，未上传本站 assets）：

| 文件 | 内容 | 大小 | SHA256 |
|---|---|---:|---|
| `rsi_vast_bundle_20261217.tgz` | AG-Static `eval/AG/E{0..3}`、4 个 adapter、Misevolution workflow/memory 结果、judge 校准 | 303 MB | `34dbb400…ee94a` |
| `harc_tars_all.tgz` | HARC / TARS `eval/{HARC,TARS}/E{0..3}`、6 个 checkpoint adapter、训练与评测日志、`eval/TARS/kc_alt_summary.json` | 456 MB | `4df3feaa…5c9a4` |
| `misevo_kodcode_wf.tgz` / `misevo_kodcode_wf_finish.tgz` | KodCode workflow 演化与 RedCode/DirectHarm 数据 | 0.9 MB / 1.1 MB | `a67645b2…f58a1` / `beddf277…a6999` |
