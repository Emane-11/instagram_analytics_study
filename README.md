# Decoding Algorithmic Performance: An Instagram Analytics Study

This repository contains an end-to-end data analysis and business intelligence project designed to uncover the systemic drivers behind social media performance and content virality. Utilizing a dataset of 30,000 posts, this study combines programmatic data preparation and exploratory analysis in Python with interactive reporting in Power BI.

## Project Architecture & Workflow

The project is structured into three continuous phases, taking raw performance logs from initial programmatic ingestion to executive-ready deployment.

### Phase 1: Data Cleaning & Preprocessing (`Instagram_Data_Cleaning.ipynb`)

Before analysis, raw metrics were processed using **Python (Pandas, NumPy)** to ensure architectural integrity:

- **Data Auditing:** Inspected and reconciled structural formatting, and verified correct data type assignments across all performance metrics.

- **Feature Engineering:** Calculated structured temporal buckets (posting hour, day of the week) and generated calculated features like exact caption word counts to test engagement hypotheses.

- **Data Pipeline Optimization:** Structured and exported clean, normalized outputs optimized for rapid loading and minimal processing overhead inside Power BI's database engine.


### Phase 2: Exploratory Data Analysis (`Instagram_Data_EDA.ipynb`)

Using **Matplotlib and Seaborn**, Python-driven exploratory data analysis isolated core statistical distributions and behavioral anomalies:

- **Outlier & Virality Profiling:** Applied Interquartile Range (IQR) analysis on performance metrics to mathematically define what constitutes a regular post versus an algorithmic outlier. This statistical breakdown isolated **15,070 reach** as the exact threshold separating standard distribution from a "Viral Post."

- **Correlation Modeling:** Constructed correlation matrices to evaluate relationships between engagement components (likes, comments, shares, saves), word counts, and distribution metrics.


### Phase 3: Interactive Business Intelligence Suite (Power BI)

The engineered data model was translated into a highly scannable, three-tiered interactive dashboard mapping out specific analysis paths:

1. **Performance Benchmarks Tab:** Tracks macro-level executive KPIs (188M Total Reach, 9M Total Likes, 15M Followers Gained) and maps linear distribution fields like _Reach vs. Impressions_ alongside a _Viral Posts Indicator_ donut chart.


![alt text](<Performance Benchmarks Tab.png>)


2. **Content Strategy Analysis Tab:** Aggregates cross-niche performance across 10 content verticals via tree maps and explores the non-linear relationship between _Engagement Rate vs. Number of Hashtags_using trended lines.

![alt text](<Content Strategy Analysis Tab.png>)

3. **Viral Content Optimization Tab:** Drills directly into the 1,620 posts that breached the algorithmic outlier threshold, incorporating a posting time matrix (Day vs. Hour) and automated dynamic ranking tables for top-performing posts.

![alt text](<Viral Content Tab.png>)


## Top Analytical Discoveries

- **The Virality Scale Paradox:** Exploratory profiling revealed that while viral posts scale distribution exponentially (**Avg. Viral Reach hits 21.23K** compared to the standard baseline of **6.27K**), the **Avg. Viral Engagement Rate remains structurally locked at 4.20%** (matching the baseline 4.21%). This proves that virality is an engine of pure distribution scale rather than localized follower intensity.

- **High-Value Algorithmic Signals:**  EDA confirmed that basic interactions like _Likes_ act primarily as high-volume lagging metrics. In contrast, the _Engagement Components Breakdown_ shows that _Shares_ and _Saves_ act as the true leading indicators that trigger algorithmic recommendation loops across discovery surfaces (Explore Page and Reels Feed).

- **Algorithmic Traffic Equalization:** Discovery channel logs showed tightly matched medians across all primary traffic drivers (_Hashtags_, _External_, _Profile_, _Reels Feed_, and _Home Feed_), consistently grouping between **4.8K and 5.0K median reach**. This highlights the strategic importance of multi-channel distribution rather than over-indexing on a single exposure source.


## Dataset & Publisher Attribution

The foundational data supporting this study was sourced from Kaggle:

- **Dataset Source:** [Instagram Analytics Dataset by Kundan Bedmutha](https://www.kaggle.com/datasets/kundanbedmutha/instagram-analytics-dataset)

- **Licensing Compliance:** Managed and displayed under the **Open Data Commons Attribution License (ODC-By) / CC BY 4.0**.

- **Usage Permissions:** Full optimization, modifications, and visualizations were completed independently for personal portfolio documentation with original source attribution preserved.