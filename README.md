# 🌋 Volcano Eruption Analysis

An interactive Tableau Story exploring 1,328 volcanic eruptions recorded over the last ~14,000 years, using real-world data from the Smithsonian Institution's Global Volcanism Program (GVP) Holocene Volcano Database.

**🔗 [View the live interactive story on Tableau Public](https://public.tableau.com/app/profile/yugal.kukreja/viz/VolvanoEruptionAnalysis/VolcanoEruptionAnalysis)**

---

## Project Overview

This project analyzes long-term global volcanic activity to answer a core question: is volcanic activity evenly distributed across the globe, or concentrated in specific regions — and if concentrated, what geological factors explain that pattern?

The analysis is built as a five-part Tableau Story, moving from a high-level overview down to country-level geological detail.

## Key Insights

- **Concentration of activity**: Just 6 countries — United States, Indonesia, Japan, Russia, Chile, and Ethiopia — account for nearly **50%** of all recorded eruptions.
- **Geological pattern**: This concentration closely tracks the Pacific Ring of Fire and major tectonic plate boundaries.
- **Rock type & volcano type are linked**: Subduction-zone countries (Indonesia, Japan, US) are dominated by andesitic rock and stratovolcanoes, while rift-zone regions like Ethiopia show a more varied composition (basalt, trachyte, shield volcanoes).
- **The long tail matters**: Countries like the Philippines and Papua New Guinea show eruption counts comparable to — or higher than — several of the top 6, in specific rock/volcano type categories.

## Story Walkthrough

| Slide | Title | What it shows |
|---|---|---|
| 1 | The Big Picture | Headline stat: 1,328 eruptions over 14,000 years |
| 2 | Country Concentration | Pareto-style bar chart — 6 countries = ~50% of all eruptions |
| 3 | Global Distribution | World map of eruption density by country |
| 4 | Rock & Volcano Types | Heatmaps comparing dominant rock type and volcano type by country |
| 5 | Other Active Countries | Long-tail breakdown beyond the top 6 |

## Screenshots

<!-- Add screenshots to a /screenshots folder and reference them below, e.g.: -->
<!-- ![Cover slide](screenshots/01_cover.png) -->
<!-- ![Country concentration](screenshots/02_pareto_countries.png) -->
<!-- ![Global map](screenshots/03_map.png) -->
<!-- ![Rock & volcano types](screenshots/04_heatmaps.png) -->
<!-- ![Long tail](screenshots/05_long_tail.png) -->

## Data Source

- **Smithsonian Institution — Global Volcanism Program (GVP)**, Holocene Volcano List
- Original dataset: [https://volcano.si.edu/](https://volcano.si.edu/)
- Dataset used for this analysis: [`data/Volcano_Data_2023_10_26.xlsx`](data/Volcano_Data_2023_10_26.xlsx)

## Tools & Techniques

- **Tableau Public / Tableau Desktop** — visualization and dashboard design
- **Tableau Story** — guided multi-slide narrative structure
- Data cleaning and preparation from the raw Smithsonian GVP dataset
- Visualization techniques: Pareto-style bar charts, proportional symbol maps, cross-tab heatmaps, annotated callouts

## Repository Structure

```
volcano-eruption-analysis/
├── README.md
├── data/
│   └── Volcano_Data_2023_10_26.xlsx
├── tableau/
│   └── Volcano_Eruption_Analysis.twbx
└── screenshots/
    ├── 01_cover.png
    ├── 02_pareto_countries.png
    ├── 03_map.png
    ├── 04_heatmaps.png
    └── 05_long_tail.png
```

## About

Built by Yugal as part of a data analytics portfolio project, focused on translating a large real-world geological dataset into a clear, narrative-driven visual story.
