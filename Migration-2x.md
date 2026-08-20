> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

从 1.x 升到 2.x，请先读完整指引：[QTEASY 2.0 版本迁移](https://qteasy.readthedocs.io/zh-cn/latest/qteasy_2_migration_guide.html)。

下面只列最容易踩的几条，细节以迁移指引与当前 API 文档为准。

## 策略参数改用 `Parameter`

2.0 用 `Parameter` 描述可调参数，并为不同标的设置不同取值。旧式「一组数字塞进策略」的写法需要按迁移指引改。

## 策略里用 `get_data` 取窗口

自定义策略在 `realize()` 中通过 `get_data(dtype_id)` 取**当时可见**的数据窗口，不要自己去切「未来」K 线。概念见 [教程 3](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/3-start-first-strategy.html) 与 [策略如何声明与使用数据](https://qteasy.readthedocs.io/zh-cn/latest/design/03-data-in-strategies.html)。

## 三个配置键已删除

`maximize_cash_usage`、`benchmark_asset_type`、`benchmark_dtype` 已从内置配置移除。请从 `qteasy.cfg` 和 `qt.configure(...)` 中删掉它们；基准只保留 `benchmark_asset`。见迁移指引「已移除或变更的配置参数」。

## DataType：宽名与完整 id

日常可以写 `close`，需要消歧时写 `close_E_d` 或同时给出 `asset_type` / `freq`。检索用 `qt.find_history_data`。清单与概念见 [DataType 概念章](https://qteasy.readthedocs.io/zh-cn/latest/manage_data/02.%20datatypes.html)。

## 宏观与基准不要塞进 `get_history_data`

GDP、北向资金、把某指数收盘价当基准，请走 `get_reference_data`；行业、上市日走 `get_static_data`。误用时函数会提示改入口。见 [FAQ](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#如何取-gdp-北向资金-行业这类数据) 与 [版本速查](Whats-New)。
