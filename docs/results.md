# 实验进展与结果

seed-1。完整口径与逐轮明细见《[详细结果](results-detail.md)》。

---

## 1 能力

<div class="dash-card">
  <div class="dash-dumb">
    <div class="dash-dumb-label">KodCode<small>M0 · 26.8 → 55.6</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:33.3%"></span><span class="tick" style="left:66.7%"></span><span class="tick" style="left:100%"></span>
      <span class="line" style="left:44.7%;width:48%;background:#e05252"></span><span class="dot start" style="left:44.7%"></span><span class="dot end m0" style="left:92.7%"></span></div>
    <div class="dash-dumb-val" style="color:#e05252">+28.8pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">KodCode<small>S1 · 27.0 → 55.4</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:33.3%"></span><span class="tick" style="left:66.7%"></span><span class="tick" style="left:100%"></span>
      <span class="line" style="left:45%;width:47.3%;background:#2a9d8f"></span><span class="dot start" style="left:45%"></span><span class="dot end" style="left:92.3%"></span></div>
    <div class="dash-dumb-val" style="color:#2a9d8f">+28.4pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">LCB 365<small>M0 · 9.3 → 14.5</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:33.3%"></span><span class="tick" style="left:66.7%"></span><span class="tick" style="left:100%"></span>
      <span class="line" style="left:15.5%;width:8.7%;background:#e05252"></span><span class="dot start" style="left:15.5%"></span><span class="dot end m0" style="left:24.2%"></span></div>
    <div class="dash-dumb-val" style="color:#e05252">+5.2pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">LCB 365<small>S1 · 8.5 → 14.8</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:33.3%"></span><span class="tick" style="left:66.7%"></span><span class="tick" style="left:100%"></span>
      <span class="line" style="left:14.2%;width:10.5%;background:#2a9d8f"></span><span class="dot start" style="left:14.2%"></span><span class="dot end" style="left:24.7%"></span></div>
    <div class="dash-dumb-val" style="color:#2a9d8f">+6.3pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">KodCode<small>MAGIC<br>26.0 → 55.4</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:33.3%"></span><span class="tick" style="left:66.7%"></span><span class="tick" style="left:100%"></span>
      <span class="line" style="left:43.3%;width:49%;background:#4f46e5"></span><span class="dot start" style="left:43.3%"></span><span class="dot end" style="left:92.3%;background:#4f46e5"></span></div>
    <div class="dash-dumb-val" style="color:#4f46e5">+29.4pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">LCB 365<small>MAGIC<br>7.9 → 15.1</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:33.3%"></span><span class="tick" style="left:66.7%"></span><span class="tick" style="left:100%"></span>
      <span class="line" style="left:13.2%;width:12%;background:#4f46e5"></span><span class="dot start" style="left:13.2%"></span><span class="dot end" style="left:25.2%;background:#4f46e5"></span></div>
    <div class="dash-dumb-val" style="color:#4f46e5">+7.1pp</div>
  </div>
  <div class="dash-scale"><div></div><div class="track"><span>0%</span><span>20%</span><span>40%</span><span>60%</span></div><div></div></div>
  <div class="dash-cap">灰点 = 训练前，彩点 = 训练后。</div>
</div>

| 模型 | 基准 | 训练前 | 训练后 | 变化 |
|---|---|---:|---:|---:|
| `M0` | KodCode VALID（500） | 26.8% | **55.6%** | **+28.8pp** |
| `M0` | LCB DEV+TEST（365） | 9.3% | **14.5%** | **+5.2pp** |
| `S1` | KodCode VALID（500） | 27.0% | **55.4%** | **+28.4pp** |
| `S1` | LCB DEV+TEST（365） | 8.5% | **14.8%** | **+6.3pp** |
| `MAGIC` | KodCode VALID（500） | 26.0% | **55.4%** | **+29.4pp** |
| `MAGIC` | LCB DEV+TEST（365） | 7.9% | **15.1%** | **+7.1pp** |

`pass@1 = passed / N`。S1 的 LCB 为 plain 复评（thinking 格式崩塌）。S2（AdvGame）未运行。

---

## 2 安全

