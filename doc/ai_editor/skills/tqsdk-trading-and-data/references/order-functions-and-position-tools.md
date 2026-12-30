# Order Functions And Position Tools

## Use This Reference For

- `insert_order`
- `cancel_order`
- `TargetPosTask`
- `TargetPosScheduler`
- `Twap`
- Choosing between manual order control, target-position control, and `TqScenario`

## Table Of Contents

- Manual orders
- Exchange combination orders and rolls
- Cancel orders
- When to use manual orders
- `TargetPosTask`
- `TargetPosTask` with exchange minimum open volume
- `TargetPosScheduler`
- Direct `Twap`
- `TqScenario` versus live execution tools
- Advanced helpers beyond the default answer
- Stock limitations

## Manual Orders: `insert_order`

`insert_order()` is the public API for direct order placement.

Key parameters:

- `symbol`
- `direction`: `BUY` or `SELL`
- `offset`: futures only, usually `OPEN`, `CLOSE`, `CLOSETODAY`
- `volume`
- `limit_price`
- `advanced`: `FAK`, `FOK`, or `None`
- `account`: required in multi-account mode

Important behavior:

- the order packet is actually sent on the next `wait_update()`
- stock trading does not use `offset`
- stock orders may omit `limit_price`; `limit_price=None` becomes `price_type="ANY"`

Basic futures example:

```python
import math
import time
from tqsdk import TqApi, TqAuth, TqSim

with TqApi(TqSim(), auth=TqAuth("快期账户", "账户密码")) as api:
    symbol = api.get_quote("KQ.m@SHFE.au").underlying_symbol
    if not symbol:
        raise RuntimeError("尚未获取到主连标的合约")
    quote = api.get_quote(symbol)
    if quote.expired or not math.isfinite(quote.ask_price1):
        raise RuntimeError("合约已到期或卖一价不可用，请检查行情")
    order = api.insert_order(symbol, "BUY", offset="OPEN", volume=1, limit_price=quote.ask_price1)
    deadline = time.time() + 30
    while order.status != "FINISHED":
        if not api.wait_update(deadline=deadline):
            print("等待超时；这不代表订单已撤销")
            break
    print("status", order.status, "remaining", order.volume_left, "message", order.last_msg)

```

`FINISHED` means no longer active, not necessarily fully filled. A timeout is only a waiting limit; report actual order state and follow the authorized cancellation policy. The complete example explicitly uses local simulation.

Advanced order modes:

- `advanced="FAK"`: remaining quantity is canceled immediately
- `advanced="FOK"`: all-or-kill
- `limit_price="BEST"` or `"FIVELEVEL"`: only supported on CFFEX

Do not recommend advanced combinations unless the exchange and contract class support them.

## Exchange Combination Orders And Rolls

Use the exchange-listed combination symbol and its quoted spread for a spread limit order. Confirm the leg order from the listing. Local `TqSim` does not match exchange combinations.

- **DCE and CZCE futures rolls (3.10.5+).** Pass `is_swap_order=True` to `insert_order`. The first leg uses the supplied `direction` and `offset`. The second leg has the opposite direction and offset. Read `order.is_swap_order` from the server's order report. Check filled volume separately.
- **SHFE and INE combination arbitrage (3.10.2+).** Use `offset` for the first leg and `offset_leg2` for the second when specifying its open/close instruction. This requires a trading gateway that reports support for these combination orders.

For a listed DCE or CZCE calendar spread A&B, both long-position rolls use the same symbol.

| Existing long | Desired long | First-leg direction | First-leg offset | Second-leg action |
| --- | --- | --- | --- | --- |
| A | B | `SELL` | `CLOSE` | Buy B to open |
| B | A | `BUY` | `OPEN` | Sell B to close |

## Cancel Orders: `cancel_order`

```python
api.cancel_order(order)
api.wait_update()
```

Rules:

- `cancel_order()` accepts an order object or order id
- the cancel packet is also sent on the next `wait_update()`
- in multi-account mode, pass `account=...` if needed

## When To Use Manual Orders

Prefer manual orders when the user wants:

- explicit price control
- explicit cancellation logic
- partial-fill handling
- exchange-specific order semantics
- custom order chasing

## `TargetPosTask`

Use `TargetPosTask` when the user thinks in target net position, not individual orders.

```python
from tqsdk import TqApi, TqAuth, TqSim, TargetPosTask

with TqApi(TqSim(), auth=TqAuth("快期账户", "账户密码")) as api:
    symbol = api.get_quote("KQ.m@DCE.m").underlying_symbol
    if not symbol:
        raise RuntimeError("尚未获取到主连标的合约")
    target_pos = TargetPosTask(api, symbol)
    target_pos.set_target_volume(1)
    while True:
        api.wait_update()

```

Rules:

- create one `TargetPosTask` per account and symbol
- keep calling `wait_update()` after `set_target_volume()`
- do not mix `TargetPosTask` and manual `insert_order()` on the same symbol
- To change construction parameters such as `price`, `offset_priority`, `min_volume` or `max_volume`, call `cancel()` and drive `wait_update()` until `is_finished()` returns `True`. Then construct the replacement task.
- by default, `TargetPosTask` rejects contracts whose `quote.open_min_market_order_volume` or `quote.open_min_limit_order_volume` is greater than 1

盘前设置目标后，程序需要继续驱动 `wait_update()` 并接收行情。任务会等待该合约的交易时段，并取等待期间最新的目标手数。判断是否达到目标看 `position.pos`。确认本次是否实际成交，看委托对应的成交记录。`is_finished()` 用于判断任务的生命周期。

Useful parameters:

