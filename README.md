# QuantLab — does a published leverage rule survive its own publication?

A Python engine that reproduces published trend-following and leverage
research, then asks whether it held up *after* it was published. Every cost
and every assumption is listed below, including the ones I chose myself.

## The question and the honest test

Gayed & Bilello (2016, *Leverage for the Long Run*) proposed holding a
leveraged equity fund only while the index is above its 200-day moving
average. My v1 rule, **LRS-VT**, adds volatility targeting (Moreira & Muir
2017) and holds 10-year Treasuries when risk-off. The test is the decade
*after* the paper was published, 2016-07-01 → 2026-07-07. The asset is the
Nasdaq Composite, run as a simulated 3x daily-reset fund, net of fund fees,
financing and 10 bps per switch (`results_out_of_sample.csv`):

| Nasdaq Composite, 2016-07 → 2026-07 | CAGR | Sharpe | Max drawdown |
|---|---|---|---|
| 3x SMA200 (the paper's rule, as published) | 42.5% | 0.95 | −56.7% |
| **3x LRS-VT (v1: SMA200 + vol targeting + Treasuries)** | **39.2%** | **0.93** | **−45.5%** |
| 3x buy & hold | 35.8% | 0.77 | −82.2% |
| 1x buy & hold | 18.9% | 0.79 | −36.0% |

What this does and doesn't show:

- **Drawdown is the robust result.** Both rules held 3x leverage with a
  drawdown 25–37 points shallower than 3x buy & hold.
- **The Sharpe gain is weak evidence.** On its own, a 10-year Sharpe estimate
  near 0.9 has a standard error of roughly 0.38 (Lo 2002, assuming i.i.d.
  returns). That doesn't rule out a real edge, but it's one decade, and one
  that was kind to tech.
- **Vol targeting didn't add Sharpe in this decade; it cut drawdown.** The
  plain 200-day rule did as well on Sharpe. Over the full 1971–2026 history,
  vol targeting is what takes the 3x drawdown from −90.1% (3x SMA200) to
  −55.9% (LRS-VT), per `results_full_history.csv`.
- **Only the SMA200 row is cleanly out of sample.** The 200-day average is the
  paper's parameter. The vol-targeting details (a 20-day window, an expanding
  long-run estimate with a 504-day warm-up, and the estimator's form) are my
  choices. I made them after comparing alternatives on data that includes
  this decade.

The refinements further down (v2, Defense, 60/40, Fortress) were developed
while studying 2010–2026, so their numbers for this window are **in-sample**.

## Read this before believing any of it

1. **A backtest is not a promise.** 25.4% is what the v1 rules *would have*
   earned on the Nasdaq Composite from 1971 to 2026. Past performance does
   not guarantee future results. Anyone claiming a guaranteed CAGR is lying
   to you.
2. **The drawdowns are real and brutal.** v1 lost **−56% peak to trough** and
   **−30% in its worst year**. Most people can't hold through that, and
   selling at the bottom turns a paper drawdown into a permanent loss.
3. **Survivorship of the idea.** The US equity market is history's best
   performer, and the same rules earned less on other markets. The 2016+
   window is the strongest evidence here, but it is one decade, and one that
   was kind to tech.
4. **The refinements are in-sample.** The parameters that distinguish v2,
   Defense and Fortress were chosen by comparing backtests over the full
   history, which includes 2016–2026. The search ran in scratch scripts that
   were not committed, so the number of configurations tried isn't recorded.
   `run_research.py` prints all configs under one "after publication"
   heading. Only the B&H, SMA200 and TSMOM rows there are untouched published
   rules.
5. **Several inputs are my choices, not data** (see
   [Parameters](#parameters-from-the-papers-and-chosen-by-me)). The biggest is
   the dividend correction: a flat yield is added to every daily index
   return *before* leverage. At 3x, Nasdaq's 0.6%/yr becomes about
   +1.8 pp/yr of return in every 3x result.
6. **Execution is at the signal close.** Signals use only data up to the
   prior close, so there is no look-ahead. But the trade happens at that same
   close, with no extra day of delay. Trading at the next open would cost the
   overnight gap, and that cost isn't measured here.
7. **Taxes are not modelled.** About 6 switches a year generate mostly
   short-term capital gains. In a taxable account, results will be materially
   worse.
8. **Leveraged ETFs can behave badly** in ways a daily simulation can't fully
   capture: gap opens through stops, financing spreads blowing out, fund
   closures.
9. **Price data isn't pinned.** It is downloaded from Yahoo and cached locally
   in `data_cache/`, which is not committed. Adjusted series get restated, so
   a fresh run can differ slightly from the committed `results_*.csv`.
10. **This is education and research, not investment advice.**

## The refinements (developed on the same data, so not out of sample)

![LRS-VT2 equity curve, full history](chart_flagship.png)

*The chart shows LRS-VT2 over 1971–2026. Its subtitle reads "1-day execution
lag"; see item 6 above for what execution actually means here.*

**The "LRS-VT2" strategy compounded at 28.0%/year for 55 years
(1971–2026) in backtest**, net of fund fees, financing costs and transaction
costs. LRS-VT (v1, 25.4%/yr, simpler, lower drawdown) is the baseline tested
above. From 2016 to 2026, LRS-VT2 compounded at 41.9%/yr on the Nasdaq
Composite. v2 was designed while studying that window, so that figure is
in-sample.

**Why v2:** trend filters lag V-shaped rebounds (Jan 2019, Apr 2020,
Jan 2023), and at 3x leverage those first weeks off the bottom are most of
the gap to buy & hold. v2 adds three literature-standard fixes:

- **Two-speed ladder:** go risk-off only below BOTH the 50d and 200d SMA.
- **Conditional vol management:** scale volatility only when 20d vol exceeds
  1.25x long-run vol (cf. Cederburg et al. 2020).
- **Absolute momentum on the defensive leg:** UST10 vs T-bills (Antonacci),
  which sidesteps 2022-style joint stock/bond selloffs.

On the TQQQ asset (3x Nasdaq-100, 2010–2026), this cuts the wealth gap to
buy & hold from 3.5x to 2.05x, while keeping the dot-com decade POSITIVE
(+8.4%/yr vs −49%/yr for 3x B&H). That gap figure is LRS-VT2's own. The
Defense and Fortress configs below trade more of the bull-market return for
shallower drawdowns, so they close less of it. The v2 refinements do hold
across the S&P 500, Nasdaq Composite and Nasdaq 100 over 40–76 years. But
they were developed on that same history, so treat their edge over v1 with
out-of-sample humility.

### Cutting drawdowns: the Defense frontier

Diagnosing the deep drawdowns showed two mechanisms:

- **Crashes that begin ABOVE the 200d SMA.** After a parabolic run, April
  2000 fell 25% before it touched the exit line.
- **Multi-year bears ground out at partial exposure.**

Two fixes, plus the mathematically efficient blend:

| Config (Nasdaq Comp, 1971–2026) | CAGR | MaxDD | Worst yr | Sharpe |
|---|---|---|---|---|
| LRS-VT2 | 28.0% | -66.6% | -41.7% | 0.75 |
| **LRS-Defense** (warning rung 0.5 + extension cap 0.25) | **30.2%** | **-60.2%** | -37.8% | 0.85 |
| **60/40 Defense + bond-momentum** | 21.9% | **-36.9%** | -22.9% | **0.89** |

On the Nasdaq-100 (TQQQ), the 60/40 blend halves max drawdown outright
(−77% → −37.5%). Sharpe RISES along this frontier, so blending with the
defensive leg is the efficient way to buy drawdown reduction. The bond
frontier costs about 2pp of CAGR per 6pp of drawdown reduction.

Signal-level alternatives were tested and rejected:

- **Re-entry throttling** made drawdowns worse; mid-bear rallies are net
  cushioning.
- **Equity-curve governors** halved drawdown but collapsed CAGR to 12–18%,
  because they stayed de-levered through recoveries.
- **Per-stint stops** were mechanically redundant below the fast SMA.

### LRS-Fortress: adding gold

**LRS-Fortress beats that frontier by adding a second return source: gold.**
It is 70% LRS-Defense equity with a gold-augmented defensive rotation, plus
30% in a 2x gold-trend sleeve (Faber 2007 rule; implementable via UGL). In
the rotation, risk-off money goes to whichever of UST10 or gold is stronger
by 12-month momentum, or else to T-bills. Gold is the crisis asset that
carried 2000–03 and the 1970s.

On the Nasdaq Composite, 1971–2026, compared with LRS-VT2:

| | LRS-Fortress | LRS-VT2 |
|---|---|---|
| CAGR | 28.0% | 28.0% |
| Max drawdown | −49.3% | −66.6% |
| Sharpe | 0.94 | 0.75 |
| Worst year | −34.0% | −41.7% |

Every drawdown episode in those 55 years stays below −50% (2008: −49.3%,
recovered in 10 months).

Gold data is LBMA monthly before 2001 and COMEX daily after. The monthly
data's smoothing never touches a drawdown episode, because they all fall in
the daily-futures era.

Caveats:

- The Nasdaq-100 version still reaches −53.6%; dot-com was crueler there.
- The config was assembled while studying the very crises it defends
  against. Its 2016+ figures (31.8% CAGR at −47.2%) are in-sample for the
  same reason.

## The strategy (every piece is published research)

| Component | Rule | Source |
|---|---|---|
| Asset | Nasdaq Composite via a 3x daily-reset leveraged fund (e.g. TQQQ tracks the Nasdaq-100 version) | Gayed & Bilello (2016) |
| Regime filter | Hold only when the index closes **above its 200-day SMA**; leverage compounds well in low-vol uptrends and destroys itself below the SMA | Gayed & Bilello, *Leverage for the Long Run* — 2016 Charles H. Dow Award |
| Volatility targeting | Scale the position by `min(1, σ_longrun / σ_20day)` — de-lever into vol spikes (1987, 2020) that hit while still above the SMA | Moreira & Muir (2017), *Volatility-Managed Portfolios*, Journal of Finance |
| Risk-off asset | 10-year Treasuries (not cash) when below the SMA — they rally in the flights-to-quality that coincide with equity crashes | Antonacci (2014); Faber (2007) |

### Parameters: from the papers, and chosen by me

The 200-day SMA, the 12-month momentum lookback and the 10-month gold SMA
are the published values. The long-run volatility is an expanding,
point-in-time estimate, with no look-ahead. Everything else below is my
choice:

| Chosen by me | Value | Where |
|---|---|---|
| Realized-vol window | 20 days | `quantlab/strategies.py` |
| Warm-up before long-run vol exists (position is 0 until then) | 504 days | `quantlab/strategies.py` |
| Fund expense ratio | 0.95%/yr (real UPRO/TQQQ fees) | `quantlab/leverage.py` |
| Financing spread on borrowed notional | T-bill + 0.50% | `quantlab/leverage.py` |
| Transaction cost | 10 bps per full switch | `quantlab/backtest.py` |
| Dividend yield added to price returns | S&P 2.9%, Nasdaq 0.6%/yr, flat | `run_research.py` |
| Defensive Treasury maturity | 10 years | `run_research.py`, `quantlab/bonds.py` |
| v2 / Defense: fast SMA, vol veto, warning rung, extension cap | 50d, 1.25×, 0.5, 0.25 | `quantlab/strategies.py`, `run_research.py` |
| Fortress: sleeve split, gold-sleeve leverage | 70/30, 2× | `run_research.py` |
| Indian cash yield (Nifty runs) | 6.5%/yr, flat | `quantlab/india.py` |

## Realism (what the backtest charges you)

- **0.95% expense ratio** and **T-bill + 0.50% financing** on the borrowed 2x
  notional, which matches real 3x funds (UPRO/TQQQ). Volatility decay
  emerges automatically from daily compounding.
- **10 bps transaction cost** per full switch (~6 switches/year).
- **Signals use only data up to the prior close, and execute at that close.**
  The position for day *t* is decided at the close of *t−1*
  (`signal.shift(1)` in `quantlab/strategies.py`).
- Simulated Treasury returns are validated at **0.947 daily correlation**
  against the real IEF ETF (2002–2026), and run slightly conservative.
- **Dividend correction.** Yahoo's index series are price-only, while
  leveraged funds' swaps earn total return, so a flat yield is added daily
  (Nasdaq +0.6%/yr, below its ~0.8–1.3% history). It is a typed-in constant,
  not dividend data, and it is levered with everything else.

## Run it

```bash
pip install pandas numpy yfinance matplotlib
python run_research.py
```

Outputs:

- full-history and post-publication tables for the complete
  {index} × {leverage} × {strategy} matrix
- a decade-by-decade breakdown
- `results_*.csv` and `chart_flagship.png`

Data is cached in `data_cache/` after the first run (not committed; see
item 9 above).

## Nifty 500 extension (India + local AI analyst)

`run_nifty500.py` applies the trend-filter research to **every Nifty 500
constituent** (NSE official list). For each stock it compares buy & hold with
the 200-day SMA filter, with idle cash at the Indian T-bill yield. Results
are ranked and saved to `results_nifty500.csv`.

On the 396 stocks with at least 5 years of history, the filter cut max
drawdown on 88% of names but improved Sharpe on only 44%. Median CAGR was
16.6%, against 19.6% for buy & hold. That is drawdown control, not alpha.
Survivorship bias also applies, because the run uses today's constituent
list.

A **local Ollama 7B model** (qwen2.5:7b) writes the research commentary in
`NIFTY500_REPORT.md`. It is fully free and offline. The LLM narrates the
engine's numbers and never invents them.

```bash
python run_nifty500.py                  # full Nifty 500 (default)
python run_nifty500.py niftymidcap150   # Nifty Midcap 150 only
# needs Ollama running with qwen2.5:7b pulled
```

## TradingView

`tradingview/LRS_VT.pine` implements the strategy live:

1. Open a **daily** chart of the fund you'd trade (e.g. TQQQ).
2. Paste the script into the Pine Editor.

It computes the regime on the underlying index and sizes the position by
the vol target. It fills at the signal bar's close
(`process_orders_on_close`), the same execution as the Python engine, and
sends alerts for risk-on, risk-off and rebalance. When risk-off it goes flat,
so park real proceeds in T-bills or Treasuries yourself (SGOV/IEF).

`tradingview/LRS_India.pine` is the 1x Indian adaptation (no leveraged equity
ETFs exist in India) for NSE stocks, index ETFs and indices:

- **Two-speed trend ladder**, validated on the Nifty Midcap 150 backtest:
  ladder median Sharpe 0.49 vs 0.43 for the plain 200d filter, and it beats
  B&H Sharpe on 54% of stocks.
- **Vol veto** off by default (marginal at 1x).
- **Liquid fund** when risk-off.

## Project layout

```
quantlab/
  data.py            # yfinance loading + local CSV cache
  leverage.py        # daily-reset leveraged fund simulation (fees + financing)
  bonds.py           # constant-maturity Treasury total returns from yields
  strategies.py      # SMA regime, TSMOM, vol-managed regime (all lag-adjusted)
  backtest.py        # positions -> net returns (costs, defensive asset)
  metrics.py         # CAGR, Sharpe, Sortino, drawdown, decade breakdown
  report.py          # equity-curve + drawdown chart
  india.py           # Nifty 500 universe + bulk price download
  ollama_analyst.py  # local-LLM research commentary (Ollama)
run_research.py      # the US research run
run_nifty500.py      # the Nifty 500 cross-sectional run
```
