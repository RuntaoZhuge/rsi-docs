# rsi-docs

研究文档站：**通过安全对齐（含动态安全自我进化）获得的防御收益，在后续正常能力微调（KodCode LoRA-SFT）中能否持续保留？**

站点地址：<https://runtaozhuge.github.io/rsi-docs/>

## 站点结构

| 页面 | 文件 | 内容 |
|---|---|---|
| 概览 | `docs/index.md` | 核心研究问题、5 条主要发现、六臂结果速览 |
| 研究问题与协议 | `docs/method.md` | 六臂来源、统一 U 阶段协议、评测基准口径与核心文献 |
| 实验结果 | `docs/results.md` | 六臂能力/安全逐 epoch 数据、分类型退化、收益保留、Misevolution 补充、局限与数据归档 |
| 机制分析 | `docs/mechanism.md` | HARC 权重/表征/读出/Steering 因果定位与六臂 RedCode-Gen 严格静态审计 |

## 本地预览与构建

```bash
python3 -m pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
mkdocs build --strict # 与 CI 相同的构建方式，输出到 site/
```

## 发布

推送到 `main` 后由 GitHub Actions（`.github/workflows/deploy.yml`）构建并发布至 GitHub Pages。
