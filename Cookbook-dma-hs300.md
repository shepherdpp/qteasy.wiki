> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

## 场景

您已经能下载数据，想用**内置 DMA** 对沪深 300 做一次择时回测，看到报告和可视化图。

## 你将得到

`qt.run(op, mode=1)` 输出回测报告；`visual=True` 时弹出（或保存）可视化结果。

## 前置

- 已 `pip install qteasy`，已配置 Tushare Token
- 本地已有 `trade_calendar`、`index_basics`、`index_daily`（000300.SH，建议覆盖回测区间再留一些预热数据）
- 完整内置策略需要 TA-Lib；若 DMA 不可用，见 [排障：安装 TA-Lib](Troubleshooting)

## 步骤

摘自 [快速上手 · 一分钟跑通](https://qteasy.readthedocs.io/zh-cn/latest/getting_started.html)：

```python
import qteasy as qt

# 若尚未下载指数日线，先 refill（区间按需要调整）
qt.refill_data_source(tables=['trade_calendar', 'index_basics'])
qt.refill_data_source(
    tables=['index_daily'],
    start_date='20140101',
    end_date='20241231',
    symbols=['000300.SH'],
)

qt.configure(
    asset_pool='000300.SH',  # 交易标的：沪深300
    asset_type='IDX',
    invest_cash_amounts=[100000],  # 初始资金十万元
    invest_start='20150101',
    invest_end='20241231',
    cost_rate_buy=0.0003,
    cost_rate_sell=0.0001,
    visual=True,  # 输出回测可视化
    trade_log=True,
)
op = qt.Operator(strategies='dma')
op.set_parameter('dma', par_values=(20, 60, 10))  # 短均线、长均线、DMA 周期
res = qt.run(op, mode=1)  # mode=1：历史回测
```

## 注意

回测起点之前需要额外历史数据，供均线等窗口预热，不要让 `refill` 的起点等于 `invest_start`。费用、交割与研究向 `portfolio()` 不是一回事。

## 更多

- [快速上手](https://qteasy.readthedocs.io/zh-cn/latest/getting_started.html)
- [教程 1](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/1-get-started.html) · [教程 3](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/3-start-first-strategy.html)
- [内置策略](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/4-build-in-strategies.html)

---

`[Official]` · 作者 Jackie PENG · 适用版本 2.6+ · 2026-08-20
