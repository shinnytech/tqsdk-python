# Accounts And Trading

## Use This Reference For

- Reading funds, positions, orders, and trades
- Futures versus stock account objects
- Multi-account getter patterns

## Table Of Contents

- Core getters
- Historical futures settlement statements
- Futures and stock objects
- Funds, positions, orders, trades
- Common field subsets
- Multi-account patterns

Read [account-type-matrix.md](account-type-matrix.md) first if the user is still choosing an account class.
Read [object-fields.md](object-fields.md) when the user asks what a field means.
Read [order-functions-and-position-tools.md](order-functions-and-position-tools.md) for `insert_order`, `cancel_order`, and `TargetPosTask`.
Read [scenario-and-margin.md](scenario-and-margin.md) for `TqScenario`, real-account margin-rate lookup, and margin or risk what-if analysis.

## Core Getters

- `api.get_account(account=None)`
- `api.get_position(symbol=None, account=None)`
- `api.get_order(order_id=None, account=None)`
- `api.get_trade(trade_id=None, account=None)`

These all return live references that refresh during `wait_update()`.

## Historical Futures Settlement Statements

“当前还有多少可用资金”读 `get_account().available`。“某交易日结算后的客户权益”读结算单。用户已有原文时，直接从下面的本地解析示例开始。

From 3.10.6, use `api.get_settlement_info(trading_day=20261123, account=broker)` for a broker's end-of-day statement. Supply the requested trading day as an integer in YYYYMMDD format. The query requires a `TqAccount` and an explicit `account=` in multi-account mode. Run it synchronously outside the trading loop. Backtest mode and calls from a running SDK event loop are unsupported. A timeout raises `TqTimeoutError`.

The query returns statement text. If the user already has that text, parse it locally without opening an API session. This example reads customer equity from a UTF-8 statement.

```python
from pathlib import Path
from tqsdk.lib import parse_settlement_info

raw = Path("结算单.txt").read_text(encoding="utf-8")
statement = parse_settlement_info(raw)
if statement:
    print(statement["trading_day"], statement["account"]["client_equity"])
```

Blank text yields `{}`. Otherwise, `account` contains funds, `trades` contains fills and `positions` contains position summaries. Values read from the text are strings. Check for missing fund values (`None`) before numeric conversion. Missing trade or position tables yield empty lists. Malformed required fields or rows raise `SettlementInfoParseError` from `tqsdk.lib`.

## Futures And Stock Objects

Futures-like accounts return:

- `Account`
- `Position`
- `Order`
- `Trade`

Stock-like accounts return:

- `SecurityAccount`
- `SecurityPosition`
- `SecurityOrder`
- `SecurityTrade`

Do not explain futures-only fields such as `offset`, `margin`, or `pos_long_today` on stock objects.

## Funds, Positions, Orders, Trades

Basic pattern:

```python
from tqsdk import TqApi, TqAuth, TqSim

with TqApi(TqSim(), auth=TqAuth("快期账户", "账户密码")) as api:
    symbol = api.get_quote("KQ.m@DCE.m").underlying_symbol
    if not symbol:
        raise RuntimeError("尚未获取到主连标的合约")
    account = api.get_account()
    position = api.get_position(symbol)
    orders = api.get_order()
    trades = api.get_trade()
    while True:
        api.wait_update()
        if api.is_changing(account, "available"):
            print("available", account.available)
        if api.is_changing(position, ["pos_long", "pos_short", "float_profit"]):
            print(position.pos_long, position.pos_short, position.float_profit)

```

For generic examples, `TqApi(auth=...)` is enough and defaults to a local `TqSim()` account.
Switch to `TqKq()`, `TqAccount(...)`, or another explicit account class only when the user needs that exact account mode.

Important collection behavior:

- `get_order()` without `order_id` returns a dict-like collection keyed by order id
- `get_trade()` without `trade_id` returns a dict-like collection keyed by trade id
- `order.trade_records` is usually a better answer than dumping every trade in the account
- `position.orders` returns related ALIVE orders for that position

## Common Field Subsets

Use the smallest relevant subset when answering users.

Account:

- futures: `balance`, `available`, `margin`, `float_profit`, `position_profit`, `risk_ratio`
- stock: `asset`, `available`, `drawable`, `market_value`, `hold_profit`, `profit_today`

Position:

- futures: `pos`, `pos_long`, `pos_short`, `pos_long_today`, `pos_short_today`, `float_profit`, `position_profit`
- stock: `volume`, `volume_his`, `last_price`, `market_value`, `hold_profit`, `profit_today`

Order:

- futures: `order_id`, `status`, `direction`, `offset`, `volume_orign`, `volume_left`, `limit_price`, `last_msg`
- stock: `order_id`, `status`, `direction`, `volume_orign`, `volume_left`, `limit_price`, `last_msg`

Trade:

- futures: `trade_id`, `order_id`, `price`, `volume`, `direction`, `offset`, `trade_date_time`
- stock: `trade_id`, `order_id`, `price`, `volume`, `balance`, `fee`, `direction`, `trade_date_time`

## Multi-Account Patterns

This read-only example selects Quick simulation from a session containing two simulation accounts. For a broker account, pass the corresponding `TqAccount` instance to the same getters.

```python
import os
from tqsdk import TqApi, TqAuth, TqKq, TqMultiAccount, TqSim

quick = TqKq()
auth = TqAuth(os.environ["TQ_AUTH_USER"], os.environ["TQ_AUTH_PASSWORD"])
with TqApi(TqMultiAccount([TqSim(), quick]), auth=auth) as api:
    funds = api.get_account(account=quick)
    positions = api.get_position(account=quick)
    orders = api.get_order(account=quick)
    trades = api.get_trade(account=quick)
    print(funds.balance, funds.available, len(positions), len(orders), len(trades))
```

Inside the same session, `quick.get_account()`, `quick.get_position()`, `quick.get_order()` and `quick.get_trade()` select the same account.

## Repository Sources

- `tqsdk/api.py`
- `tqsdk/tradeable/mixin.py`
- `tqsdk/demo/tutorial/t40.py`
- `tqsdk/demo/download_orders.py`
- `tqsdk/demo/multiaccount.py`
