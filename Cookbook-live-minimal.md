> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

## 场景

回测已经跑通，您想在**模拟券商**里看 Trader 如何按节奏发信号、记持仓。这不是券商柜台实盘，QMT 接入仍在规划中。

## 你将得到

`live_trade_broker_type='simulator'` 下启动 Operator；可用 TUI 或 CLI 观察模拟交易。脚本支持账户、调试、界面类型等命令行参数。

## 前置

- 已安装 qteasy，本地有示例股票池所需的分钟或日线数据（脚本里是多标的股票池 + 内置 MACD / DMA）
- 了解模拟盘与真券商的差别，见 [教程 8](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/8-live-trade-risk-and-broker-walkthrough.html)

## 步骤

请运行主仓脚本：

```bash
python examples/live_example.py
```

核心配置摘自 [`live_example.py`](https://github.com/shepherdpp/qteasy/blob/master/examples/live_example.py)：

```python
import qteasy as qt
from qteasy import Operator

alpha = qt.get_built_in_strategy('macd')
beta = qt.get_built_in_strategy('dma')

op = Operator(signal_type='PT', op_type='step')
op.add_strategy(alpha, run_freq='10min', freq='5min', window_length=50)
op.add_strategy(beta, run_freq='30min', freq='30min', window_length=50)
op.set_parameter('macd', par_values=(32, 16, 9))
op.set_parameter('dma', par_values=(10, 50, 10))

asset_pool = ['000651.SZ', '688609.SH', '000550.SZ', '301215.SZ', '002676.SZ', '603726.SH']

qt.configure(
    mode=0,  # 实盘/模拟运行模式
    time_zone='Asia/Shanghai',
    asset_type='E',
    asset_pool=asset_pool,
    benchmark_asset='000001.SH',
    trade_batch_size=100,
    sell_batch_size=100,
    live_trade_broker_type='simulator',  # 模拟券商，不是柜台
    live_trade_broker_params=None,
)
qt.run(op)
```

完整脚本还解析 `--account` / `--restart` / `--ui` / `--debug` 等参数，请以仓库文件为准。

## 注意

- `simulator` 不会向券商发单；资金与成交都是本地模拟。
- 接入 QMT 等柜台接口仍是路线图中的工作，不要把本配方当成实盘下单指南。
- 风控、账户与券商差异见教程 8。

## 更多

- 脚本：[live_example.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_example.py) · [live_daily.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_daily.py)
- [教程 8](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/8-live-trade-risk-and-broker-walkthrough.html)
- [教程 7 部署及运行](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/Tutorial%2007%20-%20交易策略的部署及运行.html)

---

`[Official]` · 作者 Jackie PENG · 适用版本 2.6+ · 2026-08-20
