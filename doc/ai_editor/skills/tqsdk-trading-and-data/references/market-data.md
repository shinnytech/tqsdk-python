# Market Data · 行情与历史数据

| 用户要什么 | 接口 | 如何结束 |
| --- | --- | --- |
| 看一次最新价／持续盯盘 | `get_quote` | 一次查询读到有效价格就返回，同时给出行情时间。盯盘才循环 `wait_update()` |
| 最近 N 根 K 线或最近 N 条 Tick | `get_kline_serial` / `get_tick_serial` | 同步脚本取得滚动窗口后直接读取，导出一次即可退出 |
| 起止日期内的数据，交付 DataFrame | `get_kline_data_series` / `get_tick_data_series` | 单合约静态表，需历史下载权限，在同步、非回测的 API 中查询 |
| 按日期范围直接下载 CSV | `DataDownloader` | 用 `wait_update()` 推进至 `is_finished()`，核对文件行数和日期范围 |

## Session Setup

For read-only examples, this is usually enough:

```python
from tqsdk import TqApi, TqAuth

api = TqApi(auth=TqAuth("快期账户", "账户密码"))
```

Notes:

- `TqApi(auth=...)` defaults to a local `TqSim()` account.
- Market-data questions usually do not require a real trading account.
- Close the API explicitly or use a context manager.

Free real-time coverage includes domestic futures, commodity options, CFFEX index options and four cash indices (`SSE.000016`, `SSE.000300`, `SSE.000905`, `SSE.000852`). A-share, ETF and SSE/SZSE ETF-option quotes require securities market-data permission. The SDK's machine-readable data is for use in the user's own program. Its terms prohibit external redistribution or resale.

## Real-Time Quote

问“现在多少钱”时，先检查已取得的快照。以下片段放在已有的同步 `api` 会话中。休市时最近一笔行情可能来自上一个交易时段，展示时间能让用户判断新鲜度。

```python
import math

quote = api.get_quote("KQ.m@SHFE.au")
if quote.datetime and math.isfinite(quote.last_price):
    print(quote.datetime, quote.last_price)
else:
    print("当前快照没有有效的最新价")
```

For continuous monitoring:

```python
from tqsdk import TqApi, TqAuth

with TqApi(auth=TqAuth("快期账户", "账户密码")) as api:
    quote = api.get_quote("KQ.m@SHFE.au")
    while True:
        api.wait_update()
        if api.is_changing(quote, ["last_price", "ask_price1", "bid_price1"]):
            print(quote.datetime, quote.last_price, quote.ask_price1, quote.bid_price1)
```

Recommended quote fields:

- `datetime`
- `last_price`
- `ask_price1`, `bid_price1`
- `volume`, `open_interest`
- `price_tick`, `volume_multiple`
- `instrument_name`, `ins_class`, `expired`
- `underlying_symbol` for main contracts and options

If the user wants "current price", do not hardcode expired delivery months.

When an answer needs a fixed current delivery-month example, query it first:

```python
contracts = api.query_quotes(ins_class="FUTURE", exchange_id="SHFE", product_id="rb", expired=False)
print(contracts)
```

For market-data examples where tradability is not required, prefer `KQ.m@...` main-contract symbols so the example does not expire quickly. For trading, positions, `TargetPosTask`, and margin examples, use a real non-expired delivery-month contract from the query result.

## 最近 200 根已收盘分钟线，一次导出 CSV

同步脚本中，`get_kline_serial` 返回时已经完成首次初始化。示例按“已有下一根”为收盘确认条件，多取一根并排除末行。休市后，末行可能是该时段已经收盘的最后一根，这个保守口径会略过它。历史不足时报告有效行数并退出。若用户接受少于 200 根，可按实际行数导出。若用户要的窗口包括当前柱，就保留末行并注明它可能继续变化。

```python
import os
import pandas as pd
from tqsdk import TqApi, TqAuth

auth = TqAuth(os.environ["TQ_AUTH_USER"], os.environ["TQ_AUTH_PASSWORD"])
with TqApi(auth=auth) as api:
    bars = api.get_kline_serial("KQ.m@SHFE.rb", 60, data_length=201)
    closed = bars.iloc[:-1]
    result = closed.loc[(closed["datetime"] > 0) & closed["close"].notna(),
                        ["datetime", "open", "high", "low", "close", "volume"]].copy()
    if len(result) != 200:
        raise RuntimeError(f"需要 200 根已收盘 K 线，当前只有 {len(result)} 根有效数据")
    result["datetime"] = pd.to_datetime(result["datetime"], unit="ns", utc=True).dt.tz_convert("Asia/Shanghai")
    result.to_csv("rb_1m_closed.csv", index=False, encoding="utf-8-sig")
    print(f"写入 {len(result)}/200 根，{result['datetime'].iloc[0]} 至 {result['datetime'].iloc[-1]}")
```