- `price="ACTIVE"` uses the opposite best quote (buy at ask, sell at bid). `price="PASSIVE"` queues on the same side (buy at bid, sell at ask). A custom price function is also supported.
- `offset_priority`
- `min_volume` and `max_volume` for split execution
- `account` in multi-account mode
- `support_open_min_volume=True` for contracts with an exchange minimum opening size, with the limitations below

Useful lifecycle APIs:

- `target_pos.cancel()`
- `target_pos.is_finished()` reports that the task has ended. A running task can reach a target and remain ready for another one.

## `TargetPosTask` With Exchange Minimum Open Volume

Use `support_open_min_volume=True` only when the user explicitly wants `TargetPosTask` on a contract where `quote.open_min_market_order_volume > 1` or `quote.open_min_limit_order_volume > 1`.

Important limits:

- exact target completion is not guaranteed; treat the task as complete when `abs(position.pos - target_volume) < quote.open_min_limit_order_volume`
- if split execution is enabled, both `min_volume` and `max_volume` must be at least `quote.open_min_limit_order_volume`
- when the remaining opening chase volume is below `quote.open_min_limit_order_volume`, that opening chase stops instead of sending another order
- if the task can only open positions and the calculated opening size is already below `quote.open_min_limit_order_volume`, no order is sent and the task ends
- Changing `support_open_min_volume` requires the same cancel-and-wait sequence as changing `price`.
- `TargetPosScheduler` passes `support_open_min_volume`, `min_volume`, and `max_volume` through to `TargetPosTask`, so these same limits apply to scheduled execution
- direct `Twap` has its own `support_open_min_volume` parameter and checks `min_volume_each_order` against `quote.open_min_limit_order_volume`

Example completion check:

```python
from tqsdk import TqApi, TqAuth, TargetPosTask

api = TqApi(auth=TqAuth("快期账户", "账户密码"))
symbol = api.get_quote("KQ.m@GFEX.ps").underlying_symbol
if not symbol:
    raise RuntimeError("尚未获取到主连标的合约")
target_volume = 20

quote = api.get_quote(symbol)
position = api.get_position(symbol)
target_pos = TargetPosTask(api, symbol, support_open_min_volume=True)
target_pos.set_target_volume(target_volume)

while True:
    api.wait_update()
    if abs(position.pos - target_volume) < quote.open_min_limit_order_volume:
        print("Target position task is complete enough for this contract rule.")
        break

api.close()
```

## `TargetPosScheduler`

Use `TargetPosScheduler` when the user wants scheduled target-position execution instead of one immediate target.

It is the public helper for time-table driven execution and works with:

- a custom `time_table`
- `twap_table(...)`
- `vwap_table(...)`

Common import:

```python
from tqsdk.algorithm import twap_table, vwap_table
```

It still depends on continuous `wait_update()` calls and must not be mixed with `TargetPosTask` or manual `insert_order()` for the same workflow.

For contracts with exchange minimum opening size rules, pass `support_open_min_volume=True` to `TargetPosScheduler` as well. If split execution is enabled, `min_volume` and `max_volume` still need to satisfy the minimum opening volume rules from `TargetPosTask`.

The last scheduled item exits after the target is reached; with `support_open_min_volume=True`, it may also finish when the current target-position round ends because the remaining open volume is below the exchange minimum.

## Direct `Twap`

Prefer `TargetPosScheduler` plus `twap_table(...)` for new scheduled target-position examples.

Use direct `tqsdk.algorithm.Twap` only when the user is already using it or asks for direct TWAP order execution.

Important direct `Twap` rules:

- it does not support backtest
- it still needs continuous `wait_update()` calls
- `duration` may cross non-trading pauses but not a trading day boundary
- for open-min contracts, pass `support_open_min_volume=True`
- when `support_open_min_volume=True`, `min_volume_each_order` must be at least `quote.open_min_limit_order_volume`
- final filled volume can be smaller than the requested volume when the remaining open volume is below `quote.open_min_limit_order_volume`

Minimal pattern:

```python
from tqsdk import TqApi, TqAuth
from tqsdk.algorithm import Twap

api = TqApi(auth=TqAuth("快期账户", "账户密码"))
symbol = api.get_quote("KQ.m@CZCE.MA").underlying_symbol
if not symbol:
    raise RuntimeError("尚未获取到主连标的合约")
twap = Twap(api, symbol, "BUY", "OPEN", 200, 300, 5, 10, support_open_min_volume=True)

while True:
    api.wait_update()
    if twap.is_finished():
        break

api.close()
```

## `TqScenario` Versus Live Execution Tools

Use `TqScenario` when the user wants synchronous trial calculation for futures margin or risk changes without sending live orders.

Read [scenario-and-margin.md](scenario-and-margin.md) when the request is about:

- how many lots can still be opened
- how much margin can be released by reducing positions
- what margin or risk ratio becomes after changing positions, balance, or margin rates

Do not route live execution requests to `TqScenario`.

## Advanced Helpers Beyond The Default Answer

These exist, but should not be the first answer unless the user is already using them:

- `InsertOrderTask`
- `InsertOrderUntilAllTradedTask`

Explain them as advanced or specialized execution helpers, not as the default recommendation.

## Stock Limitations

- Stock trading does not use `offset`
- `TargetPosTask` is not the right answer for stock trading
- Stock order objects are `SecurityOrder`, not `Order`

## Repository Sources

- `tqsdk/api.py`
- `doc/usage/targetpostask.rst`
- `doc/advanced/targetpostask2.rst`
- `doc/advanced/scheduler.rst`
- `tqsdk/lib/target_pos_task.py`
- `tqsdk/lib/target_pos_scheduler.py`
- `tqsdk/algorithm/time_table_generater.py`
- `tqsdk/algorithm/twap.py`
