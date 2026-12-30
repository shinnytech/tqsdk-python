---
name: tqsdk-trading-and-data
description: "使用 TqSdk Python SDK 获取行情与历史数据、编写或排查交易与回测程序，并在需要本地运行时检查环境、安装缺失的 TqSdk。适用于明确使用 TqSdk、TqApi、TargetPosTask 等接口的开发、数据和账户问题；通用金融问答或其他数据产品不必使用本技能。"
---

# 天勤量化行情与交易 · TqSdk Trading and Data

先从下表选与用户问题最相关的专题。正文保留 SDK 原始接口名，回答沿用用户的语言。本页的相对路径以 `SKILL.md` 所在目录为起点。

只有聊天或附件阅读能力时，直接用可见资料解释接口或给出可运行代码。例如用户贴了结算单文本，可以说明本地解析方法。若回答依赖一个读不到的专题，请点名需要的文件，让用户上传或粘贴该文件即可。行情、文件生成或回测的实际结果，只有在对应程序运行后才能报告。

## 按任务读取

| 当前任务 | 参考文件 |
| --- | --- |
| 安装、解释器、依赖或导入错误 | [environment-setup.md](references/environment-setup.md) |
| `wait_update`、`is_changing`、超时与异步通知 | [wait-update-and-update-loop.md](references/wait-update-and-update-loop.md) |
| “查一下最新价”“导出最近 200 根分钟线”“按日期取历史 Tick” | [market-data.md](references/market-data.md) |
| 选择本地模拟、快期模拟、实盘、股票或多账户 | [account-type-matrix.md](references/account-type-matrix.md) |
| “查当前权益或持仓”“查某交易日的结算单”“我已有结算单文本” | [accounts-and-trading.md](references/accounts-and-trading.md) |
| “挂单再撤单”“把净仓调到 3 手”“跨月移仓”，以及调度执行和最小开仓手数 | [order-functions-and-position-tools.md](references/order-functions-and-position-tools.md) |
| 数据与账户对象的字段含义 | [object-fields.md](references/object-fields.md) |
| 模拟与历史回测 | [simulation-and-backtest.md](references/simulation-and-backtest.md) |
| 保证金、风险度和 `TqScenario` 试算 | [scenario-and-margin.md](references/scenario-and-margin.md) |
| 运行错误与排查顺序 | [error-faq.md](references/error-faq.md) |
| 官方示例、文档和源码定位 | [example-map.md](references/example-map.md) |

## 准备运行

- 需要在本地运行 TqSdk 代码时，用项目运行策略的解释器执行 [scripts/check_environment.py](scripts/check_environment.py)。`not_installed` 时按[环境说明](references/environment-setup.md)安装到同一环境并复查。`import_error` 时排查具体依赖或模块遮蔽。已有可用版本就沿用，优先核对其签名和 docstring。
- 按用户指定的账户、合约和时间范围写代码。仅取行情或演示期货交易可用 `TqSim()`。`TqAuth` 用于快期服务认证，`TqAccount` 用于期货资金账户。实盘登录失败时报告原账户的错误。
- 给可执行脚本时补齐导入、变量和结束条件。一次查询或导出在取到结果后退出，持续监控才保持循环。说明实际验证到哪一步，以及结果覆盖的合约、时间或行数。

## 编写代码时保持的规则

- `get_quote`、`get_kline_serial` 和账户持仓对象会持续更新。保存引用，用 `wait_update()` 推进，再用 `is_changing()` 判断关心的对象。固定日期区间的 `get_kline_data_series` 返回静态表，`get_settlement_info` 返回文本。
- 滚动 K 线的 `iloc[-1]` 在交易中可能继续变化。按收盘信号交易时，在新柱出现后使用 `iloc[-2]` 和已完成的窗口；检查长度、`NaN` 和数据时间。回测保持用户原有信号、撮合和估值时点，不用未来数据。
- 当前行情示例优先使用 `KQ.m@...` 主连；主连不能直接下单。交易用用户指定或已核实的真实合约，必要时读取主连的 `underlying_symbol`；不能把合约列表第一项当成主力。历史回测按目标日期核实合约覆盖，不用今天的 `expired=False` 排除历史合约。
- `insert_order()` 返回不代表成交，`FINISHED` 也可能是撤单或拒单。结合 `volume_left`、`last_msg` 和成交记录判断；有时限时报告实际状态，不能将超时当作已撤单。
- 同一账户、同一合约选择一种持仓控制方式。不要把 `TargetPosTask` 与手工下单混用；股票账户不使用期货 `offset` 或 `TargetPosTask`。多账户操作明确传入 `account=`。
- 用环境变量、交互式隐藏输入或项目已有安全配置提供凭据，不把真实密码写进示例、日志或聊天。安装、导入和只读取数不包含实盘下单授权；执行实盘下单或撤单前，确认操作参数在用户已有授权范围内。
- API 会话用上下文管理器或 `finally: api.close()` 释放。回测处理 `BacktestFinished`，交互式取数在需要时设置合理超时并报告是否收到有效数据。
- `TqScenario` 只做期货快照试算。计算当前账户风险时显式传入该账户权益；说明保证金数据来自行情还是账户查询及可能的回退。试算结果不保证真实可成交手数，详细限制按需读取专题参考。
