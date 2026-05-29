# VWAP Alert — MQL4 Script

A MetaTrader 4 script that computes the **session Volume Weighted Average Price (VWAP)** by accumulating `typicalPrice × volume` and total `volume` across all available bars for the active symbol and timeframe, computes a percentage-based deviation threshold as `vwap × (ThresholdPercentage / 100.0)`, and fires directional alerts when the current close deviates from the VWAP by more than the threshold — signaling significant price displacement above or below the fair-value anchor.

---

## Overview

The Volume Weighted Average Price is the benchmark used by institutional traders, algorithmic execution systems, and market-makers to measure execution quality relative to the market's volume-weighted fair value. Unlike a simple moving average — which weights all bars equally — VWAP weights each price point by its associated volume, giving high-volume bars far more influence on the average than low-volume bars. This produces a dynamic fair-value level that represents where the majority of the day's or session's transactional value has occurred. When price deviates significantly above VWAP, it indicates that the current price is trading at a premium to the session's fair value — a condition that day traders and VWAP-based algorithms often use as a short signal or resistance reference. When price deviates significantly below VWAP, it trades at a discount — a potential long signal or support reference. The percentage-based threshold allows the deviation criteria to scale naturally with the price level of the instrument, making the script applicable across different instruments without manual threshold adjustment.

---

## Features

- **Full-session VWAP accumulation** — `CalculateVWAP()` iterates all `iBars(symbol, timeframe)` bars from oldest to newest (index `bars − 1` down to `0`), accumulating `typicalPrice × volume` into `cumulativeTPV` and `volume` into `cumulativeVolume`; `typicalPrice = (high + low + close) / 3.0`
- **`cumulativeVolume == 0.0` division guard** — returns `0.0` if no volume data is available, preventing division-by-zero on instruments with absent tick volume
- **Percentage-based deviation threshold** — `threshold = vwap × (ThresholdPercentage / 100.0)`; `currentPrice > vwap + threshold` → **Price significantly above VWAP**; `currentPrice < vwap − threshold` → **Price significantly below VWAP** — scales with price level automatically
- **`PrevVWAP` persistent tracking** — global double updated each cycle for future extension use (e.g. VWAP slope alerting)
- **Rich alert message** — `AlertVWAP()` formats with both `price` and `vwap` via `"Price: %.5f, VWAP: %.5f"` for immediate fair-value reference
- **Default `PERIOD_M1` timeframe** — designed for intraday VWAP computation; longer timeframes accumulate multi-session VWAP
- **Three notification channels:** sound alert, email, and mobile push
- **Lightweight loop** — polls once per minute (`Sleep(60000)`)

---

## How It Works

1. Every minute, `CalculateVWAP()` iterates all bars, accumulating `typicalPrice × volume` and `volume`; returns `cumulativeTPV / cumulativeVolume`
2. `threshold = vwap × (ThresholdPercentage / 100.0)` computed
3. `currentPrice > vwap + threshold` → **Price significantly above VWAP**; `currentPrice < vwap − threshold` → **Price significantly below VWAP**
4. `PrevVWAP = vwap` updated at cycle end

---

## Input Parameters

| Parameter               | Type            | Default      | Description                                                         |
|-------------------------|-----------------|--------------|---------------------------------------------------------------------|
| `TradeSymbol`           | string          | `EURUSD`     | Symbol for analysis                                                 |
| `Timeframe`             | ENUM_TIMEFRAMES | `PERIOD_M1`  | Timeframe for VWAP computation (M1 recommended for intraday use)    |
| `ThresholdPercentage`   | double          | `1.0`        | Percentage of VWAP value defining the deviation alert threshold     |
| `EnableAlerts`          | bool            | `true`       | Fire an on-screen/sound alert                                       |
| `EnableEmail`           | bool            | `false`      | Send an email notification                                          |
| `EnablePush`            | bool            | `false`      | Send a mobile push notification                                     |

---

## Alert Message Format

```
Price significantly above VWAP detected on EURUSD (Timeframe: PERIOD_M1)
Price: 1.08640, VWAP: 1.08421
```

---

## Installation

1. Copy `VWAP_001.mq4` to `MQL4/Scripts/` in your MT4 data folder
2. Compile in MetaEditor (F7)
3. Drag onto any chart from Navigator → Scripts
4. Configure inputs and click **OK**

> **Note:** VWAP resets each time the script is restarted, as it accumulates from bar 0 to `iBars()` on each run. For a true daily VWAP reset, restart the script at the beginning of each trading session.

---

## Requirements

- MetaTrader 4 (`#property strict` compatible build)
- MQL4 compiler (MetaEditor)

---

## License

MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
