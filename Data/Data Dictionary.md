
This document maps the data schema transformations used in the study, tracking fields from their raw ingestion state to their optimized, engineered, and modeled structures.

---

## 1. Original Dataset Schema (`Instagram_Analytics.csv`)

**Table Name:** `Instagram_Analytics`

This table represents the raw, un-truncated dataset structure directly as ingested from the source before preprocessing and optimization.

| Column Name | Data Type | Description | Example / Range |
| :--- | :--- | :--- | :--- |
| `post_id` | Object (Text) | Unique alphanumeric key for each post asset. | `IG0000001` |
| `account_id` | Integer | Systemic ID for the publishing account node. | `1` to `20` |
| `account_type` | Object (Text) | Profile classification tag. | `brand`, `creator` |
| `follower_count` | Integer | Total follower baseline at the time of publication. | `3,083` to `31,095` |
| `media_type` | Object (Text) | The publishing format utilized. | `reel`, `image`, `carousel` |
| `content_category` | Object (Text) | The thematic vertical of the published content. | `Technology`, `Fitness`, `Beauty`, etc. |
| `traffic_source` | Object (Text) | Primary entry-point source where discovery occurred. | `Home Feed`, `Explore`, `Hashtags` |
| `has_call_to_action` | Integer | Binary indicator of an active call-to-action link. | `1` (Yes), `0` (No) |
| `post_datetime` | Object (Text) | Timestamp log indicating when the post went live. | `2024-11-30 06:00:00` |
| `post_date` | Object (Text) | Isolated date component string. | `2024-11-30` |
| `post_hour` | Integer | Hourly bucket index of the post publication. | `0` to `23` |
| `day_of_week` | Object (Text) | Literal calendar day text. | `Monday`, `Saturday` |
| `likes` | Integer | Total count of raw post double-taps. | `0` to `10,632` |
| `comments` | Integer | Total user comments posted under the asset. | `0` to `339` |
| `shares` | Integer | Total message forwards to external users or stories. | `0` to `516` |
| `saves` | Integer | Total manual bookmarks/saves recorded. | `0` to `1,542` |
| `reach` | Integer | Total unique accounts exposed to the asset. | `268` to `73,339` |
| `impressions` | Integer | Total non-unique display views generated. | `327` to `105,203` |
| `engagement_rate` | Float | Calculated interaction coefficient. | `0.0000` to `0.2710` |
| `followers_gained` | Integer | Net follower conversions driven by the individual post. | `0` to `1,000` |
| `caption_length` | Integer | Complete word/character count of the caption text. | `70` to `166` |
| `hashtags_count` | Integer | Numerical volume of hashtags embedded in the text. | `0` to `21` |
| `performance_bucket_label`| Object (Text) | Original internal performance tier categorization string. | `low`, `medium`, `high`, `viral` |

---

## 2. Modelled & Cleaned Semantic Schema (`Power BI Data Model`)

**Table Name:** `Instagram_Analytics_Cleaned`

This table represents the optimized schema inside the business intelligence suite. It reflects Python optimization passes (type casting, boolean conversions, memory optimization), added columns, and core DAX metrics.

