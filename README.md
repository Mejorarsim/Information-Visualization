# Information Visualization

A multiview visualization system for car accident data.

## Project overview

This project presents an interactive information visualization system for analysing U.S. traffic accident data from 2016 to 2023. It uses multiview visualization techniques to explore accident trends across geography, weather and time.

The visualizations aim to:

- Identify accident hotspots
- Analyse correlations between weather and accident severity
- Investigate temporal patterns to detect peak accident hours
- Provide interactive data exploration

## Dataset

- **Source:** Kaggle, [US Accidents Dataset](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents)
- **Included here:** `filtered_dataset_1_california.csv`, a California subset, and `California_County_Boundaries 2.geojson` for the map
- **Attributes analysed:**
  - **Geographical factors:** county, city and state
  - **Temporal factors:** time of day, year and seasonality
  - **Weather conditions:** rain, fog, snow and temperature
  - **Road conditions:** intersection, highway type, and urban against rural areas
  - **Accident severity:** categories from minor to major

## Visualization systems

The project implements three visualization systems.

### System A: temporal analysis

- **Focus:** accident frequency over time
- **Key features:**
  - Interactive zooming and filtering by time of day
  - Strip plots with jitter to represent severity
  - A slider to adjust the temporal resolution

### System B: geographic and environmental analysis

- **Focus:** spatial distribution of accidents
- **Key features:**
  - An interactive map with colour coded accident markers
  - Dropdown filters for road conditions, weather conditions and severity
  - Brushing to refine spatial queries

### System C: weather impact on accidents

- **Focus:** the relationship between weather conditions and accident severity
- **Key features:**
  - A heatmap of accident density in major cities
  - A scatter plot matrix (SPLOM) to explore weather and accident relationships
  - Interactive bar charts for filtering by road condition

## Design and interaction

- **Multiview visualization:** combines spatial, temporal and weather based analysis
- **Interactivity:** filter, zoom and brush through the data
- **Comparative analysis:** the systems allow direct comparison between different views
- **Data filtering:** explore subsets by severity, weather and location

## How to view

1. Clone this repository:
   ```bash
   git clone https://github.com/Mejorarsim/Information-Visualization.git
   cd Information-Visualization
   ```
2. Open `SystemA.html`, `SystemB.html` or `SystemC.html` in a web browser. Each file is an interactive chart. The charts load the Vega libraries from a CDN, so an internet connection is needed.

`Information Visulization.mp4` is a recorded walkthrough of the three systems.

## Project contributors

- Simran Garg
- Anjali Gedam
- Shirisha Mahesh
- Zhihao Yan
- Yumeng Zhang
