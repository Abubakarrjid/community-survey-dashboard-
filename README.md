# Community Engagement Survey Dashboard

End-to-end analysis of **650 community survey responses** — from raw CSV to interactive Power BI dashboard — surfacing engagement patterns, satisfaction gaps, and communication preferences that community leaders can act on.

**Tools:** Python · Pandas · Matplotlib · Seaborn · Power BI · Jupyter

---

## Problem

Community organizations invest heavily in events, newsletters, and volunteer programs, but rarely measure what's actually working. This project takes raw survey responses and answers:

- How engaged is the community, and which segments are most/least engaged?
- What do residents think are the highest priorities?
- Which communication channels should leaders invest in?
- Which neighborhoods need more attention?

## Dataset

The survey collected 650 responses across 5 neighborhoods over a 3-month window (Mar–May 2025).

| Category | Example fields |
|---|---|
| Demographics | age bucket, gender, years in community, neighborhood |
| Engagement behaviors | attended events, volunteered, follows social media, reads newsletter |
| Satisfaction (1–5) | overall satisfaction, communication quality, event quality, leadership trust, likelihood to recommend |
| Qualitative | top priorities (multi-select), preferred channel, comment length |

File: [`data/community_engagement_survey.csv`](data/community_engagement_survey.csv)

## Key Visuals

### Response Coverage
![Responses by Neighborhood](images/01_responses_by_neighborhood.png)

### Net Promoter Score
![NPS Breakdown](images/02_nps_breakdown.png)

### Average Scores Across Metrics
![Key Metrics](images/03_key_metrics.png)

### Top Community Priorities
![Priorities](images/04_top_priorities.png)

### Preferred Communication Channel
![Channel](images/05_preferred_channel.png)

### Satisfaction by Neighborhood (Heatmap)
![Heatmap](images/06_satisfaction_heatmap.png)

## Key Findings

1. **Leadership trust is the weakest dimension** across every neighborhood — the biggest gap to close for community leaders.
2. **Top three priorities:** affordable housing, public safety, and environmental issues.
3. **Email and social media dominate outreach preferences.** Community meetings, while higher-effort, reach only a small minority.
4. **Engaged residents (event attendees, volunteers) report noticeably higher satisfaction** — expanding volunteer opportunities has a positive feedback loop.
5. **Neighborhood-level differences exist** — particularly in leadership trust — suggesting neighborhood-specific town halls could close the gap.

## Methodology

1. **Data loading & inspection** — pandas, type checking, null-value audit.
2. **Exploratory Data Analysis** — distributions, cross-tabs, satisfaction by segment.
3. **NPS computation** — classic `% Promoters − % Detractors` formula.
4. **Multi-select parsing** — exploded the `top_priorities` field to count mentions.
5. **Power BI dashboard** — three-page interactive dashboard with slicers, KPI cards, and conditional heatmaps. See [`powerbi/dashboard_design.md`](powerbi/dashboard_design.md).

## Project Structure

```
community-survey-dashboard/
├── data/
│   └── community_engagement_survey.csv
├── images/
│   ├── 01_responses_by_neighborhood.png
│   ├── 02_nps_breakdown.png
│   ├── 03_key_metrics.png
│   ├── 04_top_priorities.png
│   ├── 05_preferred_channel.png
│   └── 06_satisfaction_heatmap.png
├── notebook/
│   └── community_survey_analysis.ipynb
├── powerbi/
│   └── dashboard_design.md
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/AbubakarrKargbo/community-survey-dashboard.git
cd community-survey-dashboard
pip install -r requirements.txt
jupyter notebook notebook/community_survey_analysis.ipynb
```

To reproduce the Power BI dashboard, follow the steps in [`powerbi/dashboard_design.md`](powerbi/dashboard_design.md).

## Author

**Abubakarr Kargbo** — Data Analyst based in Alexandria, VA.
M.S. Big Data Analytics, Bay Atlantic University.

- LinkedIn: [linkedin.com/in/abubakarrkargbo](https://linkedin.com/in/abubakarrkargbo)
- GitHub: [github.com/AbubakarrKargbo](https://github.com/AbubakarrKargbo)
- Email: abubakarrjid@gmail.com
