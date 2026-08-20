> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

Cookbook 收集**一个周末能跑通**的短配方。系统教程仍在 [文档目录](Docs-Index)；官方长文与脚本在 [示例目录](Examples-Index)。

## 官方与社区

- `[Official]`：维护者根据现有教程 / `examples/` 整理，参数与当前 API 一致。
- `[Community]`：来自 [Recipes](https://github.com/shepherdpp/qteasy/discussions/categories/recipes) 的用户配方，经润色后收入。过时会在页顶标明，不静默删除。

## 如何投稿

1. 在 Discussions 的 [Recipes](https://github.com/shepherdpp/qteasy/discussions/categories/recipes) 分类发帖（不必再加标题前缀 `[Recipe]`）。
2. 按下面的模板写：场景、你将得到、前置、步骤、注意。
3. 维护者核对后写入 `Cookbook-...` 页面，并在本页索引里挂上链接。

请勿在配方里粘贴 Token 或密码。不要把教程 2.5 那种长文贴进 Wiki。晒完整策略成果请用 [Show and Tell](https://github.com/shepherdpp/qteasy/discussions/categories/show-and-tell)。

## 配方模板

每篇 Wiki 配方都应包含：

- **场景**：谁、在什么约束下、要完成什么
- **你将得到**：可验收的一句话
- **前置**：Python 版本、通道 / Token、最小数据表
- **步骤**：10～30 行可复制代码（中文行内注释）
- **注意**：研究 vs 回测、费用、通道限额等
- **更多**：链到 RTD 教程或 `examples/*.py`
- **页脚**：`[Official]` 或 `[Community]`、作者、适用版本、日期

## 种子配方

- [只用 csv 取数](Cookbook-csv-local) — 不装 MySQL
- [AKShare 最小下载](Cookbook-akshare-minimal) — 验证非 Tushare 通道
- [玩数据最小闭环](Cookbook-data-playground) — HistoryPanel 研究向
- [沪深300 + DMA 回测](Cookbook-dma-hs300) — 内置策略跑通回测
- [模拟实盘最小走通](Cookbook-live-minimal) — 模拟券商 + Trader
