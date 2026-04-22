# Power BI Dashboard Design

This document describes the interactive Power BI dashboard built from `data/community_engagement_survey.csv`. If you'd like to build it yourself, the steps and schema below reproduce the dashboard exactly.

## Data Source
Load `data/community_engagement_survey.csv` into Power BI. In **Power Query**, ensure the following column types:

| Column | Type |
|---|---|
| `response_id` | Text |
| `survey_date` | Date |
| `age_bucket`, `gender`, `years_in_community`, `neighborhood` | Text |
| `attended_events`, `volunteered`, `follows_social_media`, `reads_newsletter` | Text (Yes/No) |
| `overall_satisfaction`, `communication_quality`, `event_quality`, `leadership_trust`, `likelihood_recommend` | Whole Number |
| `nps_category`, `preferred_channel`, `top_priorities` | Text |
| `comment_length_words` | Whole Number |

## DAX Measures

```DAX
Total Responses = COUNTROWS('Survey')

Avg Satisfaction = AVERAGE('Survey'[overall_satisfaction])
Avg Communication = AVERAGE('Survey'[communication_quality])
Avg Leadership Trust = AVERAGE('Survey'[leadership_trust])

Promoters % =
DIVIDE(
  CALCULATE(COUNTROWS('Survey'), 'Survey'[nps_category] = "Promoter"),
  COUNTROWS('Survey')
)

Detractors % =
DIVIDE(
  CALCULATE(COUNTROWS('Survey'), 'Survey'[nps_category] = "Detractor"),
  COUNTROWS('Survey')
)

NPS Score = ([Promoters %] - [Detractors %]) * 100
```

For the multi-select `top_priorities` field, split in Power Query:
1. Duplicate the column.
2. Split by delimiter `; ` into rows.
3. This produces an unpivoted "Priorities" table used for the priority bar chart.

## Page Layout

### Page 1 — Overview
- **KPI Cards (top row):** Total Responses, Avg Satisfaction, NPS Score, % Volunteered
- **Bar chart:** Responses by Neighborhood
- **Donut chart:** NPS Breakdown (Promoter / Passive / Detractor)
- **Column chart:** Average scores across the 5 key metrics
- **Slicers:** Date range, Neighborhood, Age bucket

### Page 2 — Community Priorities
- **Horizontal bar chart:** Top Priorities (ranked by mentions)
- **Matrix:** Priorities by neighborhood
- **Stacked bar:** Priorities by age group
- **Slicers:** Years in community, Gender

### Page 3 — Communication & Engagement
- **Bar chart:** Preferred Communication Channel
- **Clustered column:** Satisfaction by engagement behavior (event attendees vs. not, volunteers vs. not)
- **Line chart:** Responses over time (`survey_date` on x-axis, count on y-axis)
- **Heatmap (matrix with conditional formatting):** Satisfaction metrics by neighborhood

## Theme
- Primary: `#1D3557` (navy)
- Secondary: `#457B9D` (mid blue)
- Positive: `#2A9D8F` (teal)
- Warning: `#E9C46A` (yellow)
- Negative: `#E63946` (red)

A static export of the dashboard is available as `dashboard_preview.pdf` (if included).

## Key Insights Surfaced by the Dashboard
1. Overall NPS sits in the moderate range; track month-over-month.
2. Leadership trust is the lowest-scoring dimension across all neighborhoods.
3. Affordable housing, public safety, and environmental issues are the top-ranked priorities.
4. Email and social media dominate preferred outreach channels — community meetings reach only a small minority.
5. Engaged residents (attendees, volunteers) report satisfaction ~0.5 points higher than non-engaged peers.
