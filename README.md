# Breakout Alignment (Pine Script v5)

TradingView indicators that read trend from candle breakouts and check
whether the Weekly, Daily and H4 timeframes agree.

## The rule

**Key levels (pointy shapes)**
- **A shape (peak):** a bullish candle followed by a bearish candle. The level is the top of the shape (the higher of the first close and the second open).
- **V shape (trough):** a bearish candle followed by a bullish candle. The level is the bottom of the shape.

**Breakouts**
- **Bullish:** a bullish candle closes above any A level that has not been broken yet.
- **Bearish:** a bearish candle closes below any V level that has not been broken yet.
- Only **closed candles** count. A candle still in motion never makes a signal.
- The most recent breakout decides the trend arrow (↑ or ↓).

## Scripts

### 1. 3TF Breakout Alignment (W D H4)
- Marks the latest closed breakout on the timeframe you are viewing.
- Draws a line at the broken level.
- Shows a W / D / H4 arrow table with a status row ("FULL BUY", "2 of 3 UP", and so on).
- Alerts when all three timeframes line up.
- Table position and size can be changed in Settings.

### 2. Pair Alignment Scanner (W D H4)
- Shows W / D / H4 arrows for 6 pairs in one table.
- Tags a pair BUY or SELL when all three agree.
- One alert covers every pair.
- Pairs can be changed in Settings.

## How to use
1. Open TradingView, then the Pine Editor.
2. Paste the script in one go, then click **Add to chart**.
3. For the main indicator, use the H4 chart. For alerts, create an alert and pick the indicator's condition.
4. For the scanner, create one alert and choose **Any alert() function call**.

## Notes and limits
- Looks back 40 candles for an A or V level.
- TradingView allows about 40 timeframe lookups per script, so the scanner is limited to about 12 pairs.
- Higher timeframes use the last closed candle, so the table can be one candle behind live price.

## Disclaimer
These tools are for chart study only. They are not financial advice and do not guarantee profit. Test on many pairs and timeframes before you trade with real money.
