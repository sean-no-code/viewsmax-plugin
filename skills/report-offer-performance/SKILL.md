---
name: report-offer-performance
description: Summarize how the user's ViewsMax offers and tracked links are performing — video views, clicks, calls booked, email sign-ups, sales revenue, and daily click and revenue trends for a date range. Use for questions like "how did my offers do last month", "which offer made the most money", or "is traffic going up".
---

# Report offer performance from ViewsMax

## 1. Pin down the window

Use the dates the user gives. If they don't give any, use the last 28 days and
say so. Send `from`/`to` as ISO-8601 dates.

## 2. Pull the numbers

1. Call `get_offer_stats` for the window to get totals: video views, clicks,
   calls booked, email sign-ups, and sales revenue.
2. Call `get_stats_timeseries` for the same window to get daily clicks and
   attributed revenue. Add `event_id` when the user asks about one offer.
3. Call `list_offers` when the user wants a per-offer breakdown. It returns
   one summary per offer: link count, clicks, visitors, conversions, and
   revenue.
4. Call `get_offer` with an offer's id when the user wants a per-link
   breakdown. It returns that offer's tracked links, each with its URL,
   placement, clicks, conversions, and revenue. Links come a page at a time;
   when `links_has_more` is true, ask for the next page.

## 3. Present it

Lead with a short answer to the user's question, then show:

- **Totals** for the window.
- **Top offers or links**, ranked by the metric the user cares about. If they
  didn't say, rank by revenue, then by clicks.
- **Trend:** compare the first and second half of the window, or week over
  week. Name the best and worst days.
- **Next step:** one or two concrete suggestions that follow from the numbers,
  such as moving a high-converting link to a busier placement.

## If offers aren't in the user's plan

Offers and tracked links aren't part of every ViewsMax plan. If any tool here
returns `status: not_on_plan`, tell the user that offers aren't included in
their current plan and stop. Don't suggest upgrading or mention prices.

## Accuracy rules

- Report only metrics the tools returned. If you calculate a rate, such as
  revenue per click, show the formula and label it as calculated.
- `site_visitors` (in `get_offer_stats` and `get_stats_timeseries`) counts
  everyone who visited the user's pages, from any source. `clicks` and
  `link_visitors` count people who came through a tracked link. Don't compare
  the two or divide one by the other.
- `get_offer_stats` totals are all-time for the offers it covers. For numbers
  inside a date range, use `get_stats_timeseries`.
- Zero-filled days in the time series mean no recorded activity. They don't
  mean missing data.
- `get_stats_timeseries` returns at most 366 days per call. When `truncated`
  is true, say which days are covered, and call again for earlier days if the
  user needs them.
- If every metric is empty, say tracking may not be installed or links may not
  be live yet, and point the user to the track-offer skill. Don't guess why.
