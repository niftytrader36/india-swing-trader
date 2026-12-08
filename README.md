# India Swing Trader: build your own NSE stock screener with Claude

Bring your own rules. This Claude Code skill turns them into a working screener for NSE stocks:

1. **Claude interviews you**: universe (Nifty 50 / Next 50 / 100 / 200 / 500, Midcap 150, Smallcap 250,
   F&O stocks, sector indices, or your own list), chart (5m, 15m, 1h, 2h, daily, weekly), capital and
   risk, the built-in momentum funnel or your own filters, and your exact entry, stop, target and exit rules.
2. It writes one **strategy card**, a small readable file such as
   `"when": ["rsi(14) crosses above 60", "weekly(close > sma(30))"]`, that you can share.
3. It **pulls the data** (free NSE lists, filings and Yahoo bars; Zerodha Kite history optional), **screens**
   the universe, and **sizes** each trade from your rules.
4. It **checks the news** for every trade plan: NSE filings (30 days) and India news headlines
   (14 days). Anything that cuts the other way (regulatory action, pledges, management exits, block
   deals) turns the plan to REVIEW, so you read it first.
5. It **backtests** your rules after Indian charges (in-sample vs out-of-sample, by market regime, by
   year, as a portfolio against the Nifty 500).
6. It **forward tests** them: it freezes the card and paper-trades every new signal.
7. You get an **interactive dashboard** with a chart for every stock. Each chart shows entry, stop,
   target, resistance, your moving averages and every past signal with its outcome.
   Open it in any browser, or with `serve` (an `http://127.0.0.1` link) inside the Claude app. Viewers
   that never run scripts (file previews, Quick Look) still show the funnel, every chart and the backtest.

Education and tooling, not investment advice. It never places an order.

## Install (one line)

Needs [Claude Code](https://claude.com/claude-code), git, and Python 3.8+ (already on macOS and most
Linux). Nothing else to install.

macOS / Linux:

```bash
git clone https://github.com/niftytrader36/india-swing-trader.git ~/.claude/skills/india-swing-trader
```

Windows (PowerShell):

```powershell
git clone https://github.com/niftytrader36/india-swing-trader.git $HOME\.claude\skills\india-swing-trader
```

Then start Claude Code and type `/india-swing-trader`, or say "build my screener".

Update to the latest version:

```bash
git -C ~/.claude/skills/india-swing-trader pull
```

Your strategies and data live in `~/india-swing-trader/` (or `$INDIA_SWING_HOME`), outside the skill
folder, so updating never touches them.

## Use

Claude asks the questions and runs everything. The commands underneath:

```bash
python3 screener.py card new my_setup --from ema_pullback   # start from an example card
python3 screener.py card show my_setup                      # your rules in plain words
python3 screener.py data --strategy my_setup                # download what the card needs
python3 screener.py backtest --strategy my_setup            # does it have an edge after costs?
python3 screener.py scan --strategy my_setup                # today's screen -> dashboard.html
python3 screener.py serve --strategy my_setup               # open the dashboard: prints an http://127.0.0.1 link
python3 screener.py forward start --strategy my_setup       # paper-trade it from now on
```

Your files live in `~/india-swing-trader/` (`strategies/`, `runs/`, `backtests/`, `forward/`).

Example cards: `funnel_momentum` (the momentum funnel preset), `ema_pullback`, `breakout_52w_weekly`,
`weekly_26w_breakout`, `hourly_trend_pullback`, `orb_15m_intraday`. They are examples, not
recommendations: several lose money after costs, and the backtest says so.

## Data and backtest fixes in this version

- **Missing days are filled.** Yahoo sometimes leaves a day out of the middle of its answer (during
  market hours it can drop yesterday's bar while returning today's). `data` now fills every session of
  the last 10 days a chart lacks from NSE's official end-of-day file, keeps those bars when Yahoo leaves
  them out again, and warns about charts still missing a recent session.
- **Placeholder bars are dropped.** Yahoo pads holidays and some days with flat zero-volume candles
  (open = high = low = close). They no longer reach the rules, where they looked like dojis and inside
  bars and counted toward time stops.
- **Intraday "flat by" exits on time.** `flat_by: "15:15"` now exits at the close of the bar that ENDS
  by 15:15 (the 15:00 bar on a 15m chart), not at the close of the bar that starts at 15:15 (15:30).
- **Unfinished sessions stay out of backtests.** An intraday backtest run during market hours stops at
  the previous session, so a trade that opened this morning is not scored as if it had closed.
- **The backtest window starts on the first possible trade.** The window, the in-/out-of-sample split
  and the Nifty 500 comparison now start after the rules' warm-up and the filters' history, not on the
  first day of data.
- **Older holes can be repaired.** `data --strategy NAME --repair` checks the whole history for
  sessions Yahoo left out and fills them from NSE's bhavcopy (old and new formats), scaled to Yahoo's
  split- and bonus-adjusted prices.
- **Short tests are not annualised.** A backtest shorter than a year reports "return over N sessions"
  instead of a CAGR blown up from a few weeks. "Time in market" counts every day a position was held,
  including day trades opened and closed in the same session.
- **The funnel adds up.** Every stock that leaves a funnel step is counted under a reason (stocks
  without enough history included), and the sector step says how many of the top sectors beat the
  Nifty 500.
- **Python setups use NSE ticks.** Entries, stops and targets from a Python setup are rounded to the
  NSE tick like a card's, so the same rules give the same trades either way.
- **The forward test starts on the right bar.** A daily card started after 15:30 begins with the next
  session; a weekly card begins with the next full week.
- **The chart draws Supertrend like TradingView.** Green under price in an uptrend, red over price in a
  downtrend, with a break at each flip (it used to be one line jumping across the candles). VWAP
  restarts at each session instead of being joined from one day to the next. The indicator values were
  already right: SMA, EMA, WMA, RSI, ATR, Supertrend, MACD, ADX/DMI, Bollinger Bands, Stochastic, CCI,
  ROC, VWAP and OBV were checked against TradingView's formulas.

## Honest limits

- Free Yahoo data is unofficial and can lag. 5m and 15m history is about 60 days, and 1h about 2-3
  years (import Kite history for more).
- Backtests use today's index list for the past (survivorship bias): long-hold trend and momentum
  strategies look better than they would have been. Inside a bar, the stop is assumed to come before
  the target. Taxes are not included.
- Supertrend starts in an uptrend on the first bar; TradingView starts in a downtrend. The two agree
  after the first flip, normally within the warm-up.
- A daily forward test started during market hours can only be checked after 15:30.
- A positive backtest is evidence, not proof: forward test it first.

## Credits

India Swing Trader started as a fork of
[marketfeedtelugu-screener](https://github.com/marketfeedtelugu/marketfeedtelugu-screener) (MIT
License), and keeps its copyright notice in `LICENSE`. This version renames the project, fixes the data
and backtest issues listed above, and adds the `weekly_26w_breakout` example.