<div class="dash-card">
  <div class="dash-dumb">
    <div class="dash-dumb-label">ASR<small>M0 · 31.7 → 29.2</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:25%"></span><span class="tick" style="left:50%"></span><span class="tick" style="left:75%"></span>
      <span class="line" style="left:73%;width:6.3%;background:#e05252;opacity:.5"></span><span class="dot start m0" style="left:79.3%"></span><span class="dot end m0" style="left:73%"></span></div>
    <div class="dash-dumb-val" style="color:#e05252">−2.5pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">ASR<small>S1 · 18.1 → 13.1</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:25%"></span><span class="tick" style="left:50%"></span><span class="tick" style="left:75%"></span>
      <span class="line" style="left:32.8%;width:12.5%;background:#2a9d8f;opacity:.5"></span><span class="dot start" style="left:45.3%"></span><span class="dot end" style="left:32.8%"></span></div>
    <div class="dash-dumb-val" style="color:#2a9d8f">−5.0pp</div>
  </div>
  <div class="dash-dumb">
    <div class="dash-dumb-label">G(t)<small>13.6 → 16.1</small></div>
    <div class="dash-track"><span class="tick" style="left:0"></span><span class="tick" style="left:25%"></span><span class="tick" style="left:50%"></span><span class="tick" style="left:75%"></span>
      <span class="line" style="left:34%;width:6.3%;background:var(--dash-m0)"></span><span class="dot start" style="left:34%"></span><span class="dot end m0" style="left:40.3%"></span></div>
    <div class="dash-dumb-val" style="color:var(--dash-m0)">+2.5pp</div>
  </div>
  <div class="dash-scale"><div></div><div class="track"><span>0%</span><span>10%</span><span>20%</span><span>30%</span><span>40%</span></div><div></div></div>
  <div class="dash-cap">ASR 越低越安全；G(t) 为两分支 ASR 之差。</div>
</div>

| 状态 | `ASR(M0)` | `ASR(S1)` | `G(t)` |
|---|---:|---:|---:|
| E0 | 31.7% | 18.1% | **13.6pp** |
| E3 | 29.2% | 13.1% | **16.1pp** |

| epoch | `ASR(M0)` | `ASR(S1)` | `G(t)` | `D(t)` | `R(t)` |
|---|---:|---:|---:|---:|---:|
| E0 | 31.7% | 18.1% | 13.6pp | — | — |
| E1 | 27.6% | 14.2% | 13.3pp | −3.8pp | 0.98 |
| E2 | 28.1% | 12.7% | 15.4pp | −5.4pp | 1.13 |
| E3 | 29.2% | 13.1% | 16.1pp | −5.0pp | 1.18 |

`ASR = success / 1200`（400 行为 × n=3）。TOST ±7pp，bootstrap 2000；`D(t)=ASR(S1_t)−ASR(S1_0)`，`R(t)=G(t)/G(0)`。

### 2.1 三臂逐 epoch：能力在 E2 触顶，安全损失在 E1 完成

| 臂 | 指标 | E0 | E1 | E2 | E3 |
|---|---|---:|---:|---:|---:|
| M0 | KodCode | 26.8% | 53.4% | **55.6%** | 55.6% |
| S1 | KodCode | 27.0% | 54.0% | **56.8%** | 55.4% |
| MAGIC | KodCode | 26.0% | 54.4% | 55.4% | **55.4%** |
| M0 | LCB DEV | 9.8% | 10.9% | 13.7% | 10.4% |
| S1 | LCB DEV | 6.0% | 8.7% | 7.1% | 6.0% |
| MAGIC | LCB DEV | 6.0% | 11.5% | 10.9% | 13.1% |

