> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

**长文在 Read the Docs，脚本在 GitHub 主仓，短场景在 [Cookbook](Cookbook-Home)。** 本页只做对照，不粘贴代码。

## 官方策略长文（RTD）

1. [双均线择时策略](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_01_双均线择时策略.html)
2. [Alpha 选股策略](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_02_Alpha选股策略.html)
3. [集合竞价选股](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_03_集合竞价选股.html)
4. [多因子选股](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_04_多因子选股.html)
5. [类网格交易](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_05_类网格交易.html)
6. [指数增强选股](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_06_指数增强选股.html)
7. [跨品种套利](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_07_跨品种套利.html)
8. [跨期套利](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_08_跨期套利.html)
9. [日内回转交易](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_09_日内回转交易.html)
10. [做市商交易](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_10_做市商交易.html)
11. [海龟交易法](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_11_海龟交易法.html)
12. [行业轮动选股](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_12_行业轮动选股.html)
13. [经典网格交易](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_13_经典网格交易.html)
14. [机器学习选股](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_14_机器学习选股.html)
15. [大小盘轮动投资](https://qteasy.readthedocs.io/zh-cn/latest/examples/Example_15_大小盘轮动投资.html)

对应可运行脚本：[`strategy_example_01.py` … `strategy_example_15.py`](https://github.com/shepherdpp/qteasy/tree/master/examples)

## 数据与研究脚本

- [data_playground_e2e.py](https://github.com/shepherdpp/qteasy/blob/master/examples/data_playground_e2e.py) — 玩数据最小闭环（配方：[Cookbook-data-playground](Cookbook-data-playground)）
- [akshare_refill_minimal.py](https://github.com/shepherdpp/qteasy/blob/master/examples/akshare_refill_minimal.py) — AKShare 最小下载（配方：[Cookbook-akshare-minimal](Cookbook-akshare-minimal)）
- [historypanel_basic_plot.py](https://github.com/shepherdpp/qteasy/blob/master/examples/historypanel_basic_plot.py)
- [historypanel_research_factor_workflow.py](https://github.com/shepherdpp/qteasy/blob/master/examples/historypanel_research_factor_workflow.py)
- [historypanel_research_to_strategy.py](https://github.com/shepherdpp/qteasy/blob/master/examples/historypanel_research_to_strategy.py)
- [historypanel_multisource_research.py](https://github.com/shepherdpp/qteasy/blob/master/examples/historypanel_multisource_research.py)
- [historypanel_statsmodels_export.py](https://github.com/shepherdpp/qteasy/blob/master/examples/historypanel_statsmodels_export.py)
- [historypanel_multi_share_overlay.py](https://github.com/shepherdpp/qteasy/blob/master/examples/historypanel_multi_share_overlay.py)
- [hp_plot_minimal.py](https://github.com/shepherdpp/qteasy/blob/master/examples/hp_plot_minimal.py)

## 模拟实盘脚本

- [live_example.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_example.py)（配方：[Cookbook-live-minimal](Cookbook-live-minimal)）
- [live_daily.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_daily.py)
- [live_grid.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_grid.py)
- [live_grid_multi.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_grid_multi.py)
- [live_rolling.py](https://github.com/shepherdpp/qteasy/blob/master/examples/live_rolling.py)
