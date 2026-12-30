# Simulation And Backtest

## Use This Reference For

- Explaining the difference among `TqSim`, `TqKq`, `TqSimStock`, `TqKqStock`, and `TqBacktest`
- Writing backtest examples
- Knowing which tool to choose for local simulation, Quick simulation, stock simulation, or historical backtest

## Table Of Contents

- Simulation choices
- Backtest
- Choosing among them

## Simulation Choices

### `TqSim`

Use for:

- local futures simulation
- strategy development
- futures backtest account object
- disposable examples that should not depend on a persistent remote simulated account

Characteristics:

- local simulated matching
- in backtest mode, only `TqSim` or `TqSimStock` can trade
- good default when `TqApi` is created without an explicit account

### `TqKq`

Use for:

- Quick futures simulation
- simulated trading tied to the Quick ecosystem
- scenarios where the user expects account data to match the official Quick clients

Characteristics:

- SSE/SZSE ETF options are supported from 3.10.5. Use the [account matrix](account-type-matrix.md) for account selection and permissions.
- requires `auth=TqAuth(...)`

### `TqSimStock`

Use for:

- local stock simulation
- stock backtest
- mixed futures and stock backtest when paired with `TqMultiAccount`

Important boundary:

- stock trading rules differ from futures
- `TargetPosTask` is not supported for stock trading

### `TqKqStock`

Use for:

- Quick stock simulation
- stock account workflows that should stay in the Quick ecosystem

## Backtest

Backtest uses `TqBacktest(...)` together with `TqSim()` or `TqSimStock()`.

Futures backtest example:

```python
from datetime import date
from tqsdk import TqApi, TqAuth, TqBacktest, TqSim, TargetPosTask, BacktestFinished

# Frozen historical example: the contract and dates must be changed together.
symbol = "SHFE.rb2505"
with TqApi(
    TqSim(),
    backtest=TqBacktest(start_dt=date(2025, 3, 3), end_dt=date(2025, 3, 7)),
    auth=TqAuth("快期账户", "账户密码"),
) as api:
    klines = api.get_kline_serial(symbol, 60, data_length=200)
    target_pos = TargetPosTask(api, symbol)
    try:
        while True:
            api.wait_update()
            if api.is_changing(klines.iloc[-1], "datetime"):
                closed = klines.close.iloc[-21:-1]
                if len(closed) == 20 and not closed.isna().any():
                    target_pos.set_target_volume(1 if closed.iloc[-1] > closed.mean() else 0)
    except BacktestFinished:
        print("历史回测结束")
```

Important boundaries:

- This is an API demonstration, not evidence that the strategy is profitable. Do not report a backtest as executed unless actual results were produced.
- Match contract listing/trading coverage to the historical interval. Today's expired flag must not reject a valid historical contract.
- Use completed bars for close-based signals; preserve the user's requested signal, execution and valuation timing when adapting an existing strategy.
- backtest is for historical strategy execution, not arbitrary long-range data export
- quote update behavior in backtest differs from live trading
- one `wait_update()` call may update only order state, and the next one may advance market time
- TqSdk can output account statistics at backtest end

Stock backtest boundaries:

- Use `TqSimStock()` for stock backtests. On `master` after the 3.10.6 tag, stock data and trading in backtests require the securities grant (`sec`). The 3.10.6 release itself still grants `sec` automatically in backtest mode. Check the installed revision when diagnosing a permission error.
- stock backtest does not use `TargetPosTask`
- if the user wants both futures and stock in one backtest, use `TqMultiAccount([TqSim(), TqSimStock()])`

## Choosing Among Them

- need an account for live-ish strategy development without persistence requirements: `TqSim`
- need a Quick futures simulated account: `TqKq`
- need a Quick stock simulated account: `TqKqStock`
- need a local stock simulated account: `TqSimStock`
- need historical futures strategy execution over a date range: `TqBacktest` with `TqSim`
- need historical stock strategy execution over a date range: `TqBacktest` with `TqSimStock`
- need long-range historical CSV export: `DataDownloader`, not backtest

## Repository Sources

- `tqsdk/demo/tutorial/backtest.py`
- `doc/usage/backtest.rst`
- `doc/reference/tqsdk.sim.rst`
- `doc/reference/tqsdk.tqkq.rst`
- `tqsdk/api.py`
