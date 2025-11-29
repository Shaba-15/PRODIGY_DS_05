PRODIGY_DS_05 — Traffic Accident Analysis & Visualization
Project Overview

This project analyzes traffic accident data to identify patterns related to road conditions, weather, and time of day. It also visualizes accident hotspots using a heatmap and provides insights into contributing factors.

The dataset used here is synthetic, created to simulate real-world traffic accidents, but the workflow can be applied to real datasets as well.

Dataset Description
Feature	Description
AccidentID	Unique identifier for each accident
Date	Date of the accident
Time	Time of the accident
Weather	Weather conditions (Clear, Rain, Fog, Snow)
RoadCondition	Road surface condition (Dry, Wet, Snow)
LightCondition	Light condition (Daylight, Night)
Latitude	Latitude of accident location
Longitude	Longitude of accident location
Project Steps

Data Creation / Loading

Synthetic dataset of 30 accident records is created using pandas.

Data Inspection

Checked dataset structure, missing values, and summary statistics.

Exploratory Data Analysis (EDA)

Visualized accidents by weather, road condition, and light condition.

Cross-analysis of weather vs road condition using stacked bar charts.

Accident Hotspots

Visualized accident locations on a heatmap using Folium.

Identified geographic accident hotspots.

Insights Generation

Programmatically identified:

Most accident-prone weather and road conditions

Most accidents during day vs night

Combination of weather + road condition with highest accidents

Key insights:

Night-time or adverse weather increases accident risk.

Wet and snowy roads have more accidents.

Certain locations are hotspots for accidents.

Files in the Repository
File	Description
Traffic_Accident_Analysis.ipynb	Jupyter Notebook with full workflow (data creation, EDA, visualizations, heatmap, and insights)
PRODIGY_DS_05_Cleaned.csv	Cleaned synthetic accident dataset
Requirements

Python 3.x

Libraries:

pandas

numpy

matplotlib

seaborn

folium

Install missing libraries using:

pip install pandas numpy matplotlib seaborn folium

How to Run

Clone the repository:

git clone https://github.com/YourUsername/PRODIGY_DS_05.git


Navigate to the folder and open the notebook:

cd PRODIGY_DS_05
jupyter notebook Traffic_Accident_Analysis.ipynb


Run all cells sequentially in Jupyter Notebook / Anaconda.