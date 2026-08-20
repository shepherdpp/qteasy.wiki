> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

## 场景

本地已经按教程 2.0 准备了最小数据集，您想**先玩面板、出图、看组合曲线**，还不打算写 `Operator` 策略。

## 你将得到

对三只股票 + 沪深 300 跑通 `get_kline` → 研究向预设 / zscore / 组合对比。脚本结束时打印关键步骤。

## 前置

- 已安装 qteasy
- 已按 [教程 2.0 最小数据集](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.0-get-data.html) 下载交易日历、指数/股票日线（默认区间 2022 年，标的 `000001.SZ`、`600519.SH`、`300750.SZ`、基准 `000300.SH`）
- 无 GUI 时把脚本里的出图关掉即可

## 步骤

请直接运行主仓脚本，不要在 Wiki 里复制整份实现：

```bash
python examples/data_playground_e2e.py
```

脚本会先用 `get_kline` 探活基准；若本地没有数据，会抛出英文提示，要求先做 2.0 的 `refill_data_source`。核心取数如下（摘自脚本）：

```python
import qteasy as qt

shares = ['000001.SZ', '600519.SH', '300750.SZ', '000300.SH']
hp = qt.get_kline(
    shares=shares,
    start='20220101',
    end='20221231',
    freq='d',
    as_panel=True,  # 返回 HistoryPanel，而不是 DataFrame 字典
)
print(hp.shape, hp.htypes)
```

## 注意

`HistoryPanel.portfolio` / `cum_return` 等是**研究向**工具，不含交易费用、交割、最小下单量。要评价策略请转到 [教程 3](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/3-start-first-strategy.html) 或配方 [沪深300 + DMA 回测](Cookbook-dma-hs300)。

## 更多

- 脚本：[data_playground_e2e.py](https://github.com/shepherdpp/qteasy/blob/master/examples/data_playground_e2e.py)
- [教程 2.4](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.4-historypanel-basics.html) · [教程 2.5](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.5-historypanel-data-analysis.html)

---

`[Official]` · 作者 Jackie PENG · 适用版本 2.6+ · 2026-08-20