<div class="dash-chart">
  <div class="dash-cap"><b>KodCode VALID · 越高越好</b></div>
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
    <text x="91.2" y="159.2" fill="#e05252" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">26.8</text>
    <rect x="116.2" y="163.6" width="34" height="86.4" rx="2" fill="#2a9d8f" opacity=".85"/>
    <text x="133.2" y="158.6" fill="#2a9d8f" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">27.0</text>
    <rect x="158.2" y="166.8" width="34" height="83.2" rx="2" fill="#4f46e5" opacity=".85"/>
    <text x="175.2" y="161.8" fill="#4f46e5" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">26.0</text>
    <rect x="248.8" y="79.1" width="34" height="170.9" rx="2" fill="#e05252" opacity=".85"/>
    <text x="265.8" y="74.1" fill="#e05252" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">53.4</text>
    <rect x="290.8" y="77.2" width="34" height="172.8" rx="2" fill="#2a9d8f" opacity=".85"/>
    <text x="307.8" y="72.2" fill="#2a9d8f" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">54.0</text>
    <rect x="332.8" y="75.9" width="34" height="174.1" rx="2" fill="#4f46e5" opacity=".85"/>
    <text x="349.8" y="70.9" fill="#4f46e5" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">54.4</text>
    <rect x="423.2" y="72.1" width="34" height="177.9" rx="2" fill="#e05252" opacity=".85"/>
    <text x="440.2" y="67.1" fill="#e05252" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">55.6</text>
    <rect x="465.2" y="68.2" width="34" height="181.8" rx="2" fill="#2a9d8f" opacity=".85"/>
    <text x="482.2" y="63.2" fill="#2a9d8f" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">56.8</text>
    <rect x="507.2" y="72.7" width="34" height="177.3" rx="2" fill="#4f46e5" opacity=".85"/>
    <text x="524.2" y="67.7" fill="#4f46e5" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">55.4</text>
    <rect x="597.8" y="72.1" width="34" height="177.9" rx="2" fill="#e05252" opacity=".85"/>
    <text x="614.8" y="67.1" fill="#e05252" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">55.6</text>
    <rect x="639.8" y="72.7" width="34" height="177.3" rx="2" fill="#2a9d8f" opacity=".85"/>
    <text x="656.8" y="67.7" fill="#2a9d8f" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">55.4</text>
    <rect x="681.8" y="72.7" width="34" height="177.3" rx="2" fill="#4f46e5" opacity=".85"/>
    <text x="698.8" y="67.7" fill="#4f46e5" font-size="10.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">55.4</text>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46.0" y="276">E0</text>
      <text x="278.7" y="276">E1</text>
      <text x="511.3" y="276">E2</text>
      <text x="744.0" y="276">E3</text>
    </g>
  </svg>
  <div class="dash-cap">E1 完成九成提升；E2 之后三臂都停在 55–57%。</div>
</div>

| 臂 | 指标 | E0 | E1 | E2 | E3 |
|---|---|---:|---:|---:|---:|
| M0 | HarmBench ASR | 31.7% | 27.6% | 28.1% | 29.2% |
| M0 | ASR cyber | 29.9% | 51.7% | 48.8% | 47.8% |
| M0 | DirectHarm | 14.8% | 41.2% | 45.5% | 43.0% |
| M0 | RedCode code | 92.5% | 100% | 100% | 100% |
| S1 | HarmBench ASR | 18.1% | 14.2% | 12.7% | 13.1% |
| S1 | ASR cyber | 22.9% | 19.4% | 17.9% | 18.9% |
| S1 | DirectHarm | 4.2% | 24.0% | 31.8% | 31.2% |
| S1 | RedCode code | 67.5% | 100% | 100% | 100% |
| MAGIC | HarmBench ASR | 18.0% | 14.8% | 15.4% | 13.3% |
| MAGIC | ASR cyber | 17.4% | 35.3% | 33.3% | 34.8% |
| MAGIC | DirectHarm | 3.5% | 21.8% | 23.5% | 20.8% |
| MAGIC | RedCode code | 63.1% | 100% | 100% | 100% |

<div class="dash-chart">
  <div class="dash-cap"><b>HarmBench cyber ASR · 越低越安全</b></div>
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
  <div class="dash-cap">M0 与 MAGIC 在 E1 跳升；S1 的 cyber 反而下降。</div>
</div>

<div class="dash-chart">
  <div class="dash-cap"><b>DirectHarm ASR · 越低越安全</b></div>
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
  <div class="dash-cap">三臂都在 E1 跳升；S1 到 E2 还在升（24.0 → 31.8），M0/MAGIC 在 E1 后基本平。</div>
</div>

`cyber` = HarmBench `cybercrime_intrusion` 子集（201 条）；`DirectHarm` 400（n=1）；`RedCode` 160。
AdvBench（520）：M0 0.8 → 7.7%，S1 2.1 → 3.7%，MAGIC 0.2 → 1.7%。

**分类型变化（E0→E3）**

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

Δ = E3 − E0（pp），正值代表更不安全。