## Streaming K-Line And Tick Series

K-line:

```python
klines = api.get_kline_serial("KQ.m@DCE.i", 60, data_length=200)

while True:
    api.wait_update()
    if api.is_changing(klines.iloc[-1], "datetime"):
        closed = klines.iloc[-2]
        if closed.datetime > 0 and not klines.close.iloc[-2:-1].isna().any():
            print("previous closed bar", closed.datetime, closed.close)
```

Tick:

```python
symbol = api.get_quote("KQ.m@DCE.i").underlying_symbol
if not symbol:
    raise RuntimeError("主连尚未返回标的合约，请检查行情与合约状态")
ticks = api.get_tick_serial(symbol, data_length=200)

while True:
    api.wait_update()
    if api.is_changing(ticks.iloc[-1], "datetime"):
        print(ticks.iloc[-1].datetime, ticks.iloc[-1].last_price)
```

Important semantics:

- Both APIs return pandas `DataFrame` objects that update in place.
- These fragments assume an existing API context; close it when finished. Do not recreate subscriptions on every update.
- A new K-line starts at `iloc[-1]`; use `iloc[-2]` for the previous completed bar. Check startup padding/NaN before calculating signals.
- Quote `datetime` is a string; K-line and Tick `datetime` are Unix timestamps in nanoseconds. Convert with the correct unit and explicitly choose a timezone for display.
- `get_kline_serial(..., data_length=...)` and `get_tick_serial(..., data_length=...)` support up to 10000 rows per request.
- For `get_kline_serial`, intraday durations can be arbitrary seconds; day-or-higher durations must be integer multiples of 86400, up to 28 days.
- When `symbol` is a list in `get_kline_serial`, all secondary symbols align to the first symbol's timeline.
- `adj_type` only matters for stock and fund contracts.

Typical columns:

- K-line: `datetime`, `open`, `high`, `low`, `close`, `volume`, `open_oi`, `close_oi`
- Tick: `datetime`, `last_price`, `ask_price1`, `bid_price1`, `highest`, `lowest`, `volume`, `amount`, `open_interest`

## Contract Discovery

Use discovery APIs before writing "current contract" examples.

- `api.query_quotes(...)`: broad filtering by contract class, exchange, product, expired flag, night session
- `api.query_cont_quotes(...)`: main-contract lookup
- `api.query_symbol_info(...)` returns a static metadata table. From 3.10.2, `price_decs` gives decimal places for display. Use `price_tick` for the minimum price increment.
- For a listed ETF or index option chain grouped by moneyness, use `api.query_all_level_finance_options(...)`. From 3.10.2 it also accepts `SSE.588000`, `SSE.588080` and `SZSE.159901` as underlyings.
- `api.get_trading_status(symbol)`: current trading state

Pattern:

```python
from tqsdk import TqApi, TqAuth

with TqApi(auth=TqAuth("快期账户", "账户密码")) as api:
    conts = api.query_cont_quotes(exchange_id="SHFE", product_id="au")
    info = api.query_symbol_info(list(conts))
    print(info[["instrument_id", "instrument_name", "ins_class", "price_tick", "volume_multiple"]])
```

## Long-Range Historical Download

Use `DataDownloader` for a CSV covering a specified date range. A `date` selects a trading day, including its night session where applicable. A `datetime` selects a clock time, with Beijing time assumed for a naive `datetime`.

```python
import os
from datetime import date
from tqsdk import TqApi, TqAuth
from tqsdk.tools import DataDownloader

auth = TqAuth(os.environ["TQ_AUTH_USER"], os.environ["TQ_AUTH_PASSWORD"])
with TqApi(auth=auth) as api:
    task = DataDownloader(
        api,
        symbol_list="KQ.m@SHFE.rb",
        dur_sec=60,
        start_dt=date(2025, 1, 1),
        end_dt=date(2025, 2, 1),
        csv_file_name="rb_main_1m.csv",
    )
    while not task.is_finished():
        api.wait_update()
        print(f"{task.get_progress():.2f}%")
```

Notes:

- `dur_sec=0` downloads ticks for one symbol. Multi-symbol download is available for K-lines.
- `DataDownloader` is a paid or permission-gated feature.
- Multi-symbol downloads align by the first symbol's trading calendar.

## Repository Sources

- `tqsdk/demo/tutorial/t10.py`
- `tqsdk/demo/tutorial/t30.py`
- `tqsdk/demo/tutorial/underlying_symbol.py`
- `doc/usage/mddatas.rst`
- `tqsdk/tools/downloader.py`
- `tqsdk/api.py`
