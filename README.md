# Brand Research Workbench

**Offline edition · English and Simplified Chinese**  
An online edition with opt-in data collection is planned. This release works entirely from local files.

[简体中文说明](README.zh-CN.md) · [English HTML](BrandResearch.en.html) · [中文 HTML](BrandResearch.zh-CN.html)

Compare brand activity across channels, turn observations into a budget proposal, and check how campaigns perform against their targets. Use the same workflow across industries. Each project supports one primary brand and up to 19 peers.

![Brand overview with fictional data comparing five brands and showing the channel mix for Brand A](overview.en.png)

## Start in three steps

1. Download the repository ZIP, extract it, and open `BrandResearch.en.html` or `BrandResearch.zh-CN.html` in a browser that permits local JavaScript. GitHub's source view displays the code. No installation, server or API key is required.
2. Choose **Try the demo** to explore fictional data. In Competitors, open a channel matrix cell to see the underlying sources. In Performance, check the latest cumulative results against the target.
3. Create a separate project for real research. Enter records manually or import a UTF-8 file using the [English CSV template](templates/content.en.csv) or [Chinese CSV template](templates/content.zh-CN.csv).

**Export each project as JSON before closing or refreshing the tab.** Data stays in memory. Reopen the export in either language. Standard categories are translated, while your names and notes are preserved. CSV exports contain selected types of records only.

## Seven modules

| Module | What you can do |
| --- | --- |
| 01 Brand overview | Check observed coverage, search samples and missing metrics. |
| 02 Competitors | Compare brands, inspect publication trends and drill into a channel matrix. |
| 03 Channels | Examine social media, search, PR, reviews, events and custom channels. |
| 04 Content & cases | Rank reported results, review campaigns and cite source items in plans. |
| 05 Outreach directory | Find sources covering peers and track outlets, creators and communities. |
| 06 Strategy & budget | Score channel fit, estimate funding, set stop rules and export a management report. |
| 07 Performance | Compare actual costs and outcomes with targets and baselines, review dated snapshots and export results to CSV. |

## Measure an activity

Create a plan under **Strategy & budget**. In **Performance**, choose **Set target**, select a KPI, and define the attribution window. Use comparable time windows for the baseline. Lower cost per lead or conversion is better. Other targets are treated as minimums.

Log cumulative figures from the start of the campaign to each reporting date, with a source. Each plan permits one snapshot per date. If the first snapshot has 8 qualified leads and the next has 13, the current total is 13 and the change is +5. The workbench uses the latest snapshot for each plan, even if some fields are blank. A blank means unknown. Enter 0 only when verified.

- CTR divides clicks by impressions. Click conversion rate divides conversions by clicks. Changes in rates use percentage points.
- Unit costs divide spend by leads or conversions. ROAS divides attributed revenue by spend and does not measure profit. Missing inputs or a zero denominator produce a dash.
- The report includes all plans and their latest results. Research filters apply to the evidence sample. Out-of-scope citations are marked separately.

## Data and interpretation

The CSV requires Brand, Source URL, Title and Channel. Brand names must match project settings. Use YYYY-MM-DD dates and nonnegative integer counts. A brand and normalized URL pair is counted once. Edit existing records to update metrics. The trend uses original publication dates and excludes undated entries. Record search checks separately using comparable markets, queries and result depths.

Channel priority uses audience fit (35%), business value (25%), feasibility (15%) and peer coverage (25%). You rate the first three on a five-point scale. The final factor is the fraction of peers with at least one record in that channel. Use the score to prioritize tests. A selected sample cannot establish total web exposure, sales causality or market share.

## Privacy and roadmap

The HTML files have no external dependencies, sign-in, background jobs, remote fetching or automatic uploads. Source URLs are displayed as text. The research prompt is a local template you can review. Keep exported files private and follow applicable workplace policies. Only use information you are authorized to handle.

Planned for a future online edition are optional public-source collection, source health checks and scheduled updates. No release date is set.
