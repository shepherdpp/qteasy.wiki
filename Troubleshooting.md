> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

这里只放**最近容易撞上的**条目。完整说明在 [FAQ](https://qteasy.readthedocs.io/zh-cn/latest/faq.html)。

## 需要多个 Python 版本

**症状**：想在 3.9 / 3.10 / 3.11 / 3.12 分别装一份 qteasy。  
**一招**：用 conda 建独立环境后再 `pip install qteasy`。  
详见 [FAQ：如何搭建不同 python 版本的安装环境](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#如何搭建不同python版本的安装环境)。

## pip 安装很慢或失败（国内网络）

**症状**：`pip install qteasy` 超时。  
**一招**：指定清华镜像，例如 `pip install -i https://pypi.tuna.tsinghua.edu.cn/simple qteasy`。  
详见 [FAQ：使用国内的 pip 镜像源](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#使用国内的pip镜像源)。

## 如何升级到最新版

**症状**：不确定本地是否过旧。  
**一招**：升级前先看 [发布历史](https://qteasy.readthedocs.io/zh-cn/latest/RELEASE_HISTORY.html)，再 `pip install qteasy --upgrade`。  
详见 [FAQ：如何升级 qteasy](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#如何升级qteasy到最新版本)。

## 安装 TA-Lib 失败

**症状**：内置策略提示缺少 ta-lib；`pip install ta-lib` 只装了 Python wrapper。  
**一招**：先安装 C 语言 TA-Lib，再装 Python 包。  
详见 [FAQ：如何安装 TA-Lib](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#如何安装ta-lib)。

## qteasy.cfg 里配了数据库却连不上

**症状**：启动或读库时报数据库连接失败。  
**一招**：核对主机、端口、用户名、密码与库名；默认文件数据源不必先装 MySQL。  
详见 [FAQ：添加配置后提示数据库连接失败](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#在qteasy-cfg中添加配置信息后-提示数据库连接失败)。

## 读数据库时出现 sqlalchemy 警告

**症状**：pandas 提示建议使用 SQLAlchemy，但数据其实已经读到。  
**一招**：这是 `UserWarning`，qteasy 不要求您安装 sqlalchemy。  
详见 [FAQ：提示建议安装 sqlalchemy](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#从数据库中读取数据时-提示建议安装sqlalchemy)。

## Tushare 下载因频率过高失败

**症状**：`refill_data_source` 报下载频率限制。  
**一招**：降低并发、拉长批次间隔，或按 FAQ 设置分批下载参数。  
详见 [FAQ：下载频率过高](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#从tushare下载数据时提示下载频率过高而失败) 与 [分批下载](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#从-tushare-分批下载数据)。

## 只想做数据分析、暂不写策略

**症状**：不知道从哪篇教程进。  
**一招**：走数据体验支路 2.0 → 2.4 → 2.5，或直接看配方 [玩数据最小闭环](Cookbook-data-playground)。  
详见 [FAQ：只想做数据分析](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#只想做数据分析-暂不写策略怎么走)。

## 宏观 / 基准 / 行业该用哪个入口

**症状**：用 `get_history_data` 取 GDP、北向资金或行业，报错或形状不对。  
**一招**：仅时间维（GDP、北向资金、基准序列）用 `get_reference_data`；仅标的维（行业、上市日）用 `get_static_data`。  
详见 [FAQ：如何取 GDP / 北向资金 / 行业](https://qteasy.readthedocs.io/zh-cn/latest/faq.html#如何取-gdp-北向资金-行业这类数据)。
