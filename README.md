🏆 Fantasy League Historical Breakdown: A 14-Season Dynasty Analysis
📌 The Objective
The goal of this project was to analyze 14 years of historical fantasy sports matchups (over 4,640 individual games) to determine the true dynasties of the league. Because traditional Win/Loss records can be heavily skewed by the luck of schedule strength (e.g., scoring the 2nd most points in a week but playing the team that scored the 1st most), this project calculates "All-Play" win percentages to reveal which teams genuinely performed the best against the entire field.

📊 The Data
Source: Historical matchup data exported from the fantasy platform, covering the 2012/13 through 2025/26 seasons.

Format: 14 separate CSV files, stored locally in the data/ directory.

Data Challenges: The raw data contained inconsistencies, most notably franchise rebranding (teams changing names across different seasons). A mapping dictionary was implemented to track franchise continuity (e.g., merging "Chudovischa" with "Uncle Kopitar and his Chudovischa").

🛠️ The Process (Tech Stack)
Language: Python

Data Manipulation: pandas (heavy use of .groupby(), .merge(), .pivot(), and .transform() for calculating weekly field ranks).

Data Visualization: matplotlib, seaborn

Environment: Jupyter Notebook

Key Analytical Steps:

Data Wrangling: Cleaned and combined 14 years of CSVs into a single master schedule dataframe.
Entity Resolution: Audited team names and mapped legacy names to their current franchise identities.
Advanced Metrics: Calculated the "All-Play" record for every team, every week, across all 14 seasons.
Aggregation: Pivoted data to generate an All-Time Head-to-Head matrix and extracted the Top/Bottom 15 greatest single-season performances.

📈 Key Insights & Visualizations

The Definitive Dynasty: The Brave Braves hold the highest all-time "All-Play" win percentage (.851) and possess 5 of the top 10 greatest individual seasons in league history.

Top Greatest Seasons: A horizontal bar chart (seaborn.barplot) visualizing the most dominant single-season performances based on Win % against the field.

Dynasty Tracker: A line chart (seaborn.lineplot) tracking the year-over-year trajectory of specific franchises compared to the league average (.500).

All-Time Head-to-Head Matrix: A customized heatmap (seaborn.heatmap) overlaying actual W-L-T records onto a color-scaled Win Percentage grid, instantly highlighting historic rivalries and one-sided matchups.

🚀 How to Run the Project
Clone this repository to your local machine.

Ensure you have Python installed along with the following libraries: pandas, matplotlib, seaborn, and numpy.

The dataset is included in the data/ folder.

Open historical_breakdown.ipynb in Jupyter Notebook or JupyterLab to view the code, methodology, and generated visualizations.
