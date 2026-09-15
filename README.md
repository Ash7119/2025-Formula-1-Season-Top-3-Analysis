# 2025 Formula 1 Season Top 3 Driver Analysis
The 2025 Formula 1 Season was the first time since 2010 where the Championship was decided in the final race of the season with 3 or more title contenders. These 3 drivers being Max Verstappen of Red Bull Racing, Lando Norris of Mclaren F1 and Oscar Piastri of Mclaren F1. The title was won by Lando Norris of Mclaren F1 with Max Verstappen of Red Bull Racing coming in second with a point difference of 2 points between then. With Oscar Piastri coming in 3rd with a differnce of 13 points between 1st and 3rd.  This study provides comprehensive analysis of the 2025 F1 season battle between Max Verstappen (Red Bull Racing), Lando Norris (McLaren), and Oscar Piastri (McLaren). 

The analysis is hosted by a streamlit dashboard with 4 tabs:
- Home Page
- Season Overview
- Qualifying Analysis
- Race Analysis

## How to run it locally
### Step 1: Clone the Repository
git clone https://github.com/Ash7119/2025-Formula-1-Season-Top-3-Drivers-Analysis.git
cd 2025-Formula-1-Season-Top-3-Drivers-Analysis

### Step 2: Install Dependencies
pip install streamlit fastf1 pandas plotly

### Step 3: Run the App
python -m streamlit run MOL.py

### Step 4: Open in Browser
The app will automatically open in your browser

## Data
The data is pulled from the FastF1 api.

Link: https://docs.fastf1.dev/index.html

## Libraries used:
- FastF1
- Streamlit
- Plotly
- Pandas

## Sources
These sources helped me in conducting this project:
- https://docs.streamlit.io/
- https://docs.fastf1.dev/index.html
- https://formula1math.substack.com/p/a-deep-dive-into-tyre-degradation
- https://medium.com/towards-formula-1-analysis/analyzing-formula-1-data-using-python-2021-abu-dhabi-gp-minisector-comparison-3d72aa39e5e8

## Visualizations
Here are the type of visualizations utilized for each analysis:
1. Season Overview:
- Championship Standings: The final rankings of the 2025 season, ordered in the same fashion as an F1 podium. Each card telling the drivers final position, number of wins and podiums of the season. It also displays the points gap between the drivers.
- Points Progression: A line graph showing how the drivers progressed throughout the season.
- Race Finishing Positions: A heatmap showing the drivers final race position after each round throughout the season.
- H2H Stats: A table comparing each drivers wins, podiums and poles.
- Average Qualifying & Average Race Positions: A bar graph and table displaying each drivers average race and qualifying positions.

2. Qualifying Analysis:
- Delta Time Chart: Comparing the drivers' fastest lap times in qualifying sessions. This analysis is acompanied by a speed, throttle, brake and delta panel to provide a comprehensive view of the drivers' performance during qualifying sessions.
- Minisector Plot: A plot of the circuit where it displays the drivers dominance in deifferent parts of the track, showing which driver was faster in each sector of the circuit.

3. Race Analysis:
- Tyre Strategy Analysis: A bar chart showing the tyre strategy of each driver during the race, including the type of tyre used and the lap on which they were used.
- Degradation Analysis: A line plot showing the degradation of the tyres over the course of the race.
- Lap Time Scatter Plot: A scatter plot of the lap times of each driver during the race, with the x-axis representing the lap number and the y-axis representing the lap time grouped by tyre compound. This plot can be used to identify trends in the drivers' performance throughout the race.
- Lap Time Violin PLot: A violin plot of the lap times of each driver during the race, with the x-axis representing the driver and the y-axis representing the lap time grouped by tyre compound. This plot can be used to identify trends in the drivers' performance throughout the race.
- Race Pace Comparision: A box plot comparing the race pace of the drivers.

## Demo
https://github.com/user-attachments/assets/f83b96a1-ef23-4b78-8e28-5332ce0b2af2

## Notes
- Accurate Laps were used for the analysis in this project.
- Miami GP not included due to data issues in the session.
- For the Mini-Sector Performance Comparison, please utilize the driver selection in the side bar if you want to see 2 drivers only.
- The first time you run the app, FastF1 will download and cache race data locally. This may take a few minutes. Subsequent loads will be much faster as data is cached in the `.fastf1_cache` folder.
