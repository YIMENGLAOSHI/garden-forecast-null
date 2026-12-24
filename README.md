# J2 预测类主张零模型协议 · 千界花园（J 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-forecast-null/commits/main) · **千界花园 J2 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

任何预测主张必须先跑赢 **persistence / seasonal_naive / drift** 三个天真基线，否则没有讨论价值；判零入 H9。sindy-null 代理对照在预测任务上的同构。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：不立 —— naive 基线是教科书内容，属现有技术

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 预测类主张零模型协议 |
| 所属体系 | 千界花园 J2 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 44 次提交 / 2026-12-12 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `naive_baselines.py`：persistence / seasonal-naive / drift 三条天真基线 |
| `docs/` | 判据协议 v1、立项说明书、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/naive_baselines.py --selftest

# 对一条历史序列给出三条基线的预测
python3 tools/naive_baselines.py --series 1,2,3,4,5,6,7,8,9,10 --horizon 3
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-leakcheck](https://github.com/YIMENGLAOSHI/garden-leakcheck) | 泄露检查前置门 |
| [garden-baserate](https://github.com/YIMENGLAOSHI/garden-baserate) | 基率披露强制 |
| [garden-cea](https://github.com/YIMENGLAOSHI/garden-cea) | 产能/成本预测主张的应用域（须过本线零模型） |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
