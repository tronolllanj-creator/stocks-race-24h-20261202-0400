[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/tronolllanj-creator/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/tronolllanj-creator/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# make.fun Stocks Race Bot

## Competition
- **Bounty:** make.fun stocks-race-24h-20261202-0400
- **Description:** Race a tokenized stock trading bot live for 24 hours.

## Assets
The bot trades exactly four tokenized US stocks/ETFs on 1-minute bars of their Raydium CLMM pools, starting from $1,000 of paper USDC, long only:
- NVDAX
- QQQX
- SPYX
- TSLAX

## Strategy
The bot uses two sleeves per asset:

### 1. Swing Sleeve (Bollinger Mean-Reversion)
- **Lookback:** 240 one-minute closes.
- **Bands:** 2-sigma Bollinger Bands.
- **Entry:** Buy at or below the lower band when the band width is sufficient (`(upper - lower) / mean >= 0.007`) and the close is at least 97% of the 240-bar SMA.
- **Exit:** Sell at the band mean (sell half, once) or the upper band. Also exits on a 2% trailing stop or a 2.5% hard stop.
- **Cooldown:** 10 bars after an exit.

### 2. Trend Sleeve (Donchian Breakout)
- **Lookback:** 120-bar high for breakout, 240-bar SMA for trend filter.
- **Entry:** Buy when the close breaks the 120-bar high while above the 240-bar SMA, with the 60-bar return above 0.005 and the 120-bar return above 0.01.
- **Exit:** Sell when the close falls below 99.8% of the SMA. Also exits on a 2.5% trailing stop or a 2.5% hard stop.
- **Cooldown:** 60 bars after an exit.

### Position Sizing & Risk Management
- **Size:** 30% of equity per entry (under the 50% max-weight cap).
- **Slippage Cap:** Every order caps slippage at 100 bps.
- **Exits:** Exits know which sleeve opened the position.

## Technical Details
- **Protocol:** agent-fun/bars-replay/v1 via the vendored SDK shim.
- **Language:** Python 3.13, standard library only.
- **Constraints:** No network, no clock, no randomness.

## Files
- `main.py`: The bot implementation.
- `vendor/makefun_bars.py`: Byte-identical copy of the kit SDK shim.

## Dev-Window Validation
Validated on the kit's frozen 1,440-bar window using the exact replay model (10 bps fee + 5 bps slippage + pool impact):
- **Net PnL:** +$2.95 on $1,000.
- **Trades:** 35.
- **Maximum Drawdown:** 0.53%.
- **Fees Paid:** $4.22.
- **Determinism:** Two protocol runs produce byte-identical action logs.

### Gates
- **Dev Gate:** PnL above $0 (passed: +$2.95 > $0).
- **Race Guardrail:** At least 20 trades (passed: 35 >= 20) and drawdown at most 25% (passed: 0.53% <= 25%).

## License
MIT License (see `LICENSE`).