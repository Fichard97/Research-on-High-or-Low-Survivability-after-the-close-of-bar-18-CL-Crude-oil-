This project studies the first 90 minutes of the CL crude oil futures session, which is 18 five-minute bars starting at the 09:30 New York open. The research question is whether the position of the 18th bar's close inside the 18-bar range shows which extreme, the high or the low, is more likely to remain the extreme of the day.

The study uses 212,876 five-minute bars (November 2023 to November 2026) and 649 ordinary sessions, with Federal Reserve decision, jobs-report and CPI days removed. All classifications are made at the close of bar 18 and all outcomes are measured on later bars, so nothing depends on information that was not yet available.

Main finding: after a bar 18 close in the upper third of the range, the 18-bar low held as the day's low in 75% of sessions. After a close in the lower third, the 18-bar high held in 67%. The effect is strongest for medium-sized ranges and appears in each year tested, though weaker in 2026. Part of the effect is mechanical, since price is already far from the opposite extreme.

Contents:

A research paper (PDF) with method, results, limitations and references.
A Pine Script v6 indicator that shows a table in the top right of a TradingView chart after bar 18 closes. The table gives the range class, the close location, and the historical survival rates of the 18-bar high and low.
Related indicators for the opening gap and range targets.

The work was inspired by the price action methodology of Dr. Al Brooks. It is not affiliated with or endorsed by him.

Limitations: one contract, three years, and thresholds set on the same data without out-of-sample testing. The figures show how often a level held, not trade profitability. This is research, not financial advice, and it does not place trades.
