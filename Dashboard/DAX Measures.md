# DAX Documentation

This file documents the DAX measures and calculated columns used in the Instagram Analytics dashboard. The formulas are structured into logical groups based on their analytical purpose.

## 1. Core Performance Metrics

### Base Engagement Rate
Calculates the overall baseline average engagement rate across all posts.

```dax
avg_engagement_rate = 
AVERAGE ( Instagram_Analytics_Cleaned[engagement_rate] )
````

### Average Engagement by Category

Calculates the average engagement rate evaluated within the context of content categories.

```
Avg Engagement by Category = 
AVERAGE ( 'Instagram_Analytics_Cleaned'[engagement_rate] )
```

### Average Engagement by Media

Calculates the average engagement rate evaluated within the context of media types.

```
Avg Engagement by Media = 
AVERAGE ( 'Instagram_Analytics_Cleaned'[engagement_rate] )
```

## 2. Segmentation & Logical Logic

### Virality Status (Calculated Column / Measure)

Classifies a post based on its reach threshold. Posts with reach exceeding 15,070 are tagged as "Viral Post".

```
virality_status = 
IF ( 
    [Reach] > 15070, 
    "Viral Post", 
    "Standard Post" 
)
```

## 3. Virality Deep-Dive Metrics

### Viral Post Count

Counts the total number of posts classified under the "Viral Post" status.

```
viral_posts = 
CALCULATE (
    COUNTROWS ( 'Instagram_Analytics_Cleaned' ),
    'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post"
)
```

### Average Viral Engagement

Isolates and computes the average engagement rate strictly for viral content.

```
Avg Viral Engagement = 
CALCULATE (
    AVERAGE ( 'Instagram_Analytics_Cleaned'[engagement_rate] ),
    'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post"
)
```

### Average Viral Reach

Isolates and computes the average unique accounts reached strictly for viral content.

```
Avg Viral Reach = 
CALCULATE (
    AVERAGE ( 'Instagram_Analytics_Cleaned'[reach] ),
    'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post"
)
```

### Total Viral Likes

Aggregates the total number of likes gained exclusively from viral posts.

```
Total Viral Likes = 
CALCULATE (
    SUM ( 'Instagram_Analytics_Cleaned'[likes] ),
    'Instagram_Analytics_Cleaned'[virality_status] = "Viral Post"
)
```

## 4. Descriptive & Ranking Insights

### Top Content Category

Identifies the single highest-performing content category based on the calculated average engagement rate.

```
Top Content Category = 
TOPN (
    1,
    VALUES ( 'Instagram_Analytics_Cleaned'[content_category] ),
    [Avg Engagement by Category],
    DESC
)
```

### Top Media Type

Identifies the top-performing media format (e.g., Reel, Carousel, Image) based on the calculated average engagement rate.

```
Top Media Type = 
TOPN (
    1,
    VALUES ( 'Instagram_Analytics_Cleaned'[media_type] ),
    [Avg Engagement by Media],
    DESC
)
```
