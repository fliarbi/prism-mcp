# Electric vehicles in India

> A report page built from one kind of source: the figures that news articles state, each counted once, with the number of articles that gave it.
> Every number on the page comes from a public Prism MCP call listed below.

**Subject:** electric vehicles in India · **Retrieved:** 2026-12-22 · **Tools:** `news_figures`, `news_figure_map`, `news_series`, `news_counted`, `news_outlook`, `news_geography`, `news_trends`, `research_question_table`

**Full report** (charts, maps and tables, light and dark): [`index.html`](index.html), or the [hosted copy](https://fliarbi.com/demo/docs/ev-india-prism-mcp-46b7a45b.html).

**What was read:** 23,254 reported figures from 8,638 news articles.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/overview-dark.png">
  <img alt="Top of the report. 2.3 million electric vehicles sold in India in 2025, with a line of yearly sales from 50,000 in 2016. Below: eight key figures, the EV share of car sales by year (1%, 2%, 2.5%, 5%), and findings that said sales rose or fell by quarter." src="./assets/overview-light.png" width="100%">
</picture>

## Key figures

| Figure | What it is | Reported by |
|---|---|---|
| **2.3 million** | electric vehicles sold, 2025 | 19 articles |
| **1.4 million** | electric two-wheelers sold, FY2025-26 | 9 articles |
| **830,000** | electric three-wheelers sold, FY2025-26 | 2 articles |
| **5%** | of car sales electric, 2025 (1% in 2022) | 2 articles |
| **164 of 183** | findings on EV sales since 2020 that say sales rose | |
| **₹1.18 lakh** | middle price of an electric scooter | 231 prices read |
| **₹20 lakh** | middle price of an electric car | 183 prices read |
| **449 km** | middle range claimed for an electric car | 43 claims read |
| **295,341** | EV registrations in Maharashtra, FY2025-26, the largest figure reported for a state | |
| **30%** | of sales electric by 2030, the target quoted most often | |

## What the page holds

Market, year by year, segments (two-wheelers, three-wheelers, cars, buses), prices and range, maps by state, the outlook to 2030, charging and subsidy, news coverage, and what studies and news say drives or holds back adoption.

## Read with care

- A year's value is the one most articles gave. Other reported values are in the chart's hover text.
- State figures are the latest reported for each state, so their periods differ. Each is shown with its period.
- Some state figures rest on a single article. Punjab's 72.7% EV share (Nov 2022) is one, and it is far out of line with every other state.
- Prices and ranges are read from the wording of articles. They describe what the news mentions, not what was sold.

## The calls

```bash
H=(-H "Authorization: Bearer $PRISM_KEY" -H "Content-Type: application/json")
U=https://radar-api.fliarbi.com/prism/v1

# reported figures, each once, with how many articles gave it (repeated for two-wheelers, cars, buses, charging ...)
curl -s $U/news.figures "${H[@]}" -d '{"term":"ev sales in india","cards":12,"claims":14}'

# the same figures on the map of India: registrations, sales and share by state
curl -s $U/news.figure_map "${H[@]}" -d '{"term":"ev sales in india"}'

# rose or fell, quarter by quarter
curl -s $U/news.series "${H[@]}" -d '{"term":"ev sales in india","subject":true}'

# one value read from the wording of each article: prices and claimed range
curl -s $U/news.counted "${H[@]}" -d '{"term":"electric scooter in india","question":"what is the price of the electric scooter, by company that makes it"}'
curl -s $U/news.counted "${H[@]}" -d '{"term":"electric car in india","question":"what is the price of the electric car, by company that makes it"}'
curl -s $U/news.counted "${H[@]}" -d '{"term":"electric car in india","question":"how many kilometres of range does the electric car claim"}'

# forecasts and targets, by the year they are for
curl -s $U/news.outlook "${H[@]}" -d '{"term":"ev sales in india"}'

# where and when the coverage is
curl -s $U/news.geography "${H[@]}" -d '{"term":"electric vehicle","level":"state","limit":200}'
curl -s $U/news.trends "${H[@]}" -d '{"term":"electric vehicle","granularity":"quarterly","country":"india","since":"2019-01-01"}'

# what studies and news say, grouped into a table
curl -s $U/research.question_table "${H[@]}" -d '{"question":"what holds back electric vehicle adoption in india"}'
```

Over MCP the same calls are `news_figures`, `news_figure_map`, `news_series`, `news_counted`, `news_outlook`, `news_geography`, `news_trends` and `research_question_table`.
