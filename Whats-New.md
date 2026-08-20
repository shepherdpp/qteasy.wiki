> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

当前用户可见版本以 Read the Docs 发布历史为准（撰写时为 **2.6.4**）。完整 changelog **只看**：[发布历史](https://qteasy.readthedocs.io/zh-cn/latest/RELEASE_HISTORY.html)。

## 2.6.4 您可能关心的几条

- **按形状取数**：History 用 `get_history_data` / `get_kline`；宏观与基准用 `get_reference_data`（无需股票池）；行业等截面属性用 `get_static_data`。
- **字符串信息 ID**：宽名（如 `close`）与完整 id（如 `close_E_d`）都可以解析；策略 `data_types` 可直接写字符串。
- **升级时请留意**：不要再用 `get_history_data`「顺便」取 GDP、行业或 `close-某代码`。宽名在多种资产类型间有歧义时，请改用完整 id 或显式指定资产类型。

细节与文档对齐说明见发布历史该版本条目。从更早大版本升级请先读 [2.x 迁移](Migration-2x)。
