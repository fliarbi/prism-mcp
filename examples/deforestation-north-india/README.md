# Deforestation in north India: a report you can rerun

This is a report and a tutorial in one. The steps show a command, its answer, then one change to the command and how the answer moves. The report they build comes after the steps.

## The report in one table

| Finding | Value | Where |
|---|---|---|
| Trees in 17 named projects | **105,915**, 71% of them for roads | [report](#roads-take-most-of-the-trees) |
| Corbett tiger safari | **163** trees permitted, over **6,000** cut | [report](#permission-and-reality-differ) |
| Encroached forest recovered in Uttarakhand | **14%** of 11,397 hectares | [report](#most-encroached-land-is-not-recovered) |
| Forest burnt in Uttarakhand, 2021 | **3,943** hectares | [report](#fire-years-come-and-go) |
| Forest fire articles that fall in March to May | **65%** | [step 2](#step-2-change-the-time-step-and-a-season-appears) |
| Uttar Pradesh, 2017-18 to 2022-23 | yearly planting up **six times**; forest cover up 4% from 2015 to 2023 | [report](#planting-grew-six-times-forest-cover-grew-4) |

## Set up once

```bash
# 1. install the `prism` command (no sudo) and jq
curl -fsSL https://radar-api.fliarbi.com/prism/install.sh | bash
# 2. paste your API key, from https://fliarbi.com/radar/dashboard?tab=radarapi
prism login
```

Every step has the same shape: `prism call <tool> <options> --json`, piped to `jq` to pick the columns. In the red and green blocks, red is the old line and green is the new one. A call that finds nothing costs nothing; `prism pricing` lists the prices.

## Step 1. Find a topic that has an answer

Start with the words you would say out loud:

```bash
prism call news.trends term="deforestation in north india" \
  granularity=yearly since=2020-01-01 --json |
  jq -r 'if .ok then (.data.points[] | [.period[:4], .articles] | @tsv) else .error.reason // .error end'
```

```text
no coverage of 'deforestation in north india' in this window
```

Prism says there is nothing under that phrase and does not guess. "North India" is not how articles are labelled, so give the country separately and keep the topic short.

Change one thing:
```diff
- prism call news.trends term="deforestation in north india" \
+ prism call news.trends term="deforestation" country=india \
    granularity=yearly since=2020-01-01 --json |
    jq -r 'if .ok then (.data.points[] | [.period[:4], .articles] | @tsv) else .error.reason // .error end'
```

Then try the words that reporters use for the same thing:
```diff
- prism call news.trends term="deforestation" country=india \
+ prism call news.trends term="tree felling" country=india \
    granularity=yearly since=2020-01-01 --json |
    jq -r 'if .ok then (.data.points[] | [.period[:4], .articles] | @tsv) else .error.reason // .error end'
```

| Year | deforestation | tree felling |
|---|---:|---:|
| 2020 | 157 | 20 |
| 2021 | 284 | 53 |
| 2022 | 296 | 47 |
| 2023 | 462 | 53 |
| 2024 | 600 | 98 |
| 2025 | 547 | 112 |
| 2026 (part year) | 97 | 34 |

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
  title "Articles in India: deforestation (bars) and tree felling (line)"
  x-axis ["2020", "2021", "2022", "2023", "2024", "2025", "2026"]
  y-axis "articles" 0 --> 680
  bar [157, 284, 296, 462, 600, 547, 97]
  line [20, 53, 47, 53, 98, 112, 34]
```

**What changed:** from no answer to two yearly series. The two words find different articles: "deforestation" is the wider debate, "tree felling" usually comes with a named road or housing project. The rest of this page needs both.

## Step 2. Change the time step and a season appears

```bash
prism call news.trends term="forest fire" country=india \
  granularity=yearly since=2021-01-01 --json |
  jq -r 'if .ok then (.data.points[] | [.period[:4], .articles] | @tsv) else .error.reason // .error end'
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
  title "Articles on forest fires in India, by year"
  x-axis ["2021", "2022", "2023", "2024", "2025", "2026"]
  y-axis "articles" 0 --> 520
  bar [228, 202, 188, 460, 173, 134]
```

Change one thing:
```diff
  prism call news.trends term="forest fire" country=india \
-   granularity=yearly since=2021-01-01 --json |
+   granularity=monthly since=2021-01-01 --json |
-   jq -r 'if .ok then (.data.points[] | [.period[:4], .articles] | @tsv) else .error.reason // .error end'
+   jq -r 'if .ok then (.data.points[] | [.period[:7], .articles] | @tsv) else .error.reason // .error end'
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
  title "The same articles by month, 2021 to 2025 added up"
  x-axis ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
  y-axis "articles" 0 --> 380
  bar [81, 88, 223, 334, 251, 115, 41, 22, 19, 24, 15, 38]
```

**What changed:** the yearly view shows that 2024 had the most coverage. The monthly view shows that fire is a spring event: March, April and May hold 65% of the articles from 2021 to 2025.

## Step 3. Change the topic and the map moves

Save the list of states once. `news.geography` counts articles by the place they are about.

```bash
NORTH='["uttarakhand","delhi","uttar pradesh","himachal pradesh","jammu and kashmir","haryana","punjab","rajasthan"]'
```

```bash
prism call news.geography term="tree felling" level=state limit=200 --json |
  jq -r --argjson s "$NORTH" '.data.rows[] | select(.label | IN($s[])) | [.label, .articles] | @tsv'
```

Change one thing:
```diff
- prism call news.geography term="tree felling" level=state limit=200 --json |
+ prism call news.geography term="forest fire" level=state limit=200 --json |
    jq -r --argjson s "$NORTH" '.data.rows[] | select(.label | IN($s[])) | [.label, .articles] | @tsv'
```

| `term="tree felling"` | `term="forest fire"` |
|---|---|
| <img src="./assets/map-tree-felling.svg" alt="Map of north India shaded by the number of articles on tree felling" width="420"> | <img src="./assets/map-forest-fire.svg" alt="Map of north India shaded by the number of articles on forest fires" width="420"> |

One more run, with `term="deforestation"`, completes the table:

| State | Tree felling | Forest fire | Deforestation |
|---|---:|---:|---:|
| Rajasthan | 23 | 15 | 155 |
| Uttarakhand | 24 | 321 | 122 |
| Delhi | 61 | 25 | 112 |
| Uttar Pradesh | 41 | 43 | 81 |
| Himachal Pradesh | 12 | 65 | 63 |
| Haryana | 12 | not listed | 56 |
| Jammu and Kashmir | 9 | 82 | 42 |
| Punjab | 10 | not listed | 42 |

**What changed:** felling is a story of the plains, with Delhi (61) and Uttar Pradesh (41) on top. Fire is a story of the hills, with Uttarakhand (321) far ahead. These are counts of articles, not of trees or fires. "Not listed" means the state is outside the 200 places the call returned.

## Step 4. Count trees, one state at a time

`news.counted` takes a plain question and reads one answer out of each article. Name the state in the topic.

```bash
prism call news.counted term="tree felling in uttarakhand" widen=false \
  question="number of trees cut or to be cut, the project or purpose they are cut for, and whether the felling was permitted or illegal" --json |
  jq -r '.data | [.counted.readings, .counted.articles, .summary.lowest, .summary.middle, .summary.highest] | @tsv'
```

Change one thing:
```diff
- prism call news.counted term="tree felling in uttarakhand" widen=false \
+ prism call news.counted term="tree felling in delhi" widen=false \
    question="number of trees cut or to be cut, the project or purpose they are cut for, and whether the felling was permitted or illegal" --json |
    jq -r '.data | [.counted.readings, .counted.articles, .summary.lowest, .summary.middle, .summary.highest] | @tsv'
```

| State in the topic | Readings | Articles | Lowest | Middle | Highest |
|---|---:|---:|---:|---:|---:|
| Uttarakhand | 18 | 16 | 163 | 5,873 | 83,000 |
| Delhi | 75 | 68 | 2 | 1,051 | 112,722 |

**What changed:** Delhi has about four times the readings and a much smaller middle case. Its highest value, 112,722, is not a Delhi case at all. It is the canal road for Kanwar pilgrims in Uttar Pradesh, reported from Delhi.

**Never add the readings up.** Ask which values repeat:
```diff
  prism call news.counted term="tree felling in uttarakhand" widen=false \
    question="number of trees cut or to be cut, the project or purpose they are cut for, and whether the felling was permitted or illegal" --json |
-   jq -r '.data | [.counted.readings, .counted.articles, .summary.lowest, .summary.middle, .summary.highest] | @tsv'
+   jq -r '.data | .readings | group_by(.value) | sort_by(-length)[:5][] | [.[0].value, length] | @tsv'
```

| Uttarakhand: trees | Times read | Delhi: trees | Times read |
|---:|---:|---:|---:|
| 6,000 | 6 | 1,100 | 19 |
| 4,400 | 2 | 422 | 5 |
| 163 | 1 | 1,051 | 4 |
| 176 | 1 | 1,000 | 3 |
| 972 | 1 | 7 | 2 |

The same case comes back many times. In Uttarakhand 6,000 was read 6 times, and five of those are the tiger safari at Corbett. In Delhi 1,100 was read 19 times, almost always for the Ridge road. The project table further down lists each case once.

## Step 5. Change the question and the unit changes

Ask for hectares and the kind of loss:
```diff
- prism call news.counted term="tree felling in uttarakhand" widen=false \
+ prism call news.counted term="forest land in uttarakhand" widen=false \
-   question="number of trees cut or to be cut, the project or purpose they are cut for, and whether the felling was permitted or illegal" --json |
-   jq -r '.data | [.counted.readings, .counted.articles, .summary.lowest, .summary.middle, .summary.highest] | @tsv'
+   question="hectares of forest land diverted, cleared, burnt or encroached, what it was used for, and what kind of loss it was" --json |
+   jq -r '.data.readings | map(select(.split)) | group_by(.split) | sort_by(-length)[]
+          | [.[0].split, length] | @tsv'
```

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
  title "Forest land in Uttarakhand: readings by kind of loss"
  x-axis ["Burned", "Destroyed", "Encroached", "Diverted", "Other", "Transferred"]
  y-axis "readings" 0 --> 60
  bar [53, 12, 6, 1, 1, 1]
```

**What changed:** the answers are now hectares, each with a kind of loss. 53 of 74 are about burnt forest. The question named four kinds of loss, and Prism sorted the readings into them. Readings without a stated kind are left out of this chart.

## Step 6. Pick a measure, then open the sentence behind it

```bash
prism call news.figure_map term="deforestation in india" --json |
  jq -r '.data.measures[] | [.id, .name, .unit] | @tsv'
```

| Measure id | Name | Unit |
|---|---|---|
| `m221254091` | Forest area | hectares |
| `m380266434` | Forest cover share of area | % |
| `m355504851` | Encroached forest land | hectares |
| `m483360758` | Tree loss | count |
| `m914433254` | Plants planted | count |
| `m634149881` | Trees planted | count |
| `m843292271` | Forest area diverted | hectares |
| `m966578664` | Forest area afforested | hectares |

```bash
prism call news.figure_map_area term="deforestation in india" region=in n=20 \
  measure=m355504851 area=in/uttarakhand --json |
  jq -r '.data.readings[0] | [.value, .period, .sentence] | @tsv'
```

Change the state:
```diff
  prism call news.figure_map_area term="deforestation in india" region=in n=20 \
-   measure=m355504851 area=in/uttarakhand --json |
+   measure=m355504851 area=in/jammu-and-kashmir --json |
    jq -r '.data.readings[0] | [.value, .period, .sentence] | @tsv'
```

Or keep the state and change the measure:
```diff
  prism call news.figure_map_area term="deforestation in india" region=in n=20 \
-   measure=m355504851 area=in/uttarakhand --json |
+   measure=m843292271 area=in/uttarakhand --json |
    jq -r '.data.readings[0] | [.value, .period, .sentence] | @tsv'
```

| Measure | State | Value | Period | The sentence it came from |
|---|---|---|---|---|
| Encroached | Uttarakhand | 11,397 hectares | Apr 2026 | Official data shows that of the 11,396.63 hectares of reserved forest land under illegal occupation, only 1,560.31 hectares, around 14 per cent, have been reclaimed. |
| Encroached | Jammu and Kashmir | 5,857 hectares | Apr 2026 | The total forest land under encroachment in the region stands at 5,857.41 hectares, it said. |
| Diverted | Uttarakhand | 14,141 hectares | Sep 2008 to Aug 2023 | Jharkhand (15,691 hectares), Chhattisgarh (15,082 hectares), Uttarakhand (14,141 hectares), Maharashtra (13,297 hectares), Rajasthan (12,877 hectares), Arunachal Pradesh (12,778 hectares) and Andhra Pradesh (11,093 hectares) also witnessed significant forest area diversion. |

Always open the sentence before you quote a number. It tells you whether the figure is a total, a yearly amount or one single case.

## Step 7. Narrow a search until one sentence is left

```bash
prism call findings.search topic="forest cover in india" rows=5 \
  columns="published, finding" where="state = uttar pradesh" --json |
  jq -r '.data.matched | [.findings, .documents] | @tsv'
```

Change one thing:
```diff
  prism call findings.search topic="forest cover in india" rows=5 \
-   columns="published, finding" where="state = uttar pradesh" --json |
+   columns="published, finding" where="state = uttar pradesh; finding contains saplings" --json |
    jq -r '.data.matched | [.findings, .documents] | @tsv'
```

Change one thing:
```diff
  prism call findings.search topic="forest cover in india" rows=5 \
-   columns="published, finding" where="state = uttar pradesh; finding contains saplings" --json |
+   columns="published, finding" where="state = uttarakhand; finding contains saplings" --json |
    jq -r '.data.matched | [.findings, .documents] | @tsv'
```

| `where` | Findings | Documents |
|---|---:|---:|
| `state = uttar pradesh` | 18 | 4 |
| `state = uttar pradesh; finding contains saplings` | 4 | 3 |
| `state = uttarakhand; finding contains saplings` | 0 | 0 |

Four findings are few enough to read. Print one:
```diff
  prism call findings.search topic="forest cover in india" rows=5 \
    columns="published, finding" where="state = uttar pradesh; finding contains saplings" --json |
-   jq -r '.data.matched | [.findings, .documents] | @tsv'
+   jq -r '.data.rows[1] | [.published, .finding] | @tsv'
```

> A total of 5.72 crore saplings were planted in 2017-18, 11.77 crore in 2018-19, 22.60 crore in 2019-20, 25.87 crore in 2020-21, 30.53 crore in 2021-2022 and 35.49 crore in 2022-23, said the official statement further.
>
> *published 22 Jul 2023*

**What changed:** that one sentence is a full data series. It becomes the planting chart in the report below. The same search for Uttarakhand finds nothing, so the report makes no claim there.

## The report these commands build

The sections below use the same tools, run again for each state and project. Every number was checked against the sentence it came from.

### Roads take most of the trees

12 of the 17 projects are roads. They account for 74,673 of 105,915 trees.

| Project | State | Trees | Status | Detail | Reported |
|---|---|---:|---|---|---|
| Kanwar canal road, 62 km built so far | Uttar Pradesh | 17,607 | Cut, or cutting began | 9,417 more for the next 49.4 km | 16 Apr 2025 |
| Housing sector on wooded land | Haryana | 12,000 | Before a court | challenged in the high court | 28 Jan 2026 |
| Delhi–Dehradun expressway, Ganeshpur to Dehradun | Uttar Pradesh, Uttarakhand | 11,000 | Before a court | stayed by the Supreme Court for a time | 17 Nov 2021 |
| Shamli–Ambala highway | Haryana | 7,966 | Allowed or planned | needed for construction | 12 Jan 2022 |
| Delhi Metro expansion | Delhi | 7,000 | Allowed or planned | allowed by the Supreme Court | 12 Jul 2024 |
| Gangotri highway widening | Uttarakhand | 6,822 | Allowed or planned | permission requested | 12 Dec 2025 |
| Jhajhra–Asharodi bypass, Dehradun | Uttarakhand | 6,574 | Allowed or planned | to be cut | 20 Jan 2026 |
| Pakhro tiger safari, Corbett | Uttarakhand | 6,000 | Cut, or cutting began | permission was for 163 | 6 Mar 2024 |
| Bageshwar–Kanda highway | Uttarakhand | 5,700 | Allowed or planned | marked for cutting | 11 Dec 2025 |
| Delhi–Saharanpur highway, Delhi stretch | Delhi | 5,104 | Allowed or planned | 9.58 hectares handed over | 26 Aug 2022 |
| Panchkula highway link | Haryana | 5,000 | Before a court | argued in the high court | 2 Apr 2026 |
| Rishikesh–Bhaniyawala four-lane road | Uttarakhand | 4,400 | Before a court | high court asked for a new plan | 20 Dec 2025 |
| Industrial area, Taj protection zone | Uttar Pradesh | 4,087 | Before a court | questioned by the Supreme Court | 1 Aug 2023 |
| Assembly building, Dehradun | Uttarakhand | 2,155 | Allowed or planned | decided by the state | 4 Sep 2022 |
| Sahastradhara road widening, Dehradun | Uttarakhand | 2,000 | Cut, or cutting began | cutting began after a court order | 4 Jul 2022 |
| Road in Pilibhit town | Uttar Pradesh | 1,400 | Before a court | Supreme Court stepped in | 30 Aug 2025 |
| Ridge road, south Delhi | Delhi | 1,100 | Cut, or cutting began | without permission | 24 Jun 2024 |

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
  title Trees in the 17 projects, by status
  "Cut, or cutting began" : 26707
  "Allowed or planned" : 41321
  "Before a court" : 37887
```

### Permission and reality differ

| Case | Permitted or first planned | What followed |
|---|---|---|
| Tiger safari, Corbett | 163 trees | over 6,000 cut |
| Kanwar canal road | 112,722 trees, later revised to about 33,000 | 17,607 cut by April 2025, 9,417 to go |
| Delhi Ridge | request for 1,051 trees refused | about 1,100 cut; the agency counted 642 |

### Fire years come and go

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
  title "Hectares of forest burnt in Uttarakhand"
  x-axis ["2016", "2019", "2021", "2022", "2023", "2024", "2026"]
  y-axis "hectares" 0 --> 5000
  bar [4400, 2981, 3943, 3425, 916, 1748, 320]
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
  title "Forest fires counted in Himachal Pradesh"
  x-axis ["2021", "2022", "2023", "2024", "2025", "2026"]
  y-axis "fires" 0 --> 2800
  bar [15, 758, 110, 2433, 276, 288]
```

| Year | Uttarakhand, hectares burnt | Himachal Pradesh, fires |
|---|---:|---:|
| 2016 | 4,400 | not reported |
| 2019 | 2,981 | not reported |
| 2021 | 3,943 | 15 |
| 2022 | 3,425 | 758 |
| 2023 | 916 | 110 |
| 2024 | 1,748 | 2,433 |
| 2025 | not reported | 276 |
| 2026 | 320 | 288 |

In Uttarakhand, 2024 runs to 19 June and 2026 to 24 May. In Himachal Pradesh, 2026 runs to 29 May. A year that is not reported is not zero.

### Most encroached land is not recovered

| Where | Encroached (hectares) | Recovered | Share recovered |
|---|---:|---:|---:|
| Himachal Pradesh | 3,817 | 2,574 | 67% |
| Delhi Ridge | 399 | 91 | 23% |
| Uttarakhand | 11,397 | 1,560 | 14% |

```mermaid
---
config:
  xyChart:
    showDataLabel: true
    width: 760
    height: 220
  themeVariables:
    xyChart:
      plotColorPalette: "#5b9bd5, #d9622b"
---
xychart-beta horizontal
  title "Share of encroached forest land recovered"
  x-axis ["Himachal Pradesh", "Delhi Ridge", "Uttarakhand"]
  y-axis "percent" 0 --> 100
  bar [67, 23, 14]
```

Jammu and Kashmir reports 5,857 hectares encroached and no recovered total.

### Planting grew six times, forest cover grew 4%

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
  title "Saplings planted in Uttar Pradesh, crore (1 crore = 10 million)"
  x-axis ["2017-18", "2018-19", "2019-20", "2020-21", "2021-22", "2022-23"]
  y-axis "crore" 0 --> 40
  bar [5.72, 11.77, 22.6, 25.87, 30.53, 35.49]
```

| Forest cover in Uttar Pradesh | 2015 | 2017 | 2021 | 2023 |
|---|---:|---:|---:|---:|
| square kilometres | 14,461 | 14,679 | 14,927 | 15,046 |

### The courts, in order

| Date | Case | What happened |
|---|---|---|
| 26 Sep 2021 | Corbett | The forest panel backs the tiger safari after a written assurance that only 163 trees will go. |
| 17 Nov 2021 | Delhi–Dehradun expressway | The Supreme Court stays the felling of around 11,000 trees until 26 November. |
| 4 Jul 2022 | Dehradun | Cutting starts on the Sahastradhara road after the high court allows over 2,000 trees to go. |
| 2 Oct 2022 | Corbett | A forest survey report puts the cleared area at 16.21 hectares. |
| 21 Aug 2023 | Corbett | The Uttarakhand High Court asks why the felling should not go to federal investigators. |
| 4 Mar 2024 | Delhi Ridge | The Supreme Court refuses permission to cut 1,051 trees, calling the request very vague. |
| 15 Mar 2024 | Kanwar canal road | The green tribunal takes up a report that over 100,000 trees and shrubs will be felled. |
| 9 Aug 2024 | Kanwar canal road | The tribunal hears that 17,450 of about 33,000 trees are already cut. |
| 12 Mar 2025 | Rishikesh–Bhaniyawala road | The Uttarakhand High Court stays the felling of 3,000 trees. |
| 28 May 2025 | Delhi Ridge | The Supreme Court holds the Delhi Development Authority in contempt. |
| 4 Sep 2025 | Himalayan states | After deadly floods, the Supreme Court sends notices over illegal felling in the hills. |
| 8 Sep 2025 | Uttarakhand | The Supreme Court asks why the state has no law on hill cutting and tree felling. |
| 22 Jan 2026 | Punjab | The highways authority asks the high court to relax a tree-felling ban for a border road. |
| 6 May 2026 | Himachal Pradesh | The forest department tells the green tribunal it has cleared 2,574 of 3,817 encroached hectares. |

## What to change, and what it does

| Change | Effect | Seen in |
|---|---|---|
| `term` | the subject; short words that reporters use work best | steps 1 and 3 |
| `country` | whose coverage is counted | step 1 |
| `granularity` | a yearly total or a season | step 2 |
| the state inside `term` | which cases `news.counted` reads | step 4 |
| `question` | what is read from each article, and its unit | step 5 |
| `measure`, `area` | which figure and which state | step 6 |
| `where` | narrows the findings | step 7 |

## The same thing from an AI assistant

Connect Prism once and ask in words. The tool names are the same with an underscore: `news.counted` becomes `news_counted`.

```bash
claude mcp add --transport http prism https://radar-api.fliarbi.com/prism/mcp \
  --header "Authorization: Bearer $FLIAR_API_KEY"
```

> Use Prism `news_counted` to find how many trees are to be cut in Uttarakhand and for which projects. List each project once, with the sentence behind the number.

## Read with care

- These are figures that news articles state, not a forest survey.
- The 17 projects are the ones with a stated number of trees. They are not all the projects in the region.
- No usable tree counts were found for Rajasthan, Ladakh or Chandigarh.
- Research papers on this exact subject were too few to use.
- `news.counted` reads wording, so a repeat run can differ by a few readings.
- Answers were fetched on 29 December 2026.

**The designed version of this report:** [open the page](https://fliarbi.com/demo/docs/deforestation-north-india-prism-mcp-b55ceb5a.html) or see [`index.html`](index.html) in this folder.
