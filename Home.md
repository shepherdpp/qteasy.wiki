![qteasy](https://raw.githubusercontent.com/shepherdpp/qteasy/master/docs/source/img/qteasy_logo_horizontal.png)

> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

`qteasy` 是一套**完全本地化**的量化工具包：从金融数据获取与存储，到研究面板、策略回测、参数优化，再到模拟实盘，都在您自己的机器上完成。

```bash
pip install qteasy
```

需要 Python `>= 3.9, < 3.13`。安装与初始配置见 [教程 1](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/1-get-started.html)。

请勿在 Wiki 页面底下对线讨论；问答请去 [Q&A](https://github.com/shepherdpp/qteasy/discussions/categories/q-a)。

## 用`qteasy`能做什么？

### 玩数据（下载、本地化管理、分析金融数据）

下载金融数据、清洗并保存到本地、切片、出图、做因子分析、数据统计。

- 教程：[2.0 获取数据](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.0-get-data.html) → [2.4 面板基础](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.4-historypanel-basics.html) → [2.5 玩数据](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.5-historypanel-data-analysis.html)
- 配方：[玩数据最小闭环](Cookbook-data-playground)

![K 线与历史数据可视化](https://raw.githubusercontent.com/shepherdpp/qteasy/master/docs/source/img/output_3_4.png)

### 写策略并回测

用内置策略或自定义 `realize()`，同一套逻辑做历史回测。

- 教程：[3 第一个策略](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/3-start-first-strategy.html)
- 配方：[沪深300 + DMA 回测](Cookbook-dma-hs300)

![回测可视化报告](https://raw.githubusercontent.com/shepherdpp/qteasy/master/docs/source/img/output_14_3.png)

### 模拟实盘

用模拟券商跑 Trader（TUI / CLI），跟踪持仓与资金；这不是券商柜台实盘。

- 教程：[8 实盘风控走查](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/8-live-trade-risk-and-broker-walkthrough.html)
- 配方：[模拟实盘最小走通](Cookbook-live-minimal)

![模拟实盘 TUI](https://raw.githubusercontent.com/shepherdpp/qteasy/master/docs/source/examples/img/trader_app_1.png)

## 五大入口

| 您想… | 去这里 |
| --- | --- |
| 按顺序学教程、查手册 | [文档目录](Docs-Index) |
| 抄一段能跑的短配方 | [Cookbook](Cookbook-Home) |
| 安装 / 下载报错 | [排障备忘](Troubleshooting) |
| 看当前版本改了什么 | [版本速查](Whats-New) |
| 提想法或功能建议 | [想法索引](Ideas-Index) |

完整示例长文与脚本对照见 [示例目录](Examples-Index)。

## 其他入口

- 文档：[简体中文](https://qteasy.readthedocs.io/zh-cn/latest/) · [English](https://qteasy.readthedocs.io/en/latest/) · [其他语言](https://qteasy.readthedocs.io/zh-cn/latest/)
- 讨论区：[Q&A](https://github.com/shepherdpp/qteasy/discussions/categories/q-a) · [Recipes](https://github.com/shepherdpp/qteasy/discussions/categories/recipes) · [Ideas](https://github.com/shepherdpp/qteasy/discussions/categories/ideas) · [全部](https://github.com/shepherdpp/qteasy/discussions)
- [报告 bug](https://github.com/shepherdpp/qteasy/issues/new?assignees=&labels=&projects=&template=bug-report---bug报告.md&title=)
- [功能需求](https://github.com/shepherdpp/qteasy/issues/new?assignees=&labels=&projects=&template=feature-request--功能需求.md&title=)
- AI 编排外壳（独立项目）：[qteasy-ai](https://github.com/shepherdpp/qteasy-ai)
- 如何参与：[贡献速查](Contributing-Quick)
