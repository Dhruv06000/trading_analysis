# Bitcoin Sentiment × Hyperliquid Trader Analysis

---

## What I Did

I had two datasets — a daily Bitcoin Fear & Greed Index going back to 2018, and over 211,000 trade records from 32 traders on Hyperliquid covering May 2023 to May 2025.

The core idea was simple: match each trade to the sentiment of that day, then see if sentiment actually changes how traders perform. I joined the two datasets on date, filtered down to only _closed_ trades (since those have real, realised PnL), and ended up with ~84,000 trades to work with across 479 trading days.

From there I looked at average PnL, win rates, trade direction, position sizing, and which coins performed best — all broken down by the five sentiment categories: Extreme Fear, Fear, Neutral, Greed, and Extreme Greed.

---

## What I Found

The single clearest pattern: **traders make more money when the market is fearful, not when it's greedy.**

Fear days had the highest average PnL at $126 per trade and the best win rate at 88.6%. Extreme Greed, on the other hand, was the worst — just $46 average PnL and the worst win-to-loss ratio (0.52), meaning when traders lost during Greed, they lost nearly twice what they won. That's a bad deal even if you're winning most of the time.

What surprised me was the position sizing. During Fear, traders were putting in an average of $7,816 per trade. During Extreme Greed, that dropped to $3,112. So the traders who were profitable weren't just getting lucky — they were actively sizing up when sentiment was negative and pulling back when everyone else was euphoric. That's a deliberate strategy, not coincidence.

The direction data backed this up too. During Greed periods, nearly 59% of closed trades were short closings — traders were actively fading the rally. During Fear, 65–67% were long closings — they were buying the dip. Classic contrarian behaviour, and it was working.

On the coin side, HYPE was the standout during Fear ($840K total PnL across all traders), while SOL held up well in both Fear and Greed. That suggests SOL is a more consistent hold, while HYPE is better treated as a sentiment-driven trade — accumulate in fear, take profits before the crowd arrives.

I also profiled the top trader (anonymised, ending ...012), who made $1.6M total. Nearly 70% of that came during Fear periods, with a 100% win rate under Extreme Fear. Under Extreme Greed, their win rate collapsed to 26% and they lost $40K. Even the best trader in the dataset got hurt by ignoring sentiment.

---

## What This Means for Trading

A few things I'd take away from this:

When the Fear & Greed index drops below 30, that's worth paying attention to — not as a signal to panic, but as a window to look for entries. The data shows this is when the sharpest traders are increasing size and going long.

When it pushes above 75 into Extreme Greed, the smart move seems to be reducing exposure or flipping short. The average trade size drops, win rates fall, and even the best traders struggle. The market is pricing in too much optimism at that point.

For coin selection — SOL and ETH seem to work across all conditions, but if you want to add something higher-beta during a fear phase, HYPE has been the one to watch in this dataset.

One thing I'd be careful about: the win rate during Extreme Greed was still 87%, which looks good on the surface. But the W/L ratio tells a different story — those wins were small and those losses were big. Win rate alone is misleading; you need to look at the size of wins vs losses together.

---

_Tools used: Python, pandas, matplotlib, seaborn_  
_[Dhruv Kumar]_