### Fields and New Attributes
| Field Name                 | Cast/Type         | Source Phase   | Description / Operational Logic                                                                                                   |
| :------------------------- | :---------------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| `post_id`                  | Text (Key)        | Python Cleaned | Retained as the primary entity identifier across visuals.                                                                         |
| `account_id`               | Integer           | Python Cleaned | Index key tracking cross-profile publication density.                                                                             |
| `account_type`             | Category          | Python Cleaned | Cast to memory-efficient category. `brand` or `creator`.                                                                          |
| `follower_count`           | Integer           | Python Cleaned | Scale indicator mapping audience size tiers.                                                                                      |
| `media_type`               | Category          | Python Cleaned | Asset layout dimension: `reel`, `image`, or `carousel`.                                                                           |
| `content_category`         | Category          | Python Cleaned | Content vertical clustering factor (10 distinct categories).                                                                      |
| `traffic_source`           | Category          | Python Cleaned | Funnel distribution node mapping user traffic entry points.                                                                       |
| `has_call_to_action`       | Boolean           | Python Cleaned | Cast from int to explicit true/false flag logic.                                                                                  |
| `post_datetime`            | DateTime          | Python Cleaned | Cast to standard datetime format for timeline charting.                                                                           |
| `post_date`                | Date              | Python Cleaned | Cast to continuous date tracking value for calendar dimensions.                                                                   |
| `post_hour`                | Integer           | Python Cleaned | Temporal matrix index assessing hourly posting trends.                                                                            |
| `day_of_week`              | Category          | Python Cleaned | Categorical sort index tracking day-of-week engagement windows.                                                                   |
| `likes`                    | Integer           | Python Cleaned | Numeric interaction fact counting absolute post likes.                                                                            |
| `comments`                 | Integer           | Python Cleaned | Numeric interaction fact tracking community conversational volume.                                                                |
| `shares`                   | Integer           | Python Cleaned | Core viral interaction metric tracking content forwarding scale.                                                                  |
| `saves`                    | Integer           | Python Cleaned | Core utility interaction metric tracking content saving behavior.                                                                 |
| `reach`                    | Integer           | Python Cleaned | Macro distribution metric mapping unique asset visibility.                                                                        |
| `impressions`              | Integer           | Python Cleaned | Gross view tracking count used in frequency analysis.                                                                             |
| `engagement_rate`          | Percentage        | Python Cleaned | Formatted as true percentages (`%`) inside visualization tiles.                                                                   |
| `followers_gained`         | Integer           | Python Cleaned | Quantifiable business conversion metric across campaigns.                                                                         |
| `caption_length`           | Integer           | Python Cleaned | Character dimension evaluating message length impact thresholds.                                                                  |
| `hashtags_count`           | Integer           | Python Cleaned | Tactical optimization index analyzing tagging density impact.                                                                     |
| `performance_bucket_label` | Category          | Python Cleaned | Legacy structural classification tag preserved for cross-validation.                                                              |
| `virality_status`          | Text (Calculated) | Power BI Model | **Engineered Feature:** Isolates upper-bound outlier distribution blocks.<br>`IF([Reach] > 15070, "Viral Post", "Standard Post")` |

### Modeled DAX Measures
| Measure Name | Output Format | Grouping/Context | Mathematical Calculation Context |
| :--- | :--- | :--- | :--- |
| `Total Reach` | Whole Number | Macro KPI Benchmarks | `SUM('Instagram_Analytics_Cleaned'[reach])` |
| `Total Likes` | Whole Number | Macro KPI Benchmarks | `SUM('Instagram_Analytics_Cleaned'[likes])` |
| `Number Of Posts` | Whole Number | Capacity Metric | `COUNTROWS('Instagram_Analytics_Cleaned')` |
| `Followers Gained` | Whole Number | Impact Metric | `SUM('Instagram_Analytics_Cleaned'[followers_gained])` |
| `avg_engagement_rate` | Percentage | Core Performance | `AVERAGE('Instagram_Analytics_Cleaned'[engagement_rate])` |
| `Avg Engagement by Category`| Percentage | Content Strategy | `AVERAGE('Instagram_Analytics_Cleaned'[engagement_rate])` |
| `Avg Engagement by Media` | Percentage | Content Strategy | `AVERAGE('Instagram_Analytics_Cleaned'[engagement_rate])` |
| `Viral Posts` | Whole Number | Virality Deep-Dive | `CALCULATE(COUNTROWS('Instagram_Analytics_Cleaned'), 'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post")` |
| `Avg. Viral Reach` | Decimal Number | Virality Deep-Dive | `CALCULATE(AVERAGE('Instagram_Analytics_Cleaned'[reach]), 'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post")` |
| `Avg. Viral Engagement Rate`| Percentage | Virality Deep-Dive | `CALCULATE(AVERAGE('Instagram_Analytics_Cleaned'[engagement_rate]), 'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post")` |
| `Total Viral Likes` | Whole Number | Virality Deep-Dive | `CALCULATE(SUM('Instagram_Analytics_Cleaned'[likes]), 'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post")` |
| `Top Content Category` | Text | Dynamic Rankings | `TOPN(1, VALUES('Instagram_Analytics_Cleaned'[content_category]), [Avg Engagement by Category], DESC)` |
| `Top Media Type` | Text | Dynamic Rankings | `TOPN(1, VALUES('Instagram_Analytics_Cleaned'[media_type]), [Avg Engagement by Media], DESC)` |