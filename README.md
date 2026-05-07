# IEEE-CS-DC--26-EDA-Project
## New Era of Gaming: Quality vs Market Success<br>

### Project Overview

This project explores the relationship between video game quality and commercial success.<br>
The main goal was to understand whether highly rated games usually achieve higher sales, or if the gaming market is influenced more by other factors such as genre, platform, or market trends.<br>
Two different datasets were combined and analyzed to build a clearer picture of the gaming industry.<br>

### Data Sources
This analysis integrates two primary datasets:<br>

- all_games.csv (The Critics' Voice): Contains historical data on game titles, platforms, release dates, and Metacritic review scores (Critic and User).<br>

- video_games.csv (The Market's Reality): Contains deep market metrics including global sales, genres, completion times, and multiplayer features.<br>

### Project Workflow
1. Data Understanding

Both datasets were explored to understand:<br>
- columns and data types<br>
- missing values<br>
- similarities between datasets<br>
- possible merge keys<br>

2. Data Cleaning

The datasets were cleaned by:<br>
- handling missing values<br>
- fixing data types<br>
- standardizing game titles<br>
- removing unnecessary columns<br>

Game titles were normalized using:<br>
- lowercase conversion<br>
- whitespace stripping<br>
to improve matching between datasets.<br>

3. Data Integration

The datasets were merged using a generated name_key.<br>

Since some games appeared multiple times across different platforms, duplicate handling was necessary.<br>

A quality-driven approach was used by keeping the version with the highest critic score for each game.<br>

### Analysis Performed

The analysis focused on answering the main business question:<br>

Do highly rated games achieve better sales?<br>

The project included:<br>
- sales analysis by platform<br>
- sales analysis by genre<br>
- global statistical analysis using NumPy<br>
- trend analysis over years<br>
- correlation analysis between ratings and sales<br>


### Visualizations

The following visualizations were created using Matplotlib and Seaborn:<br>

- Scatter Plot
- Bar Charts
- Line Charts
- Heatmap
- Box Plot

Each visualization was designed to answer a specific business question rather than only presenting data visually.<br>


### Key Insights
- Higher-rated games tend to achieve better sales, but the relationship is relatively weak.<br>
- Some games achieved massive sales despite average ratings.<br>
- Sales performance varies across platforms and genres.<br>
- The gaming industry expanded significantly over time.

### Tech Stack
- Language: Python

- Data Manipulation: pandas, numpy

- Data Visualization: matplotlib, seaborn


### How to Run the Project
1. Clone the repository to your local machine.

2. Ensure you have Jupyter Notebook installed, along with the required libraries (pip install pandas numpy matplotlib seaborn).

3. Place all_games.csv and video_games.csv in the same directory as the notebook.

4. Run Project.ipynb cell-by-cell to view the data cleaning process and interactive visualizations.


Author: [Nada Elsayed]

Date: [May 7, 2026 ]