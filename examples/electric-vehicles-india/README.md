# Electric vehicles in India: a report you can rerun

This is a market report and a tutorial in one. Every table and chart below comes from the command printed above it. Each step then changes one part of the command and shows how the answer moves.

## The report in one table

| Finding | Value | Step |
|---|---|---|
| Electric vehicles sold in 2025 | **2,300,000** (2020: 119,000) | [1](#step-1-ask-for-the-sales-figures) |
| Electric two-wheelers sold in FY2025-26 | **1,400,000** | [2](#step-2-change-the-topic-keep-everything-else) |
| Electric three-wheelers and cars sold in 2025 | **800,000** and **177,000** | [2](#step-2-change-the-topic-keep-everything-else) |
| Most EV registrations: Maharashtra, FY2025-26 | **295,341** | [4](#step-4-put-it-on-the-map) |
| Middle price: electric scooter, electric car | **₹1.17 lakh**, **₹17.99 lakh** | [5](#step-5-ask-for-a-value-that-nobody-tabulated) |
| EV share forecast for 2030, middle of 56 | **32.91%**; most quoted target 30% | [6](#step-6-look-ahead) |
| Named most in the news as holding buyers back | **Cost** (23 articles) | [9](#step-9-ask-why) |

## Set up once

```bash
# 1. install the `prism` command (no sudo) and jq
curl -fsSL https://radar-api.fliarbi.com/prism/install.sh | bash
# 2. paste your API key, from https://fliarbi.com/radar/dashboard?tab=radarapi
prism login
```

Every step has the same shape: `prism call <tool> <options> --json`, piped to `jq` to pick the columns. In the red and green blocks, red is the old line and green is the new one. A call that finds nothing costs nothing; `prism pricing` lists the prices.

## Step 1. Ask for the sales figures

`news.figures` collects the numbers that articles state about a topic. Each number is counted once, together with how many articles gave it. The `jq` part keeps only the first yearly series.

```bash
prism call news.figures term="ev sales in india" --json |
  jq -r '.data.trends[0].points[] | select(.value) | [.period, .value, .reports] | @tsv'
```

| Year | Electric vehicles sold | Articles giving this value |
|---|---:|---:|
| 2016 | 50,000 | 36 |
| 2018 | 130,252 | 1 |
| 2019 | 166,828 | 2 |
| 2020 | 119,000 | 3 |
| 2021 | 311,000 | 3 |
| 2022 | 1,000,000 | 29 |
| 2023 | 1,530,000 | 19 |
| 2024 | 2,080,000 | 29 |
| 2025 | 2,300,000 | 28 |

```mermaid
---
config:
  xyChart:
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Electric vehicles sold in India, thousands"
  x-axis ["2018", "2019", "2020", "2021", "2022", "2023", "2024", "2025"]
  y-axis "thousand vehicles" 0 --> 2600
  bar [130, 167, 119, 311, 1000, 1530, 2080, 2300]
```

**What it says:** sales went from 119,000 in 2020 to 2,300,000 in 2025. The largest jump was 2021 to 2022, from 311,000 to 1,000,000. 2017 is missing because no article gave a value for it.

## Step 2. Change the topic, keep everything else

The `term` is the whole question. Put the vehicle in it and the same command answers for that vehicle.

Change one thing:
```diff
- prism call news.figures term="ev sales in india" --json |
+ prism call news.figures term="electric two-wheeler sales in india" --json |
    jq -r '.data.trends[0].points[] | select(.value) | [.period, .value, .reports] | @tsv'
```

| Financial year | Electric two-wheelers sold | Articles |
|---|---:|---:|
| FY2020-21 | 41,046 | 14 |
| FY2021-22 | 231,338 | 25 |
| FY2022-23 | 726,976 | 19 |
| FY2023-24 | 948,561 | 29 |
| FY2024-25 | 1,140,000 | 25 |
| FY2025-26 | 1,400,000 | 16 |

```mermaid
---
config:
  xyChart:
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Electric two-wheelers sold in India, thousands"
  x-axis ["20-21", "21-22", "22-23", "23-24", "24-25", "25-26"]
  y-axis "thousand vehicles" 0 --> 1600
  bar [41, 231, 727, 949, 1140, 1400]
```

**What changed:** the periods are now financial years (April to March), because that is how two-wheeler sales are reported. Do not put them on one axis with the calendar years of step 1.

Now three-wheelers:
```diff
- prism call news.figures term="electric two-wheeler sales in india" --json |
+ prism call news.figures term="electric three-wheeler sales in india" --json |
    jq -r '.data.trends[0].points[] | select(.value) | [.period, .value, .reports] | @tsv'
```

And cars:
```diff
- prism call news.figures term="electric three-wheeler sales in india" --json |
+ prism call news.figures term="electric car sales in india" --json |
    jq -r '.data.trends[0].points[] | select(.value) | [.period, .value, .reports] | @tsv'
```

| Year | Three-wheelers | Cars |
|---|---:|---:|
| 2022 | 352,710 | – |
| 2023 | 580,000 | 82,688 |
| 2024 | 700,000 | 100,000 |
| 2025 | 800,000 | 177,000 |

```mermaid
---
config:
  xyChart:
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Sold in India, thousands: three-wheelers (bars) and cars (line)"
  x-axis ["2023", "2024", "2025"]
  y-axis "thousand vehicles" 0 --> 900
  bar [580, 700, 800]
  line [83, 100, 177]
```

**What changed:** three-wheelers outsell cars by about 4.5 to 1 in 2025. The first command could not show this, because it answers for all vehicles together.

The place works the same way:
```diff
- prism call news.figures term="ev sales in india" --json |
+ prism call news.figures term="ev sales in delhi" --json |
    jq -r '.data.trends[0].points[] | select(.value) | [.period, .value, .reports] | @tsv'
```

| Year | EV registrations in Delhi | Articles |
|---|---:|---:|
| 2018 | 20,973 | 1 |
| 2019 | 23,222 | 1 |
| 2020 | 12,381 | 2 |
| 2021 | 25,814 | 3 |
| 2023 | 73,610 | 8 |
| 2024 | 85,285 | 3 |

**What changed:** the series is now registrations, not sales. Prism returns the measure that articles report for that place. Run `jq -r '.data.trends[].name'` on the same call to see the name of each series before you quote it.

## Step 3. Did sales rise or fall?

`news.series` reads statements of direction ("sales rose 20%", "registrations slipped") and counts them by period.

```bash
prism call news.series term="ev sales in india" subject=true --json |
  jq -r '.data.moves[0].bins | group_by(.p[:4])[]
         | [.[0].p[:4], (map(.up) | add), (map(.down) | add)] | @tsv'
```

| Year | Said sales rose | Said sales fell |
|---|---:|---:|
| 2021 | 17 | 2 |
| 2022 | 42 | 2 |
| 2023 | 82 | 15 |
| 2024 | 124 | 18 |
| 2025 | 72 | 19 |
| 2026 | 53 | 5 |

Drop the grouping to see quarters:
```diff
  prism call news.series term="ev sales in india" subject=true --json |
-   jq -r '.data.moves[0].bins | group_by(.p[:4])[]
+   jq -r '.data.moves[0].bins[]
-          | [.[0].p[:4], (map(.up) | add), (map(.down) | add)] | @tsv'
+          | [.p, .up, .down] | @tsv'
```

```mermaid
---
config:
  xyChart:
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Statements that EV sales rose (bars) or fell (line), by quarter"
  x-axis ["24 Q1", "24 Q2", "24 Q3", "24 Q4", "25 Q1", "25 Q2", "25 Q3", "25 Q4", "26 Q1", "26 Q2"]
  y-axis "statements" 0 --> 60
  bar [33, 19, 19, 53, 19, 10, 15, 28, 40, 13]
  line [2, 8, 3, 5, 7, 3, 5, 4, 4, 1]
```

| Quarter | Rose | Fell |
|---|---:|---:|
| 2024 Q1 | 33 | 2 |
| 2024 Q2 | 19 | 8 |
| 2024 Q3 | 19 | 3 |
| 2024 Q4 | 53 | 5 |
| 2025 Q1 | 19 | 7 |
| 2025 Q2 | 10 | 3 |
| 2025 Q3 | 15 | 5 |
| 2025 Q4 | 28 | 4 |
| 2026 Q1 | 40 | 4 |
| 2026 Q2 | 13 | 1 |

**What changed:** every year has far more rises than falls. By quarter you can see where that was weakest: in 2024 Q2, 8 of 27 statements said sales fell.

## Step 4. Put it on the map

`news.figure_map` holds the same kind of figures by state. List its measures first:

```bash
prism call news.figure_map term="ev sales in india" --json |
  jq -r '.data.measures[] | [.name, .unit, (.layers | length)] | @tsv'
```

| Measure | Unit | Periods you can map |
|---|---|---:|
| electric vehicle registrations | count | 9 |
| electric vehicle sales | count | 8 |
| electric vehicle share of car registrations | % | 7 |
| electric car registrations | count | 2 |
| electric vehicle penetration | % | 4 |
| EV share of overall sales | % | 2 |
| electric vehicle share | % | 7 |
| electric buses flagged off | count | 4 |

Then pick one:

```bash
prism call news.figure_map term="ev sales in india" --json |
  jq -r '.data.measures[] | select(.name == "electric vehicle registrations")
         | .layers[] | select(.label == "Latest known")
         | .areas | to_entries | sort_by(-.value.v)[:10][]
         | [(.key | ltrimstr("in/")), .value.v, .value.period] | @tsv'
```

Change one thing:
```diff
  prism call news.figure_map term="ev sales in india" --json |
-   jq -r '.data.measures[] | select(.name == "electric vehicle registrations")
+   jq -r '.data.measures[] | select(.name == "electric car registrations")
           | .layers[] | select(.label == "Latest known")
           | .areas | to_entries | sort_by(-.value.v)[:10][]
           | [(.key | ltrimstr("in/")), .value.v, .value.period] | @tsv'
```

| `electric vehicle registrations` | `electric car registrations` |
|---|---|
| <img src="./assets/map-ev-registrations.svg" alt="Map of India shaded by electric vehicles registered in each state" width="420"> | <img src="./assets/map-electric-car-registrations.svg" alt="Map of India shaded by electric cars registered in each state" width="420"> |

| Rank | All EVs: state | Registered | Period | Cars only: state | Registered | Period |
|---:|---|---:|---|---|---:|---|
| 1 | Maharashtra | 295,341 | FY2025-26 | Maharashtra | 30,596 | 2025 |
| 2 | Uttar Pradesh | 275,833 | FY2024-25 | Karnataka | 20,977 | 2025 |
| 3 | Madhya Pradesh | 200,000 | Jan 2025 | Kerala | 19,158 | 2025 |
| 4 | Rajasthan | 180,000 | Aug 2023 | Tamil Nadu | 15,185 | 2025 |
| 5 | Tamil Nadu | 174,477 | 2025 | Delhi | 14,834 | 2025 |
| 6 | Karnataka | 173,000 | FY2024-25 | Uttar Pradesh | 13,718 | 2025 |
| 7 | Andhra Pradesh | 130,000 | Dec 2024 | Gujarat | 11,584 | 2025 |
| 8 | Delhi | 107,000 | FY2025-26 | Rajasthan | 11,293 | 2025 |

**What changed:** Maharashtra leads both. Uttar Pradesh is second for all EVs and number 6 for cars, while Karnataka and Kerala move up to second and third. States with no reported value stay grey; they are not zero. Each state shows its own latest period, so read the period before you compare two states.

To compare states in the same year, choose a year instead of the latest value:
```diff
  prism call news.figure_map term="ev sales in india" --json |
    jq -r '.data.measures[] | select(.name == "electric vehicle registrations")
-          | .layers[] | select(.label == "Latest known")
+          | .layers[] | select(.label == "2021")
           | .areas | to_entries | sort_by(-.value.v)[:10][]
           | [(.key | ltrimstr("in/")), .value.v, .value.period] | @tsv'
```

Run it again with `"2023"` and set the two side by side:

| State | 2021 | 2023 |
|---|---:|---:|
| Uttar Pradesh | 66,701 | not reported |
| Karnataka | 33,306 | 152,663 |
| Tamil Nadu | 30,000 | 90,305 |
| Delhi | 25,809 | 73,683 |
| Kerala | 8,701 | 75,802 |
| Odisha | 5,626 | 44,545 |
| Jharkhand | 3,741 | not reported |
| Chandigarh | 123 | 2,103 |

## Step 5. Ask for a value that nobody tabulated

`news.counted` takes a plain question, reads the articles and pulls one answer out of each. Here: what does an electric scooter cost?

```bash
prism call news.counted term="electric scooter in india" \
  question="what is the price of the electric scooter" --json |
  jq -r '.data | (.by_year[] | [.year, .readings, .middle]),
                 ["all", .counted.readings, .summary.middle] | @tsv'
```

| Year | Prices read | Middle price |
|---|---:|---:|
| 2023 | 26 | ₹122,150 |
| 2024 | 69 | ₹115,000 |
| 2025 | 71 | ₹111,499 |
| 2026 | 54 | ₹140,757 |
| all | 223 | ₹117,428 |

Change one thing:
```diff
- prism call news.counted term="electric scooter in india" \
+ prism call news.counted term="electric car in india" \
-   question="what is the price of the electric scooter" --json |
+   question="what is the price of the electric car" --json |
    jq -r '.data | (.by_year[] | [.year, .readings, .middle]),
                   ["all", .counted.readings, .summary.middle] | @tsv'
```

| Year | Prices read | Middle price |
|---|---:|---:|
| 2024 | 42 | ₹13.49 lakh |
| 2025 | 61 | ₹18.90 lakh |
| 2026 | 25 | ₹23.60 lakh |
| all | 136 | ₹17.99 lakh |

**What changed:** the middle electric car costs about 15 times the middle scooter. Years with fewer than 10 readings are left out of both tables.

Same cars, different question:
```diff
  prism call news.counted term="electric car in india" \
-   question="what is the price of the electric car" --json |
+   question="how many kilometres of range does the electric car claim" --json |
    jq -r '.data | (.by_year[] | [.year, .readings, .middle]),
                   ["all", .counted.readings, .summary.middle] | @tsv'
```

```mermaid
---
config:
  xyChart:
    showDataLabel: true
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Middle range claimed for an electric car"
  x-axis ["2024", "2025", "2026"]
  y-axis "km" 0 --> 530
  bar [258.5, 430, 468]
```

**What changed:** the unit. The answer is now in kilometres: 375 km over 46 claims, and higher in 2025 and 2026 than in 2024. The last bar rests on only 9 claims.

**Check the ends before you quote an average.** Print the lowest, middle and highest reading, then reword the question slightly:

```bash
prism call news.counted term="electric scooter in india" \
  question="what is the price of the electric scooter" --json |
  jq -r '.data | [.counted.readings, .summary.lowest, .summary.middle, .summary.highest] | @tsv'
```

Change one thing:
```diff
  prism call news.counted term="electric scooter in india" \
-   question="what is the price of the electric scooter" --json |
+   question="what is the price of the electric scooter, by company that makes it" --json |
    jq -r '.data | [.counted.readings, .summary.lowest, .summary.middle, .summary.highest] | @tsv'
```

| Question | Prices read | Lowest | Middle | Highest |
|---|---:|---:|---:|---:|
| price of the electric scooter | 223 | ₹999 | ₹117,428 | ₹1,490,000 |
| … by company that makes it | 213 | ₹999 | ₹119,000 | ₹29,414,700,000 |

**What changed:** the middle hardly moved, but the highest became impossible. That reading is a petrol motorcycle in an article that misprinted its price as "Rs 2,94,147 lakh". The lowest, ₹999, is a booking fee. One bad reading ruins an average and leaves the middle alone, which is why the tables above use the middle.

## Step 6. Look ahead

`news.outlook` collects forecasts and targets by the year they are for.

```bash
prism call news.outlook term="ev sales in india" --json |
  jq -r '.data.quantities[] | select(.name == "electric vehicle share")
         | .by_year[] | select(.year == 2030) | [.n, .min, .median, .max] | @tsv'
```

Change one thing:
```diff
  prism call news.outlook term="ev sales in india" --json |
-   jq -r '.data.quantities[] | select(.name == "electric vehicle share")
+   jq -r '.data.quantities[] | select(.name == "electric vehicle sales")
           | .by_year[] | select(.year == 2030) | [.n, .min, .median, .max] | @tsv'
```

| For 2030 | Forecasts read | Lowest | Middle | Highest |
|---|---:|---:|---:|---:|
| EV share | 56 | 5% | 32.91% | 94.4% |
| EVs sold in a year | 59 | 376,000 | 10,000,000 | 37,000,000 |

Ask for the targets instead of the forecasts:
```diff
  prism call news.outlook term="ev sales in india" --json |
    jq -r '.data.quantities[] | select(.name == "electric vehicle share")
-          | .by_year[] | select(.year == 2030) | [.n, .min, .median, .max] | @tsv'
+          | .targets[] | [.value, .n] | @tsv'
```

```mermaid
---
config:
  themeVariables:
    pie1: "#5b9bd5"
    pie2: "#f0a35e"
    pie3: "#7fbf7b"
    pie4: "#c9a0dc"
---
pie showData
  title EV share targets quoted in the news
  "30%" : 52
  "80%" : 11
  "70%" : 7
  "50%" : 6
```

**What it says:** 30% by 2030 is the target quoted most, 52 times. Forecasts for the same year run from 5% to 94.4%, so quote the range with the middle. Different targets cover different vehicle types; read the sentence before you compare them.

## Step 7. Where is the news coming from?

Save the list of states once. `news.geography` covers the world, and this keeps the Indian rows.

```bash
STATES='["maharashtra","delhi","telangana","tamil nadu","karnataka","gujarat","uttar pradesh","kerala","haryana","rajasthan","punjab","west bengal"]'
```

```bash
prism call news.geography term="electric vehicle" level=state limit=60 \
  since=2021-01-01 until=2021-12-31 --json |
  jq -r --argjson s "$STATES" '.data.rows[] | select(.label | IN($s[])) | [.label, .articles] | @tsv'
```

Change one thing:
```diff
  prism call news.geography term="electric vehicle" level=state limit=60 \
-   since=2021-01-01 until=2021-12-31 --json |
+   since=2025-01-01 until=2025-12-31 --json |
    jq -r --argjson s "$STATES" '.data.rows[] | select(.label | IN($s[])) | [.label, .articles] | @tsv'
```

| State | Articles in 2021 | Articles in 2025 |
|---|---:|---:|
| Maharashtra | 1,033 | 3,310 |
| Telangana | 367 | 1,788 |
| Delhi | 1,220 | 1,342 |
| Karnataka | 828 | 1,107 |
| Tamil Nadu | 584 | 846 |
| Gujarat | 449 | 648 |
| Uttar Pradesh | not in the first 60 | 417 |

**What changed:** Delhi led in 2021 with 1,220 articles. In 2025 Maharashtra leads with 3,310, and Telangana is second.

## Step 8. Is attention growing?

```bash
prism call news.trends term="electric vehicle" country=india \
  granularity=yearly since=2020-01-01 --json |
  jq -r '.data.points[] | [.period[:7], .articles] | @tsv'
```

Change one thing:
```diff
- prism call news.trends term="electric vehicle" country=india \
+ prism call news.trends term="electric vehicle" country=china \
    granularity=yearly since=2020-01-01 --json |
    jq -r '.data.points[] | [.period[:7], .articles] | @tsv'
```

```mermaid
---
config:
  xyChart:
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Articles on electric vehicles: India (bars) and China (line)"
  x-axis ["2020", "2021", "2022", "2023", "2024", "2025", "2026"]
  y-axis "articles" 0 --> 13000
  bar [2607, 5404, 7782, 8039, 9873, 11237, 5282]
  line [1901, 3135, 3536, 5493, 7677, 5809, 2211]
```

| Year | India | China |
|---|---:|---:|
| 2020 | 2,607 | 1,901 |
| 2021 | 5,404 | 3,135 |
| 2022 | 7,782 | 3,536 |
| 2023 | 8,039 | 5,493 |
| 2024 | 9,873 | 7,677 |
| 2025 | 11,237 | 5,809 |
| 2026 (part year) | 5,282 | 2,211 |

**What it says:** coverage of India rose every year from 2020 to 2025, from 2,607 to 11,237 articles. Coverage of China peaked in 2024.

The 2026 bar looks like a collapse. Look closer:
```diff
  prism call news.trends term="electric vehicle" country=india \
-   granularity=yearly since=2020-01-01 --json |
+   granularity=quarterly since=2024-01-01 --json |
    jq -r '.data.points[] | [.period[:7], .articles] | @tsv'
```

```mermaid
---
config:
  xyChart:
    showDataLabel: true
    width: 760
    height: 360
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta
  title "Articles on electric vehicles in India, by quarter"
  x-axis ["24 Q1", "24 Q2", "24 Q3", "24 Q4", "25 Q1", "25 Q2", "25 Q3", "25 Q4", "26 Q1", "26 Q2"]
  y-axis "articles" 0 --> 4400
  bar [2477, 1994, 2954, 2448, 3119, 3919, 2652, 1547, 3695, 1587]
```

**What changed:** 2026 holds only two quarters. The first, with 3,695 articles, is the second-highest on the chart. The second is not fully collected yet. Do not read the last period as a fall in interest.

## Step 9. Ask why

`research.question_table` groups what studies and news articles say in answer to a question.

```bash
prism call research.question_table question="what drives electric vehicle adoption in india" --json |
  jq -r '.data.evidence_table.groups[:6][] | [.name, .studies, .articles] | @tsv'
```

| What drives adoption | Studies | News articles |
|---|---:|---:|
| Government policies and incentives | 3 | 54 |
| Economic and price factors | 3 | 9 |
| Environmental awareness and concerns | 6 | 1 |
| Infrastructure availability and charging facilities | 1 | 5 |
| Psychological and behavioral factors | 6 | 0 |
| Social influence and peer effects | 3 | 0 |

Change one thing:
```diff
- prism call research.question_table question="what drives electric vehicle adoption in india" --json |
+ prism call research.question_table question="what holds back electric vehicle adoption in india" --json |
    jq -r '.data.evidence_table.groups[:6][] | [.name, .studies, .articles] | @tsv'
```

| What holds it back | Studies | News articles |
|---|---:|---:|
| Cost / Affordability | 10 | 23 |
| Social Influence / Psychological Barriers | 15 | 17 |
| Infrastructure / Charging | 7 | 15 |
| Regulatory / Policy Barriers | 6 | 9 |
| Performance / Range | 7 | 7 |
| Consumer Awareness / Knowledge | 3 | 3 |

```mermaid
---
config:
  xyChart:
    showDataLabel: true
    width: 760
    height: 294
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta horizontal
  title "What holds EV buyers back: news articles"
  x-axis ["Cost / Affordability", "Social Influence / Psychological Barriers", "Infrastructure / Charging", "Regulatory / Policy Barriers", "Performance / Range", "Consumer Awareness / Knowledge"]
  y-axis "articles" 0 --> 26
  bar [23, 17, 15, 9, 7, 3]
```

**What changed:** the news explains growth mostly by government policy (54 articles, 3 studies). For what holds buyers back, studies point most to social and psychological barriers (15 studies), while the news points most to cost (23 articles).

## Step 10. Narrow down to the sentences

`findings.search` returns the individual findings. Each `where` condition narrows the set; separate conditions with a semicolon.

```bash
prism call findings.search topic="ev sales in india" rows=5 --json |
  jq -r '.data.matched | [.findings, .documents] | @tsv'
```

Change one thing:
```diff
- prism call findings.search topic="ev sales in india" rows=5 --json |
+ prism call findings.search topic="ev sales in india" rows=5 \
+   where="state = maharashtra" --json |
    jq -r '.data.matched | [.findings, .documents] | @tsv'
```

Change one thing:
```diff
  prism call findings.search topic="ev sales in india" rows=5 \
-   where="state = maharashtra" --json |
+   where="state = maharashtra; figure_kind = share" --json |
    jq -r '.data.matched | [.findings, .documents] | @tsv'
```

| `where` | Findings | Documents |
|---|---:|---:|
| none | 7,450 | 1,154 |
| `state = maharashtra` | 268 | 51 |
| `state = maharashtra; figure_kind = share` | 52 | 22 |

Now read the sentences instead of the count:
```diff
  prism call findings.search topic="ev sales in india" rows=5 \
    where="state = maharashtra; figure_kind = share" --json |
-   jq -r '.data.matched | [.findings, .documents] | @tsv'
+   jq -r '.data.rows[1:3][] | [.published, .finding] | @tsv'
```

| Published | Finding |
|---|---|
| 2025-12-23 | At present, Tata Motors accounts for around 66 per cent of all electric passenger vehicles sold in India, meaning nearly two out of every three EVs on the road come from the Tata stable. |
| 2025-07-15 | Tata Motors has historically dominated the passenger EV segment, though its market share saw a reduction from around 70% in early 2024 to about 53% in 2025. |

## What to change, and what it does

| Change | Effect | Seen in |
|---|---|---|
| `term` | the subject and the place | step 2 |
| `group_by` in `jq` | adds quarters up into years | step 3 |
| the measure name in `jq` | which figure is mapped | step 4 |
| the layer label in `jq` | which year is mapped | step 4 |
| `question` | what is read from each article, and its unit | step 5 |
| `since`, `until` | the window | step 7 |
| `country`, `granularity` | whose coverage, and how fine | step 8 |
| `where` | narrows the findings | step 10 |

## The same thing from an AI assistant

Connect Prism once and ask in words. The tool names are the same with an underscore: `news.figures` becomes `news_figures`.

```bash
claude mcp add --transport http prism https://radar-api.fliarbi.com/prism/mcp \
  --header "Authorization: Bearer $FLIAR_API_KEY"
```

> Use Prism `news_figures` for electric two-wheeler sales in India and chart them by year. Then do the same for three-wheelers and tell me which grew faster.

## Read with care

- These are figures that news articles state, not an official register. The article count beside a value shows how widely it was reported.
- A year's value is the one most articles gave. Articles can disagree.
- `news.counted` reads wording, so a repeat run can differ by a few readings.
- Some state values rest on one article.
- Answers were fetched on 29 December 2026. New articles will move them.

**The designed version of this report** (built on 22 December 2026, so some values differ slightly): [open the page](https://fliarbi.com/demo/docs/ev-india-prism-mcp-46b7a45b.html) or see [`index.html`](index.html) in this folder.
