# QuantWall

**NO BLACK BOXES · NO HYPE**

Quantitative trading research in the open: how to test a trading idea so you stop fooling yourself.
This repository holds the free notebooks behind the QuantWall videos, plus the channel's brand kit.

- YouTube: https://www.youtube.com/@quantwall
- Contact: hello@quantwall.org
- Website: https://quantwall.org (domain registered; site not built yet)

> Education only. Not financial advice. Numbers are computed from seeded, synthetic data unless a notebook says otherwise. See [DISCLAIMER](DISCLAIMER.md).

## How the notebooks work

- One notebook per video. A notebook is added on the day its video is published, so everything listed here is already out.
- Each notebook reproduces every number shown in its video from a seeded simulation. Change an input and see how the conclusion moves.
- No market data, no signals, no strategy. The notebooks teach the method, not a trade.
- Outputs are stripped, so you run each notebook yourself and see your own numbers.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab
```

## Index

### Start here

Short videos for the words the channel uses all the time.

| Notebook | Video | Published |
|---|---|---|
| [`s1_what_a_backtest_is`](notebooks/start-here/s1_what_a_backtest_is.ipynb) | [228 Trades, 228 Winners. What a Backtest Really Is](https://youtu.be/_XfqFv38_Co) | 2026-11-13 |
| [`s2_what_a_future_is`](notebooks/start-here/s2_what_a_future_is.ipynb) | [Nothing Was Delivered. The Money Moved Anyway. What a Future Is](https://youtu.be/rtthWT1AiQk) | 2026-12-01 |
| [`s3_volatility`](notebooks/start-here/s3_volatility.ipynb) | [Same Average, Late 5 Days a Month: What Volatility Really Is](https://youtu.be/tdPOPSqiyZM) | 2026-12-04 |
| [`s4_drawdown`](notebooks/start-here/s4_drawdown.ipynb) | [Down 50%, Up 50%, Still Down 25%: What a Drawdown Really Is](https://youtu.be/bEF3SxAmzgk) | 2026-12-08 |
| [`s5_could_this_be_luck`](notebooks/start-here/s5_could_this_be_luck.ipynb) | [Could This Just Be Luck? The One Number That Tells You](https://youtu.be/hh7Vv1vFAhk) | 2026-12-11 |

### Introduction

What we look for, how we test, and what this channel will never do.

| Notebook | Video | Published |
|---|---|---|
| [`02_what_we_look_for`](notebooks/introduction/02_what_we_look_for.ipynb) | [What a Real Trading Edge Looks Like (It's Smaller Than You Think)](https://youtu.be/VMEAh_eI2Cw) | 2026-10-31 |
| [`03_why_systematic`](notebooks/introduction/03_why_systematic.ipynb) | [Why I Test Trading Ideas With Rules, Not Charts](https://youtu.be/jBQ1JV3Vjy0) | 2026-11-03 |
| [`04_why_trust_this_channel`](notebooks/introduction/04_why_trust_this_channel.ipynb) | [I Made a "Perfect" Trading Channel From Pure Noise](https://youtu.be/eg9IdHXK5oU) | 2026-11-06 |
| [`05_the_map`](notebooks/introduction/05_the_map.ipynb) | [Two Backtests, Both Wrong: What Happens Before (and After) the Test](https://youtu.be/kfYqeTbW9ho) | 2026-11-10 |
| [`06_what_you_need`](notebooks/introduction/06_what_you_need.ipynb) | [Can You Actually Do Quant Research at Home? Yes, on Your Laptop](https://youtu.be/TfJM1O7dVSY) | 2026-11-17 |

### Data

Can you trust the numbers underneath a backtest?

| Notebook | Video | Published |
|---|---|---|
| [`10_can_i_trust_this_data`](notebooks/data/10_can_i_trust_this_data.ipynb) | [This Backtest Made 6% a Year on Fake Companies (Survivorship Bias)](https://youtu.be/481hrQRRyKc) | 2026-11-20 |
| [`13_the_audit`](notebooks/data/13_the_audit.ipynb) | [Is Your Price Data Lying? 6 Checks to Run Before Any Backtest](https://youtu.be/d8COB1Wji-E) | 2026-12-15 |

### The wall

A process that says no before you see a result.

| Notebook | Video | Published |
|---|---|---|
| [`21_what_the_wall_is`](notebooks/the-wall/21_what_the_wall_is.ipynb) | [57% to 8%: The One Change That Made Results Honest](https://youtu.be/fQRGBChQ4ww) | 2026-11-24 |
| [`22_the_traps`](notebooks/the-wall/22_the_traps.ipynb) | [Same Data, 29 Teams, 29 Answers: How Smart People Fool Themselves](https://youtu.be/_I9Ncoak48Q) | 2026-11-27 |
| [`226_halloween`](notebooks/the-wall/226_halloween.ipynb) | ["Sell in May and Go Away": 100 Years of Data, and Why We Never Tested It](https://youtu.be/RpAWOhXzk2Q) | 2026-12-22 |
| [`23_charts`](notebooks/the-wall/23_charts.ipynb) | [We Don't Trade From Charts. Here's Why (With 1,000 Fake Markets)](https://youtu.be/eVsgruhwmQU) | 2026-12-29 |
| [`24_mechanical_decisions`](notebooks/the-wall/24_mechanical_decisions.ipynb) | [Who Decides If Your Strategy Passes? (It Shouldn't Be You)](https://youtu.be/VVVVVvYRL4M) | 2027-01-01 |

### AI

What happens when an AI helps you test an idea.

| Notebook | Video | Published |
|---|---|---|
| [`57_ai_desk_on_noise`](notebooks/ai/57_ai_desk_on_noise.ipynb) | [We Fed a Viral "AI Trading Desk" Fake Markets. It Approved 42 Trades.](https://youtu.be/cr0yMdmxPV0) | 2026-11-12 |
| [`53_five_bugs`](notebooks/ai/53_five_bugs.ipynb) | [The 5 Bugs AI Writes Into Your Backtest (And How to Catch Them)](https://youtu.be/yeweBcnPcP4) | 2026-12-18 |
| [`54_machine_speed`](notebooks/ai/54_machine_speed.ipynb) | [An AI Agent Tried 8,000 Strategies Overnight. Here's What It Found in Pure Noise](https://youtu.be/Lkwv0TkmA9Y) | 2026-12-25 |

### Specials

One-off videos.

| Notebook | Video | Published |
|---|---|---|
| [`buffett_record`](notebooks/specials/buffett_record.ipynb) | [Was Warren Buffett Lucky? We Tested His 60-Year Record](https://youtu.be/k9108qBUwAY) | 2026-12-03 |

## Repository layout

| Path | What it is |
|---|---|
| `notebooks/` | One notebook per published video, grouped by section |
| `brand/` | Logo, avatar, banner, colours, type, channel text and templates |
| `scripts/check.py` | The checks every notebook must pass |
| `DISCLAIMER.md` | Full legal disclaimer |
| `LICENSE` | MIT |

## Licence

Code and notebooks are MIT licensed. The QuantWall name, logo and channel artwork are not: please ask before reusing them.
