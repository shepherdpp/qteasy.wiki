> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

## 场景

您没有（或不想用）Tushare 积分，只想确认 **AKShare 通道**能把一张日线表写进本地数据源。

## 你将得到

`stock_daily` 里有 `000001.SZ` 在短日期窗内的若干行，打印 `head()` 能对上。

## 前置

- 已安装 qteasy，并额外执行 `pip install akshare`
- 需要联网；短区间即可，避免一次拉全市场
- 默认仍是本地 csv（或您已配置的 DataSource）

## 步骤

摘自 [`examples/akshare_refill_minimal.py`](https://github.com/shepherdpp/qteasy/blob/master/examples/akshare_refill_minimal.py)：

```python
import qteasy as qt

ds = qt.DataSource()  # 当前默认本地数据源
print('data_source:', ds)

# 仅两只股票、短区间，用来验证通道
qt.refill_data_source(
    tables='stock_daily',
    channel='akshare',  # 不用 Tushare Token
    data_source=ds,
    shares='000001.SZ,600000.SH',
    start_date='20240101',
    end_date='20240110',
)

sample = ds.read_table_data(
    'stock_daily',
    shares='000001.SZ',
    start='20240101',
    end='20240110',
)
print('rows:', len(sample))
print(sample.head())
```

在仓库根目录也可直接运行：

```bash
python examples/akshare_refill_minimal.py
```

## 注意

AKShare 覆盖的表少于 Tushare，字段与交易日历也可能不同。通道对照见 [数据通道文档](https://qteasy.readthedocs.io/zh-cn/latest/manage_data/10.%20data_channels.html)。请遵守数据源网站的访问频率限制。

## 更多

- 完整脚本：[akshare_refill_minimal.py](https://github.com/shepherdpp/qteasy/blob/master/examples/akshare_refill_minimal.py)
- [教程 2.0](https://qteasy.readthedocs.io/zh-cn/latest/tutorials/2.0-get-data.html)

---

`[Official]` · 作者 Jackie PENG · 适用版本 2.6+ · 2026-08-20
