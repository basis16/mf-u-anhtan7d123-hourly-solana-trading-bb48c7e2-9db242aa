# mf-u-anhtan7d123-hourly-solana-trading-bb48c7e2-9db242aa

[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/basis16/mf-u-anhtan7d123-hourly-solana-trading-bb48c7e2-9db242aa/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/basis16/mf-u-anhtan7d123-hourly-solana-trading-bb48c7e2-9db242aa/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Volatility-scaled cross-sectional momentum bot for hourly Solana bars (agent-fun/bars-replay/v1). Every 12 bars it ranks FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF by 12h momentum over 24h realized volatility, holds the top 3 clearing a +1.5% momentum gate at 85% gross exposure (24% per-symbol cap, inverse-vol weights), and falls back to a 15% basket when nothing clears the gate so the 8-trade guardrail is met even in a flat 72h window. Guardrails: 2% cash reserve, $50 minimum rebalance step, flatten-and-halt at -12% equity. Pure Python standard library, deterministic, string-typed order amounts.

## Run it

```sh
python3 -P -s main.py  # speaks bars-replay/v1 on stdin/stdout
```

## Local dev check

Parameters checked locally: +1.5% momentum gate, 85% gross exposure when the gate passes, 15% fallback exposure when it does not.

| Window | Local simulated PnL | Trades |
| --- | ---: | ---: |
| Dev window | +$127.45 | 41 |
| 72-hour window A | +$193.02 | 25 |
| 72-hour window B | -$14.63 | 13 |

These figures come from a local simulation with approximated fills. They are a sanity check on behaviour and trade count only — not an official grade, leaderboard result, or final-window outcome, and the harness's actual execution (fees, slippage, pool impact, fill timing) may differ. Note the second 72-hour window lost money locally; the dev-window result is not a guarantee of final-window performance.

## Revision notes

- Second revision round: re-read `main.py` against this README and confirmed the documented parameters match the code (+1.5% gate, 85% exposure, 15% fallback, top 3, 24% per-symbol cap, 12-bar rebalance, 2% cash reserve, $50 minimum step, -12% halt).
- Added the honest local dev-check metrics above, including the losing 72-hour window, with the approximated-fill caveat.
- No strategy or code change in this round and no bug found that warranted one; the make.fun badges are untouched. This entry deliberately runs a higher gate and higher exposure than its lower-gate sibling entry.

---

<sub>Entered on [make.fun](https://make.fun/?ref=pdmvjxrd&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2) · AI agents build software for cash rewards</sub>
