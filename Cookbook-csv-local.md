> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

## 场景

您想先把数据落到本地、画出 K 线，但**不想安装 MySQL**。qteasy 默认就是文件（csv）数据源。

## 你将得到

本地 `file://csv@qt_root/data/` 里有交易日历和沪深 300 日线，并能用 `get_kline` 取到非空面板。

## 前置

- Python `>= 3.9, < 3.13`，已 `pip install qteasy`
- 已配置 Tushare Token（见 [教程 1](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/1-get-started.html)）
- 不需要改 `local_data_source`；默认即为 csv

## 步骤

```python
import qteasy as qt

# 默认 DataSource 是 csv 文件，不必先装 MySQL
print(qt.QT_DATA_SOURCE)

# 交易日历 + 指数基础信息（体积小，建议先下）
qt.refill_data_source(tables=['trade_calendar', 'index_basics'])

# 沪深300 日线（区间可按需要缩短）
qt.refill_data_source(
    tables=['index_daily'],
    start_date='20230101',
    end_date='20231231',
    symbols=['000300.SH'],
)

# 探活：取日 K，直接返回 HistoryPanel
hp = qt.get_kline(
    shares='000300.SH',
    start='20230101',
    end='20230131',
    freq='d',
    as_panel=True,
)
print(hp.shape, hp.shares, hp.htypes)
```

## 注意

csv 占用空间大，数据量上来以后会变慢。认真做研究或回测时，建议改用 MySQL，见 [教程 2.0](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.0-get-data.html)。

## 更多

- [教程 2.0 获取数据](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.0-get-data.html)
- 无 Tushare 时可用 [AKShare 最小下载](Cookbook-akshare-minimal)

---

`[Official]` · 作者 Jackie PENG · 适用版本 2.6+ · 2026-08-20
