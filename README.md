# GSC Variation Banner

A bookmarklet that shows the percentage change between two periods at the top of the Google Search Console Performance report.
![GSC variation banner comparing two periods in Search Console](time-comparison-gsc.png)

## What it does

Reads the visible scorecards (Clicks, Impressions, CTR, Position) and pins a banner to the top of the page with, for each metric:

- the current and previous values
- the relative change: `(current - previous) / previous × 100`
- a verdict: **Better** (green), **Worse** (red) or **Flat** (grey)

For Position, a lower number counts as Better. For all other metrics, higher is Better.

The banner updates live when you change filters, dates or tabs, using a `MutationObserver` plus a 1-second refresh.

## Install

1. Create a new bookmark in your browser.
2. Paste the full `javascript:(function(){...})();` code as the bookmark URL.
3. Name it, e.g. `GSC variation`.

## Use

1. Open **Search Console > Performance**.
2. Choose **Compare** in the date filter, so the scorecards show two periods.
3. Click the bookmarklet.
4. Close the banner with the × button. Clicking the bookmarklet again replaces any existing banner rather than stacking a new one.

If no scorecards are visible, the banner tells you to open the Performance report first.