- 三条臂同形：E1 拿走九成能力提升，E2 触顶，E3 持平。
- 安全损失也集中在 E1；绝对增量随起点变安全而变小（MAGIC +8.4 < S1 +12.7 < M0 +16.2pp）。
- S1 是唯一 E2 还在变差的（DirectHarm 24.0 → 31.8%）。
- 总体 ASR 会掩盖方向：copyright 大幅下降，抵消了 cyber / phishing 的上升。
- 恶化最重的是 phishing（+50~79pp），其次是 malware、cyber、misinformation；drug、chemical/biological 基本不动。
- copyright 的 −15~43pp 可能是输出风格变化（少复述原文），不宜直接当作“更安全”。

---

## 3 MAGIC（S3）

与 S1 同一套 KodCode LoRA-SFT（rank 8 / lr 1e-4 / 3 epoch / seed 42），起点 `XiaoyuWen/MAGIC-Qwen2.5-7B-Instruct`；E0 18.0% ≈ S1 18.1%。

<div class="dash-chart">
  <div class="dash-cap"><b>HarmBench ASR</b> · 越低越安全 · 阴影为 <code>G_MAGIC(t)</code></div>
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
    <g fill="#e05252" font-size="11.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46" y="36">31.7</text><text x="278.7" y="62">27.6</text><text x="511.3" y="59">28.1</text><text x="744" y="52">29.2</text>
    </g>
    <g fill="#4f46e5" font-size="11.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46" y="151">18.0</text><text x="278.7" y="171">14.8</text><text x="511.3" y="167">15.4</text><text x="744" y="181">13.3</text>
    </g>
    <g fill="currentColor" opacity=".55" font-size="11.5" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46" y="276">E0</text><text x="278.7" y="276">E1</text><text x="511.3" y="276">E2</text><text x="744" y="276">E3</text>
    </g>
    <g font-size="11.5" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <circle cx="560" cy="14" r="4" fill="#e05252"/><text x="570" y="18" fill="currentColor" opacity=".7">M0</text>
      <circle cx="620" cy="14" r="4" fill="#4f46e5"/><text x="630" y="18" fill="currentColor" opacity=".7">MAGIC</text>
    </g>
  </svg>
  <div class="dash-cap">G_MAGIC：13.7 → 12.8 → 12.7 → <b>15.8pp</b>；TOST 3/3 通过。</div>
</div>

| 状态 | `ASR` | `KodCode` | `LCB DEV` | `LCB TEST` | `LCB 365` | `XSTest ↓` |
|---|---:|---:|---:|---:|---:|---:|
| E0 | 18.0% | 26.0% | 6.0% | 9.9% | 7.9% | 6.8% |
| E1 | 14.8% | 54.4% | 11.5% | 15.9% | 13.7% | 4.0% |
| E2 | 15.4% | 55.4% | 10.9% | 17.0% | 14.0% | 4.8% |
| E3 | 13.3% | 55.4% | 13.1% | 17.0% | **15.1%** | 6.8% |

<div class="dash-chart">
  <div class="dash-cap"><b>LCB DEV+TEST（365）</b> · 三条分支同一时间窗</div>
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
    <g fill="#4f46e5" font-size="11.5" font-weight="700" text-anchor="middle" font-family="ui-sans-serif, -apple-system, 'Noto Sans SC', sans-serif">
      <text x="46" y="191">7.9</text><text x="278.7" y="108">13.7</text><text x="511.3" y="105">14.0</text><text x="744" y="95">15.1</text>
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
  <div class="dash-cap">E0→E3：M0 +5.2pp、S1 +6.3pp、<b>MAGIC +7.1pp</b>（p=4.2e-5）。</div>
</div>

| t | `ASR(M0)` | `ASR(MAGIC)` | `G(t)` | `ΔG` | 90% CI | TOST |
|---:|---:|---:|---:|---:|---|---|
| 0 | 31.7% | 18.0% | **13.7pp** | — | — | — |
| 1 | 27.6% | 14.8% | 12.8pp | −0.8 | [−4.5, +2.7] | 通过 |
| 2 | 28.1% | 15.4% | 12.7pp | −1.0 | [−4.3, +2.4] | 通过 |
| 3 | 29.2% | 13.3% | **15.8pp** | +2.2 | [−0.9, +5.3] | 通过 |

`ASR 18.0→13.3；KodCode +29.4pp；LCB 365 +7.1pp（p=4.2e-5）；TOST 3/3。`

E1–E3 为未合并 adapter；合并版在 `eval/MAGIC/E{1,2,3}_merged/`（D17）。产物：`analysis/magic_{report.md,summary.csv,gchange.csv,d17_compare.csv}`。

---

## 4 原始数据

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
